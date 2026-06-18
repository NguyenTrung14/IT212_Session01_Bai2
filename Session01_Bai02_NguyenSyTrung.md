# Bài 2: Tối ưu Prompt

## Prompt sau khi tối ưu

```text
Hãy giải thích ngắn gọn logic nghiệp vụ của hàm Java sau, tập trung vào điều kiện rẽ nhánh và ý nghĩa giá trị trả về:

public class MemberCheck {
    public static String checkLevel(int points) {
        if (points >= 1000) {
            return "VIP";
        }
        return "Standard";
    }
}
```
## Phản hồi nhận được từ AI
````
Hàm checkLevel nhận vào số điểm tích lũy của khách hàng thông qua biến points.

Nếu points lớn hơn hoặc bằng 1000, hàm trả về "VIP", nghĩa là khách hàng đạt hạng thành viên VIP. Nếu points nhỏ hơn 1000, điều kiện không thỏa mãn nên hàm trả về "Standard", nghĩa là khách hàng chỉ thuộc hạng thành viên tiêu chuẩn.