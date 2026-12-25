ReAct 中 Action、Observation 与下一轮决策的关系:
react:本质是一个由环境反馈驱动的状态转移闭环：Decision (Action) -> Tool Execution -> Observation -> Next Decision。
observation:工具实际执行后返回的真实结果（包括成功数据或结构化错误信息），它会被作为 role="tool" 的新消息追加写入 messages 历史。
下一轮调用 llm.generate(messages) 时，模型并不是靠“硬编码计数”盲走，而是读取历史 Observation 中的动态事实（例如查到的价格 120、80 或上一步算出的总价 200）来决定下一步动作的参数和类型。
当环境返回错误 Observation 时，它也显式进入上下文，让模型有机会自主决定是重新查询、调整参数，还是达到 max_steps 后安全退出。


解释 ToolRegistry 与 Agent Loop 为什么需要解耦:
将工具注册分发（ToolRegistry）与循环编排（Agent Loop）拆成两个独立模块，主要有四个工程收益：
职责单一与易于维护：Agent Loop 只关心状态流转、调用时机、max_steps 截断和结果聚合；ToolRegistry 只关心工具查表、参数校验、安全执行（如禁用 eval()）和错误分类返回（unknown_tool、invalid_arguments、execution_error）。
可插拔与动态环境测试：像我们在验证动态决策时那样，不需要改动 ReActAgent 或 MockLLM 的一行代码，就能直接替换 ToolRegistry 里的知识库或工具实现，轻松完成多组对照测试和故障注入。
独立单测：可以在不启动整个 Agent 循环的情况下，单独对 ToolRegistry 做未知工具、缺参数、除零等边界测试。
安全隔离：模型只能通过 ToolRegistry 暴露的白名单接口与环境交互，无法越权执行任意代码。\

回顾 Timeout、Cancellation 与资源释放机制:
Timeout（超时熔断）：
通过 asyncio.wait_for(tool(*args, **kwargs), timeout=...) 为单次尝试设定时间上限，防止慢工具无限阻塞事件循环。
超时后抛出 TimeoutError（属于瞬时故障，可在 RetryPolicy 允许范围内退避重试）。
Cancellation（外部取消）：
由上层主动调用 task.cancel() 触发，抛出 asyncio.CancelledError。
执行器（ToolExecutor）必须显式 except asyncio.CancelledError: raise 直接向上传播，不能吞掉，也不能触发重试。
资源释放（try / finally）：
在长时间运行的异步工具中，网络连接、文件句柄等外部资源的清理逻辑必须放在 finally: 块中。
无论任务是正常完成、超时失败还是被外部 cancel() 中断，finally 都会被执行，确保资源安全回收。

复习 Replay、Loss Mask 和 PPO 旧轨迹问题:
![alt text](image.png)

