---
tags:
  - RAG
  - Naive-RAG
  - 基础
---

# Naive RAG-02: Embedding与向量数据库

## 📖 课程概述

本课程介绍Embedding向量化技术、向量相似度计算方法、语义检索的topK设置策略，以及向量数据库的使用，为RAG系统的核心检索技术奠定基础。

---

## 📊 Embedding向量化

### 什么是Embedding

**Embedding** 是将文本、图像等非结构化数据转换为高维向量空间的过程，使得语义相似的内容在向量空间中距离较近。

### 常用Embedding模型

#### 1. OpenAI Embeddings

```python
from langchain.embeddings import OpenAIEmbeddings

# 初始化OpenAI Embeddings
openai_embeddings = OpenAIEmbeddings(
    model="text-embedding-ada-002",
    openai_api_key="your-api-key"
)

# 文本嵌入
text = "人工智能技术在医疗领域的应用"
embedding = openai_embeddings.embed_query(text)
print(f"向量维度: {len(embedding)}")
print(f"向量示例: {embedding[:5]}")
```

#### 2. HuggingFace Embeddings

```python
from langchain.embeddings import HuggingFaceEmbeddings

# 初始化HuggingFace Embeddings
huggingface_embeddings = HuggingFaceEmbeddings(
    model="BAAI/bge-large-zh-v1.5",
    model_kwargs={'device': 'cpu'},
    encode_kwargs={'normalize_embeddings': True}
)

# 文本嵌入
text = "机器学习算法分类"
embedding = huggingface_embeddings.embed_query(text)
print(f"向量维度: {len(embedding)}")
```

#### 3. 本地Embedding模型

```python
from sentence_transformers import SentenceTransformer

# 加载本地模型
model = SentenceTransformer('all-MiniLM-L6-v2')

# 文本嵌入
sentences = ["人工智能", "机器学习", "深度学习"]
embeddings = model.encode(sentences)
print(f"生成 {len(embeddings)} 个向量，每个向量维度: {len(embeddings[0])}")
```

### Embedding选择策略

| 模型 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| OpenAI | 高质量、易用 | 需API密钥、成本高 | 生产环境、高质量需求 |
| HuggingFace | 开源、灵活 | 需本地部署 | 离线环境、成本敏感 |
| 本地模型 | 完全控制 | 需要GPU资源 | 研究开发、定制化 |

---

## 🔢 向量相似度计算

### 常用相似度计算方法

#### 1. 余弦相似度 (Cosine Similarity)

```python
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

def cosine_similarity_score(vec1, vec2):
    """
    计算两个向量的余弦相似度
    """
    return np.dot(vec1, vec2) / (np.linalg.norm(vec1) * np.linalg.norm(vec2))

# 示例
vec1 = np.array([0.1, 0.2, 0.3, 0.4])
vec2 = np.array([0.2, 0.3, 0.4, 0.5])
similarity = cosine_similarity_score(vec1, vec2)
print(f"余弦相似度: {similarity:.4f}")
```

#### 2. 欧氏距离 (Euclidean Distance)

```python
from sklearn.metrics.pairwise import euclidean_distances

def euclidean_distance(vec1, vec2):
    """
    计算两个向量的欧氏距离
    """
    return np.linalg.norm(vec1 - vec2)

# 示例
distance = euclidean_distance(vec1, vec2)
print(f"欧氏距离: {distance:.4f}")
```

#### 3. 点积相似度 (Dot Product)

```python
def dot_product_similarity(vec1, vec2):
    """
    计算两个向量的点积相似度
    """
    return np.dot(vec1, vec2)

# 示例
similarity = dot_product_similarity(vec1, vec2)
print(f"点积相似度: {similarity:.4f}")
```

### 相似度计算优化

#### 1. 批量计算

```python
def batch_cosine_similarity(query_vec, doc_vectors):
    """
    批量计算查询向量与文档向量的相似度
    """
    similarities = []
    for doc_vec in doc_vectors:
        similarity = cosine_similarity_score(query_vec, doc_vec)
        similarities.append(similarity)
    return similarities

# 示例
query_vec = np.array([0.1, 0.2, 0.3, 0.4])
doc_vectors = [
    np.array([0.2, 0.3, 0.4, 0.5]),
    np.array([0.5, 0.4, 0.3, 0.2]),
    np.array([0.1, 0.2, 0.3, 0.4])
]
similarities = batch_cosine_similarity(query_vec, doc_vectors)
print(f"批量相似度: {similarities}")
```

#### 2. 向量化计算

```python
def vectorized_cosine_similarity(query_vec, doc_matrix):
    """
    向量化批量计算相似度
    """
    query_vec = query_vec.reshape(1, -1)
    similarities = cosine_similarity(query_vec, doc_matrix)[0]
    return similarities

# 示例
doc_matrix = np.array([
    [0.2, 0.3, 0.4, 0.5],
    [0.5, 0.4, 0.3, 0.2],
    [0.1, 0.2, 0.3, 0.4]
])
similarities = vectorized_cosine_similarity(query_vec, doc_matrix)
print(f"向量化相似度: {similarities}")
```

---

## 🔍 语义检索-topK设置

### TopK检索原理

**TopK** 是指从向量数据库中检索与查询向量最相似的K个文档。

### TopK设置策略

#### 1. 基础TopK检索

```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings

# 初始化向量数据库
embeddings = OpenAIEmbeddings()
vector_store = FAISS.from_documents(documents, embeddings)

# 检索最相似的K个文档
query = "什么是机器学习"
k = 5  # 检索5个最相似的文档
docs = vector_store.similarity_search(query, k=k)

print(f"检索到 {len(docs)} 个文档")
for i, doc in enumerate(docs):
    print(f"文档 {i+1}: {doc.page_content[:100]}...")
```

#### 2. 带分数的TopK检索

```python
# 带分数的检索
docs_with_scores = vector_store.similarity_search_with_score(query, k=k)

for doc, score in docs_with_scores:
    print(f"文档: {doc.page_content[:50]}... 分数: {score:.4f}")
```

#### 3. 过滤检索

```python
# 带过滤条件的检索
filter_condition = {"source": "document1.pdf"}
filtered_docs = vector_store.similarity_search(
    query, 
    k=k, 
    filter=filter_condition
)

print(f"过滤后检索到 {len(filtered_docs)} 个文档")
```

### TopK参数优化

#### 1. K值选择策略

| K值 | 优点 | 缺点 | 适用场景 |
|-----|------|------|----------|
| 小K (1-3) | 精度高、响应快 | 可能遗漏相关信息 | 简单问答、精确匹配 |
| 中K (5-10) | 平衡精度和召回率 | 适中性能 | 通用场景 |
| 大K (20+) | 召回率高 | 精度可能下降、性能影响 | 复杂问题、需要全面信息 |

#### 2. 动态K值调整

```python
def dynamic_top_k(query, base_k=5, threshold=0.7):
    """
    动态调整K值
    """
    # 先检索少量文档
    initial_docs = vector_store.similarity_search(query, k=base_k)
    if not initial_docs:
        return []
    
    # 获取最高相似度分数
    scores = [score for _, score in vector_store.similarity_search_with_score(query, k=base_k)]
    max_score = max(scores) if scores else 0
    
    # 根据分数调整K值
    if max_score < threshold:
        # 分数低，增加K值以获取更多结果
        k = min(base_k * 2, 20)  # 最多20个
    else:
        k = base_k
    
    return vector_store.similarity_search(query, k=k)

# 示例
dynamic_docs = dynamic_top_k(query)
print(f"动态K值检索到 {len(dynamic_docs)} 个文档")
```

---

## 🗄️ 向量数据库

### 常用向量数据库

#### 1. FAISS (Facebook AI Similarity Search)

```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings

# 初始化FAISS
embeddings = OpenAIEmbeddings()
vector_store = FAISS.from_documents(documents, embeddings)

# 保存和加载
vector_store.save_local("faiss_index")
loaded_store = FAISS.load_local("faiss_index", embeddings)
```

#### 2. ChromaDB

```python
from langchain.vectorstores import Chroma

# 初始化Chroma
chroma_store = Chroma.from_documents(documents, embeddings)

# 保存和加载
chroma_store.persist()
loaded_chroma = Chroma(persist_directory="chroma_db", embedding_function=embeddings)
```

#### 3. Pinecone

```python
from langchain.vectorstores import Pinecone
import pinecone

# 初始化Pinecone
pinecone.init(api_key="your-api-key", environment="your-env")
index_name = "rag-demo"

# 初始化Pinecone向量存储
pinecone_store = Pinecone.from_documents(documents, embeddings, index_name=index_name)
```

#### 4. Milvus

```python
from langchain.vectorstores import Milvus

# 初始化Milvus
milvus_store = Milvus.from_documents(documents, embeddings, connection_args={"host": "localhost", "port": "19530"})
```

### 向量数据库选择策略

| 数据库 | 优点 | 缺点 | 适用场景 |
|--------|------|------|----------|
| FAISS | 本地部署、高性能 | 内存限制 | 小到中型数据集 |
| Chroma | 轻量级、易用 | 功能相对简单 | 开发测试、小型项目 |
| Pinecone | 云服务、可扩展 | 成本较高 | 生产环境、大规模数据 |
| Milvus | 开源、可扩展 | 部署复杂 | 企业级应用 |

### 向量数据库优化

#### 1. 索引优化

```python
# FAISS索引优化
index = faiss.IndexFlatIP(embeddings_dimension)  # 内积索引
index = faiss.IndexIVFFlat(embeddings_dimension, nlist=100)  # IVF索引
index = faiss.IndexIVFPQ(embeddings_dimension, nlist=100, m=8, bits=8)  # PQ索引

# 创建优化的FAISS向量存储
optimized_store = FAISS(
    embedding_function=embeddings,
    index=index,
    docstore=docstore,
    index_to_docstore_id=index_to_docstore_id
)
```

#### 2. 分片策略

```python
def shard_vector_store(vector_store, shard_size=1000):
    """
    向量数据库分片
    """
    all_docs = vector_store.similarity_search("", k=vector_store.index.ntotal)
    
    # 分片
    shards = []
    for i in range(0, len(all_docs), shard_size):
        shard_docs = all_docs[i:i+shard_size]
        shard_store = FAISS.from_documents(shard_docs, embeddings)
        shards.append(shard_store)
    
    return shards

# 示例
shards = shard_vector_store(vector_store)
print(f"创建 {len(shards)} 个分片")
```

#### 3. 混合检索策略

```python
def hybrid_retrieval(query, vector_store, keyword_store, alpha=0.7):
    """
    混合检索：向量检索 + 关键词检索
    """
    # 向量检索
    vector_docs = vector_store.similarity_search(query, k=5)
    
    # 关键词检索
    keyword_docs = keyword_store.similarity_search(query, k=3)
    
    # 合并结果（可根据相关性评分加权）
    combined_docs = []
    for doc in vector_docs:
        combined_docs.append((doc, alpha))
    
    for doc in keyword_docs:
        combined_docs.append((doc, 1-alpha))
    
    # 按相关性排序
    combined_docs.sort(key=lambda x: x[1], reverse=True)
    
    return [doc for doc, _ in combined_docs]

# 示例
hybrid_results = hybrid_retrieval(query, vector_store, keyword_store)
print(f"混合检索结果: {len(hybrid_results)} 个文档")
```

---

## 📝 实践建议

### 1. Embedding模型选择

- **生产环境**：优先选择OpenAI Embeddings或高质量的HuggingFace模型
- **离线环境**：选择本地部署的SentenceTransformer模型
- **成本敏感**：考虑开源模型如BGE、E5等

### 2. 相似度计算优化

- 对于大规模数据，使用向量化计算提高性能
- 根据数据特点选择合适的相似度度量方法
- 考虑使用近似最近邻算法(ANN)加速检索

### 3. TopK参数调优

- 初始设置K=5-10，根据实际效果调整
- 对于复杂问题，可适当增加K值
- 结合动态K值调整策略提高检索质量

### 4. 向量数据库选择

- 小型项目：ChromaDB或FAISS
- 生产环境：Pinecone或Milvus
- 需要混合检索：考虑自定义解决方案

---

## 🚀 下一步

完成今天的课程后，您应该能够：

1. 理解Embedding向量化技术原理
2. 掌握向量相似度计算方法
3. 实现语义检索的TopK设置
4. 使用向量数据库进行高效检索
5. 优化向量数据库性能

**下一课**：Naive RAG-03 - 应用实战

下一课: [[Naive-RAG-03-应用实战.md]]
