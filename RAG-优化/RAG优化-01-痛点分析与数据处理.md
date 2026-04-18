---
tags:
  - RAG
  - 优化
  - 基础
---

# RAG优化-01: 痛点分析与数据处理

## 📖 课程概述

本课程深入分析RAG系统在商业化应用中遇到的痛点，介绍Advanced RAG的核心原理，并详细讲解数据处理阶段的优化策略。课程内容涵盖RAG系统的性能瓶颈、准确性问题和解决方案，为构建企业级RAG系统奠定基础。

---

## 🔍 RAG商业化痛点分析与优化

### RAG系统商业化面临的挑战

#### 1. 性能瓶颈分析

##### 检索延迟问题
- **问题描述**：随着知识库规模增大，检索时间线性增长
- **影响**：用户等待时间过长，体验下降
- **典型数据**：
  - 10万文档：检索时间 2-5秒
  - 100万文档：检索时间 10-30秒
  - 1000万文档：检索时间 60秒以上

##### 内存和存储成本
- **向量存储开销**：每个向量 1536维（OpenAI）≈ 6KB
- **存储需求计算**：
  ```
  1M文档 × 6KB = 6GB（纯向量）
  加上索引和元数据 ≈ 10-15GB
  ```

##### 并发处理能力
- **单节点限制**：传统RAG系统难以处理高并发查询
- **扩展性差**：垂直扩展成本高，水平扩展复杂

#### 2. 准确性挑战

##### 检索相关性不足
- **语义漂移**：向量检索可能返回语义相关但实际无关的内容
- **关键词缺失**：纯语义检索可能忽略重要关键词匹配
- **多义词问题**：同一词在不同上下文中的含义不同

##### 上下文窗口限制
- **模型限制**：大多数LLM上下文窗口有限（如4K、8K、32K tokens）
- **信息丢失**：需要压缩或截断检索到的文档
- **位置偏差**：LLM对上下文不同位置的关注度不同

##### 幻觉和事实错误
- **源文档噪声**：检索到的文档可能包含错误信息
- **矛盾信息**：不同文档提供矛盾信息
- **时效性问题**：知识库更新不及时导致过时信息

#### 3. 运营和维护挑战

##### 知识库更新
- **全量更新成本**：每次更新需要重新生成所有向量
- **增量更新复杂性**：增量更新可能破坏索引一致性
- **版本管理困难**：多个知识库版本难以管理

##### 监控和评估
- **质量评估主观**：缺乏客观的评估指标
- **问题诊断困难**：性能下降时难以定位原因
- **用户反馈收集**：缺乏有效的反馈机制

##### 安全和合规
- **数据泄露风险**：敏感信息可能通过RAG泄露
- **访问控制复杂**：多租户场景下的权限管理
- **审计日志需求**：需要完整的操作日志

### 商业化RAG优化策略

#### 1. 架构优化

```python
class OptimizedRAGArchitecture:
    """优化的RAG架构"""
    
    def __init__(self):
        self.components = {
            "query_analyzer": QueryAnalyzer(),
            "multi_retriever": MultiRetrieverSystem(),
            "reranker": RerankingModule(),
            "context_optimizer": ContextOptimizer(),
            "llm_gateway": LLMGateway(),
            "cache_layer": CacheLayer()
        }
    
    def process_query(self, query):
        """优化后的查询处理流程"""
        # 1. 查询分析
        analyzed_query = self.components["query_analyzer"].analyze(query)
        
        # 2. 多路检索
        candidate_docs = self.components["multi_retriever"].retrieve(
            analyzed_query, 
            limit=20
        )
        
        # 3. 重新排序
        ranked_docs = self.components["reranker"].rerank(
            candidate_docs, 
            query
        )
        
        # 4. 上下文优化
        optimized_context = self.components["context_optimizer"].optimize(
            ranked_docs[:5],  # 取前5个
            query
        )
        
        # 5. LLM生成（带缓存）
        response = self.components["llm_gateway"].generate(
            query, 
            optimized_context,
            use_cache=True
        )
        
        return response
```

#### 2. 性能优化矩阵

| 优化维度 | 具体策略 | 预期效果 | 实施难度 |
|---------|---------|---------|---------|
| **检索性能** | 分层索引、近似最近邻、量化 | 检索速度提升10-100倍 | 中 |
| **内存优化** | 向量量化、压缩、分片 | 内存使用减少50-80% | 高 |
| **并发处理** | 异步处理、连接池、负载均衡 | 支持1000+并发查询 | 中 |
| **缓存策略** | 多级缓存、语义缓存 | 缓存命中率60-80% | 低 |

#### 3. 成本优化分析

```python
class CostOptimizer:
    """成本优化分析器"""
    
    def analyze_rag_cost(self, system_config):
        """分析RAG系统成本"""
        cost_breakdown = {
            "embedding_costs": self._calculate_embedding_cost(system_config),
            "llm_costs": self._calculate_llm_cost(system_config),
            "storage_costs": self._calculate_storage_cost(system_config),
            "infrastructure_costs": self._calculate_infra_cost(system_config)
        }
        
        total_cost = sum(cost_breakdown.values())
        cost_breakdown["total"] = total_cost
        
        # 优化建议
        recommendations = self._generate_recommendations(
            cost_breakdown, 
            system_config
        )
        
        return {
            "cost_breakdown": cost_breakdown,
            "recommendations": recommendations
        }
    
    def _calculate_embedding_cost(self, config):
        """计算嵌入成本"""
        # 基于文档数量和API价格
        doc_count = config.get("document_count", 0)
        avg_tokens_per_doc = config.get("avg_tokens_per_doc", 1000)
        
        # OpenAI embedding价格：$0.02/1M tokens
        embedding_cost_per_token = 0.02 / 1_000_000
        
        total_tokens = doc_count * avg_tokens_per_doc
        embedding_cost = total_tokens * embedding_cost_per_token
        
        # 加上查询时的嵌入成本
        queries_per_month = config.get("queries_per_month", 10000)
        avg_query_tokens = config.get("avg_query_tokens", 50)
        query_embedding_cost = queries_per_month * avg_query_tokens * embedding_cost_per_token
        
        return embedding_cost + query_embedding_cost
    
    def _generate_recommendations(self, cost_breakdown, config):
        """生成优化建议"""
        recommendations = []
        
        # 如果嵌入成本占比高
        embedding_ratio = cost_breakdown["embedding_costs"] / cost_breakdown["total"]
        if embedding_ratio > 0.3:
            recommendations.append({
                "category": "embedding",
                "suggestion": "考虑使用本地嵌入模型或缓存嵌入结果",
                "expected_savings": "30-50%",
                "effort": "中等"
            })
        
        # 如果LLM成本占比高
        llm_ratio = cost_breakdown["llm_costs"] / cost_breakdown["total"]
        if llm_ratio > 0.4:
            recommendations.append({
                "category": "llm",
                "suggestion": "优化提示词减少token使用，或使用更经济的模型",
                "expected_savings": "20-40%",
                "effort": "低"
            })
        
        return recommendations
```

---

## 🔧 Advanced RAG原理详解

### 1. Advanced RAG架构演进

#### 从Naive RAG到Advanced RAG

```
Naive RAG: 文档 → 分块 → 向量化 → 检索 → LLM生成
              ↓
Advanced RAG: 文档 → 智能分块 → 多路检索 → 重新排序 → 上下文压缩 → LLM生成
                             ↓
                      查询分析/重写
```

#### Advanced RAG核心组件

```python
class AdvancedRAGSystem:
    """Advanced RAG系统"""
    
    def __init__(self):
        # 预处理阶段
        self.document_processor = DocumentProcessor()
        self.query_analyzer = QueryAnalyzer()
        
        # 检索阶段
        self.retriever_orchestrator = RetrieverOrchestrator()
        self.reranker = Reranker()
        
        # 后处理阶段
        self.context_compressor = ContextCompressor()
        self.answer_generator = AnswerGenerator()
        
        # 评估和优化
        self.evaluator = RAGEvaluator()
        self.optimizer = ContinuousOptimizer()
    
    def process(self, query, user_context=None):
        """完整的Advanced RAG处理流程"""
        # 阶段1: 查询分析
        enriched_query = self.query_analyzer.analyze_and_enrich(query, user_context)
        
        # 阶段2: 多路检索
        candidate_docs = self.retriever_orchestrator.retrieve(enriched_query)
        
        # 阶段3: 重新排序
        ranked_docs = self.reranker.rerank(candidate_docs, enriched_query)
        
        # 阶段4: 上下文压缩
        compressed_context = self.context_compressor.compress(ranked_docs, enriched_query)
        
        # 阶段5: 答案生成
        answer = self.answer_generator.generate(enriched_query, compressed_context)
        
        # 阶段6: 评估和记录
        evaluation = self.evaluator.evaluate(query, answer, ranked_docs)
        self.optimizer.record_interaction(query, answer, evaluation)
        
        return {
            "answer": answer,
            "sources": ranked_docs[:3],  # 返回前3个来源
            "confidence": evaluation.get("confidence", 0.5),
            "processing_time": evaluation.get("processing_time", 0)
        }
```

### 2. 查询分析和重写

#### 查询理解模块

```python
class QueryAnalyzer:
    """查询分析器"""
    
    def analyze_and_enrich(self, query, user_context=None):
        """分析并丰富查询"""
        # 基础分析
        analysis = {
            "original_query": query,
            "tokens": len(query.split()),
            "detected_intent": self._detect_intent(query),
            "key_entities": self._extract_entities(query),
            "query_type": self._classify_query_type(query)
        }
        
        # 查询扩展
        expanded_terms = self._expand_query(query)
        if expanded_terms:
            analysis["expanded_terms"] = expanded_terms
        
        # 查询重写
        rewritten_queries = self._rewrite_query(query, analysis)
        analysis["rewritten_queries"] = rewritten_queries
        
        # 添加上下文
        if user_context:
            analysis["user_context"] = user_context
            # 上下文感知的查询重写
            context_aware_query = self._incorporate_context(query, user_context)
            analysis["context_aware_query"] = context_aware_query
        
        return analysis
    
    def _detect_intent(self, query):
        """检测查询意图"""
        intents = {
            "factual": ["是什么", "什么是", "定义", "解释"],
            "procedural": ["如何", "怎么", "步骤", "方法"],
            "comparative": ["比较", "区别", "优劣", "vs"],
            "analytical": ["分析", "为什么", "原因", "影响"],
            "summarization": ["总结", "概述", "要点", "摘要"]
        }
        
        for intent, keywords in intents.items():
            for keyword in keywords:
                if keyword in query:
                    return intent
        
        return "general"
    
    def _extract_entities(self, query):
        """提取实体"""
        # 使用简单的规则提取
        entities = []
        
        # 提取日期
        date_patterns = [
            r"\d{4}年\d{1,2}月\d{1,2}日",
            r"\d{4}-\d{1,2}-\d{1,2}",
            r"今天|明天|昨天|上周|下周|本月|下月"
        ]
        
        for pattern in date_patterns:
            matches = re.findall(pattern, query)
            entities.extend([{"type": "date", "value": m} for m in matches])
        
        # 提取数字
        number_pattern = r"\d+(?:\.\d+)?"
        numbers = re.findall(number_pattern, query)
        entities.extend([{"type": "number", "value": n} for n in numbers])
        
        # 提取专有名词（简单版本）
        # 实际应用中可以使用NER模型
        capital_words = re.findall(r"[A-Z][a-z]+|[A-Z]+", query)
        entities.extend([{"type": "proper_noun", "value": w} for w in capital_words])
        
        return entities
    
    def _classify_query_type(self, query):
        """分类查询类型"""
        query_lower = query.lower()
        
        if any(word in query_lower for word in ["?", "吗", "是不是", "能否"]):
            return "question"
        elif any(word in query_lower for word in ["请", "帮我", "我想要", "需要"]):
            return "request"
        elif any(word in query_lower for word in ["总结", "概括", "摘要"]):
            return "summarization"
        else:
            return "information"
    
    def _expand_query(self, query):
        """查询扩展"""
        # 同义词扩展
        synonym_dict = {
            "电脑": ["计算机", "PC", "笔记本电脑"],
            "手机": ["智能手机", "移动电话", "cellular"],
            "价格": ["价钱", "费用", "成本", "售价"],
            "优点": ["优势", "好处", "长处", "强项"],
            "缺点": ["不足", "弱点", "短处", "缺陷"]
        }
        
        expanded_terms = []
        for term, synonyms in synonym_dict.items():
            if term in query:
                expanded_terms.extend(synonyms)
        
        return list(set(expanded_terms))  # 去重
    
    def _rewrite_query(self, query, analysis):
        """查询重写"""
        rewritten = []
        
        # 基于意图重写
        intent = analysis.get("detected_intent")
        if intent == "factual":
            # 事实查询可以更明确
            rewritten.append(f"{query}的具体定义是什么？")
            rewritten.append(f"请详细解释{query}")
        
        elif intent == "procedural":
            # 流程查询可以更结构化
            rewritten.append(f"{query}的具体步骤")
            rewritten.append(f"如何实现{query}？详细教程")
        
        # 基于实体重写
        entities = analysis.get("key_entities", [])
        if entities:
            entity_text = " ".join([e["value"] for e in entities if e["type"] == "proper_noun"])
            if entity_text:
                rewritten.append(f"{query} ({entity_text})")
        
        # 添加通用重写
        rewritten.append(query)  # 保留原始查询
        
        return rewritten
    
    def _incorporate_context(self, query, user_context):
        """融入用户上下文"""
        # 简单的上下文融合
        if isinstance(user_context, dict):
            # 如果有历史查询，可以关联
            if "previous_queries" in user_context:
                prev_queries = user_context["previous_queries"][-2:]  # 最近2个
                context_summary = "，".join(prev_queries)
                return f"{query}（相关上下文：{context_summary}）"
        
        return query
```

#### 查询重写策略

```python
class QueryRewriter:
    """查询重写器"""
    
    def __init__(self):
        self.strategies = [
            self._paraphrase_strategy,
            self._expansion_strategy,
            self._simplification_strategy,
            self._specification_strategy
        ]
    
    def rewrite(self, query, n_versions=3):
        """生成多个查询版本"""
        rewritten_queries = [query]  # 包含原始查询
        
        for strategy in self.strategies[:n_versions-1]:
            rewritten = strategy(query)
            if rewritten and rewritten != query:
                rewritten_queries.append(rewritten)
        
        # 确保有足够的不同版本
        if len(rewritten_queries) < n_versions:
            # 添加更多变体
            additional = self._generate_additional_variants(query, n_versions - len(rewritten_queries))
            rewritten_queries.extend(additional)
        
        return list(set(rewritten_queries))[:n_versions]  # 去重并限制数量
    
    def _paraphrase_strategy(self, query):
        """同义改写策略"""
        paraphrases = {
            "怎么": "如何",
            "什么是": "的定义是什么",
            "为什么": "原因是什么",
            "优点": "优势",
            "缺点": "不足"
        }
        
        rewritten = query
        for orig, para in paraphrases.items():
            if orig in rewritten:
                rewritten = rewritten.replace(orig, para)
        
        return rewritten if rewritten != query else None
    
    def _expansion_strategy(self, query):
        """扩展策略"""
        expansion_patterns = [
            (r"(\w+)是什么", r"\1的具体定义和解释是什么"),
            (r"如何(\w+)", r"\1的具体步骤和方法是什么"),
            (r"(\w+)的优缺点", r"\1的优点、缺点和应用场景")
        ]
        
        for pattern, replacement in expansion_patterns:
            if re.search(pattern, query):
                return re.sub(pattern, replacement, query)
        
        return None
    
    def _simplification_strategy(self, query):
        """简化策略"""
        # 移除冗余词
        redundant_words = ["请问", "那个", "这个", "我想知道", "请告诉我"]
        
        simplified = query
        for word in redundant_words:
            simplified = simplified.replace(word, "")
        
        simplified = simplified.strip()
        return simplified if simplified != query else None
    
    def _specification_strategy(self, query):
        """具体化策略"""
        # 添加具体化修饰
        specifications = [
            "的具体实现方法",
            "的详细步骤",
            "的实际案例",
            "的最新发展",
            "的技术细节"
        ]
        
        import random
        if not query.endswith("？") and not query.endswith("?"):
            spec = random.choice(specifications)
            return query + spec
        
        return None
    
    def _generate_additional_variants(self, query, n):
        """生成额外变体"""
        variants = []
        
        # 改变词序
        words = query.split()
        if len(words) > 3:
            for i in range(min(n, 3)):
                shuffled = words.copy()
                random.shuffle(shuffled)
                variant = " ".join(shuffled)
                variants.append(variant)
        
        # 添加前缀
        prefixes = ["详细说明", "请解释", "什么是"]
        for prefix in prefixes[:min(n, len(prefixes))]:
            if not query.startswith(prefix):
                variants.append(f"{prefix}{query}")
        
        return variants[:n]
```

### 3. 多路检索系统

#### 混合检索架构

```python
class MultiRetrieverSystem:
    """多路检索系统"""
    
    def __init__(self, retrievers_config=None):
        # 配置多种检索器
        self.retrievers = self._initialize_retrievers(retrievers_config)
        
        # 检索器权重
        self.retriever_weights = {
            "vector": 0.6,      # 向量检索
            "keyword": 0.3,     # 关键词检索
            "hybrid": 0.8,      # 混合检索
            "semantic": 0.7,    # 语义检索
            "dense": 0.5        # 密集检索
        }
        
        # 结果融合策略
        self.fusion_strategy = "weighted_reciprocal_rank"
    
    def _initialize_retrievers(self, config):
        """初始化检索器"""
        retrievers = {}
        
        # 向量检索器
        retrievers["vector"] = VectorRetriever(
            index_path=config.get("vector_index_path"),
            embedding_model=config.get("embedding_model", "text-embedding-3-small"),
            top_k=config.get("vector_top_k", 10)
        )
        
        # 关键词检索器
        retrievers["keyword"] = KeywordRetriever(
            index_path=config.get("keyword_index_path"),
            algorithm=config.get("keyword_algorithm", "bm25"),
            top_k=config.get("keyword_top_k", 10)
        )
        
        # 混合检索器
        retrievers["hybrid"] = HybridRetriever(
            vector_retriever=retrievers["vector"],
            keyword_retriever=retrievers["keyword"],
            fusion_method=config.get("fusion_method", "rrf")
        )
        
        # 语义检索器（可选）
        if config.get("enable_semantic_retrieval", False):
            retrievers["semantic"] = SemanticRetriever(
                model_path=config.get("semantic_model_path"),
                top_k=config.get("semantic_top_k", 5)
            )
        
        return retrievers
    
    def retrieve(self, query_analysis, limit=20):
        """执行多路检索"""
        all_results = {}
        
        # 并行执行各个检索器
        for retriever_name, retriever in self.retrievers.items():
            try:
                results = retriever.retrieve(
                    query_analysis.get("original_query", ""),
                    limit=limit * 2  # 每个检索器获取更多结果供融合
                )
                
                all_results[retriever_name] = {
                    "results": results,
                    "weight": self.retriever_weights.get(retriever_name, 0.5),
                    "retrieval_time": retriever.last_retrieval_time
                }
                
            except Exception as e:
                print(f"检索器 {retriever_name} 失败: {e}")
                continue
        
        # 结果融合
        fused_results = self._fuse_results(all_results, limit)
        
        return fused_results
    
    def _fuse_results(self, all_results, limit):
        """融合多个检索器的结果"""
        if not all_results:
            return []
        
        # 使用加权 Reciprocal Rank Fusion (wRRF)
        if self.fusion_strategy == "weighted_reciprocal_rank":
            return self._weighted_rrf_fusion(all_results, limit)
        
        # 使用简单加权评分融合
        elif self.fusion_strategy == "weighted_score":
            return self._weighted_score_fusion(all_results, limit)
        
        # 默认使用RRF
        else:
            return self._rrf_fusion(all_results, limit)
    
    def _weighted_rrf_fusion(self, all_results, limit):
        """加权RRF融合"""
        doc_scores = {}
        k = 60  # RRF常数
        
        for retriever_name, retriever_data in all_results.items():
            weight = retriever_data["weight"]
            results = retriever_data["results"]
            
            for rank, doc in enumerate(results, 1):
                doc_id = doc.get("id", hash(doc.get("content", "")))
                
                # RRF公式: score = weight / (k + rank)
                rrf_score = weight / (k + rank)
                
                if doc_id in doc_scores:
                    doc_scores[doc_id]["score"] += rrf_score
                    doc_scores[doc_id]["sources"].append(retriever_name)
                else:
                    doc_scores[doc_id] = {
                        "doc": doc,
                        "score": rrf_score,
                        "sources": [retriever_name]
                    }
        
        # 按分数排序
        sorted_docs = sorted(
            doc_scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )
        
        # 返回文档
        return [item["doc"] for item in sorted_docs[:limit]]
    
    def _weighted_score_fusion(self, all_results, limit):
        """加权评分融合"""
        doc_scores = {}
        
        for retriever_name, retriever_data in all_results.items():
            weight = retriever_data["weight"]
            results = retriever_data["results"]
            
            for doc in results:
                doc_id = doc.get("id", hash(doc.get("content", "")))
                original_score = doc.get("score", 0.5)
                
                # 加权分数
                weighted_score = original_score * weight
                
                if doc_id in doc_scores:
                    doc_scores[doc_id]["score"] = max(
                        doc_scores[doc_id]["score"],
                        weighted_score
                    )
                    doc_scores[doc_id]["sources"].append(retriever_name)
                else:
                    doc_scores[doc_id] = {
                        "doc": doc,
                        "score": weighted_score,
                        "sources": [retriever_name]
                    }
        
        # 按分数排序
        sorted_docs = sorted(
            doc_scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )
        
        return [item["doc"] for item in sorted_docs[:limit]]
    
    def _rrf_fusion(self, all_results, limit):
        """标准RRF融合"""
        doc_scores = {}
        k = 60
        
        for retriever_name, retriever_data in all_results.items():
            results = retriever_data["results"]
            
            for rank, doc in enumerate(results, 1):
                doc_id = doc.get("id", hash(doc.get("content", "")))
                
                # RRF公式: score = 1 / (k + rank)
                rrf_score = 1 / (k + rank)
                
                if doc_id in doc_scores:
                    doc_scores[doc_id]["score"] += rrf_score
                    doc_scores[doc_id]["sources"].append(retriever_name)
                else:
                    doc_scores[doc_id] = {
                        "doc": doc,
                        "score": rrf_score,
                        "sources": [retriever_name]
                    }
        
        # 按分数排序
        sorted_docs = sorted(
            doc_scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )
        
        return [item["doc"] for item in sorted_docs[:limit]]
```

#### 检索器实现示例

```python
class VectorRetriever:
    """向量检索器"""
    
    def __init__(self, index_path, embedding_model="text-embedding-3-small", top_k=10):
        self.index_path = index_path
        self.embedding_model = OpenAIEmbeddings(model=embedding_model)
        self.top_k = top_k
        self.index = self._load_index()
        self.last_retrieval_time = 0
    
    def _load_index(self):
        """加载向量索引"""
        try:
            # 从磁盘加载FAISS索引
            index = FAISS.load_local(
                self.index_path,
                self.embedding_model,
                allow_dangerous_deserialization=True
            )
            return index
        except:
            # 如果加载失败，创建空索引
            print(f"警告: 无法加载索引 {self.index_path}")
            return None
    
    def retrieve(self, query, limit=None):
        """向量检索"""
        if not self.index:
            return []
        
        start_time = time.time()
        
        # 获取查询向量
        query_embedding = self.embedding_model.embed_query(query)
        
        # 执行检索
        if limit is None:
            limit = self.top_k
        
        results = self.index.similarity_search_with_score_by_vector(
            query_embedding,
            k=limit * 2  # 获取更多结果供后续处理
        )
        
        # 格式化结果
        formatted_results = []
        for doc, score in results:
            formatted_results.append({
                "id": hash(doc.page_content),
                "content": doc.page_content,
                "metadata": doc.metadata,
                "score": float(1 - score),  # 转换距离为相似度分数
                "retriever_type": "vector",
                "retrieval_time": time.time() - start_time
            })
        
        self.last_retrieval_time = time.time() - start_time
        
        return formatted_results

class KeywordRetriever:
    """关键词检索器"""
    
    def __init__(self, index_path, algorithm="bm25", top_k=10):
        self.index_path = index_path
        self.algorithm = algorithm
        self.top_k = top_k
        self.index = self._load_index()
        self.last_retrieval_time = 0
    
    def _load_index(self):
        """加载关键词索引"""
        try:
            # 使用whoosh或elasticsearch等
            # 这里简化为内存索引
            return InMemoryKeywordIndex(self.index_path)
        except:
            print(f"警告: 无法加载关键词索引 {self.index_path}")
            return None
    
    def retrieve(self, query, limit=None):
        """关键词检索"""
        if not self.index:
            return []
        
        start_time = time.time()
        
        # 提取关键词
        keywords = self._extract_keywords(query)
        
        # 执行检索
        if limit is None:
            limit = self.top_k
        
        results = self.index.search(keywords, limit=limit * 2)
        
        # 格式化结果
        formatted_results = []
        for doc, score in results:
            formatted_results.append({
                "id": hash(doc["content"]),
                "content": doc["content"],
                "metadata": doc.get("metadata", {}),
                "score": float(score),
                "retriever_type": "keyword",
                "retrieval_time": time.time() - start_time
            })
        
        self.last_retrieval_time = time.time() - start_time
        
        return formatted_results
    
    def _extract_keywords(self, query):
        """提取关键词"""
        # 简单的中文分词
        import jieba
        
        # 去除停用词
        stopwords = ["的", "了", "在", "是", "我", "有", "和", "就", 
                    "不", "人", "都", "一", "一个", "上", "也", "很", 
                    "到", "说", "要", "去", "你", "会", "着", "没有", 
                    "看", "好", "自己", "这"]
        
        words = jieba.lcut(query)
        keywords = [word for word in words if word not in stopwords and len(word) > 1]
        
        return keywords

class HybridRetriever:
    """混合检索器"""
    
    def __init__(self, vector_retriever, keyword_retriever, fusion_method="rrf"):
        self.vector_retriever = vector_retriever
        self.keyword_retriever = keyword_retriever
        self.fusion_method = fusion_method
        self.last_retrieval_time = 0
    
    def retrieve(self, query, limit=None):
        """混合检索"""
        start_time = time.time()
        
        # 并行执行两种检索
        vector_results = self.vector_retriever.retrieve(query, limit=limit)
        keyword_results = self.keyword_retriever.retrieve(query, limit=limit)
        
        # 融合结果
        if self.fusion_method == "rrf":
            fused_results = self._rrf_fusion(vector_results, keyword_results, limit)
        elif self.fusion_method == "weighted":
            fused_results = self._weighted_fusion(vector_results, keyword_results, limit)
        else:
            # 默认合并去重
            fused_results = self._merge_dedup(vector_results, keyword_results, limit)
        
        self.last_retrieval_time = time.time() - start_time
        
        return fused_results
    
    def _rrf_fusion(self, vector_results, keyword_results, limit):
        """RRF融合"""
        k = 60
        doc_scores = {}
        
        # 处理向量结果
        for rank, doc in enumerate(vector_results, 1):
            doc_id = doc["id"]
            rrf_score = 1 / (k + rank)
            
            doc_scores[doc_id] = {
                "doc": doc,
                "score": rrf_score,
                "sources": ["vector"]
            }
        
        # 处理关键词结果
        for rank, doc in enumerate(keyword_results, 1):
            doc_id = doc["id"]
            rrf_score = 1 / (k + rank)
            
            if doc_id in doc_scores:
                doc_scores[doc_id]["score"] += rrf_score
                doc_scores[doc_id]["sources"].append("keyword")
            else:
                doc_scores[doc_id] = {
                    "doc": doc,
                    "score": rrf_score,
                    "sources": ["keyword"]
                }
        
        # 排序并返回
        sorted_docs = sorted(
            doc_scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )
        
        return [item["doc"] for item in sorted_docs[:limit]]
```

---

## 📊 数据处理优化

### 1. 文档预处理优化

#### 智能分块策略

```python
class IntelligentChunker:
    """智能分块器"""
    
    def __init__(self, strategies=None):
        self.strategies = strategies or [
            self._semantic_chunking,
            self._structure_aware_chunking,
            self._adaptive_chunking
        ]
    
    def chunk_document(self, document, content_type=None):
        """智能分块文档"""
        # 分析文档内容
        content = document.page_content
        metadata = document.metadata
        
        # 选择分块策略
        chunking_strategy = self._select_strategy(content, content_type, metadata)
        
        # 执行分块
        chunks = chunking_strategy(content, metadata)
        
        # 后处理
        processed_chunks = self._postprocess_chunks(chunks, metadata)
        
        return processed_chunks
    
    def _select_strategy(self, content, content_type, metadata):
        """选择分块策略"""
        # 基于内容类型选择
        if content_type == "code":
            return self._code_chunking
        elif content_type == "table":
            return self._table_chunking
        elif content_type == "academic":
            return self._academic_chunking
        
        # 基于内容特征选择
        if self._is_technical_document(content):
            return self._semantic_chunking
        elif self._has_clear_structure(content):
            return self._structure_aware_chunking
        else:
            return self._adaptive_chunking
    
    def _semantic_chunking(self, content, metadata):
        """语义分块"""
        from sentence_transformers import SentenceTransformer
        import numpy as np
        
        # 分割成句子
        sentences = self._split_into_sentences(content)
        
        # 计算句子嵌入
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        sentence_embeddings = model.encode(sentences)
        
        # 基于语义相似度聚类
        chunks = []
        current_chunk = []
        current_embedding = None
        
        for i, (sentence, embedding) in enumerate(zip(sentences, sentence_embeddings)):
            if not current_chunk:
                current_chunk.append(sentence)
                current_embedding = embedding
            else:
                # 计算与当前块的相似度
                similarity = self._cosine_similarity(current_embedding, embedding)
                
                if similarity > 0.7:  # 相似度高，加入当前块
                    current_chunk.append(sentence)
                    # 更新当前块的平均嵌入
                    current_embedding = np.mean([current_embedding, embedding], axis=0)
                else:
                    # 开始新块
                    chunks.append(" ".join(current_chunk))
                    current_chunk = [sentence]
                    current_embedding = embedding
        
        # 添加最后一个块
        if current_chunk:
            chunks.append(" ".join(current_chunk))
        
        return chunks
    
    def _structure_aware_chunking(self, content, metadata):
        """结构感知分块"""
        chunks = []
        
        # 检测标题层级
        lines = content.split('\n')
        current_chunk = []
        current_level = 0
        
        for line in lines:
            # 检测标题
            is_title = self._detect_title(line)
            title_level = self._get_title_level(line) if is_title else 0
            
            if is_title and current_chunk:
                # 遇到新标题，保存当前块
                chunks.append("\n".join(current_chunk))
                current_chunk = [line]
                current_level = title_level
            elif title_level > 0 and title_level <= current_level and current_chunk:
                # 遇到同级或更高级标题
                chunks.append("\n".join(current_chunk))
                current_chunk = [line]
                current_level = title_level
            else:
                # 继续当前块
                current_chunk.append(line)
        
        # 添加最后一个块
        if current_chunk:
            chunks.append("\n".join(current_chunk))
        
        return chunks
    
    def _adaptive_chunking(self, content, metadata):
        """自适应分块"""
        # 基于内容长度和复杂度动态调整块大小
        content_length = len(content)
        
        if content_length < 1000:
            # 短内容，不分块或小分块
            chunk_size = min(500, content_length)
        elif content_length < 5000:
            # 中等长度内容
            chunk_size = 1000
        elif content_length < 20000:
            # 长内容
            chunk_size = 1500
        else:
            # 超长内容
            chunk_size = 2000
        
        # 计算重叠
        overlap = max(100, int(chunk_size * 0.2))
        
        # 执行分块
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        splitter = RecursiveCharacterTextSplitter(
            chunk_size=chunk_size,
            chunk_overlap=overlap,
            separators=["\n\n", "\n", "。", "！", "？", ".", "!", "?", "，", ",", " ", ""]
        )
        
        chunks = splitter.split_text(content)
        return chunks
    
    def _postprocess_chunks(self, chunks, metadata):
        """分块后处理"""
        processed = []
        
        for i, chunk in enumerate(chunks):
            # 清理空白字符
            cleaned = self._clean_text(chunk)
            
            if len(cleaned) < 50:  # 过滤太短的块
                continue
            
            # 添加元数据
            chunk_metadata = metadata.copy()
            chunk_metadata.update({
                "chunk_id": f"{hash(chunk)}_{i}",
                "chunk_index": i,
                "chunk_size": len(cleaned),
                "total_chunks": len(chunks)
            })
            
            processed.append({
                "content": cleaned,
                "metadata": chunk_metadata
            })
        
        return processed
    
    def _clean_text(self, text):
        """清理文本"""
        import re
        
        # 移除多余空白
        text = re.sub(r'\s+', ' ', text)
        
        # 移除特殊字符（保留中文、英文、数字和常用标点）
        text = re.sub(r'[^\w\s\u4e00-\u9fff，。！？；："\'、（）《》【】]', ' ', text)
        
        return text.strip()
```

#### 元数据增强

```python
class MetadataEnhancer:
    """元数据增强器"""
    
    def enhance(self, documents):
        """增强文档元数据"""
        enhanced_docs = []
        
        for doc in documents:
            content = doc.page_content
            metadata = doc.metadata.copy()
            
            # 提取内容特征
            features = self._extract_content_features(content)
            metadata.update(features)
            
            # 计算质量分数
            quality_score = self._calculate_quality_score(content, features)
            metadata["quality_score"] = quality_score
            
            # 提取关键信息
            key_info = self._extract_key_information(content)
            metadata.update(key_info)
            
            # 创建增强的文档
            enhanced_doc = Document(
                page_content=content,
                metadata=metadata
            )
            enhanced_docs.append(enhanced_doc)
        
        return enhanced_docs
    
    def _extract_content_features(self, content):
        """提取内容特征"""
        features = {}
        
        # 文本统计
        features["char_count"] = len(content)
        features["word_count"] = len(content.split())
        
        # 语言特征
        features["language"] = self._detect_language(content)
        
        # 内容类型
        features["content_type"] = self._classify_content_type(content)
        
        # 可读性评分
        features["readability_score"] = self._calculate_readability(content)
        
        # 信息密度
        features["information_density"] = self._calculate_information_density(content)
        
        return features
    
    def _calculate_quality_score(self, content, features):
        """计算质量分数"""
        score = 0.5  # 基础分数
        
        # 基于长度
        char_count = features.get("char_count", 0)
        if 500 <= char_count <= 2000:
            score += 0.2
        elif char_count < 100:
            score -= 0.3
        elif char_count > 5000:
            score -= 0.1
        
        # 基于可读性
        readability = features.get("readability_score", 0.5)
        score += (readability - 0.5) * 0.3
        
        # 基于信息密度
        info_density = features.get("information_density", 0.5)
        score += (info_density - 0.5) * 0.2
        
        # 基于语言检测
        if features.get("language") == "zh":
            score += 0.1
        
        # 确保在0-1范围内
        return max(0.0, min(1.0, score))
    
    def _extract_key_information(self, content):
        """提取关键信息"""
        key_info = {}
        
        # 提取日期
        dates = self._extract_dates(content)
        if dates:
            key_info["extracted_dates"] = dates
        
        # 提取数字
        numbers = self._extract_numbers(content)
        if numbers:
            key_info["extracted_numbers"] = numbers
        
        # 提取实体（简化版）
        entities = self._extract_entities(content)
        if entities:
            key_info["extracted_entities"] = entities
        
        # 提取关键词
        keywords = self._extract_keywords(content)
        if keywords:
            key_info["keywords"] = keywords
        
        return key_info
    
    def _detect_language(self, text):
        """检测语言"""
        # 简单的中英文检测
        import re
        
        chinese_chars = len(re.findall(r'[\u4e00-\u9fff]', text))
        english_chars = len(re.findall(r'[a-zA-Z]', text))
        
        if chinese_chars > english_chars:
            return "zh"
        elif english_chars > chinese_chars:
            return "en"
        else:
            return "mixed"
    
    def _classify_content_type(self, text):
        """分类内容类型"""
        text_lower = text.lower()
        
        if any(word in text_lower for word in ["代码", "function", "def ", "class ", "import"]):
            return "code"
        elif any(word in text_lower for word in ["表格", "表", "table", "row", "column"]):
            return "table"
        elif any(word in text_lower for word in ["摘要", "总结", "结论", "abstract", "summary"]):
            return "summary"
        elif any(word in text_lower for word in ["步骤", "流程", "方法", "step", "procedure"]):
            return "procedure"
        else:
            return "general"
```

### 2. 向量化优化

#### 嵌入模型选择

```python
class EmbeddingOptimizer:
    """嵌入优化器"""
    
    def __init__(self):
        self.models = {
            "openai": {
                "name": "text-embedding-3-small",
                "dimension": 1536,
                "cost_per_token": 0.02 / 1_000_000,
                "performance": 0.9
            },
            "bge": {
                "name": "BAAI/bge-small-zh-v1.5",
                "dimension": 512,
                "cost_per_token": 0,  # 本地模型
                "performance": 0.85
            },
            "multilingual": {
                "name": "paraphrase-multilingual-MiniLM-L12-v2",
                "dimension": 384,
                "cost_per_token": 0,
                "performance": 0.8
            }
        }
    
    def select_model(self, requirements):
        """选择嵌入模型"""
        candidates = []
        
        for model_id, model_info in self.models.items():
            score = self._calculate_model_score(model_info, requirements)
            candidates.append({
                "model_id": model_id,
                "model_info": model_info,
                "score": score
            })
        
        # 按分数排序
        candidates.sort(key=lambda x: x["score"], reverse=True)
        
        return candidates[0] if candidates else None
    
    def _calculate_model_score(self, model_info, requirements):
        """计算模型分数"""
        score = 0
        
        # 成本考虑
        if requirements.get("budget_constrained", False):
            if model_info["cost_per_token"] == 0:
                score += 3
            else:
                score -= model_info["cost_per_token"] * 1000000
        
        # 性能要求
        performance_needed = requirements.get("performance_threshold", 0.8)
        if model_info["performance"] >= performance_needed:
            score += 2
        
        # 语言支持
        language = requirements.get("language", "zh")
        if language == "zh" and "bge" in model_info["name"]:
            score += 2
        
        # 维度限制
        max_dimension = requirements.get("max_dimension", 2048)
        if model_info["dimension"] <= max_dimension:
            score += 1
        
        # 延迟要求
        if requirements.get("low_latency", False):
            # 假设本地模型延迟更低
            if model_info["cost_per_token"] == 0:
                score += 2
        
        return score
    
    def optimize_embedding_usage(self, documents, selected_model):
        """优化嵌入使用"""
        optimized = []
        
        for doc in documents:
            content = doc.page_content
            metadata = doc.metadata
            
            # 检查是否需要重新嵌入
            needs_embedding = self._needs_embedding(content, metadata, selected_model)
            
            if needs_embedding:
                # 执行嵌入
                embedding = self._embed_content(content, selected_model)
                
                # 更新元数据
                metadata["embedding_model"] = selected_model["model_id"]
                metadata["embedding_version"] = "1.0"
                metadata["embedded_at"] = datetime.now().isoformat()
                
                # 存储嵌入（实际应用中可能存储在向量数据库）
                metadata["has_embedding"] = True
            
            optimized.append(Document(
                page_content=content,
                metadata=metadata
            ))
        
        return optimized
    
    def _needs_embedding(self, content, metadata, selected_model):
        """检查是否需要嵌入"""
        # 检查是否已有嵌入
        if metadata.get("has_embedding", False):
            # 检查嵌入模型是否匹配
            if metadata.get("embedding_model") == selected_model["model_id"]:
                # 检查嵌入版本
                if metadata.get("embedding_version") == "1.0":
                    return False
        
        return True
```

#### 向量量化

```python
class VectorQuantizer:
    """向量量化器"""
    
    def __init__(self, quantization_method="pq"):
        self.method = quantization_method
        
    def quantize(self, vectors, **kwargs):
        """量化向量"""
        if self.method == "pq":
            return self._product_quantization(vectors, **kwargs)
        elif self.method == "sq":
            return self._scalar_quantization(vectors, **kwargs)
        elif self.method == "hnsw":
            return self._hnsw_quantization(vectors, **kwargs)
        else:
            raise ValueError(f"未知的量化方法: {self.method}")
    
    def _product_quantization(self, vectors, m=8, n_bits=8):
        """产品量化"""
        import numpy as np
        
        n_vectors, d = vectors.shape
        
        # 分割向量为m个子向量
        subvector_dim = d // m
        
        # 为每个子空间创建码本
        codebooks = []
        codes = []
        
        for i in range(m):
            start_idx = i * subvector_dim
            end_idx = (i + 1) * subvector_dim if i < m - 1 else d
            
            subvectors = vectors[:, start_idx:end_idx]
            
            # 使用k-means创建码本
            from sklearn.cluster import KMeans
            n_clusters = 2 ** n_bits
            kmeans = KMeans(n_clusters=n_clusters, random_state=42)
            kmeans.fit(subvectors)
            
            codebook = kmeans.cluster_centers_
            codebooks.append(codebook)
            
            # 为每个向量分配码字
            sub_codes = kmeans.predict(subvectors)
            codes.append(sub_codes)
        
        # 转换为numpy数组
        codes = np.stack(codes, axis=1)  # 形状: (n_vectors, m)
        
        return {
            "codebooks": codebooks,
            "codes": codes,
            "method": "pq",
            "compression_ratio": self._calculate_compression_ratio(d, m, n_bits)
        }
    
    def _scalar_quantization(self, vectors, n_bits=8):
        """标量量化"""
        import numpy as np
        
        # 计算每个维度的最小值和最大值
        min_vals = np.min(vectors, axis=0)
        max_vals = np.max(vectors, axis=0)
        
        # 量化范围
        quant_range = 2 ** n_bits - 1
        
        # 量化向量
        quantized = np.round((vectors - min_vals) / (max_vals - min_vals) * quant_range)
        quantized = quantized.astype(np.uint8 if n_bits <= 8 else np.uint16)
        
        return {
            "quantized_vectors": quantized,
            "min_vals": min_vals,
            "max_vals": max_vals,
            "n_bits": n_bits,
            "method": "sq",
            "compression_ratio": self._calculate_sq_compression_ratio(vectors.dtype, n_bits)
        }
    
    def _hnsw_quantization(self, vectors, M=16, ef_construction=200):
        """HNSW图量化"""
        import hnswlib
        
        n_vectors, d = vectors.shape
        
        # 创建HNSW索引
        index = hnswlib.Index(space='cosine', dim=d)
        index.init_index(max_elements=n_vectors, ef_construction=ef_construction, M=M)
        index.add_items(vectors)
        
        return {
            "index": index,
            "M": M,
            "ef_construction": ef_construction,
            "method": "hnsw",
            "compression_ratio": 0.3  # HNSW大约压缩到原始大小的30%
        }
    
    def _calculate_compression_ratio(self, original_dim, m, n_bits):
        """计算压缩比"""
        # 原始大小: float32 * d
        original_size = original_dim * 4  # 字节
        
        # 量化后大小: m * n_bits (位) / 8 (转换为字节)
        quantized_size = m * n_bits / 8
        
        # 加上码本大小（近似）
        codebook_size = m * (2 ** n_bits) * (original_dim // m) * 4
        
        # 每个向量的平均大小
        avg_size_per_vector = quantized_size + codebook_size / 1000  # 假设有1000个向量
        
        return original_size / avg_size_per_vector
    
    def _calculate_sq_compression_ratio(self, original_dtype, n_bits):
        """计算标量量化的压缩比"""
        if original_dtype == np.float32:
            original_bits = 32
        elif original_dtype == np.float16:
            original_bits = 16
        else:
            original_bits = 32  # 默认
        
        return original_bits / n_bits
```

### 3. 质量控制和过滤

```python
class QualityFilter:
    """质量过滤器"""
    
    def __init__(self, thresholds=None):
        self.thresholds = thresholds or {
            "min_length": 50,
            "max_length": 10000,
            "min_quality_score": 0.3,
            "max_duplicate_similarity": 0.95
        }
        
    def filter_documents(self, documents):
        """过滤文档"""
        filtered = []
        filtered_out = []
        
        for doc in documents:
            content = doc.page_content
            metadata = doc.metadata
            
            # 检查各项指标
            checks = self._perform_quality_checks(content, metadata)
            
            if all(checks.values()):
                filtered.append(doc)
            else:
                # 记录过滤原因
                reasons = [key for key, passed in checks.items() if not passed]
                filtered_out.append({
                    "doc": doc,
                    "reasons": reasons
                })
        
        # 去重
        deduplicated = self._deduplicate(filtered)
        
        return {
            "filtered_documents": deduplicated,
            "filtered_out": filtered_out,
            "stats": {
                "original_count": len(documents),
                "filtered_count": len(deduplicated),
                "removed_count": len(documents) - len(deduplicated)
            }
        }
    
    def _perform_quality_checks(self, content, metadata):
        """执行质量检查"""
        checks = {}
        
        # 长度检查
        content_length = len(content)
        checks["length_ok"] = (
            content_length >= self.thresholds["min_length"] and
            content_length <= self.thresholds["max_length"]
        )
        
        # 质量分数检查
        quality_score = metadata.get("quality_score", 0.5)
        checks["quality_ok"] = quality_score >= self.thresholds["min_quality_score"]
        
        # 语言检查（如果元数据中有）
        if "language" in metadata:
            checks["language_ok"] = metadata["language"] in ["zh", "en", "mixed"]
        
        # 格式检查（简单版）
        checks["format_ok"] = not self._has_bad_formatting(content)
        
        # 内容检查
        checks["content_ok"] = not self._is_noise_content(content)
        
        return checks
    
    def _has_bad_formatting(self, content):
        """检查是否有不良格式"""
        # 检查是否有过多特殊字符
        import re
        
        # 计算特殊字符比例
        special_chars = re.findall(r'[^\w\s\u4e00-\u9fff，。！？；："\'、（）《》【】]', content)
        special_ratio = len(special_chars) / max(len(content), 1)
        
        return special_ratio > 0.3
    
    def _is_noise_content(self, content):
        """检查是否是噪声内容"""
        # 检查是否主要是数字或符号
        import re
        
        # 数字比例
        digits = re.findall(r'\d', content)
        digit_ratio = len(digits) / max(len(content), 1)
        
        # 重复内容检测
        lines = content.split('\n')
        if len(lines) > 3:
            # 检查前几行是否相似
            sample = lines[:min(3, len(lines))]
            from difflib import SequenceMatcher
            similarities = []
            
            for i in range(len(sample)):
                for j in range(i+1, len(sample)):
                    sim = SequenceMatcher(None, sample[i], sample[j]).ratio()
                    similarities.append(sim)
            
            if similarities:
                avg_similarity = sum(similarities) / len(similarities)
                if avg_similarity > 0.8:  # 高度相似
                    return True
        
        return digit_ratio > 0.5
    
    def _deduplicate(self, documents):
        """去重"""
        if not documents:
            return []
        
        # 使用内容哈希去重
        seen_hashes = set()
        deduplicated = []
        
        for doc in documents:
            content_hash = hash(doc.page_content)
            
            if content_hash not in seen_hashes:
                seen_hashes.add(content_hash)
                deduplicated.append(doc)
        
        return deduplicated
```

---

## 📝 实践建议

### 1. RAG优化实施路线图

| 阶段 | 优化重点 | 预期效果 | 优先级 |
|------|---------|---------|--------|
| **第一阶段** | 查询分析和重写 | 检索相关性提升20-30% | 高 |
| **第二阶段** | 多路检索融合 | 召回率提升15-25% | 高 |
| **第三阶段** | 上下文压缩 | LLM token使用减少30-50% | 中 |
| **第四阶段** | 缓存策略优化 | 响应时间减少40-60% | 中 |
| **第五阶段** | 向量量化 | 存储成本减少50-70% | 低 |

### 2. 性能监控指标

```python
class RAGPerformanceMonitor:
    """RAG性能监控器"""
    
    def __init__(self):
        self.metrics = {
            "retrieval_latency": [],
            "llm_latency": [],
            "total_latency": [],
            "retrieval_precision": [],
            "answer_accuracy": [],
            "cache_hit_rate": []
        }
        
    def record_query(self, query_data):
        """记录查询性能"""
        # 记录延迟指标
        self.metrics["retrieval_latency"].append(query_data.get("retrieval_time", 0))
        self.metrics["llm_latency"].append(query_data.get("llm_time", 0))
        self.metrics["total_latency"].append(query_data.get("total_time", 0))
        
        # 记录质量指标
        if "retrieval_precision" in query_data:
            self.metrics["retrieval_precision"].append(query_data["retrieval_precision"])
        
        if "answer_accuracy" in query_data:
            self.metrics["answer_accuracy"].append(query_data["answer_accuracy"])
        
        # 记录缓存指标
        if "cache_hit" in query_data:
            self.metrics["cache_hit_rate"].append(1 if query_data["cache_hit"] else 0)
    
    def get_summary(self):
        """获取性能摘要"""
        summary = {}
        
        for metric_name, values in self.metrics.items():
            if values:
                summary[metric_name] = {
                    "count": len(values),
                    "mean": sum(values) / len(values),
                    "min": min(values),
                    "max": max(values),
                    "p95": self._percentile(values, 95)
                }
        
        return summary
    
    def _percentile(self, values, percentile):
        """计算百分位数"""
        if not values:
            return 0
        
        sorted_values = sorted(values)
        index = (len(sorted_values) - 1) * percentile / 100
        lower = int(index)
        upper = lower + 1
        
        if upper >= len(sorted_values):
            return sorted_values[lower]
        
        # 线性插值
        weight = index - lower
        return sorted_values[lower] * (1 - weight) + sorted_values[upper] * weight
```

### 3. 持续优化循环

```
数据收集 → 问题识别 → 策略设计 → 实验实施 → 效果评估
    ↑                                       ↓
    └───────────────────────────────────────┘
```

---

## 🚀 下一步

完成今天的课程后，您应该能够：

1. 识别和分析RAG系统在商业化中的痛点
2. 理解Advanced RAG的核心原理和架构
3. 掌握数据处理阶段的优化策略
4. 实施查询分析、多路检索等关键技术
5. 设计RAG系统的性能监控和优化循环

**下一课**：RAG优化-02 - 检索优化

下一课: [[RAG优化-02-检索优化.md]]
