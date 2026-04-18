---
tags:
  - LangChain
  - 结构化输出
  - 提示词工程
---

#### 🔹 设计理念

LangChain 的核心设计哲学之一是“将非确定性 LLM 输出转化为确定性业务契约”。在工程实践中，自然语言输出难以直接对接企业系统（如数据库、微服务、规则引擎）。通过 **结构化输出（Structured Output）** 机制，LangChain 利用底层 LLM 的函数调用或 JSON 模式能力，结合强类型模型（如 Pydantic），将 Prompt 工程从“文本拼接”升级为“接口契约定义”。该设计确保 Agent 的每一步输出均可被序列化、校验、路由与重试，是构建可观测、可维护企业 Agent 的基石。

#### 🎯 适用场景

- 业务意图识别与路由（客服工单分类、订单操作解析）
- 多源数据抽取（合同条款提取、日志关键信息结构化）
- Agent 工具调用参数生成（严格遵循下游 API Schema）
- 合规性校验与风险标签输出（金融、医疗等强监管领域）

#### 💻 核心 Demo 案例（Python / LangChain v0.2+）

``` python
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field
from langchain_core.prompts import ChatPromptTemplate

# 1. 定义强类型输出契约
class UserIntent(BaseModel):
    action: str = Field(description="用户意图动作，如：query, create, cancel")
    entity: str = Field(description="核心业务实体，如订单号、产品名、日期")
    confidence: float = Field(ge=0.0, le=1.0, description="意图识别置信度，0.0~1.0")

# 2. 构建结构化提示词
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个专业的意图识别引擎。请严格根据用户输入提取结构化信息。仅返回符合 Schema 的 JSON，不得附加解释性文本。"),
    ("user", "{input}")
])

# 3. 绑定 LLM 并启用结构化输出
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.0)
structured_llm = llm.with_structured_output(UserIntent)

# 4. 组装执行链
chain = prompt | structured_llm

# 5. 执行与验证
result = chain.invoke({"input": "我想查一下上周三的订单状态，单号是 ORD-20231015"})
print(result.model_dump_json(indent=2))
```
预期输出：
```json
{
  "action": "query",
  "entity": "ORD-20231015",
  "confidence": 0.95
}
```
#### 🛠 企业级优化思路

| 优化维度         | 实施策略                                                                                 | 工程价值                   |
| ------------ | ------------------------------------------------------------------------------------ | ---------------------- |
| **契约稳定性**    | 采用 Schema 版本管理（如 `v1.UserIntent`），下游系统按版本路由；结合 `pydantic` 的 `model_validate()` 做二次校验 | 避免因模型升级导致接口断裂          |
| **容错与重试**    | 集成 `tenacity` 实现指数退避重试；捕获 `ValidationError` 时注入修正 Prompt 重新调用                        | 提升生产环境可用性（SLA ≥ 99.9%） |
| **可观测性**     | 接入 LangSmith 记录 Prompt/Response/Trace；输出 Token 消耗与延迟指标                               | 便于成本管控与性能调优            |
| **多模型降级**    | 主模型（如 GPT-4）失败时，自动降级至轻量模型（如 Qwen2.5-7B）并放宽 temperature                               | 平衡成本与成功率               |
| **Java 侧协同** | 输出 JSON 可直接映射为 Java DTO；建议通过 OpenAPI/Swagger 同步 Schema，实现前后端契约一致                     | 适配微服务架构，降低联调成本         |

#### 📝 实践建议

1. 避免在 Prompt 中混入业务逻辑描述，应将“约束条件”与“示例数据”分离存放。
2. 对高并发场景，建议将 `with_structured_output` 与 `AsyncRunnable` 结合，避免阻塞线程。
3. 企业级项目应建立 **Prompt 资产库**，对高频 Schema 进行单元测试（可使用 `langchain_core.runnables` 的 `abatch` 进行批量验证）。

下一课: [[LangChain记忆管理与对话持久化.md]]
