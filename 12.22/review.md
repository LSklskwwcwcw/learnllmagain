Causal Mask、Attention Mask、Loss Mask 的区别:
Causal Mask: 主要作用在前向传播，为了放置当前位置窥探未来的token，保证自回归生成的单向性
Attention Mask：主要发生在前向传播的self-attention内部，为了区分真实token与右侧补齐的pad token，防止注意力分配到无意义的占位符上
Loss Mask：发生在反向传播，决定哪些位置参与梯度更新


GRPO 的 detach、全零 Mask，以及如何验证梯度隔离：
detach:在 PPO/GRPO 的策略梯度目标中，旧策略对数概率 old_log_probs（以及参考策略 ref_log_probs）和组内归一化优势 advantages 只作为固定常数权重参与比率缩放和加权，梯度只能流经当前策略的 new_log_probs,因此，调用detach可以切断反向传播计算图，能避免错误更新旧策略，也能减少不必要的显存开销
全零MASK：当某个样本整行 loss_mask 全为 0（没有有效 assistant token）时，直接除以 mask.sum() 会出现 0 / 0 = NaN
如何验证梯度隔离？
构造三个独立的叶子张量：分别设置 new_log_probs.requires_grad_(True)、old_log_probs.requires_grad_(True)、advantages.requires_grad_(True)；
计算 loss = masked_ppo_loss(...) 并执行 loss.backward()；
逐项断言：
new_log_probs.grad is not None 且数值与手算偏导一致；
被屏蔽位置 new_log_probs.grad[loss_mask == 0] == 0.0；
old_log_probs.grad is None 且 advantages.grad is None（证明 .detach() 真正切断了计算图）。


asyncio.create_task、gather、wait_for 的区别：
asyncio.create_task(coro)：主要负责后台调度单个协程，立即把协程封装成 Task 排入事件循环开始并发执行，返回 Task 对象本身（不阻塞当前行），后续可按需 await task 或 task.cancel()。
asyncio.gather(*coros)：批量并发编排与结果聚合，同时并发运行多个协程/任务，等待全部完成后按传入顺序返回结果列表（注意：默认遇到首个未捕获异常会向外抛出，因此在 Manager 中通常在单任务内部先做异常隔离）
asyncio.wait_for(aw, timeout)：单任务超时熔断，为单个可等待对象设置最长等待时间；若超时未完成，会自动取消该任务并抛出 asyncio.TimeoutError


Tool Registry 如何区分参数错误与工具执行错误
在 ToolRegistry.execute(name, arguments) 中，通过三层顺序拦截 + 结构化错误字典把不同类型的失败明确区分开（而不是笼统地抛异常或返回 "Invalid arguments"）：
unknown_tool（工具未注册）
validation_error（参数验证错误）
execution_error（工具执行错误）


