# Phân tích

Trong mã nguồn hiện tại, việc chèn thủ công lệnh `System.currentTimeMillis()` 
vào từng phương thức để đo thời gian thực thi đã vi phạm các nguyên tắc thiết kế sau:

1. **Separation of Concerns (Tách biệt mối quan tâm)**
    - Logic nghiệp vụ (xử lý giao dịch) bị trộn lẫn với logic kỹ thuật (đo hiệu năng).
    - Làm cho code khó đọc và khó bảo trì.

2. **DRY - Don't Repeat Yourself**
    - Đoạn code đo thời gian được lặp lại ở nhiều phương thức.
    - Nếu muốn thay đổi cách đo, phải sửa ở tất cả các nơi.

3. **Code Tangling**
    - Logic phụ trợ (logging, đo thời gian) chen ngang vào logic chính, gây rối rắm.

 Giải pháp: Sử dụng **Aspect-Oriented Programming (AOP)** để tách riêng phần đo hiệu năng 
 ra khỏi business logic. Nhờ đó, code gọn gàng, dễ bảo trì và mở rộng.
