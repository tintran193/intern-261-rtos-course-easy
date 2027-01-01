# Report — Week 1 / Ex1

`student_id`: __2413497__    Commit của PREDICTION.md: ______

## 1. Số đo
| Đại lượng | Giá trị |
|---|---|
| `BLINK_PERIOD_MS` (từ params.h) | __83 ms__ |
| Chu kỳ đo được — min |__81.95 ms__|
| Chu kỳ đo được — max |__82 ms__|
| Chu kỳ đo được — trung bình |__81.99 ms__|
| Sai số trung bình vs `BLINK_PERIOD_MS` |__1.01 ms__|
| `uxTaskGetStackHighWaterMark()` của bringup_task | __71 words__ |

_(*) Đọc bằng:_
```bash
 arm-none-eabi-nm build/Debug/week1_ex1.elf | grep stack_remaining
```
_Kết quả ra:_
```bash
20001174 B stack_remaining
```
_Thực hiện tiếp:_
```bash
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -r32 0x20001174 4
```
_Kết quả ra được:_
```bash
Reading 32-bit memory content
  Size          : 4 Bytes
  Address:      : 0x20001174
0x20001174 : 00000047
```
`0x47` Hex = 71 word, tức Stack còn trống ít nhất 71 word trên 96 word được cấp phát, Task chạy đủ với Stack này.

Ảnh PulseView (>= 10 chu kỳ, đọc được giá trị): `![](do_ex1.png)`
|Lần|Thời gian (ms)|
|--|--|
|1|81.95|
|2|82|
|3|82|
|4|82|
|5|82|
|6|81.95|
|7|82|
|8|82|
|9|82|
|10|82|

## 2. Ba handler của kernel
| Tên trong port ARM_CM3 | Tên trong vector table | Nhiệm vụ |
|---|---|---|
| `vPortSVCHandler` |`SVC_Handler` |Khởi tạo Scheduler, khôi phục ngữ cảnh Task đầu tiên. Handler nạp thanh ghi của Task đầu tiên từ stack của nó rồi nhảy vào chạy. Nó chỉ dùng lúc khởi động  |
| `xPortPendSVHandler` |`PendSV_Handler` |Chuyển ngữ cảnh giữa các Task. Nó lưu R4–R11 của task cũ (phần cứng đã tự lưu 8 thanh ghi còn lại), chọn task mới, rồi khôi phục. Nó có ưu tiên thấp nhất để không chen ngang ngắt khác. |
| `xPortSysTickHandler` |`SysTick_Handler` |Đếm tick, đánh thức task hết giờ chờ; và nếu cần đổi task thì đặt cờ PendSV.|

_SVC (1 lần) → chạy blink → blink gọi vTaskDelay → PendSV → idle
→ SysTick đếm 41 lần → PendSV → blink chạy lại_

Log lỗi link trước khi sửa (dán nguyên văn):

```bash
/usr/lib/gcc/arm-none-eabi/13.2.1/../../../arm-none-eabi/bin/ld: CMakeFiles/week1_ex1.dir/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c.obj: in function `SVC_Handler':
/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c:230: multiple definition of `SVC_Handler'; CMakeFiles/week1_ex1.dir/Core/Src/stm32f1xx_it.c.obj:/home/tintran/intern-261-rtos-course-easy/template/week1/ex1/Core/Src/stm32f1xx_it.c:146: first defined here
/usr/lib/gcc/arm-none-eabi/13.2.1/../../../arm-none-eabi/bin/ld: CMakeFiles/week1_ex1.dir/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c.obj: in function `PendSV_Handler':
/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c:460: multiple definition of `PendSV_Handler'; CMakeFiles/week1_ex1.dir/Core/Src/stm32f1xx_it.c.obj:/home/tintran/intern-261-rtos-course-easy/template/week1/ex1/Core/Src/stm32f1xx_it.c:172: first defined here
/usr/lib/gcc/arm-none-eabi/13.2.1/../../../arm-none-eabi/bin/ld: CMakeFiles/week1_ex1.dir/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c.obj: in function `SysTick_Handler':
/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c:494: multiple definition of `SysTick_Handler'; CMakeFiles/week1_ex1.dir/Core/Src/stm32f1xx_it.c.obj:/home/tintran/intern-261-rtos-course-easy/template/week1/ex1/Core/Src/stm32f1xx_it.c:185: first defined here
```

Cách sửa: <br>
_Map ba tên bằng `#define` trong `FreeRTOSConfig.h`, và xóa 3 handler này trong `stm32f1xx_it.c` hoặc tắt sinh code ba handler của CubeMX (NVIC → Code generation), sau đó build lại._

## 3. Tại sao HAL timebase phải sang TIM4
Phải trả lời được: `HAL_IncTick()` chạy ở đâu, `configKERNEL_INTERRUPT_PRIORITY`
ảnh hưởng gì đến nó, và `HAL_Delay()` / `vTaskDelay()` khác nhau chỗ nào. <br>
_1. SysTick chỉ có 1 Handler, và lúc này đã giao cho Kernel, không còn cho HAL nữa, nên HAL timebase phải chuyển sang TIM4. `HAL_IncTick()` tăng `uwTick`, là đồng hồ riêng của HAL, còn `SysTick` phục vụ đếm cho Kernel, hai đồng hồ tách nhau._<br>
_2. `configKERNEL_INTERRUPT_PRIORITY` là mức ưu tiên đanh cho các ngắt của chính Kernel (PendSV, SysTick)._ 

- Nếu HAL vẫn dùng SysTick, `HAL_Init()` đặt SysTick theo mức ưu tiên của HAL, nhưng khi `vTaskStartScheduler()` chạy, Kernel ghi đè thành mức của Kernel (ở đây là mức 15, mức thấp nhất), `HAL_IncTick()` nằm trong ngắt đó nên cũng bị hạ xuống mức 15, và bị mọi ngắt ưu tiên cao hơn trì hoãn. Ví dụ: Có một ngắt mức 5 gọi `HAL_Delay(10)`, hàm Delay này chờ `uwTick` tăng, nhưng SysTick lúc này ở mức 15 nên không thể chen ngang để tăng Tick được, `uwTick` đứng yên dẫn đến treo.

- Khi HAL dùng TIM4, macro không tác động gì đến `HAL_IncTick()`. Ưu tiên của TIM4 do HAL đặt riêng bằng `HAL_NVIC_SetPriority` (trong `stm32f1xx_hal_timebase_tim.c`).

=> Chuyển sang TIM4 thì ưu tiên của HAL tách khỏi kernel. (Port CM3 V11.1.0 tự đặt mức thấp nhất, không đọc macro này.)

_3. `HAL_Delay()` sử dụng cơ chế chờ bận, đếm bằng `uwTick`, làm CPU thực hiện vòng lặp chờ khi hàm chưa kết thúc. CÒn `vTaskDelay()` đưa Task vào trạng thái Blocked trong khoảng thời gian chờ, đếm bằng `xTickCount`, trong thời gian đó, scheduler cho phép CPU thực hiện các Task khác._

## 4. Lệch so với dự đoán
Với mỗi mục trong `PREDICTION.md` lệch so đo: lệch bao nhiêu, và **nguyên nhân vật lý**
(không được trả lời "do sai số"). <br>
|Mục| Dự đoán| Đo được| Lệch|
|--|--|--|--|
|Chu kỳ| 82 ms| 81,99 ms (min 81,95)| -0,01 ms (xa nhất −0,05 ms)|
|Sai số so với 83 ms| ~1 ms| 1,01 ms| +0,01 ms|
|Stack|	đủ|	còn 71/96 word hay dùng 25/96 word	|đúng|

_Nguyên nhân: 1 ms là 83 / 2 làm tròn xuống 41 tick. Phần 0,01 ms và 0.05 ms có thể do thạch anh trên board và clock của logic analyzer lệch nhau._

## 5. Câu hỏi đánh đổi
`configTICK_RATE_HZ` = 1000 trong bài này. Dựa vào số đo của **bạn**, nếu hạ xuống
100 Hz thì chu kỳ LED và sai số thay đổi thế nào? Trả lời bằng con số, không bằng lý thuyết. <br>
_Nếu hạ `configTICK_RATE_HZ = 100`, thì 1 Tick = 10 ms, chân led đảo sau mỗi 41.5 s, giá trị này không nguyên, vì một Tick là 10 ms nên lấy giá trị 40 ms để đổi sang Tick, ứng với 4 Tick, vậy thời gian một chu kỳ là 40*2=80 ms, lệch 3 ms so với `BLINK_PERIOD_MS` và 2ms so với dự đoán (82 ms)._

_Tiến hành đo lại để kiểm chứng: Sau khi tiến hành đo lại, chu kỳ LED đúng thật là 80 ms._
