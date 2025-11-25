# Memory_Management – Lý thuyết Heap_1 → Heap_5 trong FreeRTOS

Đây là phần **cực kỳ quan trọng** mà anh Ba dành nguyên 1 buổi giảng riêng trong file Word:  
**Memory Management** = cách FreeRTOS cấp phát bộ nhớ động cho Queue, Mail Queue, Task stack, TCB…

Nếu chọn sai Heap → dự án chết chắc: tràn RAM, treo cứng, reset liên tục!

### 5 loại Heap trong FreeRTOS (bảng siêu dễ nhớ – đúng y Word)

| Heap   | Tên chính thức       | Có free()? | Đặc điểm nổi bật                                                                 | Công ty dùng? |
|--------|----------------------|------------|-----------------------------------------------------------------------------------|---------------|
| Heap_1 | Deterministic        | Không      | Chỉ malloc, không free → đơn giản nhất, dùng cho hệ thống không tạo/xóa task     | Hiếm          |
| Heap_2 | Simple               | Có         | Có free nhưng **không gộp vùng nhớ** → dễ bị phân mảnh                          | Không dùng    |
| Heap_3 | Standard C library   | Có         | Dùng malloc/free của C → an toàn thread                                          | Không dùng    |
| **Heap_4** | **Most used**    | **Có**     | **Có gộp vùng nhớ + chống phân mảnh + hỗ trợ tốt nhất** → DÙNG THẬT 99% CÔNG TY | DÙNG THẬT  |
| Heap_5 | Multi-region        | Có         | Hỗ trợ cấp phát ở nhiều vùng RAM khác nhau (internal RAM + external RAM)        | Dùng khi RAM lớn (F7, H7) |

**DÙNG NGAY HEAP_4 VÀ QUÊN HẾT CÁI KHÁC ĐI!**

### Tại sao Heap_4 là “vua” trong STM32?

| Tính năng của Heap_4                          | Lợi ích thực tế trên STM32F103/F4                        |
|-----------------------------------------------|------------------------------------------------------------|
| Có cơ chế **gộp vùng nhớ tự do**              | Dùng lâu không bị phân mảnh → không tràn heap              |
| Hỗ trợ `pvPortMalloc()` + `vPortFree()`      | Dùng thoải mái cho Mail Queue, tạo task động               |
| Tối ưu tốc độ + kích thước code              | Flash ít hơn Heap_5, chạy nhanh hơn Heap_3                 |
| Hoạt động ổn định trên RAM 20KB–128KB         | Phù hợp hoàn hảo Blue Pill, Nucleo F4, dự án công nghiệp   |

### Cấu hình Heap_4 trong CubeMX (chỉ 2 click)

1. Mở `.ioc` → Middleware → FREERTOS  
2. Memory Management scheme → chọn **Heap_4**  
3. Total Heap Size → để **15 KB** (F103) hoặc **30–50 KB** (F4)  
4. Generate code → xong!

### Code minh hoạ thực tế (bài Mail Queue dùng Heap_4)

```c
// Mỗi lần gửi mail → xin bộ nhớ từ Heap_4
DATA_Typedef *pkt = osMailAlloc(mailQHandle, 100);   // ← pvPortMalloc()
if(pkt != NULL) {
    // điền dữ liệu...
    osMailPut(mailQHandle, pkt);
}

// Nhận xong → trả bộ nhớ về Heap_4
osMailFree(mailQHandle, pkt);   // ← vPortFree() → không trả = tràn heap!