# Task_Basic – Lý thuyết Task trong RTOS 

### Task là gì? 
**Task** (còn gọi là Thread) là **đơn vị công việc độc lập nhỏ nhất** mà RTOS quản lý.  
Mỗi task giống như một chương trình con có vòng while(1) riêng, có stack riêng, có trạng thái riêng và được RTOS “đánh thức – ngủ – chạy” theo lịch.

Trong STM32 chỉ có **1 core Cortex-M3** → tại **một thời điểm chỉ 1 task được chạy thật**, nhưng nhờ scheduler cắt lát cực nhanh nên mình thấy chúng chạy “song song”.

### 4 trạng thái chính của Task (cơ bản nhất – có trong mọi RTOS)
| Trạng thái    | Tiếng Anh     | Ý nghĩa thực tế                                                                 |
|---------------|---------------|-----------------------------------------------------------------------------------|
| Đang chạy     | RUNNING      | CPU đang thực thi chính task này                                                  |
| Sẵn sàng      | READY         | Đã sẵn sàng chạy, chỉ chờ CPU rảnh hoặc task đang chạy nhường/bị block           |
| Bị block      | BLOCKED       | Đang chờ gì đó: osDelay, queue, semaphore, osDelay, v.v…                        |
| Tạm dừng      | SUSPENDED     | Bị treo hoàn toàn, phải có hàm vTaskResume() mới chạy lại được                   |

### Độ ưu tiên (Priority) – cái quan trọng nhất!
- Mỗi task được gán 1 mức ưu tiên khi tạo (số càng lớn → ưu tiên càng cao)
- Trong FreeRTOS CMSIS-RTOS V2:
  - 1 = thấp nhất
  - 2, 3, 4… càng cao càng mạnh
  - osPriorityHigh = 4, osPriorityRealtime = 6 (cao nhất thường dùng)

**Quy tắc vàng**:  
**CPU lúc nào cũng thuộc về task có ưu tiên cao nhất đang ở trạng thái READY.**

Nếu task ưu tiên cao đang BLOCKED → CPU mới nhường cho task ưu tiên thấp hơn.

### Ví dụ thực tế trong code bài này
```c
osThreadDef(task01, StartTask01, osPriorityAboveNormal, 0, 128);  // ưu tiên 3
osThreadDef(task02, StartTask02, osPriorityNormal,       0, 128);  // ưu tiên 2