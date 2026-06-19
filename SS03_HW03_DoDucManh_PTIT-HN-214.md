# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## 1. Phân tích lý do thất bại của Prompt thô

Prompt:

```text
Code này có chạy được không?
```

Prompt trên thất bại vì quá ngắn và không cung cấp đủ ngữ cảnh cho AI.

Các vấn đề chính:

### Thiếu Role (Vai trò)

Prompt không yêu cầu AI đóng vai trò QA Engineer hoặc Tester nên AI thường chỉ đánh giá ở mức cú pháp thay vì tìm lỗi biên.

### Thiếu Goal (Mục tiêu)

Người dùng chỉ hỏi "có chạy được không", vì vậy AI thường tập trung vào việc mã nguồn có biên dịch được hay không thay vì kiểm tra độ an toàn và tính đúng đắn.

### Thiếu Context (Ngữ cảnh)

Prompt không yêu cầu AI xem xét các trường hợp:

- numbers = null
- numbers.isEmpty()
- dữ liệu bất thường

Do đó AI dễ bỏ qua các tình huống lỗi thực tế.

### Thiếu Constraint (Ràng buộc)

Không yêu cầu:

- Tìm lỗi logic
- Phân tích edge case
- Đề xuất bản sửa lỗi
- Sinh test case

Nên AI chỉ trả lời ở mức tổng quát.

### Thiếu Format (Định dạng đầu ra)

Không quy định AI phải:

- Liệt kê lỗi
- Giải thích nguyên nhân
- Viết lại mã nguồn
- Tạo JUnit Test

=> Kết quả nhận được thường hời hợt và không phát hiện được lỗi tiềm ẩn.

---

## 2. Prompt tối ưu mới

```text
Role:
Bạn là một QA Engineer và Java Code Reviewer nhiều kinh nghiệm.

Goal:
Hãy kiểm tra đoạn mã Java dưới đây, tìm tất cả lỗi logic, lỗi runtime và các trường hợp biên có thể làm chương trình gặp sự cố.

Context:
Đây là hàm tính giá trị trung bình của danh sách số nguyên.

Constraint:
- Phân tích cả lỗi cú pháp, lỗi logic và lỗi runtime.
- Phải xem xét các trường hợp:
  + numbers == null
  + numbers.isEmpty()
  + danh sách chỉ có 1 phần tử
  + danh sách có nhiều phần tử
- Chỉ rõ loại Exception có thể xảy ra.
- Sinh lại mã nguồn Java đã sửa lỗi hoàn chỉnh.
- Sinh JUnit 5 test case để kiểm thử các trường hợp biên.
- Giải thích ngắn gọn từng thay đổi.

Format:
Trả lời theo thứ tự:
1. Danh sách lỗi phát hiện được.
2. Mã nguồn Java đã sửa.
3. JUnit Test Case.
4. Giải thích.

Code cần kiểm tra:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

---

## 3. Mã nguồn Java đã sửa lỗi

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được null");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được rỗng");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

---

## 4. JUnit 5 Test Case

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(
                        Collections.emptyList())
        );
    }

    @Test
    void shouldReturnCorrectAverageForOneElement() {

        double result =
                AverageCalculator.calculateAverage(
                        Collections.singletonList(10));

        assertEquals(10.0, result);
    }

    @Test
    void shouldReturnCorrectAverageForMultipleElements() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(10, 20, 30));

        assertEquals(20.0, result);
    }

    @Test
    void shouldReturnCorrectAverageForNegativeNumbers() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(-10, -20, -30));

        assertEquals(-20.0, result);
    }
}
```

---

## Giải thích

Sau khi sửa, chương trình đã xử lý được các trường hợp biên quan trọng:

- `numbers == null` → ném `IllegalArgumentException`.
- `numbers.isEmpty()` → ném `IllegalArgumentException`.
- Danh sách có 1 phần tử → tính đúng trung bình.
- Danh sách nhiều phần tử → hoạt động bình thường.
- Có bộ JUnit Test để xác minh tất cả các tình huống quan trọng.

Nhờ sử dụng Prompt đầy đủ 5 thành phần (Role, Goal, Context, Constraint, Format), AI có thể phát hiện lỗi logic và sinh ra giải pháp hoàn chỉnh thay vì chỉ đánh giá cú pháp như prompt ban đầu.