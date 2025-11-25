### Semaphore là gì? 

**Semaphore** = cái “cờ” hoặc “chìa khóa” để điều phối xem task nào được phép dùng tài nguyên chung tại một thời điểm.

Có 2 loại chính:

| Loại                  | Tên đầy đủ               | Giá trị ban đầu | Dùng để làm gì?                                                                 |
|-----------------------|--------------------------|------------------|------------------------------------------------------------------------------------|
| Binary Semaphore      | Nhị phân (0 hoặc 1)      | 0 hoặc 1         | Báo hiệu sự kiện (ISR → task), bảo vệ tài nguyên chỉ 1 task dùng được            |
| Counting Semaphore    | Đếm được (0 → N)         | Bất kỳ số nào    | Quản lý nhiều tài nguyên giống nhau (ví dụ: 5 buffer trống, 3 kết nối WiFi…)      |

Trong bài này dùng **Binary Semaphore** (phổ biến nhất trong thực tế).

### Cơ chế hoạt động 
Ban đầu: Semaphore = 1 (có chìa khóa)
Task nào gọi osSemaphoreWait() trước → lấy được chìa khóa → Semaphore = 0
Các task khác gọi osSemaphoreWait() → bị BLOCKED (ngủ) cho đến khi có task Release
Khi task đang giữ chìa khóa gọi osSemaphoreRelease() → Semaphore = 1 → đánh thức task đang chờ có priority cao nhất
