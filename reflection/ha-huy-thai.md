# Reflection — Hà Huy Thái

Mã học viên: **2A202603682** · Nhóm: Vinnovators · Lớp: L3A

1. **Vai trò + phần mình làm (trỏ tới file / commit):**

   Tôi phụ trách phần review, bằng chứng pain và mô phỏng chi phí theo phân công trong [TEAMS.md](../TEAMS.md).
   Tôi dùng AI hỗ trợ chuẩn bị [luồng nhập review](../crawl/reviews.py), [câu hỏi khảo sát](../evidence/survey/questions.md), thu menu ShopeeFood và bổ sung tọa độ cho 150 quán.
   Kết quả gồm [4.308 dòng món](../data/processed/shopee_menu.csv), khoảng cách từ VinUni và [mô phỏng 50 phiên](../cost/simulate-1-summary.md); review thật và phỏng vấn vẫn còn thiếu.

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**

   Tôi dùng Codex hỗ trợ đọc repo, viết script thu dữ liệu, nối menu vào UI và kiểm tra token qua API usage.
   Tôi phải yêu cầu bổ sung menu từng món, phân biệt giá online với giá gốc và tính khoảng cách theo đúng mốc VinUni thay vì tâm từng khu vực.
   Tôi học được rằng cần kiểm tra nguồn và dữ liệu đầu ra; có menu không đồng nghĩa có review, còn dữ liệu chưa thu được phải ghi rõ là thiếu.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**

   Ở câu B01 trong [eval/run-3.csv](../eval/run-3.csv), Bún Bò Huế Cố Đô được kỳ vọng là `local` nhưng hệ thống trả `unsure` vì có 0 review.
   Câu này cho thấy dữ liệu menu, địa chỉ chưa đủ để đáp ứng điều kiện kiểm chứng của luồng AI hiện tại.
   Tôi rút ra rằng cần bổ sung bằng chứng có nguồn và đối chiếu nhãn chuẩn; không sửa expected hay tự tạo review chỉ để tăng điểm đánh giá.
