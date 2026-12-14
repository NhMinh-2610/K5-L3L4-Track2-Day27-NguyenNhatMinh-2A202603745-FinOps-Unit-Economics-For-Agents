# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Nhật Minh
Mã sinh viên: 2A202603745

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.
> File kết quả đính kèm trong thư mục `exercises/`: `showback.md` (Bài 2), `pareto.csv` và `pareto.png` (Bài 3).

## Bài 1 · Unit economics

Kết quả chạy `python ex01_unit_economics/cost_calculator.py` (cost ledger per resolved ticket):

```text
Request RAG (Sonnet 5.5, không cache): $0.0214
A · Sonnet: $0.0100/call, $0.1652/resolved ticket
B · Haiku : $0.0005/call, $0.6486/resolved ticket
```

| Cấu hình (n = 100 ticket) | Cost/call | Calls/ticket | LLM cost | Tool cost | Escalated | Human cost ($1.50/tk) | Tổng cost | Resolved | Cost/resolved ticket |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A (Sonnet 5.5) | $0.0100 | 3 | $3.0000 (19.7%) | $0.2000 (1.3%) | 8 | $12.0000 (78.9%) | $15.2000 | 92 | $0.1652 |
| B (Haiku 5.5) | $0.0005 | 4 | $0.2000 (0.4%) | $0.2000 (0.4%) | 30 | $45.0000 (99.1%) | $45.4000 | 70 | $0.6486 |

1. Tính theo từng lần gọi model, cấu hình B (Haiku: $0.0005/call) rẻ hơn cấu hình A (Sonnet: $0.0100/call) 20 lần. Tuy nhiên tính theo mỗi ticket giải quyết được, B ($0.6486/resolved ticket) lại đắt hơn A ($0.1652/resolved ticket) 3.93 lần (`(45.4/70) / (15.2/92) ≈ 3.926`). Phần chiếm gần như toàn bộ chi phí của B là human escalation cost: $45.00 trên tổng $45.40 (99.1%), do có 30/100 ticket phải chuyển cho nhân sự xử lý, trong khi tiền gọi Haiku chỉ tốn $0.20 (0.44%) và tool cost là $0.20 (0.44%).

2. Gọi `H` là chi phí human escalation cho mỗi ticket không giải quyết được. Trên 100 ticket:
   - Tổng cost của A: `3.00 + 0.20 + 8H = 3.20 + 8H`, chia cho 92 ticket resolved.
   - Tổng cost của B: `0.20 + 0.20 + 30H = 0.40 + 30H`, chia cho 70 ticket resolved.
   - Cho hai mức cost per resolved ticket bằng nhau: `(3.20 + 8H) / 92 = (0.40 + 30H) / 70` => `70 * (3.20 + 8H) = 92 * (0.40 + 30H)` => `224 + 560H = 36.8 + 2760H` => `2200H = 187.2` => `H = $0.0851/ticket` (chính xác `187.2 / 2200 ≈ $0.08509`).
   - Tại `H = $0.0851`, cả A và B đều có cost per resolved ticket là $0.0422. Chỉ khi chi phí chuyển người thấp hơn ~8.5 cent/ticket thì B mới rẻ hơn A, điều này hầu như không xảy ra với nhân viên hỗ trợ thật.

3. Đo theo "requests served" hay "per token" dễ gây hiểu nhầm vì chỉ nhìn vào đơn giá model mà bỏ qua các chi phí phát sinh ở cấp độ cả tác vụ:
   - Model rẻ hơn thường phải gọi nhiều bước hoặc retry nhiều hơn (B cần 4 call/ticket so với 3 call của A), và nếu hội thoại dài vượt ngưỡng long-context (Haiku > 100k tokens) thì giá bị nhảy lên 5 lần.
   - Không phản ánh chi phí khi agent xử lý thất bại: nhìn đơn giá call thì B rẻ hơn 20 lần nhưng tỷ lệ giải quyết tụt từ 92% xuống 70% làm tổng chi phí tăng gần 4 lần do phải đẩy sang người.
   - Giá trị thực tế cần tính là số ticket được giải quyết xong, không phải số token hay số request đã gửi đi, nên phải theo dõi theo `cost per resolved ticket`.

## Bài 2 · Visibility & attribution

Output đầy đủ của `python ex02_attribution/attribution.py` đã lưu tại [showback.md](showback.md).

1. Sau khi lọc bỏ môi trường non-prod (`req-006` ở dev tốn $0.1500 và `req-011` ở staging tốn $0.0070, tổng non-prod là $0.1570 trong tổng $0.48075 của toàn bộ log), tổng chi phí prod là $0.32375 (hiển thị $0.3237), phân bổ theo tenant như sau: `acme` $0.1320 (40.8%), `lawfirm` $0.1160 (35.8%), `startup_x` $0.0487 (15.1%) và `(untagged)` $0.0270 (8.3%, đến từ `req-012` không có tag `tenant`, `team_id` là `null` và có `broken-tag`).
   Nếu chỉ nhìn phần đã gắn tag thì `acme` đứng đầu. Nhưng chênh lệch giữa `acme` và `lawfirm` chỉ là $0.0160 (5.0 điểm %), nhỏ hơn phần `(untagged)` là $0.0270 (8.3%). Nếu khoản $0.0270 này thực ra thuộc về `lawfirm` thì `lawfirm` sẽ lên $0.1430 (44.2%) và vượt qua `acme`. Ngoài ra vẫn còn 5.8% chi phí prod ($0.01875 / $0.32375 từ `req-007` thiếu `user_id` và `req-008` thiếu `feature`) thiếu tag bắt buộc. Vì vậy khi trả lời CFO cần nói rõ `acme` đang cao nhất trên phần đã định danh ($0.1320), nhưng thứ hạng số 1 chưa chắc chắn cho đến khi xác minh được chủ sở hữu của phần `(untagged)` $0.0270.

2. Để đưa `untagged_share` về 0 mà không chặn nhầm request hợp lệ, nên gắn và kiểm tra tag trực tiếp ở gateway thay vì phụ thuộc client tự truyền chuỗi tag:
   - Tự động điền tag từ phía server: cấp virtual API key riêng cho từng tenant/service để tự gắn sẵn `tenant` và `env`; lấy `user_id` từ token/session xác thực (hoặc service account ID đối với job nền); suy `feature` từ route/endpoint hoặc header nằm trong danh sách cho phép; lấy `model` từ payload của request.
   - Kiểm tra cú pháp tag (`key:value`, không rỗng) để loại các tag sai dạng như `broken-tag`.
   - Áp dụng theo 2 giai đoạn: giai đoạn đầu chỉ log cảnh báo và dùng giá trị fallback từ virtual key/route để không làm hỏng các client cũ, kèm thông báo cho owner sửa trong thời hạn nhất định; sau khi log sạch tag mới bật chế độ trả lỗi HTTP 400 cho request thiếu `user_id`, `feature` hoặc `model`.

3. Nên bắt đầu bằng **showback**. Hiện tại dữ liệu còn 8.3% chi phí prod chưa xác định được tenant và 5.8% thiếu tag bắt buộc; nếu dùng chargeback (tính tiền hoặc trừ ngân sách ngay) sẽ dễ xảy ra tranh cãi về tính chính xác của số liệu và phần chi phí `(untagged)`. Showback giúp các team nhìn thấy chi phí, đối chiếu lại dữ liệu và dọn sạch tag trước khi chuyển sang chargeback.
   Rủi ro của showback là các team không bị trừ ngân sách trực tiếp nên dễ xem báo cáo cho biết rồi bỏ qua, ít động lực tối ưu prompt/model hoặc sửa lỗi gắn tag nếu không có lịch rà soát định kỳ và mốc thời gian cụ thể để chuyển sang chargeback.

## Bài 3 · Routing & cascade theo Pareto

Kết quả quét ngưỡng được xuất tại [pareto.csv](pareto.csv) và vẽ biểu đồ tại [pareto.png](pareto.png).

1. Với `human_cost_usd=0.0` và eval gate >= 90%:
   - Baseline 100% Sonnet: resolution 98.3%, tổng cost $8.0470, cost per resolved ticket là $0.00819 ($0.008186).
   - Ngưỡng được chọn là **threshold = 0.6**: escalation rate 17.4%, resolution 90.5%, tổng cost $1.8048, cost per resolved ticket là $0.00199 ($0.001994).
   - So với gọi thẳng Sonnet, ngưỡng 0.6 tiết kiệm **75.6%** cost per resolved ticket (`1 - 0.001994 / 0.008186 = 75.64%`), và tiết kiệm 77.6% tổng chi phí gọi model.

2. Khi chạy lại với `human_cost_usd=1.5`:
   - Baseline 100% Sonnet: resolution 98.3%, tổng cost $33.5470, $0.03413/resolved.
   - Tại `threshold = 0.6`: resolution 90.5% (95 ticket fail tốn $142.50 tiền human escalation), tổng cost $144.3048, $0.15945/resolved (đắt gấp 4.6 lần so với ngưỡng 1.0).
   - Tại `threshold = 0.9`: resolution 98.0%, $0.03681/resolved.
   - Ngưỡng tối ưu nhảy từ **0.6 lên 1.0** (escalate 100%, resolution 98.3%, tổng cost $33.9493, $0.03454/resolved), và lúc này 1.0 là điểm duy nhất trên đường Pareto. Thậm chí gọi thẳng 100% Sonnet ($0.03413/resolved) còn rẻ hơn cả ngưỡng 1.0 (+1.2% đắt hơn do tốn thêm Haiku).
   - Lý do là mỗi ticket fail bị cộng $1.50, đắt gấp ~183 lần một lần gọi Sonnet (~$0.00805). Chỉ cần resolution giảm 1% (10 ticket fail = $15.00) đã vượt xa khoản tiết kiệm LLM trên cả 1,000 ticket ($6.24), nên bài toán phải ưu tiên giữ resolution cao nhất có thể thay vì tiết kiệm tiền model.

3. Trên lưới quét bước 0.1 (với `human_cost_usd=0.0`), cascade đắt hơn gọi thẳng Sonnet tại **threshold = 1.0** ($0.00860/resolved, tổng $8.4493 so với $0.00819/resolved, tổng $8.0470, đắt hơn 5.0%). Nếu quét chi tiết hơn với bước 0.01 thì bắt đầu đắt hơn từ **threshold = 0.98** (escalate 96.0%, tổng $8.1162, $0.00827/resolved). Với `human_cost_usd=1.5` thì mọi ngưỡng cascade đều đắt hơn `large_only`.
   Giải thích: với mỗi ticket bị escalate, hệ thống phải trả cả lần gọi Haiku lẫn lần gọi Sonnet. Vì giá Haiku bằng 1/20 (5%) giá Sonnet, chi phí kỳ vọng mỗi ticket của cascade xấp xỉ `(0.05 + e) * c_Sonnet` với `e` là tỷ lệ escalate. Cascade chỉ rẻ hơn gọi thẳng Sonnet khi `0.05 + e < 1`, tức `e < 95%`. Khi ngưỡng đặt quá cao khiến trên 95% ticket đều phải escalate, chi phí gọi Haiku cho toàn bộ tập ticket lớn hơn phần tiết kiệm được từ số ít ticket không escalate.

4. Trước khi đưa ngưỡng này vào production cần kiểm tra thêm:
   - Độ hiệu chuẩn (calibration) của confidence score trên dữ liệu thực, vì model hay tự tin quá mức dù trả lời sai; cần đối chiếu confidence với độ chính xác thực tế hoặc dùng bộ phân loại/verifier riêng.
   - Đánh giá chi tiết theo từng nhóm ticket (theo tenant, loại yêu cầu, mức độ rủi ro) để chắc chắn tỷ lệ trung bình 90.5% không che lấp một nhóm quan trọng bị giảm mạnh chất lượng.
   - Đo p95/p99 latency và TTFT thực tế, vì các ticket phải escalate chạy nối tiếp 2 model sẽ tăng độ trễ đáng kể.
   - Tính đầy đủ chi phí thực tế (human escalation, retry, tỷ lệ mở lại ticket, ảnh hưởng lên prompt cache khi chia traffic cho 2 model), sau đó triển khai thử ở shadow mode hoặc canary kèm theo dõi drift theo thời gian.

## Bài 4 · Prompt caching

Kết quả chạy `python ex04_prompt_caching/caching.py`:

```text
Không cache: $0.02140/req -> $64,200/tháng
Cache hit 80%: $0.01004/req -> $30,120/tháng
Hit rate hoà vốn (Sonnet, TTL 5m): 20.8%; TTL 1h: 51.3%
prefix ổn định trước  : 9 hit / 1 miss
order ID lên đầu      : 2 hit / 8 miss
```

1. Từ công thức hòa vốn `h * read_mult + (1 - h) * write_mult = 1` => `h = (write_mult - 1) / (write_mult - read_mult)`:
   - Trên Claude Sonnet 5.5 (`read_mult = 0.05`): TTL 5 phút (`write_mult = 1.25`) hòa vốn ở **20.8%** (`0.25 / 1.20 = 20.83%`); TTL 1 giờ (`write_mult = 2.00`) hòa vốn ở **51.3%** (`1.00 / 1.95 = 51.28%`).
   - (Tham khảo thêm Claude Haiku 5.5 với `read_mult = 0.10`: TTL 5m là 21.7%, TTL 1h là 52.6%.)
   - Nên trả thêm cho TTL 1 giờ khi khoảng cách giữa các request dùng chung prefix thường nằm trong khoảng 5 phút đến 1 giờ khiến TTL 5m liên tục bị hết hạn (ví dụ phiên hội thoại nhiều lượt mà người dùng ngắt quãng 10-20 phút mới hỏi tiếp, tenant có traffic thấp, hoặc job chạy theo chu kỳ 15-30 phút). Cụ thể trên Sonnet, TTL 1h rẻ hơn TTL 5m khi `1.95 * h_1h - 1.20 * h_5m > 0.75` (ví dụ nếu TTL 5m chỉ đạt 20% hit rate thì TTL 1h cần đẩy hit rate lên trên 50.8% mới có lời). Nếu traffic đã dày và TTL 5m đạt hit rate cao (như 80%: TTL 5m tốn $30,120/tháng còn TTL 1h tốn $37,320/tháng, đắt hơn $7,200/tháng) thì không nên dùng TTL 1h.

2. Prefix cache so khớp từng token liên tiếp bắt đầu từ token đầu tiên (`shared_prefix_tokens` dừng ngay ở segment khác nhau đầu tiên). Khi đặt `order` (`"Mã đơn: A1"`, `"Mã đơn: B2"`, ...) lên đầu prompt, `shared_prefix_tokens = 0` với hai đơn khác nhau dù 8,000 token `system + policy + tools` phía sau hoàn toàn giống nhau. Trong mô phỏng 10 đơn (8 đơn khác nhau), layout `prefix ổn định trước` đạt 9 hit / 1 miss (90%), còn `order ID lên đầu` chỉ đạt 2 hit / 8 miss (20%, thấp hơn mức hòa vốn 20.8%). Trên production đa số request là các mã đơn khác nhau trong cửa sổ 5 phút nên hit rate thực tế gần như bằng 0%.
   Dù miss liên tục, cache breakpoint vẫn được đặt sau 8,020 tokens nên mỗi lần miss hệ thống đều ghi một cache entry mới và phải trả mức phí write premium 1.25x (hoặc 2.0x với TTL 1h): ở hit rate 0%, chi phí tăng từ $0.02140/req lên $0.02541/req (+18.7%); ngay cả ở 20% hit rate vẫn là $0.02156/req (+0.75%), đắt hơn so với tắt cache.

3. Trước khi bật cache ($0.02140/req), 500 output tokens ($0.00500) chiếm 23.4% tổng chi phí. Sau khi bật cache với hit rate 80% ($0.01004/req), phần prefix 8,000 tokens còn $0.00464 (46.2%), suffix 200 tokens là $0.00040 (4.0%), còn **output 500 tokens ($0.00500) chiếm tới 49.8%** (gần một nửa tổng chi phí), do giá output ($10/MTok) đắt gấp 5 lần input thường ($2/MTok) và gấp 100 lần cache read ($0.10/MTok).
   Các đòn bẩy tối ưu tiếp theo:
   - Giảm lượng output và reasoning tokens: yêu cầu trả lời súc tích hoặc theo JSON ngắn gọn, đặt giới hạn `max_tokens` và giới hạn thinking budget cho câu hỏi đơn giản.
   - Model routing / cascade (Bài 3): chuyển phần lớn câu hỏi dễ sang Haiku (giá output $0.50/MTok, rẻ hơn 20 lần).
   - Dùng Batch API (giảm 50% cả input và output) cho các tác vụ không cần phản hồi ngay.
   - Rút gọn system prompt/tool schema dư thừa và giữ prefix cố định để nâng tiếp hit rate.

4. (Tuỳ chọn) Chưa cài `llama.cpp` trên máy nên chưa chạy đo thực nghiệm được, nhưng theo cơ chế tái sử dụng KV-cache theo prefix của `llama.cpp`, kết quả kỳ vọng tương tự mô phỏng trên: khi đặt prefix ổn định 8,000 tokens lên đầu, phần KV-cache này được tái sử dụng giữa các request và chỉ phải prefill ~200 tokens suffix nên hit rate cao và TTFT giảm mạnh; ngược lại khi đặt order ID lên đầu, KV-cache bị lệch ngay từ token đầu tiên khiến hit rate gần như 0%, phải prefill lại toàn bộ 8,200 tokens nên TTFT cao tương đương khi không dùng cache.

## Bài 5 · Semantic-cache trap

Kết quả chạy `python ex05_semantic_cache_trap/trap.py`:

| Ngưỡng | Hits (không guard) | True hits | False hits | False-hit rate | Với `entity_guard` |
|---:|---:|---:|---:|---:|---|
| 0.80 | 11 / 16 | 3 | 8 | 73% (72.7%) | 3 hits, 0 false |
| 0.85 | 8 / 16 | 1 | 7 | 88% (87.5%) | 1 hit, 0 false |
| 0.90 | 7 / 16 | 1 | 6 | 86% (85.7%) | 1 hit, 0 false |
| 0.95 | 0 / 16 | 0 | 0 | 0% | 0 hits, 0 false |

Trên 16 cặp dữ liệu, 8 cặp near-miss có similarity từ 0.826 đến 0.930 (trung bình 0.898), còn 8 cặp paraphrase có similarity từ 0.509 đến 0.924 (trung bình 0.747).

1. Ở ngưỡng 0.85 (ngưỡng trong `semantic_cache.py`), có 8 hits nhưng chỉ có 1 true hit và tới 7 false hits, nên **false-hit rate là 7/8 = 87.5%** (hiển thị 88%).
   Một false hit gây hậu quả trực tiếp cho khách hàng: trả sai thông tin giao dịch (báo trạng thái đơn `#48213` cho người hỏi đơn `#48291`, xác nhận nhầm hủy đơn/hoàn tiền/đổi địa chỉ, báo nhầm điều kiện mã `SALE50` cho mã `SALE20`) và nghiêm trọng hơn là làm rò rỉ dữ liệu cá nhân (khách hỏi số điện thoại `0903123465` nhận danh sách đơn hàng của số `0903123456`), dẫn tới khiếu nại và rủi ro vi phạm quyền riêng tư.

2. Tăng ngưỡng lên 0.95 không phải là cách giải quyết tốt vì trên tập này, các cặp near-miss lại có điểm tương đồng trung bình (0.898, tối đa 0.930) cao hơn đa số cặp paraphrase (trung bình 0.747, tối đa 0.924). Khi đẩy ngưỡng lên 0.95 thì `false_hits = 0` nhưng `hits` và `true_hits` cũng giảm về 0 (`hit_rate = 0%`), cache không tiết kiệm được chi phí nào mà vẫn tốn thời gian và tiền gọi embedding. Hơn nữa với câu dài hơn chỉ khác 1-2 chữ số, cosine similarity của near-miss vẫn có thể vượt 0.95.

3. `entity_guard` chỉ trích các từ chứa chữ số nên vẫn bỏ sót nhiều loại khác biệt không dùng chữ số nhưng làm đổi hoàn toàn đáp án:
   - Từ phủ định hoặc đối nghĩa: "đã giao" vs "chưa giao", "có hỗ trợ đổi" vs "không hỗ trợ đổi".
   - Thời gian viết bằng chữ: "hôm nay" vs "ngày mai", "chủ nhật" vs "thứ hai", "tháng một" vs "tháng hai".
   - Tên riêng, địa điểm, loại sản phẩm hoặc gói dịch vụ không có số: "phí ship Hà Nội" vs "phí ship TP.HCM", "gói Free" vs "gói Enterprise", "màu đỏ" vs "màu xanh".
   - Chiều hành động hoặc mốc quan hệ: "trước khi giao" vs "sau khi giao", "hủy đơn" vs "đặt đơn".
   - Câu hỏi phụ thuộc ngữ cảnh user/thời điểm (stateful) như "Đơn gần nhất của tôi ở đâu?" không chứa chữ số nào nhưng mỗi khách có đáp án khác nhau.
   Trong thực tế chỉ nên áp dụng semantic cache cho nhóm FAQ/chính sách tĩnh (không phụ thuộc user), tách cache theo tenant/chính sách và kết hợp thêm bước kiểm tra thực thể/ý định chặt hơn.

4. (Tuỳ chọn) Chưa có `GEMINI_API_KEY` để đo trực tiếp, nhưng với embedding thật (như `gemini-embedding-001`), dù paraphrase có điểm cao hơn thì bẫy near-miss lại **nặng thêm**. Embedding ngữ nghĩa tập trung vào ý định chung của câu nên những mã số khác nhau như `#48213` và `#48291` hay `0903123456` và `0903123465` hầu như không làm lệch vector câu, khiến similarity của cặp near-miss thường lên rất cao (khoảng 0.96-0.99), càng khó phân biệt bằng ngưỡng cosine đơn thuần và càng cần entity guard cùng phân tách cache theo phạm vi dữ liệu tĩnh.

## Bài 6 · Log sampling

Kết quả chạy `python ex06_log_sampling/sampler.py`:

```text
Tổng log: 50,000 -> giữ 8,538 (giảm 5.9x)
ERROR giữ được: 98/98
1M log/ngày, 4 KB/log: $2.10/ngày -> $0.36/ngày sau sampling
```

1. Mức giảm volume đo được là **5.9x** (`50,000 / 8,538 = 5.86x`, giữ 17.1% tổng số log, vẫn giữ đủ 98/98 = 100% log `ERROR`; với 1M log/ngày cỡ 4 KB/log thì chi phí giảm 82.9%, từ $2.10/ngày hay $63.00/tháng xuống $0.36/ngày hay $10.76/tháng).
   Mức giảm thấp hơn con số 10-100x trong slide do phân bố dữ liệu giả lập của `generate_traces()`:
   - Có tới 567 / 5,000 trace (11.34%) rơi vào điều kiện `must_keep_trace` (98 trace có ERROR ~2%, 272 trace có WARN ~5%, 176 trace chậm > 10s ~3%, 45 trace cost > $1 ~1%). Nhóm này giữ toàn bộ 10 log/trace = 5,670 log, chiếm 66.4% tổng log giữ lại. Riêng tỷ lệ 11.34% này đã giới hạn mức giảm tối đa nhỏ hơn `1 / 0.1134 ≈ 8.8x` dù có bỏ hết trace bình thường.
   - Trong 4,433 trace bình thường còn lại (60% INFO giữ 10%, 40% DEBUG giữ 1%), tỷ lệ giữ trung bình là `0.6 * 10% + 0.4 * 1% = 6.4%`, góp thêm 2,868 log (33.6% tổng log giữ lại).
   - Tổng tỷ lệ giữ xấp xỉ `11.34% + 88.66% * 6.4% ≈ 17.0%`, tương ứng mức giảm 5.9x. Trên hệ thống production ổn định, tỷ lệ lỗi/WARN/outlier thường thấp hơn nhiều (dưới 1-2%) và tỷ lệ giữ INFO cũng có thể đặt thấp hơn (1-5%) nên mới đạt mức giảm 10-100x.

2. Một agent trace gồm nhiều bước nối tiếp nhau (lập kế hoạch -> gọi tool -> đọc kết quả -> retry -> trả lời). Nếu tung đồng xu riêng cho từng dòng log thì trace sẽ bị đứt đoạn, chỉ giữ lại vài bước rời rạc, mất input đầu vào hoặc kết quả tool trước đó nên không thể lần theo nguyên nhân lỗi khi debug. Dùng cùng một giá trị hash `bucket(trace_id)` giúp mọi log trong cùng trace (kể cả đi qua nhiều service) được giữ hoặc bỏ đồng nhất: hoặc giữ đủ toàn bộ log INFO (`bucket < 0.10`), hoặc giữ đủ cả INFO lẫn DEBUG (`bucket < 0.01`), hoặc bỏ cả trace.

3. Head sampling quyết định giữ hay bỏ ngay lúc request bắt đầu, khi hệ thống chưa biết agent sẽ lặp bao nhiêu vòng, chạy mất bao lâu, tốn bao nhiêu token hay có xảy ra lỗi ở các bước sau không. Nếu dùng head sampling 10%, hệ thống sẽ bỏ sót khoảng 90% các trace chạy chậm trên 10s, khoảng 90% các trace tốn trên $1 (ví dụ agent bị lặp vô hạn hoặc context tăng quá lớn), và khoảng 90% các trace phát sinh `ERROR`/`WARN` ở giữa hoặc cuối quá trình chạy.

4. Để đội debug vẫn quan sát được pattern của request bình thường mà không vượt ngân sách log:
   - Chuyển log sang metrics trước khi drop: tổng hợp từ 100% traffic các chỉ số như phân bố latency, số bước loop, số token, tần suất gọi từng tool theo `feature`/`tenant` (metrics rẻ hơn nhiều so với lưu raw log).
   - Áp dụng sampling động theo phạm vi hẹp: tạm tăng tỷ lệ giữ (ví dụ 100% INFO/DEBUG) chỉ cho một `tenant_id`, `user_id` nội bộ, `feature` đang kiểm tra hoặc request có cờ debug, bắt buộc kèm thời gian tự tắt (TTL, ví dụ 30 phút) và giới hạn số trace/phút.
   - Rút gọn dung lượng mỗi log (bỏ prompt/response nguyên văn trong log INFO để giảm `avg_event_kb`) và đẩy raw log bình thường sang kho lưu trữ lạnh giá rẻ (S3/GCS) thay vì index hết lên nền tảng log như Datadog ($1.70/1M events), chỉ nạp lại khi cần tra cứu.

## Bài 7 · Cut-validation gate

Kết quả chạy `gate.py` với cả 4 ứng viên so với `baseline.json` (`eval = 0.920`, `cost/resolved = $0.00819`) và `slo.json` (`min_eval_score = 0.90`, `max_eval_drop = 0.02`, `p95_latency_ms = 4000`, `p95_ttft_ms = 800`):

```text
Ứng viên: cascade Haiku → Sonnet, ngưỡng 0.6
  eval 0.905 (baseline 0.920) | p95 latency 3900 ms | p95 TTFT 700 ms | cost thay đổi -76%
  => PASS
exit=0

Ứng viên: 100% Haiku 5.5
  eval 0.818 (baseline 0.920) | p95 latency 1900 ms | p95 TTFT 300 ms | cost thay đổi -94%
  - FAIL [eval_below_min] eval score dưới ngưỡng tối thiểu
  - FAIL [eval_regression] eval score giảm quá mức cho phép so với baseline
exit=1

Ứng viên: bật prompt cache nhưng đặt order ID lên đầu prompt
  eval 0.920 (baseline 0.920) | p95 latency 3350 ms | p95 TTFT 560 ms | cost thay đổi +11%
  - FAIL [no_savings] cost per resolved ticket không giảm
exit=1

Ứng viên: self-hosted, scale-to-zero ban đêm
  eval 0.920 (baseline 0.920) | p95 latency 9400 ms | p95 TTFT 8900 ms | cost thay đổi -17%
  - FAIL [latency_p95] p95 latency vượt SLO
  - FAIL [ttft_p95] p95 time-to-first-token vượt SLO
exit=1
```

| Ứng viên | Eval score | p95 Latency | p95 TTFT | $/resolved (vs $0.00819) | Kết quả | Mã lỗi |
|---|---:|---:|---:|---:|---|---|
| `cut_cascade_th06.json` | 0.905 | 3900 ms | 700 ms | $0.00199 (-76%) | **PASS** (exit 0) | - |
| `cut_haiku_only.json` | 0.818 | 1900 ms | 300 ms | $0.00049 (-94%) | **FAIL** (exit 1) | `eval_below_min`, `eval_regression` |
| `cut_prefix_order_id_first.json` | 0.920 | 3350 ms | 560 ms | $0.00910 (+11%) | **FAIL** (exit 1) | `no_savings` |
| `cut_scale_to_zero.json` | 0.920 | 9400 ms | 8900 ms | $0.00680 (-17%) | **FAIL** (exit 1) | `latency_p95`, `ttft_p95` |

1. Ứng viên rẻ nhất là `cut_haiku_only.json` (100% Haiku 5.5) với $0.00049/resolved (giảm 94% so với baseline, p95 latency 1900 ms và p95 TTFT 300 ms cũng thấp nhất). Tuy nhiên ứng viên này bị loại vì vi phạm cả hai kiểm tra chất lượng: `eval_score = 0.818` thấp hơn ngưỡng tối thiểu 0.90 (`eval_below_min`) và giảm 0.102 so với baseline 0.920, vượt xa mức giảm tối đa 0.02 (`eval_regression`). Nếu đưa lên production, tỷ lệ trả lời sai tăng mạnh sẽ kéo theo chi phí hỗ trợ thủ công và ảnh hưởng trải nghiệm người dùng.

2. `cut_scale_to_zero.json` giữ được `eval_score = 0.920` và giảm 17% chi phí ($0.00680), nhưng 2/20 request bị dính cold start (latency 9400-9800 ms, TTFT 8900-9300 ms) làm p95 vượt xa SLO (4000 ms và 800 ms).
   Cách giữ phần lớn mức tiết kiệm mà vẫn đạt SLO TTFT là dùng cơ chế fallback sang API serverless khi GPU đang khởi động: ban đêm vẫn cho cụm self-hosted scale về 0 để không tốn tiền giữ GPU nhàn rỗi; khi có request đầu tiên tới lúc chưa có replica sẵn sàng, gateway chuyển tạm các request đó sang gọi API trả theo token (TTFT ~300-500 ms, đạt SLO <= 800 ms) đồng thời kích hoạt wake-up GPU chạy nền cho các request tiếp theo. Có thể kết hợp thêm pre-warm theo lịch trước giờ cao điểm sáng và cache trọng số model trên ổ NVMe cục bộ (hoặc giữ 1 replica nhỏ làm đệm) để rút ngắn thời gian cold start.

3. Gate cần fail khi cost không giảm vì mục tiêu của một lần cắt cost là hạ `cost_per_resolved`, trong khi mọi thay đổi về prompt, cache hay router đều kéo theo công sức bảo trì và rủi ro phát sinh lỗi. Trường hợp `cut_prefix_order_id_first.json` thậm chí còn làm tăng chi phí thêm +11% ($0.00910 so với $0.00819) do cấu hình sai thứ tự prefix khiến miss cache liên tục mà vẫn phải trả write premium 1.25x. Luật `no_savings` giúp chặn ngay những cấu hình tưởng là tối ưu nhưng thực tế không tiết kiệm hoặc làm đắt thêm.

4. Vị trí gắn script và quyền override:
   - Gắn vào bước CI trước khi merge PR đối với mọi thay đổi liên quan đến chọn model, ngưỡng router/cascade, cấu trúc prompt/cache hoặc cấu hình autoscaling (chạy trên tập golden eval, exit code 1 sẽ chặn merge).
   - Gắn thêm ở bước CD trước khi mở rộng traffic từ staging/canary (5-10%) lên 100% production để đo p95 latency, p95 TTFT và cost thực tế trên hạ tầng thật (nơi các vấn đề như cold start mới lộ rõ), đồng thời chạy lại định kỳ hàng tuần để phát hiện drift.
   - Không để từng kỹ sư tự override. Việc bỏ qua gate chỉ được thực hiện khi có đồng ý của cả phụ trách kỹ thuật/dịch vụ (Tech Lead hoặc Service Owner, chịu trách nhiệm về SLO và chất lượng) và phụ trách sản phẩm/chi phí (Product Owner hoặc FinOps Lead), kèm ghi rõ lý do, thời hạn áp dụng tạm thời (ví dụ sự cố provider hoặc cần cắt giảm khẩn cấp khi vượt ngân sách) và kế hoạch khắc phục/rollback.
