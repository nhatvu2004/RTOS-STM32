

### Event Group là gì? 

**Event Group** = **1 biến 24-bit** (trên Cortex-M) dùng để **quản lý nhiều sự kiện độc lập cùng lúc** thay vì phải tạo 24 cái Binary Semaphore!

→ Là “vũ khí bí mật” của dân nhúng khi hệ thống có nhiều điều kiện cần theo dõi:  
GSM kết nối – GPS fix – LoRa sẵn sàng – Nút bấm – Cảm biến lỗi – WiFi OK – v.v…

### Tại sao phải dùng Event Group? (anh Ba nhấn mạnh)

| Cách cũ (dùng Semaphore)                         | Cách mới (Event Group – bài này)                     |
|---------------------------------------------------|-------------------------------------------------------|
| Cần 5 sự kiện → phải tạo 5 Binary Semaphore       | Chỉ cần 1 Event Group 24 bit → quản lý tới 24 sự kiện |
| Task phải kiểm tra từng semaphore                 | Task chỉ cần `xEventGroupWaitBits()` 1 lần           |
| Tốn RAM + Flash + khó đọc code                    | Tiết kiệm RAM, code sạch, dễ bảo trì                 |
| Dễ nhầm lẫn, khó debug                            | Rõ ràng, nhìn phát biết đang chờ cái gì              |

→ Công ty thật: **có từ 3 sự kiện trở lên → bắt buộc dùng Event Group!**

### Cơ chế hoạt động – đúng 100% file Word

```c
#define EVENT_GSM_READY   (1UL << 0)   // bit 0
#define EVENT_GPS_FIX     (1UL << 1)   // bit 1
#define EVENT_LORA_OK     (1UL << 2)   // bit 2
// ... tối đa 24 bit