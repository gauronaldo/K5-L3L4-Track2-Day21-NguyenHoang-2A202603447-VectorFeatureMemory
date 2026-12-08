# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyen Hoang · MSSV: 2A202603447 · Mã học viên (`--team`): `hv2A202603447`

Máy đo: CPU AMD Ryzen 5 7500F, số lõi 6 lõi / 12 luồng (Docker Desktop WSL2: 12 vCPU), RAM 31,6 GB, hệ điều hành Windows 11 Pro, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`. Python 3.12.10.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

Ghi chú môi trường: trên Windows `localhost` thử `::1` trước còn Docker chỉ bind `127.0.0.1`, nên mỗi kết nối Postgres treo ~130 s; mọi lệnh chạy với `PGHOSTADDR=127.0.0.1` (không sửa tệp frozen), lần `ramp` hỏng đầu tiên đã bị xoá và đo lại. PaySim tải từ mirror HF `kohdified/synthetic-financial-data`, `bank-prepare` sinh lại tập con khớp `data/SHA256SUMS`. Độ trung thực bộ sinh: fraud rate 0,00296 so với 0,00297, KS log amount legit 0,0053 / fraud 0,0324, 2,86 dòng/khách, chi nhánh lớn nhất 19,06%, nhỏ nhất 0,175%.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào/ra (switch → gateway → dịch vụ chấm điểm) | 10 | Hai chiều trong data center, có TLS |
| Giải mã, xác thực, tra hồ sơ khách và velocity | 15 | Cache/feature store, có thể một lượt đọc DB |
| Rule engine (hạn mức, danh sách đen) | 10 | Luật cứng chạy trước model |
| Tra vector | ≤ 25 (p99) | Bước duy nhất phụ thuộc quy mô dữ liệu và tải đồng thời |
| Model chấm điểm | 15 | Model dạng cây trên CPU |
| Quyết định, log/audit tối thiểu | 5 | Log đầy đủ ghi bất đồng bộ |
| Dự phòng (GC, retry, jitter) | 20 | Một bước chậm không được làm vỡ cả luồng |

Vì sao SLO đặt trên p99 chứ không phải trung bình: mỗi giao dịch chậm là một khách phải chờ hoặc một giao dịch rơi sang giám sát bất đồng bộ (gian lận lọt qua). Trung bình che đuôi: `results/ramp.csv` ở 16 client có mean 7,60 ms nhưng p99 20,99 ms; ở 64 client mean 36,02 ms, p99 142,36 ms. Ở 2 000 TPS, 1% vượt p99 là 20 giao dịch mỗi giây.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 10,07 ms, p99 16,56 ms trên 70 119 dòng × 10 chiều. Ở quy mô này chưa cần ANN (16,56 < 25 ms). Exact tốn tuyến tính theo số dòng, nên p99 chạm 25 ms ở ≈ 25 / 16,56 × 70 119 ≈ **106 000 dòng**; 1 triệu dòng ≈ 236 ms, 10 triệu ≈ 2,4 s. Từ khoảng 100 nghìn dòng trở lên là bắt buộc ANN, chưa tính tải đồng thời.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (`pg-hnsw`, `ef_search=40`): QPS 486 → 979 → 1 740 ở 1, 2, 4 client, rồi đứng ở **2 101 QPS tại 8 client** (p99 9,77 ms) và 2 105 tại 16 (p99 20,99 ms); 64 client còn tụt xuống 1 782 QPS, p99 142,36 ms. `srvCPU` 3,47 lõi ở 8 client và 3,8–3,88 từ 16 trở lên: container 4 vCPU đã bão hoà. Kiểm `L=X*R`: 1,00 / 2,00 / 4,00 / 8,01 / 16,00 / 32,04 / 64,17 so với `conc` 1…64, khớp Little; sau đầu gối R tăng chứ X không tăng. Số replica cho 2 000 TPS: không chạy ở đầu gối vì luồng thật là open loop và có ghi song song; lấy 70% của 2 100 ≈ 1 470 QPS/replica → 2 000 / 1 470 = 1,36 → **2 replica**, cộng N+1 → **3 replica**. Khi đó mỗi replica nhận ~1 000 QPS, khoảng 4 client theo Little, p99 ≈ 4,89 ms.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, 8 client; dung lượng từ output `build` và `results/state.json`). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (m=16, ef_c=64) | 62,3 | 371,1 | 891,2 | `ef_search=20` | 0,9062 | 2 503,6 |
| `pg-halfvec` | mặc định (m=16, ef_c=64) | 62,0 | 185,6 | 890,9 | `ef_search=20` | 0,9061 | 1 934,0 |
| `pg-vchordrq` | mặc định (lists=300) | 13,7 | 394,3 | 877,4 | `probes=10` | 0,9033 | 1 230,2 |
| `qd-int8` | mặc định (m=16, int8) | 8,0 (+10,4 nạp) | 755,0 (đĩa) | 841,2 | `ef=32` | 0,9015 | 2 324,8 |

VectorChord so với HNSW: build nhanh hơn **4,5 lần** (13,7 so với 62,3 s) vì IVF chỉ cần k-means 300 cụm rồi gán vector, còn HNSW phải chèn từng nút vào đồ thị. Cái giá nằm ở lúc search: ở recall ≥ 0,90, QPS còn một nửa (1 230 so với 2 504) và p99 cao gấp 2,4 lần (21,38 so với 8,88 ms); index cũng không nhỏ hơn. `halfvec` giảm index **50%** (185,6 so với 371,1 MB), recall gần như không đổi (0,9061 so với 0,9062). QPS có thể tăng vì mỗi bước duyệt đọc nửa số byte, nhiều trang index nằm trong `shared_buffers` và cache CPU hơn. Trên máy tôi điều đó chỉ thấy ở `ef_search=10` (3 201 so với 2 704 QPS), còn ở 20 và 40 thì ngược lại; mọi chênh lệch đều trong biên 21% của B2 nên tôi không kết luận halfvec nhanh hơn. Qdrant chỉ dùng 1,8–2,1 lõi server: QPS bị giới hạn bởi client Python/gRPC. Hai dòng `pg-halfvec` 25/30 đo ở 16 client để chuẩn bị Phần D.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, 8 client): QPS 1 477,4 / 1 830,9 / 1 810,1, chênh ≈ **21%** so với trung bình; p99 11,91–17,73 ms; recall 0,9544 cả ba lần (cùng đồ thị nên tất định). Khác biệt tối thiểu đáng tin giữa hai cấu hình: QPS chênh **> 25%** và lấy trung vị của ≥ 3 lần; p99 chênh dưới 1,5× là không đáng tin. Recall trên cùng một index thì chênh nhỏ cũng là thật, nhưng giữa các lần build recall dao động lớn (B3b), nên phải build lại vài lần.

**B3.** Bảng PaySim (`results/fraud.csv`; HNSW mỗi cấu hình build 3 lần, ghi min–max):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | seq scan | 1,0000 | 1,00 | 0,8915 | 0,9796 | 16,56 |
| hnsw | m=16, `ef_search=5` | 0,4517–0,4937 | 0,50 | 0,8363–0,8884 | 0,9533–0,9685 | 1,63–2,05 |
| hnsw | m=16, `ef_search=40` | 0,9235–0,9847 | 1,00 | 0,8668–0,8871 | 0,9726–0,9794 | 2,01–3,26 |
| hnsw | m=16, `ef_search=100` | 0,9361–0,9872 | 1,00 | 0,8767–0,8891 | 0,9759–0,9794 | 1,96–2,55 |
| hnsw | m=4, `ef_search=40` | 0,7223–0,8376 | 1,00 | 0,8396–0,8796 | 0,9541–0,9768 | 1,71–4,37 |
| ivfflat | lists=265, `probes=1` | 0,8797 | 1,00 | 0,8871 | 0,9777 | 2,28 |
| ivfflat | lists=265, `probes=8` | 1,0000 | 1,00 | 0,8915 | 0,9796 | 4,98 |

- **B3a.** `fill` = 0,50 ở mọi lần `ef_search=5`: HNSW giữ tối đa `ef_search` ứng viên, nên với 5 < k = 10 index chỉ trả 5 dòng. **Không có exception**: điểm được tính trên 5 hàng xóm và AUC giảm từ 0,9793 xuống 0,9685 trên cùng một build. Trong production tôi theo dõi `rows_returned / k` cho mỗi truy vấn, cảnh báo khi < 1, cộng một canary định kỳ so top-k với exact.
- **B3b.** So với exact: (i) m=16 `ef_search=5` làm recall giảm 0,51–0,55 nhưng catch chỉ giảm 0,003–0,055; (ii) m=4 làm recall giảm 0,16–0,28 và catch giảm 0,012–0,052. Hai cách này không làm catch giảm như nhau, và cả hai đều giảm catch ít hơn nhiều so với recall. Chênh catch giữa hai cấu hình cũng cùng cỡ với chênh giữa các lần build của chính một cấu hình (m=16, ef 40: 0,8668–0,8871). Cơ chế: trọng số 1/(d + 0,001) làm hàng xóm gần nhất (d ≈ 0) áp đảo điểm, và gian lận PaySim tụ thành cụm chặt (TRANSFER/CASH_OUT, rút cạn tài khoản). Với ef=5, các dòng còn thiếu là dòng xa; 5 dòng trả về vẫn gần nhất. Với m=4, đồ thị thưa nên trả nhầm hàng xóm, nhưng hàng xóm nhầm vẫn thường cùng cụm gian lận. Kết luận cho hội đồng: đặt SLO trên **cả hai**. catch@FPR là chỉ số nghiệp vụ nhưng nhãn về trễ và nhiễu theo build; recall và `fill` đo ngay, không cần nhãn, nên bắt index hỏng trước khi catch kịp giảm.
- **B3c.** Exact vẫn trong ngân sách (p99 16,56 ms) nhưng chỉ dư 8 ms ở 1 client. ANN cho p99 2–3 ms nên chịu được tải đồng thời và dữ liệu tăng. Ở 100 triệu giao dịch (×1 426): exact mất ≈ 14 s p50 mỗi truy vấn, và mỗi truy vấn phải quét 4 GB; ở 2 000 TPS là 8 TB/s băng thông bộ nhớ, không khả thi. HNSW chỉ duyệt khoảng `ef × m × số tầng` nút, tăng theo log N.
- **B3d.** `data/paysim/paysim-stats.json`: tỉ lệ gian lận theo tuần 0,00225 / 0,00149 / 0,00335 / 0,01881 / 0,02815, tức tuần 4 gấp ~12 lần tuần 0. Bộ nhớ chỉ chứa ~2 tuần đầu (step ≤ 327). Khi hồ sơ gian lận già đi, mẫu mới không có hàng xóm gán nhãn nên catch giảm mà không báo lỗi. Luật độ tươi (insert lag ≤ 2 s) chống lại điều đó: gian lận đến theo đợt 2–4 giao dịch trong 3 bước, nên giao dịch thứ hai phải thấy được ca vừa xác nhận. IVF còn phải train lại tâm cụm khi dữ liệu trôi; HNSW chèn tăng dần nên hợp với ghi liên tục hơn.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180 000 dòng, 300 truy vấn, k=10, `ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter / rls | 0,40 | 0,3790 | 1,76 / 5,85 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict / rls-iterative | 1,00 | 0,9500 | 2,30 / 14,48 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,9550 | 7,20 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 12,15 | 0 | btree bitmap + sort |
| 1 (9,78%) | qdrant | 1,00 | 0,9933 | 16,43 | 0 | filtered HNSW (17 605 điểm) |
| 18 (1,04%) | post-filter / rls | 0,04 | 0,0437 | 2,43 / 6,24 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict / rls-iterative | 1,00 | 0,9253 | 29,64 / 32,86 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9607 | 8,29 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 4,29 | 0 | btree bitmap + sort |
| 18 (1,04%) | qdrant | 1,00 | 1,0000 | 5,43 | 0 | payload-index scan (exact) |
| 95 (0,20%) | 6 chế độ Postgres | 1,00 | 1,0000 | 2,34–7,45 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,00 | 1,0000 | 3,90 | 0 | payload-index scan (exact) |

- **C1.** Fill kỳ vọng = `ef_search` × tỉ lệ / k: chi nhánh 1 cho 40 × 0,0978 = 3,9 dòng → **0,39**, đo được 0,40; chi nhánh 18 cho 0,41 dòng → **0,04**, đo được 0,04 (cả `rls`, vì RLS cũng lọc sau index). Chi nhánh 95 kỳ vọng 0,008 nhưng đo được 1,00 vì planner chọn btree. Giao dịch viên chi nhánh 1% thường thấy **0 kết quả** và giao dịch trông như sạch. Kiểm thử "0 dòng lạ" vẫn đạt (`foreign_rows` = 0 ở mọi dòng) vì 0 dòng thì hiển nhiên 0 dòng lạ; phải assert thêm fill = 1 và recall so với exact.
- **C2.** Chi nhánh 95 (358 dòng): `plan` = `btree bitmap + sort` ở mọi chế độ Postgres, vì planner ước lượng điều kiện chỉ khớp 0,2% bảng nên quét btree rồi tính khoảng cách chính xác rẻ hơn đi HNSW. Đó là kNN chính xác nên recall = 1. Ở chi nhánh 10%, `exact-btree` có p99 12,15 ms, gấp ~5 lần `iterative-strict` (2,30 ms), và tăng tuyến tính theo kích thước chi nhánh. Nhưng ở chi nhánh 1% exact lại nhanh hơn (4,29 so với 29,64 ms). Luật chọn đường: chi nhánh ≤ ~5 000 dòng thì đi exact qua btree; lớn hơn thì HNSW + `relaxed_order` + sắp xếp lại; chi nhánh rất lớn thì cân nhắc partial index riêng. Luật này viết tường minh trong ứng dụng, không phó mặc planner.
- **C3.** Chi nhánh 1%: strict cho recall 0,9253, p99 29,64 ms; relaxed cho 0,9607, 8,29 ms. Chi nhánh 10%: 0,9500 / 2,30 ms so với 0,9550 / 7,20 ms. Strict giữ đúng thứ tự khoảng cách khi quét; relaxed cho phép kết quả ra lệch thứ tự để quét hiệu quả hơn, đổi lại thứ tự trả về không còn đúng. Vì vậy relaxed phải gói trong CTE `MATERIALIZED` rồi `ORDER BY distance LIMIT k` ở ngoài. Nếu quên, `LIMIT` cắt theo thứ tự quét chứ không theo khoảng cách, có thể bỏ mất hàng xóm gần hơn mà không báo lỗi. Chênh p99 ở chi nhánh 10% dưới 2× trên 300 truy vấn nên tôi không kết luận.
- **C4.** Kết quả `leak` (`results/leak-20261208-173346.json`, chi nhánh 18, "khác" là 1). Cả 8 phép thử "đúng kỳ vọng":

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn |
| analyst, quên đặt branch | 0 | 0 | Fail-closed |
| pool: request trước `SET` session, request sau quên | 17 605 | 17 605 | **Rò** qua connection dùng lại |
| view của superuser | 180 000 | 178 136 | **Rò**: view chạy quyền owner |
| view `security_invoker=true` | 1 864 | 0 | Đã sửa |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | **Rò**: top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` | 2 | 0 | Đã sửa (fill thấp như C1) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế ETL, phải audit |

  Cách sửa và kiểm thử CI cho bốn đường lách: (1) *Pool*: chỉ dùng `set_config(..., true)`/`SET LOCAL`, pool chạy `DISCARD ALL`. CI dùng một connection, request A đặt branch ở mức session, request B không đặt, assert 0 dòng. (2) *View*: `WITH (security_invoker = true)`. CI assert mọi view trên bảng giao dịch có `security_invoker=true` trong `pg_class.reloptions` và đếm dòng lạ = 0. (3) *DEFINER*: mặc định INVOKER. CI so `pg_proc WHERE prosecdef` với allowlist và gọi từng hàm top-k bằng `analyst`, assert 0 dòng lạ. (4) *BYPASSRLS*: chỉ `etl_job`, có người chịu trách nhiệm. CI so `pg_roles WHERE rolbypassrls OR rolsuper` với danh sách audit, assert role ứng dụng `rolbypassrls = false` và bảng `relforcerowsecurity = true`.
- **C5.** Chi nhánh 1 có 17 605 điểm khớp, trên `full_scan_threshold` ~2 560, nên Qdrant đi **filtered HNSW** (xấp xỉ, recall 0,9933, fill 1 nhờ lọc ngay trong lúc duyệt đồ thị). Chi nhánh 18 (1 864) và 95 (358) dưới ngưỡng nên Qdrant quét payload index, **exact**. Ngưỡng này (`QD_FULL_SCAN_KB` trong `vlab/txstore.py`) chính là luật C2 của tôi, nhưng Qdrant tự áp theo cardinality. Qdrant không có RLS, nên đề xuất một **gateway tra cứu** là thành phần duy nhất giữ API key Qdrant. Gateway lấy `branch_id` từ claim JWT đã ký, tự chèn filter bắt buộc, từ chối filter khác và ghi log mọi lời gọi. Cái giá: thêm một hop, thêm một dịch vụ phải đạt cùng cấp an toàn và cần HA. Collection riêng cho mỗi chi nhánh cô lập mạnh hơn nhưng phải vận hành 100 collection, và truy vấn liên chi nhánh phải fan-out.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-hv2A202603447-pg-halfvec-20261208-195259.json`: `pg-halfvec`, `opt` rỗng, `ef_search=25`: **QPS 4 866,1**, p99 **7,87 ms**, recall 0,928, 0 ghost, 0 lỗi, `slo_met = True`. Timeline p99 mỗi 5 s nằm trong 7,45–8,82 ms; server dùng 3,98 lõi. Lượt 1 cùng cấu hình trượt p99 (29,1 ms, 2 053,9 QPS, `...-175020.json`) vì một ứng dụng khác trên host chiếm ~4 lõi. Sau khi tắt ứng dụng đó, churn đạt 4 817,5 QPS, p99 8,24 ms (`churn-pg-halfvec-20261208-195119.json`). QPS chênh 2,4 lần trên cùng một cấu hình: đó là lý do không chọn cấu hình sát ngưỡng.

`insert_lag_p99_s`: 0,155 s · `erasure_lag_p99_s`: 0,135 s · `write_ratio`: 0,996 (2 995/3 000 insert, 239/240 khách, 656 dòng bị xoá).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Postgres thay Qdrant:** hai lượt `churn qd-int8 ef=64` có 16 và 17 lỗi "client ready after the measurement window started", insert lag 0,885–1,711 s; `pg-halfvec` có 0 lỗi và lag 0,155–0,283 s. Ở B1 Qdrant chỉ dùng ~2 lõi server: nút thắt là client trên máy này.
2. **16 client đã qua đầu gối 8 (A3), nên phải giảm thời gian phục vụ:** với `ef_search=40`, churn trượt p99 25,25 ms; ef 30 cho 21,8 ms; ef 25 cho 7,87 ms khi máy sạch. Ở bão hoà R ≈ conc / X, nên truy vấn rẻ hơn kéo cả đuôi xuống.
3. **`ef_search=25` chứ không phải 20:** ef 20 chỉ cho recall 0,9061 (biên 0,006); ef 25 cho 0,928–0,929 trên tập sống. B3b cho thấy recall dao động giữa các lần build, mà giảng viên sẽ build lại, nên cần biên ~0,03.
4. **`halfvec` thay float32:** cùng recall (0,9061 so với 0,9062) với nửa dung lượng index (185,6 so với 371,1 MB). Chênh QPS nằm trong biên 21% của B2 nên không phải lý do chọn.
5. **Xoá và độ tươi nằm trong transaction:** commit là thấy ngay (MVCC), nên 0 ghost và erasure lag 0,135 s; VACUUM sau lượt chỉ dọn chỗ. Cùng một Postgres giữ RLS đã kiểm ở C4 và luật chọn đường ở C2.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **pgvector trong Postgres sẵn có** (HNSW `halfvec`, RLS theo chi nhánh, exact qua btree cho chi nhánh nhỏ).

1. **Số đo:** race với 16 client cộng ghi và xoá cho p99 7,87 ms, 4 866 QPS, recall 0,928. Catch@1%: exact 0,8915; HNSW `ef_search=40` 0,867–0,887. Ở chi nhánh 1%, fill = 0,04 nếu chỉ dùng RLS, = 1,00 với exact-btree (p99 4,29 ms).
2. **Cô lập chi nhánh:** RLS `FORCE` + `SET LOCAL app.branch_id`, ứng dụng chạy role `analyst` NOBYPASSRLS. Đã kiểm 8 phép thử, gồm 4 đường lách kèm kiểm thử CI (C4). Rủi ro còn lại: superuser và `etl_job` vẫn đọc toàn bảng (giới hạn bằng audit); RLS không sửa recall, nên bắt buộc có luật chọn đường C2 và theo dõi `fill`.
3. **Dữ liệu nhạy cảm và quyền xoá:** lịch sử giao dịch là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k; khoản 2 về phân quyền). Vector gắn `customer_id` vẫn giúp xác định khách, nên tôi coi là dữ liệu cá nhân (Luật 91/2025, Điều 2 khoản 1; Điều 12 khoản 1). Chủ thể có quyền yêu cầu xoá (Điều 4 khoản 1 điểm d; Điều 14 khoản 1): phản hồi trong 02 ngày làm việc, thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Xoá mọi `id` của khách qua bảng lineage trong một transaction: `erasure_lag_p99_s` 0,135 s, nên nút thắt là **quy trình**, không phải kỹ thuật. `DELETE` chỉ đánh dấu dòng chết: dữ liệu còn trên trang, trong WAL và backup đến khi VACUUM và hết hạn backup. "Biện pháp an toàn" (Điều 14 khoản 3) vì vậy cần VACUUM sau mỗi lô xoá và backup mã hoá có hạn giữ. Nếu pháp chế xác định có ngoại lệ (Điều 14 khoản 2, Điều 19 khoản 1 điểm b), hồ sơ chuyển sang bảng cách ly ngoài index tra cứu, chỉ role tuân thủ đọc được, và phải thông báo cho chủ thể (Điều 14 khoản 5).
4. **Vận hành theo TT 09/2020:** tôi lập luận hệ thống ở **cấp độ 3** vì phục vụ khách 24/7 (Điều 5 khoản 4 điểm c); lên cấp 4 nếu ngân hàng có ≥ 10 triệu khách (khoản 5 điểm b). Vector là "thông tin cá nhân" (Điều 4 khoản 3); tôi đề xuất xếp thêm vào thông tin hạn chế tiếp cận và **mã hoá khi lưu** (Điều 8 khoản 3, 4). Sao lưu tự động trong 24 giờ, đưa bản sao ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22): dùng lại backup Postgres sẵn có. Log lưu 3 tháng trực tuyến và 1 năm sao lưu, quản trị viên không xoá được log của mình (Điều 26). `analyst` và `etl_job` gán người chịu trách nhiệm, quản trị qua máy trung gian (Điều 28). Thêm Qdrant nghĩa là thêm một hệ thống phải làm lại tất cả các việc trên và kiểm tra an toàn trước khi lên production (Điều 37, 42).
5. **Rollback** (Điều 41): đổi `ef_search` thì quay lại bằng cấu hình, dưới 1 phút. Index mới build `CONCURRENTLY` bên cạnh index cũ và chạy bóng so catch@1%; nếu catch giảm thì drop index mới. Build lại HNSW mất 62 s cho 95 nghìn vector; trong lúc đó chuyển truy vấn sang replica còn index cũ.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy độ khó; closed loop đánh giá thấp đuôi; 100 nghìn vector nằm gọn trong RAM. Load generator chạy chung máy Windows (cpuset là vCPU), và một lượt race bị ứng dụng khác chiếm CPU (QPS chênh 2,4 lần).

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Claude Code (Anthropic), dùng để gỡ lỗi môi trường (phiên bản Python, lỗi kết nối `localhost`/IPv6 trên Windows), tổng hợp số từ `results/` và hỗ trợ soạn thảo câu chữ. Mọi con số đã được đối chiếu với `results/*.csv` và `results/*.json`; các lệnh đo do `lab.py` chạy trên máy của tôi.
