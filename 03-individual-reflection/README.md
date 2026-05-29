# BÁO CÁO CÁ NHÂN - GIAI ĐOẠN PHẢN TƯ (INDIVIDUAL REFLECTION)

## 1. Tôi đã tham gia vào phần nào?

| Hoạt động | Tôi đã làm gì? | Kết quả / ảnh hưởng |
| :--- | :--- | :--- |
| **Scan cá nhân** | Quét và phân tích 10 vấn đề, chuẩn bị kỹ đồ thị Mermaid cho bài toán "Phân tích Root Cause từ System Logs". | Cung cấp góc nhìn nặng về kỹ thuật hạ tầng và tư duy giảm thiểu Downtime cho nhóm. |
| **Pitch Problem Card** | Trình bày bài toán Phân tích Log. Thuyết phục nhóm về tính thực tế và Impact của nó trong vận hành thực tế. | Nhóm đánh giá cao khâu phân tích Bottleneck, nhưng nhận ra bài toán khó demo trong phạm vi lab do thiếu data log chuẩn. |
| **Challenge bài của bạn khác** | Đặt câu hỏi về tính khả thi của bài "Paper Summarization": *Nếu dùng ChatPDF thì có gì khác biệt so với thị trường?* | Giúp nhóm loại bỏ các ý tưởng đã có sẵn công cụ giải quyết triệt để (như ChatPDF, SciSummary). |
| **Gom trùng / cluster** | Hỗ trợ nhóm phân loại các ý tưởng thành 4 nhóm cốt lõi (Tóm tắt, Xử lý data, Giám sát, Truyền thông). | Tạo ra bức tranh tổng thể để dễ dàng ra quyết định chốt Candidate. |
| **Chọn candidate problem** | Đồng ý nhượng bộ bài toán Log của mình để vote cho bài "Tổng hợp kiến thức Course+Note+GitHub". | Đạt được sự đồng thuận nhanh chóng. Chốt được bài toán thực tiễn sát với nỗi đau học thuật của cả nhóm. |
| **Validation / research** | Trực tiếp tìm hiểu giới hạn của NotebookLM và GitHub Copilot. | Rút ra kết luận: Cần một Workflow kết hợp cả PDF (slide) và Text (code) thay vì dùng RAG phức tạp. |
| **Workflow nhóm** | Đóng góp định hình ranh giới (Boundary) và điểm Fallback cho hệ thống AI. | Đảm bảo Workflow không bị "ảo tưởng": Học viên BẮT BUỘC phải review và chạy thử code chứ không được tin 100% vào note AI sinh ra. |
| **Problem Statement** | Chuốt lại phần Success Metric sao cho đo lường được bằng thời gian và chất lượng đầu ra. | Metric được chốt rõ ràng: "Giảm xuống dưới 35 phút và trình bày lại được cho mentor trong 3 phút". |
| **Rule / Workflow / Agent** | Phản biện việc dùng Agent. Đề xuất giữ ở mức Workflow. | Tránh cho nhóm bị "sa lầy" vào việc thiết kế một hệ thống tự trị quá sức trong thời gian ngắn. |
| **Decision** | Cùng nhóm thống nhất quyết định "Go với scope nhỏ" (Pilot với 1 chủ đề bài học có sẵn slide và code). | Tạo ra một kế hoạch hành động an toàn, có điểm dừng (Exit/Rollback) rõ ràng. |

---

## 2. Bảng dùng AI trong reflection

| Phase | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai/hời hợt ở đâu? | Tôi sửa gì bằng nhận định của mình? |
| :--- | :--- | :--- | :--- | :--- |
| **Scan** | Mở rộng ý tưởng từ trải nghiệm cá nhân thành danh sách 10 vấn đề có cấu trúc. | Format bảng Markdown cực kỳ nhanh và gọn gàng. | Đưa ra vài ý tưởng quá viển vông (AI tự fix bug DB). | Gạch bỏ các ý tưởng vi phạm ranh giới hệ thống, chỉ giữ lại ý tưởng thiết thực. |
| **Problem Card** | Tạo code đồ thị Mermaid cho Current và Future state. | Mã code chuẩn xác, render mượt mà trên GitHub/VS Code. | Thiếu các bước phòng hờ rủi ro (Fallback). | Tự tay code thêm luồng nét đứt "Báo đỏ để Dev tự xử lý" vào luồng Future-state. |
| **Workflow** | Dùng AI để phác thảo các bước kết nối giữa Notion, GitHub và Slide bài giảng. | Nêu ra được sự đứt gãy giữa toán học và code rất chuẩn xác. | AI định đề xuất làm hệ thống RAG tự động hoàn toàn. | Kéo luồng về dạng Workflow đơn giản: Nạp file tĩnh -> Sinh note -> Người dùng review. |
| **Research** | Tìm điểm yếu của các công cụ như NotebookLM khi xử lý code. | Cung cấp thông tin tổng quan tốt về tính năng của các tool. | AI hay nói chung chung kiểu "NotebookLM rất tốt". | Nhấn mạnh việc tool này không liên kết thẳng được với cấu trúc file code trên GitHub. |
| **Problem Statement** | Dùng AI soi lỗi PS v0 để tìm chỗ hở. | Phát hiện ra phần Boundary còn lỏng lẻo. | Gợi ý sửa Boundary bằng những từ ngữ quá học thuật. | Viết lại bằng ngôn ngữ sinh viên: "AI không học hộ, học viên phải tự review". |
| **Decision** | Tham khảo ý kiến so sánh giữa Workflow và Agent cho bài toán này. | Đưa ra bảng so sánh rủi ro rất trực quan. | Đôi khi AI vẫn ưu ái Agent vì nghe nó "ngầu" hơn. | Kiên quyết chọn Workflow vì dữ liệu đầu vào là tĩnh (slide và file code). |

---

## 3. Reflection câu hỏi mở

**Tôi học được gì khi nghe top 3 problems của các bạn khác?**
Tôi nhận ra rằng một "vấn đề tốt" không nhất thiết phải là một vấn đề đao to búa lớn về mặt hạ tầng hệ thống (như phân tích Log hay tối ưu Database). Đôi khi, nỗi đau hàng ngày, gần gũi nhất (như việc loay hoay ánh xạ công thức toán trong slide AI với code thực hành) lại là bài toán có sức ảnh hưởng lớn nhất và dễ dàng đồng cảm nhất đối với cả nhóm.

**Nhóm có lúc nào bị solution-first không?**
Có. Giai đoạn đầu khi mới chốt bài toán học tập, nhóm đã vẽ ra viễn cảnh xây dựng một hệ thống RAG (Retrieval-Augmented Generation) kết hợp với Agent để tự động crawl toàn bộ GitHub và tự làm slide. Rất may, sau khi bám sát nguyên tắc "Workflow trước", nhóm nhận ra làm vậy là over-engineering (phức tạp hóa vấn đề không cần thiết).

**Tôi có thay đổi ý kiến sau khi bị challenge không?**
Có. Lúc đầu tôi rất "cố chấp" bảo vệ bài toán Phân tích Log của mình vì cấu trúc luồng của nó rất đẹp và rõ ràng. Tuy nhiên, khi các bạn chỉ ra rằng bài toán đó thiếu dữ liệu (dataset) để test thực tế trong khuôn khổ phòng lab, tôi đã bị thuyết phục hoàn toàn và vui vẻ chuyển sang đóng góp xây dựng luồng Workflow cho bài toán học thuật của nhóm.

**Tôi đóng góp gì thật sự vào artifact cuối?**
Bằng nền tảng tư duy của một người làm Backend/Hệ thống, tôi mang khái niệm "Ranh giới" (Boundary) và "Fallback" (Kế hoạch dự phòng) áp đặt chặt chẽ vào quy trình sinh Note học tập của AI. Tôi kiên quyết thêm bước "Học viên phải review và chạy thử code" để đảm bảo AI chỉ đóng vai trò Trợ lý, không làm mất đi tính chủ động học tập của con người.

**Điều khó nhất khi viết Problem Statement là gì?**
Đó là việc gọi tên chính xác "Bottleneck". Ban đầu nhóm chỉ viết chung chung là "Tốn thời gian học". Sau nhiều lần bóc tách, chúng tôi mới định nghĩa được chính xác điểm nghẽn vật lý là: "Sự đứt gãy trong quá trình đối chiếu thủ công giữa ngôn ngữ toán học (slide) và ngôn ngữ lập trình (code)".

**Nếu làm lại, tôi sẽ challenge nhóm mạnh hơn ở điểm nào?**
Tôi sẽ yêu cầu nhóm làm rõ hơn nữa về "Định dạng đầu ra" của AI. Việc sinh ra Markdown Note là tốt, nhưng làm sao để kiểm chứng AI không bị "ảo tưởng" (hallucinate) khi ánh xạ một công thức toán xác suất phức tạp vào hàm code Python? Chúng ta cần một phương pháp đo lường độ chính xác (Accuracy metric) chặt chẽ hơn.