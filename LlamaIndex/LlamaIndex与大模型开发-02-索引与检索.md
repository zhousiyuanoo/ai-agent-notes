---
tags:
  - LlamaIndex
  - 基础
---

# LlamaIndex与大模型开发-02: 索引与检索

## 📖 课程概述

本课程深入探讨LlamaIndex的文档索引、向量存储、检索器和查询引擎。课程涵盖多种索引结构、检索策略、查询优化以及响应合成与评估，帮助构建高效、准确的检索增强生成系统。

---

## 🗂️ 文档索引与向量存储

### 1. 索引类型与选择

#### 索引类型概览

LlamaIndex提供了多种索引结构，每种适合不同的使用场景：

```python
class IndexTypeOverview:
    """索引类型概览"""
    
    INDEX_TYPES = {
        "vector_store_index": {
            "description": "向量存储索引，基于语义相似度检索",
            "strengths": ["语义理解能力强", "适合模糊查询", "扩展性好"],
            "weaknesses": ["计算成本高", "需要向量化模型", "可能错过关键词匹配"],
            "best_for": ["语义搜索", "问答系统", "文档推荐"],
            "implementation": "VectorStoreIndex"
        },
        
        "tree_index": {
            "description": "树索引，分层组织文档",
            "strengths": ["支持分层查询", "适合长文档", "可解释性强"],
            "weaknesses": ["构建成本高", "查询复杂度高", "不适用于短文档"],
            "best_for": ["长文档摘要", "层次化内容", "结构化文档"],
            "implementation": "TreeIndex"
        },
        
        "keyword_table_index": {
            "description": "关键词表索引，基于关键词匹配",
            "strengths": ["检索速度快", "内存占用低", "关键词匹配精确"],
            "weaknesses": ["语义理解有限", "受限于关键词", "无法处理同义词"],
            "best_for": ["精确关键词搜索", "文档分类", "快速检索"],
            "implementation": "KeywordTableIndex"
        },
        
        "graph_index": {
            "description": "图索引，基于实体关系",
            "strengths": ["关系推理能力强", "支持多跳查询", "可发现隐藏关联"],
            "weaknesses": ["构建复杂", "需要关系数据", "计算资源需求高"],
            "best_for": ["知识图谱", "关系查询", "复杂推理"],
            "implementation": "KnowledgeGraphIndex"
        },
        
        "composite_index": {
            "description": "复合索引，组合多种索引类型",
            "strengths": ["结合各索引优点", "适应多种查询", "鲁棒性强"],
            "weaknesses": ["实现复杂", "维护成本高", "需要调优"],
            "best_for": ["复杂应用", "多场景需求", "生产系统"],
            "implementation": "ComposableGraph"
        }
    }
    
    def recommend_index(self, requirements):
        """根据需求推荐索引类型"""
        scores = {}
        
        for index_type, info in self.INDEX_TYPES.items():
            score = 0
            
            # 语义理解需求
            if requirements.get("semantic_understanding", False) and "语义理解能力强" in info["strengths"]:
                score += 3
            
            # 速度需求
            if requirements.get("speed_priority", False) and "检索速度快" in info["strengths"]:
                score += 2
            
            # 可解释性需求
            if requirements.get("explainability", False) and "可解释性强" in info["strengths"]:
                score += 2
            
            # 文档长度
            doc_length = requirements.get("document_length", "medium")
            if doc_length == "long" and "适合长文档" in info["strengths"]:
                score += 2
            elif doc_length == "short" and "适合长文档" not in info["strengths"]:
                score += 1
            
            # 查询复杂度
            query_complexity = requirements.get("query_complexity", "simple")
            if query_complexity == "complex" and "关系推理能力强" in info["strengths"]:
                score += 2
            
            scores[index_type] = score
        
        # 返回得分最高的索引类型
        return max(scores, key=scores.get)
```

#### 索引选择决策树

```
是否主要基于语义相似度？
├── 是 → 向量存储索引
├── 否 → 文档是否有明显层次结构？
│   ├── 是 → 树索引
│   ├── 否 → 是否需要精确关键词匹配？
│       ├── 是 → 关键词表索引
│       ├── 否 → 是否需要关系推理？
│           ├── 是 → 图索引
│           ├── 否 → 复合索引
```

### 2. 向量索引详解

#### 向量索引架构

```python
from llama_index.core import VectorStoreIndex
from llama_index.core.schema import TextNode
from typing import List, Optional
import numpy as np

class VectorIndexBuilder:
    """向量索引构建器"""
    
    def __init__(self, embed_model=None, vector_store=None):
        """
        初始化向量索引构建器
        
        Args:
            embed_model: 嵌入模型，用于将文本转换为向量
            vector_store: 向量存储后端（如FAISS、Pinecone、Weaviate等）
        """
        self.embed_model = embed_model or self._get_default_embed_model()
        self.vector_store = vector_store or self._get_default_vector_store()
        self.index = None
        
    def _get_default_embed_model(self):
        """获取默认嵌入模型"""
        try:
            from llama_index.embeddings.openai import OpenAIEmbedding
            
            return OpenAIEmbedding(
                model="text-embedding-ada-002",
                timeout=30,
                max_retries=3
            )
        except ImportError:
            # 回退到本地模型
            from llama_index.embeddings.huggingface import HuggingFaceEmbedding
            
            return HuggingFaceEmbedding(
                model_name="BAAI/bge-small-zh-v1.5"
            )
    
    def _get_default_vector_store(self):
        """获取默认向量存储"""
        try:
            from llama_index.vector_stores.faiss import FaissVectorStore
            import faiss
            
            # 创建FAISS索引
            dimension = 768  # 假设嵌入维度
            index = faiss.IndexFlatIP(dimension)  # 内积相似度
            
            return FaissVectorStore(faiss_index=index)
        except ImportError:
            # 使用简单内存存储
            from llama_index.vector_stores.simple import SimpleVectorStore
            
            return SimpleVectorStore()
    
    def build_index(self, nodes: List[TextNode], **kwargs):
        """
        构建向量索引
        
        Args:
            nodes: 文本节点列表
            **kwargs: 其他参数
        
        Returns:
            VectorStoreIndex: 构建好的索引
        """
        print(f"开始构建向量索引，共 {len(nodes)} 个节点")
        
        # 配置索引参数
        index_config = {
            "embed_model": self.embed_model,
            "vector_store": self.vector_store,
            "similarity_top_k": kwargs.get("similarity_top_k", 10),
            "show_progress": kwargs.get("show_progress", True)
        }
        
        # 构建索引
        self.index = VectorStoreIndex(
            nodes=nodes,
            **index_config
        )
        
        print("向量索引构建完成")
        
        # 索引统计信息
        self._print_index_stats()
        
        return self.index
    
    def _print_index_stats(self):
        """打印索引统计信息"""
        if hasattr(self.vector_store, 'get_index_stats'):
            stats = self.vector_store.get_index_stats()
            print("向量索引统计:")
            for key, value in stats.items():
                print(f"  {key}: {value}")
        else:
            print("索引构建完成，详细统计信息不可用")
    
    def add_documents(self, nodes: List[TextNode], **kwargs):
        """
        向现有索引添加文档
        
        Args:
            nodes: 新文本节点
            **kwargs: 其他参数
        """
        if self.index is None:
            raise ValueError("索引尚未构建，请先调用 build_index")
        
        print(f"向索引添加 {len(nodes)} 个新节点")
        
        # 插入节点
        self.index.insert_nodes(nodes)
        
        print("节点添加完成")
    
    def query_index(self, query: str, **kwargs) -> List[TextNode]:
        """
        查询索引
        
        Args:
            query: 查询文本
            **kwargs: 查询参数
        
        Returns:
            相关节点列表
        """
        if self.index is None:
            raise ValueError("索引尚未构建")
        
        # 配置查询参数
        query_config = {
            "similarity_top_k": kwargs.get("similarity_top_k", 5),
            "embed_model": self.embed_model
        }
        
        # 执行查询
        query_engine = self.index.as_query_engine(**query_config)
        response = query_engine.query(query)
        
        # 提取相关节点
        source_nodes = response.source_nodes if hasattr(response, 'source_nodes') else []
        
        print(f"查询完成，找到 {len(source_nodes)} 个相关节点")
        
        return source_nodes
    
    def save_index(self, persist_dir: str):
        """
        保存索引到磁盘
        
        Args:
            persist_dir: 保存目录
        """
        if self.index is None:
            raise ValueError("索引尚未构建")
        
        import os
        os.makedirs(persist_dir, exist_ok=True)
        
        self.index.storage_context.persist(persist_dir=persist_dir)
        print(f"索引已保存到: {persist_dir}")
    
    def load_index(self, persist_dir: str):
        """
        从磁盘加载索引
        
        Args:
            persist_dir: 保存目录
        """
        from llama_index.core import StorageContext, load_index_from_storage
        
        storage_context = StorageContext.from_defaults(persist_dir=persist_dir)
        self.index = load_index_from_storage(storage_context)
        
        print(f"索引已从 {persist_dir} 加载")
        
        return self.index
```

#### 高级向量索引功能

```python
class AdvancedVectorIndex:
    """高级向量索引功能"""
    
    def __init__(self, base_index):
        self.index = base_index
    
    def hybrid_search(self, query: str, alpha: float = 0.5, **kwargs):
        """
        混合搜索：结合向量搜索和关键词搜索
        
        Args:
            query: 查询文本
            alpha: 向量搜索权重 (0-1)
            **kwargs: 其他参数
        
        Returns:
            融合的搜索结果
        """
        from llama_index.core import VectorStoreIndex, KeywordTableIndex
        
        # 获取向量搜索结果
        vector_results = self._vector_search(query, **kwargs)
        
        # 获取关键词搜索结果
        keyword_results = self._keyword_search(query, **kwargs)
        
        # 融合结果
        fused_results = self._fuse_results(
            vector_results, 
            keyword_results, 
            alpha
        )
        
        return fused_results
    
    def _vector_search(self, query: str, **kwargs):
        """向量搜索"""
        query_engine = self.index.as_query_engine(
            similarity_top_k=kwargs.get("similarity_top_k", 10)
        )
        
        response = query_engine.query(query)
        return response.source_nodes if hasattr(response, 'source_nodes') else []
    
    def _keyword_search(self, query: str, **kwargs):
        """关键词搜索"""
        # 创建关键词索引（如果不存在）
        if not hasattr(self, 'keyword_index'):
            from llama_index.core import KeywordTableIndex
            
            # 从向量索引获取节点
            nodes = self._get_index_nodes()
            self.keyword_index = KeywordTableIndex(nodes=nodes)
        
        # 执行关键词查询
        query_engine = self.keyword_index.as_query_engine()
        response = query_engine.query(query)
        
        return response.source_nodes if hasattr(response, 'source_nodes') else []
    
    def _get_index_nodes(self):
        """获取索引中的所有节点"""
        # 这需要访问索引的底层存储
        # 简化实现：假设可以获取节点
        return []
    
    def _fuse_results(self, vector_results, keyword_results, alpha):
        """融合搜索结果"""
        # 使用RRF (Reciprocal Rank Fusion) 算法
        k = 60
        doc_scores = {}
        
        # 处理向量结果
        for rank, node in enumerate(vector_results, 1):
            doc_id = self._get_node_id(node)
            rrf_score = alpha / (k + rank)
            
            if doc_id not in doc_scores:
                doc_scores[doc_id] = {"node": node, "score": 0}
            
            doc_scores[doc_id]["score"] += rrf_score
        
        # 处理关键词结果
        for rank, node in enumerate(keyword_results, 1):
            doc_id = self._get_node_id(node)
            rrf_score = (1 - alpha) / (k + rank)
            
            if doc_id not in doc_scores:
                doc_scores[doc_id] = {"node": node, "score": 0}
            
            doc_scores[doc_id]["score"] += rrf_score
        
        # 按分数排序
        sorted_items = sorted(
            doc_scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )
        
        return [item["node"] for item in sorted_items]
    
    def _get_node_id(self, node):
        """获取节点ID"""
        if hasattr(node, 'id_'):
            return node.id_
        elif hasattr(node, 'id'):
            return node.id
        else:
            return hash(str(node))
    
    def hierarchical_indexing(self, nodes: List[TextNode], max_depth: int = 3):
        """
        分层索引：创建多层次索引结构
        
        Args:
            nodes: 文本节点
            max_depth: 最大深度
        
        Returns:
            分层索引
        """
        from llama_index.core import TreeIndex
        
        # 创建树索引
        tree_index = TreeIndex(
            nodes=nodes,
            num_children=10,  # 每个父节点最多10个子节点
            build_tree=True
        )
        
        # 创建向量索引用于叶节点
        leaf_nodes = self._extract_leaf_nodes(nodes)
        vector_index = VectorStoreIndex(nodes=leaf_nodes)
        
        return {
            "tree_index": tree_index,
            "vector_index": vector_index,
            "hierarchy": self._build_hierarchy(nodes, max_depth)
        }
    
    def _extract_leaf_nodes(self, nodes):
        """提取叶节点（假设某些节点有层级信息）"""
        leaf_nodes = []
        
        for node in nodes:
            metadata = node.metadata if hasattr(node, 'metadata') else {}
            
            # 假设叶节点没有子节点或层级较深
            if metadata.get("level") == "paragraph" or metadata.get("has_children", False) == False:
                leaf_nodes.append(node)
        
        return leaf_nodes
    
    def _build_hierarchy(self, nodes, max_depth):
        """构建层次结构"""
        hierarchy = {}
        
        for node in nodes:
            metadata = node.metadata if hasattr(node, 'metadata') else {}
            
            level = metadata.get("level", "unknown")
            parent = metadata.get("parent")
            
            if level not in hierarchy:
                hierarchy[level] = []
            
            hierarchy[level].append({
                "node_id": self._get_node_id(node),
                "parent": parent,
                "text_preview": node.text[:100] if hasattr(node, 'text') else str(node)[:100]
            })
        
        return hierarchy
```

### 3. 向量存储后端

#### 向量存储比较

```python
class VectorStoreComparison:
    """向量存储后端比较"""
    
    STORES = {
        "faiss": {
            "type": "local",
            "description": "Facebook AI Similarity Search，本地向量数据库",
            "strengths": ["速度快", "内存高效", "无需网络"],
            "weaknesses": ["单机限制", "无持久化", "扩展性有限"],
            "best_for": ["本地开发", "中小规模数据", "原型验证"],
            "python_class": "FaissVectorStore"
        },
        
        "pinecone": {
            "type": "cloud",
            "description": "云原生向量数据库服务",
            "strengths": ["扩展性强", "自动管理", "生产就绪"],
            "weaknesses": ["需要网络", "有成本", "供应商锁定"],
            "best_for": ["生产部署", "大规模数据", "团队协作"],
            "python_class": "PineconeVectorStore"
        },
        
        "weaviate": {
            "type": "self_hosted",
            "description": "开源向量数据库，支持混合搜索",
            "strengths": ["功能丰富", "支持图查询", "可自托管"],
            "weaknesses": ["部署复杂", "资源需求高", "学习曲线陡"],
            "best_for": ["复杂查询", "图增强搜索", "企业自托管"],
            "python_class": "WeaviateVectorStore"
        },
        
        "chroma": {
            "type": "local/embedded",
            "description": "嵌入式向量数据库，简单易用",
            "strengths": ["简单易用", "Python原生", "轻量级"],
            "weaknesses": ["功能有限", "性能一般", "不适合大规模"],
            "best_for": ["快速原型", "小规模项目", "教育用途"],
            "python_class": "ChromaVectorStore"
        },
        
        "qdrant": {
            "type": "self_hosted",
            "description": "高性能向量搜索引擎",
            "strengths": ["性能优异", "功能全面", "REST API"],
            "weaknesses": ["部署需要", "运维成本", "相对较新"],
            "best_for": ["高性能需求", "生产环境", "需要REST接口"],
            "python_class": "QdrantVectorStore"
        },
        
        "simple": {
            "type": "memory",
            "description": "简单内存存储，用于测试",
            "strengths": ["零依赖", "快速启动", "适合测试"],
            "weaknesses": ["无持久化", "内存限制", "不适合生产"],
            "best_for": ["单元测试", "快速验证", "学习演示"],
            "python_class": "SimpleVectorStore"
        }
    }
    
    def select_store(self, requirements):
        """根据需求选择向量存储"""
        scores = {}
        
        for store_name, store_info in self.STORES.items():
            score = 0
            
            # 部署类型匹配
            deployment = requirements.get("deployment", "local")
            if deployment == "cloud" and store_info["type"] == "cloud":
                score += 3
            elif deployment == "local" and store_info["type"] == "local":
                score += 3
            elif deployment == "self_hosted" and store_info["type"] == "self_hosted":
                score += 3
            
            # 数据规模
            data_size = requirements.get("data_size", "small")
            if data_size == "large" and "大规模数据" in store_info["best_for"]:
                score += 2
            elif data_size == "small" and "小规模项目" in store_info["best_for"]:
                score += 1
            
            # 性能需求
            performance = requirements.get("performance", "standard")
            if performance == "high" and "性能优异" in store_info["strengths"]:
                score += 2
            
            # 运维能力
            ops_capability = requirements.get("ops_capability", "basic")
            if ops_capability == "basic" and "自动管理" in store_info["strengths"]:
                score += 2
            
            scores[store_name] = score
        
        return max(scores, key=scores.get)
```

#### FAISS向量存储实现

```python
class FaissVectorStoreWrapper:
    """FAISS向量存储包装器"""
    
    def __init__(self, dimension=768, index_type="flat"):
        """
        初始化FAISS向量存储
        
        Args:
            dimension: 向量维度
            index_type: 索引类型 (flat, ivf, hnsw等)
        """
        import faiss
        
        self.dimension = dimension
        self.index_type = index_type
        
        # 创建索引
        self.index = self._create_index(dimension, index_type)
        
        # 存储向量ID到文本的映射
        self.id_to_text = {}
        self.id_to_metadata = {}
        self.next_id = 0
        
    def _create_index(self, dimension, index_type):
        """创建FAISS索引"""
        if index_type == "flat":
            # 平面索引，精确搜索
            return faiss.IndexFlatIP(dimension)  # 内积相似度
        elif index_type == "ivf":
            # IVF索引，近似搜索，更快
            quantizer = faiss.IndexFlatIP(dimension)
            nlist = 100  # 聚类中心数
            return faiss.IndexIVFFlat(quantizer, dimension, nlist, faiss.METRIC_INNER_PRODUCT)
        elif index_type == "hnsw":
            # HNSW索引，近似搜索，适合大规模
            return faiss.IndexHNSWFlat(dimension, 32)  # 32是HNSW参数
        else:
            raise ValueError(f"不支持的索引类型: {index_type}")
    
    def add_vectors(self, vectors, texts, metadatas=None):
        """
        添加向量到索引
        
        Args:
            vectors: 向量列表 (numpy array)
            texts: 对应文本列表
            metadatas: 元数据列表
        """
        import numpy as np
        
        vectors = np.array(vectors).astype('float32')
        
        # 添加到索引
        if self.index_type == "ivf" and not self.index.is_trained:
            # IVF索引需要训练
            print("训练IVF索引...")
            self.index.train(vectors)
        
        self.index.add(vectors)
        
        # 存储映射
        start_id = self.next_id
        for i, (vector, text) in enumerate(zip(vectors, texts)):
            current_id = start_id + i
            self.id_to_text[current_id] = text
            if metadatas and i < len(metadatas):
                self.id_to_metadata[current_id] = metadatas[i]
        
        self.next_id += len(vectors)
        
        print(f"添加了 {len(vectors)} 个向量，当前总数: {self.next_id}")
    
    def search(self, query_vector, k=10):
        """
        搜索相似向量
        
        Args:
            query_vector: 查询向量
            k: 返回结果数量
        
        Returns:
            搜索结果列表
        """
        import numpy as np
        
        query_vector = np.array([query_vector]).astype('float32')
        
        # 执行搜索
        distances, indices = self.index.search(query_vector, k)
        
        # 构建结果
        results = []
        for i, (distance, idx) in enumerate(zip(distances[0], indices[0])):
            if idx != -1:  # -1表示无结果
                result = {
                    "id": int(idx),
                    "score": float(distance),
                    "text": self.id_to_text.get(idx, ""),
                    "metadata": self.id_to_metadata.get(idx, {})
                }
                results.append(result)
        
        return results
    
    def save(self, filepath):
        """保存索引到文件"""
        import faiss
        
        # 保存FAISS索引
        faiss.write_index(self.index, filepath)
        
        # 保存映射
        import pickle
        mapping_file = filepath + ".mapping"
        with open(mapping_file, 'wb') as f:
            pickle.dump({
                "id_to_text": self.id_to_text,
                "id_to_metadata": self.id_to_metadata,
                "next_id": self.next_id,
                "dimension": self.dimension,
                "index_type": self.index_type
            }, f)
        
        print(f"索引已保存到: {filepath}")
    
    def load(self, filepath):
        """从文件加载索引"""
        import faiss
        import pickle
        import os
        
        # 检查文件是否存在
        if not os.path.exists(filepath):
            raise FileNotFoundError(f"索引文件不存在: {filepath}")
        
        # 加载FAISS索引
        self.index = faiss.read_index(filepath)
        
        # 加载映射
        mapping_file = filepath + ".mapping"
        if os.path.exists(mapping_file):
            with open(mapping_file, 'rb') as f:
                mapping_data = pickle.load(f)
                
                self.id_to_text = mapping_data["id_to_text"]
                self.id_to_metadata = mapping_data["id_to_metadata"]
                self.next_id = mapping_data["next_id"]
                self.dimension = mapping_data["dimension"]
                self.index_type = mapping_data["index_type"]
        
        print(f"索引已从 {filepath} 加载，共 {self.next_id} 个向量")
```

---

## 🔍 检索器与查询引擎

### 1. 检索器类型

#### 基础检索器

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any
from llama_index.core.schema import NodeWithScore

class BaseRetriever(ABC):
    """检索器基类"""
    
    @abstractmethod
    def retrieve(self, query: str) -> List[NodeWithScore]:
        """检索相关节点"""
        pass
    
    @abstractmethod
    def get_retriever_info(self) -> Dict[str, Any]:
        """获取检索器信息"""
        pass


class VectorRetriever(BaseRetriever):
    """向量检索器"""
    
    def __init__(self, index, similarity_top_k: int = 10):
        self.index = index
        self.similarity_top_k = similarity_top_k
        
    def retrieve(self, query: str) -> List[NodeWithScore]:
        """向量检索"""
        from llama_index.core import VectorIndexRetriever
        
        retriever = VectorIndexRetriever(
            index=self.index,
            similarity_top_k=self.similarity_top_k
        )
        
        return retriever.retrieve(query)
    
    def get_retriever_info(self) -> Dict[str, Any]:
        return {
            "type": "vector",
            "similarity_top_k": self.similarity_top_k,
            "description": "基于向量相似度的检索器"
        }


class KeywordRetriever(BaseRetriever):
    """关键词检索器"""
    
    def __init__(self, index, similarity_top_k: int = 10):
        self.index = index
        self.similarity_top_k = similarity_top_k
        
    def retrieve(self, query: str) -> List[NodeWithScore]:
        """关键词检索"""
        from llama_index.core import KeywordTableRetriever
        
        retriever = KeywordTableRetriever(
            index=self.index,
            similarity_top_k=self.similarity_top_k
        )
        
        return retriever.retrieve(query)
    
    def get_retriever_info(self):
        return {
            "type": "keyword",
            "similarity_top_k": self.similarity_top_k,
            "description": "基于关键词匹配的检索器"
        }


class HybridRetriever(BaseRetriever):
    """混合检索器"""
    
    def __init__(self, vector_retriever, keyword_retriever, fusion_method: str = "rrf"):
        self.vector_retriever = vector_retriever
        self.keyword_retriever = keyword_retriever
        self.fusion_method = fusion_method
        
    def retrieve(self, query: str) -> List[NodeWithScore]:
        """混合检索"""
        # 并行检索
        vector_results = self.vector_retriever.retrieve(query)
        keyword_results = self.keyword_retriever.retrieve(query)
        
        # 融合结果
        if self.fusion_method == "rrf":
            fused_results = self._rrf_fusion(vector_results, keyword_results)
        elif self.fusion_method == "weighted":
            fused_results = self._weighted_fusion(vector_results, keyword_results)
        else:
            # 默认：简单合并去重
            fused_results = self._simple_fusion(vector_results, keyword_results)
        
        return fused_results
    
    def _rrf_fusion(self, vector_results, keyword_results):
        """RRF (Reciprocal Rank Fusion) 融合"""
        k = 60
        node_scores = {}
        
        # 处理向量结果
        for rank, node in enumerate(vector_results, 1):
            node_id = self._get_node_id(node)
            rrf_score = 1 / (k + rank)
            
            if node_id not in node_scores:
                node_scores[node_id] = {"node": node, "score": 0}
            
            node_scores[node_id]["score"] += rrf_score
        
        # 处理关键词结果
        for rank, node in enumerate(keyword_results, 1):
            node_id = self._get_node_id(node)
            rrf_score = 1 / (k + rank)
            
            if node_id not in node_scores:
                node_scores[node_id] = {"node": node, "score": 0}
            
            node_scores[node_id]["score"] += rrf_score
        
        # 转换为NodeWithScore并按分数排序
        fused_nodes = []
        for item in sorted(node_scores.values(), key=lambda x: x["score"], reverse=True):
            # 创建新的NodeWithScore，更新分数
            from llama_index.core.schema import NodeWithScore
            
            fused_node = NodeWithScore(
                node=item["node"].node,
                score=item["score"]
            )
            fused_nodes.append(fused_node)
        
        return fused_nodes
    
    def _get_node_id(self, node_with_score):
        """获取节点ID"""
        node = node_with_score.node
        if hasattr(node, 'id_'):
            return node.id_
        elif hasattr(node, 'id'):
            return node.id
        else:
            return hash(str(node))
    
    def get_retriever_info(self):
        return {
            "type": "hybrid",
            "fusion_method": self.fusion_method,
            "components": [
                self.vector_retriever.get_retriever_info(),
                self.keyword_retriever.get_retriever_info()
            ]
        }
```

#### 高级检索器

```python
class AdvancedRetriever:
    """高级检索器集合"""
    
    @staticmethod
    def create_reranking_retriever(base_retriever, reranker_model=None, top_k=10, rerank_top_n=50):
        """
        创建重排序检索器
        
        Args:
            base_retriever: 基础检索器
            reranker_model: 重排序模型
            top_k: 最终返回数量
            rerank_top_n: 重排序候选数量
        """
        class RerankingRetriever(BaseRetriever):
            def __init__(self):
                self.base_retriever = base_retriever
                self.reranker = reranker_model
                self.top_k = top_k
                self.rerank_top_n = rerank_top_n
            
            def retrieve(self, query: str) -> List[NodeWithScore]:
                # 第一步：基础检索获取候选
                candidates = self.base_retriever.retrieve(query)
                
                if len(candidates) <= self.top_k:
                    return candidates[:self.top_k]
                
                # 第二步：重排序
                if self.reranker:
                    reranked = self._rerank_candidates(query, candidates[:self.rerank_top_n])
                    return reranked[:self.top_k]
                else:
                    # 没有重排序模型，返回前top_k
                    return candidates[:self.top_k]
            
            def _rerank_candidates(self, query, candidates):
                """重排序候选"""
                # 这里可以使用交叉编码器或其他重排序模型
                # 简化实现：使用基于查询的简单评分
                reranked = []
                
                for candidate in candidates:
                    # 计算新的分数（这里简化实现）
                    new_score = self._calculate_rerank_score(query, candidate)
                    
                    # 创建新的NodeWithScore
                    reranked_node = NodeWithScore(
                        node=candidate.node,
                        score=new_score
                    )
                    reranked.append(reranked_node)
                
                # 按新分数排序
                reranked.sort(key=lambda x: x.score, reverse=True)
                return reranked
            
            def _calculate_rerank_score(self, query, candidate):
                """计算重排序分数"""
                # 简化实现：结合原始分数和基于查询的匹配度
                base_score = candidate.score
                
                # 计算查询词在文档中的出现频率
                query_words = set(query.lower().split())
                doc_text = candidate.node.text.lower()
                
                match_score = 0
                for word in query_words:
                    if len(word) > 2:  # 忽略太短的词
                        match_score += doc_text.count(word) * 0.1
                
                # 综合分数
                return base_score * 0.7 + min(match_score, 0.3)
            
            def get_retriever_info(self):
                return {
                    "type": "reranking",
                    "base_retriever": self.base_retriever.get_retriever_info(),
                    "top_k": self.top_k,
                    "rerank_top_n": self.rerank_top_n
                }
        
        return RerankingRetriever()
    
    @staticmethod
    def create_ensemble_retriever(retrievers, fusion_method="weighted"):
        """
        创建集成检索器
        
        Args:
            retrievers: 检索器列表
            fusion_method: 融合方法
        """
        class EnsembleRetriever(BaseRetriever):
            def __init__(self):
                self.retrievers = retrievers
                self.fusion_method = fusion_method
            
            def retrieve(self, query: str) -> List[NodeWithScore]:
                all_results = []
                
                # 并行执行所有检索器
                for retriever in self.retrievers:
                    try:
                        results = retriever.retrieve(query)
                        all_results.append((retriever, results))
                    except Exception as e:
                        print(f"检索器 {retriever.get_retriever_info().get('type', 'unknown')} 失败: {e}")
                
                # 融合结果
                if self.fusion_method == "weighted":
                    return self._weighted_fusion(all_results)
                elif self.fusion_method == "borda":
                    return self._borda_fusion(all_results)
                else:
                    return self._simple_fusion(all_results)
            
            def _weighted_fusion(self, all_results):
                """加权融合"""
                # 为每个检索器分配权重
                weights = {}
                total_weight = 0
                
                for i, (retriever, _) in enumerate(all_results):
                    # 根据检索器类型分配权重
                    retriever_type = retriever.get_retriever_info().get('type', 'unknown')
                    
                    if retriever_type == "vector":
                        weight = 0.6
                    elif retriever_type == "keyword":
                        weight = 0.4
                    elif retriever_type == "hybrid":
                        weight = 0.8
                    else:
                        weight = 0.5
                    
                    weights[i] = weight
                    total_weight += weight
                
                # 归一化权重
                for i in weights:
                    weights[i] /= total_weight
                
                # 加权合并
                node_scores = {}
                
                for i, (_, results) in enumerate(all_results):
                    weight = weights.get(i, 0)
                    
                    for rank, node in enumerate(results, 1):
                        node_id = self._get_node_id(node)
                        
                        if node_id not in node_scores:
                            node_scores[node_id] = {"node": node, "score": 0}
                        
                        # RRF风格的加权
                        node_scores[node_id]["score"] += weight / (60 + rank)
                
                # 转换并排序
                return self._convert_and_sort(node_scores)
            
            def _get_node_id(self, node_with_score):
                """获取节点ID"""
                node = node_with_score.node
                if hasattr(node, 'id_'):
                    return node.id_
                elif hasattr(node, 'id'):
                    return node.id
                else:
                    return hash(str(node))
            
            def _convert_and_sort(self, node_scores):
                """转换并排序"""
                fused_nodes = []
                
                for item in sorted(node_scores.values(), key=lambda x: x["score"], reverse=True):
                    fused_node = NodeWithScore(
                        node=item["node"].node,
                        score=item["score"]
                    )
                    fused_nodes.append(fused_node)
                
                return fused_nodes
            
            def get_retriever_info(self):
                return {
                    "type": "ensemble",
                    "fusion_method": self.fusion_method,
                    "components": [r.get_retriever_info() for r in self.retrievers]
                }
        
        return EnsembleRetriever()
```

### 2. 查询引擎

#### 基础查询引擎

```python
from llama_index.core import QueryEngine
from typing import Optional, List

class BaseQueryEngineWrapper:
    """基础查询引擎包装器"""
    
    def __init__(self, retriever, response_synthesizer=None):
        self.retriever = retriever
        self.response_synthesizer = response_synthesizer or self._create_default_synthesizer()
        
    def _create_default_synthesizer(self):
        """创建默认响应合成器"""
        from llama_index.core.response_synthesizers import get_response_synthesizer
        
        return get_response_synthesizer(
            response_mode="compact",  # 紧凑模式
            verbose=True
        )
    
    def query(self, query_str: str, **kwargs) -> str:
        """
        执行查询
        
        Args:
            query_str: 查询字符串
            **kwargs: 其他参数
        
        Returns:
            查询结果
        """
        # 1. 检索相关节点
        nodes = self.retriever.retrieve(query_str)
        
        if not nodes:
            return "未找到相关信息。"
        
        # 2. 合成响应
        response = self.response_synthesizer.synthesize(
            query=query_str,
            nodes=nodes
        )
        
        return str(response)
    
    def query_with_sources(self, query_str: str, **kwargs):
        """
        查询并返回来源
        
        Args:
            query_str: 查询字符串
        
        Returns:
            dict: 包含回答和来源的信息
        """
        # 检索节点
        nodes = self.retriever.retrieve(query_str)
        
        if not nodes:
            return {
                "answer": "未找到相关信息。",
                "sources": [],
                "confidence": 0.0
            }
        
        # 合成响应
        response = self.response_synthesizer.synthesize(
            query=query_str,
            nodes=nodes
        )
        
        # 提取来源信息
        sources = []
        for node in nodes[:3]:  # 只取前3个来源
            source_info = {
                "content": node.node.text[:200] + "..." if len(node.node.text) > 200 else node.node.text,
                "score": float(node.score),
                "metadata": node.node.metadata if hasattr(node.node, 'metadata') else {}
            }
            sources.append(source_info)
        
        # 计算置信度（基于相关节点分数）
        confidence = min(1.0, sum(node.score for node in nodes[:3]) / 3.0)
        
        return {
            "answer": str(response),
            "sources": sources,
            "confidence": confidence,
            "total_sources": len(nodes)
        }


class SubQuestionQueryEngine:
    """子问题查询引擎（复杂查询分解）"""
    
    def __init__(self, base_query_engine, llm_model=None):
        self.base_query_engine = base_query_engine
        self.llm = llm_model or self._create_default_llm()
        
    def _create_default_llm(self):
        """创建默认LLM"""
        from llama_index.llms.openai import OpenAI
        
        return OpenAI(
            model="gpt-3.5-turbo",
            temperature=0.1
        )
    
    def query(self, query_str: str) -> str:
        """
        执行子问题分解查询
        
        Args:
            query_str: 查询字符串
        
        Returns:
            查询结果
        """
        # 1. 分解复杂查询为子问题
        sub_questions = self._decompose_query(query_str)
        
        if not sub_questions:
            # 无法分解，直接查询
            return self.base_query_engine.query(query_str)
        
        print(f"将查询分解为 {len(sub_questions)} 个子问题")
        
        # 2. 并行查询子问题
        sub_answers = []
        for i, sub_q in enumerate(sub_questions, 1):
            print(f"查询子问题 {i}/{len(sub_questions)}: {sub_q}")
            
            try:
                answer = self.base_query_engine.query(sub_q)
                sub_answers.append({
                    "question": sub_q,
                    "answer": answer
                })
            except Exception as e:
                print(f"子问题 {i} 查询失败: {e}")
        
        # 3. 综合子问题答案
        if not sub_answers:
            return "无法回答此问题。"
        
        final_answer = self._synthesize_answers(query_str, sub_answers)
        
        return final_answer
    
    def _decompose_query(self, query: str) -> List[str]:
        """分解查询为子问题"""
        prompt = f"""将以下复杂查询分解为2-4个简单的子问题。每个子问题应该独立且可回答。

原始查询: {query}

请以JSON格式返回子问题列表，例如:
{{"sub_questions": ["问题1", "问题2", "问题3"]}}

只返回JSON，不要有其他内容。"""
        
        try:
            response = self.llm.complete(prompt)
            response_text = str(response).strip()
            
            # 解析JSON
            import json
            import re
            
            # 提取JSON部分
            json_match = re.search(r'\{.*\}', response_text, re.DOTALL)
            if json_match:
                json_str = json_match.group()
                result = json.loads(json_str)
                return result.get("sub_questions", [])
            
        except Exception as e:
            print(f"查询分解失败: {e}")
        
        return []
    
    def _synthesize_answers(self, original_query: str, sub_answers: List[dict]) -> str:
        """综合子问题答案"""
        # 构建提示
        answers_text = ""
        for i, item in enumerate(sub_answers, 1):
            answers_text += f"子问题{i}: {item['question']}\n答案{i}: {item['answer']}\n\n"
        
        prompt = f"""基于以下子问题的答案，为原始查询提供一个综合的、完整的回答。

原始查询: {original_query}

子问题及答案:
{answers_text}

请提供一个综合的回答，吸收所有子问题的答案，形成一个连贯、完整的回答。
不要简单罗列子答案，要真正整合信息。
如果不同子答案有冲突，请说明并给出最合理的解释。

综合回答:"""
        
        try:
            response = self.llm.complete(prompt)
            return str(response).strip()
        except Exception as e:
            print(f"答案综合失败: {e}")
            # 回退：返回第一个子问题的答案
            return sub_answers[0]["answer"] if sub_answers else "无法生成综合回答。"
```

#### 对话查询引擎

```python
class ConversationalQueryEngine:
    """对话式查询引擎（支持多轮对话）"""
    
    def __init__(self, base_query_engine, memory_size=10):
        self.base_query_engine = base_query_engine
        self.memory_size = memory_size
        self.conversation_history = []
        
    def query(self, query_str: str, conversation_id: Optional[str] = None) -> str:
        """
        执行对话式查询
        
        Args:
            query_str: 查询字符串
            conversation_id: 对话ID（用于多对话场景）
        
        Returns:
            查询结果
        """
        # 获取对话历史
        history = self._get_conversation_history(conversation_id)
        
        # 如果有历史，重写查询以包含上下文
        if history:
            rewritten_query = self._rewrite_query_with_context(query_str, history)
            print(f"重写后的查询: {rewritten_query}")
        else:
            rewritten_query = query_str
        
        # 执行查询
        response = self.base_query_engine.query(rewritten_query)
        
        # 更新对话历史
        self._update_conversation_history(
            conversation_id,
            {"query": query_str, "response": response}
        )
        
        return response
    
    def _get_conversation_history(self, conversation_id: Optional[str]) -> List[dict]:
        """获取对话历史"""
        if conversation_id:
            # 这里可以实现基于ID的历史存储
            # 简化实现：使用内存存储
            pass
        
        # 返回最近的对话历史
        return self.conversation_history[-self.memory_size:] if self.conversation_history else []
    
    def _rewrite_query_with_context(self, current_query: str, history: List[dict]) -> str:
        """使用上下文重写查询"""
        if not history:
            return current_query
        
        # 构建历史上下文
        context = ""
        for i, turn in enumerate(history[-3:], 1):  # 只取最近3轮
            context += f"用户{i}: {turn['query']}\n"
            context += f"助手{i}: {turn['response'][:100]}...\n"
        
        prompt = f"""基于以下对话历史，重写当前查询使其更完整、更清晰。

对话历史:
{context}

当前查询: {current_query}

请重写当前查询，使其:
1. 包含必要的上下文信息
2. 更清晰明确
3. 保持原意

重写后的查询:"""
        
        try:
            from llama_index.llms.openai import OpenAI
            llm = OpenAI(model="gpt-3.5-turbo", temperature=0.1)
            
            response = llm.complete(prompt)
            return str(response).strip()
        except:
            # LLM失败，返回原始查询
            return current_query
    
    def _update_conversation_history(self, conversation_id: Optional[str], turn: dict):
        """更新对话历史"""
        self.conversation_history.append(turn)
        
        # 限制历史大小
        if len(self.conversation_history) > self.memory_size:
            self.conversation_history = self.conversation_history[-self.memory_size:]
    
    def clear_history(self, conversation_id: Optional[str] = None):
        """清除对话历史"""
        self.conversation_history = []
        print("对话历史已清除")
```

---

## 🤖 响应合成器与评估

### 1. 响应合成器

#### 响应合成模式

```python
from typing import List
from llama_index.core.schema import NodeWithScore

class ResponseSynthesizerManager:
    """响应合成器管理器"""
    
    def __init__(self, llm_model=None):
        self.llm = llm_model or self._create_default_llm()
        self.synthesizers = self._create_synthesizers()
    
    def _create_default_llm(self):
        """创建默认LLM"""
        from llama_index.llms.openai import OpenAI
        
        return OpenAI(
            model="gpt-3.5-turbo",
            temperature=0.3,
            max_tokens=1000
        )
    
    def _create_synthesizers(self):
        """创建各种响应合成器"""
        from llama_index.core.response_synthesizers import (
            get_response_synthesizer,
            CompactAndRefine,
            TreeSummarize,
            Refine
        )
        
        return {
            "compact": get_response_synthesizer(
                response_mode="compact",
                llm=self.llm,
                verbose=True
            ),
            "refine": Refine(
                llm=self.llm,
                verbose=True
            ),
            "tree_summarize": TreeSummarize(
                llm=self.llm,
                verbose=True
            ),
            "simple_summarize": get_response_synthesizer(
                response_mode="simple_summarize",
                llm=self.llm
            )
        }
    
    def synthesize(self, query: str, nodes: List[NodeWithScore], mode: str = "compact") -> str:
        """
        合成响应
        
        Args:
            query: 查询
            nodes: 相关节点
            mode: 合成模式
        
        Returns:
            合成后的响应
        """
        synthesizer = self.synthesizers.get(mode)
        
        if not synthesizer:
            raise ValueError(f"未知的合成模式: {mode}")
        
        print(f"使用 {mode} 模式合成响应，基于 {len(nodes)} 个节点")
        
        # 合成响应
        response = synthesizer.synthesize(
            query=query,
            nodes=nodes
        )
        
        return str(response)
    
    def synthesize_with_strategy(self, query: str, nodes: List[NodeWithScore], strategy: str = "auto") -> str:
        """
        基于策略选择合成模式
        
        Args:
            query: 查询
            nodes: 相关节点
            strategy: 策略选择
        
        Returns:
            合成后的响应
        """
        # 自动选择策略
        if strategy == "auto":
            mode = self._select_mode_automatically(query, nodes)
        else:
            mode = strategy
        
        return self.synthesize(query, nodes, mode)
    
    def _select_mode_automatically(self, query: str, nodes: List[NodeWithScore]) -> str:
        """自动选择合成模式"""
        # 基于查询复杂度和节点数量选择
        
        # 查询复杂度
        query_complexity = len(query.split())  # 简单用词数表示
        
        # 节点数量和内容
        total_text_length = sum(len(node.node.text) for node in nodes[:5])
        
        if query_complexity > 20 and len(nodes) > 5:
            # 复杂查询，多节点：使用refine模式
            return "refine"
        elif total_text_length > 5000:
            # 内容很多：使用tree_summarize
            return "tree_summarize"
        elif len(nodes) <= 3:
            # 少量节点：使用compact
            return "compact"
        else:
            # 默认
            return "compact"
```

#### 高级响应合成

```python
class AdvancedResponseSynthesizer:
    """高级响应合成器"""
    
    def __init__(self, llm_model=None):
        self.llm = llm_model or self._create_default_llm()
        
    def synthesize_with_citation(self, query: str, nodes: List[NodeWithScore]) -> str:
        """
        生成带引用的响应
        
        Args:
            query: 查询
            nodes: 相关节点
        
        Returns:
            带引用的响应
        """
        # 准备上下文
        context = ""
        citations = {}
        
        for i, node in enumerate(nodes[:5], 1):  # 只取前5个节点
            citation_key = f"[{i}]"
            citations[citation_key] = {
                "content": node.node.text[:200] + "..." if len(node.node.text) > 200 else node.node.text,
                "score": node.score,
                "metadata": node.node.metadata if hasattr(node.node, 'metadata') else {}
            }
            
            context += f"{citation_key}: {node.node.text}\n\n"
        
        # 生成带引用的响应
        prompt = f"""基于以下上下文信息回答问题。在回答中引用相关来源。

问题: {query}

上下文:
{context}

请根据上下文回答问题，并在适当的地方引用来源编号，例如[1]、[2]等。
确保回答准确、完整，并正确引用支持信息。
如果上下文不足以回答问题，请说明。

回答:"""
        
        try:
            response = self.llm.complete(prompt)
            response_text = str(response).strip()
            
            # 添加引用详情
            response_text += "\n\n---\n参考文献:\n"
            for key, citation in citations.items():
                source = citation["metadata"].get("source", "未知来源")
                response_text += f"{key}: {source}\n"
            
            return response_text
            
        except Exception as e:
            print(f"带引用响应生成失败: {e}")
            return "无法生成响应。"
    
    def synthesize_structured_response(self, query: str, nodes: List[NodeWithScore], format_type: str = "markdown") -> str:
        """
        生成结构化响应
        
        Args:
            query: 查询
            nodes: 相关节点
            format_type: 格式类型
        
        Returns:
            结构化响应
        """
        # 准备上下文
        context = "\n\n".join([node.node.text for node in nodes[:3]])
        
        # 根据格式类型构建提示
        if format_type == "markdown":
            format_instruction = "请使用Markdown格式组织回答，包括标题、列表、强调等。"
        elif format_type == "bullet_points":
            format_instruction = "请使用要点列表的形式组织回答。"
        elif format_type == "table":
            format_instruction = "如果适用，请使用表格形式组织信息。"
        else:
            format_instruction = "请提供清晰、有组织的回答。"
        
        prompt = f"""基于以下上下文信息回答问题。

问题: {query}

上下文:
{context}

{format_instruction}

回答:"""
        
        try:
            response = self.llm.complete(prompt)
            return str(response).strip()
        except Exception as e:
            print(f"结构化响应生成失败: {e}")
            return "无法生成结构化响应。"
    
    def synthesize_multilingual_response(self, query: str, nodes: List[NodeWithScore], target_language: str = "zh") -> str:
        """
        生成多语言响应
        
        Args:
            query: 查询
            nodes: 相关节点
            target_language: 目标语言
        
        Returns:
            目标语言的响应
        """
        # 检测查询语言
        query_language = self._detect_language(query)
        
        # 如果查询语言和目标语言相同，直接生成
        if query_language == target_language:
            return self.synthesize_with_citation(query, nodes)
        
        # 否则需要翻译
        # 准备上下文
        context = "\n\n".join([node.node.text for node in nodes[:3]])
        
        # 构建多语言提示
        language_names = {
            "zh": "中文",
            "en": "英文",
            "ja": "日文",
            "ko": "韩文",
            "fr": "法文",
            "es": "西班牙文"
        }
        
        target_lang_name = language_names.get(target_language, target_language)
        
        prompt = f"""基于以下上下文信息回答问题，并将回答翻译成{target_lang_name}。

原始问题 ({query_language}): {query}

上下文:
{context}

请先用{query_language}理解上下文和问题，然后生成{target_lang_name}的回答。
确保翻译准确，保持原意。

{target_lang_name}回答:"""
        
        try:
            response = self.llm.complete(prompt)
            return str(response).strip()
        except Exception as e:
            print(f"多语言响应生成失败: {e}")
            return "无法生成多语言响应。"
    
    def _detect_language(self, text: str) -> str:
        """检测文本语言"""
        import re
        
        # 简单检测
        if re.search(r'[\u4e00-\u9fa5]', text):
            return "zh"
        elif re.search(r'[a-zA-Z]', text):
            return "en"
        else:
            return "unknown"
```

### 2. 评估指标

#### RAG系统评估

```python
class RAGEvaluator:
    """RAG系统评估器"""
    
    def __init__(self, test_dataset=None):
        self.test_dataset = test_dataset or []
        self.metrics = {}
        
    def evaluate_retrieval(self, retriever, test_queries=None):
        """
        评估检索性能
        
        Args:
            retriever: 检索器
            test_queries: 测试查询列表
        
        Returns:
            检索评估结果
        """
        test_queries = test_queries or self._get_test_queries()
        
        results = {
            "recall_at_k": [],
            "precision_at_k": [],
            "mrr": [],
            "query_times": []
        }
        
        for query_data in test_queries:
            query = query_data["query"]
            relevant_docs = query_data.get("relevant_docs", [])
            
            if not relevant_docs:
                continue
            
            # 执行检索
            import time
            start_time = time.time()
            retrieved_nodes = retriever.retrieve(query)
            query_time = time.time() - start_time
            
            results["query_times"].append(query_time)
            
            # 提取检索到的文档ID
            retrieved_ids = []
            for node in retrieved_nodes:
                node_obj = node.node if hasattr(node, 'node') else node
                if hasattr(node_obj, 'id_'):
                    retrieved_ids.append(node_obj.id_)
                elif hasattr(node_obj, 'id'):
                    retrieved_ids.append(node_obj.id)
            
            # 计算指标
            for k in [1, 3, 5, 10]:
                if len(retrieved_ids) >= k:
                    recall = self._calculate_recall(retrieved_ids[:k], relevant_docs)
                    precision = self._calculate_precision(retrieved_ids[:k], relevant_docs)
                    
                    if f"recall@{k}" not in results:
                        results[f"recall@{k}"] = []
                        results[f"precision@{k}"] = []
                    
                    results[f"recall@{k}"].append(recall)
                    results[f"precision@{k}"].append(precision)
            
            # 计算MRR
            mrr = self._calculate_mrr(retrieved_ids, relevant_docs)
            results["mrr"].append(mrr)
        
        # 计算平均值
        avg_results = {}
        for metric, values in results.items():
            if values:
                avg_results[metric] = sum(values) / len(values)
        
        self.metrics["retrieval"] = avg_results
        return avg_results
    
    def _calculate_recall(self, retrieved, relevant):
        """计算召回率"""
        if not relevant:
            return 0.0
        
        retrieved_set = set(retrieved)
        relevant_set = set(relevant)
        
        intersection = len(retrieved_set & relevant_set)
        return intersection / len(relevant_set)
    
    def _calculate_precision(self, retrieved, relevant):
        """计算精确率"""
        if not retrieved:
            return 0.0
        
        retrieved_set = set(retrieved)
        relevant_set = set(relevant)
        
        intersection = len(retrieved_set & relevant_set)
        return intersection / len(retrieved_set)
    
    def _calculate_mrr(self, retrieved, relevant):
        """计算平均倒数排名"""
        if not relevant:
            return 0.0
        
        relevant_set = set(relevant)
        
        for rank, doc_id in enumerate(retrieved, 1):
            if doc_id in relevant_set:
                return 1.0 / rank
        
        return 0.0
    
    def evaluate_response_quality(self, query_engine, test_queries=None):
        """
        评估响应质量
        
        Args:
            query_engine: 查询引擎
            test_queries: 测试查询列表
        
        Returns:
            响应质量评估结果
        """
        test_queries = test_queries or self._get_test_queries()
        
        results = {
            "relevance_scores": [],
            "fluency_scores": [],
            "factuality_scores": [],
            "response_times": []
        }
        
        for query_data in test_queries:
            query = query_data["query"]
            reference_answer = query_data.get("reference_answer", "")
            
            if not reference_answer:
                continue
            
            # 执行查询
            import time
            start_time = time.time()
            response = query_engine.query(query)
            response_time = time.time() - start_time
            
            results["response_times"].append(response_time)
            
            # 评估响应质量
            relevance = self._evaluate_relevance(query, response, reference_answer)
            fluency = self._evaluate_fluency(response)
            factuality = self._evaluate_factuality(query, response, reference_answer)
            
            results["relevance_scores"].append(relevance)
            results["fluency_scores"].append(fluency)
            results["factuality_scores"].append(factuality)
        
        # 计算平均值
        avg_results = {}
        for metric, values in results.items():
            if values:
                avg_results[metric] = sum(values) / len(values)
        
        self.metrics["response_quality"] = avg_results
        return avg_results
    
    def _evaluate_relevance(self, query, response, reference_answer):
        """评估相关性"""
        # 使用简单文本相似度
        from sentence_transformers import SentenceTransformer
        import numpy as np
        
        try:
            model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
            
            # 编码查询、响应和参考答案
            query_embedding = model.encode(query)
            response_embedding = model.encode(response)
            reference_embedding = model.encode(reference_answer)
            
            # 计算响应与查询的相关性
            query_response_similarity = np.dot(query_embedding, response_embedding) / (
                np.linalg.norm(query_embedding) * np.linalg.norm(response_embedding)
            )
            
            # 计算响应与参考答案的相似性
            response_reference_similarity = np.dot(response_embedding, reference_embedding) / (
                np.linalg.norm(response_embedding) * np.linalg.norm(reference_embedding)
            )
            
            # 综合得分
            relevance_score = 0.7 * query_response_similarity + 0.3 * response_reference_similarity
            
            return float(relevance_score)
            
        except ImportError:
            # 回退到简单实现
            return 0.5
    
    def _evaluate_fluency(self, response):
        """评估流畅度"""
        # 简单实现：基于句子结构和长度
        import re
        
        sentences = re.split(r'[。！？!?]', response)
        sentences = [s.strip() for s in sentences if s.strip()]
        
        if not sentences:
            return 0.0
        
        # 检查句子长度分布
        lengths = [len(s) for s in sentences]
        avg_length = sum(lengths) / len(lengths)
        
        # 理想句子长度在10-50字符之间
        if 10 <= avg_length <= 50:
            fluency = 0.8
        elif 5 <= avg_length <= 100:
            fluency = 0.6
        else:
            fluency = 0.4
        
        # 检查是否有明显的语法问题（简化）
        problem_patterns = [
            r'。。', r'！！', r'？？',  # 重复标点
            r'\s{3,}',  # 多个空格
            r'[a-zA-Z][\u4e00-\u9fa5]|[\u4e00-\u9fa5][a-zA-Z]'  # 中英文混合无空格
        ]
        
        for pattern in problem_patterns:
            if re.search(pattern, response):
                fluency -= 0.1
        
        return max(0.0, min(1.0, fluency))
    
    def _evaluate_factuality(self, query, response, reference_answer):
        """评估事实准确性"""
        # 使用LLM评估（简化实现）
        # 实际应用中可以使用更复杂的评估方法
        return 0.7  # 简化返回固定值
    
    def _get_test_queries(self):
        """获取测试查询"""
        # 这里可以从文件或数据库加载测试集
        # 简化返回空列表
        return []
    
    def generate_report(self):
        """生成评估报告"""
        report = {
            "timestamp": self._get_current_timestamp(),
            "overall_score": 0.0,
            "component_scores": {},
            "recommendations": []
        }
        
        # 计算总体得分
        total_score = 0.0
        weight_sum = 0.0
        
        # 检索性能（权重0.4）
        if "retrieval" in self.metrics:
            retrieval_score = self._calculate_retrieval_score(self.metrics["retrieval"])
            report["component_scores"]["retrieval"] = {
                "score": retrieval_score,
                "weight": 0.4,
                "details": self.metrics["retrieval"]
            }
            total_score += retrieval_score * 0.4
            weight_sum += 0.4
        
        # 响应质量（权重0.6）
        if "response_quality" in self.metrics:
            response_score = self._calculate_response_score(self.metrics["response_quality"])
            report["component_scores"]["response_quality"] = {
                "score": response_score,
                "weight": 0.6,
                "details": self.metrics["response_quality"]
            }
            total_score += response_score * 0.6
            weight_sum += 0.6
        
        # 计算加权平均
        if weight_sum > 0:
            report["overall_score"] = total_score / weight_sum
        
        # 生成建议
        report["recommendations"] = self._generate_recommendations()
        
        return report
    
    def _calculate_retrieval_score(self, retrieval_metrics):
        """计算检索得分"""
        # 基于Recall@5, Precision@5, MRR计算
        score = 0.0
        
        if "recall@5" in retrieval_metrics:
            score += retrieval_metrics["recall@5"] * 0.4
        
        if "precision@5" in retrieval_metrics:
            score += retrieval_metrics["precision@5"] * 0.3
        
        if "mrr" in retrieval_metrics:
            score += retrieval_metrics["mrr"] * 0.3
        
        return score
    
    def _calculate_response_score(self, response_metrics):
        """计算响应得分"""
        score = 0.0
        
        if "relevance_scores" in response_metrics:
            score += response_metrics["relevance_scores"] * 0.5
        
        if "fluency_scores" in response_metrics:
            score += response_metrics["fluency_scores"] * 0.3
        
        if "factuality_scores" in response_metrics:
            score += response_metrics["factuality_scores"] * 0.2
        
        return score
    
    def _generate_recommendations(self):
        """生成优化建议"""
        recommendations = []
        
        if "retrieval" in self.metrics:
            retrieval_metrics = self.metrics["retrieval"]
            
            if retrieval_metrics.get("recall@5", 0) < 0.5:
                recommendations.append("考虑改进检索器，增加召回率")
            
            if retrieval_metrics.get("precision@5", 0) < 0.3:
                recommendations.append("考虑添加重排序或优化检索策略")
        
        if "response_quality" in self.metrics:
            response_metrics = self.metrics["response_quality"]
            
            if response_metrics.get("relevance_scores", 0) < 0.6:
                recommendations.append("优化响应合成策略，提高回答相关性")
            
            if response_metrics.get("fluency_scores", 0) < 0.7:
                recommendations.append("考虑使用更流畅的LLM或调整生成参数")
        
        if not recommendations:
            recommendations.append("系统表现良好，建议持续监控")
        
        return recommendations
    
    def _get_current_timestamp(self):
        """获取当前时间戳"""
        from datetime import datetime
        return datetime.now().isoformat()
```

---

## 📝 最佳实践总结

### 1. 索引构建最佳实践

1. **选择合适的索引类型**：
   - 语义搜索：向量索引
   - 精确匹配：关键词索引
   - 复杂查询：混合或复合索引

2. **优化索引参数**：
   - 块大小：根据文档类型调整（技术文档500-1000字，新闻300-500字）
   - 重叠大小：块大小的20-30%
   - 向量维度：与嵌入模型匹配

3. **分层索引策略**：
   - 文档级索引用于概览
   - 段落级索引用于细节
   - 混合使用提高效率

### 2. 检索优化技巧

1. **混合检索策略**：
   - 结合向量和关键词检索
   - 使用RRF等融合算法
   - 动态调整权重

2. **重排序优化**：
   - 检索时使用较大top_k（如50）
   - 重排序时使用较小top_k（如10）
   - 使用交叉编码器等重排序模型

3. **缓存机制**：
   - 缓存频繁查询结果
   - 缓存向量嵌入
   - 实施缓存失效策略

### 3. 响应合成建议

1. **模式选择**：
   - 简单查询：compact模式
   - 复杂查询：refine模式
   - 多文档：tree_summarize模式

2. **质量提升**：
   - 添加引用支持
   - 结构化输出
   - 多语言支持

3. **评估监控**：
   - 定期评估检索性能
   - 监控响应质量
   - 基于反馈优化

### 4. 性能与扩展性

| 组件 | 优化方向 | 预期效果 |
|------|---------|---------|
| **向量索引** | 使用IVF或HNSW索引 | 搜索速度提升2-10倍 |
| **检索器** | 实施混合检索 | 准确率提升10-30% |
| **查询引擎** | 添加缓存机制 | 响应时间减少30-70% |
| **响应合成** | 优化提示工程 | 质量提升20-50% |

---

## 🚀 下一步行动计划

1. **实施基础索引**：
   - 选择适合您数据的索引类型
   - 构建并测试向量索引
   - 评估检索性能

2. **优化检索流程**：
   - 实验不同检索策略
   - 实现混合检索
   - 添加重排序功能

3. **完善查询系统**：
   - 构建查询引擎
   - 添加对话支持
   - 实施响应合成

4. **建立评估体系**：
   - 创建测试数据集
   - 实施定期评估
   - 基于反馈优化

**关键要点**：索引和检索是RAG系统的核心，选择合适的索引结构、优化检索策略、实施有效的响应合成是构建高性能RAG系统的关键。

在下一课程中，我们将探讨LlamaIndex的高级功能和生产部署。