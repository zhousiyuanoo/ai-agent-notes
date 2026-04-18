---
tags:
  - LangChain
---

**核心原理**：大模型 API 常因网络抖动、配额限制或瞬时过载返回 `429`/`5xx`。通过声明式重试策略，结合指数退避（Exponential Backoff）与异常过滤，可显著提升服务 SLA。

```python
import os
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from openai import RateLimitError, APIConnectionError, APITimeoutError

# 1. 基础链定义
prompt = ChatPromptTemplate.from_template("请针对以下技术栈输出架构评估：{tech_stack}")
model = ChatOpenAI(model="gpt-4o-mini", temperature=0.2)
base_chain = prompt | model

# 2. 企业级重试封装（基于 tenacity 底层实现）
robust_chain = base_chain.with_retry(
    stop_after_attempt=3,                          # 最大重试次数
    retry_if_exception_type=(RateLimitError, APIConnectionError, APITimeoutError), # 仅重试可恢复异常
    wait_exponential_jitter=True,                  # 启用指数退避+随机抖动，防雪崩
    log_on_retry=True                              # 生产环境建议接入结构化日志
)

# 3. 调用
response = robust_chain.invoke({"tech_stack": "Spring Cloud + Kafka + Redis Cluster"})
print(response.content)
```

**🏢 生产注意事项**：

- **幂等性保障**：重试仅适用于幂等操作（如只读查询/建议生成）。若涉及状态变更，需在 Prompt 中注入 `request_id` 并在下游做幂等校验。
- **熔断降级**：建议与 `circuitbreaker` 库结合，当连续失败阈值触发时，自动切换至本地规则引擎或降级 Prompt。
- **超时控制**：`model = ChatOpenAI(..., timeout=10.0, max_retries=0)` 显式关闭模型层重试，交由 LCEL 统一管控，避免重试风暴。

下一课: [[异步编排（Async Orchestration）.md]]
