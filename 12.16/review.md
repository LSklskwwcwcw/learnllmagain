agentloopmanager:上层调度与监控器，主要负责批量任务生命周期的总控。其主要批量派发协程来管理整个批次的调度与饱序聚合
mockagent：其作为底层执行器，负责单一职责的原子任务算子，模拟非阻塞异步等待


semaphore在外，waitfor在内时，任务必须先抢到信号量令牌（进入真正执行态）后，才开启计时器和超时倒计时。排队等待时间不计入执行超时，严格区分了“队列拥堵延迟”与“任务自身执行卡死”，避免高并发批量提交时排在队尾的正常任务被冤枉判为 timeout。

waitfor在外，semaphore在内时，任务刚进入排队队列就开始倒计时。一旦并发度较低（如 max_concurrency=2）而批次较大，排在后面的任务还没轮到执行许可就已经触发超时取消，导致吞吐量雪崩与误报。

异常发生后 active_count 恢复与 Ray 资源占用检查
异常发生后 active_count（或信号量令牌）如何确保正确恢复，使用 async with self.semaphore: 上下文管理器时，无论是正常 return、触发 asyncio.TimeoutError、业务代码抛出 RuntimeError 还是外部触发 CancelledError，Python 的 __aexit__ 都会保证无条件释放信号量令牌（计数器 +1），绝不会发生信号量泄漏导致后续任务永久死锁。

前未验收的 Ray 资源占用问题（防资源泄漏与挂起）：
逻辑资源配置（@ray.remote(num_cpus=..., num_gpus=...)）：若不显式声明，默认每个 Task 占用 1 个 CPU；若申请的 num_cpus 或 num_gpus 超过集群单节点可用总量，任务会一直处于 PENDING 挂起状态，不会报错但永远不执行（需检查 ray.cluster_resources() 与 ray.available_resources()）。

有限状态机：
![alt text](image.png)

