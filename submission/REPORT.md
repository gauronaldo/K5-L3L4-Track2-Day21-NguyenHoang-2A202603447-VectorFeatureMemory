# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyen Hoang · MSSV: 2A202603447 · Mã học viên (`--team`): `hv2A202603447`

Máy đo: CPU AMD Ryzen 5 7500F (6 lõi vật lý / 12 luồng), số lõi 12 luồng logic (Docker Desktop WSL2 thấy 12 vCPU, 15,4 GiB), RAM 31,6 GB, hệ điều hành Windows 11 Pro, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` (pg ghim vCPU 0–3, Qdrant ghim 4–7). Python 3.12.10.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

Ghi chú môi trường (ảnh hưởng tới cách đọc số):
- Trên Windows, `localhost` phân giải sang `::1` trước, nhưng Docker chỉ bind `127.0.0.1`, nên mỗi kết nối psycopg treo ~130 s và mọi client của `ramp` lỡ cửa sổ đo (QPS = 0, `errors` > 0). Không sửa tệp frozen; tôi đặt biến môi trường libpq `PGHOSTADDR=127.0.0.1` cho mọi lệnh. Hai dòng `ramp.csv` hỏng của lần đầu đã bị xoá và đo lại toàn bộ.
- PaySim lấy từ mirror Hugging Face `kohdified/synthetic-financial-data`; `bank-prepare` sinh lại tập con và cả hai tệp khớp `data/SHA256SUMS`.
- `bank-prepare` (số kiểm độ trung thực của bộ sinh tầng B): fraud rate 0,00296 (PaySim) so với 0,00297 (sinh), transfer share 0,1924 so với 0,19, KS log amount legit 0,0053 / fraud 0,0324, drained share fraud 0,9755 so với 0,9798, 70 021 khách, 2,86 dòng/khách, chi nhánh lớn nhất 19,06%, nhỏ nhất 0,175%.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào/ra (POS/switch → gateway → dịch vụ chấm điểm và trả lời) | 10 | Hai chiều trong cùng data center, có TLS; phải giữ cho cả hai lượt |
| Giải mã yêu cầu, xác thực, tra hồ sơ khách và feature velocity | 15 | Gọi cache/feature store, có thể có một lượt đọc DB |
| Rule engine (hạn mức, danh sách đen, quốc gia) | 10 | Luật cứng chạy trước model |
| Tra vector (kNN các giao dịch đã gán nhãn) | ≤ 25 (p99) | Bước được giao trong lab |
| Model chấm điểm (kết hợp điểm kNN với feature khác) | 15 | Một model dạng cây/GBM, CPU |
| Quyết định, ghi log/audit (đồng bộ phần tối thiểu) | 5 | Log đầy đủ ghi bất đồng bộ |
| Dự phòng (GC, retry một lần, jitter) | 20 | Không có dự phòng thì một bước chậm làm vỡ cả luồng |
| **Tổng** | **100** | |

Tra vector nhận 25 ms vì là bước duy nhất có độ trễ phụ thuộc quy mô dữ liệu và tải đồng thời; các bước khác gần như cố định. 25 ms vẫn để lại 20 ms dự phòng cho cả luồng.

Vì sao SLO đặt trên p99 chứ không phải trung bình: mỗi giao dịch bị chậm là một khách đứng ở quầy hoặc một giao dịch rơi sang giám sát bất đồng bộ (gian lận lọt qua). Trung bình che đuôi: ở `results/ramp.csv` dòng `conc=16`, mean = 7,60 ms nhưng p99 = 20,99 ms; ở `conc=64`, mean = 36,02 ms nhưng p99 = 142,36 ms. Một luồng gọi nhiều bước nối tiếp thì đuôi của từng bước cộng lại, nên đuôi mới quyết định trải nghiệm. 2 000 TPS × 1% = 20 giao dịch mỗi giây vượt p99: đó là con số hội đồng phải chấp nhận.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`, `setting=exact`): p50 = 10,07 ms, p99 = 16,56 ms trên 70 119 dòng × 10 chiều (seq scan, 1 client; catch@1% = 0,8915, AUC = 0,9796). Ở quy mô này **chưa cần ANN** để giữ SLO: p99 16,56 ms < 25 ms. Exact search tốn tuyến tính theo số dòng: 16,56 ms / 70 119 dòng ≈ 0,24 µs/dòng ở p99, nên p99 chạm 25 ms ở khoảng 25 / 16,56 × 70 119 ≈ **106 000 dòng**; p50 chạm 25 ms ở ≈ 174 000 dòng. Một ngân hàng giữ vài triệu giao dịch gán nhãn (1 triệu dòng ≈ 236 ms p99, 10 triệu ≈ 2,4 s) thì **bắt buộc ANN** ngay từ cỡ ~100 nghìn dòng, chưa tính tải đồng thời làm p99 tăng thêm.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (`pg-hnsw`, `ef_search=40`): QPS tăng gần tuyến tính 486 → 979 → 1 740 ở 1, 2, 4 client, rồi đứng ở **2 101 QPS tại 8 client** và 2 105 QPS tại 16 client; p99 từ 9,77 ms (8 client) lên 20,99 ms (16), 50,79 ms (32), 142,36 ms (64), QPS còn giảm xuống 1 782 ở 64 client. `srvCPU` = 3,47 lõi ở 8 client và 3,8–3,88 lõi từ 16 trở lên, tức là container Postgres (4 vCPU) đã bão hoà. **Đầu gối ở 8 client.** Kiểm `L=X*R` so với `conc`: 1,00 / 2,00 / 4,00 / 8,01 / 16,00 / 32,04 / 64,17 so với 1, 2, 4, 8, 16, 32, 64, khớp định luật Little ở mọi mức (closed loop luôn khớp theo cấu trúc; sau đầu gối, R tăng chứ X không tăng: 16 = 2 105 × 7,60 ms).

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: một replica như máy của tôi phục vụ ~2 100 QPS ở đầu gối với p99 9,77 ms, và 2 105 QPS ở 16 client với p99 20,99 ms (sát 25 ms). Không nên chạy ở đầu gối vì luồng thật là open loop (A3 đánh giá thấp đuôi) và còn có ghi/xoá song song (Phần D: QPS 2 054–3 401 dao động theo nhiễu máy). Lấy mức sử dụng mục tiêu 70% của 2 100 QPS ≈ 1 470 QPS/replica: 2 000 / 1 470 = 1,36 → **2 replica**; cộng N+1 để chịu được một replica hỏng hoặc đang build lại index → **3 replica** (mỗi replica 4 lõi). Với 2 replica cân tải, mỗi replica nhận ~1 000 QPS, tức ~4 client đồng thời (Little: 1 000 × ~2,3 ms ≈ 2,3), nằm ở vùng trước đầu gối với p99 ≈ 4,9 ms.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, QPS ở closed loop 8 client; `results/state.json` và output `build` cho dung lượng). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`m=16,ef_construction=64`) | 62,3 | 371,1 (index) | 891,2 | `ef_search=20` | 0,9062 | 2 503,6 |
| `pg-halfvec` | mặc định (`m=16,ef_construction=64`) | 62,0 | 185,6 (index) | 890,9 | `ef_search=20` | 0,9061 | 1 934,0 |
| `pg-vchordrq` | mặc định (`lists=300,build_threads=4`) | 13,7 | 394,3 (index) | 877,4 | `probes=10` | 0,9033 | 1 230,2 |
| `qd-int8` | mặc định (`m=16,ef_construct=64`, int8) | 8,0 (+10,4 nạp) | 755,0 (đĩa, cả vector gốc) | 841,2 | `ef=32` | 0,9015 | 2 324,8 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): build 13,7 s so với 62,3 s, **nhanh hơn ~4,5 lần**, vì IVF chỉ cần k-means 300 cụm và gán vector vào cụm, còn HNSW phải chèn từng vector vào đồ thị và tìm hàng xóm cho từng nút. Cái giá là ở lúc search: để đạt recall ≥ 0,90 VectorChord cần `probes=10` và cho 1 230 QPS, p99 21,38 ms ở 8 client, so với HNSW 2 504 QPS, p99 8,88 ms, tức **QPS còn khoảng một nửa** và p99 cao gấp 2,4 lần. Đường cong VectorChord thấp hơn HNSW ở mọi mức recall trong `pareto.png`; index cũng không nhỏ hơn (394,3 so với 371,1 MB). Đổi lại, build nhanh có lợi khi phải rebuild thường xuyên (độ trôi, rollback).

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: index 185,6 MB so với 371,1 MB, **giảm 50%** (2 byte thay 4 byte mỗi chiều), recall gần như không đổi ở cùng `ef_search` (0,9061 so với 0,9062 ở 20; 0,9527 so với 0,9544 ở 40). QPS có thể tăng vì mỗi bước duyệt đồ thị đọc nửa số byte: nhiều trang index nằm trong `shared_buffers` (1 GB) và cache CPU hơn, ít băng thông bộ nhớ hơn cho phép tính khoảng cách. Trên máy tôi điều đó chỉ thấy ở `ef_search=10` (3 200,9 so với 2 704,0 QPS); ở 20 và 40 halfvec lại thấp hơn (1 934 so với 2 504; 1 589 so với 1 804). Các chênh lệch này nằm trong biên dao động ~20% đo ở B2, nên tôi không kết luận halfvec nhanh hơn; lợi ích chắc chắn là dung lượng.

Ghi chú: ở `qd-int8`, `server_cores` chỉ 1,81–2,10 trên 4 lõi ở 8 client, nên QPS của Qdrant bị giới hạn bởi load generator Python/gRPC trên host chứ chưa phải server. Hai dòng `pg-halfvec` `ef_search=25/30` trong `sweep.csv` đo ở 16 client (chuẩn bị Phần D); `pareto.png` ghi nhãn trục `c=8` theo dòng đầu tiên, nên hai điểm này không so ngang với phần còn lại của đường.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, 8 client, `results/sweep.csv` ba dòng `--values 40,40,40`): QPS 1 477,4 / 1 830,9 / 1 810,1 (cộng lần sweep đầu 1 803,5), tức chênh 353,5 QPS ≈ **21% so với trung bình** ~1 706; p99 dao động 11,91–17,73 ms. recall 0,9544 cả ba lần (cùng một đồ thị đã build, truy vấn tất định). Khác biệt tối thiểu đáng tin giữa hai cấu hình: về QPS, chỉ tin khi chênh **> ~25%** (vượt biên dao động 21%), và nên lấy trung vị của ≥ 3 lần chạy; về p99 ở 1 client hoặc dưới tải, chênh dưới ~1,5× không đáng tin. Về recall trên cùng một index, chênh 0,001 là thật, nhưng **giữa các lần build** recall dao động lớn hơn nhiều (B3b: 0,9235–0,9847 ở cùng cấu hình), nên so hai cấu hình phải build lại vài lần.

**B3.** Bảng PaySim (`results/fraud.csv`; HNSW mỗi cấu hình build 3 lần, ghi khoảng min–max của 3 lần):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | seq scan | 1,0000 | 1,00 | 0,8915 | 0,9796 | 16,56 |
| hnsw | m=16, ef_c=64, `ef_search=5` | 0,4517–0,4937 | 0,50 | 0,8363–0,8884 | 0,9533–0,9685 | 1,63–2,05 |
| hnsw | m=16, ef_c=64, `ef_search=10` | 0,8995–0,9802 | 1,00 | 0,8464–0,8886 | 0,9687–0,9793 | 1,78–3,78 |
| hnsw | m=16, ef_c=64, `ef_search=40` | 0,9235–0,9847 | 1,00 | 0,8668–0,8871 | 0,9726–0,9794 | 2,01–3,26 |
| hnsw | m=16, ef_c=64, `ef_search=100` | 0,9361–0,9872 | 1,00 | 0,8767–0,8891 | 0,9759–0,9794 | 1,96–2,55 |
| hnsw | m=4, ef_c=16, `ef_search=10` | 0,6984–0,8158 | 1,00 | 0,8250–0,8721 | 0,9496–0,9750 | 1,58–2,09 |
| hnsw | m=4, ef_c=16, `ef_search=40` | 0,7223–0,8376 | 1,00 | 0,8396–0,8796 | 0,9541–0,9768 | 1,71–4,37 |
| ivfflat | lists=265, `probes=1` | 0,8797 | 1,00 | 0,8871 | 0,9777 | 2,28 |
| ivfflat | lists=265, `probes=2` | 0,9802 | 1,00 | 0,8915 | 0,9784 | 3,13 |
| ivfflat | lists=265, `probes=8` | 1,0000 | 1,00 | 0,8915 | 0,9796 | 4,98 |

- **B3a.** `fill` < 1 ở mọi lần `hnsw.ef_search=5` (fill 0,5001–0,5007 cả với m=16 và m=4). HNSW của pgvector chỉ giữ tối đa `ef_search` ứng viên trong hàng đợi kết quả, nên với `ef_search=5 < k=10` index trả tối đa 5 dòng rồi dừng; `LIMIT 10` không có gì để lấp. **Không có exception, không có cảnh báo**: truy vấn trả 5 dòng như thể đó là toàn bộ kết quả, và điểm gian lận được tính trên 5 hàng xóm (AUC giảm từ 0,9793 xuống 0,9685 ở cùng một build). Trong production tôi theo dõi metric `rows_returned / k` cho mỗi truy vấn (histogram, cảnh báo khi p1 < 1 hoặc tỉ lệ truy vấn thiếu dòng > 0), cộng một canary định kỳ so top-k với exact trên mẫu nhỏ để đo recall online.
- **B3b.** So với exact (recall 1, catch 0,8915): (i) m=16, `ef_search=5` làm recall giảm **0,51–0,55** nhưng catch chỉ giảm **0,003–0,055**; (ii) m=4 (`ef_search=40`) làm recall giảm **0,16–0,28** và catch giảm **0,012–0,052**. Hai cách làm recall giảm **không** làm catch giảm như nhau và cả hai đều giảm catch ít hơn nhiều so với recall. Hơn nữa, chênh catch giữa hai cấu hình (~0,01–0,05) nằm cùng cỡ với chênh giữa các lần build của chính một cấu hình (m=16, `ef_search=40`: catch 0,8668–0,8871, recall 0,9235–0,9847), nên tôi không xếp hạng hai cấu hình theo catch được. Cơ chế: điểm = trung bình nhãn có trọng số 1/(d + 0,001), nên hàng xóm gần nhất (thường trùng hoặc gần trùng, d ≈ 0) nặng gấp hàng trăm lần các hàng xóm xa. Gian lận PaySim tụ thành cụm chặt (TRANSFER/CASH_OUT, rút cạn tài khoản, số dư người nhận 0), nên chỉ cần ANN tìm được vài hàng xóm gần nhất trong cụm là điểm đã đúng. Với `ef_search=5`, recall giảm chủ yếu vì thiếu 5 dòng (fill 0,5) chứ 5 dòng trả về vẫn là gần nhất, nên catch gần như giữ nguyên ở build tốt. Với m=4, đồ thị thưa nên tìm tham lam dừng ở cực tiểu địa phương; các hàng xóm trả về sai nhưng vẫn thường cùng cụm gian lận, nên catch giảm vừa phải còn recall giảm mạnh.
  - Kết luận cho hội đồng: đặt SLO trên **cả hai**. catch@FPR là chỉ số nghiệp vụ nhưng cần nhãn (đến trễ hàng ngày/tuần) và nhiễu theo build, nên dùng để duyệt thay đổi và giám sát định kỳ. recall (và `fill`) đo được ngay, không cần nhãn, phát hiện sớm index bị hỏng (fill < 1, đồ thị xuống cấp sau nhiều update) trước khi catch kịp giảm. recall thấp nhưng catch vẫn ổn hôm nay không đảm bảo ngày mai, khi gian lận đổi dạng.
- **B3c.** Exact đang nằm trong ngân sách (p99 16,56 ms < 25 ms), nhưng chỉ còn 8 ms dự phòng ở 1 client. ANN mua được: p99 ~2–3 ms (HNSW m=16 `ef_search=40`: 2,01–3,26 ms) nên chịu được tải đồng thời và tăng dữ liệu, ít CPU mỗi truy vấn (exact quét cả 70 nghìn dòng mỗi lần). Ở 100 triệu giao dịch: gấp 100 000 000 / 70 119 ≈ 1 426 lần dữ liệu, exact ≈ 1 426 × 10,07 ms ≈ **14 s p50** mỗi truy vấn; dữ liệu thô 100 M × 10 × 4 B = 4 GB vẫn vừa RAM nhưng mỗi truy vấn phải đọc 4 GB, ở 2 000 TPS là 8 TB/s băng thông bộ nhớ, không khả thi. HNSW chỉ duyệt cỡ `ef_search × m × số tầng` nút (vài nghìn phép tính khoảng cách), tăng theo log N.
- **B3d.** `data/paysim/paysim-stats.json` (in bởi `bank-prepare`): tỉ lệ gian lận theo tuần 0,00225 / 0,00149 / 0,00335 / 0,01881 / 0,02815, tức tuần 4 gấp ~12 lần tuần 0. Bộ nhớ chỉ chứa các bước ≤ 327 (khoảng 2 tuần đầu), còn truy vấn đến từ các tuần sau. Khi hồ sơ gian lận trong bộ nhớ "già", các mẫu gian lận mới (số tiền, giờ, hành vi khác) không có hàng xóm gán nhãn gần, nên điểm kNN của chúng thấp và catch giảm, không báo lỗi. Luật độ tươi ở Phần D (insert lag p99 ≤ 2 s) là cách chống trôi: ca gian lận vừa xác nhận phải tra được ngay, vì gian lận đến theo đợt (bộ sinh tầng B mô phỏng 2–4 giao dịch của cùng một tài khoản bị chiếm trong vòng 3 bước), nên giao dịch thứ hai của đợt phải thấy giao dịch thứ nhất. Với IVF (VectorChord/IVFFlat), tâm cụm học trên dữ liệu cũ cũng trôi và phải train lại định kỳ; HNSW chèn tăng dần nên hợp với luồng ghi liên tục hơn.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180 000 dòng, 300 truy vấn, k=10, `ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,40 | 0,3790 | 1,76 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,00 | 0,9500 | 2,30 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,9550 | 7,20 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 12,15 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,40 | 0,3790 | 5,85 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,00 | 0,9500 | 14,48 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,00 | 0,9933 | 16,43 | 0 | filtered HNSW (17 605 điểm khớp) |
| 18 (1,04%) | post-filter | 0,04 | 0,0437 | 2,43 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,00 | 0,9253 | 29,64 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9607 | 8,29 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 4,29 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,04 | 0,0437 | 6,24 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,00 | 0,9253 | 32,86 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,00 | 1,0000 | 5,43 | 0 | payload-index scan (exact, 1 864 điểm) |
| 95 (0,20%) | post-filter / iterative-* / exact-btree | 1,00 | 1,0000 | 2,34–2,94 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls / rls-iterative | 1,00 | 1,0000 | 6,88–7,45 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,00 | 1,0000 | 3,90 | 0 | payload-index scan (exact, 358 điểm) |

- **C1.** Fill kỳ vọng = `ef_search` × tỉ lệ chi nhánh / k: chi nhánh 1: 40 × 0,0978 = 3,9 dòng → fill **0,39**, đo được 0,40; chi nhánh 18: 40 × 0,0104 = 0,41 dòng → fill **0,04**, đo được 0,04 (cả `post-filter` và `rls`, vì policy RLS cũng chỉ là bộ lọc sau index). Chi nhánh 95: kỳ vọng 40 × 0,002 = 0,08 dòng → fill 0,008 nếu đi HNSW, nhưng đo được 1,00 vì planner chọn btree (C2). Giao dịch viên ở chi nhánh 1% thường thấy **0 kết quả** (trung bình 0,4 dòng trên 10): màn hình báo "không có giao dịch tương tự", điểm gian lận tính trên rỗng nên giao dịch trông như sạch. Kiểm thử chỉ đếm "không có dòng của chi nhánh khác" báo đạt (`foreign_rows` = 0 ở mọi dòng) trong khi hệ thống trả gần như không gì: 0 dòng thì hiển nhiên 0 dòng lạ. Kiểm thử đúng phải đo cả `fill = 1` và recall so với exact trong chi nhánh, không chỉ an toàn mà cả tính đúng.
- **C2.** Ở chi nhánh nhỏ nhất (95, 358 dòng), mọi chế độ Postgres có `plan` = `btree bitmap + sort`: planner ước lượng điều kiện `branch_id` chỉ khớp ~0,2% bảng, nên quét bitmap trên btree `branch_id` rồi tính khoảng cách cho 358 dòng và sắp xếp rẻ hơn đi HNSW. Vì đó là kNN chính xác trong chi nhánh nên recall = 1,0000, fill = 1. Ở chi nhánh 10% (17 605 dòng), `exact-btree` cho p50 8,61 ms, p99 12,15 ms, gấp ~5 lần `iterative-strict` (p99 2,30 ms) và tăng tuyến tính theo số dòng chi nhánh. Nhưng ở chi nhánh 1% (1 864 dòng), `exact-btree` p99 4,29 ms lại tốt hơn `iterative-strict` (29,64 ms) vì iterative scan phải duyệt rất nhiều nút để gom đủ 10 dòng của chi nhánh. Luật chọn đường đề xuất: chi nhánh ≤ ~5 000 dòng (≈ 2–3% của bảng này) → exact qua btree (recall 1, p99 < 5 ms); lớn hơn → HNSW với `iterative_scan = relaxed_order` cộng sắp xếp lại; chi nhánh rất lớn và nóng → cân nhắc partial index HNSW riêng cho chi nhánh đó. Luật này phải viết tường minh trong ứng dụng, không phó mặc ước lượng của planner.
- **C3.** Chi nhánh 18 (1%): `iterative-strict` recall 0,9253, p99 29,64 ms; `iterative-relaxed` recall 0,9607, p99 8,29 ms. Chi nhánh 1 (10%): strict 0,9500 / 2,30 ms, relaxed 0,9550 / 7,20 ms. `strict_order` bảo đảm kết quả ra đúng thứ tự khoảng cách nên phải dừng/đi tiếp chặt chẽ; `relaxed_order` cho phép kết quả ra lệch thứ tự để quét hiệu quả hơn, đổi lại **thứ tự trả về không còn đúng**. Vì vậy relaxed bắt buộc gói trong CTE `MATERIALIZED` rồi `ORDER BY distance LIMIT k` ở truy vấn ngoài. Nếu quên: top-k trả về lệch thứ tự, `LIMIT` cắt theo thứ tự quét chứ không theo khoảng cách (có thể bỏ hàng xóm gần hơn), và bất kỳ logic nào dựa vào "phần tử đầu là gần nhất" (ngưỡng, hiển thị) đều sai mà không báo lỗi. Ở chi nhánh nhỏ relaxed vừa nhanh hơn vừa recall cao hơn; ở chi nhánh 10% chênh p99 (2,30 so với 7,20 ms) dưới 2× trên 300 truy vấn nên tôi không kết luận về độ trễ.
- **C4.** Kết quả `leak` (`results/leak-20261208-173346.json`, chi nhánh đích 18, chi nhánh "khác" 1):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn: chỉ thấy đúng chi nhánh 18 |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không có ngữ cảnh thì 0 dòng, không phải cả bảng |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | **Rò**: request sau thấy toàn bộ chi nhánh 1 của request trước |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | **Rò**: view chạy bằng quyền owner superuser, bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | Sửa đúng: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | **Rò**: top-k của toàn ngân hàng, 8/10 dòng của chi nhánh khác |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Sửa đúng (chỉ 2 dòng vì post-filter, cùng vấn đề fill ở C1) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế cho ETL, phải nằm trong danh sách audit |

  Cả 8 phép thử cho kết quả "đúng kỳ vọng". Cách sửa và kiểm thử CI cho bốn đường lách (docs/GUIDE.md mục 2.4):
  1. *Connection pool.* Sửa: chỉ đặt ngữ cảnh bằng `set_config('app.branch_id', $b, true)` / `SET LOCAL` trong transaction, pool chạy `DISCARD ALL` khi trả connection. CI: mở **một** connection, request A đặt branch 1 ở mức session, request B (branch 18) không đặt; assert `count(*) FILTER (WHERE branch_id <> 18) = 0` và `count(*) = 0`. Thêm lint chặn `SET app.branch_id` không có `LOCAL` trong code.
  2. *View thường.* Sửa: `CREATE VIEW ... WITH (security_invoker = true)`, owner của view không là superuser. CI: `SELECT relname FROM pg_class WHERE relkind = 'v' AND NOT coalesce('security_invoker=true' = ANY(reloptions), false)` trên các view đọc bảng giao dịch phải rỗng; thêm phép thử chức năng đếm dòng lạ qua mỗi view = 0.
  3. *Hàm `SECURITY DEFINER`.* Sửa: mặc định `SECURITY INVOKER`; nếu bắt buộc definer thì owner là role thường không BYPASSRLS và hàm tự lọc theo `current_setting`. CI: `SELECT proname FROM pg_proc WHERE prosecdef` phải khớp allowlist đã duyệt; phép thử gọi từng hàm trả top-k bằng role `analyst` và assert 0 dòng lạ.
  4. *Role `BYPASSRLS`.* Sửa: chỉ `etl_job` có BYPASSRLS, gán người chịu trách nhiệm, không dùng cho ứng dụng; ứng dụng chạy bằng `analyst` (NOBYPASSRLS, không phải owner, không superuser). CI: `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` phải bằng đúng danh sách audit; assert role kết nối của ứng dụng có `rolbypassrls = false` và bảng có `relforcerowsecurity = true`.
- **C5.** Cột `plan` của `qdrant`: chi nhánh 1 có 17 605 điểm khớp > `full_scan_threshold` ~2 560 vector, nên Qdrant đi **filtered HNSW (xấp xỉ)**, recall 0,9933, fill 1 (bộ lọc áp ngay trong lúc duyệt đồ thị nhờ payload index tạo trước khi nạp, nên không có vấn đề fill như post-filter). Chi nhánh 18 (1 864 điểm) và 95 (358 điểm) dưới ngưỡng nên Qdrant quét payload index và tính **exact**, recall 1,0000. Ngưỡng `full_scan_threshold` (`QD_FULL_SCAN_KB = 100` trong `vlab/txstore.py`) chính là luật C2 của tôi: tập khớp nhỏ thì exact, lớn thì ANN; khác ở chỗ Qdrant tự quyết theo ước lượng cardinality, còn Postgres để planner quyết (và planner chọn HNSW ở chi nhánh 1% làm fill = 0,04).
  - Qdrant không có RLS: filter `branch_id` là tham số do client gửi, quên hoặc sửa nó là thấy cả ngân hàng. Đề xuất: **một dịch vụ gateway tra cứu** là thành phần duy nhất giữ API key Qdrant (Qdrant chỉ mở trong mạng nội bộ cho gateway). Gateway xác thực JWT của giao dịch viên, lấy `branch_id` từ claim đã ký (không từ body), tự chèn `must: branch_id = claim` vào mọi request và từ chối request có filter `branch_id` khác; mọi lời gọi được ghi log. Cái giá: thêm một hop mạng (~1 ms) và một dịch vụ phải đạt cùng cấp độ an toàn, gateway trở thành điểm hỏng duy nhất (cần HA), và kiểm thử CI tương tự C4 phải chạy cho gateway. Phương án collection riêng mỗi chi nhánh cô lập mạnh hơn nhưng phải vận hành 100 collection, chi nhánh nhỏ không có lợi gì từ HNSW, và truy vấn liên chi nhánh (phòng gian lận cấp ngân hàng) phải fan-out.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: lượt 2/3, `hv2A202603447`, `pg-halfvec`, build mặc định (`opt` rỗng), `ef_search=25`: **QPS 4 866,1**, p99 **7,87 ms**, recall 0,928, ghosts 0, write_ratio 0,996, `slo_met = True`, score 4 866,1 (`results/race-hv2A202603447-pg-halfvec-20261208-195259.json`). Timeline p99 theo cửa sổ 5 s đều trong khoảng 7,45–8,82 ms, `server_cores` 3,98: Postgres dùng hết 4 vCPU, không có gai do ghi hay VACUUM.

Lượt 1/3 cùng cấu hình trượt p99 (QPS 2 053,9, p99 29,1 ms, `failed = p99`, `results/race-hv2A202603447-pg-halfvec-20261208-175020.json`): timeline có các cửa sổ 62,58 / 41,89 / 42,77 / 56,82 ms xen giữa các cửa sổ 19–25 ms. Lúc đó một ứng dụng khác trên host (game) chiếm liên tục ~4 lõi, tranh CPU với load generator và VM Docker. Sau khi tắt ứng dụng đó, lượt dượt `results/churn-pg-halfvec-20261208-195119.json` cho QPS 4 817,5, p99 8,24 ms, và lượt race 2 như trên. Cùng một cấu hình mà QPS chênh 2,4 lần giữa máy bị chiếm và máy sạch: đây là lý do không chọn cấu hình sát ngưỡng, và là bằng chứng rằng p99 dưới tải nhạy với nhiễu CPU hơn nhiều so với biên ~21% ở B2.

`insert_lag_p99_s`: 0,155 s · `erasure_lag_p99_s`: 0,135 s · `write_ratio`: 0,996 (lượt race 2: 2 995/3 000 insert và 239/240 khách bị xoá, tức 656 dòng, trong 60 s; write_ratio lấy tỉ lệ thấp hơn là 239/240).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Chọn Postgres thay Qdrant vì Qdrant trượt "0 lỗi" và sát luật độ tươi trên máy này.** Hai lượt `churn qd-int8 ef=64` ở 16 client có 16 và 17 lỗi "client ready after the measurement window started" (client gRPC khởi động chậm hơn 3 s khởi động trên Windows), insert lag p99 0,885 và 1,711 s (sát 2 s); `pg-halfvec` có 0 lỗi và insert lag 0,179–0,247 s (`results/churn-*.json`). Ở B1, `server_cores` của Qdrant chỉ ~2 lõi: nút thắt là client chứ không phải engine.
2. **16 client đã qua đầu gối, nên phải giảm thời gian phục vụ chứ không thêm song song.** A3: đầu gối ở 8 client, 16 client chỉ thêm hàng đợi (p99 9,77 → 20,99 ms với `ef_search=40`). Với `ef_search=40`, churn trượt p99 25,25 ms; hạ xuống 30 cho p99 21,8 ms, xuống 25 cho 13,65–19,08 ms (máy còn tải ngoài) và 7,87 ms ở lượt race 2 (máy sạch). Theo Little, ở bão hoà R ≈ conc / X, nên giảm chi phí mỗi truy vấn làm X tăng và R (cả đuôi) giảm.
3. **`ef_search=25` để giữ biên recall, không xuống 20.** B1: `ef_search=20` cho recall 0,9061 (biên 0,006, quá sát ngưỡng 0,90); 25 cho 0,9288 (sweep, 16 client) và 0,9278–0,9289 trên tập sống sau churn. B3b cho thấy recall dao động giữa các lần build, và giảng viên sẽ build lại, nên cần biên ~0,03 chứ không phải 0,006.
4. **`halfvec` thay float32 vì cùng recall với nửa dung lượng.** B1: index 185,6 MB so với 371,1 MB, recall 0,9061 so với 0,9062 ở `ef_search=20`, 0,9527 so với 0,9544 ở 40. QPS giữa hai bên chênh trong biên ~21% của B2 nên không phải lý do; lý do là ít I/O và bộ nhớ hơn cho cùng chất lượng, có lợi khi VACUUM/ghi song song.
5. **Postgres đáp ứng xoá và độ tươi bằng chính transaction, không cần đợi optimizer.** `DELETE`/`INSERT` commit là thấy ngay với truy vấn sau (MVCC), nên ghosts = 0, insert lag p99 0,155 s và erasure lag p99 0,135 s; VACUUM sau lượt (17–39 s trong `maintenance_s`) chỉ dọn chỗ, không ảnh hưởng tính đúng. Cùng một Postgres giữ RLS đã kiểm 8 phép thử ở C4 và luật chọn đường exact/HNSW theo kích thước chi nhánh ở C2, nên không phải xây lại cô lập chi nhánh như với Qdrant (C5).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **pgvector trong Postgres sẵn có** (HNSW `halfvec`, m=16; RLS theo chi nhánh; exact qua btree cho chi nhánh nhỏ).

1. **Số đo** (`results/`): exact trên 70 nghìn giao dịch PaySim p99 16,56 ms, catch@1% 0,8915; HNSW m=16 `ef_search=40` p99 2,01–3,26 ms, catch@1% 0,8668–0,8871 (3 lần build). Cohere 768 chiều ở recall ≥ 0,90: `pg-hnsw` 2 504 QPS (8 client, p99 8,88 ms). Dưới tải đua (16 client, +50 ghi/s, 4 khách xoá/s) `pg-halfvec ef_search=25`: lượt race đạt SLO **4 866 QPS, p99 7,87 ms, recall 0,928**, 0 ghost; lượt race khi máy bị chiếm CPU trượt p99 29,1 ms (2 054 QPS), nên cần dự phòng công suất. Chi nhánh 1%: fill 0,04 nếu chỉ dựa RLS/post-filter, 1,00 với iterative scan (recall 0,93) hoặc exact-btree (recall 1, p99 4,29 ms).
2. **Cô lập chi nhánh:** RLS `FORCE` + policy theo `app.branch_id` đặt bằng `SET LOCAL`, ứng dụng chạy role `analyst` (NOBYPASSRLS). Đã kiểm 8 phép thử, gồm 4 đường lách (pool 17 605 dòng lạ, view owner 178 136, hàm DEFINER 8/10, BYPASSRLS) cùng cách sửa và kiểm thử CI ở C4. Rủi ro còn lại: superuser/BYPASSRLS vẫn đọc toàn bảng (giới hạn bằng audit); RLS không sửa recall (fill 0,04), nên luật chọn đường C2 và metric `fill` là bắt buộc; code mới thêm view/hàm phải qua CI.
3. **Dữ liệu nhạy cảm và quyền xoá:** lịch sử giao dịch là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k), cần phân quyền hạn chế truy cập (Điều 4 khoản 2). Embedding tính từ giao dịch của một khách vẫn có thể "giúp xác định" khách qua `customer_id`/lineage nên tôi coi là dữ liệu cá nhân (Luật 91/2025, Điều 2 khoản 1; dữ liệu mã hoá vẫn là dữ liệu cá nhân, Điều 12 khoản 1). Chủ thể có quyền yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d; Điều 14 khoản 1); phản hồi trong 02 ngày làm việc, thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Cơ chế: tra mọi `id` của khách qua bảng lineage `customer_id → id`, xoá trong **một** transaction; đo được `erasure_lag_p99_s` = 0,135 s (lượt race 2) và 0 ghost, nên nút thắt so với 20 ngày nằm ở **quy trình** (xác minh danh tính, kiểm ngoại lệ, xoá ở backup và hệ thống phụ), không ở kỹ thuật. `DELETE` chỉ đánh dấu tuple chết: dữ liệu còn trên trang heap/index đến khi VACUUM, còn trong WAL và bản sao lưu (Qdrant tương tự đến khi optimizer gộp segment). Để đáp ứng "biện pháp an toàn, chặn khôi phục trái phép" (Luật 91, Điều 14 khoản 3) cần VACUUM sau mỗi lô xoá, backup mã hoá có hạn giữ và quy trình xoá/hết hạn backup. Nếu pháp chế xác định có ngoại lệ (Điều 14 khoản 2 dẫn Điều 19, ví dụ khoản 1 điểm b phòng chống tội phạm, hoặc luật chuyên ngành về lưu hồ sơ), hồ sơ chuyển sang bảng cách ly: không nằm trong index tra cứu, chỉ role tuân thủ đọc được, có log; và phải thông báo cho chủ thể khi không xoá được (Điều 14 khoản 5). Lab không quyết định ngoại lệ nào áp dụng.
4. **Vận hành theo TT 09/2020:** bước tra cứu nằm trong luồng phê duyệt thẻ phục vụ khách 24/7, không chấp nhận ngừng ngoài kế hoạch, nên tôi lập luận **cấp độ 3** (Điều 5 khoản 4 điểm c), lên cấp độ 4 nếu ngân hàng có từ 10 triệu khách (khoản 5 điểm b); hệ thống lấy cấp cao nhất của thành phần (khoản 7). Vector giao dịch là "thông tin cá nhân" (Điều 4 khoản 3); tôi đề xuất ngân hàng xếp thêm vào thông tin hạn chế tiếp cận (khoản 4) nên **mã hoá khi lưu** (Điều 8 khoản 3) và có phương án chống thất thoát (Điều 8 khoản 4). Sao lưu tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục mỗi năm (Điều 22): pgvector dùng lại backup Postgres sẵn có. Log đăng nhập, thay đổi cấu hình, truy cập dữ liệu, hiệu năng; 3 tháng trực tuyến, 1 năm sao lưu; quản trị viên không xoá được log của mình (Điều 26). `analyst` và `etl_job` là tài khoản dịch vụ gán người chịu trách nhiệm, `etl_job` (BYPASSRLS) bị giám sát, quản trị qua máy trung gian (Điều 28). Thêm Qdrant nghĩa là thêm một hệ thống phải phân cấp, mã hoá, sao lưu, log, quản lý tài khoản, kiểm tra an toàn trước khi lên production (Điều 37, 42) và xây lại cô lập chi nhánh ngoài DB; đó là lý do chính tôi chọn pgvector.
5. **Rollback** (Điều 41 đòi phương án khôi phục cho mỗi thay đổi): đổi núm search (`ef_search`) quay lại bằng cấu hình, dưới 1 phút. Đổi index: build index mới `CONCURRENTLY` bên cạnh index cũ, chạy bóng (shadow) so catch@1% trên nhãn mới, chỉ xoá index cũ sau khi đạt; nếu catch giảm thì drop index mới, planner quay lại index cũ ngay. Nếu đã mất index cũ, build lại HNSW mất 62 s cho 95 nghìn vector ở máy lab (tăng gần tuyến tính theo dữ liệu, cỡ giờ ở quy mô thật), trong lúc đó chuyển sang replica còn index cũ hoặc exact cho chi nhánh nhỏ.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng, catch không đại diện cho gian lận thật; Cohere chỉ là proxy độ khó, không phải giao dịch; closed loop đánh giá thấp đuôi (coordinated omission), luồng thẻ thật là open loop; 100 nghìn vector nằm gọn trong RAM, quy mô thật cần đo lại (có thể cần DiskANN/phân mảnh); load generator chạy chung máy Windows với VM Docker (cpuset là vCPU, không phải lõi vật lý) và một lượt race bị ứng dụng khác chiếm CPU, nên QPS dao động ~21% khi máy sạch và tới 2,4 lần khi có tải ngoài.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Claude Code (Anthropic), dùng để gỡ lỗi môi trường (phiên bản Python cho `numpy==2.5.5`, lỗi kết nối `localhost`/IPv6 trên Windows), tổng hợp số từ các tệp `results/` và hỗ trợ soạn thảo câu chữ. Mọi con số trong báo cáo đã được đối chiếu lại với `results/*.csv` và `results/*.json`; các lệnh đo do `lab.py` chạy trên máy của tôi.
