解释 Trajectory、Event、Replay 三者之间的关系:
Event: 事件，最小的原子单位，记录多轮交互中的单步发生
Trajectory:由同一个任务按时间顺序产生的 events: list[Event] 组成，并附带任务级结果元数据：status（running、success、failed、truncated）和 reward（数值或 None）。
replay：负责把内存中的 Trajectory 持久化与还原（save_trajectory / load_trajectory），再过滤掉不可训练轨迹后，将 events 拼接并右侧填充为定长训练样本（input_ids、attention_mask、loss_mask）。


为什么 Tool Token 的 Attention Mask 为 1，而 Loss Mask 为 0：
因为“模型要看见它”和“模型要学着生成它”是两件不同的事：
Attention Mask = 1（必须看见）：
Tool Token 是真实存在的上下文信息（Observation），不是右侧补齐的无意义 <pad>。
在前向传播时，模型后续的 assistant 回复必须依赖工具返回的结果（比如 add 返回的 8、multiply 返回的 16）才能做出下一步决策，因此 Attention Mask 必须为 1。
Loss Mask = 0（不要去预测/模仿它）：
Tool Token 是外部环境或工具函数产生的，不是语言模型自己生成的动作。
如果把它的 Loss Mask 设为 1，反向传播就会强迫模型去“背诵”或拟合外部 API/工具的输出内容，浪费模型容量且破坏策略梯度（RL）中“只对策略自身动作求对数概率梯度”的假设。

工具异常、重试上限、Cancellation 与 Agent 终止条件
工具异常：在 ToolRegistry 中区分 unknown_tool、validation_error（参数 Schema 不符）和 execution_error（运行期异常）。
只有瞬时故障（如 ConnectionError、TimeoutError）才允许重试；确定性错误（如 ValueError、参数格式错）直接失败，不无意义重试。
重试上限：最大总尝试次数 = 1（首次） + max_retries。
Agent 终止条件（4 类常见出口）：
正常完成：模型输出 final_answer，经 Verifier 核对正确（status="success", reward=1.0）。
答案错误：模型输出 final_answer，经 Verifier 核对错误（status="failed", reward=0.0）。
步数超限熔断：模型生成次数 steps >= max_steps（status="truncated", reward=None），防止 GENERATING <-> TOOL 死循环。
不可恢复异常：工具执行失败、LLM 调用异常或收到外部取消信号（终止并返回 reward=None 或向上传播取消）。


PPO 为什么需要固定 old_log_probs，以及旧轨迹为什么不能无限重复使用
![alt text](image.png)