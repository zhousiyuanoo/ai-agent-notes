---
tags:
  - RAG
  - Naive-RAG
  - 实战应用
  - 基础
---

# Naive RAG-03: 应用实战

## 📖 课程概述

本课程通过两个实际应用案例，展示Naive RAG技术的实战应用：HR制度智能问答系统和医疗实体命名混合检索系统，帮助您掌握RAG系统的完整开发流程。

---

## 🏢 应用实战-向量检索HR制度智能问答系统

### 系统架构

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   用户查询      │    │   向量检索      │    │   LLM生成      │
│ (HR制度问题)    │───▶│ (HR文档向量)    │───▶│ (回答生成)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
       │                       │
       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│   HR文档库      │    │   知识库构建    │
│ (PDF/Word等)    │◀───│ (分块+Embedding)│
└─────────────────┘    └─────────────────┘
```

### 实现步骤

#### 1. 环境准备

```python
# 安装依赖
!pip install langchain openai faiss-cpu pypdf

# 导入必要的库
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS
from langchain.llms import OpenAI
from langchain.chains import RetrievalQA
```

#### 2. HR文档加载与预处理

```python
# 加载HR制度文档
def load_hr_documents(doc_paths):
    """
    加载HR制度文档
    """
    documents = []
    for path in doc_paths:
        if path.endswith('.pdf'):
            loader = PyPDFLoader(path)
            docs = loader.load()
        elif path.endswith('.docx'):
            loader = UnstructuredWordDocumentLoader(path)
            docs = loader.load()
        else:
            continue
        
        documents.extend(docs)
    
    return documents

# 示例使用
hr_docs = load_hr_documents([
    "hr_policies.pdf",
    "employee_handbook.docx",
    "compensation_guidelines.pdf"
])
```

#### 3. 文档分块策略

```python
# HR文档分块配置
hr_text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=800,          # 每块800字符
    chunk_overlap=150,        # 重叠150字符
    separators=["\n\n", "\n", "。", "！", "？", ".", "!", "?", "，", ",", " "]
)

# 分块处理
hr_chunks = hr_text_splitter.split_documents(hr_docs)

print(f"共分块 {len(hr_chunks)} 个文档片段")
```

#### 4. 向量化与向量数据库构建

```python
# 初始化Embedding模型
hr_embeddings = OpenAIEmbeddings(
    model="text-embedding-ada-002",
    openai_api_key="your-api-key"
)

# 创建向量数据库
hr_vector_store = FAISS.from_documents(hr_chunks, hr_embeddings)

# 保存向量数据库
hr_vector_store.save_local("hr_vector_db")
```

#### 5. 检索QA链构建

```python
# 初始化LLM
hr_llm = OpenAI(
    model_name="gpt-3.5-turbo",
    temperature=0,
    openai_api_key="your-api-key"
)

# 创建检索QA链
hr_qa_chain = RetrievalQA.from_chain_type(
    llm=hr_llm,
    chain_type="stuff",
    retriever=hr_vector_store.as_retriever(
        search_kwargs={"k": 3}  # 检索3个最相关的文档
    ),
    return_source_documents=True
)
```

#### 6. 智能问答实现

```python
def hr_qa_system(query):
    """
    HR制度智能问答系统
    """
    # 检索相关文档
    result = hr_qa_chain({"query": query})
    
    # 提取答案和来源
    answer = result["result"]
    sources = result["source_documents"]
    
    # 格式化输出
    response = {
        "answer": answer,
        "sources": [doc.metadata["source"] for doc in sources],
        "relevance_scores": [doc.metadata.get("score", 0) for doc in sources]
    }
    
    return response

# 示例查询
query = "公司的年假制度是什么？"
response = hr_qa_system(query)
print(f"答案: {response['answer']}")
print(f"来源文档: {response['sources']}")
```

#### 7. 系统优化

```python
# 优化检索策略
optimized_retriever = hr_vector_store.as_retriever(
    search_type="mmr",          # 最大边际相关性检索
    search_kwargs={
        "k": 5,                # 检索5个文档
        "lambda_mult": 0.5      # MMR平衡参数
    }
)

# 优化QA链
optimized_hr_qa = RetrievalQA.from_chain_type(
    llm=hr_llm,
    chain_type="map_reduce",    # map_reduce链类型
    retriever=optimized_retriever,
    return_source_documents=True
)
```

### 系统特点

1. **精准检索**：基于语义的向量检索，匹配用户意图
2. **答案溯源**：提供答案的来源文档，增强可信度
3. **灵活配置**：可调整检索参数和链类型
4. **易于扩展**：支持新增HR文档

---

## 🏥 应用实战-混合检索医疗实体命名实战

### 系统架构

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   用户查询      │    │   混合检索      │    │   LLM生成      │
│ (医疗实体名)    │───▶│ (向量+关键词)   │───▶│ (命名建议)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
       │                       │
       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   医疗知识库    │    │   向量数据库    │    │   关键词索引    │
│ (医学文献)      │◀───│ (Embedding)    │◀───│ (关键词)       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 实现步骤

#### 1. 医疗知识库构建

```python
# 医疗文档加载
def load_medical_documents(doc_paths):
    """
    加载医疗知识文档
    """
    medical_docs = []
    for path in doc_paths:
        if path.endswith('.pdf'):
            loader = PyPDFLoader(path)
            docs = loader.load()
        elif path.endswith('.txt'):
            loader = TextLoader(path)
            docs = loader.load()
        else:
            continue
        
        medical_docs.extend(docs)
    
    return medical_docs

# 示例使用
medical_docs = load_medical_documents([
    "medical_terminology.pdf",
    "disease_guidelines.txt",
    "drug_manual.pdf"
])
```

#### 2. 混合检索策略实现

```python
from langchain.retrievers import EnsembleRetriever
from langchain.vectorstores import Chroma
from langchain.retrievers import BM25Retriever

# 向量检索器
vector_store = Chroma.from_documents(medical_docs, embeddings)
vector_retriever = vector_store.as_retriever(search_kwargs={"k": 4})

# 关键词检索器 (BM25)
bm25_retriever = BM25Retriever.from_documents(medical_docs)
bm25_retriever.k = 4

# 混合检索器
ensemble_retriever = EnsembleRetriever(
    retrievers=[vector_retriever, bm25_retriever],
    weights=[0.6, 0.4]  # 向量检索权重60%，关键词检索权重40%
)
```

#### 3. 医疗实体命名系统

```python
# 初始化医疗LLM
medical_llm = OpenAI(
    model_name="gpt-4",
    temperature=0.3,
    openai_api_key="your-api-key"
)

# 创建医疗QA链
medical_qa_chain = RetrievalQA.from_chain_type(
    llm=medical_llm,
    chain_type="refine",
    retriever=ensemble_retriever,
    return_source_documents=True
)

def medical_entity_naming(query):
    """
    医疗实体命名系统
    """
    result = medical_qa_chain({"query": query})
    
    # 提取命名建议和依据
    naming_suggestion = result["result"]
    sources = result["source_documents"]
    
    # 分析命名依据
    analysis = {
        "suggestion": naming_suggestion,
        "medical_sources": [doc.metadata["source"] for doc in sources],
        "confidence": calculate_confidence(naming_suggestion, sources)
    }
    
    return analysis

# 示例查询
query = "新型冠狀病毒肺炎的医学命名是什么？"
response = medical_entity_naming(query)
print(f"命名建议: {response['suggestion']}")
print(f"医学依据: {response['medical_sources']}")
print(f"置信度: {response['confidence']:.2f}")
```

#### 4. 命名建议优化

```python
def enhanced_medical_naming(query, context=None):
    """
    增强版医疗实体命名
    """
    # 添加上下文信息（如果提供）
    if context:
        query = f"{context}\n\n{query}"
    
    # 检索相关医学知识
    result = medical_qa_chain({"query": query})
    
    # 提取命名建议
    suggestion = result["result"]
    
    # 生成命名依据报告
    report = generate_naming_report(suggestion, result["source_documents"])
    
    return {
        "suggestion": suggestion,
        "report": report,
        "sources": result["source_documents"]
    }

# 命名报告生成
def generate_naming_report(suggestion, sources):
    """
    生成命名依据报告
    """
    report = {
        "suggestion": suggestion,
        "supporting_evidence": [],
        "contradictory_evidence": [],
        "confidence_level": "medium"
    }
    
    for source in sources:
        content = source.page_content.lower()
        if suggestion.lower() in content:
            report["supporting_evidence"].append(source.metadata["source"])
        elif "alternative" in content or "also known as" in content:
            report["contradictory_evidence"].append(source.metadata["source"])
    
    # 根据证据数量调整置信度
    if len(report["supporting_evidence"]) > len(report["contradictory_evidence"]):
        report["confidence_level"] = "high"
    elif len(report["contradictory_evidence"]) > 0:
        report["confidence_level"] = "low"
    
    return report
```

### 系统特点

1. **混合检索**：结合向量检索和关键词检索的优势
2. **医学专业性**：基于权威医学文献提供命名建议
3. **置信度评估**：提供命名建议的置信度评估
4. **依据报告**：生成详细的命名依据报告

---

## 🛠️ 实战技巧与最佳实践

### 1. 文档质量优化

```python
def optimize_document_quality(documents):
    """
    优化文档质量
    """
    optimized_docs = []
    for doc in documents:
        # 清理文档内容
        cleaned_content = clean_document_content(doc.page_content)
        
        # 添加元数据
        metadata = {
            **doc.metadata,
            "document_quality": assess_quality(cleaned_content),
            "processing_timestamp": datetime.now().isoformat()
        }
        
        optimized_docs.append(Document(
            page_content=cleaned_content,
            metadata=metadata
        ))
    
    return optimized_docs

# 文档质量评估
def assess_quality(content):
    """
    评估文档质量
    """
    quality_metrics = {
        "length": len(content),
        "readability": calculate_readability(content),
        "relevance_score": 0.8  # 根据业务逻辑计算
    }
    return quality_metrics
```

### 2. 检索结果排序优化

```python
def rerank_retrieval_results(query, documents, top_k=5):
    """
    重新排序检索结果
    """
    # 初始检索
    initial_results = vector_store.similarity_search(query, k=10)
    
    # 使用LLM重新排序
    reranker_prompt = PromptTemplate(
        template="""
        请根据以下查询和文档内容，对文档进行排序。
        查询: {query}
        
        文档列表:
        {documents}
        
        请返回按相关性从高到低排序的文档ID列表。
        """,
        input_variables=["query", "documents"]
    )
    
    reranker_chain = reranker_prompt | llm | StrOutputParser()
    
    # 生成排序结果
    reranked_ids = reranker_chain.invoke({
        "query": query,
        "documents": "\n".join([f"{i+1}. {doc.page_content[:100]}..." for i, doc in enumerate(initial_results)])
    })
    
    # 解析排序结果
    reranked_docs = [initial_results[int(id)-1] for id in reranked_ids.split() if id.isdigit()]
    
    return reranked_docs[:top_k]
```

### 3. 错误处理与 fallback 机制

```python
def robust_qa_system(query, fallback_llm=None):
    """
    健壮的QA系统，包含错误处理和fallback机制
    """
    try:
        # 主QA链
        result = qa_chain({"query": query})
        return result["result"]
    
    except Exception as e:
        print(f"主QA链出错: {str(e)}")
        
        # fallback到备用LLM
        if fallback_llm:
            fallback_result = fallback_llm(query)
            return fallback_result
        
        # 最终fallback：简单回答
        return "抱歉，我无法回答这个问题。请尝试提供更具体的信息。"
```

---

## 📊 性能监控与优化

### 1. 检索性能监控

```python
import time
from functools import wraps

def monitor_retrieval_performance(func):
    """
    检索性能监控装饰器
    """
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        
        result = func(*args, **kwargs)
        
        end_time = time.time()
        duration = end_time - start_time
        
        print(f"检索耗时: {duration:.3f}秒")
        
        return result
    
    return wrapper

# 应用装饰器
@monitor_retrieval_performance
def enhanced_retrieval(query, k=5):
    """
    增强版检索，带性能监控
    """
    return vector_store.similarity_search(query, k=k)
```

### 2. 系统日志记录

```python
import logging

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

def log_qa_interaction(query, answer, sources):
    """
    记录QA交互日志
    """
    logger.info(f"用户查询: {query}")
    logger.info(f"系统回答: {answer}")
    logger.info(f"使用文档: {sources}")
    
    # 存储到数据库或文件
    save_interaction_log(query, answer, sources)
```

---

## 🚀 下一步

完成今天的课程后，您需要做到：

1. 构建完整的Naive RAG问答系统
2. 实现混合检索策略
3. 开发特定领域的RAG应用
4. 优化RAG系统的性能和准确性
5. 处理实际应用中的常见问题

**下一课**：[[LangChain-01-基础组件介绍]]