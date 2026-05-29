# BÁO CÁO CÁ NHÂN - GIAI ĐOẠN PHÂN KỲ

## Individual Problem Scan

> Bối cảnh cá nhân: các vấn đề được quan sát trong quá trình học tập và làm dự án Backend/Database.

---

## 1. Scan rộng: 10 problems

*Danh sách 10 vấn đề được đúc kết từ trải nghiệm thực tế trong quá trình học tập và làm dự án Backend/Database.*

| # | Lăng kính | Problem quan sát được | Ai đang đau? | Dấu hiệu thật |
|---|---|---|---|---|
| **1** | Lặp lại + Tốn thời gian | Tốn quá nhiều thời gian để tạo mock data chuẩn ràng buộc, gồm khóa chính, khóa ngoại và format dữ liệu cho SQL Server. | Sinh viên Backend/Data, người phụ trách DB | Mất 30-45 phút để tạo dữ liệu giả mỗi lần test API; xảy ra 2-3 lần/tuần; tạo sai thì insert lỗi, test chậm. |
| **2** | Tốn thời gian + AI có thể tốt hơn | Mất thời gian đọc file log lỗi dài hàng ngàn dòng khi web app bị lỗi 500 để tìm nguyên nhân gốc rễ. | Backend Dev, System Admin | Mất 20-40 phút để dò log mỗi lần sập; xảy ra 2-4 lần/tuần; downtime lâu, dễ sót dòng log quan trọng. |
| **3** | Tốn thời gian + Lặp lại | Phải làm sạch dữ liệu Excel bằng tay, ví dụ xóa dòng trống, chuẩn hóa ngày tháng, sửa lỗi font trước khi đưa vào database. | Data Engineer, người import dữ liệu | Mỗi file mất khoảng 20 phút xử lý thủ công; xảy ra 1-2 lần/tuần; làm sai thì import lỗi toàn bộ bảng. |
| **4** | Pain từ người khác | Thành viên nhóm liên tục hỏi lại cách setup môi trường, clone Git, chạy project dù đã có file README. | Tech Lead, người setup project | Hỏi 3-5 câu giống nhau; mất 10-15 phút/lần hướng dẫn; đứt luồng tập trung khi đang code. |
| **5** | Lặp lại + AI có thể tốt hơn | Viết đi viết lại các đoạn CRUD API như controller, service, repository gần giống nhau cho nhiều bảng khác nhau. | Backend Dev | Mỗi bảng mất 30-60 phút viết code rập khuôn; dự án có 10 bảng mất gần cả ngày; dễ copy nhầm tên biến hoặc endpoint. |
| **6** | Tốn thời gian + AI có thể tốt hơn | Đọc lại code cũ của chính mình hoặc bạn cùng nhóm để hiểu luồng xử lý trước khi fix bug. | Người maintain code | Mất 25-40 phút để trace controller gọi service/query ở đâu; xảy ra 2-3 lần/tuần; dễ sửa sai logic và gây side effect. |
| **7** | Pain từ người khác | Khi merge code nhóm thường xuyên xảy ra conflict do quy ước đặt tên branch, commit hoặc format code khác nhau. | Cả nhóm, người review PR | Mất 15-30 phút xử lý conflict mỗi lần merge; xảy ra 2-4 lần/tuần trước deadline; có nguy cơ đè code hoặc làm project lỗi. |
| **8** | Lặp lại + Tốn thời gian | Viết tài liệu API thủ công cho từng endpoint, gồm URL, method, request body, response mẫu và mã lỗi. | Backend Dev, Frontend Dev | Mỗi endpoint mất 5-10 phút; project có 20 endpoint tốn 2-3 giờ; thiếu docs khiến frontend ghép API sai liên tục. |
| **9** | AI có thể tốt hơn + Tốn thời gian | Khó phát hiện nguyên nhân API trả dữ liệu sai do câu SQL JOIN nhiều bảng hoặc điều kiện lọc phức tạp. | Backend/Database Dev | Mất 30-60 phút để debug query và mapping DTO; xảy ra 1-2 lần/tuần; giao diện hiển thị sai dữ liệu khách hàng. |
| **10** | Pain từ người khác | Thành viên báo lỗi không rõ ràng, chỉ nói "API lỗi rồi" nhưng không kèm request, response, thời điểm hoặc bước tái hiện. | Người debug, Backend Lead | Phải hỏi lại 5-7 vòng để lấy thông tin; mất 10-20 phút/lỗi; xảy ra 3-5 lần/tuần; debug chậm và gây ức chế. |

---

## 2. Top 3 Problem Cards

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc chắn |
|---|---|---|---|
| **1** | **Phân tích nguyên nhân gốc rễ từ system logs** | Workflow rõ ràng từ lúc app sập đến lúc fix. Nút thắt rất rõ là đọc log thủ công. Impact lớn vì tiết kiệm thời gian downtime của hệ thống. | Cấu trúc log mỗi dự án khác nhau; độ chính xác của AI khi phân tích log rác hoặc log nhiễu chưa rõ. |
| **2** | **Làm sạch dữ liệu Excel trước khi import DB** | Pain point phổ biến của làm data. Dễ đo lường bằng thời gian. Có thể giải quyết bằng Rule hoặc Workflow thay vì ép dùng AI quá sớm. | Dữ liệu thực tế có nhiều edge case như lỗi format ngày, lỗi font, thiếu cột, sai kiểu dữ liệu. |
| **3** | **Tạo mock data chuẩn ràng buộc cho SQL Server** | Tốn thời gian lặp đi lặp lại. Có thể áp dụng AI để sinh dữ liệu có tính ngữ cảnh cao thay vì fake data vô nghĩa. | Ràng buộc database phức tạp có thể khiến AI sinh data bị lỗi insert, nhất là khóa ngoại và check constraint. |

---

## 3. Problem Card #1 - Phân tích root cause từ system logs

### Bài toán một câu

Mỗi khi web app bị lỗi 500, Backend Dev mất trung bình hơn 40 phút để kéo file log về và dò tìm thủ công trong hàng ngàn dòng log để tìm ra nguyên nhân gốc rễ, làm kéo dài thời gian hệ thống chết.

### Actor

Backend Developer hoặc System Admin chịu trách nhiệm trực hệ thống và fix bug.

### Thời điểm / bối cảnh

Bất cứ khi nào hệ thống có cảnh báo lỗi từ môi trường staging hoặc production.

### Current workflow

1. Nhận cảnh báo lỗi từ hệ thống.
2. Truy cập server và tải file log thô về máy.
3. Cuộn tay, dùng `Ctrl + F` tìm keyword như `Exception`, `Error`, `Timeout`.
4. Tự ghép chuỗi logic giữa nhiều dòng log để hiểu lỗi.
5. Tra cứu cách xử lý trên Google hoặc StackOverflow.
6. Sửa code và deploy bản vá.

### Bottleneck

Bước đọc, lọc nhiễu và phân tích log thô bằng mắt người là nút thắt chính. Bước này tốn khoảng 25 phút và rất dễ bỏ sót dòng log quan trọng.

### Impact

Mất khoảng 42 phút downtime cho mỗi lỗi. Tần suất xảy ra khoảng 2-4 lần/tuần. Thời gian hệ thống chết ảnh hưởng trực tiếp đến trải nghiệm người dùng và làm gián đoạn luồng công việc của các team dùng API.

### Success metric

Giảm tổng thời gian xử lý sự cố từ khoảng 42 phút xuống dưới 15 phút. Tỷ lệ AI gợi ý đúng nhóm nguyên nhân hoặc đúng hướng kiểm tra đạt trên 80% ở phase đầu.

### Non-AI alternative

Dùng ELK Stack, Datadog hoặc regex để filter log nhanh hơn. Tuy nhiên cách này chủ yếu giúp tìm log nhanh, chưa giải quyết tốt phần tóm tắt nguyên nhân bằng ngôn ngữ dễ hiểu và gợi ý hướng kiểm tra cho Dev.

### AI hypothesis

AI Workflow có thể tự động trích xuất dòng log chứa lỗi, phân tích chuỗi sự kiện, tóm tắt root cause bằng tiếng Việt và gợi ý file code/API/query SQL cần kiểm tra. Backend Dev vẫn là người review và quyết định sửa code.

### Phán đoán ban đầu

Workflow.

### Draft current workflow

![Card 1 current workflow](./01-individual-problem-scan-workflow-card-1-current.svg)

```text
CURRENT STATE - 42 phút

[1 Nhận alert: 0']
→ [2 Tải log thô từ server: 2']
→ [3 Đọc log thủ công: 25']  <-- bottleneck
→ [4 Tra cứu hướng xử lý: 10']
→ [5 Sửa code + deploy: 5']
```

### Draft future workflow

![Card 1 future workflow](./01-individual-problem-scan-workflow-card-1-future.svg)

```text
FUTURE STATE - 12 phút

[1 Nhận alert: 0']
→ [2 AI trích xuất dòng log lỗi: 1']
→ [3 AI tóm tắt root cause + gợi ý hướng kiểm tra: 2']
→ [4 Backend Dev review kết quả AI: 5']  <-- human boundary
→ [5 Dev sửa code + deploy: 4']

Fallback: AI phân tích sai → Dev quay lại đọc log gốc và tự debug.
```

---

## 4. Problem Card #2 - Làm sạch dữ liệu Excel trước khi import database

### Bài toán một câu

Mỗi khi nhận file Excel dữ liệu thô, Data Engineer mất khoảng 20-30 phút để mở file, xóa dòng trống, sửa lỗi font và chuẩn hóa định dạng ngày tháng thủ công trước khi import vào database.

### Actor

Data Engineer hoặc Backend Developer chịu trách nhiệm xử lý luồng data ingestion.

### Thời điểm / bối cảnh

Xảy ra 1-2 lần/tuần khi có dữ liệu mới từ các phòng ban như Sales, Marketing hoặc Operations gửi sang dưới dạng file Excel thô.

### Current workflow

1. Nhận file Excel thô từ phòng ban.
2. Mở file và kiểm tra dòng trống, ô rỗng, lỗi font, dữ liệu `NaN`.
3. Chuẩn hóa định dạng ngày tháng, ví dụ từ `DD/MM/YYYY` sang format chuẩn của hệ thống.
4. Đổi tên cột cho khớp schema của database.
5. Chạy script import vào SQL Server.
6. Nếu script báo lỗi do dữ liệu còn rác, quay lại bước làm sạch.

### Bottleneck

Bước kiểm tra và làm sạch dữ liệu bằng mắt trên Excel là nút thắt chính. Quá trình này mất khoảng 20 phút/file, nhàm chán, lặp lại và dễ xảy ra human error.

### Impact

Nếu import dữ liệu sai vào database, báo cáo có thể bị lệch số liệu. Trong trường hợp nặng, phải rollback hoặc xóa dữ liệu import sai, gây mất thêm nhiều giờ xử lý.

### Success metric

Giảm thời gian làm sạch một file Excel từ khoảng 20 phút xuống dưới 5 phút. Tỷ lệ chạy import thành công ngay từ lần đầu đạt 100% với các file có format phổ biến.

### Non-AI alternative

Có thể xử lý bằng rule-based script với Python Pandas: load file, drop dòng trống, parse datetime, rename columns. Đây là hướng nên thử trước khi dùng AI.

### AI hypothesis

AI Workflow hỗ trợ phân tích file Excel, nhận diện các cột bất thường, phát hiện lỗi format và đề xuất mapping cột theo schema DB. AI tạo bản preview dữ liệu sạch để Data Engineer review trước khi import.

### Phán đoán ban đầu

Workflow hoặc Rule.

### Draft current workflow

![Card 2 current workflow](./01-individual-problem-scan-workflow-card-2-current.svg)

```text
CURRENT STATE - 22 phút

[1 Nhận file Excel: 0']
→ [2 Kiểm tra dòng trống/lỗi font/NaN: 10']  <-- bottleneck
→ [3 Chuẩn hóa ngày tháng + đổi tên cột: 10']  <-- bottleneck
→ [4 Chạy script import: 2']
→ [5 Nếu lỗi → quay lại bước làm sạch]
```

### Draft future workflow

![Card 2 future workflow](./01-individual-problem-scan-workflow-card-2-future.svg)

```text
FUTURE STATE - 5 phút

[1 Nhận file Excel: 0']
→ [2 Rule/Pandas làm sạch dữ liệu phổ biến: 1']
→ [3 AI cảnh báo cột bất thường + mapping không chắc: 1']
→ [4 Data Engineer preview dữ liệu sạch: 2']  <-- human boundary
→ [5 Import vào SQL Server: 1']

Fallback: File có format quá lạ → xử lý thủ công và cập nhật thêm rule.
```

---

## 5. Problem Card #3 - Tạo mock data chuẩn ràng buộc cho SQL Server

### Bài toán một câu

Sinh viên Backend tốn khoảng 30-45 phút để tự nghĩ và gõ tay các lệnh SQL INSERT tạo dữ liệu giả nhằm test API. Quá trình này thường xuyên bị lỗi vì vi phạm khóa ngoại giữa các bảng.

### Actor

Sinh viên Backend Developer hoặc Database Designer trong nhóm đồ án.

### Thời điểm / bối cảnh

Xảy ra mỗi khi tạo bảng mới, thay đổi schema hoặc cần dữ liệu lớn để test API. Tần suất khoảng 2-3 lần/tuần.

### Current workflow

1. Mở xem schema database, ví dụ các bảng Customer, Order, Product.
2. Xác định bảng nào có khóa chính, khóa ngoại và constraint.
3. Tự nghĩ dữ liệu giả trong đầu cho khớp logic nghiệp vụ.
4. Gõ tay từng dòng lệnh `INSERT INTO`.
5. Execute script trên SQL Server.
6. Nếu bị lỗi foreign key hoặc check constraint, quay lại sửa data và chạy lại.

### Bottleneck

Bước gõ tay dữ liệu cho các bảng có ràng buộc phức tạp là nút thắt chính. Dev phải liên tục nhớ ID nào đã tồn tại ở bảng nào để insert đúng thứ tự cha trước, con sau.

### Impact

Làm chậm tiến độ test API. Dữ liệu giả tạo bằng tay thường quá đơn giản, không test hết được các trường hợp góc của logic code, dẫn đến việc bỏ lọt bug lên môi trường thật.

### Success metric

Giảm thời gian tạo 1000 dòng mock data từ 30-45 phút xuống dưới 5 phút. Tỷ lệ insert không lỗi foreign key đạt 100% trên test database.

### Non-AI alternative

Dùng Mockaroo hoặc thư viện Faker. Nhược điểm là khó cấu hình dữ liệu có logic nghiệp vụ cao, ví dụ ngày checkout phải lớn hơn ngày checkin, tổng tiền phải khớp số lượng và đơn giá.

### AI hypothesis

Cung cấp schema hoặc file DDL cho AI Agent. AI phân tích cấu trúc bảng, nhận diện khóa ngoại, suy luận thứ tự insert và sinh file `.sql` chứa dữ liệu giả có ngữ cảnh nghiệp vụ. Backend Dev vẫn review file SQL trước khi chạy vào test database.

### Phán đoán ban đầu

AI Agent.

### Draft current workflow

![Card 3 current workflow](./01-individual-problem-scan-workflow-card-3-current.svg)

```text
CURRENT STATE - 40 phút

[1 Mở schema DB: 5']
→ [2 Xác định PK/FK/constraint: 5']
→ [3 Tự nghĩ dữ liệu giả: 10']
→ [4 Gõ từng dòng INSERT INTO: 15']  <-- bottleneck
→ [5 Execute + sửa lỗi FK/check constraint: 5']
```

### Draft future workflow

![Card 3 future workflow](./01-individual-problem-scan-workflow-card-3-future.svg)

```text
FUTURE STATE - 5 phút

[1 Cung cấp schema/DDL cho AI Agent: 1']
→ [2 Agent phân tích PK/FK/constraint: 1']
→ [3 Agent sinh file .sql đúng thứ tự cha trước, con sau: 1']
→ [4 Backend Dev review file SQL: 1']  <-- human boundary
→ [5 Execute trên test database: 1']

Fallback: Agent sinh sai ràng buộc → Dev sửa file .sql thủ công hoặc dùng Mockaroo/Faker cho phần dữ liệu đơn giản.
```

---

## 6. Chọn card muốn pitch nhất

### Card tôi muốn pitch nhất

**Problem Card #1 - Phân tích nguyên nhân gốc rễ từ system logs.**

### Vì sao

Tôi chọn card này vì workflow rõ ràng nhất: từ lúc hệ thống báo lỗi 500, Backend Dev tải log, đọc log, tìm nguyên nhân, sửa code và deploy bản vá. Nút thắt cổ chai rất cụ thể là bước đọc log thủ công trong hàng ngàn dòng log, tốn khoảng 25 phút và dễ bỏ sót thông tin quan trọng.

Bài toán này có impact rõ vì nếu rút ngắn thời gian tìm root cause thì có thể giảm downtime của hệ thống. Đây cũng là bài toán phù hợp với AI Workflow: AI hỗ trợ lọc log, tóm tắt nguyên nhân và gợi ý hướng kiểm tra, nhưng con người vẫn giữ quyền review, sửa code và deploy.

### Câu hỏi tôi muốn nhóm challenge

Liệu bài toán phân tích system logs có thật sự cần AI không, hay chỉ cần dùng rule-based filtering, regex, ELK Stack hoặc Datadog là đủ để giảm thời gian debug?

---

## 7. Nếu dùng AI ở phase này

### Prompt phản biện

```text
Đây là Problem Card của tôi:

Problem Card #1 - Phân tích nguyên nhân gốc rễ từ system logs

Bài toán một câu:
Mỗi khi web app bị lỗi 500, Backend Dev mất trung bình hơn 40 phút để kéo file log về và dò tìm thủ công trong hàng ngàn dòng log để tìm ra nguyên nhân gốc rễ, làm kéo dài thời gian hệ thống chết.

Actor:
Backend Developer hoặc System Admin chịu trách nhiệm trực hệ thống và fix bug.

Current workflow:
1. Nhận cảnh báo lỗi từ hệ thống.
2. Truy cập server và tải file log thô về máy.
3. Cuộn tay, dùng Ctrl + F tìm keyword như Exception, Error, Timeout.
4. Tự ghép chuỗi logic giữa nhiều dòng log để hiểu lỗi.
5. Tra cứu cách xử lý trên Google hoặc StackOverflow.
6. Sửa code và deploy bản vá.

Bottleneck:
Bước đọc, lọc nhiễu và phân tích log thô bằng mắt người là nút thắt chính. Bước này tốn khoảng 25 phút và rất dễ bỏ sót dòng log quan trọng.

Impact:
Mất khoảng 42 phút downtime cho mỗi lỗi. Tần suất xảy ra khoảng 2-4 lần/tuần. Thời gian hệ thống chết ảnh hưởng trực tiếp đến trải nghiệm người dùng và làm gián đoạn luồng công việc của các team dùng API.

Success metric:
Giảm tổng thời gian xử lý sự cố từ khoảng 42 phút xuống dưới 15 phút. Tỷ lệ AI gợi ý đúng nhóm nguyên nhân hoặc đúng hướng kiểm tra đạt trên 80% ở phase đầu.

Non-AI alternative:
Dùng ELK Stack, Datadog hoặc regex để filter log nhanh hơn. Tuy nhiên cách này chủ yếu giúp tìm log nhanh, chưa giải quyết tốt phần tóm tắt nguyên nhân bằng ngôn ngữ dễ hiểu và gợi ý hướng kiểm tra cho Dev.

AI hypothesis:
AI Workflow có thể tự động trích xuất dòng log chứa lỗi, phân tích chuỗi sự kiện, tóm tắt root cause bằng tiếng Việt và gợi ý file code/API/query SQL cần kiểm tra. Backend Dev vẫn là người review và quyết định sửa code.

Hãy đóng vai skeptical product manager và phản biện:
1. Actor có đủ cụ thể không?
2. Workflow có thật không?
3. Bottleneck có rõ chưa?
4. Metric có đo được không?
5. Rule/process fix đã đủ chưa?
6. Tôi có đang nhảy sang Agent quá sớm không?

Trả lời ngắn, tập trung vào điểm yếu.
```

### Phản biện mẫu từ góc nhìn skeptical product manager

1. **Actor chưa đủ cụ thể:** "Backend Dev hoặc System Admin" vẫn hơi rộng. Nên chọn rõ người dùng đầu tiên, ví dụ Backend Dev đang trực lỗi production hoặc backend lead của nhóm đồ án.
2. **Workflow có vẻ thật nhưng cần bằng chứng hơn:** Nên có ví dụ loại lỗi 500 thường gặp như database timeout, null reference, lỗi connection string hoặc query sai.
3. **Bottleneck rõ nhưng cần đo lại:** Bạn nói bước đọc log mất 25 phút, nhưng cần chỉ rõ đo từ đâu: một lần debug gần nhất, trung bình nhiều lần hay ước lượng.
4. **Metric đo được nhưng hơi tham vọng:** "Root cause đúng" là khái niệm khó đo. Nên bắt đầu bằng metric dễ hơn như AI đưa đúng top 3 hướng kiểm tra trong 80% case.
5. **Rule/process fix có thể đã đủ ở phase đầu:** Nếu log có format ổn định, regex + dashboard log có thể giảm nhiều thời gian mà chưa cần AI. AI nên tập trung vào phần tóm tắt và giải thích lỗi.
6. **Chưa nên gọi là Agent quá sớm:** Phase đầu nên gọi là AI Workflow hoặc AI Log Assistant, vì AI chưa tự hành động, chưa tự sửa code và chưa tự deploy.

---

## 8. Kết luận ngắn

Sau khi scan 10 problems, tôi chọn **Phân tích nguyên nhân gốc rễ từ system logs** làm problem muốn pitch nhất. Đây là bài toán có workflow rõ, bottleneck cụ thể, impact đo được và có ranh giới AI tương đối an toàn: AI hỗ trợ phân tích log, nhưng Backend Dev vẫn là người review, sửa code và deploy.

## Self-check

- [x] Có ít nhất 5 problems từ trải nghiệm thật.
- [x] Mỗi problem có actor và dấu hiệu thật.
- [x] Có top 3 Problem Cards.
- [x] Mỗi card có current workflow và future workflow dạng text.
- [x] Workflow có thời gian từng bước.
- [x] Có chỉ ra bottleneck.
- [x] Có success metric đo được.
- [x] Có non-AI alternative.
- [x] Có human boundary và fallback nếu dùng AI.
- [x] Có card muốn pitch nhất và câu hỏi muốn nhóm challenge.
- [x] Có prompt phản biện nếu dùng AI ở Phase 2.
