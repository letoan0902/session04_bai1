# BÀI 1: Phân tích và lựa chọn prompt tối ưu hóa mã nguồn

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tối ưu nhất vì mô tả rõ vai trò của AI, mục tiêu tái cấu trúc, ngữ cảnh cần xử lý, các ràng buộc kỹ thuật và định dạng kết quả mong muốn. Nhờ đó, AI có đủ thông tin để tạo ra mã nguồn đúng trọng tâm, dễ kiểm tra và hạn chế nguy cơ làm thay đổi nghiệp vụ cũ.

## 2. Phân tích theo 5 thành phần của Prompt

| Thành phần | Nội dung thể hiện trong phương án B | Ý nghĩa |
|---|---|---|
| Vai trò | "Hãy đóng vai trò là một Java Senior Developer" | Định hướng AI phân tích và tái cấu trúc mã theo góc nhìn của một lập trình viên Java có kinh nghiệm. |
| Mục tiêu | "Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp ... thành các câu lệnh điều kiện bảo vệ" | Nêu chính xác việc cần làm, không chỉ yêu cầu chung chung là làm cho mã đẹp hơn. |
| Ngữ cảnh | Chỉ rõ lớp `DiscountService`, logic rẽ nhánh lồng nhau và đoạn mã nguồn được cung cấp kèm prompt | Giúp AI hiểu đối tượng cần sửa, nguyên nhân cần tái cấu trúc và phạm vi của bài toán. |
| Ràng buộc | Giữ nguyên logic nghiệp vụ, không đổi kiểu dữ liệu đầu vào/đầu ra và sử dụng Java 11 | Ngăn AI tự ý thay đổi chữ ký phương thức, công thức chiết khấu hoặc dùng tính năng không tương thích. |
| Định dạng | Khối mã Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt | Làm đầu ra rõ ràng, có thể đọc, kiểm tra và sử dụng ngay. |

## 3. Vì sao phương án B tối ưu nhất

Phương án B xác định rõ kỹ thuật phải sử dụng là `guard clauses` hoặc trả về sớm. Đây là yêu cầu quan trọng vì mục tiêu của bài không phải viết ngắn bằng mọi giá mà là làm phẳng các nhánh điều kiện, giảm độ sâu lồng nhau và tăng khả năng bảo trì.

Prompt cũng yêu cầu giữ nguyên logic nghiệp vụ. Vì vậy, các mức chiết khấu vẫn phải được bảo toàn:

- Khách VIP, số tiền không lớn hơn 1.000: chiết khấu 15%.
- Khách VIP, số tiền lớn hơn 1.000 và là ngày lễ: chiết khấu 25%.
- Khách VIP, số tiền lớn hơn 1.000 và không phải ngày lễ: chiết khấu 20%.
- Khách thường, số tiền không lớn hơn 500: không có chiết khấu.
- Khách thường, số tiền lớn hơn 500 và là ngày lễ: chiết khấu 10%.
- Khách thường, số tiền lớn hơn 500 và không phải ngày lễ: chiết khấu 5%.

Việc quy định Java 11 và giữ nguyên kiểu dữ liệu đầu vào/đầu ra còn giúp kết quả phù hợp với dự án hiện có, tránh tạo thêm chi phí chuyển đổi hoặc lỗi tương thích.

## 4. Minh họa kết quả tái cấu trúc phù hợp

```java
public class DiscountService {

    public double calculateDiscount(String type, double amount, boolean isHoliday) {
        boolean isVip = type.equals("VIP");

        if (isVip && amount <= 1000) {
            return amount * 0.15;
        }

        if (isVip && isHoliday) {
            return amount * 0.25;
        }

        if (isVip) {
            return amount * 0.20;
        }

        if (amount <= 500) {
            return 0;
        }

        if (isHoliday) {
            return amount * 0.10;
        }

        return amount * 0.05;
    }
}
```

Đoạn mã trên không còn các khối `if-else` lồng nhau sâu. Mỗi điều kiện xử lý một trường hợp cụ thể và trả kết quả ngay khi thỏa mãn, trong khi thứ tự và công thức tính chiết khấu vẫn giống mã ban đầu.

## 5. Lý do loại phương án A

Phương án A chỉ yêu cầu: "Tái cấu trúc code Java trên để nó đẹp hơn."

Các nhược điểm chính:

- Không chỉ định vai trò cho AI.
- Mục tiêu "đẹp hơn" mang tính chủ quan và không đo lường được.
- Không yêu cầu sử dụng `guard clauses`.
- Không có ràng buộc giữ nguyên nghiệp vụ và chữ ký phương thức.
- Không quy định phiên bản Java hoặc định dạng đầu ra.

AI có thể đổi tên, tách phương thức, dùng `switch`, thay đổi công thức hoặc chỉ chỉnh lại định dạng mà không giải quyết vấn đề lồng nhau. Vì vậy, kết quả khó dự đoán và khó đánh giá.

## 6. Lý do loại phương án C

Phương án C yêu cầu sử dụng Java Stream API và viết ngắn nhất có thể. Đây không phải công cụ phù hợp với logic rẽ nhánh đơn giản của bài toán.

Các nhược điểm và nguy cơ:

- Đi lệch mục tiêu sử dụng `guard clauses`.
- Stream API phù hợp hơn với xử lý tập hợp dữ liệu, không phù hợp để thay thế một chuỗi quy tắc điều kiện.
- Cố viết ngắn nhất có thể có thể làm mã khó đọc, trái với mục tiêu Clean Code.
- Không có ràng buộc giữ nguyên logic nghiệp vụ và kiểu đầu vào/đầu ra.
- Có nguy cơ tạo cấu trúc Stream phức tạp, lạm dụng API hoặc thay đổi thứ tự ưu tiên của các điều kiện.

Vì vậy, phương án C có thể làm mã trông ngắn hơn nhưng không chắc dễ hiểu hơn, đồng thời làm tăng nguy cơ sai logic.

## 7. Kết luận

Phương án B đáp ứng đầy đủ nhất cấu trúc 5 thành phần của một prompt tốt. Prompt này vừa cụ thể về kỹ thuật, vừa kiểm soát được phạm vi thay đổi và định dạng đầu ra, nên có khả năng cao tạo ra kết quả đúng nghiệp vụ, dễ đọc và dễ bảo trì.
