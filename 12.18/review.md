Tool Schema:静态声明层,描述工具叫什么名字、有什么功能、需要哪些参数、每个参数的类型/必填项/范围约束（如 type、required、minItems,不包含任何可执行代码，也不负责执行或调度。

Tool Registry:管理与调度层,维护 tool_name -> (function, schema) 的映射表；负责注册（拒绝重复注册）、查询 Schema、列出可用工具；在执行前串联“查工具 $\rightarrow$ 校验参数 $\rightarrow$ 调用函数 $\rightarrow$ 将异常包装为结构化结果（unknown_tool / validation_error / execution_error）”。通常不关心具体某个工具内部怎么算，也不管上层 Agent 的多轮对话流程。

Tool Executor:对外调用门面,对上层 AgentLoop 暴露统一的 execute_tool(name, arguments) 函数签名，内部直接转发给默认 Registry（或未来拓展沙箱、超时控制、异步并发、重试策略）,不直接写死业务工具逻辑（解耦后替换底层实现不需要改 AgentLoop）。

为什么 Schema 参数验证通过 $\neq$ 工具执行安全？:
跨字段业务约束：基础 JSON Schema 只能逐个检查单字段的类型和静态范围，无法表达字段之间的耦合关系。例如 clip_value(value=5, lower=10, upper=0)，三个参数都是合法的有限 number，Schema 校验完全通过，但违反了 lower <= upper 的业务约束，必须在工具函数内部额外检查。
特殊浮点数值（NaN / Inf）：在 JSON Schema 的 number 语义下，float("nan") 或 float("inf") 在 Python 里依然是 float 类型，如果校验器没有额外用 math.isfinite() 拦截，就会直接穿透进计算逻辑。
运行时副作用与权限风险：即便参数格式完全合法，工具内部仍可能发生外部网络超时、文件不存在、除零错误、内存溢出或越权操作（如合法的字符串路径 "/etc/passwd"），因此仍需要异常捕获、权限隔离与超时控制。


Python bool 类型的验证陷阱:
在 Python 的类继承体系中，bool 是 int 的子类（issubclass(bool, int) == True）,
这会导致两个高频 Bug：
isinstance(True, (int, float)) 返回 True：如果校验 number 时不先排除 bool，True 和 False 就会冒充成 1 和 0 通过校验（例如 calculate_sum([1, True])）。
True == 1 和 False == 0 在 enum 中误判：如果允许的枚举值是 [0, 1]，直接写 value in allowed 会让 False 和 True 蒙混过关。

![alt text](image.png)
max_steps 在每次调用 LLM 前检查 steps >= self.max_steps，一旦到达上限就强制触发 AgentEvent.LIMIT_REACHED 转入 END，保证循环在有限步内必然终止。
![alt text](image-1.png)

![alt text](image-2.png)
