# STM32_RTOS – FreeRTOS trên STM32

Repo này mình để dành học và thực hành FreeRTOS trên STM32 (chủ yếu là Blue Pill F103C8T6).  
Dùng CubeMX sinh clock + ngoại vi bình thường, còn phần FreeRTOS thì bật tay.

### Những thứ chính sẽ có trong repo
GỒM LÝ THUYẾT VÀ CẢ SOURCE THỰC HÀNH
- Task cơ bản, priority, trạng thái task  
- Scheduler, context switch, tick  
- Memory management
- Message Queue, Mail Queue  
- Binary Semaphore, Counting Semaphore  
- Context Switching
- Mutex + priority inheritance  
- Event Groups  
- Một số bài nhỏ kết hợp queue + semaphore + mutex thực tế  

### Cách build & nạp (giống nhau hết các bài)
1. Mở file .ioc → CubeMX → bật FREERTOS (CMSIS_RTOS_V2 + Heap_4 là được) → Generate  
2. Mở project trong CubeIDE hoặc Keil  
3. Build → nạp bằng ST-Link
4. Mở terminal Hercules 115200 xem log (UART2 – PA2)
