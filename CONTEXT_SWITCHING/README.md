# Context_Switching – Lý thuyết Context Switching trong RTOS 

Đây là phần **cực kỳ quan trọng**
**Context Switching** chính là “linh hồn” giúp STM32 chỉ 1 core mà vẫn chạy được hàng chục task như thật song song.

### Context Switching là gì? 

**Context Switching** = Việc **lưu lại toàn bộ ngữ cảnh (context)** của task đang chạy → chuyển CPU sang chạy task khác → sau này quay lại đúng chỗ cũ như chưa từng bị ngắt.

Ngữ cảnh ở đây gồm những gì?

| Thanh ghi quan trọng | Ý nghĩa thực tế trên Cortex-M3 |
|----------------------|-------------------------------|
| **PC** (Program Counter) | Địa chỉ lệnh tiếp theo task đang chạy tới đâu |
| **SP** (Stack Pointer)   | Con trỏ stack của task – biết biến cục bộ, tham số hàm nằm ở đâu |
| R0–R3, R12           | Thanh ghi tham số, tạm |
| R4–R11               | Biến cục bộ được giữ trong thanh ghi |
| LR (R14)             | Link Register – biết quay lại đâu khi hàm con kết thúc |
| PSR                  | Cờ trạng thái (N, Z, C, V…) |

→ Tất cả được lưu vào **TCB** (Task Control Block) của task.

### Cơ chế chuyển task thực tế diễn ra thế nào? 

1. **SysTick** đập mỗi 1 ms (hoặc task gọi osDelay, hoặc có task ưu tiên cao hơn sẵn sàng)
2. SysTick gây ngắt → CPU nhảy vào hàm xử lý ngắt của FreeRTOS
3. FreeRTOS phát hiện “cần chuyển task” → kích hoạt **PendSV** (Pending Service Call) – ngắt có ưu tiên thấp nhất để không làm hỏng ngắt khác
4. Khi CPU rảnh (ra khỏi ngắt quan trọng), nó chạy **PendSV Handler**
5. Trong PendSV Handler xảy ra “phép màu”:

```c
// Đang chạy Task A
→ Lưu toàn bộ thanh ghi (R0-R3, R12, LR, PC, PSR) vào stack của Task A
→ Lưu SP hiện tại của Task A vào TCB_A
→ Lấy TCB của Task B (task sẽ chạy tiếp)
→ Đưa SP của Task B vào CPU
→ Phục hồi toàn bộ thanh ghi từ stack của Task B
→ CPU tiếp tục chạy đúng lệnh tiếp theo của Task B