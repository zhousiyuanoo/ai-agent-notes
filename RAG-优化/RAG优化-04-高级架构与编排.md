---
tags:
  - RAG
  - 优化
  - 进阶
---

# RAG优化-04: 高级架构与编排

## 📖 课程概述

本课程深入探讨高级RAG架构设计模式和RAG编排技术。课程涵盖模块化RAG架构、分层检索、图增强RAG、自适应RAG以及复杂RAG工作流的编排与管理，帮助构建可扩展、可维护的高性能RAG系统。

---

## 🏗️ 高级RAG架构

### 1. 模块化RAG架构

#### 为什么需要模块化？

传统单体RAG架构存在以下问题：
1. **紧耦合**：检索、重排序、生成等组件高度耦合
2. **难扩展**：添加新功能或替换组件困难
3. **难测试**：难以进行单元测试和集成测试
4. **难维护**：一处修改可能影响整个系统

#### 模块化RAG设计原则

```python
class RAGModuleInterface:
    """RAG模块接口定义"""
    
    @abc.abstractmethod
    def process(self, input_data, context=None):
        """处理输入数据"""
        pass
    
    @abc.abstractmethod
    def validate(self, input_data):
        """验证输入数据"""
        pass
    
    @abc.abstractmethod
    def get_metadata(self):
        """获取模块元数据"""
        pass


class ModularRAGSystem:
    """模块化RAG系统"""
    
    def __init__(self, pipeline_config=None):
        self.modules = {}
        self.pipeline = self._initialize_pipeline(pipeline_config)
        self.registry = ModuleRegistry()
        
    def _initialize_pipeline(self, config):
        """初始化处理流水线"""
        default_pipeline = [
            "query_analyzer",
            "query_rewriter",
            "retriever",
            "reranker",
            "context_enhancer",
            "response_generator",
            "response_validator"
        ]
        
        return config.get("pipeline", default_pipeline)
    
    def register_module(self, module_name, module_instance, position=None):
        """注册模块"""
        # 验证模块接口
        if not self._validate_module_interface(module_instance):
            raise ValueError(f"模块 {module_name} 不符合接口规范")
        
        self.modules[module_name] = module_instance
        
        # 如果指定位置，插入到流水线
        if position is not None:
            if 0 <= position < len(self.pipeline):
                self.pipeline.insert(position, module_name)
            else:
                self.pipeline.append(module_name)
        
        print(f"模块 {module_name} 注册成功")
    
    def _validate_module_interface(self, module):
        """验证模块接口"""
        required_methods = ['process', 'validate', 'get_metadata']
        
        for method in required_methods:
            if not hasattr(module, method) or not callable(getattr(module, method)):
                return False
        
        return True
    
    def process_query(self, query, user_context=None, options=None):
        """处理查询（通过流水线）"""
        options = options or {}
        
        # 初始上下文
        context = {
            "query": query,
            "user_context": user_context,
            "options": options,
            "pipeline_state": {},
            "timestamps": {},
            "errors": []
        }
        
        # 执行流水线
        for module_name in self.pipeline:
            if module_name not in self.modules:
                print(f"警告: 模块 {module_name} 未注册，跳过")
                continue
            
            module = self.modules[module_name]
            
            try:
                # 记录开始时间
                start_time = time.time()
                
                # 验证输入
                if not module.validate(context):
                    context["errors"].append(f"模块 {module_name} 输入验证失败")
                    continue
                
                # 执行模块处理
                result = module.process(context)
                
                # 更新上下文
                context.update(result)
                context["pipeline_state"][module_name] = "completed"
                
                # 记录执行时间
                execution_time = time.time() - start_time
                context["timestamps"][module_name] = execution_time
                
                print(f"模块 {module_name} 执行完成，耗时: {execution_time:.3f}s")
                
            except Exception as e:
                error_msg = f"模块 {module_name} 执行失败: {str(e)}"
                context["errors"].append(error_msg)
                print(error_msg)
                
                # 根据错误处理策略决定是否继续
                error_strategy = options.get("error_strategy", "continue")
                if error_strategy == "stop":
                    break
        
        # 返回最终结果
        return {
            "response": context.get("response", "系统处理失败"),
            "context": context,
            "success": len(context["errors"]) == 0,
            "errors": context["errors"],
            "performance": {
                "total_time": sum(context["timestamps"].values()),
                "module_times": context["timestamps"]
            }
        }
```

#### 核心模块实现示例

```python
class QueryAnalyzer(RAGModuleInterface):
    """查询分析模块"""
    
    def __init__(self, analysis_depth="standard"):
        self.analysis_depth = analysis_depth
        self.nlp_model = self._load_nlp_model()
        
    def _load_nlp_model(self):
        """加载NLP模型"""
        # 这里可以使用spaCy、HanLP等
        try:
            import jieba
            import jieba.analyse
            return {"jieba": jieba}
        except ImportError:
            return None
    
    def process(self, input_data, context=None):
        """处理查询分析"""
        query = input_data.get("query", "")
        
        analysis = {
            "query_analysis": self._analyze_query(query),
            "query_type": self._classify_query_type(query),
            "query_complexity": self._calculate_complexity(query),
            "extracted_entities": self._extract_entities(query),
            "recommended_strategies": []
        }
        
        # 基于分析推荐策略
        strategies = self._recommend_strategies(analysis)
        analysis["recommended_strategies"] = strategies
        
        return {"query_analysis": analysis}
    
    def validate(self, input_data):
        """验证输入"""
        return "query" in input_data and isinstance(input_data["query"], str)
    
    def get_metadata(self):
        """获取元数据"""
        return {
            "name": "QueryAnalyzer",
            "version": "1.0.0",
            "description": "查询分析和分类模块",
            "supported_languages": ["zh", "en"],
            "analysis_depth": self.analysis_depth
        }
    
    def _analyze_query(self, query):
        """分析查询"""
        analysis = {}
        
        # 基础分析
        analysis["length"] = len(query)
        analysis["word_count"] = len(query.split())
        
        # 语言检测
        analysis["language"] = self._detect_language(query)
        
        # 意图分析
        analysis["intent"] = self._detect_intent(query)
        
        return analysis
    
    def _classify_query_type(self, query):
        """分类查询类型"""
        query_lower = query.lower()
        
        type_patterns = {
            "factual": ["是什么", "什么是", "定义", "解释", "meaning"],
            "procedural": ["如何", "怎么", "步骤", "方法", "教程", "how to"],
            "comparative": ["比较", "区别", "优劣", "vs", "对比", "difference"],
            "analytical": ["分析", "为什么", "原因", "影响", "评价", "why"],
            "creative": ["生成", "创作", "写一篇", "create", "generate"]
        }
        
        for qtype, patterns in type_patterns.items():
            for pattern in patterns:
                if pattern in query_lower:
                    return qtype
        
        return "general"
    
    def _calculate_complexity(self, query):
        """计算查询复杂度"""
        complexity = 0.0
        
        # 长度因子
        if len(query) > 50:
            complexity += 0.3
        elif len(query) > 20:
            complexity += 0.2
        else:
            complexity += 0.1
        
        # 实体数量
        entities = self._extract_entities(query)
        complexity += min(0.3, len(entities) * 0.1)
        
        # 疑问词
        question_words = ["如何", "为什么", "怎么", "哪些", "什么时候", "how", "why", "what"]
        if any(word in query for word in question_words):
            complexity += 0.2
        
        return min(complexity, 1.0)
    
    def _extract_entities(self, query):
        """提取实体"""
        # 简化实现
        entities = []
        
        # 使用规则提取
        import re
        
        # 提取可能的人名、地名、组织名等
        patterns = {
            "person": r"([\u4e00-\u9fa5]{2,4})先生|女士|老师|教授|博士",
            "location": r"([\u4e00-\u9fa5]{2,6})(市|省|区|县|街道)",
            "organization": r"([\u4e00-\u9fa5]{2,10})(公司|集团|大学|学院|医院)",
            "product": r"([\u4e00-\u9fa5]{2,10})(手机|电脑|电视|汽车)"
        }
        
        for entity_type, pattern in patterns.items():
            matches = re.findall(pattern, query)
            for match in matches:
                if isinstance(match, tuple):
                    entity = match[0]
                else:
                    entity = match
                
                entities.append({
                    "text": entity,
                    "type": entity_type
                })
        
        return entities
    
    def _detect_language(self, query):
        """检测语言"""
        # 简单实现
        import re
        
        # 检查中文字符
        if re.search(r'[\u4e00-\u9fa5]', query):
            return "zh"
        
        # 检查英文字母
        if re.search(r'[a-zA-Z]', query):
            return "en"
        
        return "unknown"
    
    def _detect_intent(self, query):
        """检测意图"""
        intent_keywords = {
            "informational": ["是什么", "什么是", "解释", "定义", "介绍"],
            "navigational": ["网站", "页面", "链接", "地址", "访问"],
            "transactional": ["购买", "下载", "注册", "登录", "预订"],
            "clarification": ["什么意思", "如何理解", "能否说明"],
            "comparison": ["哪个好", "比较", "对比", "区别"]
        }
        
        query_lower = query.lower()
        
        for intent, keywords in intent_keywords.items():
            for keyword in keywords:
                if keyword in query_lower:
                    return intent
        
        return "general"
    
    def _recommend_strategies(self, analysis):
        """推荐处理策略"""
        strategies = []
        
        query_type = analysis.get("query_type", "general")
        complexity = analysis.get("query_complexity", 0.5)
        
        # 基于查询类型推荐
        if query_type == "factual":
            strategies.append({
                "name": "precision_retrieval",
                "description": "使用精确检索，优先权威来源",
                "parameters": {"top_k": 10, "rerank": True}
            })
        
        elif query_type == "procedural":
            strategies.append({
                "name": "stepwise_retrieval",
                "description": "分步检索，获取详细步骤",
                "parameters": {"chunk_size": "small", "sequential": True}
            })
        
        elif query_type == "comparative":
            strategies.append({
                "name": "multi_aspect_retrieval",
                "description": "多角度检索，对比不同方面",
                "parameters": {"aspects": ["advantages", "disadvantages", "features"]}
            })
        
        # 基于复杂度推荐
        if complexity > 0.7:
            strategies.append({
                "name": "query_decomposition",
                "description": "分解复杂查询为简单子查询",
                "parameters": {"decompose": True}
            })
        
        return strategies


class HybridRetriever(RAGModuleInterface):
    """混合检索模块"""
    
    def __init__(self, vector_retriever, keyword_retriever, fusion_method="weighted_rrf"):
        self.vector_retriever = vector_retriever
        self.keyword_retriever = keyword_retriever
        self.fusion_method = fusion_method
        
    def process(self, input_data, context=None):
        """执行混合检索"""
        query = input_data.get("query", "")
        query_analysis = input_data.get("query_analysis", {})
        
        # 获取推荐策略
        strategies = query_analysis.get("recommended_strategies", [])
        
        # 调整检索参数
        retrieval_params = self._adjust_parameters(query_analysis, strategies)
        
        # 并行执行检索
        vector_results = self.vector_retriever.retrieve(
            query, 
            **retrieval_params.get("vector", {})
        )
        
        keyword_results = self.keyword_retriever.retrieve(
            query,
            **retrieval_params.get("keyword", {})
        )
        
        # 融合结果
        fused_results = self._fuse_results(
            vector_results, 
            keyword_results, 
            query_analysis
        )
        
        return {
            "retrieved_documents": fused_results,
            "retrieval_stats": {
                "vector_count": len(vector_results),
                "keyword_count": len(keyword_results),
                "fused_count": len(fused_results)
            }
        }
    
    def validate(self, input_data):
        """验证输入"""
        return "query" in input_data
    
    def get_metadata(self):
        """获取元数据"""
        return {
            "name": "HybridRetriever",
            "version": "1.0.0",
            "description": "混合向量和关键词检索模块",
            "fusion_method": self.fusion_method,
            "components": [
                self.vector_retriever.get_metadata() if hasattr(self.vector_retriever, 'get_metadata') else "VectorRetriever",
                self.keyword_retriever.get_metadata() if hasattr(self.keyword_retriever, 'get_metadata') else "KeywordRetriever"
            ]
        }
    
    def _adjust_parameters(self, query_analysis, strategies):
        """调整检索参数"""
        default_params = {
            "vector": {"top_k": 20, "score_threshold": 0.5},
            "keyword": {"top_k": 20, "match_threshold": 0.3}
        }
        
        # 基于查询类型调整
        query_type = query_analysis.get("query_type", "general")
        
        if query_type == "factual":
            default_params["vector"]["score_threshold"] = 0.7
            default_params["keyword"]["match_threshold"] = 0.5
        
        elif query_type == "procedural":
            default_params["vector"]["top_k"] = 30
            default_params["keyword"]["top_k"] = 30
        
        # 基于推荐策略调整
        for strategy in strategies:
            if strategy["name"] == "precision_retrieval":
                default_params["vector"]["score_threshold"] = 0.8
                default_params["keyword"]["match_threshold"] = 0.6
            
            elif strategy["name"] == "broad_retrieval":
                default_params["vector"]["top_k"] = 50
                default_params["keyword"]["top_k"] = 50
        
        return default_params
    
    def _fuse_results(self, vector_results, keyword_results, query_analysis):
        """融合检索结果"""
        if self.fusion_method == "weighted_rrf":
            return self._weighted_rrf_fusion(vector_results, keyword_results, query_analysis)
        elif self.fusion_method == "interleaved":
            return self._interleaved_fusion(vector_results, keyword_results)
        else:
            return self._simple_union_fusion(vector_results, keyword_results)
    
    def _weighted_rrf_fusion(self, vector_results, keyword_results, query_analysis):
        """加权RRF融合"""
        k = 60
        doc_scores = {}
        
        # 基于查询类型调整权重
        query_type = query_analysis.get("query_type", "general")
        
        if query_type == "factual":
            vector_weight, keyword_weight = 0.7, 0.3
        elif query_type == "procedural":
            vector_weight, keyword_weight = 0.4, 0.6
        else:
            vector_weight, keyword_weight = 0.6, 0.4
        
        # 处理向量结果
        for rank, doc in enumerate(vector_results, 1):
            doc_id = self._get_doc_id(doc)
            rrf_score = vector_weight / (k + rank)
            
            doc_scores[doc_id] = {
                "doc": doc,
                "score": rrf_score,
                "sources": ["vector"],
                "original_rank": rank
            }
        
        # 处理关键词结果
        for rank, doc in enumerate(keyword_results, 1):
            doc_id = self._get_doc_id(doc)
            rrf_score = keyword_weight / (k + rank)
            
            if doc_id in doc_scores:
                doc_scores[doc_id]["score"] += rrf_score
                doc_scores[doc_id]["sources"].append("keyword")
            else:
                doc_scores[doc_id] = {
                    "doc": doc,
                    "score": rrf_score,
                    "sources": ["keyword"],
                    "original_rank": rank
                }
        
        # 排序并返回
        sorted_items = sorted(
            doc_scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )
        
        return [item["doc"] for item in sorted_items]
    
    def _get_doc_id(self, doc):
        """获取文档ID"""
        if isinstance(doc, dict) and "id" in doc:
            return doc["id"]
        elif hasattr(doc, 'id'):
            return doc.id
        else:
            return hash(str(doc))
```

### 2. 分层检索架构

#### 分层检索原理

分层检索通过多级索引和检索策略，实现精度和效率的平衡：

```
第一层：快速粗粒度检索（如关键词、简单向量）
    ↓
第二层：精确细粒度检索（如交叉编码器、复杂向量）
    ↓  
第三层：领域专家检索（如专用模型、图检索）
    ↓
第四层：综合排序与融合
```

#### 分层检索实现

```python
class HierarchicalRetriever(RAGModuleInterface):
    """分层检索器"""
    
    def __init__(self, layer_configs=None):
        self.layers = self._initialize_layers(layer_configs)
        self.routing_policy = "adaptive"
        self.cache = {}
        
    def _initialize_layers(self, configs):
        """初始化检索层"""
        default_layers = [
            {
                "name": "layer1_fast_keyword",
                "type": "keyword",
                "retriever": SimpleKeywordRetriever(),
                "priority": 1,
                "timeout_ms": 100,
                "target_recall": 0.7
            },
            {
                "name": "layer2_vector_semantic",
                "type": "vector",
                "retriever": VectorRetriever(),
                "priority": 2,
                "timeout_ms": 200,
                "target_recall": 0.9
            },
            {
                "name": "layer3_cross_encoder",
                "type": "cross_encoder",
                "retriever": CrossEncoderRetriever(),
                "priority": 3,
                "timeout_ms": 300,
                "target_recall": 0.95
            },
            {
                "name": "layer4_specialized",
                "type": "specialized",
                "retriever": SpecializedRetriever(),
                "priority": 4,
                "timeout_ms": 500,
                "target_recall": 0.98
            }
        ]
        
        return configs or default_layers
    
    def process(self, input_data, context=None):
        """执行分层检索"""
        query = input_data.get("query", "")
        query_analysis = input_data.get("query_analysis", {})
        
        # 检查缓存
        cache_key = f"{query}_{hash(str(query_analysis))}"
        if cache_key in self.cache:
            print("从缓存获取分层检索结果")
            return self.cache[cache_key]
        
        # 路由决策：决定使用哪些层
        routing_decision = self._route_query(query, query_analysis)
        
        # 执行分层检索
        all_results = []
        layer_results = {}
        
        for layer_info in self.layers:
            layer_name = layer_info["name"]
            
            # 检查是否应该跳过该层
            if not self._should_use_layer(layer_name, routing_decision, query_analysis):
                continue
            
            print(f"执行 {layer_name} 检索...")
            
            try:
                # 执行检索（带超时）
                start_time = time.time()
                
                layer_retriever = layer_info["retriever"]
                layer_results[layer_name] = layer_retriever.retrieve(
                    query, 
                    query_analysis=query_analysis,
                    max_results=routing_decision.get("max_results_per_layer", 20)
                )
                
                execution_time = (time.time() - start_time) * 1000  # 转换为毫秒
                
                # 检查是否超时
                timeout_ms = layer_info.get("timeout_ms", 1000)
                if execution_time > timeout_ms:
                    print(f"警告: {layer_name} 检索超时 ({execution_time:.0f}ms > {timeout_ms}ms)")
                
                # 合并结果
                all_results.extend(layer_results[layer_name])
                
                # 检查是否达到目标召回率
                if self._check_recall_target(layer_name, layer_results, routing_decision):
                    print(f"{layer_name} 已达到目标召回率，提前停止")
                    break
                
            except Exception as e:
                print(f"层 {layer_name} 检索失败: {e}")
                continue
        
        # 去重和排序
        final_results = self._deduplicate_and_sort(all_results, query_analysis)
        
        result = {
            "retrieved_documents": final_results,
            "layer_results": layer_results,
            "routing_decision": routing_decision,
            "statistics": self._collect_statistics(layer_results)
        }
        
        # 缓存结果
        self.cache[cache_key] = result
        
        return result
    
    def _route_query(self, query, query_analysis):
        """路由查询到适当的层"""
        routing_rules = [
            # (条件, 决策)
            (lambda qa: qa.get("query_type") == "factual", 
             {"layers": ["layer1_fast_keyword", "layer2_vector_semantic"], "max_results_per_layer": 15}),
            
            (lambda qa: qa.get("query_type") == "procedural",
             {"layers": ["layer1_fast_keyword", "layer3_cross_encoder"], "max_results_per_layer": 20}),
            
            (lambda qa: qa.get("query_complexity", 0) > 0.7,
             {"layers": ["layer2_vector_semantic", "layer4_specialized"], "max_results_per_layer": 25}),
            
            (lambda qa: len(qa.get("extracted_entities", [])) > 2,
             {"layers": ["layer1_fast_keyword", "layer4_specialized"], "max_results_per_layer": 30})
        ]
        
        # 应用规则
        for condition, decision in routing_rules:
            if condition(query_analysis):
                return decision
        
        # 默认决策
        return {
            "layers": ["layer1_fast_keyword", "layer2_vector_semantic"],
            "max_results_per_layer": 20
        }
    
    def _should_use_layer(self, layer_name, routing_decision, query_analysis):
        """判断是否应该使用某层"""
        # 如果路由决策指定了层
        if "layers" in routing_decision:
            return layer_name in routing_decision["layers"]
        
        # 基于查询复杂度自适应
        complexity = query_analysis.get("query_complexity", 0.5)
        
        layer_priorities = {
            "layer1_fast_keyword": 0.0,
            "layer2_vector_semantic": 0.3,
            "layer3_cross_encoder": 0.6,
            "layer4_specialized": 0.8
        }
        
        layer_threshold = layer_priorities.get(layer_name, 1.0)
        return complexity >= layer_threshold
    
    def _check_recall_target(self, layer_name, layer_results, routing_decision):
        """检查是否达到目标召回率"""
        # 简化实现：检查结果数量是否足够
        current_results = []
        for results in layer_results.values():
            current_results.extend(results)
        
        # 去重后的数量
        unique_results = len(set(self._get_doc_id(doc) for doc in current_results))
        
        # 判断是否达到目标（这里简化为数量判断）
        target_min_results = routing_decision.get("min_results", 10)
        return unique_results >= target_min_results
    
    def _deduplicate_and_sort(self, documents, query_analysis):
        """去重和排序"""
        # 去重
        seen_ids = set()
        deduplicated = []
        
        for doc in documents:
            doc_id = self._get_doc_id(doc)
            if doc_id not in seen_ids:
                seen_ids.add(doc_id)
                deduplicated.append(doc)
        
        # 排序
        query_type = query_analysis.get("query_type", "general")
        
        if query_type == "factual":
            # 事实性查询：按相关性排序
            deduplicated.sort(
                key=lambda x: x.get("score", 0) if isinstance(x, dict) else getattr(x, 'score', 0),
                reverse=True
            )
        elif query_type == "procedural":
            # 流程性查询：按时间或顺序排序
            deduplicated.sort(
                key=lambda x: x.get("order", 0) if isinstance(x, dict) else getattr(x, 'order', 0)
            )
        
        return deduplicated
    
    def _collect_statistics(self, layer_results):
        """收集统计信息"""
        stats = {
            "total_layers_used": len(layer_results),
            "total_documents_retrieved": 0,
            "layer_breakdown": {},
            "performance": {}
        }
        
        for layer_name, results in layer_results.items():
            stats["layer_breakdown"][layer_name] = len(results)
            stats["total_documents_retrieved"] += len(results)
        
        return stats
```

### 3. 图增强RAG

#### 图RAG的优势

1. **关系挖掘**：利用实体间的关系增强理解
2. **路径推理**：通过图路径进行多跳推理
3. **上下文扩展**：基于图结构扩展查询上下文
4. **可解释性**：图结构提供更好的可解释性

#### 知识图谱集成

```python
class GraphEnhancedRAG(RAGModuleInterface):
    """图增强RAG模块"""
    
    def __init__(self, graph_database=None, embedding_model=None):
        self.graph_db = graph_db or self._initialize_graph_db()
        self.embedding_model = embedding_model or self._load_embedding_model()
        self.cache = {}
        
    def _initialize_graph_db(self):
        """初始化图数据库连接"""
        # 支持Neo4j、NetworkX等
        try:
            import networkx as nx
            return nx.Graph()
        except ImportError:
            print("NetworkX未安装，使用简单图结构")
            return {"nodes": {}, "edges": {}}
    
    def process(self, input_data, context=None):
        """执行图增强检索"""
        query = input_data.get("query", "")
        retrieved_docs = input_data.get("retrieved_documents", [])
        query_analysis = input_data.get("query_analysis", {})
        
        # 提取查询中的实体
        query_entities = self._extract_entities_from_query(query, query_analysis)
        
        if not query_entities:
            # 没有实体，返回原始结果
            return {"graph_enhanced_documents": retrieved_docs}
        
        # 图查询和扩展
        graph_context = self._query_graph_for_context(query_entities)
        
        # 基于图扩展检索结果
        enhanced_docs = self._enhance_with_graph(
            retrieved_docs, 
            graph_context,
            query_entities
        )
        
        return {
            "graph_enhanced_documents": enhanced_docs,
            "graph_context": graph_context,
            "query_entities": query_entities
        }
    
    def _extract_entities_from_query(self, query, query_analysis):
        """从查询中提取实体"""
        entities = []
        
        # 使用查询分析中的实体
        if query_analysis and "extracted_entities" in query_analysis:
            entities.extend(query_analysis["extracted_entities"])
        
        # 额外的实体提取
        additional_entities = self._extract_additional_entities(query)
        entities.extend(additional_entities)
        
        # 去重
        unique_entities = []
        seen_texts = set()
        
        for entity in entities:
            text = entity.get("text", "") if isinstance(entity, dict) else str(entity)
            if text and text not in seen_texts:
                seen_texts.add(text)
                unique_entities.append(entity)
        
        return unique_entities
    
    def _extract_additional_entities(self, query):
        """提取额外实体"""
        # 使用命名实体识别
        try:
            import jieba.posseg as pseg
            
            words = pseg.lcut(query)
            entities = []
            
            for word, flag in words:
                if flag.startswith('nr'):  # 人名
                    entities.append({"text": word, "type": "person"})
                elif flag.startswith('ns'):  # 地名
                    entities.append({"text": word, "type": "location"})
                elif flag.startswith('nt'):  # 机构名
                    entities.append({"text": word, "type": "organization"})
            
            return entities
            
        except ImportError:
            return []
    
    def _query_graph_for_context(self, query_entities):
        """查询图数据库获取上下文"""
        graph_context = {
            "entities": [],
            "relations": [],
            "paths": [],
            "subgraphs": []
        }
        
        # 查询每个实体
        for entity in query_entities:
            entity_text = entity.get("text", "") if isinstance(entity, dict) else str(entity)
            entity_type = entity.get("type", "unknown") if isinstance(entity, dict) else "unknown"
            
            # 查找图中的实体节点
            entity_node = self._find_entity_in_graph(entity_text, entity_type)
            
            if entity_node:
                graph_context["entities"].append(entity_node)
                
                # 查找相关关系和路径
                relations = self._find_relations_for_entity(entity_node)
                graph_context["relations"].extend(relations)
                
                # 查找路径到其他实体
                for other_entity in query_entities:
                    if other_entity != entity:
                        other_text = other_entity.get("text", "") if isinstance(other_entity, dict) else str(other_entity)
                        paths = self._find_paths_between_entities(entity_node, other_text)
                        graph_context["paths"].extend(paths)
        
        # 提取子图
        if graph_context["entities"]:
            subgraph = self._extract_subgraph_around_entities(graph_context["entities"])
            graph_context["subgraphs"].append(subgraph)
        
        return graph_context
    
    def _find_entity_in_graph(self, entity_text, entity_type):
        """在图中查找实体"""
        # 简化实现
        if isinstance(self.graph_db, dict):
            # 简单字典图
            for node_id, node_data in self.graph_db.get("nodes", {}).items():
                if node_data.get("text") == entity_text or node_data.get("type") == entity_type:
                    return {"id": node_id, **node_data}
        
        return None
    
    def _find_relations_for_entity(self, entity_node):
        """查找实体的关系"""
        relations = []
        
        if isinstance(self.graph_db, dict):
            entity_id = entity_node.get("id")
            
            for edge_id, edge_data in self.graph_db.get("edges", {}).items():
                if edge_data.get("source") == entity_id or edge_data.get("target") == entity_id:
                    relations.append(edge_data)
        
        return relations
    
    def _find_paths_between_entities(self, entity1, entity2_text):
        """查找两个实体间的路径"""
        # 简化实现
        return []
    
    def _extract_subgraph_around_entities(self, entities):
        """提取实体周围的子图"""
        # 简化实现
        return {"nodes": entities, "edges": []}
    
    def _enhance_with_graph(self, documents, graph_context, query_entities):
        """用图上下文增强文档"""
        enhanced_docs = []
        
        for doc in documents:
            doc_text = self._get_doc_text(doc)
            
            # 计算文档与图上下文的关联度
            graph_relevance = self._calculate_graph_relevance(doc_text, graph_context, query_entities)
            
            # 增强文档元数据
            enhanced_doc = self._create_enhanced_document(doc, graph_relevance, graph_context)
            enhanced_docs.append(enhanced_doc)
        
        # 按图相关性排序
        enhanced_docs.sort(
            key=lambda x: x.get("graph_relevance_score", 0),
            reverse=True
        )
        
        return enhanced_docs
    
    def _get_doc_text(self, doc):
        """获取文档文本"""
        if isinstance(doc, dict):
            return doc.get("content", doc.get("text", ""))
        elif hasattr(doc, 'content'):
            return doc.content
        elif hasattr(doc, 'text'):
            return doc.text
        else:
            return str(doc)
    
    def _calculate_graph_relevance(self, doc_text, graph_context, query_entities):
        """计算文档与图上下文的关联度"""
        relevance_score = 0.0
        
        # 实体重叠
        entity_texts = [e.get("text", "") if isinstance(e, dict) else str(e) for e in query_entities]
        
        for entity_text in entity_texts:
            if entity_text and entity_text in doc_text:
                relevance_score += 0.2
        
        # 关系提及
        for relation in graph_context.get("relations", []):
            relation_type = relation.get("type", "")
            if relation_type and relation_type in doc_text:
                relevance_score += 0.1
        
        return min(relevance_score, 1.0)
    
    def _create_enhanced_document(self, original_doc, graph_relevance, graph_context):
        """创建增强文档"""
        if isinstance(original_doc, dict):
            enhanced = original_doc.copy()
        else:
            enhanced = {"original": original_doc}
        
        enhanced["graph_relevance_score"] = graph_relevance
        enhanced["graph_context_summary"] = self._summarize_graph_context(graph_context)
        
        if graph_relevance > 0.3:
            enhanced["graph_enhanced"] = True
        
        return enhanced
    
    def _summarize_graph_context(self, graph_context):
        """总结图上下文"""
        summary = []
        
        entities = graph_context.get("entities", [])
        if entities:
            entity_names = [e.get("text", str(e)) for e in entities]
            summary.append(f"相关实体: {', '.join(entity_names[:3])}")
        
        relations = graph_context.get("relations", [])
        if relations:
            relation_types = set(r.get("type", "") for r in relations if r.get("type"))
            if relation_types:
                summary.append(f"关系类型: {', '.join(relation_types)}")
        
        return "; ".join(summary) if summary else "无相关图上下文"
```

### 4. 自适应RAG

#### 自适应RAG原理

自适应RAG根据查询特性、上下文和系统状态动态调整：

1. **查询自适应**：根据查询复杂度调整策略
2. **资源自适应**：根据系统负载调整计算资源
3. **质量自适应**：根据质量要求调整精度
4. **成本自适应**：根据成本约束调整模型选择

#### 自适应策略引擎

```python
class AdaptiveRAGEngine(RAGModuleInterface):
    """自适应RAG引擎"""
    
    def __init__(self, base_rag_system, adaptation_policies=None):
        self.base_system = base_rag_system
        self.policies = adaptation_policies or self._get_default_policies()
        self.monitor = SystemMonitor()
        self.adaptation_history = []
        
    def _get_default_policies(self):
        """获取默认自适应策略"""
        return {
            "query_complexity": self._adapt_to_query_complexity,
            "system_load": self._adapt_to_system_load,
            "quality_requirement": self._adapt_to_quality_requirement,
            "cost_constraint": self._adapt_to_cost_constraint,
            "user_feedback": self._adapt_to_user_feedback
        }
    
    def process(self, input_data, context=None):
        """自适应处理查询"""
        query = input_data.get("query", "")
        user_context = input_data.get("user_context", {})
        
        # 收集系统状态
        system_state = self.monitor.get_system_state()
        
        # 分析查询
        query_analysis = self._analyze_query_for_adaptation(query, user_context)
        
        # 生成自适应决策
        adaptation_decisions = self._generate_adaptation_decisions(
            query_analysis, 
            system_state,
            user_context
        )
        
        # 应用自适应配置
        adapted_config = self._apply_adaptation_decisions(adaptation_decisions)
        
        # 使用自适应配置执行查询
        result = self.base_system.process_query(
            query,
            user_context=user_context,
            options=adapted_config
        )
        
        # 记录自适应决策
        self._record_adaptation(adaptation_decisions, result, query_analysis)
        
        # 添加自适应信息到结果
        result["adaptation_info"] = {
            "decisions": adaptation_decisions,
            "applied_config": adapted_config,
            "query_analysis": query_analysis
        }
        
        return result
    
    def _analyze_query_for_adaptation(self, query, user_context):
        """为自适应分析查询"""
        analysis = {}
        
        # 查询复杂度
        analysis["complexity"] = self._calculate_query_complexity(query)
        
        # 查询类型
        analysis["type"] = self._classify_query_type_for_adaptation(query)
        
        # 用户偏好（从上下文）
        if user_context:
            analysis["user_preferences"] = self._extract_user_preferences(user_context)
        
        # 质量要求
        analysis["quality_requirement"] = user_context.get("quality_requirement", "standard")
        
        return analysis
    
    def _generate_adaptation_decisions(self, query_analysis, system_state, user_context):
        """生成自适应决策"""
        decisions = {
            "retrieval_strategy": "standard",
            "reranking_enabled": True,
            "generation_model": "standard",
            "timeout_ms": 5000,
            "cost_limit": None,
            "quality_target": "balanced"
        }
        
        # 应用各种策略
        for policy_name, policy_func in self.policies.items():
            try:
                policy_decisions = policy_func(query_analysis, system_state, user_context)
                decisions.update(policy_decisions)
            except Exception as e:
                print(f"策略 {policy_name} 执行失败: {e}")
        
        return decisions
    
    def _apply_adaptation_decisions(self, decisions):
        """应用自适应决策到配置"""
        config = {}
        
        # 检索策略
        retrieval_strategy = decisions.get("retrieval_strategy", "standard")
        if retrieval_strategy == "fast":
            config["retrieval"] = {"top_k": 10, "rerank": False}
        elif retrieval_strategy == "precise":
            config["retrieval"] = {"top_k": 20, "rerank": True, "reranker": "cross_encoder"}
        elif retrieval_strategy == "comprehensive":
            config["retrieval"] = {"top_k": 30, "rerank": True, "hierarchical": True}
        
        # 生成模型
        generation_model = decisions.get("generation_model", "standard")
        if generation_model == "fast":
            config["generation"] = {"model": "gpt-3.5-turbo", "temperature": 0.3}
        elif generation_model == "quality":
            config["generation"] = {"model": "gpt-4-turbo", "temperature": 0.1}
        
        # 超时设置
        timeout_ms = decisions.get("timeout_ms", 5000)
        config["timeout"] = timeout_ms / 1000  # 转换为秒
        
        # 成本限制
        cost_limit = decisions.get("cost_limit")
        if cost_limit:
            config["cost_constraint"] = {"max_cost": cost_limit}
        
        return config
    
    def _adapt_to_query_complexity(self, query_analysis, system_state, user_context):
        """适应查询复杂度"""
        complexity = query_analysis.get("complexity", 0.5)
        decisions = {}
        
        if complexity < 0.3:
            decisions["retrieval_strategy"] = "fast"
            decisions["reranking_enabled"] = False
            decisions["generation_model"] = "fast"
            decisions["timeout_ms"] = 3000
        
        elif complexity > 0.7:
            decisions["retrieval_strategy"] = "comprehensive"
            decisions["reranking_enabled"] = True
            decisions["generation_model"] = "quality"
            decisions["timeout_ms"] = 10000
        
        return decisions
    
    def _adapt_to_system_load(self, query_analysis, system_state, user_context):
        """适应系统负载"""
        load = system_state.get("load_percentage", 0)
        decisions = {}
        
        if load > 80:
            # 高负载，使用轻量级策略
            decisions["retrieval_strategy"] = "fast"
            decisions["reranking_enabled"] = False
            decisions["timeout_ms"] = 3000
        
        elif load < 30:
            # 低负载，可以使用更高质量策略
            decisions["retrieval_strategy"] = "precise"
            decisions["timeout_ms"] = 8000
        
        return decisions
    
    def _adapt_to_quality_requirement(self, query_analysis, system_state, user_context):
        """适应质量要求"""
        quality_req = query_analysis.get("quality_requirement", "standard")
        decisions = {}
        
        if quality_req == "high":
            decisions["retrieval_strategy"] = "comprehensive"
            decisions["reranking_enabled"] = True
            decisions["generation_model"] = "quality"
            decisions["quality_target"] = "high_accuracy"
        
        elif quality_req == "low":
            decisions["retrieval_strategy"] = "fast"
            decisions["reranking_enabled"] = False
            decisions["generation_model"] = "fast"
            decisions["quality_target"] = "fast_response"
        
        return decisions
    
    def _adapt_to_cost_constraint(self, query_analysis, system_state, user_context):
        """适应成本约束"""
        cost_constraint = user_context.get("cost_constraint")
        decisions = {}
        
        if cost_constraint == "low":
            decisions["cost_limit"] = 0.01
            decisions["generation_model"] = "fast"
            decisions["reranking_enabled"] = False
        
        return decisions
    
    def _adapt_to_user_feedback(self, query_analysis, system_state, user_context):
        """适应用户反馈"""
        # 从历史反馈中学习
        user_id = user_context.get("user_id")
        feedback_history = self._get_user_feedback_history(user_id)
        
        decisions = {}
        
        if feedback_history:
            # 分析用户偏好
            preferences = self._analyze_user_preferences(feedback_history)
            
            if preferences.get("prefers_conciseness"):
                decisions["generation_model"] = "fast"
            
            if preferences.get("prefers_detailed"):
                decisions["retrieval_strategy"] = "comprehensive"
        
        return decisions
    
    def _record_adaptation(self, decisions, result, query_analysis):
        """记录自适应决策"""
        record = {
            "timestamp": datetime.now().isoformat(),
            "decisions": decisions,
            "query_analysis": query_analysis,
            "result_quality": self._evaluate_result_quality(result),
            "performance": result.get("performance", {})
        }
        
        self.adaptation_history.append(record)
        
        # 保持历史长度
        if len(self.adaptation_history) > 1000:
            self.adaptation_history = self.adaptation_history[-1000:]
    
    def _evaluate_result_quality(self, result):
        """评估结果质量"""
        # 简化评估
        quality_score = 0.0
        
        if result.get("success", False):
            quality_score += 0.5
        
        response = result.get("response", "")
        if len(response) > 50:
            quality_score += 0.3
        
        if "adaptation_info" in result:
            quality_score += 0.2
        
        return quality_score
```

---

## 🔄 RAG编排

### 1. 工作流编排

#### LangGraph RAG编排

```python
class RAGWorkflowOrchestrator:
    """RAG工作流程编排器"""
    
    def __init__(self, workflow_config=None):
        try:
            from langgraph.graph import StateGraph, END
            
            self.workflow_config = workflow_config or self._get_default_config()
            self.graph = self._build_workflow_graph()
            self.compiled_graph = None
            
        except ImportError:
            print("LangGraph未安装，使用简化编排")
            self.graph = None
    
    def _get_default_config(self):
        """获取默认配置"""
        return {
            "nodes": {
                "query_analysis": {
                    "module": "QueryAnalyzer",
                    "timeout": 2,
                    "retry": 2
                },
                "query_rewriting": {
                    "module": "QueryRewriter", 
                    "condition": "query_complexity > 0.5",
                    "optional": True
                },
                "retrieval": {
                    "module": "HybridRetriever",
                    "timeout": 5,
                    "parallel": True
                },
                "reranking": {
                    "module": "CrossEncoderReranker",
                    "condition": "len(retrieved_documents) > 10",
                    "optional": True
                },
                "context_building": {
                    "module": "ContextBuilder",
                    "dependencies": ["retrieval", "reranking"]
                },
                "generation": {
                    "module": "ResponseGenerator",
                    "timeout": 10
                },
                "validation": {
                    "module": "ResponseValidator",
                    "optional": True
                }
            },
            "edges": [
                ("query_analysis", "query_rewriting"),
                ("query_analysis", "retrieval"),
                ("query_rewriting", "retrieval"),
                ("retrieval", "reranking"),
                ("retrieval", "context_building"),
                ("reranking", "context_building"),
                ("context_building", "generation"),
                ("generation", "validation"),
                ("validation", END)
            ]
        }
    
    def _build_workflow_graph(self):
        """构建工作流图"""
        from langgraph.graph import StateGraph
        
        # 定义状态
        class RAGState(TypedDict):
            query: str
            user_context: dict
            query_analysis: Optional[dict]
            retrieved_documents: List[dict]
            reranked_documents: Optional[List[dict]]
            context: Optional[dict]
            response: Optional[str]
            errors: List[str]
            metadata: dict
        
        # 创建图
        workflow = StateGraph(RAGState)
        
        # 添加节点
        for node_name, node_config in self.workflow_config["nodes"].items():
            workflow.add_node(
                node_name,
                self._create_node_function(node_name, node_config)
            )
        
        # 添加边
        for edge_from, edge_to in self.workflow_config["edges"]:
            if edge_to == "END":
                workflow.add_edge(edge_from, END)
            else:
                workflow.add_edge(edge_from, edge_to)
        
        # 设置入口点
        workflow.set_entry_point("query_analysis")
        
        return workflow
    
    def _create_node_function(self, node_name, node_config):
        """创建节点函数"""
        def node_function(state: RAGState):
            try:
                module_name = node_config["module"]
                module = self._get_module_instance(module_name)
                
                # 准备输入
                input_data = self._prepare_node_input(state, node_name)
                
                # 检查条件
                if "condition" in node_config:
                    if not self._evaluate_condition(node_config["condition"], state):
                        print(f"节点 {node_name} 条件不满足，跳过")
                        return state
                
                # 执行节点
                print(f"执行节点: {node_name}")
                start_time = time.time()
                
                result = module.process(input_data, state)
                
                execution_time = time.time() - start_time
                print(f"节点 {node_name} 完成，耗时: {execution_time:.3f}s")
                
                # 更新状态
                updated_state = state.copy()
                updated_state.update(result)
                updated_state["metadata"] = updated_state.get("metadata", {})
                updated_state["metadata"][f"{node_name}_time"] = execution_time
                
                return updated_state
                
            except Exception as e:
                error_msg = f"节点 {node_name} 执行失败: {str(e)}"
                print(error_msg)
                
                # 更新错误状态
                updated_state = state.copy()
                updated_state["errors"] = updated_state.get("errors", [])
                updated_state["errors"].append(error_msg)
                
                # 如果节点是可选的，继续执行
                if node_config.get("optional", False):
                    return updated_state
                else:
                    # 重要节点失败，提前结束
                    raise e
        
        return node_function
    
    def orchestrate(self, query, user_context=None):
        """编排RAG工作流"""
        if self.graph is None:
            # 简化版本
            return self._simple_orchestration(query, user_context)
        
        # 编译图（如果尚未编译）
        if self.compiled_graph is None:
            self.compiled_graph = self.graph.compile()
        
        # 初始状态
        initial_state = {
            "query": query,
            "user_context": user_context or {},
            "query_analysis": None,
            "retrieved_documents": [],
            "reranked_documents": None,
            "context": None,
            "response": None,
            "errors": [],
            "metadata": {}
        }
        
        # 执行工作流
        try:
            final_state = self.compiled_graph.invoke(initial_state)
            
            return {
                "response": final_state.get("response", ""),
                "state": final_state,
                "success": len(final_state.get("errors", [])) == 0,
                "errors": final_state.get("errors", [])
            }
            
        except Exception as e:
            return {
                "response": f"工作流执行失败: {str(e)}",
                "success": False,
                "errors": [str(e)]
            }
    
    def _simple_orchestration(self, query, user_context):
        """简化编排"""
        modules = [
            ("query_analysis", QueryAnalyzer()),
            ("retrieval", HybridRetriever()),
            ("generation", ResponseGenerator())
        ]
        
        state = {
            "query": query,
            "user_context": user_context,
            "errors": []
        }
        
        for module_name, module in modules:
            try:
                result = module.process(state)
                state.update(result)
            except Exception as e:
                state["errors"].append(f"{module_name}失败: {str(e)}")
        
        return {
            "response": state.get("response", "生成失败"),
            "state": state,
            "success": len(state["errors"]) == 0,
            "errors": state["errors"]
        }
```

### 2. 异步和并行编排

```python
class ParallelRAGOrchestrator:
    """并行RAG编排器"""
    
    def __init__(self, max_workers=5):
        self.max_workers = max_workers
        self.executor = concurrent.futures.ThreadPoolExecutor(max_workers=max_workers)
        
    def orchestrate_parallel(self, query, user_context=None, parallel_strategies=None):
        """并行编排多个策略"""
        strategies = parallel_strategies or self._get_default_strategies()
        
        # 提交并行任务
        future_to_strategy = {}
        
        for strategy_name, strategy_config in strategies.items():
            future = self.executor.submit(
                self._execute_strategy,
                query,
                user_context,
                strategy_config
            )
            future_to_strategy[future] = strategy_name
        
        # 收集结果
        results = {}
        errors = {}
        
        for future in concurrent.futures.as_completed(future_to_strategy):
            strategy_name = future_to_strategy[future]
            
            try:
                result = future.result(timeout=30)
                results[strategy_name] = result
            except concurrent.futures.TimeoutError:
                errors[strategy_name] = "执行超时"
            except Exception as e:
                errors[strategy_name] = str(e)
        
        # 融合结果
        if results:
            fused_result = self._fuse_parallel_results(results, query)
            fused_result["parallel_results"] = results
            fused_result["errors"] = errors
            
            return fused_result
        else:
            return {
                "response": "所有策略执行失败",
                "errors": errors,
                "success": False
            }
    
    def _get_default_strategies(self):
        """获取默认并行策略"""
        return {
            "fast_keyword": {
                "retriever": "keyword",
                "generator": "fast",
                "timeout": 3,
                "weight": 0.3
            },
            "semantic_vector": {
                "retriever": "vector", 
                "reranker": "cross_encoder",
                "generator": "standard",
                "timeout": 8,
                "weight": 0.5
            },
            "graph_enhanced": {
                "retriever": "hybrid",
                "graph_enhancer": True,
                "generator": "quality",
                "timeout": 12,
                "weight": 0.2
            }
        }
    
    def _execute_strategy(self, query, user_context, strategy_config):
        """执行单个策略"""
        # 根据策略配置创建RAG系统
        rag_system = self._create_strategy_system(strategy_config)
        
        # 执行查询
        result = rag_system.process_query(
            query,
            user_context=user_context,
            options={"timeout": strategy_config.get("timeout", 10)}
        )
        
        # 添加策略元数据
        result["strategy_metadata"] = {
            "name": strategy_config.get("name", "unknown"),
            "weight": strategy_config.get("weight", 1.0),
            "execution_time": result.get("performance", {}).get("total_time", 0)
        }
        
        return result
    
    def _fuse_parallel_results(self, results, query):
        """融合并行结果"""
        # 基于权重的融合
        weighted_responses = []
        
        for strategy_name, result in results.items():
            strategy_meta = result.get("strategy_metadata", {})
            weight = strategy_meta.get("weight", 1.0)
            
            response = result.get("response", "")
            if response:
                weighted_responses.append({
                    "response": response,
                    "weight": weight,
                    "strategy": strategy_name,
                    "confidence": result.get("confidence", 0.5)
                })
        
        if not weighted_responses:
            return {"response": "无有效响应", "success": False}
        
        # 选择最佳响应
        # 方法1: 最高权重
        best_by_weight = max(weighted_responses, key=lambda x: x["weight"])
        
        # 方法2: 最高置信度
        best_by_confidence = max(weighted_responses, key=lambda x: x["confidence"])
        
        # 方法3: 使用LLM选择或融合
        fused_response = self._fuse_with_llm(weighted_responses, query)
        
        return {
            "response": fused_response,
            "selected_strategy": best_by_weight["strategy"],
            "fusion_method": "llm_based",
            "success": True
        }
    
    def _fuse_with_llm(self, weighted_responses, query):
        """使用LLM融合响应"""
        try:
            from langchain.llms import OpenAI
            
            llm = OpenAI(model="gpt-4-turbo", temperature=0.1)
            
            # 构建提示
            responses_text = ""
            for i, resp in enumerate(weighted_responses, 1):
                responses_text += f"响应{i} (权重: {resp['weight']:.2f}):\n{resp['response']}\n\n"
            
            prompt = f"""请基于以下多个响应，为查询生成一个最佳的融合响应。

查询: {query}

可用响应:
{responses_text}

请生成一个综合的、准确的响应，吸收各个响应的优点。
注意: 不要简单复制，要真正融合信息。
如果不同响应有冲突，请根据权重和合理性判断。

融合后的响应:"""
            
            fused = llm.invoke(prompt)
            return fused.strip()
            
        except Exception as e:
            print(f"LLM融合失败: {e}")
            # 回退到权重最高的响应
            best = max(weighted_responses, key=lambda x: x["weight"])
            return best["response"]
```

### 3. 动态流水线编排

```python
class DynamicPipelineOrchestrator:
    """动态流水线编排器"""
    
    def __init__(self, module_registry=None):
        self.registry = module_registry or ModuleRegistry()
        self.pipeline_templates = self._load_pipeline_templates()
        self.execution_history = []
        
    def _load_pipeline_templates(self):
        """加载流水线模板"""
        return {
            "fast": ["query_analysis", "fast_retrieval", "fast_generation"],
            "standard": ["query_analysis", "hybrid_retrieval", "reranking", "standard_generation"],
            "quality": ["query_analysis", "query_rewriting", "hierarchical_retrieval", 
                       "cross_encoder_reranking", "context_enhancement", "quality_generation"],
            "multimodal": ["query_analysis", "multimodal_retrieval", "multimodal_fusion", 
                          "multimodal_generation"]
        }
    
    def create_dynamic_pipeline(self, query, user_context=None):
        """创建动态流水线"""
        # 分析查询需求
        requirements = self._analyze_requirements(query, user_context)
        
        # 选择或创建流水线模板
        pipeline_template = self._select_pipeline_template(requirements)
        
        # 定制化流水线
        customized_pipeline = self._customize_pipeline(pipeline_template, requirements)
        
        # 验证流水线可行性
        if not self._validate_pipeline(customized_pipeline):
            print("流水线验证失败，使用标准流水线")
            customized_pipeline = self.pipeline_templates["standard"]
        
        return customized_pipeline
    
    def execute_dynamic_pipeline(self, pipeline, query, user_context=None):
        """执行动态流水线"""
        state = {
            "query": query,
            "user_context": user_context or {},
            "pipeline": pipeline,
            "results": {},
            "errors": [],
            "start_time": time.time()
        }
        
        # 执行流水线
        for i, module_name in enumerate(pipeline):
            print(f"[{i+1}/{len(pipeline)}] 执行模块: {module_name}")
            
            try:
                # 获取模块实例
                module = self.registry.get_module(module_name)
                if not module:
                    raise ValueError(f"模块 {module_name} 未注册")
                
                # 执行模块
                module_start = time.time()
                result = module.process(state)
                module_time = time.time() - module_start
                
                # 更新状态
                state.update(result)
                state["results"][module_name] = {
                    "result": result,
                    "execution_time": module_time,
                    "success": True
                }
                
                # 检查是否应该提前终止
                if self._should_terminate_early(state, module_name):
                    print(f"流水线在模块 {module_name} 提前终止")
                    break
                
            except Exception as e:
                error_msg = f"模块 {module_name} 执行失败: {str(e)}"
                print(error_msg)
                
                state["errors"].append(error_msg)
                state["results"][module_name] = {
                    "error": error_msg,
                    "success": False
                }
                
                # 检查是否应该继续
                if not self._should_continue_after_error(module_name, pipeline):
                    break
        
        # 记录执行历史
        self._record_execution(state)
        
        # 返回最终结果
        return self._format_final_result(state)
    
    def _analyze_requirements(self, query, user_context):
        """分析需求"""
        requirements = {
            "speed": "standard",  # fast, standard, relaxed
            "quality": "standard",  # basic, standard, high
            "modality": "text",  # text, image, audio, multimodal
            "complexity": 0.5,
            "cost_constraint": None
        }
        
        # 基于查询分析
        query_analysis = self._quick_analyze_query(query)
        requirements["complexity"] = query_analysis.get("complexity", 0.5)
        
        # 基于用户上下文
        if user_context:
            if user_context.get("prefers_fast_response"):
                requirements["speed"] = "fast"
            
            if user_context.get("requires_high_accuracy"):
                requirements["quality"] = "high"
            
            if user_context.get("modality_preference"):
                requirements["modality"] = user_context["modality_preference"]
        
        return requirements
    
    def _select_pipeline_template(self, requirements):
        """选择流水线模板"""
        speed = requirements["speed"]
        quality = requirements["quality"]
        modality = requirements["modality"]
        
        # 基于速度和质量选择
        if speed == "fast":
            if quality == "basic":
                return self.pipeline_templates["fast"]
            else:
                # fast但要求质量，使用标准流水线
                return self.pipeline_templates["standard"]
        
        elif quality == "high":
            return self.pipeline_templates["quality"]
        
        elif modality != "text":
            return self.pipeline_templates["multimodal"]
        
        else:
            return self.pipeline_templates["standard"]
    
    def _customize_pipeline(self, template, requirements):
        """定制化流水线"""
        customized = template.copy()
        
        # 基于复杂度调整
        complexity = requirements["complexity"]
        if complexity > 0.7 and "query_rewriting" not in customized:
            # 高复杂度查询添加查询重写
            customized.insert(1, "query_rewriting")
        
        # 基于成本约束调整
        cost_constraint = requirements.get("cost_constraint")
        if cost_constraint == "low" and "cross_encoder_reranking" in customized:
            # 低成本约束移除昂贵的重排序
            customized.remove("cross_encoder_reranking")
        
        return customized
    
    def _should_terminate_early(self, state, current_module):
        """检查是否应该提前终止"""
        # 如果已经生成响应且质量足够
        if "response" in state and state.get("response"):
            response = state["response"]
            if len(response) > 50:  # 有足够内容的响应
                # 检查是否满足质量要求
                quality_score = self._estimate_response_quality(response)
                if quality_score > 0.7:
                    return True
        
        # 如果错误太多
        if len(state.get("errors", [])) > 3:
            return True
        
        return False
    
    def _should_continue_after_error(self, failed_module, pipeline):
        """检查错误后是否应该继续"""
        # 关键模块失败则停止
        critical_modules = ["query_analysis", "retrieval", "generation"]
        if failed_module in critical_modules:
            return False
        
        # 可选模块失败可以继续
        optional_modules = ["query_rewriting", "reranking", "context_enhancement"]
        if failed_module in optional_modules:
            return True
        
        return True
    
    def _format_final_result(self, state):
        """格式化最终结果"""
        total_time = time.time() - state["start_time"]
        
        result = {
            "response": state.get("response", "生成失败"),
            "success": len(state.get("errors", [])) == 0 and "response" in state,
            "errors": state.get("errors", []),
            "pipeline": state.get("pipeline", []),
            "performance": {
                "total_time": total_time,
                "module_times": {
                    name: info.get("execution_time", 0)
                    for name, info in state.get("results", {}).items()
                }
            },
            "metadata": {
                "pipeline_type": self._identify_pipeline_type(state.get("pipeline", [])),
                "modules_executed": list(state.get("results", {}).keys())
            }
        }
        
        return result
```

---

## 📝 最佳实践

### 1. 架构选择指南

| 架构模式 | 适用场景 | 优点 | 缺点 | 推荐规模 |
|---------|---------|------|------|---------|
| **模块化RAG** | 通用业务、团队协作 | 灵活、易测试、易维护 | 设计复杂、性能开销 | 中型到大型 |
| **分层检索** | 高性能要求、大规模数据 | 效率高、可扩展 | 实现复杂、调优困难 | 大型到超大型 |
| **图增强RAG** | 关系密集型、知识推理 | 关系挖掘、推理能力强 | 需要图数据、计算成本高 | 专业领域 |
| **自适应RAG** | 多变环境、资源敏感 | 资源高效、体验优化 | 策略复杂、需要监控 | 生产环境 |

### 2. 编排策略比较

| 编排策略 | 适用工作流 | 并发性 | 容错性 | 复杂度 |
|---------|-----------|--------|--------|--------|
| **顺序编排** | 简单线性流程 | 低 | 低 | 低 |
| **并行编排** | 独立子任务 | 高 | 中 | 中 |
| **动态编排** | 多变需求 | 中 | 高 | 高 |
| **图编排** | 复杂依赖 | 中 | 高 | 高 |

### 3. 性能优化矩阵

| 优化维度 | 模块化架构 | 分层检索 | 图增强 | 自适应 |
|---------|-----------|---------|--------|--------|
| **响应时间** | +0-10% | +20-50% | +30-100% | +10-30% |
| **准确性** | 无影响 | +5-15% | +10-30% | +5-20% |
| **可维护性** | +50-100% | +10-30% | +0-20% | +20-50% |
| **扩展性** | +50-100% | +30-70% | +20-50% | +30-60% |

---

## 🚀 实施路线图

### 阶段1: 基础模块化（1-2周）
1. 定义模块接口和协议
2. 实现核心模块（查询分析、检索、生成）
3. 建立简单流水线

### 阶段2: 高级架构集成（2-4周）
1. 实现分层检索架构
2. 集成图数据库（如Neo4j）
3. 实现自适应策略引擎

### 阶段3: 智能编排（3-6周）
1. 实现工作流编排器
2. 添加并行执行能力
3. 实现动态流水线生成

### 阶段4: 优化和部署（4-8周）
1. 性能优化和调优
2. 监控和日志系统
3. 生产环境部署

---

## 🔧 监控和维护

### 关键监控指标

```python
class RAGSystemMonitor:
    """RAG系统监控器"""
    
    METRICS = {
        "performance": [
            "total_response_time_ms",
            "retrieval_time_ms", 
            "generation_time_ms",
            "cache_hit_rate"
        ],
        "quality": [
            "response_relevance_score",
            "factual_accuracy_score",
            "user_satisfaction_score"
        ],
        "business": [
            "queries_per_hour",
            "success_rate",
            "error_rate",
            "cost_per_query"
        ],
        "system": [
            "cpu_usage_percent",
            "memory_usage_percent",
            "queue_length",
            "concurrent_queries"
        ]
    }
    
    def __init__(self, alert_thresholds=None):
        self.metrics_history = defaultdict(list)
        self.alert_thresholds = alert_thresholds or self._default_thresholds()
        self.alert_manager = AlertManager()
        
    def record_metric(self, metric_category, metric_name, value, tags=None):
        """记录指标"""
        timestamp = datetime.now()
        
        entry = {
            "timestamp": timestamp,
            "value": value,
            "category": metric_category,
            "name": metric_name,
            "tags": tags or {}
        }
        
        self.metrics_history[(metric_category, metric_name)].append(entry)
        
        # 检查告警
        self._check_alerts(metric_category, metric_name, value, timestamp)
        
        # 保持历史长度
        history_key = (metric_category, metric_name)
        if len(self.metrics_history[history_key]) > 10000:
            self.metrics_history[history_key] = self.metrics_history[history_key][-10000:]
    
    def get_system_health_report(self, time_window_hours=24):
        """获取系统健康报告"""
        report = {
            "timestamp": datetime.now().isoformat(),
            "time_window_hours": time_window_hours,
            "overall_health": "healthy",
            "category_reports": {},
            "alerts": self.alert_manager.get_recent_alerts(time_window_hours),
            "recommendations": []
        }
        
        # 分析各分类指标
        for metric_category in self.METRICS.keys():
            category_report = self._analyze_category(metric_category, time_window_hours)
            report["category_reports"][metric_category] = category_report
        
        # 确定整体健康状态
        report["overall_health"] = self._determine_overall_health(report["category_reports"])
        
        # 生成优化建议
        report["recommendations"] = self._generate_recommendations(report["category_reports"])
        
        return report
```

---

## 📚 总结

高级RAG架构和编排是构建生产级RAG系统的关键。通过模块化设计、分层检索、图增强和自适应策略，可以创建高效、可靠、可扩展的RAG系统。智能编排技术则确保系统能够灵活应对各种查询需求和环境变化。

**核心要点**：
1. **模块化是基础**：确保系统的灵活性和可维护性
2. **分层检索提效率**：通过多级策略平衡精度和速度  
3. **图增强强推理**：利用知识图谱增强理解和推理能力
4. **自适应优体验**：根据环境和需求动态调整策略
5. **智能编排保可靠**：通过工作流管理确保系统稳定运行

**下一步**：将所学的高级架构和编排技术应用到实际项目中，通过持续监控和优化，构建真正高效可靠的RAG系统。