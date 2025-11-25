# Message Queue vs Mail Queue 

### Bảng so sánh 

| Tính năng                     | Message Queue                          | Mail Queue (dùng thật 99%)                          |
|-------------------------------|----------------------------------------|------------------------------------------------------|
| Tạo queue                     | `osMessageQDef(name, depth, uint32_t)` | `osMailQDef(name, depth, struct_name)`              |
| Handle                        | `osMessageQId`                         | `osMailQId`                                          |
| Gửi dữ liệu                   | `osMessagePut(handle, value, timeout)` | `osMailAlloc` → điền → `osMailPut`                   |
| Nhận dữ liệu                  | `osMessageGet` → `evt.value.v`         | `osMailGet` → `evt.value.p` (con trỏ)                |
| Giải phóng bộ nhớ             | Không cần                              | **BẮT BUỘC** `osMailFree(handle, pointer)`         |
| Dữ liệu truyền được           | Chỉ số (uint32_t)                      | Struct, mảng, gói tin to tuỳ ý                       |
| Tốn RAM & tốc độ              | Copy → chậm + tốn RAM                  | Truyền con trỏ → nhanh + tiết kiệm                   |
| Dùng khi                      | Gửi flag, lệnh ON/OFF, số nhỏ          | Gửi dữ liệu cảm biến, package, config, LoRa frame…  |

### Code đầy đủ 

```c
typedef struct {
    uint32_t header;
    float    temp;
    uint16_t humi;
    uint8_t  cnt;
} sensor_data_t;

// ──────────────────────────────────────────────
// 1. Tạo Mail Queue 
osMailQDef(mailQ, 10, sensor_data_t);           // tối đa 10 mail cùng lúc
mailQHandle = osMailCreate(osMailQ(mailQ), NULL);

// ──────────────────────────────────────────────
// 2. Task gửi (Producer)
sensor_data_t *pkt = osMailAlloc(mailQHandle, 100);   // xin 1 ô nhớ
if(pkt != NULL) {
    pkt->header = 0xA5A5;
    pkt->temp   = 36.6f + (test_cnt * 0.1f);
    pkt->humi   = 65;
    pkt->cnt++;
    osMailPut(mailQHandle, pkt);
}

// ──────────────────────────────────────────────
// 3. Task nhận (Consumer)
osEvent evt = osMailGet(mailQHandle, osWaitForever);
if(evt.status == osEventMail) {
    sensor_data_t *r = (sensor_data_t*)evt.value.p;
    mPrint("Temp=%.1f°C  Humi=%d%%  cnt=%d\r\n", r->temp, r->humi, r->cnt);
    osMailFree(mailQHandle, r);        // QUÊN CÁI NÀY LÀ CHẾT HẾT!
}