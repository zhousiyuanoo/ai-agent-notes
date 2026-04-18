---
tags:
  - LangChain
  - 核心概念
  - 基础
---



## 📖 课程概述

本课程介绍LangChain的核心概念、体系架构、常用组件中的ModelIO、提示词模板和输出解析器，为后续的LangChain应用开发奠定基础。

---

## 🎯 LangChain介绍

### 什么是LangChain

**LangChain** 是一个开源框架，用于构建基于语言模型的复杂应用程序。它提供了将语言模型与其他计算资源连接起来的组件和接口。

### 核心特性

1. **模块化设计**：可组合的组件，便于构建复杂应用
2. **多模型支持**：支持多种LLM模型（OpenAI、Claude、本地模型等）
3. **工具集成**：内置工具调用、记忆管理、文档处理等功能
4. **链式编排**：通过LCEL（LangChain Expression Language）实现声明式编排

### 应用场景

- **智能问答系统**：结合知识库的问答应用
- **文档处理**：文档分析、总结、提取
- **聊天机器人**：多轮对话、记忆持久化
- **自动化任务**：工作流自动化、任务编排
- **数据分析**：结合数据库的智能分析

---

## 🏗️ 体系介绍

### LangChain架构

```
┌─────────────────────────────────────────────────────────────┐
│                    LangChain 架构                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │   Models        │  │   Prompts      │  │   Memory       │ │
│  │ (LLM/ChatModel) │  │ (Templates)    │  │ (Buffers)      │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │   Chains        │  │   Agents      │  │   Tools        │ │
│  │ (Sequences)     │  │ (ReAct)       │  │ (Functions)    │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │   Indexes       │  │   Output Parsers │  │   Utils        │ │
│  │ (Vector Stores) │  │ (Structured)   │  │ (Helpers)      │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 核心组件

#### 1. Models（模型）

- **LLM**：文本生成模型
- **ChatModel**：对话模型
- **Text Embedding Models**：文本嵌入模型

#### 2. Prompts（提示词）

- **Prompt Templates**：提示词模板
- **Example Selectors**：示例选择器
- **Output Parsers**：输出解析器

#### 3. Chains（链）

- **LLMChain**：简单的LLM链
- **SequentialChain**：顺序链
- **RouterChain**：路由链
- **TransformChain**：转换链

#### 4. Memory（记忆）

- **BufferMemory**：缓冲记忆
- **SummaryMemory**：摘要记忆
- **ConversationBufferMemory**：对话缓冲记忆
- **KnowledgeGraphMemory**：知识图谱记忆

#### 5. Agents（代理）

- **ReAct Agent**：推理行动代理
- **Self-Ask Agent**：自问自答代理
- **Plan-and-Execute Agent**：计划执行代理

#### 6. Tools（工具）

- **Function Tools**：函数工具
- **Vector Store Tools**：向量存储工具
- **Database Tools**：数据库工具
- **Web Search Tools**：网络搜索工具

---

## 🔧 常用组件介绍之ModelIO讲解

### ModelIO概述

**ModelIO** 是LangChain中处理模型输入输出的核心组件，包括：

- **Input**：模型的输入处理
- **Output**：模型的输出处理
- **Streaming**：流式输出处理

### LLM（文本生成模型）

#### 基本使用

```python
from langchain.llms import OpenAI

# 初始化LLM
llm = OpenAI(
    model_name="gpt-3.5-turbo-instruct",
    temperature=0.7,
    max_tokens=1000,
    openai_api_key="your-api-key"
)

# 基本调用
response = llm("请解释什么是人工智能")
print(response)
```

#### 参数配置

```python
# 配置LLM参数
llm_config = {
    "model_name": "gpt-3.5-turbo-instruct",
    "temperature": 0.3,           # 创造性程度 (0-2)
    "max_tokens": 2000,          # 最大token数
    "top_p": 0.9,               # 核心采样
    "frequency_penalty": 0.1,    # 频率惩罚
    "presence_penalty": 0.1,    # 存在惩罚
    "n": 1,                     # 生成数量
    "best_of": 1,              # 选择最佳结果
}

llm = OpenAI(**llm_config)
```

#### 流式输出

```python
# 流式输出
for chunk in llm.stream("请详细解释机器学习的基本概念"):
    print(chunk, end="", flush=True)
```

### ChatModel（对话模型）

#### 基本使用

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import HumanMessage, SystemMessage, AIMessage

# 初始化ChatModel
chat_model = ChatOpenAI(
    model_name="gpt-4",
    temperature=0.7,
    openai_api_key="your-api-key"
)

# 构建消息列表
messages = [
    SystemMessage(content="你是一个专业的AI助手"),
    HumanMessage(content="请解释什么是深度学习")
]

# 调用模型
response = chat_model(messages)
print(response.content)
```

#### 多轮对话

```python
# 多轮对话示例
def chat_with_ai(messages):
    """与AI进行多轮对话"""
    response = chat_model(messages)
    messages.append(response)
    return messages

# 初始化对话
conversation = [
    SystemMessage(content="你是一个专业的AI助手"),
    HumanMessage(content="什么是机器学习？")
]

# 进行多轮对话
for i in range(3):
    conversation = chat_with_ai(conversation)
    print(f"AI回复 {i+1}: {conversation[-1].content}")
    
    # 用户输入新消息
    user_input = input("您的问题: ")
    conversation.append(HumanMessage(content=user_input))
```

### Text Embedding Models（文本嵌入模型）

#### 基本使用

```python
from langchain.embeddings import OpenAIEmbeddings, HuggingFaceEmbeddings

# OpenAI Embeddings
openai_embeddings = OpenAIEmbeddings(
    model="text-embedding-ada-002",
    openai_api_key="your-api-key"
)

# HuggingFace Embeddings
huggingface_embeddings = HuggingFaceEmbeddings(
    model="BAAI/bge-large-zh-v1.5",
    model_kwargs={'device': 'cpu'},
    encode_kwargs={'normalize_embeddings': True}
)

# 文本嵌入
text = "人工智能技术在医疗领域的应用"
embedding = openai_embeddings.embed_query(text)
print(f"向量维度: {len(embedding)}")
print(f"向量示例: {embedding[:5]}")
```

#### 批量嵌入

```python
# 批量嵌入
texts = [
    "机器学习算法分类",
    "深度学习在计算机视觉中的应用",
    "自然语言处理技术发展"
]

embeddings = openai_embeddings.embed_documents(texts)
print(f"生成 {len(embeddings)} 个向量")
```

---

## 📝 常用组件之提示词模板

### Prompt Templates概述

**Prompt Templates** 是LangChain中用于构建和管理提示词的核心组件，支持动态变量注入、模板复用等功能。

### 基础PromptTemplate

```python
from langchain.prompts import PromptTemplate

# 简单的提示词模板
template = """
请根据以下信息回答用户的问题。

背景信息: {background}
用户问题: {question}

请提供详细、准确的回答。
"""

prompt = PromptTemplate(
    template=template,
    input_variables=["background", "question"]
)

# 使用模板
formatted_prompt = prompt.format(
    background="我是AI助手，专门回答技术问题",
    question="什么是机器学习？"
)

print(formatted_prompt)
```

### ChatPromptTemplate

```python
from langchain.prompts import ChatPromptTemplate
from langchain.schema import SystemMessage, HumanMessage, AIMessage

# 对话提示词模板
chat_template = ChatPromptTemplate.from_messages([
    ("system", "你是一个{role}，擅长{domain}领域。"),
    ("human", "请回答以下问题：{question}"),
    ("ai", "我理解了，让我来回答您的问题。"),
    ("human", "{follow_up}")
])

# 使用模板
messages = chat_template.format_messages(
    role="专业咨询师",
    domain="人工智能",
    question="什么是深度学习？",
    follow_up="请用简单的语言解释"
)

for message in messages:
    print(f"{type(message).__name__}: {message.content}")
```

### Few-shot Prompt Template

```python
from langchain.prompts import FewShotPromptTemplate

# 示例
examples = [
    {
        "question": "什么是机器学习？",
        "answer": "机器学习是人工智能的一个分支，通过算法让计算机从数据中学习模式。"
    },
    {
        "question": "什么是深度学习？",
        "answer": "深度学习是机器学习的一个子集，使用神经网络进行学习，能够处理复杂的非线性关系。"
    }
]

# 少样本提示词模板
few_shot_prompt = FewShotPromptTemplate(
    example_prompt=PromptTemplate(
        input_variables=["question", "answer"],
        template="问题: {question}\n答案: {answer}"
    ),
    examples=examples,
    suffix="\n问题: {input_question}\n答案:",
    input_variables=["input_question"],
    example_separator="\n\n"
)

# 使用模板
formatted_prompt = few_shot_prompt.format(input_question="什么是监督学习？")
print(formatted_prompt)
```

### 动态Prompt Template

```python
from langchain.prompts import StringPromptTemplate
from typing import Dict

# 自定义动态提示词模板
class CustomPromptTemplate(StringPromptTemplate):
    template: str
    example_prompt: PromptTemplate
    
    def format(self, **kwargs) -> str:
        # 添加动态内容
        kwargs["timestamp"] = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        kwargs["model_info"] = "GPT-4"
        
        return super().format(**kwargs)

# 使用自定义模板
custom_template = """
时间: {timestamp}
模型: {model_info}

请根据以下信息回答问题：
{context}

问题: {question}
"""

custom_prompt = CustomPromptTemplate(
    template=custom_template,
    input_variables=["context", "question"],
    example_prompt=PromptTemplate(
        input_variables=["context", "question"],
        template="上下文: {context}\n问题: {question}"
    )
)

formatted_prompt = custom_prompt.format(
    context="人工智能是计算机科学的一个分支",
    question="什么是人工智能？"
)

print(formatted_prompt)
```

---

## 🔧 常用组件之输出解析器

### Output Parsers概述

**Output Parsers** 是LangChain中用于解析和格式化模型输出的组件，支持将模型的自然语言输出转换为结构化数据。

### StrOutputParser

```python
from langchain.output_parsers import StrOutputParser

# 字符串输出解析器
str_parser = StrOutputParser()

# 使用示例
llm_response = "人工智能是计算机科学的一个分支，致力于创建能够执行通常需要人类智能的任务的系统。"
parsed_result = str_parser.parse(llm_response)

print(f"原始输出: {llm_response}")
print(f"解析结果: {parsed_result}")
```

### PydanticOutputParser

```python
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field
from typing import List

# 定义输出结构
class TechConcept(BaseModel):
    name: str = Field(description="技术概念名称")
    definition: str = Field(description="技术概念定义")
    applications: List[str] = Field(description="应用领域")
    advantages: List[str] = Field(description="优势特点")

# Pydantic输出解析器
pydantic_parser = PydanticOutputParser(pydantic_object=TechConcept)

# 构建提示词
template = """
请解释以下技术概念：

{format_instructions}

概念：{concept}
"""

prompt = PromptTemplate(
    template=template,
    input_variables=["concept"],
    partial_variables={"format_instructions": pydantic_parser.get_format_instructions()}
)

# 使用示例
chain = prompt | llm | pydantic_parser

result = chain.invoke({
    "concept": "机器学习"
})

print(f"概念名称: {result.name}")
print(f"定义: {result.definition}")
print(f"应用领域: {result.applications}")
print(f"优势特点: {result.advantages}")
```

### CommaSeparatedOutputParser

```python
from langchain.output_parsers import CommaSeparatedOutputParser

# 逗号分隔输出解析器
comma_parser = CommaSeparatedOutputParser()

# 构建提示词
template = """
请列出以下技术的主要应用领域，用逗号分隔：

{format_instructions}

技术：{technology}
"""

prompt = PromptTemplate(
    template=template,
    input_variables=["technology"],
    partial_variables={"format_instructions": comma_parser.get_format_instructions()}
)

# 使用示例
chain = prompt | llm | comma_parser

result = chain.invoke({
    "technology": "人工智能"
})

print(f"应用领域: {result}")
```

### StructuredOutputParser

```python
from langchain.output_parsers import StructuredOutputParser
from langchain.prompts import PromptTemplate

# 结构化输出解析器
structured_parser = StructuredOutputParser.from_response_schemas({
    "summary": "技术概念的简要总结",
    "key_features": "主要特点列表",
    "use_cases": "应用场景列表",
    "challenges": "面临的挑战列表"
})

# 构建提示词
template = """
请分析以下技术概念：

{format_instructions}

概念：{concept}
"""

prompt = PromptTemplate(
    template=template,
    input_variables=["concept"],
    partial_variables={"format_instructions": structured_parser.get_format_instructions()}
)

# 使用示例
chain = prompt | llm | structured_parser

result = chain.invoke({
    "concept": "深度学习"
})

print(f"摘要: {result['summary']}")
print(f"主要特点: {result['key_features']}")
print(f"应用场景: {result['use_cases']}")
print(f"挑战: {result['challenges']}")
```

---

## 📝 实践建议

### 1. Model选择策略

- **生产环境**：优先选择GPT-4或Claude等高质量模型
- **开发测试**：使用GPT-3.5或本地模型降低成本
- **特定任务**：根据任务特点选择合适的模型

### 2. Prompt设计原则

- **清晰明确**：提供足够的上下文和指导
- **结构化输出**：使用输出解析器规范输出格式
- **示例引导**：通过few-shot示例提高输出质量
- **错误处理**：考虑输出可能的不完整或错误情况

### 3. 性能优化

- **批量处理**：对于大量文本，使用批量嵌入
- **缓存机制**：缓存常用的提示词和嵌入结果
- **流式输出**：对于长文本生成，使用流式输出
- **错误重试**：实现自动重试机制处理API错误

---

## 🚀 下一步

完成今天的课程后，需要做到：

1. 理解LangChain的核心概念和架构
2. 掌握ModelIO组件的使用
3. 熟练使用提示词模板
4. 实现输出解析和结构化处理
5. 构建基本的LangChain应用


下一课: [[LangChain-02-链与记忆机制.md]]
