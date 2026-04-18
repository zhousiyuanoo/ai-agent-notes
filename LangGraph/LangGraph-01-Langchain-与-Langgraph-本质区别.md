---
tags:
  - LangGraph
  - 基础
---

# LangGraph-01: Langchain 与 Langgraph 本质区别

## 📖 课程概述

本课程深入解析LangChain与LangGraph的核心区别，帮助开发者理解两者的设计哲学、适用场景和技术架构差异。LangChain是LLM应用开发的主流框架，而LangGraph是其扩展，专注于有状态、多参与者的图结构工作流。

---

## 🔍 核心概念

### 是什么（详细概念）

**LangChain** 是一个开源框架，用于构建基于大语言模型（LLM）的应用程序。它提供了模块化的组件（如Models、Prompts、Chains、Agents、Memory等），使开发者能够快速组合和部署LLM应用。LangChain的核心思想是“链式调用”（Chaining），将多个LLM调用或工具调用按顺序连接起来，完成复杂任务。

**关键定义**：
- **链（Chain）**：一系列调用的顺序组合，每个步骤的输出作为下一个步骤的输入
- **代理（Agent）**：能够根据输入动态选择工具和链的自主系统
- **工具（Tool）**：可供Agent调用的函数，如搜索、计算、API调用等
- **记忆（Memory）**：在对话或工作流中保持状态信息的机制

**核心原理**：
- **模块化设计**：将LLM应用拆解为可复用的组件
- **链式编排**：通过预定义或动态的流程控制任务执行
- **工具增强**：扩展LLM能力，使其能够执行具体操作

**LangGraph** 是LangChain生态系统中的一个库，专门用于构建基于**有向图**的复杂工作流。它将应用程序建模为图结构，其中节点代表处理步骤，边代表控制流。LangGraph支持循环、条件分支、并行执行和多参与者协作，适用于需要状态管理和复杂逻辑的Agent系统。

**关键定义**：
- **图（Graph）**：由节点和边组成的结构，表示工作流
- **状态（State）**：在图中传递和更新的数据容器
- **节点（Node）**：执行特定操作的处理单元
- **边（Edge）**：定义节点间流转条件的规则

**核心原理**：
- **图计算模型**：将工作流表示为有向图，支持复杂控制流
- **状态管理**：通过共享状态对象在节点间传递信息
- **循环与条件**：支持while循环、if-else分支等编程结构
- **多参与者协作**：多个Agent或组件可以在同一图中协作

**本质区别**：
1. **架构模型**：LangChain基于链式模型（线性或树状），LangGraph基于图模型（任意复杂拓扑）
2. **状态管理**：LangChain的状态管理相对简单（通过Memory），LangGraph有显式的状态对象和状态机
3. **控制流**：LangChain主要支持顺序执行，LangGraph支持循环、条件、并行等复杂控制流
4. **适用场景**：LangChain适合对话机器人、文档问答等相对线性的任务，LangGraph适合工作流自动化、多Agent系统、复杂决策流程

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**LangChain适用场景**：
1. **对话系统**：构建客服机器人、虚拟助手等需要多轮对话的应用
2. **文档处理**：文档摘要、问答、翻译等相对线性的文本处理任务
3. **简单工作流**：步骤明确、顺序固定的任务编排
4. **快速原型**：需要快速搭建LLM应用验证想法

**LangChain优势**：
- ✅ **成熟度高**：社区活跃，文档丰富，生态系统完善
- ✅ **上手容易**：链式模型直观，学习曲线平缓
- ✅ **组件丰富**：提供了大量预构建的链、Agent和工具
- ✅ **灵活集成**：支持多种LLM提供商和外部工具

**LangChain劣势**：
- ❌ **复杂控制流支持有限**：难以处理循环、条件分支等复杂逻辑
- ❌ **状态管理较弱**：对于需要复杂状态跟踪的应用支持不足
- ❌ **多Agent协作困难**：缺乏原生的多参与者协调机制
- ❌ **可扩展性限制**：随着业务逻辑复杂化，链式结构可能变得难以维护

**LangGraph适用场景**：
1. **复杂工作流**：需要循环、条件判断、并行执行的任务
2. **多Agent系统**：多个智能体协作完成复杂目标
3. **状态密集型应用**：需要精确跟踪和控制状态的系统
4. **业务流程自动化**：企业级工作流、审批流程等
5. **游戏AI与模拟**：需要复杂决策逻辑和状态管理的场景

**LangGraph优势**：
- ✅ **强大的控制流**：原生支持循环、条件、并行等复杂逻辑
- ✅ **状态管理专业**：提供完善的状态机和状态管理机制
- ✅ **多参与者支持**：易于构建多Agent协作系统
- ✅ **可视化与调试**：图结构易于可视化，便于调试和理解
- ✅ **可扩展性强**：图模型可以轻松扩展复杂逻辑

**LangGraph劣势**：
- ❌ **学习曲线陡峭**：需要理解图计算和状态机概念
- ❌ **相对年轻**：生态系统和社区规模小于LangChain
- ❌ **性能开销**：图调度可能引入额外开销
- ❌ **过度工程风险**：简单任务使用LangGraph可能过于复杂

**与其他技术对比**：
- **对比LangChain**：如上所述，LangGraph在复杂控制流和状态管理方面更强大
- **对比工作流引擎（如Airflow）**：LangGraph更轻量，专注于LLM集成，但功能不如完整的工作流引擎全面
- **对比状态机框架**：LangGraph专为LLM应用设计，与LLM生态集成更好

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 环境准备
```python
# 安装LangChain和LangGraph
pip install langchain langgraph langchain-openai

# 安装可选依赖
pip install langchain-community  # 社区工具
pip install pydantic  # 状态模型定义
```

#### 基础示例：LangChain链式调用
```python
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.chains import LLMChain

# 1. 初始化LLM
llm = ChatOpenAI(model="gpt-4", temperature=0.7)

# 2. 创建提示模板
prompt = ChatPromptTemplate.from_template(
    "将以下文本翻译成{language}: {text}"
)

# 3. 创建链
chain = LLMChain(llm=llm, prompt=prompt)

# 4. 执行链
result = chain.invoke({
    "language": "法语",
    "text": "你好，世界！"
})
print(result["text"])  # 输出: Bonjour le monde!
```

#### 基础示例：LangGraph简单工作流
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

# 1. 定义状态类型
class TranslationState(TypedDict):
    text: str
    language: str
    translated_text: str

# 2. 定义节点函数
def translate_node(state: TranslationState):
    """翻译节点"""
    # 模拟翻译逻辑
    translations = {
        "法语": "Bonjour le monde!",
        "西班牙语": "¡Hola Mundo!",
        "德语": "Hallo Welt!"
    }
    translated = translations.get(state["language"], "翻译语言不支持")
    return {"translated_text": translated}

def format_output_node(state: TranslationState):
    """格式化输出节点"""
    return {"output": f"原文: {state['text']}\n翻译: {state['translated_text']}"}

# 3. 构建图
workflow = StateGraph(TranslationState)

# 添加节点
workflow.add_node("translate", translate_node)
workflow.add_node("format", format_output_node)

# 添加边
workflow.add_edge("translate", "format")
workflow.add_edge("format", END)

# 编译图
app = workflow.compile()

# 4. 执行图
result = app.invoke({
    "text": "你好，世界！",
    "language": "法语"
})
print(result["output"])
```

#### 完整案例：多步骤决策工作流
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal
from langchain_openai import ChatOpenAI

class DecisionState(TypedDict):
    user_query: str
    query_type: Literal["翻译", "摘要", "分类", "未知"]
    result: str
    confidence: float

# 初始化LLM用于分类
llm = ChatOpenAI(model="gpt-4", temperature=0)

def classify_query_node(state: DecisionState):
    """分类查询类型"""
    prompt = f"""请分类以下查询的类型：
    查询: {state['user_query']}
    
    可选类型: 翻译、摘要、分类
    
    只返回类型名称，不要其他内容。"""
    
    response = llm.invoke(prompt)
    query_type = response.content.strip()
    
    # 确保类型有效
    valid_types = ["翻译", "摘要", "分类"]
    if query_type not in valid_types:
        query_type = "未知"
    
    return {"query_type": query_type, "confidence": 0.9}

def translate_node(state: DecisionState):
    """翻译处理节点"""
    # 简化的翻译逻辑
    return {"result": f"翻译结果: {state['user_query']} -> Hello World"}

def summarize_node(state: DecisionState):
    """摘要处理节点"""
    return {"result": f"摘要结果: 这是关于'{state['user_query']}'的摘要"}

def classify_node(state: DecisionState):
    """分类处理节点"""
    return {"result": f"分类结果: 查询'{state['user_query']}'属于技术类"}

def unknown_node(state: DecisionState):
    """未知类型处理"""
    return {"result": "抱歉，无法处理此类型的查询"}

def route_by_type(state: DecisionState):
    """路由节点：根据查询类型决定下一步"""
    query_type = state["query_type"]
    if query_type == "翻译":
        return "translate"
    elif query_type == "摘要":
        return "summarize"
    elif query_type == "分类":
        return "classify"
    else:
        return "unknown"

# 构建图
workflow = StateGraph(DecisionState)

# 添加所有节点
workflow.add_node("classify", classify_query_node)
workflow.add_node("translate", translate_node)
workflow.add_node("summarize", summarize_node)
workflow.add_node("classify_task", classify_node)
workflow.add_node("unknown", unknown_node)

# 设置入口
workflow.set_entry_point("classify")

# 添加条件边
workflow.add_conditional_edges(
    "classify",
    route_by_type,
    {
        "translate": "translate",
        "summarize": "summarize",
        "classify": "classify_task",
        "unknown": "unknown"
    }
)

# 所有处理节点都指向END
workflow.add_edge("translate", END)
workflow.add_edge("summarize", END)
workflow.add_edge("classify_task", END)
workflow.add_edge("unknown", END)

# 编译并执行
app = workflow.compile()

# 测试不同查询
queries = [
    "将'你好'翻译成英语",
    "总结AI的发展历史",
    "这段文本属于什么类别",
    "今天天气怎么样"
]

for query in queries:
    result = app.invoke({"user_query": query})
    print(f"查询: {query}")
    print(f"类型: {result['query_type']}")
    print(f"结果: {result['result']}")
    print("-" * 40)
```

#### 运行结果
```
查询: 将'你好'翻译成英语
类型: 翻译
结果: 翻译结果: 将'你好'翻译成英语 -> Hello World
----------------------------------------
查询: 总结AI的发展历史
类型: 摘要
结果: 摘要结果: 这是关于'总结AI的发展历史'的摘要
----------------------------------------
查询: 这段文本属于什么类别
类型: 分类
结果: 分类结果: 查询'这段文本属于什么类别'属于技术类
----------------------------------------
查询: 今天天气怎么样
类型: 未知
结果: 抱歉，无法处理此类型的查询
----------------------------------------
```

---

## 💡 最佳实践

### 使用建议
1. **选择合适的工具**：对于简单、线性的任务，优先使用LangChain；对于复杂工作流、状态管理或多Agent系统，考虑LangGraph
2. **渐进式迁移**：可以从LangChain开始，随着业务复杂化逐步引入LangGraph的特定功能
3. **状态设计**：在LangGraph中，精心设计状态结构，确保状态对象清晰、可扩展
4. **图结构规划**：在编码前绘制工作流图，明确节点、边和条件逻辑

### 常见问题与解决方案
1. **问题1**: LangChain链变得过于复杂，难以维护
   - **解决方案**: 考虑迁移到LangGraph，将复杂逻辑拆分为图节点，利用图的可视化和模块化优势
2. **问题2**: 需要实现循环或条件逻辑，但LangChain支持有限
   - **解决方案**: 使用LangGraph的条件边和循环构造，或尝试LangChain的Expression Language（LCEL）中的条件支持
3. **问题3**: 多Agent协作难以协调
   - **解决方案**: 使用LangGraph的多参与者特性，为每个Agent创建节点，通过状态共享实现协作
4. **问题4**: 状态管理混乱，难以跟踪
   - **解决方案**: 在LangGraph中明确定义状态类型（使用TypedDict），利用图的状态机机制

### 性能优化技巧
- **节点批处理**：将多个相关操作合并到一个节点中，减少图调度开销
- **状态精简**：只保留必要的状态字段，避免状态对象过大
- **异步执行**：对于I/O密集型节点，使用异步函数提高并发性能
- **缓存策略**：对重复计算使用缓存，减少LLM调用成本
- **图编译优化**：提前编译图，避免每次调用时的编译开销

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-02-LangGraph-概述]]
- [[LangGraph-03-LangGraph-基础术语]]
- [[LangChain核心概念]]
- [[有向图与状态机]]

### 进阶学习
- [[LangGraph-04-图-API-基础]]
- [[多智能体系统设计]]
- [[复杂工作流编排]]

### 实践项目
- [[基于LangGraph的客服工作流系统]]
- [[多Agent协作内容生成平台]]

---

## 📚 参考资源

### 官方文档
- [LangChain官方文档](https://python.langchain.com/)
- [LangGraph官方文档](https://python.langchain.com/docs/langgraph/)
- [LangGraph GitHub仓库](https://github.com/langchain-ai/langgraph)

### 论文与研究
- **论文1**: "ReAct: Synergizing Reasoning and Acting in Language Models" - 提出了推理与行动协同的Agent框架
- **论文2**: "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" - 思维链提示技术

### 开源项目
- **项目1**: [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) - LangGraph官方实现
- **项目2**: [langchain-ai/langchain](https://github.com/langchain-ai/langchain) - LangChain核心库
- **项目3**: [AutoGen](https://github.com/microsoft/autogen) - 微软的多Agent对话框架

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #LangChain #对比分析 #工作流

**下一课**: [[LangGraph-02-LangGraph-概述.md]]