---
tags:
  - LangChain
  - 结构化输出
---

**核心原理**：企业下游系统（如 Java 业务服务、数据库、规则引擎）要求强类型契约。LangChain 原生集成 Pydantic v2，通过模型原生 `function_calling` 或 `json_schema` 模式，保障输出字段类型、枚举、约束的强一致性。
```python
from pydantic import BaseModel, Field
from typing import List, Literal

class ArchitectureEval(BaseModel):
    component: str = Field(description="评估组件名称")
    suitability: Literal["高", "中", "低"] = Field(description="适用度评级")
    rationale: str = Field(description="技术依据，限100字内")
    risks: List[str] = Field(default_factory=list, max_items=3, description="核心风险点")
    estimated_cost: float = Field(ge=0, le=100, description="预估实施成本占比(%)")

# 声明结构化解析器（自动注入 JSON Schema 至系统提示词）
structured_model = ChatOpenAI(model="gpt-4o-mini").with_structured_output(ArchitectureEval)
struct_chain = prompt | structured_model

# 调用直接返回 Pydantic 实例，无需 try-except 解析 JSON
result: ArchitectureEval = struct_chain.invoke({"tech_stack": "gRPC + etcd"})
print(result.dict())  # 或 result.model_dump() (Pydantic v2)
```


**🏢 生产注意事项**：

- **模型兼容性**：若对接国产模型或本地部署（如 Qwen、ChatGLM），建议显式指定 `method="json_schema"`，部分模型对 `function_calling` 支持不稳定。
- **校验回退机制**：生产环境应包装 `try-except`，捕获 `ValidationError` 后触发 `Self-Correction Prompt` 进行自动重试修复。
- **Java 对接**：通过 FastAPI 暴露 `/evaluate` 接口，返回 OpenAPI Spec 自动生成的 JSON Schema，Java 侧使用 `openapi-generator` 自动生成 DTO，实现零手写契约同步。