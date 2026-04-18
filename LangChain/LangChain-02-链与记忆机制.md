---
tags:
  - LangChain
  - 记忆管理
  - 基础
---



## 📖 课程概述

本课程介绍LangChain中的链（Chains）、LCEL（LangChain Expression Language）、记忆机制，并通过电商客服智能反馈处理系统的实战案例，帮助您掌握LangChain的核心编程模式。

---

## 🔄 Langchain中的链以及LCEL

### 什么是Chain

**Chain** 是LangChain中将多个组件连接起来的基本构建块，用于构建复杂的处理流程。

### 基础Chain类型

#### 1. LLMChain

```python
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate
from langchain.llms import OpenAI

# 初始化LLM
llm = OpenAI(temperature=0.9)

# 创建提示词模板
template = """请根据以下信息回答用户的问题。

背景信息: {background}
用户问题: {question}

请提供详细、准确的回答。"""
prompt = PromptTemplate(template=template, input_variables=["background", "question"])

# 创建LLMChain
llm_chain = LLMChain(llm=llm, prompt=prompt)

# 使用Chain
response = llm_chain.run({
    "background": "我是AI客服助手，专门处理客户反馈",
    "question": "如何提高客户满意度？"
})

print(response)
```

#### 2. SequentialChain

```python
from langchain.chains import SequentialChain

# 第一个Chain：分析问题
analysis_prompt = PromptTemplate(
    input_variables=["question"],
    template="请分析以下问题：{question}\n\n分析结果："
)
analysis_chain = LLMChain(llm=llm, prompt=analysis_prompt, output_key="analysis")

# 第二个Chain：生成解决方案
solution_prompt = PromptTemplate(
    input_variables=["analysis"],
    template="基于以下分析，请提供解决方案：\n\n分析：{analysis}\n\n解决方案："
)
solution_chain = LLMChain(llm=llm, prompt=solution_prompt, output_key="solution")

# 创建顺序Chain
sequential_chain = SequentialChain(
    chains=[analysis_chain, solution_chain],
    input_variables=["question"],
    output_variables=["analysis", "solution"]
)

# 使用顺序Chain
result = sequential_chain({
    "question": "如何提高客户满意度？"
})

print(f"分析结果: {result['analysis']}")
print(f"解决方案: {result['solution']}")
```

#### 3. RouterChain

```python
from langchain.chains.router import MultiPromptChain
from langchain.chains.router.llm_router import LLMRouterChain
from langchain.prompts import PromptTemplate

# 定义不同的提示词模板
prompt_infos = [
    {
        "name": "技术支持",
        "description": "回答技术相关的问题",
        "prompt": PromptTemplate.from_template("你是技术专家，请回答：{input}")
    },
    {
        "name": "客户服务",
        "description": "回答客户服务相关的问题",
        "prompt": PromptTemplate.from_template("你是客户服务专家，请回答：{input}")
    },
    {
        "name": "销售咨询",
        "description": "回答销售相关的问题",
        "prompt": PromptTemplate.from_template("你是销售专家，请回答：{input}")
    }
]

# 创建RouterChain
router_chain = MultiPromptChain(
    router_chain=LLMRouterChain.from_llm(llm, prompt_infos),
    destination_chains={
        p_info["name"]: LLMChain(llm=llm, prompt=p_info["prompt"])
        for p_info in prompt_infos
    },
    default_chain=LLMChain(llm=llm, prompt=PromptTemplate.from_template("通用回答：{input}")),
    verbose=True
)

# 使用RouterChain
response = router_chain.run("如何提高网站加载速度？")
print(response)
```

### LCEL (LangChain Expression Language)

#### 基础LCEL用法

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI

# 初始化ChatModel
chat_model = ChatOpenAI(model="gpt-3.5-turbo")

# 创建提示词模板
prompt = ChatPromptTemplate.from_template("请翻译成英文：{text}")

# 创建输出解析器
output_parser = StrOutputParser()

# 使用LCEL构建Chain
chain = prompt | chat_model | output_parser

# 运行Chain
result = chain.invoke({"text": "你好，世界！"})
print(result)
```

#### 复杂LCEL链

```python
from langchain_core.runnables import RunnablePassthrough, RunnableLambda

# 复杂的LCEL链
def analyze_sentiment(text):
    """分析文本情感"""
    return "positive" if "好" in text else "negative"

# 构建Chain
complex_chain = (
    RunnablePassthrough.assign(text=lambda x: x["input_text"])  # 传递输入文本
    | RunnableLambda(analyze_sentiment)  # 情感分析
    | ChatPromptTemplate.from_template("根据情感{sentiment}生成回复：{text}")  # 生成回复
    | chat_model  # 调用模型
    | StrOutputParser()  # 解析输出
)

# 使用复杂Chain
result = complex_chain.invoke({"input_text": "这个产品真好用！"})
print(f"情感分析: {result}")
```

#### 并行处理

```python
from langchain_core.runnables import RunnableParallel

# 并行处理Chain
parallel_chain = RunnableParallel({
    "translation": prompt | chat_model | output_parser,  # 翻译
    "summary": RunnableLambda(lambda x: x["text"][:50] + "...")  # 摘要
})

# 使用并行Chain
result = parallel_chain.invoke({"text": "这是一个很长的文本，需要翻译和摘要处理。"})
print(f"翻译结果: {result['translation']}")
print(f"摘要结果: {result['summary']}")
```

---

## 🛍️ 应用实战-电商客服智能反馈处理系统

### 系统架构

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   用户反馈      │    │   智能分析      │    │   生成回复      │
│ (客户问题)      │───▶│ (问题分类+情感) │───▶│ (个性化回复)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
       │                       │
       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│   反馈数据库    │    │   知识库        │
│ (历史反馈)      │◀───│ (标准回复)      │
└─────────────────┘    └─────────────────┘
```

### 实现步骤

#### 1. 环境准备

```python
# 安装依赖
!pip install langchain openai faiss-cpu pandas

# 导入必要的库
from langchain.chains import LLMChain, SequentialChain
from langchain.prompts import PromptTemplate
from langchain.llms import OpenAI
from langchain.memory import ConversationBufferMemory
import pandas as pd
```

#### 2. 反馈问题分类Chain

```python
# 问题分类提示词
classification_prompt = PromptTemplate(
    input_variables=["feedback"],
    template="""
    请对以下客户反馈进行分类，并分析情感倾向：
    
    反馈内容：{feedback}
    
    分类结果（产品问题/物流问题/服务问题/其他）：
    情感倾向（正面/负面/中性）：
    """
)

# 初始化分类LLM
classification_llm = OpenAI(temperature=0)

# 创建分类Chain
classification_chain = LLMChain(
    llm=classification_llm,
    prompt=classification_prompt,
    output_key="classification"
)
```

#### 3. 情感分析Chain

```python
# 情感分析提示词
sentiment_prompt = PromptTemplate(
    input_variables=["feedback"],
    template="""
    请分析以下客户反馈的情感倾向：
    
    反馈内容：{feedback}
    
    情感分数（-1到1，-1为极度负面，1为极度正面）：
    情感描述：
    """
)

# 创建情感分析Chain
sentiment_chain = LLMChain(
    llm=OpenAI(temperature=0),
    prompt=sentiment_prompt,
    output_key="sentiment"
)
```

#### 4. 个性化回复生成Chain

```python
# 回复生成提示词
response_prompt = PromptTemplate(
    input_variables=["classification", "sentiment", "feedback"],
    template="""
    根据以下信息生成客户回复：
    
    反馈内容：{feedback}
    问题分类：{classification}
    情感倾向：{sentiment}
    
    回复要求：
    1. 语气友好专业
    2. 针对具体问题提供解决方案
    3. 体现对客户感受的理解
    4. 提供后续跟进方式
    
    回复内容：
    """
)

# 创建回复生成Chain
response_chain = LLMChain(
    llm=OpenAI(temperature=0.7),
    prompt=response_prompt,
    output_key="response"
)
```

#### 5. 顺序Chain整合

```python
# 创建顺序Chain
customer_service_chain = SequentialChain(
    chains=[classification_chain, sentiment_chain, response_chain],
    input_variables=["feedback"],
    output_variables=["classification", "sentiment", "response"],
    verbose=True
)

# 使用客服Chain
feedback = "我收到的产品有质量问题，非常失望！"
result = customer_service_chain({"feedback": feedback})

print(f"问题分类: {result['classification']}")
print(f"情感分析: {result['sentiment']}")
print(f"生成回复: {result['response']}")
```

#### 6. 带记忆的客服系统

```python
# 初始化记忆
memory = ConversationBufferMemory(memory_key="chat_history")

# 带记忆的客服Chain
memory_customer_chain = customer_service_chain | (
    lambda x: {
        "classification": x["classification"],
        "sentiment": x["sentiment"],
        "response": x["response"],
        "history": memory.chat_memory.messages
    }
)

# 使用带记忆的客服系统
feedback1 = "产品发货太慢了"
result1 = memory_customer_chain.invoke({"feedback": feedback1})
memory.save_context({"input": feedback1}, {"output": result1["response"]})

feedback2 = "我想取消订单"
result2 = memory_customer_chain.invoke({"feedback": feedback2})
memory.save_context({"input": feedback2}, {"output": result2["response"]})

print(f"第一次回复: {result1['response']}")
print(f"第二次回复: {result2['response']}")
print(f"对话历史: {memory.load_memory_variables({})['chat_history']}")
```

### 系统优化

#### 1. 知识库集成

```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings

# 加载知识库
knowledge_base = FAISS.load_local("customer_service_kb", OpenAIEmbeddings())

# 知识检索函数
def retrieve_knowledge(query, k=3):
    """从知识库检索相关信息"""
    docs = knowledge_base.similarity_search(query, k=k)
    return "\n".join([doc.page_content for doc in docs])

# 集成知识库的回复生成
def enhanced_response_generation(feedback, classification, sentiment):
    """增强版回复生成，包含知识库信息"""
    # 检索相关知识
    knowledge = retrieve_knowledge(feedback)
    
    # 增强提示词
    enhanced_prompt = PromptTemplate(
        input_variables=["feedback", "classification", "sentiment", "knowledge"],
        template="""
        根据以下信息生成客户回复：
        
        反馈内容：{feedback}
        问题分类：{classification}
        情感倾向：{sentiment}
        相关知识：{knowledge}
        
        回复要求：
        1. 语气友好专业
        2. 针对具体问题提供解决方案
        3. 体现对客户感受的理解
        4. 提供后续跟进方式
        5. 参考相关知识库内容
        
        回复内容：
        """
    )
    
    # 生成回复
    response_chain = LLMChain(llm=OpenAI(temperature=0.7), prompt=enhanced_prompt)
    return response_chain.run({
        "feedback": feedback,
        "classification": classification,
        "sentiment": sentiment,
        "knowledge": knowledge
    })
```

#### 2. 反馈分类优化

```python
# 使用Few-shot提示优化分类
few_shot_classification_prompt = PromptTemplate(
    input_variables=["feedback", "examples"],
    template="""
    请对以下客户反馈进行分类，参考以下示例：
    
    示例：
    {examples}
    
    反馈内容：{feedback}
    
    分类结果（产品问题/物流问题/服务问题/其他）：
    """
)

# 示例数据
examples = """
反馈："产品无法启动" → 产品问题
反馈："快递延迟三天" → 物流问题
反馈："客服态度不好" → 服务问题
反馈："价格太贵了" → 其他
"""

# 优化后的分类Chain
optimized_classification_chain = LLMChain(
    llm=OpenAI(temperature=0),
    prompt=few_shot_classification_prompt,
    output_key="classification"
)
```

---

## 🧠 常用组件之记忆

### 记忆类型

#### 1. ConversationBufferMemory

```python
from langchain.memory import ConversationBufferMemory

# 初始化缓冲记忆
buffer_memory = ConversationBufferMemory()

# 添加对话历史
buffer_memory.save_context({"input": "你好"}, {"output": "你好！有什么可以帮助您的吗？"})
buffer_memory.save_context({"input": "我想了解产品信息"}, {"output": "当然，我们的产品有以下特点..."})

# 加载记忆
history = buffer_memory.load_memory_variables({})
print(f"对话历史: {history['history']}")
```

#### 2. ConversationSummaryMemory

```python
from langchain.memory import ConversationSummaryMemory
from langchain.chat_models import ChatOpenAI

# 初始化摘要记忆
summary_memory = ConversationSummaryMemory(llm=ChatOpenAI(), memory_key="chat_history")

# 添加对话
summary_memory.save_context({"input": "你好"}, {"output": "你好！有什么可以帮助您的吗？"})
summary_memory.save_context({"input": "我想了解产品信息"}, {"output": "当然，我们的产品有以下特点..."})

# 获取摘要
summary = summary_memory.load_memory_variables({})
print(f"对话摘要: {summary['chat_history']}")
```

#### 3. ConversationBufferWindowMemory

```python
from langchain.memory import ConversationBufferWindowMemory

# 窗口记忆（只保留最近3轮对话）
window_memory = ConversationBufferWindowMemory(k=3)

# 添加多轮对话
for i in range(5):
    window_memory.save_context(
        {"input": f"问题 {i+1}"}, 
        {"output": f"回答 {i+1}"}
    )

# 获取记忆
history = window_memory.load_memory_variables({})
print(f"窗口记忆内容: {history['history']}")
```

#### 4. ConversationKGMemory

```python
from langchain.memory import ConversationKGMemory

# 知识图谱记忆
kg_memory = ConversationKGMemory(llm=ChatOpenAI(), memory_key="history")

# 添加知识
kg_memory.save_context(
    {"input": "我叫张三，是贵公司的客户"},
    {"output": "欢迎您，张三！很高兴为您服务。"}
)

# 查询知识
facts = kg_memory.load_memory_variables({})
print(f"知识图谱事实: {facts['history']}")
```

### 记忆在Chain中的应用

#### 1. 带记忆的QA系统

```python
from langchain.chains import ConversationalRetrievalChain

# 初始化向量数据库
vector_store = FAISS.from_documents(documents, embeddings)

# 创建带记忆的检索QA链
conversational_qa = ConversationalRetrievalChain.from_llm(
    llm=llm,
    retriever=vector_store.as_retriever(),
    memory=ConversationBufferMemory(memory_key="chat_history", return_messages=True)
)

# 使用带记忆的QA系统
response = conversational_qa({"question": "什么是机器学习？"})
print(response['answer'])

response = conversational_qa({"question": "它有什么应用？"})
print(response['answer'])
```

#### 2. 多轮对话管理

```python
def multi_turn_conversation(initial_question, follow_up_questions):
    """
    多轮对话管理
    """
    # 初始化对话
    conversation = [initial_question]
    responses = []
    
    # 第一轮对话
    response = conversational_qa({"question": initial_question})
    responses.append(response['answer'])
    conversation.append(response['answer'])
    
    # 后续对话
    for question in follow_up_questions:
        response = conversational_qa({"question": question})
        responses.append(response['answer'])
        conversation.append(response['answer'])
    
    return responses, conversation

# 示例使用
initial = "什么是深度学习？"
follow_ups = ["它和机器学习有什么区别？", "有哪些应用场景？"]

responses, conversation = multi_turn_conversation(initial, follow_ups)
for i, resp in enumerate(responses):
    print(f"问题 {i+1}: {conversation[i*2]}")
    print(f"回答 {i+1}: {resp}\n")
```

---

## 📝 实践建议

### 1. Chain设计原则

- **单一职责**：每个Chain应该只负责一个特定的任务
- **模块化设计**：将复杂任务分解为多个简单的Chain
- **错误处理**：在每个Chain中添加适当的错误处理
- **性能考虑**：对于耗时操作，考虑异步执行

### 2. 记忆管理策略

- **选择合适的记忆类型**：根据对话长度和复杂度选择
- **定期清理记忆**：避免记忆过大影响性能
- **敏感信息处理**：注意记忆中可能包含的敏感信息
- **多轮对话优化**：使用窗口记忆或摘要记忆管理长对话

### 3. 系统优化技巧

- **缓存机制**：缓存常用的Chain结果
- **并行处理**：对于独立任务使用并行Chain
- **监控日志**：记录Chain的执行过程和结果
- **用户反馈**：收集用户对生成回复的反馈

---

## 🚀 下一步

完成今天的课程后，您需要做到：

1. 理解LangChain的Chain和LCEL概念
2. 构建复杂的Chain流程
3. 实现记忆机制管理对话历史
4. 开发实际的客服智能反馈系统
5. 优化Chain性能和用户体验


下一课: [[LangChain-03-RAG集成与实战.md]]
