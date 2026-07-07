# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt chung chung dạng *"Mã này bị lỗi gì?"* dễ làm AI bỏ qua lỗi logic biên vì các nguyên nhân sau:

1. **Mã nguồn đúng cú pháp (Syntax-correct):** Đoạn code trên hoàn toàn hợp lệ về mặt cú pháp Java và không hề bị cảnh báo lỗi từ trình biên dịch (compiler). AI thường có thói quen kiểm tra cú pháp trước và khi không thấy lỗi biên dịch sẽ dễ kết luận code chạy ổn định.
2. **Lỗi ngụy trang tinh vi (Visual Similarity):** Lỗi nằm ở điều kiện khởi chạy vòng lặp trong `int j = i;` thay vì `int j = i + 1;`. Đây là một lỗi đánh máy rất nhỏ về mặt ký tự nhưng thay đổi hoàn toàn logic. Nếu không có bộ testcase cụ thể ép buộc chạy từng bước, AI dễ dàng đọc lướt qua cấu trúc lặp lồng nhau thông thường và coi đây là thuật toán so sánh cặp chuẩn.
3. **Thiếu ca kiểm thử chỉ định (No Test Case Context):** Khi không được cung cấp một kịch bản dữ liệu đầu vào chạy thử có kết quả sai lệch (như mảng không trùng lặp nhưng vẫn ra kết quả), AI sẽ không tiến hành chạy "giả lập" (dry run) các luồng dữ liệu trong đầu, từ đó không phát hiện ra lỗi logic rẽ nhánh.

---

## 2. Nội dung Prompt tối ưu mới thiết kế

```text
Hãy đóng vai trò là một Chuyên gia Kiểm toán Mã nguồn (Code Auditor). Nhiệm vụ của bạn là kiểm tra và sửa lỗi logic cho hàm Java dưới đây.

Mã nguồn lỗi:
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

Hiện tại, hàm này đang gặp một lỗi logic nghiêm trọng. 
Ví dụ: Khi chạy thử nghiệm với mảng đầu vào không có phần tử trùng lặp là {1, 2, 3, 4}, hàm vẫn trả về kết quả là 1 (phần tử đầu tiên) thay vì null.

Yêu cầu đầu ra:
1. Giải thích nguyên nhân tại sao lỗi logic trên xảy ra khi chạy thuật toán hiện tại.
2. Viết lại mã nguồn Java của hàm `findDuplicate` đã được gỡ lỗi, đồng thời tối ưu hóa hiệu năng bằng cách sử dụng cấu trúc dữ liệu `HashSet` để đưa độ phức tạp thời gian từ O(N^2) xuống O(N).
```

---

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet do AI sinh ra

### Phản hồi từ AI:

> ### 1. Giải thích lỗi logic rẽ nhánh
> - **Nguyên nhân:** Lỗi nằm ở biểu thức khởi tạo của vòng lặp `for` bên trong: `int j = i`. 
> - **Hậu quả:** Khi `j` bắt đầu chạy từ `i`, ở ngay bước lặp đầu tiên của mỗi vòng ngoài (khi `j = i`), chương trình thực hiện so sánh phần tử tại vị trí `i` với chính nó: `arr[i] == arr[i]`. Điều kiện này luôn luôn trả về `true`.
> - Do đó, ngay trong lần lặp đầu tiên (`i = 0`, `j = 0`), biểu thức `arr[0] == arr[0]` được kích hoạt, hàm thực thi lệnh `return arr[0]` ngay lập tức. Điều này giải thích tại sao mảng `{1, 2, 3, 4}` (không trùng) vẫn trả về kết quả là `1`.

> ### 2. Giải pháp tối ưu hóa sử dụng `HashSet`
> - Để sửa lỗi và đồng thời tăng tốc thuật toán từ $O(N^2)$ (vòng lặp lồng nhau) xuống $O(N)$, chúng ta sử dụng cấu trúc dữ liệu **`HashSet`**. 
> - `HashSet` cho phép kiểm tra sự tồn tại của một phần tử với độ phức tạp thời gian trung bình là $O(1)$. Chúng ta duyệt qua mảng một lần, lưu các số đã gặp vào `Set`. Nếu gặp một số đã tồn tại trong `Set`, đó chính là số trùng lặp đầu tiên.

### Mã nguồn Java đã tối ưu:

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên trong mảng.
     * 
     * @param arr Mảng số nguyên đầu vào
     * @return Integer Phần tử trùng lặp đầu tiên tìm thấy, hoặc null nếu không có trùng lặp
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra điều kiện biên đầu vào
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Khởi tạo HashSet để lưu trữ các phần tử đã duyệt qua
        Set<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set, trả về ngay lập tức (phần tử trùng lặp đầu tiên)
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Thêm phần tử vào Set để theo dõi cho các vòng lặp sau
            seenNumbers.add(num);
        }

        // Trả về null nếu đã duyệt hết mảng mà không phát hiện phần tử trùng lặp nào
        return null;
    }
}
```
