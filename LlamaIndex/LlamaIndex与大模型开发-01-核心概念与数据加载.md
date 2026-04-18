---
tags:
  - LlamaIndex
  - 核心概念
  - 基础
---

# LlamaIndex与大模型开发-01: 核心概念与数据加载

## 📖 课程概述

本课程介绍LlamaIndex的核心概念、架构设计以及数据加载与解析的基本流程。课程涵盖LlamaIndex的组件体系、数据加载器、文档解析器、文本分割器等核心模块，为构建高效的大模型应用奠定基础。

---

## 🦙 LlamaIndex概念及架构

### 1. LlamaIndex是什么？

LlamaIndex是一个数据框架，用于连接大型语言模型（LLMs）和外部数据源。它提供了一套完整的工具链，使得LLMs能够高效地访问、理解和利用私有或特定领域的数据。

#### 核心价值主张

```python
# LlamaIndex的核心价值可以通过以下对比来理解

class TraditionalRAG:
    """传统RAG实现"""
    def __init__(self):
        self.components = [
            "数据加载器",
            "文本分割器", 
            "向量化器",
            "向量数据库",
            "检索器",
            "提示工程",
            "LLM集成"
        ]
    
    def build(self):
        """需要手动集成所有组件"""
        print("挑战：需要手动配置和集成多个独立组件")
        print("复杂度：高")
        print("维护成本：高")


class LlamaIndexRAG:
    """LlamaIndex驱动的RAG"""
    def __init__(self):
        self.framework = "LlamaIndex"
    
    def build(self):
        """一站式解决方案"""
        print("优势：一体化框架，开箱即用")
        print("集成度：预集成所有必要组件")
        print("扩展性：模块化设计，易于扩展")
```

#### 关键特性

| 特性 | 描述 | 优势 |
|------|------|------|
| **统一数据层** | 抽象各种数据源为统一接口 | 简化数据接入 |
| **智能索引** | 支持多种索引结构 | 优化检索效率 |
| **查询引擎** | 高级查询和推理能力 | 提升回答质量 |
| **模块化设计** | 可插拔组件架构 | 灵活定制 |
| **生产就绪** | 内置监控、缓存、优化 | 直接用于生产 |

### 2. LlamaIndex架构设计

#### 整体架构概览

```
用户查询
    ↓
查询引擎 (Query Engine)
    ↓
检索器 (Retriever) → 索引 (Index)
    ↓                    ↓
响应合成器 (Response Synthesizer) ← 文档 (Documents)
    ↓
LLM (大型语言模型)
    ↓
最终回答
```

#### 核心组件详解

```python
class LlamaIndexArchitecture:
    """LlamaIndex架构组件"""
    
    COMPONENTS = {
        # 数据层
        "data_connectors": {
            "description": "数据连接器，支持各种数据源",
            "examples": ["本地文件", "数据库", "API", "云存储"],
            "key_classes": ["SimpleDirectoryReader", "DatabaseReader"]
        },
        
        # 文档层
        "document_processors": {
            "description": "文档处理器，解析和转换数据",
            "examples": ["文本分割", "元数据提取", "格式转换"],
            "key_classes": ["SentenceSplitter", "TokenTextSplitter"]
        },
        
        # 索引层
        "index_structures": {
            "description": "索引结构，组织文档数据",
            "examples": ["向量索引", "树索引", "关键词索引", "图索引"],
            "key_classes": ["VectorStoreIndex", "TreeIndex", "KeywordTableIndex"]
        },
        
        # 查询层
        "query_engines": {
            "description": "查询引擎，处理用户查询",
            "examples": ["检索增强生成", "多文档查询", "推理查询"],
            "key_classes": ["RetrieverQueryEngine", "SubQuestionQueryEngine"]
        },
        
        # 响应层
        "response_synthesizers": {
            "description": "响应合成器，生成最终回答",
            "examples": ["紧凑响应", "树摘要", "精炼上下文"],
            "key_classes": ["CompactAndRefine", "TreeSummarize", "Refine"]
        }
    }
    
    def get_component_flow(self, use_case):
        """获取不同用例的组件流程"""
        flows = {
            "simple_rag": [
                "数据连接器 → 文档处理器 → 向量索引 → 查询引擎 → 响应合成"
            ],
            "multi_source": [
                "多个数据连接器 → 统一文档处理器 → 混合索引 → 智能查询 → 融合响应"
            ],
            "hierarchical": [
                "数据连接器 → 分层文档处理 → 树索引 → 分层查询 → 树摘要响应"
            ]
        }
        return flows.get(use_case, flows["simple_rag"])
```

#### 组件交互关系

```python
from typing import List, Dict, Any
from abc import ABC, abstractmethod

class DataConnector(ABC):
    """数据连接器基类"""
    @abstractmethod
    def load_data(self) -> List[Dict[str, Any]]:
        pass

class DocumentProcessor(ABC):
    """文档处理器基类"""
    @abstractmethod
    def process(self, documents: List[Dict]) -> List[Dict]:
        pass

class Index(ABC):
    """索引基类"""
    @abstractmethod
    def build(self, documents: List[Dict]):
        pass
    
    @abstractmethod
    def query(self, query: str) -> List[Dict]:
        pass

class QueryEngine(ABC):
    """查询引擎基类"""
    def __init__(self, index: Index):
        self.index = index
    
    @abstractmethod
    def query(self, query: str) -> str:
        pass

class ResponseSynthesizer(ABC):
    """响应合成器基类"""
    @abstractmethod
    def synthesize(self, query: str, contexts: List[Dict]) -> str:
        pass


class LlamaIndexPipeline:
    """完整的LlamaIndex管道"""
    
    def __init__(self):
        self.components = {
            "connector": None,
            "processor": None,
            "index": None,
            "query_engine": None,
            "synthesizer": None
        }
    
    def build(self, config: Dict[str, Any]):
        """构建完整管道"""
        # 1. 数据连接
        self.components["connector"] = self._create_connector(config["data_source"])
        
        # 2. 文档处理
        self.components["processor"] = self._create_processor(config["processing"])
        
        # 3. 索引构建
        self.components["index"] = self._create_index(config["index_type"])
        
        # 4. 查询引擎
        self.components["query_engine"] = self._create_query_engine(
            self.components["index"],
            config["query_strategy"]
        )
        
        # 5. 响应合成
        self.components["synthesizer"] = self._create_synthesizer(config["response_mode"])
    
    def query(self, question: str) -> str:
        """执行查询"""
        # 通过索引检索
        contexts = self.components["index"].query(question)
        
        # 合成响应
        response = self.components["synthesizer"].synthesize(question, contexts)
        
        return response
```

### 3. LlamaIndex vs 其他框架

#### 与其他RAG框架对比

```python
class FrameworkComparison:
    """框架对比分析"""
    
    FRAMEWORKS = {
        "LlamaIndex": {
            "focus": "数据连接和索引",
            "strengths": ["数据源支持广泛", "索引类型多样", "生产就绪"],
            "weaknesses": ["学习曲线较陡", "定制化需要深入理解"],
            "best_for": ["企业级应用", "复杂数据源", "生产部署"]
        },
        "LangChain": {
            "focus": "链式工作流",
            "strengths": ["组件丰富", "社区活跃", "灵活性高"],
            "weaknesses": ["集成复杂度高", "需要更多配置"],
            "best_for": ["研究原型", "复杂工作流", "实验性项目"]
        },
        "Haystack": {
            "focus": "问答系统",
            "strengths": ["问答优化", "可视化工具", "文档完善"],
            "weaknesses": ["数据源有限", "扩展性一般"],
            "best_for": ["问答系统", "文档搜索", "快速原型"]
        },
        "Custom RAG": {
            "focus": "完全定制",
            "strengths": ["完全控制", "极致优化", "无框架约束"],
            "weaknesses": ["开发成本高", "维护困难", "重复造轮子"],
            "best_for": ["特殊需求", "性能关键", "技术研究"]
        }
    }
    
    def recommend_framework(self, requirements: Dict[str, Any]) -> str:
        """根据需求推荐框架"""
        scores = {}
        
        for framework, info in self.FRAMEWORKS.items():
            score = 0
            
            # 根据需求匹配
            if requirements.get("production_ready") and info["best_for"] == "企业级应用":
                score += 3
            
            if requirements.get("data_source_complexity") == "high" and "数据源支持广泛" in info["strengths"]:
                score += 2
            
            if requirements.get("development_speed") == "fast" and "快速原型" in info["best_for"]:
                score += 2
            
            if requirements.get("customization") == "high" and "完全控制" in info["strengths"]:
                score += 2
            
            scores[framework] = score
        
        return max(scores, key=scores.get)
```

#### 选择建议

1. **选择LlamaIndex当**：
   - 需要连接多种数据源（数据库、API、文件等）
   - 需要多种索引结构（向量、树、关键词等）
   - 计划部署到生产环境
   - 需要企业级功能（监控、缓存、优化）

2. **考虑其他框架当**：
   - 只需要简单的问答功能
   - 专注于研究工作流
   - 需要高度定制化
   - 项目规模较小

---

## 📄 数据加载与解析

### 1. 数据加载器 (Data Loaders)

#### 内置数据加载器

LlamaIndex提供了丰富的数据加载器，支持各种数据源：

```python
from llama_index.core import SimpleDirectoryReader
from llama_index.readers.file import PDFReader, DocxReader
from llama_index.readers.database import DatabaseReader
from llama_index.readers.web import SimpleWebPageReader

class DataLoaderExamples:
    """数据加载器示例"""
    
    def load_local_files(self):
        """加载本地文件"""
        # 1. 简单目录读取器（自动检测文件类型）
        reader = SimpleDirectoryReader(
            input_dir="./data",
            recursive=True,  # 递归读取子目录
            required_exts=[".pdf", ".docx", ".txt", ".md"],
            exclude_hidden=True  # 排除隐藏文件
        )
        
        documents = reader.load_data()
        print(f"加载了 {len(documents)} 个文档")
        
        return documents
    
    def load_specific_file_types(self):
        """加载特定文件类型"""
        documents = []
        
        # PDF文件
        pdf_reader = PDFReader()
        pdf_docs = pdf_reader.load_data(file="./data/report.pdf")
        documents.extend(pdf_docs)
        
        # Word文档
        docx_reader = DocxReader()
        docx_docs = docx_reader.load_data(file="./data/manual.docx")
        documents.extend(docx_docs)
        
        # 纯文本文件
        with open("./data/notes.txt", "r", encoding="utf-8") as f:
            text = f.read()
            documents.append({"text": text, "metadata": {"source": "notes.txt"}})
        
        return documents
    
    def load_from_database(self, connection_string):
        """从数据库加载"""
        from sqlalchemy import create_engine
        
        engine = create_engine(connection_string)
        
        db_reader = DatabaseReader(engine=engine)
        
        # 加载特定表
        documents = db_reader.load_data(
            table_name="documents",
            text_columns=["content", "title"],  # 指定文本列
            metadata_columns=["id", "created_at", "author"]  # 元数据列
        )
        
        return documents
    
    def load_from_web(self):
        """从网页加载"""
        # 单个网页
        web_reader = SimpleWebPageReader()
        documents = web_reader.load_data(urls=["https://example.com/article"])
        
        # 多个网页
        urls = [
            "https://example.com/page1",
            "https://example.com/page2",
            "https://example.com/page3"
        ]
        
        all_documents = []
        for url in urls:
            try:
                docs = web_reader.load_data(urls=[url])
                all_documents.extend(docs)
            except Exception as e:
                print(f"加载 {url} 失败: {e}")
        
        return all_documents
    
    def load_from_api(self, api_endpoint, params=None):
        """从API加载"""
        import requests
        import json
        
        response = requests.get(api_endpoint, params=params or {})
        data = response.json()
        
        # 转换API响应为文档
        documents = []
        
        if isinstance(data, list):
            for item in data:
                # 提取文本内容
                text_parts = []
                if "title" in item:
                    text_parts.append(f"标题: {item['title']}")
                if "content" in item:
                    text_parts.append(item["content"])
                if "summary" in item:
                    text_parts.append(f"摘要: {item['summary']}")
                
                text = "\n\n".join(text_parts)
                
                # 创建文档对象
                doc = {
                    "text": text,
                    "metadata": {
                        "source": api_endpoint,
                        "id": item.get("id"),
                        "type": "api_data"
                    }
                }
                documents.append(doc)
        
        return documents
```

#### 自定义数据加载器

```python
from typing import List, Optional
from llama_index.core import Document

class CustomDataLoader:
    """自定义数据加载器"""
    
    def __init__(self, config: Optional[dict] = None):
        self.config = config or {}
        
    def load_data(self, source, **kwargs) -> List[Document]:
        """加载数据并转换为Document对象"""
        raw_data = self._load_raw_data(source, **kwargs)
        documents = self._convert_to_documents(raw_data)
        return documents
    
    def _load_raw_data(self, source, **kwargs):
        """加载原始数据"""
        # 根据源类型选择加载方法
        if isinstance(source, str):
            if source.startswith("http"):
                return self._load_from_url(source)
            elif source.endswith(".json"):
                return self._load_from_json(source)
            else:
                return self._load_from_file(source)
        
        elif isinstance(source, dict):
            # 已经是字典格式的数据
            return source
        
        else:
            raise ValueError(f"不支持的数据源类型: {type(source)}")
    
    def _load_from_url(self, url):
        """从URL加载"""
        import requests
        
        try:
            response = requests.get(url, timeout=10)
            response.raise_for_status()
            
            # 尝试解析为JSON
            try:
                return response.json()
            except:
                # 否则作为文本
                return {"text": response.text, "source": url}
                
        except requests.RequestException as e:
            raise ValueError(f"加载URL失败: {e}")
    
    def _load_from_json(self, filepath):
        """从JSON文件加载"""
        import json
        
        with open(filepath, 'r', encoding='utf-8') as f:
            return json.load(f)
    
    def _load_from_file(self, filepath):
        """从文本文件加载"""
        with open(filepath, 'r', encoding='utf-8') as f:
            return {"text": f.read(), "source": filepath}
    
    def _convert_to_documents(self, raw_data):
        """转换为Document对象"""
        documents = []
        
        if isinstance(raw_data, dict):
            # 单个文档
            doc = self._create_document(raw_data)
            documents.append(doc)
            
        elif isinstance(raw_data, list):
            # 多个文档
            for item in raw_data:
                doc = self._create_document(item)
                documents.append(doc)
        
        return documents
    
    def _create_document(self, data):
        """创建Document对象"""
        # 提取文本
        if isinstance(data, dict):
            text = data.get("text", data.get("content", ""))
            
            # 如果没有text字段，尝试从其他字段构建
            if not text:
                text_parts = []
                for key, value in data.items():
                    if key not in ["id", "metadata", "source"] and isinstance(value, str):
                        text_parts.append(f"{key}: {value}")
                text = "\n".join(text_parts)
            
            # 提取元数据
            metadata = data.get("metadata", {})
            
            # 添加其他元数据
            for key in ["id", "source", "title", "author", "date"]:
                if key in data and key not in metadata:
                    metadata[key] = data[key]
            
        else:
            text = str(data)
            metadata = {}
        
        # 创建Document对象
        from llama_index.core import Document
        
        return Document(
            text=text,
            metadata=metadata,
            excluded_embed_metadata_keys=self.config.get("excluded_embed_metadata", []),
            excluded_llm_metadata_keys=self.config.get("excluded_llm_metadata", [])
        )
```

### 2. 文档解析器 (Document Parsers)

#### 文本解析器

```python
from llama_index.core.node_parser import (
    SentenceSplitter,
    TokenTextSplitter,
    SemanticSplitterNodeParser,
    CodeSplitter
)

class DocumentParserExamples:
    """文档解析器示例"""
    
    def __init__(self):
        # 初始化各种解析器
        self.parsers = {
            "sentence": self._create_sentence_splitter(),
            "token": self._create_token_splitter(),
            "semantic": self._create_semantic_splitter(),
            "code": self._create_code_splitter()
        }
    
    def _create_sentence_splitter(self):
        """创建句子分割器"""
        return SentenceSplitter(
            chunk_size=1024,  # 块大小（字符数）
            chunk_overlap=200,  # 重叠大小
            separator=" ",  # 分隔符
            paragraph_separator="\n\n",  # 段落分隔符
            secondary_chunking_regex="[^,.;。！？!?]+[,.;。！？!?]?",  # 二次分割正则
            include_metadata=True,  # 包含元数据
            include_prev_next_rel=True  # 包含前后关系
        )
    
    def _create_token_splitter(self):
        """创建Token分割器"""
        return TokenTextSplitter(
            chunk_size=512,  # Token数量
            chunk_overlap=50,  # 重叠Token数
            separator=" ",  # 分隔符
            backup_separators=["\n"]  # 备选分隔符
        )
    
    def _create_semantic_splitter(self):
        """创建语义分割器"""
        try:
            from langchain.embeddings import OpenAIEmbeddings
            
            embed_model = OpenAIEmbeddings()
            
            return SemanticSplitterNodeParser(
                buffer_size=1,
                breakpoint_percentile_threshold=95,
                embed_model=embed_model
            )
        except ImportError:
            print("OpenAIEmbeddings未安装，使用Token分割器")
            return self._create_token_splitter()
    
    def _create_code_splitter(self):
        """创建代码分割器"""
        return CodeSplitter(
            language="python",  # 编程语言
            chunk_lines=40,  # 每块行数
            chunk_lines_overlap=15,  # 重叠行数
            max_chars=1500  # 最大字符数
        )
    
    def parse_documents(self, documents, parser_type="sentence", **kwargs):
        """解析文档"""
        parser = self.parsers.get(parser_type)
        
        if not parser:
            raise ValueError(f"未知的解析器类型: {parser_type}")
        
        # 解析文档为节点
        nodes = parser.get_nodes_from_documents(documents)
        
        print(f"解析完成：{len(documents)} 个文档 → {len(nodes)} 个节点")
        
        # 分析节点统计
        self._analyze_nodes(nodes)
        
        return nodes
    
    def _analyze_nodes(self, nodes):
        """分析节点统计"""
        import numpy as np
        
        text_lengths = [len(node.text) for node in nodes]
        
        stats = {
            "total_nodes": len(nodes),
            "avg_text_length": np.mean(text_lengths),
            "min_text_length": min(text_lengths),
            "max_text_length": max(text_lengths),
            "std_text_length": np.std(text_lengths)
        }
        
        print("节点统计:")
        for key, value in stats.items():
            print(f"  {key}: {value:.2f}" if isinstance(value, float) else f"  {key}: {value}")
    
    def adaptive_parsing(self, documents, content_type="general"):
        """自适应解析"""
        # 根据内容类型选择解析器
        parser_configs = {
            "general": {"type": "sentence", "chunk_size": 1024},
            "academic": {"type": "sentence", "chunk_size": 512},
            "news": {"type": "sentence", "chunk_size": 768},
            "code": {"type": "code", "language": "python"},
            "legal": {"type": "sentence", "chunk_size": 256},
            "conversation": {"type": "sentence", "separator": "\n"}
        }
        
        config = parser_configs.get(content_type, parser_configs["general"])
        
        # 动态创建解析器
        if config["type"] == "sentence":
            parser = SentenceSplitter(
                chunk_size=config.get("chunk_size", 1024),
                chunk_overlap=200,
                separator=config.get("separator", " ")
            )
        elif config["type"] == "code":
            parser = CodeSplitter(
                language=config.get("language", "python"),
                chunk_lines=40,
                chunk_lines_overlap=15
            )
        else:
            parser = self.parsers[config["type"]]
        
        return parser.get_nodes_from_documents(documents)
```

#### 高级解析技术

```python
class AdvancedDocumentParser:
    """高级文档解析器"""
    
    def __init__(self, llm_model=None):
        self.llm = llm_model
        
    def hierarchical_parsing(self, documents, max_depth=3):
        """分层解析：文档→章节→段落→句子"""
        hierarchical_nodes = []
        
        for doc in documents:
            # 第一层：文档级别
            doc_node = self._create_node(
                text=doc.text[:1000],  # 文档摘要
                metadata={**doc.metadata, "level": "document"},
                parent=None
            )
            hierarchical_nodes.append(doc_node)
            
            # 第二层：章节级别（如果文档有结构）
            chapters = self._extract_chapters(doc.text)
            for i, chapter in enumerate(chapters):
                chapter_node = self._create_node(
                    text=chapter,
                    metadata={
                        **doc.metadata,
                        "level": "chapter",
                        "chapter_index": i,
                        "parent": doc_node.id_
                    },
                    parent=doc_node.id_
                )
                hierarchical_nodes.append(chapter_node)
                
                # 第三层：段落级别
                paragraphs = self._split_into_paragraphs(chapter)
                for j, paragraph in enumerate(paragraphs):
                    if len(paragraph) > 50:  # 跳过太短的段落
                        para_node = self._create_node(
                            text=paragraph,
                            metadata={
                                **doc.metadata,
                                "level": "paragraph",
                                "paragraph_index": j,
                                "parent": chapter_node.id_
                            },
                            parent=chapter_node.id_
                        )
                        hierarchical_nodes.append(para_node)
        
        return hierarchical_nodes
    
    def _extract_chapters(self, text):
        """提取章节"""
        # 简单实现：基于标题模式
        import re
        
        # 中文标题模式
        patterns = [
            r'第[一二三四五六七八九十\d]+章\s+[^\n]+',
            r'[一二三四五六七八九十]、\s*[^\n]+',
            r'\d+\.\s+[^\n]+',
            r'##\s+[^\n]+',  # Markdown二级标题
            r'#\s+[^\n]+'   # Markdown一级标题
        ]
        
        chapters = []
        last_end = 0
        
        for pattern in patterns:
            for match in re.finditer(pattern, text):
                # 获取章节内容（从标题开始到下一个标题或结束）
                start = match.start()
                if start > last_end:
                    # 添加前一个章节
                    if last_end > 0:
                        chapter_text = text[last_end:start]
                        if chapter_text.strip():
                            chapters.append(chapter_text.strip())
                    
                    last_end = start
        
        # 添加最后一个章节
        if last_end < len(text):
            chapter_text = text[last_end:]
            if chapter_text.strip():
                chapters.append(chapter_text.strip())
        
        return chapters if chapters else [text]
    
    def _split_into_paragraphs(self, text, min_length=50):
        """分割为段落"""
        # 按空行分割
        paragraphs = [p.strip() for p in text.split('\n\n') if p.strip()]
        
        # 合并太短的段落
        merged = []
        current = ""
        
        for para in paragraphs:
            if len(current) + len(para) < 500:  # 合并直到达到一定长度
                if current:
                    current += "\n\n" + para
                else:
                    current = para
            else:
                if current:
                    merged.append(current)
                current = para
        
        if current:
            merged.append(current)
        
        return merged
    
    def semantic_chunking(self, text, embed_model=None):
        """语义分块：基于语义相似度分块"""
        try:
            from sentence_transformers import SentenceTransformer
            import numpy as np
            
            # 加载嵌入模型
            if embed_model is None:
                embed_model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
            
            # 分割为句子
            import re
            sentences = re.split(r'[。！？!?]', text)
            sentences = [s.strip() for s in sentences if s.strip()]
            
            if len(sentences) < 2:
                return [text]
            
            # 计算句子嵌入
            embeddings = embed_model.encode(sentences)
            
            # 计算句子间的余弦相似度
            from sklearn.metrics.pairwise import cosine_similarity
            similarity_matrix = cosine_similarity(embeddings)
            
            # 基于相似度分块
            chunks = []
            current_chunk = []
            threshold = 0.7  # 相似度阈值
            
            for i in range(len(sentences)):
                if not current_chunk:
                    current_chunk.append(sentences[i])
                else:
                    # 计算当前句子与上一个句子的相似度
                    similarity = similarity_matrix[i-1, i]
                    
                    if similarity > threshold:
                        current_chunk.append(sentences[i])
                    else:
                        # 相似度低，开始新块
                        chunks.append("。".join(current_chunk) + "。")
                        current_chunk = [sentences[i]]
            
            # 添加最后一个块
            if current_chunk:
                chunks.append("。".join(current_chunk) + "。")
            
            return chunks
            
        except ImportError:
            print("sentence-transformers未安装，使用简单分割")
            return self._split_into_paragraphs(text)
    
    def _create_node(self, text, metadata, parent=None):
        """创建节点"""
        from llama_index.core.schema import TextNode
        
        return TextNode(
            text=text,
            metadata=metadata,
            relationships={"parent": parent} if parent else {}
        )
```

### 3. 文本分割策略

#### 分割策略选择

```python
class TextSplittingStrategies:
    """文本分割策略"""
    
    def __init__(self):
        self.strategies = {
            "fixed_size": self._fixed_size_strategy,
            "semantic": self._semantic_strategy,
            "recursive": self._recursive_strategy,
            "markdown": self._markdown_strategy,
            "code": self._code_strategy
        }
    
    def split_text(self, text, strategy="fixed_size", **kwargs):
        """分割文本"""
        split_func = self.strategies.get(strategy)
        
        if not split_func:
            raise ValueError(f"未知的分割策略: {strategy}")
        
        return split_func(text, **kwargs)
    
    def _fixed_size_strategy(self, text, chunk_size=1000, chunk_overlap=200):
        """固定大小分割策略"""
        chunks = []
        start = 0
        text_length = len(text)
        
        while start < text_length:
            # 计算结束位置
            end = start + chunk_size
            
            # 如果结束位置超过文本长度，调整到文本末尾
            if end > text_length:
                end = text_length
            else:
                # 尝试在句号、感叹号、问号处分割
                for punctuation in ['。', '！', '？', '.', '!', '?', '\n\n']:
                    last_occurrence = text.rfind(punctuation, start, end)
                    if last_occurrence != -1 and last_occurrence > start + chunk_size * 0.3:
                        end = last_occurrence + 1  # 包含标点
                        break
            
            chunk = text[start:end]
            chunks.append(chunk)
            
            # 移动起始位置，考虑重叠
            start = end - chunk_overlap
            
            # 确保向前移动
            if start <= end - chunk_overlap:
                start = end
        
        return chunks
    
    def _semantic_strategy(self, text, similarity_threshold=0.7):
        """语义分割策略"""
        from AdvancedDocumentParser import AdvancedDocumentParser
        
        parser = AdvancedDocumentParser()
        return parser.semantic_chunking(text, threshold=similarity_threshold)
    
    def _recursive_strategy(self, text, separators=None):
        """递归分割策略"""
        if separators is None:
            separators = ["\n\n", "\n", "。", "！", "？", ".", "!", "?", " ", ""]
        
        def recursive_split(text, separators):
            """递归分割函数"""
            # 尝试使用当前分隔符
            separator = separators[0]
            
            if separator == "":
                # 字符级分割（最后一个选项）
                return [text[i:i+500] for i in range(0, len(text), 500)]
            
            splits = text.split(separator)
            
            # 检查分割结果
            good_splits = []
            for s in splits:
                if len(s) < 1000:
                    good_splits.append(s)
                else:
                    # 递归分割
                    good_splits.extend(recursive_split(s, separators[1:]))
            
            # 重新添加分隔符（除了最后一个空分隔符）
            if separator != "":
                result = []
                for i, s in enumerate(good_splits):
                    result.append(s)
                    if i < len(good_splits) - 1:
                        result[-1] += separator
                return result
            else:
                return good_splits
        
        return recursive_split(text, separators)
    
    def _markdown_strategy(self, text):
        """Markdown分割策略"""
        import re
        
        # 基于Markdown标题分割
        pattern = r'(^#+\s+.+$)'  # 匹配标题
        parts = re.split(pattern, text, flags=re.MULTILINE)
        
        chunks = []
        current_chunk = ""
        
        for i, part in enumerate(parts):
            if i % 2 == 1:  # 标题部分
                # 如果有当前块，先保存
                if current_chunk:
                    chunks.append(current_chunk.strip())
                    current_chunk = ""
                
                # 开始新块，包含标题
                current_chunk = part + "\n"
            else:  # 内容部分
                if part.strip():
                    current_chunk += part
        
        # 添加最后一个块
        if current_chunk:
            chunks.append(current_chunk.strip())
        
        # 如果没有任何标题，使用固定大小分割
        if not chunks:
            return self._fixed_size_strategy(text)
        
        return chunks
    
    def _code_strategy(self, text, language="python"):
        """代码分割策略"""
        # 基于语法结构分割代码
        if language == "python":
            return self._split_python_code(text)
        elif language == "javascript":
            return self._split_javascript_code(text)
        else:
            # 通用代码分割：基于函数、类、大括号等
            return self._split_general_code(text)
    
    def _split_python_code(self, code):
        """分割Python代码"""
        import ast
        
        try:
            # 解析Python代码
            tree = ast.parse(code)
            
            chunks = []
            
            # 提取顶级节点（函数、类、赋值等）
            for node in ast.iter_child_nodes(tree):
                # 获取节点源代码
                chunk = ast.unparse(node)
                chunks.append(chunk)
            
            return chunks
            
        except SyntaxError:
            # 语法错误，使用简单分割
            return self._fixed_size_strategy(code, chunk_size=500)
    
    def _split_general_code(self, code):
        """通用代码分割"""
        # 基于空行和缩进分割
        lines = code.split('\n')
        chunks = []
        current_chunk = []
        in_block = False
        indent_level = 0
        
        for line in lines:
            stripped = line.strip()
            
            if not stripped:
                # 空行：可能表示块结束
                if current_chunk and not in_block:
                    chunks.append('\n'.join(current_chunk))
                    current_chunk = []
                elif current_chunk:
                    current_chunk.append(line)
                continue
            
            # 检查缩进变化
            current_indent = len(line) - len(line.lstrip())
            
            if not current_chunk:
                # 开始新块
                current_chunk.append(line)
                indent_level = current_indent
                in_block = current_indent > 0
            elif current_indent > indent_level:
                # 进入子块
                current_chunk.append(line)
                in_block = True
            elif current_indent == indent_level:
                # 同一层级
                current_chunk.append(line)
            else:
                # 缩进减少：块结束
                chunks.append('\n'.join(current_chunk))
                current_chunk = [line]
                indent_level = current_indent
                in_block = current_indent > 0
        
        # 添加最后一个块
        if current_chunk:
            chunks.append('\n'.join(current_chunk))
        
        return chunks
```

---

## 🛠️ 实践指南

### 1. 数据加载最佳实践

#### 数据预处理流水线

```python
class DataPreprocessingPipeline:
    """数据预处理流水线"""
    
    def __init__(self, config=None):
        self.config = config or {}
        self.steps = []
        
    def add_step(self, step_name, step_function, condition=None):
        """添加处理步骤"""
        self.steps.append({
            "name": step_name,
            "function": step_function,
            "condition": condition
        })
    
    def process(self, documents):
        """执行预处理流水线"""
        processed_docs = documents.copy()
        
        for step in self.steps:
            step_name = step["name"]
            step_func = step["function"]
            condition = step["condition"]
            
            # 检查条件
            if condition and not condition(processed_docs):
                print(f"跳过步骤: {step_name} (条件不满足)")
                continue
            
            print(f"执行步骤: {step_name}")
            
            try:
                processed_docs = step_func(processed_docs)
                print(f"步骤完成: {step_name} → {len(processed_docs)} 文档")
            except Exception as e:
                print(f"步骤失败: {step_name} - {e}")
                # 根据配置决定是否继续
                if self.config.get("continue_on_error", True):
                    continue
                else:
                    raise
        
        return processed_docs
    
    @staticmethod
    def create_default_pipeline():
        """创建默认预处理流水线"""
        pipeline = DataPreprocessingPipeline()
        
        # 步骤1: 清理文本
        pipeline.add_step(
            "text_cleaning",
            lambda docs: [DataPreprocessingPipeline.clean_text(doc) for doc in docs]
        )
        
        # 步骤2: 语言检测和过滤
        pipeline.add_step(
            "language_filtering",
            lambda docs: [doc for doc in docs if DataPreprocessingPipeline.detect_language(doc.text) == "zh"],
            condition=lambda docs: len(docs) > 10  # 只有文档多时才过滤
        )
        
        # 步骤3: 质量过滤
        pipeline.add_step(
            "quality_filtering",
            lambda docs: [doc for doc in docs if DataPreprocessingPipeline.check_quality(doc.text)],
            condition=lambda docs: len(docs) > 5
        )
        
        # 步骤4: 去重
        pipeline.add_step(
            "deduplication",
            DataPreprocessingPipeline.deduplicate_documents
        )
        
        # 步骤5: 元数据增强
        pipeline.add_step(
            "metadata_enrichment",
            lambda docs: [DataPreprocessingPipeline.enrich_metadata(doc) for doc in docs]
        )
        
        return pipeline
    
    @staticmethod
    def clean_text(document):
        """清理文本"""
        import re
        
        text = document.text
        
        # 移除多余空白
        text = re.sub(r'\s+', ' ', text)
        
        # 移除特殊字符（保留中文、英文、数字、标点）
        text = re.sub(r'[^\u4e00-\u9fa5a-zA-Z0-9\s\.\,\!\!\"\"\'\'、、：；（）《》【】\-\—\–]', '', text)
        
        # 标准化标点
        text = text.replace('，', ',').replace('。', '.').replace('！', '!').replace('？', '?')
        
        # 更新文档
        document.text = text.strip()
        return document
    
    @staticmethod
    def detect_language(text, sample_size=500):
        """检测语言"""
        sample = text[:sample_size]
        
        # 简单中文检测
        import re
        
        chinese_chars = re.findall(r'[\u4e00-\u9fa5]', sample)
        english_chars = re.findall(r'[a-zA-Z]', sample)
        
        if len(chinese_chars) > len(english_chars):
            return "zh"
        elif len(english_chars) > len(chinese_chars):
            return "en"
        else:
            return "mixed"
    
    @staticmethod
    def check_quality(text, min_length=50, max_repetition=0.3):
        """检查文本质量"""
        if len(text) < min_length:
            return False
        
        # 检查重复内容
        words = text.split()
        if len(words) < 10:
            return True
        
        # 计算重复率
        from collections import Counter
        word_counts = Counter(words)
        most_common_count = word_counts.most_common(1)[0][1] if word_counts else 0
        repetition_rate = most_common_count / len(words)
        
        return repetition_rate <= max_repetition
    
    @staticmethod
    def deduplicate_documents(documents, similarity_threshold=0.9):
        """文档去重"""
        if len(documents) <= 1:
            return documents
        
        try:
            from sentence_transformers import SentenceTransformer
            import numpy as np
            from sklearn.metrics.pairwise import cosine_similarity
            
            # 加载嵌入模型
            model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
            
            # 计算文档嵌入
            texts = [doc.text[:1000] for doc in documents]  # 只取前1000字符比较
            embeddings = model.encode(texts)
            
            # 计算相似度矩阵
            similarity_matrix = cosine_similarity(embeddings)
            
            # 去重
            unique_indices = []
            visited = set()
            
            for i in range(len(documents)):
                if i in visited:
                    continue
                
                unique_indices.append(i)
                
                # 找到与当前文档相似的其他文档
                for j in range(i+1, len(documents)):
                    if similarity_matrix[i, j] > similarity_threshold:
                        visited.add(j)
            
            return [documents[i] for i in unique_indices]
            
        except ImportError:
            # 如果没有安装模型，使用简单文本哈希去重
            seen_texts = set()
            unique_docs = []
            
            for doc in documents:
                text_hash = hash(doc.text[:500])  # 只哈希前500字符
                if text_hash not in seen_texts:
                    seen_texts.add(text_hash)
                    unique_docs.append(doc)
            
            return unique_docs
    
    @staticmethod
    def enrich_metadata(document):
        """增强元数据"""
        text = document.text
        
        # 提取基本信息
        metadata = document.metadata.copy()
        
        # 文档长度
        metadata["length_chars"] = len(text)
        metadata["length_words"] = len(text.split())
        
        # 估计阅读时间（按300字/分钟）
        metadata["estimated_reading_time_minutes"] = max(1, metadata["length_words"] // 300)
        
        # 提取关键词（简单实现）
        import jieba.analyse
        
        try:
            keywords = jieba.analyse.extract_tags(text, topK=5)
            metadata["keywords"] = keywords
        except:
            pass
        
        # 检测文档类型
        metadata["document_type"] = DataPreprocessingPipeline.detect_document_type(text)
        
        document.metadata = metadata
        return document
    
    @staticmethod
    def detect_document_type(text):
        """检测文档类型"""
        text_lower = text.lower()
        
        # 基于关键词的简单分类
        type_patterns = {
            "technical": ["代码", "函数", "类", "def ", "class ", "import "],
            "academic": ["研究", "实验", "方法", "结果", "讨论", "参考文献"],
            "news": ["报道", "记者", "电", "讯", "本报讯"],
            "manual": ["步骤", "操作", "安装", "配置", "使用说明"],
            "conversation": ["你好", "请问", "谢谢", "不客气", "对话"],
            "legal": ["条款", "协议", "合同", "法律", "权利", "义务"]
        }
        
        for doc_type, keywords in type_patterns.items():
            for keyword in keywords:
                if keyword.lower() in text_lower:
                    return doc_type
        
        return "general"
```

### 2. 性能优化技巧

#### 批量处理

```python
class BatchProcessor:
    """批量处理器"""
    
    def __init__(self, batch_size=100, max_workers=4):
        self.batch_size = batch_size
        self.max_workers = max_workers
    
    def process_batches(self, items, process_function):
        """批量处理"""
        import concurrent.futures
        
        results = []
        total_items = len(items)
        
        print(f"开始批量处理，共 {total_items} 个项目，批次大小: {self.batch_size}")
        
        # 分批
        batches = [items[i:i+self.batch_size] for i in range(0, total_items, self.batch_size)]
        
        with concurrent.futures.ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            # 提交批次任务
            future_to_batch = {
                executor.submit(self._process_batch, batch, process_function): i
                for i, batch in enumerate(batches)
            }
            
            # 收集结果
            for future in concurrent.futures.as_completed(future_to_batch):
                batch_index = future_to_batch[future]
                try:
                    batch_result = future.result()
                    results.extend(batch_result)
                    print(f"批次 {batch_index + 1}/{len(batches)} 完成")
                except Exception as e:
                    print(f"批次 {batch_index + 1} 处理失败: {e}")
        
        print(f"批量处理完成，处理了 {len(results)} 个项目")
        return results
    
    def _process_batch(self, batch, process_function):
        """处理单个批次"""
        batch_results = []
        
        for item in batch:
            try:
                result = process_function(item)
                batch_results.append(result)
            except Exception as e:
                print(f"项目处理失败: {e}")
                # 根据需求决定是否添加空结果或跳过
        
        return batch_results
```

#### 缓存机制

```python
import hashlib
import pickle
import os
from functools import wraps

class ProcessingCache:
    """处理缓存"""
    
    def __init__(self, cache_dir="./cache"):
        self.cache_dir = cache_dir
        os.makedirs(cache_dir, exist_ok=True)
    
    def cached(self, prefix="", version="v1"):
        """缓存装饰器"""
        def decorator(func):
            @wraps(func)
            def wrapper(*args, **kwargs):
                # 生成缓存键
                cache_key = self._generate_cache_key(prefix, func.__name__, args, kwargs, version)
                cache_file = os.path.join(self.cache_dir, f"{cache_key}.pkl")
                
                # 检查缓存
                if os.path.exists(cache_file):
                    print(f"从缓存加载: {func.__name__}")
                    with open(cache_file, 'rb') as f:
                        return pickle.load(f)
                
                # 执行函数
                print(f"执行计算: {func.__name__}")
                result = func(*args, **kwargs)
                
                # 保存到缓存
                with open(cache_file, 'wb') as f:
                    pickle.dump(result, f)
                
                return result
            return wrapper
        return decorator
    
    def _generate_cache_key(self, prefix, func_name, args, kwargs, version):
        """生成缓存键"""
        # 序列化参数
        import json
        
        try:
            args_str = json.dumps(args, sort_keys=True, default=str)
            kwargs_str = json.dumps(kwargs, sort_keys=True, default=str)
        except:
            # 如果无法JSON序列化，使用repr
            args_str = repr(args)
            kwargs_str = repr(kwargs)
        
        key_data = f"{prefix}_{func_name}_{args_str}_{kwargs_str}_{version}"
        
        # 计算哈希
        return hashlib.md5(key_data.encode()).hexdigest()
    
    def clear_cache(self, prefix=None):
        """清理缓存"""
        if prefix:
            # 清理特定前缀的缓存
            pattern = f"{prefix}_"
            for filename in os.listdir(self.cache_dir):
                if filename.startswith(pattern):
                    os.remove(os.path.join(self.cache_dir, filename))
        else:
            # 清理所有缓存
            for filename in os.listdir(self.cache_dir):
                os.remove(os.path.join(self.cache_dir, filename))
        
        print("缓存已清理")
```

---

## 📝 总结

第一天的课程涵盖了LlamaIndex的核心概念、架构设计以及数据加载与解析的基本流程。关键要点包括：

### 核心收获

1. **LlamaIndex定位**：连接LLMs和外部数据的一体化框架
2. **模块化架构**：数据连接器→文档处理器→索引→查询引擎→响应合成的清晰流程
3. **丰富的数据加载器**：支持文件、数据库、API、网页等多种数据源
4. **智能文档解析**：多种解析策略适应不同文档类型
5. **文本分割技术**：固定大小、语义、递归、Markdown、代码等多种分割策略

### 实践建议

1. **数据预处理很重要**：在加载数据前进行清洗、过滤、去重等预处理
2. **选择合适的解析器**：根据文档类型选择最合适的解析策略
3. **利用缓存优化性能**：对耗时操作使用缓存机制
4. **实施批量处理**：大规模数据处理时使用批量处理提高效率

### 下一步

在下一课程中，我们将深入探讨文档索引与向量存储，包括：
- 向量索引的原理和实现
- 多种索引结构的比较和选择
- 向量数据库的集成和优化
- 索引构建的最佳实践

**行动项**：尝试使用今天学到的知识，从您的数据源加载一些文档，并实验不同的解析和分割策略，观察它们对最终文档质量的影响。

下一课: [[LlamaIndex-02-WorkFlow工作流.md]]
