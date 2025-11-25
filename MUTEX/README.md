### Mutex là gì? 

**Mutex** = **Mutual Exclusion** = “Loại trừ lẫn nhau”  
Là **Binary Semaphore có thêm 2 tính năng cực kỳ quan trọng**:

| Tính năng                     | Binary Semaphore         | Mutex (bài này)                                   |
|-------------------------------|--------------------------|----------------------------------------------------|
| Ownership (quyền sở hữu)      | Không có                 | Có – chỉ task nào Wait thành công mới được Release |
| Priority Inheritance          | Không                    | Có – tự động nâng priority của task thấp để tránh Priority Inversion |
| Release từ ISR                | Được                     | Không được (lỗi compile)                           |
| Dùng để làm gì?               | Báo hiệu sự kiện         | Bảo vệ tài nguyên chia sẻ (UART, I2C, Flash, biến toàn cục…) |

→ Trong dự án thật: **bảo vệ tài nguyên → 100% dùng Mutex**, không dùng Binary Semaphore!

### Priority Inheritance – cái hay nhất, anh Ba nhấn 10 lần trong Word

Tình huống chết người nếu không có Priority Inheritance:
Task High (priority 4) → cần in UART
Task Low  (priority 1) → đang giữ UART
Task Medium (priority 2) → chạy liên tục không nhường
→ Task High bị treo dù priority cao nhất → hệ thống chậm, thậm chí miss deadline!

Mutex giải quyết bằng **Priority Inheritance**:

Task Low đang giữ Mutex → FreeRTOS tự động nâng priority của nó lên = Task High (4)
Task Medium dù priority 2 → vẫn bị Task Low (tạm thời priority 4) cướp CPU
Task Low trả Mutex → priority trở lại 1
Task High vào ngay → hệ thống phản hồi nhanh như mong muốn