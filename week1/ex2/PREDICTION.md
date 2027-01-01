# Dự đoán — Week 1 / Ex2

> **Commit TRƯỚC khi nạp chương trình.**

`student_id`: __2413497__    Ưu tiên của tôi: A=__2__ B=__4__ C=__1__

1. Bước 2 (`configUSE_PREEMPTION`=1, ưu tiên khác nhau): task nào chạy? task nào
   **không bao giờ** chạy? CPU share dự đoán: <br>

_Khi bật `configUSE_PREEMPTION`=1, cho phép Preemption, Task B luôn chạy, Task A, C không bao giờ chạy. Vì Task B có độ ưu tiên cao nhất, scheduler luôn ưu tiên thực thi, dùng busy-loop thuần túy mà không dùng `vTaskDelay()` nên không đưa Task B vào trạng thái Blocked để nhường CPU cho Task khác chạy. Task A và C Ready nhưng không được cấp CPU để chạy, dẫn đến Starvation._

   | Task | CPU share dự đoán (%) |
   |---|---|
   | A |**0%** |
   | B |**100%**|
   | C |**0%**|

2. Bước 3 (`configUSE_PREEMPTION`=0): dự đoán thay đổi gì so với bước 2? Vì sao? <br>

_Khi `configUSE_PREEMPTION` =0, tức là không cho phép Preemption, thì Task B vẫn luôn chạy trước, tức kết quả không thay đổi gì so với `configUSE_PREEMPTION`=1. Vì preemption cho phép một Task có độ ưu tiên cao hơn chen ngang một Task đang chạy, nhưng lúc bắt đầu lập lịch, scheduler đã thấy Task B có độ ưu tiên cao nhất vào cho nó chạy đầu tiên, busy-loop không dùng `vTaskDelay()` nên vẫn không có Task nào chen vào lúc Task B đang chạy, nên không có gì khiến scheduler chuyển sang task khác; các task cũng không gọi `taskYIELD()`._

3. Bước 4 (3 task cùng ưu tiên): time slice dự đoán = __1__ ms. Dựa vào đâu? <br>

_Khi 3 Task có cùng độ ưu tiên và cho phép preemption, scheduler cho phép chuyển task mà không cần block bằng cách preemption task đang chạy. Nếu `configUSE_TIME_SLICING` = 1, scheduler sẽ chạy luân phiên mỗi Task trong 1 Tick, ở đây 1 Tick = 1 ms nên time slice sẽ là 1 ms._

4. Bước 5: tôi sẽ sửa starvation bằng cách: __thêm vTaskDelay() cho Task A và B__ . Cách này đánh đổi gì? <br>

_Việc sử dụng `vTaskDelay()` cho 2 Task A và B cho phép Task C có cơ hội được thực thi khi cả 2 Task A và B rơi vào trạng thái Blocked. Đánh đổi là Task A và B không còn được dùng CPU liên tục, mỗi vòng chúng phải đợi đến Tick kế tiếp (tối đa 1 ms) để được chạy tiếp, nên thông lượng CPU cho Task A và B giảm và nhường bớt cho Task C. Task C không cần Delay vì không còn Task nào có độ ưu tiên thấp hơn nó._

5. Chân nào sẽ không bao giờ đổi trạng thái trên logic analyzer ở bước 2? __Chân PA1 (Task A) và chân PA6 (Task C)__
