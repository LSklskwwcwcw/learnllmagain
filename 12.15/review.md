ray remote task:不需要维护状态，每次调用完销毁临时变量，不保留记忆，调度器可以分配其至任意空闲worker节点，任务依赖的上下文必须通过参数显式序列化传入
actor：有状态，其实例化后独占一个常驻worker，在内存中持续维护状态，其内部按单线程顺序队列，数据传递时只需要加载一次大对象


ray.get：传入单个objectRef或列表时，主进程会死等所有传入的任务全部完成，然后按顺序一次性返回所有结果，但因此，一旦有某任务耗时极长，则影响整个主进程
ray.wait:只要refs池中有任意num_returns个任务完成，立刻唤醒主进程返回列表，因此其可以先选择跑的快的任务处理，消除了等待浪费问题


actor为何长期占用资源以及如何处理：普通的 Remote Task 执行结束的瞬间就会把占用的 CPU/GPU 归还给集群；而 Actor 一旦通过 Cls.remote() 创建，它申请的 @ray.remote(num_cpus=1, num_gpus=...) 资源槽位就会被永久锁定，直到程序彻底结束。
必须调用kill来终止进程并释放资源槽

asyncio.gather(*coros)（并发聚合）：
把多个协程同时注册进事件循环并发执行，总耗时取决于最慢的那个协程（而不是累加耗时），并严格按传入顺序返回结果列表。

asyncio.wait_for(coro, timeout=...)（单任务超时熔断）：
为单个协程套上时间上限。一旦超时，事件循环会自动向内部协程发送 CancelledError 取消执行，并向外部抛出 asyncio.TimeoutError，防止个别无响应的接口永久占住连接池。

异常隔离（return_exceptions=True + 逐个超时包装）：
默认情况下，gather 中只要有 1 个任务抛异常（或超时），整个 gather 就会直接崩溃中断，导致其他正常运行的任务结果全部丢失。
标准工程隔离写法：先用 asyncio.wait_for(c, timeout=5.0) 给每个子任务单独套上超时保护，再传给 asyncio.gather(*wrapped_tasks, return_exceptions=True)。这样单个任务超时或报错时，异常对象会作为普通元素落在返回列表里，完全不波及其他并发任务，外层遍历结果时用 isinstance(res, Exception) 分类记录即可。



grpo的detach：组内相对优势advantage作为策略梯度损失，如果可微分的奖励模型或与当前策略共享了计算图，则必须对优势执行detach

grpo的全零mask：对于每个loss的求掩码来说，如果某条采样生成的回答长度为0，则completion会变为全零向量，从而前向计算会污染，整个网络都会变为NAN

PPO 固定 old_log_probs 的原因：
同一批采样数据在 PPO 中要反复切分 Mini-batch 更新多轮；如果 old_log_probs 跟着每次梯度下降一起变，那么 $r_t(\theta)$ 会永远恒等于 1.0，clip(r_t, 1-ε, 1+ε) 裁剪保护机制彻底失效，策略更新步幅失控直接导致模型训崩。