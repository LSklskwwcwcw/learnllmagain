event loop:其运行在单线程，维护就绪列表和IO监听列表，挑出准备好的任务往下执行，遇到等待网络或者磁盘IO的任务时，就切换其他就绪任务来执行

async:定义协程函数（Coroutine Function），其只返回协程对象，并不执行内容

TASK:通过async把协程对象包装成task，注册进入event loop来执行，成为task才能执行

await：在async内部使用，后面跟着可等待对象


asyncio.gather：并发调度，内部自动把传入的所有协程同时包装成多个 Task 注册进 Event Loop，只要遇到 await I/O 就立刻交叉切换。

await:循环逐个 await,每次循环先启动第 1 个协程并死等它完成，结束后才创建并启动第 2 个，事件循环里同一时刻只有 1 个活跃任务。按循环遍历顺序依次追加。


ppo的old_log_probs固定机制：
因为其代表历史采样概率，属于常量，无需被优化
且同一批采样数据在ppo中会复用多个epoch，不能每次都跟着改变，否则永远不变


Asyncio解决单进程内的IO并发，但Ray需要解决跨服务器，以及多核多GPU
Asyncio：活动范围永远被锁死在一台机器的内存和显卡里。当单机内存装不下数据集，或者单个模型推理需要 8 张 GPU 时，Asyncio 无能为力。
Ray：天生的分布式调度器。在代码层面只需要写 @ray.remote，Driver 就可以透明地把 Worker A 调度到 1 号服务器，把 Worker B 调度到 2 号服务器的特定 GPU 上，并自动处理跨节点的零拷贝共享内存传输。
用 Ray 在多台服务器上拉起几十个独立 GPU Worker 进程并行跑模型；而在每个 Worker 进程内部，再用 Asyncio 并发处理上百条异步请求，把单卡吞吐量压榨到极限。

