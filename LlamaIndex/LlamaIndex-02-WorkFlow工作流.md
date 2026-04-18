---
tags:
  - LlamaIndex
  - 基础
---

# LlamaIndex-02: WorkFlow工作流与可视化

## 📖 课程概述

本课程深入介绍LlamaIndex的工作流（WorkFlow）概念，包括工作流的设计、实现和可视化。WorkFlow是LlamaIndex中用于构建复杂数据处理管道的高级抽象，支持多步骤的检索、转换和生成任务。

---

## 🔍 WorkFlow工作流介绍

### 什么是WorkFlow

**WorkFlow**（工作流）在LlamaIndex中是指一系列有序的数据处理步骤，用于完成复杂的LLM应用任务。它将多个组件（如检索器、转换器、生成器）连接起来，形成一个可重复执行的数据处理管道。

### WorkFlow的核心概念

#### 1. 节点（Nodes）
- **定义**：工作流中的基本处理单元
- **类型**：
  - **输入节点**：接收用户查询或初始数据
  - **处理节点**：执行特定操作（检索、转换、过滤等）
  - **输出节点**：生成最终结果

#### 2. 边（Edges）
- **定义**：连接节点的有向边，表示数据流向
- **属性**：
  - **条件边**：基于条件决定是否执行
  - **并行边**：多个节点并行执行
  - **循环边**：支持循环执行

#### 3. 状态（State）
- **定义**：工作流执行过程中的数据状态
- **包含内容**：
  - 查询文本
  - 检索结果
  - 中间处理结果
  - 最终输出

#### 4. 触发器（Triggers）
- **定义**：启动工作流执行的事件或条件
- **类型**：
  - **手动触发**：用户主动调用
  - **自动触发**：满足特定条件时自动执行
  - **定时触发**：按计划时间执行

### WorkFlow的优势

#### 🟢 优势
1. **模块化设计**：将复杂任务分解为可重用的组件
2. **可视化调试**：支持工作流的可视化展示和调试
3. **灵活编排**：支持条件分支、并行执行和循环
4. **状态管理**：自动管理执行状态和中间结果
5. **可扩展性**：易于添加新的处理节点

#### 🔴 劣势
1. **复杂性**：简单任务可能过度设计
2. **性能开销**：工作流引擎带来额外开销
3. **学习曲线**：需要理解工作流设计概念

### 适用场景

#### ✅ 适合使用WorkFlow的场景
- 多步骤的复杂检索任务
- 需要条件分支的智能问答
- 并行处理多个数据源
- 需要可视化监控和调试的任务
- 企业级的复杂LLM应用

#### ❌ 不适合的场景
- 简单的单次检索任务
- 实时性要求极高的场景
- 资源受限的轻量级应用

---

## 🔧 LlamaIndex中的工作流实现

### 基础工作流实现

#### 1. 简单线性工作流

```python
from llama_index.core.workflow import (
    Workflow, 
    StartEvent, 
    Context, 
    step
)
from llama_index.core import VectorStoreIndex
from llama_index.core.query_engine import RetrieverQueryEngine

# 定义工作流步骤
class SimpleRAGWorkflow(Workflow):
    def __init__(self, index):
        super().__init__()
        self.index = index
    
    @step
    async def retrieve(self, ctx: Context):
        """检索步骤"""
        query = ctx.get("query")
        retriever = self.index.as_retriever(similarity_top_k=5)
        nodes = await retriever.aretrieve(query)
        ctx.set("retrieved_nodes", nodes)
        return ctx
    
    @step
    async def generate(self, ctx: Context):
        """生成步骤"""
        nodes = ctx.get("retrieved_nodes")
        query = ctx.get("query")
        
        # 构建上下文
        context_text = "\n\n".join([node.text for node in nodes])
        
        # 调用LLM生成答案
        from llama_index.llms.openai import OpenAI
        llm = OpenAI(model="gpt-4-turbo")
        
        prompt = f"""基于以下上下文回答问题：
        
        上下文：
        {context_text}
        
        问题：{query}
        
        答案："""
        
        response = await llm.acomplete(prompt)
        ctx.set("response", response.text)
        return ctx

# 使用工作流
async def main():
    # 准备索引
    index = VectorStoreIndex.from_documents(documents)
    
    # 创建工作流实例
    workflow = SimpleRAGWorkflow(index)
    
    # 执行工作流
    result = await workflow.run(
        start_event=StartEvent(data={"query": "LlamaIndex是什么？"})
    )
    
    print(f"答案：{result.get('response')}")

# 运行工作流
import asyncio
asyncio.run(main())
```

#### 2. 条件分支工作流

```python
from llama_index.core.workflow import Workflow, Context, step
from enum import Enum

class QueryType(Enum):
    FACTUAL = "factual"
    ANALYTICAL = "analytical"
    SUMMARIZATION = "summarization"

class ConditionalWorkflow(Workflow):
    def __init__(self, vector_index, summary_index):
        super().__init__()
        self.vector_index = vector_index
        self.summary_index = summary_index
    
    @step
    async def classify_query(self, ctx: Context):
        """查询分类步骤"""
        query = ctx.get("query")
        
        # 简单的查询分类逻辑
        if "总结" in query or "概述" in query:
            query_type = QueryType.SUMMARIZATION
        elif "分析" in query or "比较" in query:
            query_type = QueryType.ANALYTICAL
        else:
            query_type = QueryType.FACTUAL
        
        ctx.set("query_type", query_type)
        return ctx
    
    @step
    async def route_query(self, ctx: Context):
        """查询路由步骤"""
        query_type = ctx.get("query_type")
        
        if query_type == QueryType.FACTUAL:
            return await self.handle_factual_query(ctx)
        elif query_type == QueryType.ANALYTICAL:
            return await self.handle_analytical_query(ctx)
        elif query_type == QueryType.SUMMARIZATION:
            return await self.handle_summarization_query(ctx)
    
    async def handle_factual_query(self, ctx: Context):
        """处理事实性查询"""
        query = ctx.get("query")
        retriever = self.vector_index.as_retriever(similarity_top_k=3)
        nodes = await retriever.aretrieve(query)
        ctx.set("retrieved_nodes", nodes)
        ctx.set("handler", "factual")
        return ctx
    
    async def handle_analytical_query(self, ctx: Context):
        """处理分析性查询"""
        query = ctx.get("query")
        retriever = self.vector_index.as_retriever(similarity_top_k=10)
        nodes = await retriever.aretrieve(query)
        ctx.set("retrieved_nodes", nodes)
        ctx.set("handler", "analytical")
        return ctx
    
    async def handle_summarization_query(self, ctx: Context):
        """处理总结性查询"""
        query = ctx.get("query")
        retriever = self.summary_index.as_retriever()
        nodes = await retriever.aretrieve(query)
        ctx.set("retrieved_nodes", nodes)
        ctx.set("handler", "summarization")
        return ctx
    
    @step
    async def generate_response(self, ctx: Context):
        """生成响应步骤"""
        query = ctx.get("query")
        nodes = ctx.get("retrieved_nodes")
        handler = ctx.get("handler")
        
        # 根据处理器类型选择不同的提示模板
        if handler == "factual":
            prompt_template = """基于以下事实信息回答问题：
            
            信息：
            {context}
            
            问题：{query}
            
            请提供准确的事实性答案："""
        elif handler == "analytical":
            prompt_template = """基于以下信息进行分析：
            
            信息：
            {context}
            
            问题：{query}
            
            请提供深入的分析："""
        else:  # summarization
            prompt_template = """基于以下内容进行总结：
            
            内容：
            {context}
            
            请提供简洁的总结："""
        
        # 生成响应
        from llama_index.llms.openai import OpenAI
        llm = OpenAI(model="gpt-4-turbo")
        
        context_text = "\n\n".join([node.text for node in nodes])
        prompt = prompt_template.format(
            context=context_text, 
            query=query
        )
        
        response = await llm.acomplete(prompt)
        ctx.set("response", response.text)
        return ctx
```

#### 3. 并行工作流

```python
from llama_index.core.workflow import Workflow, Context, step
import asyncio

class ParallelWorkflow(Workflow):
    def __init__(self, vector_index, keyword_index):
        super().__init__()
        self.vector_index = vector_index
        self.keyword_index = keyword_index
    
    @step
    async def parallel_retrieval(self, ctx: Context):
        """并行检索步骤"""
        query = ctx.get("query")
        
        # 定义并行任务
        async def vector_retrieval():
            retriever = self.vector_index.as_retriever(
                similarity_top_k=5
            )
            return await retriever.aretrieve(query)
        
        async def keyword_retrieval():
            retriever = self.keyword_index.as_retriever(
                similarity_top_k=5
            )
            return await retriever.aretrieve(query)
        
        # 并行执行
        vector_task = asyncio.create_task(vector_retrieval())
        keyword_task = asyncio.create_task(keyword_retrieval())
        
        vector_results, keyword_results = await asyncio.gather(
            vector_task, keyword_task
        )
        
        ctx.set("vector_results", vector_results)
        ctx.set("keyword_results", keyword_results)
        return ctx
    
    @step
    async def merge_results(self, ctx: Context):
        """结果合并步骤"""
        vector_results = ctx.get("vector_results")
        keyword_results = ctx.get("keyword_results")
        
        # 合并并去重
        all_nodes = vector_results + keyword_results
        unique_nodes = {}
        
        for node in all_nodes:
            if node.node_id not in unique_nodes:
                unique_nodes[node.node_id] = node
        
        merged_nodes = list(unique_nodes.values())
        
        # 按相关性排序
        merged_nodes.sort(key=lambda x: x.score if hasattr(x, 'score') else 0, reverse=True)
        
        ctx.set("merged_nodes", merged_nodes[:10])  # 取前10个
        return ctx
    
    @step
    async def rerank_results(self, ctx: Context):
        """重新排序步骤"""
        from llama_index.core.postprocessor import LLMRerank
        
        merged_nodes = ctx.get("merged_nodes")
        query = ctx.get("query")
        
        # 使用LLM重新排序
        reranker = LLMRerank(choice_batch_size=5, top_n=5)
        reranked_nodes = await reranker.apostprocess_nodes(
            merged_nodes, query_str=query
        )
        
        ctx.set("final_nodes", reranked_nodes)
        return ctx
```

### 高级工作流特性

#### 1. 工作流组合

```python
from llama_index.core.workflow import Workflow, Context, step

class SubWorkflowA(Workflow):
    @step
    async def process_a(self, ctx: Context):
        ctx.set("result_a", "Processed by A")
        return ctx

class SubWorkflowB(Workflow):
    @step
    async def process_b(self, ctx: Context):
        ctx.set("result_b", "Processed by B")
        return ctx

class MasterWorkflow(Workflow):
    def __init__(self):
        super().__init__()
        self.workflow_a = SubWorkflowA()
        self.workflow_b = SubWorkflowB()
    
    @step
    async def execute_subworkflows(self, ctx: Context):
        """执行子工作流"""
        # 执行工作流A
        result_a = await self.workflow_a.run(
            start_event=StartEvent(data=ctx.data)
        )
        ctx.update(result_a.data)
        
        # 执行工作流B
        result_b = await self.workflow_b.run(
            start_event=StartEvent(data=ctx.data)
        )
        ctx.update(result_b.data)
        
        return ctx
    
    @step
    async def combine_results(self, ctx: Context):
        """合并结果"""
        result_a = ctx.get("result_a")
        result_b = ctx.get("result_b")
        
        combined = f"{result_a} + {result_b}"
        ctx.set("final_result", combined)
        return ctx
```

#### 2. 错误处理和重试

```python
from llama_index.core.workflow import Workflow, Context, step
import asyncio
from tenacity import retry, stop_after_attempt, wait_exponential

class RobustWorkflow(Workflow):
    @step
    async def risky_operation(self, ctx: Context):
        """带有重试机制的风险操作"""
        
        @retry(
            stop=stop_after_attempt(3),
            wait=wait_exponential(multiplier=1, min=1, max=10)
        )
        async def call_external_api():
            # 模拟可能失败的外部API调用
            import random
            if random.random() < 0.3:  # 30%失败率
                raise Exception("API调用失败")
            return "API响应数据"
        
        try:
            data = await call_external_api()
            ctx.set("api_data", data)
        except Exception as e:
            ctx.set("api_error", str(e))
            # 使用备用数据源
            ctx.set("api_data", "备用数据")
        
        return ctx
    
    @step
    async def fallback_strategy(self, ctx: Context):
        """备用策略步骤"""
        if ctx.get("api_error"):
            print(f"检测到错误，使用备用策略：{ctx.get('api_error')}")
            # 执行备用逻辑
            ctx.set("processed_data", f"备用处理: {ctx.get('api_data')}")
        else:
            ctx.set("processed_data", f"正常处理: {ctx.get('api_data')}")
        
        return ctx
```

#### 3. 工作流持久化

```python
import json
from datetime import datetime
from llama_index.core.workflow import Workflow, Context, step

class PersistentWorkflow(Workflow):
    def __init__(self, storage_path="./workflow_states"):
        super().__init__()
        self.storage_path = storage_path
    
    async def save_state(self, workflow_id: str, ctx: Context):
        """保存工作流状态"""
        state_data = {
            "workflow_id": workflow_id,
            "timestamp": datetime.now().isoformat(),
            "data": ctx.data,
            "current_step": self.current_step
        }
        
        file_path = f"{self.storage_path}/{workflow_id}.json"
        with open(file_path, 'w', encoding='utf-8') as f:
            json.dump(state_data, f, ensure_ascii=False, indent=2)
    
    async def load_state(self, workflow_id: str) -> Context:
        """加载工作流状态"""
        file_path = f"{self.storage_path}/{workflow_id}.json"
        
        try:
            with open(file_path, 'r', encoding='utf-8') as f:
                state_data = json.load(f)
            
            ctx = Context(data=state_data["data"])
            self.current_step = state_data["current_step"]
            return ctx
        except FileNotFoundError:
            return Context()
    
    @step
    async def process_with_checkpoint(self, ctx: Context):
        """带有检查点的处理步骤"""
        workflow_id = ctx.get("workflow_id", "default")
        
        # 保存当前状态
        await self.save_state(workflow_id, ctx)
        
        # 执行处理逻辑
        ctx.set("processed", True)
        ctx.set("checkpoint_time", datetime.now().isoformat())
        
        return ctx
```

---

## 📊 工作流可视化

### 1. 使用Graphviz可视化

```python
from llama_index.core.workflow import Workflow
import graphviz

class VisualizableWorkflow(Workflow):
    def visualize(self, output_path="workflow.png"):
        """生成工作流可视化图"""
        dot = graphviz.Digraph(comment='Workflow Diagram')
        
        # 添加节点
        steps = self.get_steps()
        for i, step_name in enumerate(steps):
            dot.node(f"step_{i}", step_name, shape="box")
            
            # 添加边
            if i > 0:
                dot.edge(f"step_{i-1}", f"step_{i}")
        
        # 添加开始和结束节点
        dot.node("start", "Start", shape="circle")
        dot.node("end", "End", shape="circle")
        
        if steps:
            dot.edge("start", f"step_0")
            dot.edge(f"step_{len(steps)-1}", "end")
        
        # 渲染图像
        dot.render(output_path, format='png', cleanup=True)
        print(f"工作流图已保存到: {output_path}")

# 使用示例
workflow = VisualizableWorkflow()
# ... 添加步骤 ...
workflow.visualize("my_workflow.png")
```

### 2. 实时监控仪表板

```python
import streamlit as st
from llama_index.core.workflow import Workflow, Context, step
import pandas as pd
import time

class MonitorableWorkflow(Workflow):
    def __init__(self):
        super().__init__()
        self.metrics = []
    
    @step
    async def monitored_step(self, ctx: Context):
        """被监控的步骤"""
        step_start = time.time()
        
        # 执行实际工作
        query = ctx.get("query")
        ctx.set("processed_query", query.upper())
        
        step_end = time.time()
        
        # 记录指标
        self.metrics.append({
            "step": "monitored_step",
            "start_time": step_start,
            "end_time": step_end,
            "duration": step_end - step_start,
            "query": query
        })
        
        return ctx

def create_monitoring_dashboard(workflow):
    """创建Streamlit监控仪表板"""
    st.title("工作流执行监控")
    
    if st.button("执行工作流"):
        # 执行工作流
        result = await workflow.run(
            start_event=StartEvent(data={"query": "测试查询"})
        )
        
        st.success("工作流执行完成！")
        
        # 显示指标
        if workflow.metrics:
            df = pd.DataFrame(workflow.metrics)
            st.subheader("执行指标")
            st.dataframe(df)
            
            # 耗时图表
            st.subheader("步骤耗时")
            st.bar_chart(df.set_index("step")["duration"])
        
        # 显示结果
        st.subheader("执行结果")
        st.write(result.data)

# 启动仪表板
# streamlit run workflow_monitor.py
```

### 3. 交互式工作流设计器

```python
import networkx as nx
import matplotlib.pyplot as plt
from llama_index.core.workflow import Workflow

class InteractiveWorkflowDesigner:
    def __init__(self):
        self.workflow = Workflow()
        self.graph = nx.DiGraph()
        
    def add_step(self, step_name, step_func):
        """添加步骤到工作流"""
        self.workflow.add_step(step_name, step_func)
        
        # 更新图
        self.graph.add_node(step_name)
        if len(self.graph.nodes) > 1:
            # 连接前一个节点
            prev_node = list(self.graph.nodes)[-2]
            self.graph.add_edge(prev_node, step_name)
    
    def visualize_interactive(self):
        """交互式可视化"""
        fig, ax = plt.subplots(figsize=(10, 6))
        
        # 绘制图
        pos = nx.spring_layout(self.graph)
        nx.draw(self.graph, pos, with_labels=True, node_size=3000, 
                node_color='skyblue', font_size=10, ax=ax)
        
        # 添加标题
        ax.set_title("工作流设计图", fontsize=14)
        
        plt.tight_layout()
        plt.show()
    
    def export_workflow(self):
        """导出工作流定义"""
        workflow_def = {
            "name": "DesignedWorkflow",
            "steps": list(self.graph.nodes()),
            "edges": list(self.graph.edges())
        }
        
        import yaml
        with open("workflow_design.yaml", 'w') as f:
            yaml.dump(workflow_def, f, default_flow_style=False)
        
        return workflow_def

# 使用示例
designer = InteractiveWorkflowDesigner()

# 定义步骤函数
async def step1(ctx):
    ctx.set("step1", "done")
    return ctx

async def step2(ctx):
    ctx.set("step2", "done")
    return ctx

# 添加步骤
designer.add_step("数据加载", step1)
designer.add_step("数据处理", step2)

# 可视化
designer.visualize_interactive()

# 导出
workflow_def = designer.export_workflow()
```

### 实际应用案例

#### 案例1：智能客服工作流

```python
from llama_index.core.workflow import Workflow, Context, step

class CustomerServiceWorkflow(Workflow):
    def __init__(self, faq_index, policy_index, sentiment_analyzer):
        super().__init__()
        self.faq_index = faq_index
        self.policy_index = policy_index
        self.sentiment_analyzer = sentiment_analyzer
    
    @step
    async def analyze_sentiment(self, ctx: Context):
        """情感分析步骤"""
        query = ctx.get("query")
        
        # 分析用户情感
        sentiment = await self.sentiment_analyzer.analyze(query)
        ctx.set("sentiment", sentiment)
        
        # 紧急程度判断
        urgency_keywords = ["紧急", "立刻", "马上", "尽快", "故障", "错误"]
        is_urgent = any(keyword in query for keyword in urgency_keywords)
        ctx.set("is_urgent", is_urgent)
        
        return ctx
    
    @step
    async def classify_intent(self, ctx: Context):
        """意图分类步骤"""
        query = ctx.get("query")
        sentiment = ctx.get("sentiment")
        
        # 基于关键词的简单意图分类
        intent_keywords = {
            "faq": ["怎么", "如何", "为什么", "什么是", "怎样"],
            "policy": ["政策", "规定", "制度", "条款", "协议"],
            "complaint": ["投诉", "不满", "问题", "建议", "反馈"],
            "transaction": ["支付", "订单", "退款", "购买", "价格"]
        }
        
        detected_intent = "general"
        for intent, keywords in intent_keywords.items():
            if any(keyword in query for keyword in keywords):
                detected_intent = intent
                break
        
        # 情感影响意图
        if sentiment == "negative" and detected_intent == "general":
            detected_intent = "complaint"
        
        ctx.set("intent", detected_intent)
        return ctx
    
    @step
    async def retrieve_relevant_info(self, ctx: Context):
        """检索相关信息步骤"""
        query = ctx.get("query")
        intent = ctx.get("intent")
        
        if intent == "faq":
            retriever = self.faq_index.as_retriever(similarity_top_k=3)
        elif intent == "policy":
            retriever = self.policy_index.as_retriever(similarity_top_k=5)
        else:
            # 通用检索
            retriever = self.faq_index.as_retriever(similarity_top_k=5)
        
        nodes = await retriever.aretrieve(query)
        ctx.set("retrieved_nodes", nodes)
        return ctx
    
    @step
    async def generate_response(self, ctx: Context):
        """生成响应步骤"""
        query = ctx.get("query")
        intent = ctx.get("intent")
        sentiment = ctx.get("sentiment")
        is_urgent = ctx.get("is_urgent")
        nodes = ctx.get("retrieved_nodes")
        
        # 构建上下文
        context_text = "\n\n".join([node.text for node in nodes])
        
        # 根据意图和情感选择模板
        if sentiment == "negative":
            tone = " empathetic"
        else:
            tone = " friendly"
        
        if is_urgent:
            urgency_note = "（紧急问题，请尽快处理）"
        else:
            urgency_note = ""
        
        prompt = f"""作为客服助手{urgency_note}，请{tone}地回答用户问题。

用户问题：{query}
问题类型：{intent}
相关上下文：{context_text}

请提供专业、准确的回答："""
        
        from llama_index.llms.openai import OpenAI
        llm = OpenAI(model="gpt-4-turbo", temperature=0.3)
        
        response = await llm.acomplete(prompt)
        ctx.set("response", response.text)
        return ctx
    
    @step
    async def add_followup_questions(self, ctx: Context):
        """添加后续问题步骤"""
        intent = ctx.get("intent")
        response = ctx.get("response")
        
        # 根据意图生成后续问题
        followup_templates = {
            "faq": [
                "这个问题是否解决了您的疑问？",
                "您还需要了解其他相关功能吗？",
                "是否需要更详细的说明？"
            ],
            "policy": [
                "您是否想了解该政策的详细条款？",
                "是否需要联系相关部门的联系方式？",
                "您还有其他政策相关问题吗？"
            ],
            "complaint": [
                "我们正在处理您的问题，是否需要紧急回电？",
                "您希望如何接收处理进度更新？",
                "还有其他需要我们协助的问题吗？"
            ]
        }
        
        if intent in followup_templates:
            followups = followup_templates[intent]
            import random
            selected = random.sample(followups, min(2, len(followups)))
            
            enhanced_response = f"{response}\n\n后续问题：\n" + "\n".join([f"- {q}" for q in selected])
            ctx.set("enhanced_response", enhanced_response)
        else:
            ctx.set("enhanced_response", response)
        
        return ctx
```

#### 案例2：多文档研究助手工作流

```python
class ResearchAssistantWorkflow(Workflow):
    def __init__(self, paper_index, patent_index, news_index):
        super().__init__()
        self.paper_index = paper_index
        self.patent_index = patent_index
        self.news_index = news_index
    
    @step
    async def multi_source_retrieval(self, ctx: Context):
        """多源检索步骤"""
        query = ctx.get("query")
        
        # 并行检索多个数据源
        async def retrieve_papers():
            retriever = self.paper_index.as_retriever(similarity_top_k=10)
            return await retriever.aretrieve(query)
        
        async def retrieve_patents():
            retriever = self.patent_index.as_retriever(similarity_top_k=5)
            return await retriever.aretrieve(query)
        
        async def retrieve_news():
            retriever = self.news_index.as_retriever(similarity_top_k=5)
            return await retriever.aretrieve(query)
        
        paper_nodes, patent_nodes, news_nodes = await asyncio.gather(
            retrieve_papers(), retrieve_patents(), retrieve_news()
        )
        
        ctx.set("paper_nodes", paper_nodes)
        ctx.set("patent_nodes", patent_nodes)
        ctx.set("news_nodes", news_nodes)
        return ctx
    
    @step
    async def synthesize_information(self, ctx: Context):
        """信息合成步骤"""
        paper_nodes = ctx.get("paper_nodes")
        patent_nodes = ctx.get("patent_nodes")
        news_nodes = ctx.get("news_nodes")
        query = ctx.get("query")
        
        # 合成各个来源的信息
        synthesis_prompt = f"""请综合以下信息回答研究问题：

研究问题：{query}

学术论文内容：
{self._format_nodes(paper_nodes)}

专利信息：
{self._format_nodes(patent_nodes)}

行业新闻：
{self._format_nodes(news_nodes)}

请提供综合性的分析报告，包括：
1. 各个来源的主要观点
2. 不同来源的一致性和差异
3. 研究现状总结
4. 未来趋势预测

分析报告："""
        
        from llama_index.llms.openai import OpenAI
        llm = OpenAI(model="gpt-4-turbo", temperature=0.2)
        
        response = await llm.acomplete(synthesis_prompt)
        ctx.set("synthesis_report", response.text)
        return ctx
    
    def _format_nodes(self, nodes):
        """格式化节点内容"""
        formatted = []
        for i, node in enumerate(nodes[:5], 1):  # 限制前5个
            source = node.metadata.get("source", "未知来源")
            formatted.append(f"{i}. {source}: {node.text[:500]}...")
        return "\n\n".join(formatted)
```

---

## 📝 实践建议

### 1. 工作流设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| 单一职责 | 每个步骤只做一件事 | 检索步骤只负责检索，不负责生成 |
| 可组合性 | 步骤可以组合成更大的工作流 | 将预处理工作流作为子工作流 |
| 可测试性 | 每个步骤可以独立测试 | 为每个步骤编写单元测试 |
| 可监控性 | 步骤执行状态可以监控 | 添加指标收集和日志记录 |

### 2. 性能优化建议

- **并行化**：将独立的步骤设计为并行执行
- **缓存**：对重复查询的结果进行缓存
- **懒加载**：延迟加载昂贵的资源
- **批处理**：将多个小任务合并为批处理任务
- **超时控制**：为每个步骤设置合理的超时时间

### 3. 错误处理策略

```python
class ErrorHandlingWorkflow(Workflow):
    @step
    async def robust_step(self, ctx: Context):
        """健壮的步骤实现"""
        try:
            # 尝试主要逻辑
            result = await self._main_logic(ctx)
            ctx.set("result", result)
            ctx.set("error", None)
        except Exception as e:
            # 记录错误
            ctx.set("error", str(e))
            
            # 尝试备用逻辑
            try:
                fallback_result = await self._fallback_logic(ctx)
                ctx.set("result", fallback_result)
                ctx.set("used_fallback", True)
            except Exception as fallback_e:
                # 最终失败处理
                ctx.set("result", f"处理失败: {fallback_e}")
                ctx.set("failed", True)
        
        return ctx
    
    async def _main_logic(self, ctx):
        # 主要逻辑实现
        pass
    
    async def _fallback_logic(self, ctx):
        # 备用逻辑实现
        pass
```

---

## 🚀 下一步

完成今天的课程后，您需要做到：

1. 理解LlamaIndex WorkFlow的核心概念和优势
2. 掌握基础工作流的设计和实现方法
3. 能够实现条件分支、并行执行等高级工作流
4. 掌握工作流的可视化技术
5. 能够将工作流应用于实际业务场景

**建议练习**：
1. 设计一个包含3个步骤的简单工作流
2. 为工作流添加条件分支逻辑
3. 实现工作流的可视化展示
4. 将工作流应用于实际的业务场景


下一课: [[LlamaIndex与大模型开发-02-索引与检索.md]]
