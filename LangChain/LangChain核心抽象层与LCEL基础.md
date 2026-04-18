---
tags:
  - LangChain
  - 核心概念
  - LCEL
  - 基础
---

### 一、 核心概念与设计理念

LangChain 的底层设计哲学是**“标准化交互、解耦组件、声明式编排”**。在 v0.2/v0.3 版本中，框架已全面转向以 `Runnable` 协议为核心的 **LCEL（LangChain Expression Language）** 架构。其核心抽象包括：

1. **统一接口抽象**：所有模型（LLM/ChatModel/Embedding）、提示词模板、解析器、工具均实现 `Runnable` 接口，具备 `invoke`/`batch`/`stream`/`ainvoke` 等标准方法。
2. **声明式管道编排**：通过 `|` 运算符将组件串联为有向无环图（DAG），取代早期冗长的 `Chain` 类继承体系，提升可读性、可测试性与流式支持能力。
3. **类型安全与序列化**：支持 JSON 序列化与运行时类型校验，便于企业级服务间契约传递与灰度发布。

---

### 二、 适用场景

- **多模型路由与降级**：通过统一抽象层无缝切换 OpenAI、本地部署模型（Ollama/vLLM）或国产大模型，降低厂商锁定风险。
- **提示词工程标准化**：将业务逻辑与提示词模板解耦，支持模板版本化管理、动态变量注入与多语言适配。
- **企业级 API 封装**：作为微服务内部组件，对外暴露标准化的文本生成/结构化提取接口，便于与现有 Java/Python 业务系统集成。

---

### 三、 Demo 案例（Python / LangChain v0.3+）
```python
# 环境准备: pip install langchain langchain-openai langchain-core

from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

# 1. 定义大模型实例（建议通过环境变量注入 API Key）
model = ChatOpenAI(model="qwen-max", temperature=0.3)

# 2. 声明式提示词模板
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个资深企业架构师，请使用简洁、专业的语言回答。"),
    ("human", "请针对以下需求提供架构建议：\n{requirement}")
])

# 3. 输出解析器（将 ChatMessage 转换为纯字符串）
parser = StrOutputParser()

# 4. LCEL 管道编排（声明式组合，天然支持流式与异步）
chain = (
    {"requirement": RunnablePassthrough()} 
    | prompt 
    | model 
    | parser
)

# 5. 同步调用
response = chain.invoke({"requirement": "设计一个高并发电商订单系统的缓存架构"})
print(response)

# 6. 流式调用（企业级推荐，降低首字延迟 TTFB）
for chunk in chain.stream({"requirement": "设计一个高并发电商订单系统的缓存架构"}):
    print(chunk, end="", flush=True)
```

### 四、 扩展与企业级优化思路

| 优化维度      | 实现方案                                                                        | 企业价值                            | 案例                                 |
| --------- | --------------------------------------------------------------------------- | ------------------------------- | ---------------------------------- |
| **容错与重试** | 使用 `with_retry(stop_after_attempt=3, retry_on_exception_types=[APIError])`  | 应对网络抖动、配额限制，提升服务 SLA            | [[容错与重试（Fault Tolerance & Retry）]] |
| **响应缓存**  | 链式注入 `cache=InMemoryCache()` 或 Redis 缓存后端                                   | 降低重复请求的 Token 成本与延迟             | [[响应缓存（Response Caching）]]         |
| **可观测性**  | 集成 `LangSmith` 或 `OpenTelemetry`，注入 `callbacks=[langsmith_handler]`         | 全链路追踪提示词版本、Token 消耗、延迟分布，满足审计要求 |                                    |
| **结构化输出** | 替换 `StrOutputParser` 为 `PydanticOutputParser`，结合 `with_structured_output()` | 保障下游系统对接的字段契约稳定性，减少解析容错代码       | [[结构化输出（Structured Output）]]       |
| **异步编排**  | 全链路使用 `ainvoke`/`astream`，结合 `asyncio.gather()`                             | 适配 FastAPI/Java 响应式网关的高吞吐场景     | [[异步编排（Async Orchestration）]]      |


下一课: [[LangChain结构化输出与提示词工程.md]]
