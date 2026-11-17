graph TD
  start[開始] --> check{条件判定}
  check -- Yes --> process1[処理1]
  check -- No --> process2[処理2]
  process1 -.-> note[補助的な説明]
  process2 ==> finish[終了]