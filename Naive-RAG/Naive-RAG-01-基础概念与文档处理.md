---
tags:
  - RAG
  - Naive-RAG
  - 核心概念
  - 基础
---

# Naive RAG-01: 基础概念与文档处理

## 📖 课程概述

本课程介绍LLM的缺陷、RAG的基本概念、范式演进，以及知识库构建的核心技术，包括文档加载、提取和分块策略。

---

## 🔍 LLM的缺陷介绍

### 核心问题

1. **知识时效性**
   - 训练数据截止，无法获取最新信息
   - 知识更新需要重新训练，成本高昂

2. **幻觉问题**
   - 生成看似合理但实际错误的信息
   - 无法区分事实和虚构内容

3. **领域适应性**
   - 在专业领域知识不足
   - 无法处理特定行业的专业术语和规范

4. **可追溯性缺失**
   - 无法提供信息来源
   - 难以验证答案的准确性

---

## 🎯 RAG概念介绍

### 什么是RAG

**RAG (Retrieval-Augmented Generation)** 检索增强生成，是一种将外部知识库与大语言模型结合的技术。

### 核心思想

- **检索**：从外部知识库中获取相关信息
- **增强**：将检索到的信息作为上下文输入给LLM
- **生成**：基于增强的上下文生成更准确的回答

### RAG的优势

1. **知识更新**：无需重新训练模型，只需更新知识库
2. **减少幻觉**：基于事实信息生成答案
3. **可解释性**：可以提供信息来源和依据
4. **领域适配**：可以针对特定领域构建专用知识库

---

## 🔄 RAG的范式演进

### 第一代：Naive RAG
- **特点**：简单的检索-生成流程
- **结构**：文档 → 分块 → 向量化 → 检索 → 生成
- **问题**：检索精度低，上下文理解有限

### 第二代：Advanced RAG
- **特点**：优化的检索策略和上下文管理
- **改进**：
  - 更好的分块策略
  - 混合检索（关键词+语义）
  - 上下文压缩和重排序
- **优势**：提升检索精度和答案质量

### 第三代：Modular RAG
- **特点**：模块化、可配置的RAG系统
- **组件**：
  - 检索模块（多种检索策略）
  - 增强模块（上下文处理）
  - 生成模块（多模型支持）
- **优势**：灵活性和可扩展性

---

## 📚 知识库构建-文档加载和提取

### 文档加载器

#### 常见文档格式支持

```python
from langchain.document_loaders import (
    PyPDFLoader,           # PDF文档
    TextLoader,           # 纯文本
    CSVLoader,            # CSV文件
    UnstructuredMarkdownLoader,  # Markdown
    UnstructuredWordDocumentLoader,  # Word文档
    UnstructuredExcelLoader,   # Excel表格
    WebBaseLoader,        # 网页内容
    DirectoryLoader       # 批量加载目录
)
```

#### 实际案例

```python
from langchain.document_loaders import PyPDFLoader

# 加载PDF文档
loader = PyPDFLoader("path/to/document.pdf")
documents = loader.load()

# 查看文档信息
print(f"文档数量: {len(documents)}")
print(f"第一个文档内容: {documents[0].page_content[:500]}")
print(f"文档元数据: {documents[0].metadata}")
```

### 文档提取策略

#### 1. 结构化提取

```python
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

# 加载文档
loader = PyPDFLoader("technical_document.pdf")
documents = loader.load()

# 文档分块
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    length_function=len,
)
chunks = text_splitter.split_documents(documents)
```

#### 2. 元数据提取

```python
# 自定义元数据提取
def extract_metadata(documents):
    enhanced_docs = []
    for doc in documents:
        metadata = {
            **doc.metadata,
            "source": doc.metadata.get("source", ""),
            "page": doc.metadata.get("page", 0),
            "chunk_id": hash(doc.page_content) % 10000,
            "timestamp": datetime.now().isoformat()
        }
        enhanced_docs.append(Document(
            page_content=doc.page_content,
            metadata=metadata
        ))
    return enhanced_docs
```

---

## 🔧 知识库构建-文档分块策略

### 分块的重要性

- **优化检索精度**：合适的块大小影响检索效果
- **控制上下文长度**：避免超出模型上下文限制
- **保持语义完整性**：保持相关信息的完整性

### 分块策略

#### 1. 固定大小分块

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

# 基于字符的分块
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # 每块1000字符
    chunk_overlap=200,    # 重叠200字符
    length_function=len,  # 使用字符长度
)
```

#### 2. 语义分块

```python
from langchain.text_splitter import CharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS
import numpy as np

def semantic_chunking(text, chunk_size=500, similarity_threshold=0.8):
    """
    基于语义相似性的分块
    """
    embeddings = OpenAIEmbeddings()
    sentences = text.split('。')
    
    chunks = []
    current_chunk = ""
    
    for i, sentence in enumerate(sentences):
        if len(current_chunk) + len(sentence) <= chunk_size:
            current_chunk += sentence + "。"
        else:
            # 计算当前块和下一个句子的相似性
            if current_chunk:
                chunks.append(current_chunk.strip())
            current_chunk = sentence + "。"
    
    if current_chunk:
        chunks.append(current_chunk.strip())
    
    return chunks
```

#### 3. 递归分块

```python
# 递归字符分块（推荐）
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=[
        "\n\n", "\n", "。", "！", "？", ".", "!", "?",
        "，", ",", " ", ""  # 中文和英文分隔符
    ]
)
```

### 分块优化策略

#### 1. 重叠策略

```python
# 设置合适的重叠大小
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,  # 重叠20%，保持上下文连续性
    separators=["\n\n", "\n", "。", "！", "？", ".", "!", "?", "，", ",", " ", ""]
)
```

#### 2. 智能分块

```python
def intelligent_chunking(documents, strategy="semantic"):
    """
    智能分块策略
    """
    if strategy == "semantic":
        # 基于语义的分块
        return semantic_chunking(documents)
    elif strategy == "hierarchical":
        # 层次化分块
        return hierarchical_chunking(documents)
    elif strategy == "fixed":
        # 固定大小分块
        return fixed_chunking(documents)
    else:
        raise ValueError(f"未知的分块策略: {strategy}")
```

---

## 📝 实践建议

### 1. 分块大小选择

- **通用文档**：500-1000字符
- **技术文档**：1000-1500字符
- **对话记录**：200-500字符
- **法律文档**：1500-2000字符

### 2. 重叠大小设置

- 一般设置为块大小的20%-30%
- 保持语义连续性
- 避免信息丢失

### 3. 分块质量检查

```python
def chunk_quality_check(chunks):
    """
    检查分块质量
    """
    quality_metrics = {
        "total_chunks": len(chunks),
        "avg_chunk_size": np.mean([len(chunk) for chunk in chunks]),
        "chunks_too_small": len([c for c in chunks if len(c) < 100]),
        "chunks_too_large": len([c for c in chunks if len(c) > 2000]),
        "unique_content": len(set(chunks))
    }
    return quality_metrics
```

---

## 🚀 下一步

完成今天的课程后，您需要做到：

1. 理解LLM的核心缺陷和RAG的解决方案
2. 掌握RAG的基本概念和范式演进
3. 熟练使用文档加载器处理不同格式
4. 实现多种文档分块策略
5. 评估分块质量并进行优化

**下一课**：Naive RAG-02 - Embedding与向量数据库

下一课: [[Naive-RAG-02-Embedding与向量数据库.md]]
