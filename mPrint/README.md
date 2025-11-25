# UART_Printf_Float – In số thực kiểu printf qua UART + Hướng dẫn dùng Hercules

Bài này là bài “gốc” mình dùng làm console cho toàn bộ series STM32 + FreeRTOS sau này.  
Không RTOS, chỉ bare-metal thuần.

### Kết quả khi nạp xong
Mở app **Hercules SETUP** (hoặc Tera Term, Putty đều được) sẽ thấy in liên tục 2 dòng/giây:
HOC CUNG ANHBA 1.666600
HOC CUNG ANHBA 1.666600
### Cách mở Hercules xem log (cách mình dùng hàng ngày)
1. Mở Hercules → tab Serial  
2. Chọn đúng COM của USB-TTL  
3. Baudrate: **115200**, Data: **8 bit**, Parity: **none**, Stop: **1**, Handshake: **No handshake**  
4. Nhấn **Open**  
5. Nhấn **Clear** cho sạch màn hình → thấy dòng chữ “HOC CUNG ANHBA …” chạy liên tục là thành công!

### Hàm chính mình viết – copy thoải mái về sau
```c
char buff[40];
void mPrint(const char* format, ...)
{
    for(uint8_t i=0; i<40; i++) buff[i]=0;   // xóa buffer
    va_list args;
    va_start(args, format);
    vsnprintf(buff, sizeof(buff), format, args);
    va_end(args);
    HAL_UART_Transmit(&huart1, (uint8_t*)buff, strlen(buff), 1000);
}