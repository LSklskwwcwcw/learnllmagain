Timeout、Retry、Cancellation 的区别，为什么不能无条件重试:
Timeout: 系统自身设定的时间上限（如 asyncio.wait_for(..., timeout)）,防止单个慢工具或卡死请求无限期占用协程、连接或计算资源
retry:调用失败后，由 RetryPolicy 判定为瞬时故障时触发,提高系统在临时网络抖动、限流（429）或短暂过载（502/503）下的成功率
Cancellation:上层调度器或用户主动调用 task.cancel(),协同终止不再需要的任务，并安全回收外部资源
为何不能无条件重试：
已确定的错误重试无意义，同时，会引发雪崩


![alt text](image.png)

Token-in、Token-out、Loss Mask 与 Logits Shift：
Token-in（输入序列）：input_ids[:, :-1]
Token-out（预测目标 / 标签）：input_ids[:, 1:]
Logits Shift（错位对齐）：用 shift_logits 经过 F.log_softmax(..., dim=-1) 后，再通过 torch.gather(..., dim=-1, index=shift_labels.unsqueeze(-1)).squeeze(-1) 精准取出每个目标 Token 对应的对数概率
Loss Mask（损失掩码对齐）：原始 loss_mask 形状是 [B, T]（仅 assistant 角色为 1，system/user/tool/pad 为 0）；

![alt text](image-1.png)

