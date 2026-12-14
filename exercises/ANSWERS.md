# Bài làm Ngày 27 · FinOps

Họ tên: Cấn Xuân Nghĩa
Mã sinh viên: 2A202603805

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Cấu hình B (Haiku) rẻ hơn khoảng 20 lần mỗi call ($0.0005 so với $0.0100), nhưng đắt hơn khoảng 3.93 lần mỗi resolved ticket ($0.6486 so với $0.1652). Phần lớn chi phí của B đến từ 30% ticket phải escalation sang người ($1.50/ticket).
2. Hai cấu hình có cost/resolved bằng nhau khi chi phí escalation khoảng $0.0851/ticket (với các giả định còn lại giữ nguyên).
3. “Requests served” hoặc “per token” bỏ qua số lần retry, tỉ lệ resolve và chi phí escalation. Vì vậy model rẻ mỗi call vẫn có thể đắt hơn trên một ticket được giải quyết.

## Bài 2 · Visibility & attribution

1. Tenant tốn nhiều nhất trong prod là `acme` ($0.1320, 40.8%), tiếp theo là `lawfirm` ($0.1160). Nhóm `(untagged)` chiếm $0.0270 (8.3%), nên thứ hạng tenant có thể bị sai hoặc bị đánh giá thấp.
2. Gateway nên validate trước khi gửi request: bắt buộc `user_id`, `feature`, `model` không rỗng; nếu thiếu thì reject với lỗi rõ ràng. Các tag tùy chọn như tenant có thể fallback sang `team_id` để không chặn request hợp lệ.
3. Bắt đầu bằng showback để quan sát và sửa tagging trước. Rủi ro là tenant chưa chịu trách nhiệm tài chính thực sự, nhưng chargeback ngay khi còn 5.8% spend prod thiếu tag sẽ dễ phân bổ sai.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn threshold 0.6: resolution 90.5%, $0.00199/resolved, tiết kiệm khoảng 75.7% so với Sonnet-only ($0.00819).
2. Với human escalation $1.50, threshold 0.6 vẫn là lựa chọn rẻ nhất trong các threshold đạt gate, nhưng chi phí tăng mạnh ($0.15945/resolved) vì các ticket không resolve phải trả người. Threshold 1.0 có chi phí $0.03454/resolved và resolution 98.3%.
3. Trên tập này cascade đắt hơn Sonnet-only ở threshold 1.0: mọi ticket trả cả Haiku và Sonnet, nên cost $0.00860/resolved so với $0.00819. Cơ chế trả cả hai lần call khiến phần Haiku trở thành overhead khi escalation 100%.
4. Cần kiểm tra trên traffic production có phân bố thay đổi, calibration confidence, regression theo tenant/intent/ngôn ngữ, p95/p99 latency/TTFT, retry và chi phí escalation; sau đó canary và có rollback.

## Bài 4 · Prompt caching

1. Hit rate hòa vốn là 20.8% cho TTL 5 phút và 51.3% cho TTL 1 giờ. TTL 1 giờ chỉ đáng trả thêm khi prefix được tái sử dụng sau cửa sổ 5 phút đủ thường xuyên để vượt mức 51.3%.
2. Order ID thay đổi ở segment đầu nên mỗi request có cache key khác nhau: chỉ còn 2 hit/8 miss trong mô phỏng, nhưng miss vẫn phải ghi cache với write premium.
3. Với hit 80%, output chiếm khoảng 41.7% cost request ($0.005/$0.01004). Đòn bẩy tiếp theo là giảm output/reasoning tokens, giới hạn max output và route task phù hợp.
4. Mô phỏng cho thấy prefix ổn định trước đạt 9 hit/1 miss, còn order ID lên đầu chỉ 2 hit/8 miss.

## Bài 5 · Semantic-cache trap

1. Ở threshold 0.85, có 8 hits, 7 false hits và false-hit rate 87.5%. Hậu quả là trả câu trả lời của đơn hàng/mã giảm giá/đối tượng khác, gây sai thông tin và mất niềm tin khách hàng.
2. Threshold 0.95 trong embedding offline này loại toàn bộ hit (false-hit rate 0 nhưng hit rate cũng 0), làm cache mất tác dụng; với embedding thật vẫn có thể bỏ sót paraphrase hợp lệ.
3. Entity guard xử lý khác mã số, nhưng có thể bỏ sót khác biệt không chứa chữ số như “có”/“không”, ngày tháng viết bằng chữ, trạng thái hoặc điều kiện phủ định.
4. Embedding thật thường làm paraphrase gần nhau hơn, đồng thời near-miss giống ngữ cảnh cũng dễ vượt ngưỡng hơn; nếu không có guard thì bẫy false hit có thể nặng hơn.

## Bài 6 · Log sampling

1. Mô phỏng giữ 8,538/50,000 log, giảm 5.9x; thấp hơn 10–100x vì 3 nhóm outlier (WARN/ERROR, chậm, đắt) được giữ 100% và trace bình thường vẫn giữ 10% INFO.
2. Dùng cùng một bucket cho cả trace để giữ/bỏ nhất quán toàn bộ trace, tránh chỉ còn các mảnh log không thể ghép thành một request hoàn chỉnh.
3. Head sampling chưa biết latency/cost cuối cùng nên có thể bỏ các trace ban đầu trông bình thường nhưng cuối cùng chậm hơn 10 giây hoặc vượt $1.
4. Có thể giảm INFO xuống 5% hoặc sampling theo tenant/endpoint, nhưng giữ 100% error và tạo quota/ngân sách riêng cho debug để kiểm soát chi phí.

## Bài 7 · Cut-validation gate

1. Cascade threshold 0.6 là ứng viên rẻ nhất trong các phương án pass gate, giảm 76% cost và vẫn đạt eval 0.905. Haiku-only rẻ nhất tuyệt đối nhưng bị loại vì eval 0.818 dưới min 0.90 và regression quá mức.
2. Dùng warm pool tối thiểu, chỉ scale-to-zero ở khung giờ rất ít traffic, hoặc pre-warm trước giờ cao điểm; như vậy giữ phần lớn tiết kiệm mà giảm cold-start TTFT.
3. Gate phải fail khi cost không giảm vì thay đổi đó không phải là một “cut” hợp lệ; order ID ở đầu còn làm cache miss nên không chứng minh được lợi ích FinOps.
4. Gắn gate vào CI và pipeline thay đổi router/config trước canary/production. Override chỉ nên thuộc về owner FinOps/SRE có phê duyệt, lý do, thời hạn và kế hoạch rollback.
