# BÀI 3: ĐỌC HIỂU, DÒ LỖI & TÁI CẤU TRÚC MÃ NGUỒN

## 1. Giải thích vì sao Prompt cũ thất bại

### Prompt cũ

```text
Tìm lỗi và sửa code giúp tôi.
```

### Phân tích

Prompt trên không cung cấp bất kỳ thông tin nào về **ngữ cảnh nghiệp vụ (Business Context)** hoặc **luật nghiệp vụ (Business Rule)**. AI chỉ có thể dựa vào cú pháp và cấu trúc mã nguồn để phân tích.

Trong trường hợp này, đoạn code:

```java
if (order.getTotalAmount() > 500000)
```

không hề sai về mặt cú pháp hay ngôn ngữ Java. Toán tử `>` hoàn toàn hợp lệ nên AI khó có cơ sở để xác định đây là lỗi.

Do không biết yêu cầu nghiệp vụ là:

> **Đơn hàng có giá trị từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.**

AI thường sẽ:

- tập trung vào việc tối ưu cú pháp;
- refactor if-else thành toán tử ba ngôi;
- đổi tên biến;
- làm đẹp code.

Trong khi đó, lỗi thực sự nằm ở **logic nghiệp vụ** chứ không phải lỗi lập trình.

Vì vậy, nếu không cung cấp Business Rule, AI rất dễ bỏ sót lỗi toán tử `>` cần được thay bằng `>=`.

---

# 2. Prompt nâng cao

````text
Đóng vai Senior Java Developer và Business Analyst có kinh nghiệm phát triển hệ thống E-commerce.

## Mục tiêu

Đọc hiểu đoạn mã dưới đây, đối chiếu với Business Rule và tìm tất cả lỗi logic nghiệp vụ.

## Ngữ cảnh

Đây là chức năng kiểm tra điều kiện miễn phí vận chuyển (Freeship) của hệ thống TechShop.

Hiện khách hàng đang phản ánh rằng những đơn hàng đúng 500.000 VNĐ vẫn bị tính phí vận chuyển.

## Business Rule

- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng nhỏ hơn 500.000 VNĐ sẽ phải trả phí vận chuyển.

## Yêu cầu

1. So sánh Business Rule với mã nguồn.
2. Chỉ rõ nếu có lỗi logic.
3. Giải thích nguyên nhân gây lỗi.
4. Sửa đúng lỗi logic.
5. Refactor toàn bộ hàm theo chuẩn Clean Code.
6. Loại bỏ các khối if-else dư thừa nếu có thể.
7. Không thay đổi nghiệp vụ ngoài việc sửa lỗi.

## Định dạng đầu ra

- Phần 1: Liệt kê lỗi phát hiện được.
- Phần 2: Giải thích nguyên nhân.
- Phần 3: Trả về mã nguồn Java sau khi Refactor trong một Java code block.

Đây là đoạn mã:

public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}