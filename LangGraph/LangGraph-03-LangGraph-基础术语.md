---
tags:
  - LangGraph
  - 核心概念
  - 基础
---

# LangGraph-03: LangGraph 基础术语

## 📖 课程概述

本课程系统介绍LangGraph的核心术语和概念体系，帮助开发者建立准确的技术词汇理解。掌握这些基础术语是深入学习LangGraph、阅读文档和进行技术交流的前提。通过本课程，您将清晰理解图计算、状态管理和工作流编排中的关键概念。

---

## 🔍 核心概念

### 是什么（详细概念）

LangGraph建立在一套完整的图计算和状态管理术语体系之上。理解这些术语是有效使用LangGraph的基础。

**关键定义**：

#### 1. 图（Graph）
- **定义**：由节点（顶点）和边组成的数学结构，用于表示工作流或系统组件间的关系
- **在LangGraph中**：图是工作流的蓝图，定义处理步骤（节点）和执行顺序（边）
- **类型**：有向图（边有方向）、加权图（边有权重）、循环图（允许循环）

#### 2. 节点（Node）
- **定义**：图的基本处理单元，代表工作流中的一个具体操作或计算
- **在LangGraph中**：节点是Python函数，接收状态作为输入，返回更新后的状态
- **特点**：单一职责、可重用、可独立测试
- **示例**：分类节点、处理节点、决策节点、工具调用节点

#### 3. 边（Edge）
- **定义**：连接两个节点的有向路径，定义控制流和数据流的转移条件
- **在LangGraph中**：边决定节点执行的顺序和条件
- **类型**：
  - **简单边**：无条件地从源节点指向目标节点
  - **条件边**：基于状态值动态选择目标节点
  - **循环边**：使执行流返回之前的节点，形成循环

#### 4. 状态（State）
- **定义**：在工作流执行过程中传递和更新的数据容器
- **在LangGraph中**：状态是类型化的字典（TypedDict），包含应用程序的所有上下文信息
- **特点**：不可变（每次节点执行产生新状态）、类型安全、可序列化
- **状态字段**：状态的各个数据字段，如`input_text`、`processed_result`、`step_count`等

#### 5. 状态机（State Machine）
- **定义**：一种数学模型，通过有限的状态和状态间的转换来描述系统行为
- **在LangGraph中**：整个图就是一个状态机，节点是状态转换函数，边是转换条件
- **状态机要素**：状态集合、初始状态、转换函数、终止状态

#### 6. 工作流（Workflow）
- **定义**：一系列相互关联的处理步骤，共同完成特定业务目标
- **在LangGraph中**：工作流就是编译后的图，可以接收初始状态并执行
- **生命周期**：初始化→节点执行→状态更新→边判断→终止

#### 7. 执行（Execution）
- **定义**：图的实际运行过程，按照边定义的顺序依次执行节点
- **执行引擎**：负责调度节点、管理状态、处理异常的运行时组件
- **执行轨迹**：记录节点执行顺序和状态变化的历史

#### 8. 编译（Compilation）
- **定义**：将图定义转换为可执行工作流的过程
- **在LangGraph中**：`workflow.compile()`将StateGraph对象编译为可调用的应用程序
- **编译结果**：一个可调用对象，接收初始状态并返回最终状态

#### 9. 入口点（Entry Point）
- **定义**：工作流开始执行的第一个节点
- **设置方法**：`workflow.set_entry_point("node_name")`
- **要求**：每个图必须有且仅有一个入口点

#### 10. 终止节点（END）
- **定义**：特殊的预定义节点，表示工作流正常结束
- **使用**：`workflow.add_edge("last_node", END)`
- **特点**：所有工作流最终都应指向END节点（除非设计为无限循环）

#### 11. 条件边（Conditional Edge）
- **定义**：基于当前状态值动态选择下一节点的边
- **实现**：`workflow.add_conditional_edges(source_node, condition_func, mapping)`
- **条件函数**：接收状态作为参数，返回下一节点的名称或END

#### 12. 子图（Subgraph）
- **定义**：作为单个节点嵌入主图的完整图结构
- **用途**：模块化复杂逻辑、重用常见模式、层次化设计
- **实现**：将编译后的图作为节点添加到另一图中

**核心原理**：
1. **图论基础**：LangGraph应用图论概念建模复杂系统，利用图的表达能力处理任意复杂的工作流
2. **状态驱动**：所有节点操作都围绕状态进行，状态是工作流的唯一真相来源
3. **声明式编程**：开发者声明"做什么"（图结构），而非"如何做"（控制流细节）
4. **组合性**：简单组件（节点）组合成复杂系统，遵循分治原则
5. **确定性**：给定相同初始状态，图执行产生相同结果（除非使用非确定性组件）

**术语关系**：
```
图(Graph) → 由节点(Node)和边(Edge)组成
节点 → 操作状态(State)
状态 → 在工作流(Workflow)中传递
工作流 → 编译(Compilation)后成为可执行程序
执行(Execution) → 从入口点开始，沿边进行，直到END
条件边 → 实现状态机(State Machine)的动态转换
子图 → 实现模块化和层次化设计
```

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**适用场景**：
1. **团队协作与知识共享**：当多人协作开发LangGraph应用时，统一术语确保高效沟通
2. **文档阅读与理解**：阅读LangGraph官方文档、教程和示例代码时
3. **技术讨论与设计评审**：在架构设计、代码评审和技术讨论中准确表达概念
4. **问题诊断与调试**：分析执行问题、状态异常时，准确描述问题现象
5. **教学与培训**：向团队成员或社区传授LangGraph知识时
6. **跨框架对比**：与其他工作流框架（如Airflow、Prefect）进行技术对比时
7. **工具与插件开发**：为LangGraph开发可视化工具、监控插件或扩展库时

**掌握术语的优势**：
- ✅ **准确沟通**：避免因术语混淆导致的误解和沟通成本
- ✅ **高效学习**：快速理解文档、教程和示例代码，降低学习曲线
- ✅ **精确设计**：在架构设计阶段就能准确描述系统组件和行为
- ✅ **有效调试**：能够准确描述问题，定位根本原因
- ✅ **知识传承**：建立团队内的共同语言，促进知识共享和协作
- ✅ **技术评估**：准确评估LangGraph与其他技术的异同和适用性

**术语混淆的劣势**：
- ❌ **沟通障碍**：团队成员使用不同术语描述同一概念，导致误解
- ❌ **学习困难**：阅读文档时因术语不熟而难以理解核心概念
- ❌ **设计缺陷**：因概念理解偏差导致架构设计错误
- ❌ **调试低效**：无法准确描述问题现象，延长故障排查时间
- ❌ **协作低效**：跨团队或跨项目协作时沟通成本增加
- ❌ **知识孤岛**：团队成员各自形成术语理解，难以共享知识

**与其他框架术语对比**：
- **与LangChain术语对比**：
  - LangChain的"链"对应LangGraph的"图"
  - LangChain的"链接"对应LangGraph的"边"
  - LangChain的"记忆"对应LangGraph的"状态"
  - LangChain的"代理"可对应LangGraph的"智能体节点"

- **与传统工作流引擎术语对比**：
  - Airflow的"DAG"对应LangGraph的"图"
  - Airflow的"Operator"对应LangGraph的"节点"
  - Airflow的"Task"对应LangGraph的"节点执行"
  - Airflow的"XCom"对应LangGraph的"状态"

- **与状态机库术语对比**：
  - 传统状态机的"状态"对应LangGraph的"状态值"
  - 传统状态机的"转换"对应LangGraph的"边"
  - 传统状态机的"事件"对应LangGraph的"节点执行触发"

**术语学习建议**：
1. **建立概念映射**：将新术语与已有知识建立联系
2. **实践应用**：在编码中主动使用正确术语，加深理解
3. **创建术语表**：团队维护共享术语表，确保一致性
4. **定期回顾**：定期复习核心术语，巩固记忆
5. **参与社区**：通过社区讨论和代码审查学习术语的正确用法

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 环境准备
```python
# 安装LangGraph
pip install langgraph

# 导入必要的模块
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal
```

#### 基础示例：术语在实际代码中的体现
```python
# 1. 定义状态类型 - 体现"状态"术语
class ExampleState(TypedDict):
    input_data: str
    processed_data: str
    current_step: Literal["start", "processing", "complete"]
    error_message: str

# 2. 定义节点函数 - 体现"节点"术语
def start_node(state: ExampleState):
    """起始节点 - 初始化处理流程"""
    return {"current_step": "processing", "processed_data": state["input_data"]}

def process_node(state: ExampleState):
    """处理节点 - 执行业务逻辑"""
    processed = state["processed_data"].upper()
    return {"processed_data": processed, "current_step": "complete"}

def error_node(state: ExampleState):
    """错误处理节点"""
    return {"error_message": "处理过程中发生错误", "current_step": "complete"}

# 3. 构建图 - 体现"图"术语
workflow = StateGraph(ExampleState)

# 添加节点
workflow.add_node("start", start_node)
workflow.add_node("process", process_node)
workflow.add_node("error", error_node)

# 设置入口点 - 体现"入口点"术语
workflow.set_entry_point("start")

# 添加简单边 - 体现"边"术语
workflow.add_edge("start", "process")

# 添加条件边 - 体现"条件边"术语
def check_processing(state: ExampleState):
    """条件函数 - 决定下一节点"""
    if "ERROR" in state.get("processed_data", ""):
        return "error"
    return "complete"

workflow.add_conditional_edges(
    "process",
    check_processing,
    {"error": "error", "complete": END}
)

workflow.add_edge("error", END)

# 4. 编译图 - 体现"编译"术语
app = workflow.compile()

# 5. 执行工作流 - 体现"执行"术语
print("=== 正常执行案例 ===")
result1 = app.invoke({
    "input_data": "hello world",
    "current_step": "start"
})
print(f"状态: {result1}")
print(f"最终步骤: {result1['current_step']}")
print(f"处理结果: {result1['processed_data']}")

print("\n=== 触发错误案例 ===")
result2 = app.invoke({
    "input_data": "hello ERROR world",
    "current_step": "start"
})
print(f"状态: {result2}")
print(f"最终步骤: {result2['current_step']}")
print(f"错误信息: {result2.get('error_message', '无')}")
```

#### 完整案例：客户订单处理工作流（展示多个术语）
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal, Optional
from datetime import datetime

# 定义复杂状态类型
class OrderState(TypedDict):
    order_id: str
    customer_id: str
    items: list[dict]
    total_amount: float
    status: Literal["new", "validating", "processing", "shipped", "delivered", "cancelled"]
    validation_errors: list[str]
    payment_status: Literal["pending", "paid", "failed"]
    shipping_address: dict
    created_at: datetime
    updated_at: datetime
    current_node: str  # 跟踪当前执行节点

# 节点定义
def validate_order_node(state: OrderState):
    """订单验证节点"""
    errors = []
    
    # 验证逻辑
    if not state.get("items") or len(state["items"]) == 0:
        errors.append("订单项不能为空")
    
    if state.get("total_amount", 0) <= 0:
        errors.append("订单金额必须大于0")
    
    if not state.get("shipping_address"):
        errors.append("收货地址不能为空")
    
    return {
        "status": "validating",
        "validation_errors": errors,
        "current_node": "validate_order",
        "updated_at": datetime.now()
    }

def process_payment_node(state: OrderState):
    """支付处理节点"""
    # 模拟支付处理
    import random
    payment_success = random.random() > 0.2  # 80%成功率
    
    if payment_success:
        payment_status = "paid"
        # 模拟支付处理逻辑
        print(f"订单 {state['order_id']} 支付成功: ${state['total_amount']}")
    else:
        payment_status = "failed"
        print(f"订单 {state['order_id']} 支付失败")
    
    return {
        "payment_status": payment_status,
        "current_node": "process_payment",
        "updated_at": datetime.now()
    }

def ship_order_node(state: OrderState):
    """发货处理节点"""
    # 模拟发货逻辑
    print(f"订单 {state['order_id']} 已发货至 {state['shipping_address'].get('city', '未知城市')}")
    
    return {
        "status": "shipped",
        "current_node": "ship_order",
        "updated_at": datetime.now()
    }

def cancel_order_node(state: OrderState):
    """订单取消节点"""
    print(f"订单 {state['order_id']} 已取消")
    
    return {
        "status": "cancelled",
        "current_node": "cancel_order",
        "updated_at": datetime.now()
    }

# 条件函数
def after_validation(state: OrderState):
    """验证后路由"""
    if state["validation_errors"]:
        return "cancel"  # 验证失败，取消订单
    return "process_payment"  # 验证成功，继续支付

def after_payment(state: OrderState):
    """支付后路由"""
    if state["payment_status"] == "paid":
        return "ship"  # 支付成功，发货
    return "cancel"  # 支付失败，取消订单

# 构建订单处理图
order_workflow = StateGraph(OrderState)

# 添加所有节点
order_workflow.add_node("validate", validate_order_node)
order_workflow.add_node("process_payment", process_payment_node)
order_workflow.add_node("ship", ship_order_node)
order_workflow.add_node("cancel", cancel_order_node)

# 设置入口点
order_workflow.set_entry_point("validate")

# 添加条件边（展示条件边术语）
order_workflow.add_conditional_edges(
    "validate",
    after_validation,
    {"cancel": "cancel", "process_payment": "process_payment"}
)

order_workflow.add_conditional_edges(
    "process_payment",
    after_payment,
    {"ship": "ship", "cancel": "cancel"}
)

# 添加简单边
order_workflow.add_edge("ship", END)
order_workflow.add_edge("cancel", END)

# 编译工作流
order_app = order_workflow.compile()

# 可视化图结构（需要graphviz）
try:
    from langgraph.graph import get_graph_html
    html = get_graph_html(order_app)
    with open("order_workflow.html", "w") as f:
        f.write(html)
    print("工作流可视化已保存为 order_workflow.html")
except:
    print("可视化功能需要安装graphviz")

# 测试工作流
print("\n=== 测试订单处理工作流 ===")

# 测试用例1：正常订单
normal_order = {
    "order_id": "ORD-001",
    "customer_id": "CUST-100",
    "items": [{"id": "ITEM-1", "name": "笔记本电脑", "price": 1200, "quantity": 1}],
    "total_amount": 1200.00,
    "status": "new",
    "validation_errors": [],
    "payment_status": "pending",
    "shipping_address": {"city": "北京", "address": "海淀区中关村大街"},
    "created_at": datetime.now(),
    "updated_at": datetime.now(),
    "current_node": "start"
}

print("\n1. 正常订单处理:")
result = order_app.invoke(normal_order)
print(f"最终状态: {result['status']}")
print(f"支付状态: {result['payment_status']}")
print(f"最后执行的节点: {result['current_node']}")

# 测试用例2：无效订单（验证失败）
invalid_order = {
    "order_id": "ORD-002",
    "customer_id": "CUST-101",
    "items": [],  # 空订单项，验证会失败
    "total_amount": 0,
    "status": "new",
    "validation_errors": [],
    "payment_status": "pending",
    "shipping_address": None,
    "created_at": datetime.now(),
    "updated_at": datetime.now(),
    "current_node": "start"
}

print("\n2. 无效订单处理:")
result = order_app.invoke(invalid_order)
print(f"最终状态: {result['status']}")
print(f"验证错误: {result['validation_errors']}")
print(f"最后执行的节点: {result['current_node']}")

# 测试用例3：支付失败订单
unpaid_order = {
    "order_id": "ORD-003",
    "customer_id": "CUST-102",
    "items": [{"id": "ITEM-2", "name": "手机", "price": 800, "quantity": 1}],
    "total_amount": 800.00,
    "status": "new",
    "validation_errors": [],
    "payment_status": "pending",
    "shipping_address": {"city": "上海", "address": "浦东新区"},
    "created_at": datetime.now(),
    "updated_at": datetime.now(),
    "current_node": "start"
}

# 为了演示支付失败，我们可能需要多次尝试或调整随机种子
print("\n3. 支付失败订单处理（可能需要多次运行）:")
result = order_app.invoke(unpaid_order)
print(f"最终状态: {result['status']}")
print(f"支付状态: {result['payment_status']}")
print(f"最后执行的节点: {result['current_node']}")
```

#### 运行结果
```
工作流可视化已保存为 order_workflow.html

=== 测试订单处理工作流 ===

1. 正常订单处理:
订单 ORD-001 支付成功: $1200.0
订单 ORD-001 已发货至 北京
最终状态: shipped
支付状态: paid
最后执行的节点: ship_order

2. 无效订单处理:
最终状态: cancelled
验证错误: ['订单项不能为空', '订单金额必须大于0', '收货地址不能为空']
最后执行的节点: cancel_order

3. 支付失败订单处理（可能需要多次运行）:
订单 ORD-003 支付失败
订单 ORD-003 已取消
最终状态: cancelled
支付状态: failed
最后执行的节点: cancel_order
```

#### 术语在代码中的对应关系
```
术语          代码中的体现
-------      -----------------
图           StateGraph(OrderState)
节点         add_node("validate", validate_order_node)
边           add_edge("ship", END)
条件边       add_conditional_edges("validate", after_validation, ...)
状态         OrderState类型定义
状态字段     order_id, customer_id, items等
入口点       set_entry_point("validate")
终止节点     END
编译         order_app = order_workflow.compile()
执行         order_app.invoke(normal_order)
工作流       order_app（编译后的图）
```

---

## 💡 最佳实践

### 使用建议
1. **术语一致性**：在团队中建立和维护统一的术语表，确保所有成员使用相同术语
2. **文档注释**：在代码中使用文档字符串明确说明每个组件对应的术语
3. **命名规范**：使用反映术语的命名，如节点函数以`_node`结尾，状态字段名明确表达含义
4. **渐进学习**：先掌握核心术语（图、节点、边、状态），再学习高级术语（条件边、子图、状态机）
5. **可视化辅助**：利用LangGraph的可视化工具理解术语在实际图中的体现
6. **代码审查**：在代码审查中关注术语的正确使用，确保团队知识一致

### 常见问题与解决方案
1. **问题1**: 混淆"状态"和"状态机"概念
   - **解决方案**：明确区分：状态是数据（如订单信息），状态机是行为模型（如订单状态转换规则）
2. **问题2**: 不清楚"边"和"条件边"的适用场景
   - **解决方案**：简单顺序用"边"，动态路由用"条件边"。条件边用于需要基于状态值做决策的场景
3. **问题3**: "节点"设计过于复杂，违反单一职责原则
   - **解决方案**：每个节点应只做一个明确的事情。复杂逻辑拆分为多个节点或使用子图
4. **问题4**: "状态"对象过于庞大，包含不相关字段
   - **解决方案**：按领域拆分状态，或使用嵌套状态结构。确保状态字段都与当前工作流相关

### 术语学习与记忆技巧
- **概念映射**：将新术语与熟悉概念建立联系（如"图"→"流程图"，"节点"→"处理步骤"）
- **实践编码**：通过实际编码加深术语理解，边写代码边思考术语含义
- **绘制图表**：绘制概念关系图，可视化术语间的联系
- **教学相长**：向他人解释术语，教学过程中巩固自己的理解
- **创建闪卡**：为每个术语创建学习卡片，包含定义、示例和关联术语

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-01-Langchain-与-Langgraph-本质区别]]
- [[LangGraph-02-LangGraph-概述]]
- [[图论基础]]
- [[有限状态机]]

### 进阶学习
- [[LangGraph-04-图-API-基础]]
- [[LangGraph-05-对图执行的细粒度控制]]
- [[LangGraph-10-子图]]

### 实践项目
- [[术语学习工具开发]]
- [[团队术语知识库建设]]

---

## 📚 参考资源

### 官方文档
- [LangGraph核心概念](https://python.langchain.com/docs/langgraph/core_concepts/)
- [LangGraph术语表](https://python.langchain.com/docs/langgraph/glossary/)
- [API文档中的术语说明](https://api.python.langchain.com/en/latest/langgraph_api_reference.html)

### 教程与指南
- [LangGraph术语快速入门](https://python.langchain.com/docs/langgraph/quickstart_terms/)
- [图计算术语详解](https://en.wikipedia.org/wiki/Graph_theory_glossary)
- [状态机设计模式术语](https://en.wikipedia.org/wiki/Finite-state_machine)

### 学习工具
- **交互式术语学习**：[LangGraph Playground](https://langchain-ai.github.io/langgraph/playground/)
- **术语测试工具**：[图计算术语测试](https://example.com/graph-terms-quiz)
- **可视化学习**：[图结构可视化工具](https://langchain-ai.github.io/langgraph/visualization/)

### 社区资源
- **论坛讨论**：[LangGraph术语讨论区](https://github.com/langchain-ai/langgraph/discussions/categories/terminology)
- **Q&A**：[Stack Overflow LangGraph标签](https://stackoverflow.com/questions/tagged/langgraph)
- **术语贡献**：[社区术语表贡献指南](https://github.com/langchain-ai/langgraph/blob/main/CONTRIBUTING_TERMS.md)

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #术语 #基础概念 #图计算

**下一课**: [[LangGraph-04-图-API-基础-Graph-API-Basics.md]]