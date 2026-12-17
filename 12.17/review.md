[PENDING]
    │
    │ (START)
    ▼
[GENERATING] ──────(FINAL_ANSWER / LIMIT_REACHED)──────► [END]
  │      ▲                                                 ▲
  │      │                                                 │
  │      │ (TOOL_COMPLETED)                                │ (FATAL_ERROR)
  │      │                                                 │
  ▼      │                                                 │
  [TOOL] ──────────────────────────────────────────────────┘
(由 TOOL_REQUESTED 进入)



由于generating和tool构成了一个有向环，这样，如果每次状态转换都符合要求，那么就会在这两个状态无限循环
max_steps的作用就是强制触发中断，使其跳出循环

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)
