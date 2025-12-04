# Phân Tích Hiệu Năng Phát Hiện Deadlock: Phương Pháp Lai Ghép (Hybrid ILP + BDD/Search)

## 📊 Giới Thiệu

Dự án này thực hiện benchmark cho module **Deadlock Detection** trên mạng Petri. Thay vì duyệt không gian trạng thái ngay lập tức, chúng tôi áp dụng chiến lược **"Sàng lọc hai tầng" (Two-stage Filtering)**:

1.  **Tầng 1 (Structural Filtering - ILP):** Sử dụng Lập trình tuyến tính nguyên (Integer Linear Programming) để kiểm tra **điều kiện cần**. Nếu hệ phương trình vô nghiệm, mạng chắc chắn an toàn (Structurally Live).
2.  **Tầng 2 (Behavioral Verification):** Chỉ khi ILP cảnh báo nguy cơ (có nghiệm), hệ thống mới kích hoạt thuật toán duyệt trạng thái (BDD hoặc On-the-fly Search) để xác nhận **điều kiện đủ** và tìm trạng thái chết thực sự.

**Mục đích:** Giảm thiểu thời gian kiểm chứng cho các mạng an toàn và định vị chính xác trạng thái chết cho các mạng lỗi.

## 🧪 Quy Trình Thử Nghiệm

### Tập dữ liệu
Benchmark được thực hiện trên **17 file Petri Net (.pnml)** với kích thước và cấu trúc đa dạng (Song song, Triết gia ăn tối, Vòng tròn, v.v.).

### Các Thông Số Đo Lường
- **ILP Check:** Kết quả kiểm tra điều kiện cần (True/False).
- **Status:** Trạng thái cuối cùng (NO DEADLOCK / DEADLOCK FOUND).
- **Time:** Thời gian thực thi tổng cộng (giây).
- **Deadlock State:** Các Place chứa token gây ra khóa chết (nếu có).

## 📈 Phân Tích Kết Quả

### 1. Hiệu Quả Của Bộ Lọc ILP

ILP đã chứng minh hiệu suất tuyệt vời trong việc loại bỏ các trường hợp an toàn:

- **Tốc độ cực nhanh:** Với các mạng như `input.pnml`, `input10.pnml`, `mixed_stress.pnml`, `ring.pnml`, thời gian xử lý cực ngắn (**~0.0000s - 0.0060s**).
- **Độ chính xác:** ILP đã xác định chính xác **10/17** mạng là an toàn (NO DEADLOCK) ngay từ bước đầu, giúp hệ thống không phải tốn tài nguyên duyệt trạng thái.

### 2. Khả Năng Phát Hiện Deadlock Chính Xác

Đối với các mạng có ILP = True, thuật toán tìm kiếm đã định vị thành công trạng thái chết:

- **Dòng `large_parallel_XxY`:** Phát hiện deadlock nhất quán tại các vị trí tài nguyên chia sẻ (ví dụ: `['p0_s4', 'p1_s4', 'p2_s4', 'p3_s4']`).
- **input3.pnml & input4.pnml:** Phát hiện đúng các trạng thái kết thúc bất thường (ví dụ: `p_cancelled` hoặc trạng thái kẹt đơn hàng).

### 3. Case Study Điển Hình

#### **Case A: `mixed_stress.pnml` (15 Places, 20 Transitions)**
- **ILP Check:** `False` (Vô nghiệm)
- **Hành động:** Kết luận ngay "NO DEADLOCK".
- **Thời gian:** `0.0000s` 🚀
- **Ý nghĩa:** Tiết kiệm hàng ngàn phép toán so với việc chạy Reachability Graph.

#### **Case B: `large_parallel_5x5.pnml` (25 Places, 20 Transitions)**
- **ILP Check:** `True` (Có nghiệm) -> Cảnh báo nguy cơ.
- **Verification:** Chạy tìm kiếm và tìm thấy deadlock.
- **Kết quả:** `['p0_s4', 'p1_s4', 'p2_s4', 'p3_s4', 'p4_s4']`.
- **Thời gian:** `0.0020s`.

## 🎯 Kết Luận

Phương pháp lai ghép **ILP + Search** là giải pháp tối ưu cho bài toán Deadlock Detection:
1.  **Nhanh:** Loại bỏ ngay lập tức các mạng an toàn nhờ toán học đại số.
2.  **Chính xác:** Cung cấp phản ví dụ (Counter-example) cụ thể giúp kỹ sư sửa lỗi.
3.  **Hiệu quả:** Xử lý tốt cả các mạng có cấu trúc phức tạp mà không bị bùng nổ tổ hợp ở bước đầu.