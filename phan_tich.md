# Phân tích bài toán đo hiệu năng

Việc chèn trực tiếp code đo thời gian bằng `System.currentTimeMillis()` vào trong từng phương thức nghiệp vụ vi phạm nguyên tắc thiết kế **Separation of Concerns - Tách biệt mối quan tâm**.

Trong bài toán này, phương thức `processPayment()` có nhiệm vụ chính là xử lý nghiệp vụ giao dịch thanh toán. Tuy nhiên, code đo thời gian thực thi lại được viết trực tiếp bên trong phương thức này.

Điều đó làm cho một phương thức phải xử lý nhiều trách nhiệm khác nhau:

- Xử lý nghiệp vụ thanh toán.
- Đo thời gian thực thi.
- Ghi log hiệu năng.

Cách làm này gây ra hiện tượng **Code Tangling**, nghĩa là code nghiệp vụ bị trộn lẫn với code phụ trợ như logging, security, transaction, đo hiệu năng.

Ngoài ra, nếu nhiều phương thức trong hệ thống đều cần đo thời gian, lập trình viên phải lặp lại đoạn code:

```java
long startTime = System.currentTimeMillis();
long endTime = System.currentTimeMillis();
System.out.println(...);