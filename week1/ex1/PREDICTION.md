# Dự đoán — Week 1 / Ex1

> **Commit file này TRƯỚC khi nạp chương trình lần đầu.** Report sẽ phải giải thích
> mọi chỗ dự đoán lệch so đo. Dự đoán sai không bị trừ điểm; dự đoán sau khi đo thì bị.

`student_id`: __2413497__    Ngày/giờ commit: ______

1. Chu kỳ LED tôi sẽ đo được: __~82__ ms (`BLINK_PERIOD_MS` = __83__ ms)
2. Sai số giữa chu kỳ đo được và `BLINK_PERIOD_MS`: __~1__ ms. Vì sao? <br>
_Vì task sử dụng `vTaskDelay` để thực hiện delay, nhận tham số truyền vào là `xTicksToDelay`, tức là truyền số Tick vào thay vì số ms, thời gian ms phải được quy đổi về Tick. Vì file cấu hình đã cho `configTICK_RATE_HZ 1000` nên 1 Tick = 1 ms, chu kỳ nháy led là 83 ms, nên chân Led đảo sau 41.5 ms (`BLINK_PERIOD_MS/2`), giá trị này không nguyên, nên khi đổi sang Tick, lấy 41 ms quy đổi thành 41 Tick, chênh lệch 0.5 ms, trong 1 chu kỳ là 41*2=82 ms, chênh 1 ms._
3. Nếu để HAL timebase ở lại SysTick, điều gì sẽ xảy ra khi `vTaskDelay()` được gọi?
   (chọn và giải thích: chạy bình thường / treo / tick sai nhịp / hard fault) <br>
   _Chọn: **chạy bình thường**. Trong chương trình có 2 bộ đếm thời gian riêng_
   |--|HAL|FreeRTOS|
   |--|--|--|
   |Biến đếm|`uwTick`|`xTickCount`|
   |Hàm tăng|`HAL_IncTick()`|`xTaskIncrementTick()`, được hàm `xPortSysTickHandler` gọi|
   |Hàm sử dụng|`HAL_Delay()`, timeout của HAL|`vTaskDelay()`|

   _Nhưng `SysTick` chỉ có 1 bộ đếm, 1 mức ưu tiên và 1 handler. Cả hai đều lấy nhịp từ SysTick, nhưng vector table chỉ có 1 `SysTick_Handler`, khi giao cho Kernel bằng cách cấu hình trong file `FreeRTOSConfig.h`, `#define xPortSysTickHandler SysTick_Handler`, mỗi khi SysTick xong một chu kỳ, `SysTick_Handler()` được gọi (hay chính là  `xPortSysTickHandler()`), `vTaskDelay()` chạy đúng theo Tick cấu hình của Kernel, không phải Tick của HAL, còn `HAL_Delay()` bị treo do không có gì gọi `HAL_IncTick()`._

4. `BRINGUP_STACK_WORDS` = __96__ words = __384__ bytes. Task này có đủ không? Vì sao? <br>
_Task này đủ. Khi chuyển ngữ cảnh, 16 thanh ghi được lưu vào Stack của Task, chiếm 64 bytes, còn lại 320 bytes. Task chỉ gọi `HAL_GPIO_TogglePin()` và `vTaskDelay()`, không có mảng lớn hay đệ quy,...nên không tràn Stack. Sẽ kiểm chứng bằng `uxTaskGetStackHighWaterMark()`._
5. Trước khi map handler, linker sẽ báo lỗi gì (đoạn nguyên văn thông báo): <br>
_Sau khi map 3 handler cho kernel, linker báo lỗi:_
```bash
/usr/lib/gcc/arm-none-eabi/13.2.1/../../../arm-none-eabi/bin/ld: CMakeFiles/week1_ex1.dir/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c.obj: in function `SVC_Handler':
/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c:230: multiple definition of `SVC_Handler'; CMakeFiles/week1_ex1.dir/Core/Src/stm32f1xx_it.c.obj:/home/tintran/intern-261-rtos-course-easy/template/week1/ex1/Core/Src/stm32f1xx_it.c:146: first defined here
/usr/lib/gcc/arm-none-eabi/13.2.1/../../../arm-none-eabi/bin/ld: CMakeFiles/week1_ex1.dir/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c.obj: in function `PendSV_Handler':
/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c:460: multiple definition of `PendSV_Handler'; CMakeFiles/week1_ex1.dir/Core/Src/stm32f1xx_it.c.obj:/home/tintran/intern-261-rtos-course-easy/template/week1/ex1/Core/Src/stm32f1xx_it.c:172: first defined here
/usr/lib/gcc/arm-none-eabi/13.2.1/../../../arm-none-eabi/bin/ld: CMakeFiles/week1_ex1.dir/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c.obj: in function `SysTick_Handler':
/home/tintran/intern-261-rtos-course-easy/third_party/FreeRTOS-Kernel/portable/GCC/ARM_CM3/port.c:494: multiple definition of `SysTick_Handler'; CMakeFiles/week1_ex1.dir/Core/Src/stm32f1xx_it.c.obj:/home/tintran/intern-261-rtos-course-easy/template/week1/ex1/Core/Src/stm32f1xx_it.c:185: first defined here
```
_Do cả trong `port.c` của FreeRTOS và `stm32f1xx_it.c` đều định nghĩa các hàm `SVC_Handler`, `PendSV_Handler`, `SysTick_Handler`, dẫn đến lỗi `multiple definition`. Chỉnh sửa bằng cách bỏ các hàm này trong `stm32f1xx_it.c` hoặc thành tắt sinh code 3 handler trong CubeMX (NVIC → Code generation), giao hoàn toàn các Handler này cho Kernel._