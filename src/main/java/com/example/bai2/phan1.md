# Phân tích vấn đề chặn hành động bằng ngoại lệ

## Tại sao chỉ in log trong @Before Advice không thể ngăn chặn phương thức gốc?
- `@Before` Advice chạy **trước** khi phương thức gốc thực thi, nhưng nó
**không có quyền kiểm soát luồng** sau đó.
- Nếu chỉ gọi `System.out.println`, chương trình vẫn tiếp tục chạy phương thức 
- gốc → logic thêm sản phẩm vẫn thực hiện.
- Đây là vi phạm nguyên tắc **Security by Enforcement**: hệ thống phải chặn 
- hành động trái phép, không chỉ cảnh báo.
- Giải pháp: phải **ném ngoại lệ** (RuntimeException hoặc AccessDeniedException) 
ngắt luồng ngay lập tức, khiến phương thức gốc không được thực thi.

## Kết luận
- In log chỉ mang tính thông báo, không có tác dụng ngăn chặn.
- Muốn chặn hành động, cần ném ngoại lệ trong Advice.
