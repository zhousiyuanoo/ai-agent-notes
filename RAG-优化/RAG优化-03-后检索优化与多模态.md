---
tags:
  - RAG
  - 优化
  - 基础
---

# RAG优化-03: 后检索优化与多模态

## 📖 课程概述

本课程深入探讨RAG系统的后检索优化技术，重点介绍重排序（Reranking）方法和多模态RAG的实现。课程涵盖基于LLM、交叉编码器和学习的重排序技术，以及多模态检索、融合和生成策略，帮助构建更智能、更准确的RAG系统。

---

## 🔄 Reranking重排序

### 1. 重排序的重要性与挑战

#### 为什么需要重排序？

RAG系统中的初始检索（向量检索、关键词检索等）通常基于浅层相似度，存在以下局限性：

1. **语义理解不足**：向量检索基于嵌入相似度，可能忽略深层语义关联
2. **上下文缺失**：检索时未考虑查询的具体上下文和意图
3. **多模态信息忽略**：纯文本检索无法利用视觉、结构化等信息
4. **相关性细粒度不足**：粗粒度排序无法区分高度相似的候选文档

#### 重排序的核心目标

```python
class RerankingObjectives:
    """重排序的核心目标"""
    
    OBJECTIVES = {
        "relevance_accuracy": {
            "description": "提高检索结果与查询的相关性",
            "metrics": ["NDCG@k", "MAP", "MRR"],
            "importance": "high"
        },
        "diversity": {
            "description": "确保结果多样性，避免信息冗余",
            "metrics": ["Diversity@k", "Novelty@k"],
            "importance": "medium"
        },
        "freshness": {
            "description": "优先新鲜、时效性强的文档",
            "metrics": ["Time-weighted score"],
            "importance": "context_dependent"
        },
        "authority": {
            "description": "考虑来源权威性",
            "metrics": ["Authority score"],
            "importance": "domain_dependent"
        },
        "user_preference": {
            "description": "融入用户历史偏好",
            "metrics": ["Personalization score"],
            "importance": "high_for_personalized"
        }
    }
```

#### 重排序的挑战

| 挑战 | 描述 | 解决方案 |
|------|------|---------|
| **计算成本** | 重排序模型通常比初始检索更复杂 | 分层重排序、候选裁剪 |
| **延迟增加** | 额外的计算增加响应时间 | 异步处理、缓存、模型优化 |
| **质量评估** | 缺乏准确的标注数据 | 弱监督、主动学习、合成数据 |
| **多目标平衡** | 不同目标可能冲突 | 多目标优化、加权融合 |
| **领域适应性** | 通用模型在特定领域效果差 | 领域适配、微调 |

### 2. 基于LLM的重排序

#### LLM作为评估器的优势

1. **深度语义理解**：LLM能理解复杂语义和上下文
2. **多维度评估**：可同时评估相关性、准确性、完整性等
3. **零样本能力**：无需特定领域训练数据
4. **解释性**：可提供评估理由，增强可解释性

#### LLM重排序实现

```python
class LLMReranker:
    """基于LLM的重排序器"""
    
    def __init__(self, llm_model=None, ranking_strategy="pointwise"):
        self.llm = llm_model or self._load_default_llm()
        self.strategy = ranking_strategy
        
        # 缓存以提升性能
        self.cache = {}
        
    def rerank(self, query, candidate_documents, top_k=10):
        """重排序候选文档"""
        cache_key = f"{query}_{hash(str(candidate_documents))}"
        
        if cache_key in self.cache:
            return self.cache[cache_key]
        
        # 选择排序策略
        if self.strategy == "pointwise":
            ranked_docs = self._pointwise_rerank(query, candidate_documents, top_k)
        elif self.strategy == "pairwise":
            ranked_docs = self._pairwise_rerank(query, candidate_documents, top_k)
        elif self.strategy == "listwise":
            ranked_docs = self._listwise_rerank(query, candidate_documents, top_k)
        else:
            raise ValueError(f"未知的排序策略: {self.strategy}")
        
        # 缓存结果
        self.cache[cache_key] = ranked_docs
        
        return ranked_docs
    
    def _pointwise_rerank(self, query, documents, top_k):
        """逐点排序：独立评估每个文档"""
        import asyncio
        import concurrent.futures
        
        # 为每个文档生成评估提示
        prompts = []
        for doc in documents:
            prompt = self._create_pointwise_prompt(query, doc)
            prompts.append((doc, prompt))
        
        # 并行评估
        scores = []
        
        with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
            future_to_doc = {
                executor.submit(self._evaluate_with_llm, prompt): doc 
                for doc, prompt in prompts
            }
            
            for future in concurrent.futures.as_completed(future_to_doc):
                doc = future_to_doc[future]
                try:
                    score = future.result()
                    scores.append((doc, score))
                except Exception as e:
                    print(f"文档评估失败: {e}")
                    scores.append((doc, 0.0))
        
        # 按分数排序
        scores.sort(key=lambda x: x[1], reverse=True)
        
        return [doc for doc, score in scores[:top_k]]
    
    def _pairwise_rerank(self, query, documents, top_k):
        """成对排序：比较文档对"""
        # 使用锦标赛排序算法
        from functools import cmp_to_key
        
        def compare_docs(doc1, doc2):
            """比较两个文档"""
            prompt = self._create_pairwise_prompt(query, doc1, doc2)
            
            try:
                response = self.llm.invoke(prompt)
                choice = self._parse_pairwise_response(response)
                
                if choice == 1:
                    return -1  # doc1更好
                elif choice == 2:
                    return 1   # doc2更好
                else:
                    return 0   # 平局
            except Exception as e:
                print(f"成对比较失败: {e}")
                return 0
        
        # 排序
        sorted_docs = sorted(documents, key=cmp_to_key(compare_docs))
        
        return sorted_docs[:top_k]
    
    def _listwise_rerank(self, query, documents, top_k):
        """列表排序：整体评估文档列表"""
        # 生成包含所有文档的提示
        prompt = self._create_listwise_prompt(query, documents)
        
        try:
            response = self.llm.invoke(prompt)
            ranked_indices = self._parse_listwise_response(response, len(documents))
            
            # 按LLM的排序重新排列
            ranked_docs = [documents[i] for i in ranked_indices if i < len(documents)]
            
            # 如果LLM返回的排序不完整，补全剩余文档
            if len(ranked_docs) < len(documents):
                ranked_indices_set = set(ranked_indices)
                remaining_docs = [
                    doc for i, doc in enumerate(documents) 
                    if i not in ranked_indices_set
                ]
                ranked_docs.extend(remaining_docs)
            
            return ranked_docs[:top_k]
            
        except Exception as e:
            print(f"列表排序失败: {e}")
            # 失败时返回原始顺序
            return documents[:top_k]
    
    def _create_pointwise_prompt(self, query, document):
        """创建逐点评估提示"""
        content = document.get("content", "")[:2000]  # 限制长度
        
        prompt = f"""请评估以下文档与查询的相关性。

查询: {query}

文档内容:
{content}

请根据以下标准评估文档与查询的相关性：
1. 主题相关性 (0-10分)
2. 信息完整性 (0-10分)  
3. 时效性 (如果适用) (0-10分)
4. 可信度 (0-10分)

请以JSON格式返回评估结果，包含各项分数和总分（各项平均分）：
{{
  "topic_relevance": 分数,
  "information_completeness": 分数,
  "timeliness": 分数,
  "credibility": 分数,
  "total_score": 平均分数,
  "reason": "简要理由"
}}"""
        
        return prompt
    
    def _create_pairwise_prompt(self, query, doc1, doc2):
        """创建成对比较提示"""
        content1 = doc1.get("content", "")[:1000]
        content2 = doc2.get("content", "")[:1000]
        
        prompt = f"""请比较以下两个文档哪个与查询更相关。

查询: {query}

文档 A:
{content1}

文档 B:
{content2}

请根据以下标准选择更相关的文档：
1. 主题相关性
2. 信息价值
3. 回答查询的直接程度

请返回数字1（文档A更相关）或2（文档B更相关），如果两者同等相关返回0。
只返回数字，不要有其他内容。"""
        
        return prompt
    
    def _create_listwise_prompt(self, query, documents):
        """创建列表评估提示"""
        docs_text = ""
        for i, doc in enumerate(documents):
            content = doc.get("content", "")[:500]  # 每个文档取前500字符
            docs_text += f"文档{i+1}:\n{content}\n{'='*50}\n"
        
        prompt = f"""请将以下文档按照与查询的相关性从高到低排序。

查询: {query}

文档列表:
{docs_text}

请根据以下标准排序：
1. 与查询主题的直接相关性
2. 提供信息的准确性和完整性
3. 信息的时效性（如果查询涉及时间）
4. 来源的可信度

请返回排序后的文档编号列表（如 [3, 1, 2, ...]），最相关的在前。
只返回列表，不要有其他内容。"""
        
        return prompt
    
    def _evaluate_with_llm(self, prompt):
        """使用LLM评估"""
        try:
            response = self.llm.invoke(prompt)
            
            # 解析JSON响应
            import json
            import re
            
            # 提取JSON部分
            json_match = re.search(r'\{.*\}', response, re.DOTALL)
            if json_match:
                json_str = json_match.group()
                result = json.loads(json_str)
                return result.get("total_score", 0.0)
            else:
                # 尝试解析数字
                numbers = re.findall(r'\d+\.?\d*', response)
                if numbers:
                    return float(numbers[0])
                else:
                    return 0.0
                    
        except Exception as e:
            print(f"LLM评估失败: {e}")
            return 0.0
    
    def _parse_pairwise_response(self, response):
        """解析成对比较响应"""
        import re
        
        # 提取数字
        numbers = re.findall(r'\d+', response)
        if numbers:
            choice = int(numbers[0])
            if choice in [0, 1, 2]:
                return choice
        
        return 0  # 默认平局
    
    def _parse_listwise_response(self, response, n_docs):
        """解析列表排序响应"""
        import re
        import json
        
        # 尝试解析JSON列表
        try:
            # 查找类似[1, 2, 3]的模式
            list_match = re.search(r'\[.*\]', response)
            if list_match:
                list_str = list_match.group()
                indices = json.loads(list_str)
                
                # 验证索引范围
                valid_indices = []
                for idx in indices:
                    if isinstance(idx, int) and 1 <= idx <= n_docs:
                        valid_indices.append(idx - 1)  # 转换为0-based
                
                return valid_indices
        except:
            pass
        
        # 尝试解析纯数字列表
        numbers = re.findall(r'\d+', response)
        indices = []
        for num in numbers:
            idx = int(num)
            if 1 <= idx <= n_docs and idx - 1 not in indices:
                indices.append(idx - 1)
        
        return indices[:n_docs]  # 限制长度
    
    def _load_default_llm(self):
        """加载默认LLM"""
        from langchain.llms import OpenAI
        
        return OpenAI(
            model="gpt-4-turbo",
            temperature=0.1,  # 低温度以获得更确定的结果
            max_tokens=500
        )
```

#### LLM重排序优化技巧

```python
class LLMRerankingOptimizer:
    """LLM重排序优化器"""
    
    def __init__(self, reranker):
        self.reranker = reranker
        
    def optimize_reranking(self, query, documents, optimization_strategies=None):
        """优化重排序过程"""
        strategies = optimization_strategies or [
            "candidate_pruning",
            "prompt_optimization", 
            "batch_processing",
            "caching",
            "early_stopping"
        ]
        
        optimized_docs = documents
        
        for strategy in strategies:
            if strategy == "candidate_pruning":
                optimized_docs = self._prune_candidates(query, optimized_docs)
            elif strategy == "prompt_optimization":
                self._optimize_prompts(query, optimized_docs)
            elif strategy == "batch_processing":
                optimized_docs = self._batch_process(query, optimized_docs)
        
        return optimized_docs
    
    def _prune_candidates(self, query, documents, keep_ratio=0.5):
        """裁剪候选文档"""
        # 使用快速评估方法筛选
        if len(documents) <= 10:
            return documents
        
        # 基于简单启发式方法预筛选
        from sentence_transformers import SentenceTransformer
        import numpy as np
        
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        
        # 计算查询嵌入
        query_embedding = model.encode(query)
        
        # 计算文档嵌入相似度
        similarities = []
        for doc in documents:
            content = doc.get("content", "")
            if len(content) > 500:
                content = content[:500]
            
            doc_embedding = model.encode(content)
            similarity = self._cosine_similarity(query_embedding, doc_embedding)
            similarities.append(similarity)
        
        # 选择相似度最高的部分文档
        n_keep = max(10, int(len(documents) * keep_ratio))
        
        # 获取相似度最高的索引
        top_indices = np.argsort(similarities)[-n_keep:][::-1]
        
        return [documents[i] for i in top_indices]
    
    def _optimize_prompts(self, query, documents):
        """优化提示词"""
        # 分析查询复杂度，动态调整提示
        query_complexity = self._analyze_query_complexity(query)
        
        # 根据复杂度调整提示策略
        if query_complexity < 0.3:
            # 简单查询，使用简化提示
            self.reranker.strategy = "pointwise"
        elif query_complexity < 0.7:
            # 中等复杂度，使用成对比较
            self.reranker.strategy = "pairwise"
        else:
            # 复杂查询，使用列表排序
            self.reranker.strategy = "listwise"
    
    def _batch_process(self, query, documents):
        """批处理优化"""
        # 如果文档太多，分批处理
        batch_size = 20
        if len(documents) <= batch_size:
            return documents
        
        # 分批处理并合并结果
        all_ranked_docs = []
        
        for i in range(0, len(documents), batch_size):
            batch = documents[i:i+batch_size]
            ranked_batch = self.reranker.rerank(query, batch, top_k=len(batch))
            all_ranked_docs.extend(ranked_batch)
        
        # 对合并结果再次排序（可选）
        return all_ranked_docs
    
    def _analyze_query_complexity(self, query):
        """分析查询复杂度"""
        # 基于以下因素：
        # 1. 查询长度
        # 2. 实体数量
        # 3. 语法复杂度
        # 4. 语义模糊性
        
        complexity = 0.0
        
        # 长度因素
        length = len(query)
        if length > 50:
            complexity += 0.3
        elif length > 20:
            complexity += 0.2
        else:
            complexity += 0.1
        
        # 实体数量（简单实现）
        import jieba.posseg as pseg
        words = pseg.lcut(query)
        entity_count = sum(1 for word, flag in words if flag.startswith('n'))
        complexity += min(0.3, entity_count * 0.1)
        
        # 疑问词检测
        question_words = ["如何", "为什么", "怎么", "哪些", "什么时候"]
        has_question = any(word in query for word in question_words)
        if has_question:
            complexity += 0.2
        
        return min(complexity, 1.0)
```

### 3. 基于交叉编码器的重排序

#### 交叉编码器原理

交叉编码器（Cross-Encoder）同时编码查询和文档，计算它们之间的相关性分数。与双编码器（Bi-Encoder）相比：

- **双编码器**：分别编码查询和文档，计算向量相似度
  - 优点：检索快速，可预计算文档向量
  - 缺点：相关性评估较粗粒度
  
- **交叉编码器**：联合编码查询-文档对
  - 优点：相关性评估更准确
  - 缺点：计算成本高，无法预计算

#### 交叉编码器实现

```python
class CrossEncoderReranker:
    """基于交叉编码器的重排序器"""
    
    def __init__(self, model_name="cross-encoder/ms-marco-MiniLM-L-6-v2"):
        from sentence_transformers import CrossEncoder
        
        self.model = CrossEncoder(model_name)
        
        # 性能优化
        self.batch_size = 32
        self.cache = {}
        
    def rerank(self, query, candidate_documents, top_k=10):
        """重排序候选文档"""
        if not candidate_documents:
            return []
        
        # 准备查询-文档对
        pairs = []
        original_docs = []
        
        for doc in candidate_documents:
            content = self._prepare_content(doc)
            pairs.append([query, content])
            original_docs.append(doc)
        
        # 批量计算分数
        scores = self.model.predict(
            pairs, 
            batch_size=self.batch_size,
            show_progress_bar=False
        )
        
        # 关联文档和分数
        doc_scores = list(zip(original_docs, scores))
        
        # 按分数排序
        doc_scores.sort(key=lambda x: x[1], reverse=True)
        
        # 返回top-k
        return [doc for doc, score in doc_scores[:top_k]]
    
    def _prepare_content(self, document):
        """准备文档内容"""
        content = document.get("content", "")
        
        # 如果内容太长，截断
        max_length = 512
        if len(content) > max_length:
            # 智能截断：尝试保留完整段落
            paragraphs = content.split('\n')
            truncated = []
            current_length = 0
            
            for para in paragraphs:
                if current_length + len(para) <= max_length:
                    truncated.append(para)
                    current_length += len(para)
                else:
                    # 添加最后一个段落的部分
                    remaining = max_length - current_length
                    if remaining > 20:  # 至少保留20字符
                        truncated.append(para[:remaining] + "...")
                    break
            
            content = '\n'.join(truncated)
        
        return content
    
    def rerank_with_features(self, query, candidate_documents, feature_extractors=None):
        """带特征提取的重排序"""
        if not candidate_documents:
            return []
        
        feature_extractors = feature_extractors or [
            self._extract_semantic_features,
            self._extract_lexical_features,
            self._extract_structural_features
        ]
        
        # 提取特征
        features_list = []
        for doc in candidate_documents:
            features = {}
            for extractor in feature_extractors:
                features.update(extractor(query, doc))
            features_list.append(features)
        
        # 计算基础分数
        base_scores = self._compute_base_scores(query, candidate_documents)
        
        # 特征增强分数
        enhanced_scores = []
        for i, (base_score, features) in enumerate(zip(base_scores, features_list)):
            enhanced_score = self._enhance_with_features(base_score, features)
            enhanced_scores.append((candidate_documents[i], enhanced_score))
        
        # 排序
        enhanced_scores.sort(key=lambda x: x[1], reverse=True)
        
        return [doc for doc, score in enhanced_scores]
    
    def _extract_semantic_features(self, query, document):
        """提取语义特征"""
        features = {}
        
        # 主题一致性
        # 使用简单关键词重叠
        import jieba.analyse
        
        query_keywords = jieba.analyse.extract_tags(query, topK=10)
        content = document.get("content", "")[:1000]
        content_keywords = jieba.analyse.extract_tags(content, topK=20)
        
        overlap = len(set(query_keywords) & set(content_keywords))
        features["keyword_overlap"] = overlap / max(len(query_keywords), 1)
        
        return features
    
    def _extract_lexical_features(self, query, document):
        """提取词汇特征"""
        features = {}
        
        content = document.get("content", "")
        
        # 查询词在文档中的频率
        query_words = set(query.split())
        content_words = content.split()
        
        if content_words:
            match_count = sum(1 for word in content_words if word in query_words)
            features["query_term_frequency"] = match_count / len(content_words)
        
        # 文档长度特征
        features["doc_length_normalized"] = min(1.0, len(content) / 1000)
        
        return features
    
    def _extract_structural_features(self, query, document):
        """提取结构特征"""
        features = {}
        
        content = document.get("content", "")
        metadata = document.get("metadata", {})
        
        # 是否有标题结构
        lines = content.split('\n')
        has_headings = any(line.strip().endswith('：') or '#' in line for line in lines[:10])
        features["has_structure"] = 1.0 if has_headings else 0.0
        
        # 元数据质量
        metadata_score = 0.0
        if "author" in metadata:
            metadata_score += 0.3
        if "date" in metadata:
            metadata_score += 0.3
        if "source" in metadata:
            metadata_score += 0.4
        
        features["metadata_completeness"] = metadata_score
        
        return features
    
    def _compute_base_scores(self, query, documents):
        """计算基础分数"""
        pairs = []
        for doc in documents:
            content = self._prepare_content(doc)
            pairs.append([query, content])
        
        return self.model.predict(pairs, batch_size=self.batch_size)
    
    def _enhance_with_features(self, base_score, features):
        """用特征增强分数"""
        enhanced = base_score
        
        # 关键词重叠增强
        if "keyword_overlap" in features:
            overlap = features["keyword_overlap"]
            enhanced += overlap * 0.1
        
        # 结构特征增强
        if "has_structure" in features:
            has_structure = features["has_structure"]
            enhanced += has_structure * 0.05
        
        # 元数据完整性增强
        if "metadata_completeness" in features:
            metadata_score = features["metadata_completeness"]
            enhanced += metadata_score * 0.05
        
        return min(enhanced, 1.0)  # 确保不超过1
```

#### 高效交叉编码器策略

```python
class EfficientCrossEncoder:
    """高效交叉编码器实现"""
    
    def __init__(self, model_name=None, optimization_level="balanced"):
        self.optimization_level = optimization_level
        
        # 根据优化级别选择模型
        if model_name is None:
            model_name = self._select_model_by_optimization(optimization_level)
        
        from sentence_transformers import CrossEncoder
        self.model = CrossEncoder(model_name)
        
        # 优化配置
        self.config = self._get_optimization_config(optimization_level)
        
    def _select_model_by_optimization(self, optimization_level):
        """根据优化级别选择模型"""
        model_map = {
            "speed": "cross-encoder/ms-marco-TinyBERT-L-2",  # 最快
            "balanced": "cross-encoder/ms-marco-MiniLM-L-6-v2",  # 平衡
            "accuracy": "cross-encoder/ms-marco-MiniLM-L-12-v2",  # 最准确
            "multilingual": "cross-encoder/mmarco-mMiniLMv2-L12-H384-v1"  # 多语言
        }
        
        return model_map.get(optimization_level, "cross-encoder/ms-marco-MiniLM-L-6-v2")
    
    def _get_optimization_config(self, optimization_level):
        """获取优化配置"""
        configs = {
            "speed": {
                "batch_size": 64,
                "max_length": 128,
                "use_fp16": True,
                "candidate_pruning": True,
                "pruning_threshold": 0.3
            },
            "balanced": {
                "batch_size": 32,
                "max_length": 256,
                "use_fp16": True,
                "candidate_pruning": True,
                "pruning_threshold": 0.2
            },
            "accuracy": {
                "batch_size": 16,
                "max_length": 512,
                "use_fp16": False,
                "candidate_pruning": False,
                "pruning_threshold": 0.0
            }
        }
        
        return configs.get(optimization_level, configs["balanced"])
    
    def rerank(self, query, candidate_documents, top_k=10):
        """高效重排序"""
        if not candidate_documents:
            return []
        
        # 步骤1：候选裁剪（如果启用）
        if self.config["candidate_pruning"]:
            candidate_documents = self._prune_candidates(
                query, 
                candidate_documents,
                self.config["pruning_threshold"]
            )
        
        # 步骤2：准备输入
        prepared_docs = []
        pairs = []
        
        for doc in candidate_documents:
            content = self._prepare_content(
                doc, 
                max_length=self.config["max_length"]
            )
            prepared_docs.append(doc)
            pairs.append([query, content])
        
        # 步骤3：批量计算分数
        import torch
        
        # 启用混合精度（如果配置）
        if self.config["use_fp16"] and torch.cuda.is_available():
            with torch.cuda.amp.autocast():
                scores = self.model.predict(
                    pairs,
                    batch_size=self.config["batch_size"],
                    show_progress_bar=False,
                    convert_to_numpy=True
                )
        else:
            scores = self.model.predict(
                pairs,
                batch_size=self.config["batch_size"],
                show_progress_bar=False
            )
        
        # 步骤4：排序和返回
        doc_scores = list(zip(prepared_docs, scores))
        doc_scores.sort(key=lambda x: x[1], reverse=True)
        
        return [doc for doc, score in doc_scores[:top_k]]
    
    def _prune_candidates(self, query, documents, threshold):
        """裁剪候选文档"""
        if len(documents) <= 10:
            return documents
        
        # 使用快速双编码器预筛选
        from sentence_transformers import SentenceTransformer
        
        # 加载轻量级双编码器
        bi_encoder = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        
        # 编码查询
        query_embedding = bi_encoder.encode(query)
        
        # 编码文档（使用内容开头）
        doc_embeddings = []
        valid_docs = []
        
        for doc in documents:
            content = doc.get("content", "")
            if content:
                # 只取前200字符以加速
                preview = content[:200]
                embedding = bi_encoder.encode(preview)
                doc_embeddings.append(embedding)
                valid_docs.append(doc)
        
        if not doc_embeddings:
            return documents
        
        # 计算相似度
        from sklearn.metrics.pairwise import cosine_similarity
        import numpy as np
        
        similarities = cosine_similarity(
            [query_embedding],
            doc_embeddings
        )[0]
        
        # 选择高于阈值的文档
        indices = np.where(similarities >= threshold)[0]
        
        if len(indices) > 0:
            return [valid_docs[i] for i in indices]
        else:
            # 如果没有高于阈值的，返回相似度最高的10个
            top_indices = np.argsort(similarities)[-10:][::-1]
            return [valid_docs[i] for i in top_indices]
    
    def _prepare_content(self, document, max_length=256):
        """准备文档内容（智能截断）"""
        content = document.get("content", "")
        
        if len(content) <= max_length:
            return content
        
        # 智能截断策略
        # 1. 首先尝试保留开头（通常包含摘要）
        if len(content[:max_length]) >= max_length * 0.8:
            return content[:max_length]
        
        # 2. 提取关键句子
        key_sentences = self._extract_key_sentences(content, max_length)
        if key_sentences:
            return key_sentences
        
        # 3. 回退到简单截断
        return content[:max_length]
    
    def _extract_key_sentences(self, content, max_length):
        """提取关键句子"""
        import re
        
        # 分割句子（简单中文句子分割）
        sentences = re.split(r'[。！？!?]', content)
        sentences = [s.strip() for s in sentences if s.strip()]
        
        if not sentences:
            return ""
        
        # 简单关键词提取（基于词频）
        from collections import Counter
        import jieba
        
        all_words = []
        for sent in sentences:
            words = jieba.lcut(sent)
            all_words.extend([w for w in words if len(w) > 1])
        
        word_freq = Counter(all_words)
        
        # 选择包含高频词的句子
        selected_sentences = []
        current_length = 0
        
        for sent in sentences:
            if current_length >= max_length:
                break
            
            # 计算句子得分（基于高频词）
            words = jieba.lcut(sent)
            score = sum(word_freq.get(w, 0) for w in words if len(w) > 1)
            
            sent_length = len(sent)
            if current_length + sent_length <= max_length:
                selected_sentences.append((sent, score))
                current_length += sent_length
            elif not selected_sentences:
                # 如果第一个句子就太长，截断它
                selected_sentences.append((sent[:max_length], score))
                break
        
        # 按分数排序
        selected_sentences.sort(key=lambda x: x[1], reverse=True)
        
        # 拼接
        result = "".join([s[0] + "。" for s in selected_sentences])
        return result[:max_length]
```

### 4. 基于学习的重排序

#### 学习排序（Learning to Rank）

学习排序使用机器学习算法学习文档排序函数，通常分为三类：

1. **Pointwise**：将排序问题转化为回归或分类问题
2. **Pairwise**：学习文档对的相对顺序
3. **Listwise**：直接优化整个排序列表的质量

#### LambdaMART实现

```python
class LearningToRankReranker:
    """学习排序重排序器"""
    
    def __init__(self, model_type="lambdamart", feature_extractors=None):
        self.model_type = model_type
        self.feature_extractors = feature_extractors or self._get_default_feature_extractors()
        
        # 初始化模型
        self.model = self._init_model()
        
        # 特征重要性记录
        self.feature_importance = {}
        
    def _init_model(self):
        """初始化排序模型"""
        if self.model_type == "lambdamart":
            try:
                import lightgbm as lgb
                
                params = {
                    'objective': 'lambdarank',
                    'metric': 'ndcg',
                    'ndcg_eval_at': [5, 10],
                    'boosting_type': 'gbdt',
                    'num_leaves': 31,
                    'learning_rate': 0.05,
                    'feature_fraction': 0.9,
                    'bagging_fraction': 0.8,
                    'bagging_freq': 5,
                    'verbose': 0,
                    'num_threads': 4
                }
                
                return lgb.LGBMRanker(**params)
                
            except ImportError:
                print("LightGBM未安装，使用线性模型")
                return self._init_linear_model()
        
        elif self.model_type == "linear":
            return self._init_linear_model()
        
        elif self.model_type == "neural":
            return self._init_neural_model()
        
        else:
            raise ValueError(f"未知的模型类型: {self.model_type}")
    
    def _init_linear_model(self):
        """初始化线性模型"""
        from sklearn.linear_model import LogisticRegression
        
        return LogisticRegression(
            solver='liblinear',
            max_iter=1000,
            random_state=42
        )
    
    def _init_neural_model(self):
        """初始化神经网络模型"""
        try:
            import torch
            import torch.nn as nn
            
            class NeuralRanker(nn.Module):
                def __init__(self, input_dim, hidden_dims=[256, 128, 64]):
                    super().__init__()
                    
                    layers = []
                    prev_dim = input_dim
                    
                    for hidden_dim in hidden_dims:
                        layers.append(nn.Linear(prev_dim, hidden_dim))
                        layers.append(nn.ReLU())
                        layers.append(nn.Dropout(0.2))
                        prev_dim = hidden_dim
                    
                    layers.append(nn.Linear(prev_dim, 1))
                    
                    self.network = nn.Sequential(*layers)
                
                def forward(self, x):
                    return self.network(x)
            
            # 延迟创建，因为需要知道特征维度
            return NeuralRanker
            
        except ImportError:
            print("PyTorch未安装，使用线性模型")
            return self._init_linear_model()
    
    def _get_default_feature_extractors(self):
        """获取默认特征提取器"""
        return {
            "semantic": self._extract_semantic_features,
            "lexical": self._extract_lexical_features,
            "statistical": self._extract_statistical_features,
            "metadata": self._extract_metadata_features,
            "contextual": self._extract_contextual_features
        }
    
    def extract_features(self, query, document, query_group=None):
        """提取特征向量"""
        features = {}
        
        for feature_name, extractor in self.feature_extractors.items():
            try:
                feature_values = extractor(query, document, query_group)
                features.update(feature_values)
            except Exception as e:
                print(f"特征提取器 {feature_name} 失败: {e}")
                continue
        
        return features
    
    def _extract_semantic_features(self, query, document, query_group=None):
        """提取语义特征"""
        features = {}
        
        # 使用句子Transformer计算语义相似度
        try:
            from sentence_transformers import SentenceTransformer
            
            model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
            
            query_embedding = model.encode(query)
            content = document.get("content", "")[:500]
            doc_embedding = model.encode(content)
            
            # 计算余弦相似度
            similarity = self._cosine_similarity(query_embedding, doc_embedding)
            features["semantic_similarity"] = similarity
            
        except ImportError:
            # 回退到简单特征
            pass
        
        return features
    
    def _extract_lexical_features(self, query, document, query_group=None):
        """提取词汇特征"""
        features = {}
        
        content = document.get("content", "")
        
        # BM25特征（简化版）
        query_terms = set(query.split())
        content_terms = content.split()
        
        if content_terms:
            # 词频特征
            term_frequencies = []
            for term in query_terms:
                if term:
                    freq = content_terms.count(term)
                    term_frequencies.append(freq)
            
            if term_frequencies:
                features["avg_term_frequency"] = sum(term_frequencies) / len(term_frequencies)
                features["max_term_frequency"] = max(term_frequencies)
        
        # 文档长度特征
        features["doc_length"] = len(content)
        features["doc_length_log"] = np.log1p(len(content))
        
        return features
    
    def _extract_statistical_features(self, query, document, query_group=None):
        """提取统计特征"""
        features = {}
        
        content = document.get("content", "")
        
        # 可读性特征（简化）
        sentences = content.split('。')
        words = content.split()
        
        if sentences and words:
            features["avg_sentence_length"] = len(words) / len(sentences)
        
        # 词汇多样性
        unique_words = set(words)
        if words:
            features["lexical_diversity"] = len(unique_words) / len(words)
        
        # 信息密度（基于实词比例）
        import jieba.posseg as pseg
        words_pos = pseg.lcut(content[:500])  # 只分析前500字
        content_words = sum(1 for w, pos in words_pos if pos.startswith('n') or pos.startswith('v'))
        if words_pos:
            features["content_word_ratio"] = content_words / len(words_pos)
        
        return features
    
    def _extract_metadata_features(self, query, document, query_group=None):
        """提取元数据特征"""
        features = {}
        metadata = document.get("metadata", {})
        
        # 来源权威性
        source = metadata.get("source", "")
        source_authority = self._get_source_authority(source)
        features["source_authority"] = source_authority
        
        # 新鲜度
        date_str = metadata.get("date", metadata.get("timestamp", ""))
        if date_str:
            try:
                from datetime import datetime
                doc_date = datetime.fromisoformat(date_str.replace('Z', '+00:00'))
                now = datetime.now()
                
                # 计算天数差异
                days_diff = (now - doc_date).days
                features["recency"] = 1.0 / (1.0 + days_diff / 365)  # 年衰减
                
            except:
                features["recency"] = 0.5
        
        # 文档类型
        doc_type = metadata.get("type", "unknown")
        features[f"doc_type_{doc_type}"] = 1.0
        
        return features
    
    def _extract_contextual_features(self, query, document, query_group=None):
        """提取上下文特征"""
        features = {}
        
        # 查询组特征（如果提供）
        if query_group is not None:
            # 文档在组内的相对特征
            features["query_group_size"] = query_group.get("size", 1)
            
            # 与组内平均特征的对比
            group_avg_features = query_group.get("avg_features", {})
            if group_avg_features:
                current_features = self.extract_features(query, document)
                
                for feat_name, group_avg in group_avg_features.items():
                    if feat_name in current_features:
                        current_val = current_features[feat_name]
                        # 相对差异
                        if group_avg != 0:
                            features[f"relative_{feat_name}"] = current_val / group_avg
        
        return features
    
    def _get_source_authority(self, source):
        """获取来源权威性分数"""
        # 简单实现，实际中需要更复杂的逻辑
        authority_scores = {
            "学术期刊": 1.0,
            "政府网站": 0.9,
            "知名媒体": 0.8,
            "企业官网": 0.7,
            "个人博客": 0.4,
            "论坛": 0.3,
            "unknown": 0.5
        }
        
        for key, score in authority_scores.items():
            if key in source:
                return score
        
        return 0.5
    
    def train(self, training_data, validation_data=None):
        """训练排序模型"""
        # 准备训练数据
        X_train, y_train, query_groups_train = self._prepare_training_data(training_data)
        
        if self.model_type == "lambdamart":
            # LightGBM训练
            train_data = lgb.Dataset(
                X_train, 
                label=y_train,
                group=query_groups_train
            )
            
            if validation_data:
                X_val, y_val, query_groups_val = self._prepare_training_data(validation_data)
                val_data = lgb.Dataset(
                    X_val,
                    label=y_val,
                    group=query_groups_val,
                    reference=train_data
                )
                
                self.model.fit(
                    X_train, y_train,
                    eval_set=[(X_val, y_val)],
                    group=query_groups_train,
                    eval_group=[query_groups_val],
                    callbacks=[lgb.early_stopping(10)]
                )
            else:
                self.model.fit(X_train, y_train, group=query_groups_train)
        
        elif self.model_type == "linear":
            # 线性模型训练
            self.model.fit(X_train, y_train)
        
        elif self.model_type == "neural":
            # 神经网络训练
            self._train_neural_model(X_train, y_train, query_groups_train, validation_data)
        
        # 记录特征重要性
        self._record_feature_importance(X_train)
    
    def _prepare_training_data(self, data):
        """准备训练数据"""
        X = []  # 特征
        y = []  # 标签（相关性分数）
        query_groups = []  # 查询组大小
        
        current_query = None
        current_group_size = 0
        
        for item in data:
            query = item["query"]
            document = item["document"]
            relevance = item.get("relevance", 0)  # 0-4, 4表示最相关
            
            # 提取特征
            features = self.extract_features(query, document)
            
            # 转换为向量（确保顺序一致）
            feature_vector = []
            for feat_name in sorted(features.keys()):
                feature_vector.append(features[feat_name])
            
            X.append(feature_vector)
            y.append(relevance)
            
            # 处理查询组
            if query != current_query:
                if current_group_size > 0:
                    query_groups.append(current_group_size)
                current_query = query
                current_group_size = 1
            else:
                current_group_size += 1
        
        # 添加最后一个组
        if current_group_size > 0:
            query_groups.append(current_group_size)
        
        return np.array(X), np.array(y), query_groups
    
    def _train_neural_model(self, X_train, y_train, query_groups_train, validation_data):
        """训练神经网络模型"""
        import torch
        import torch.nn as nn
        import torch.optim as optim
        from torch.utils.data import DataLoader, TensorDataset
        
        # 创建模型实例
        input_dim = X_train.shape[1]
        model_class = self.model
        self.model = model_class(input_dim)
        
        # 转换为PyTorch张量
        X_tensor = torch.FloatTensor(X_train)
        y_tensor = torch.FloatTensor(y_train).view(-1, 1)
        
        # 创建数据集
        dataset = TensorDataset(X_tensor, y_tensor)
        dataloader = DataLoader(dataset, batch_size=32, shuffle=True)
        
        # 训练配置
        criterion = nn.MSELoss()
        optimizer = optim.Adam(self.model.parameters(), lr=0.001)
        
        # 训练循环
        n_epochs = 50
        for epoch in range(n_epochs):
            self.model.train()
            epoch_loss = 0.0
            
            for batch_X, batch_y in dataloader:
                optimizer.zero_grad()
                
                predictions = self.model(batch_X)
                loss = criterion(predictions, batch_y)
                
                loss.backward()
                optimizer.step()
                
                epoch_loss += loss.item()
            
            # 每10个epoch打印损失
            if (epoch + 1) % 10 == 0:
                print(f"Epoch {epoch+1}/{n_epochs}, Loss: {epoch_loss/len(dataloader):.4f}")
    
    def _record_feature_importance(self, X_train):
        """记录特征重要性"""
        if hasattr(self.model, 'feature_importances_'):
            importances = self.model.feature_importances_
            
            # 假设特征名称按字母顺序排序
            feature_names = sorted(list(self.extract_features("test", {"content": "test"}).keys()))
            
            for i, (name, importance) in enumerate(zip(feature_names, importances)):
                self.feature_importance[name] = importance
    
    def predict_relevance(self, query, document):
        """预测文档相关性"""
        # 提取特征
        features = self.extract_features(query, document)
        
        # 转换为向量（与训练时相同的顺序）
        feature_vector = []
        for feat_name in sorted(features.keys()):
            feature_vector.append(features[feat_name])
        
        # 预测
        if self.model_type == "neural":
            import torch
            with torch.no_grad():
                self.model.eval()
                X_tensor = torch.FloatTensor([feature_vector])
                prediction = self.model(X_tensor).item()
        else:
            prediction = self.model.predict([feature_vector])[0]
        
        return prediction
    
    def rerank(self, query, candidate_documents, top_k=10):
        """重排序候选文档"""
        if not candidate_documents:
            return []
        
        # 为每个文档预测相关性
        scored_docs = []
        for doc in candidate_documents:
            score = self.predict_relevance(query, doc)
            scored_docs.append((doc, score))
        
        # 按分数排序
        scored_docs.sort(key=lambda x: x[1], reverse=True)
        
        return [doc for doc, score in scored_docs[:top_k]]
```

---

## 🖼️ 多模态RAG

### 1. 多模态RAG架构

#### 多模态RAG的优势

1. **信息互补**：文本、图像、音频等模态提供互补信息
2. **理解深度**：多模态信息增强对复杂内容的理解
3. **用户体验**：支持更自然的 multimodal 查询
4. **应用扩展**：适用于更多场景（医学影像、产品搜索等）

#### 多模态RAG架构设计

```python
class MultimodalRAGSystem:
    """多模态RAG系统"""
    
    def __init__(self, modality_encoders=None, fusion_strategy="late"):
        # 模态编码器
        self.encoders = modality_encoders or {
            "text": self._init_text_encoder(),
            "image": self._init_image_encoder(),
            "audio": self._init_audio_encoder(),
            "video": self._init_video_encoder()
        }
        
        # 融合策略
        self.fusion_strategy = fusion_strategy
        
        # 多模态检索器
        self.retriever = MultimodalRetriever(self.encoders)
        
        # 多模态生成器
        self.generator = MultimodalGenerator()
    
    def _init_text_encoder(self):
        """初始化文本编码器"""
        from sentence_transformers import SentenceTransformer
        
        return {
            "model": SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2'),
            "type": "embedding"
        }
    
    def _init_image_encoder(self):
        """初始化图像编码器"""
        try:
            from transformers import CLIPModel, CLIPProcessor
            
            model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32")
            processor = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch32")
            
            return {
                "model": model,
                "processor": processor,
                "type": "clip"
            }
        except ImportError:
            print("CLIP未安装，图像编码器不可用")
            return None
    
    def _init_audio_encoder(self):
        """初始化音频编码器"""
        # 使用Whisper或类似模型
        return {
            "type": "whisper",
            "available": False  # 简化实现
        }
    
    def _init_video_encoder(self):
        """初始化视频编码器"""
        # 视频可以分解为图像帧+音频
        return {
            "type": "composite",
            "image_encoder": self._init_image_encoder(),
            "audio_encoder": self._init_audio_encoder()
        }
    
    def process_query(self, query, modality="multimodal"):
        """处理多模态查询"""
        # 分析查询模态
        query_modality = self._detect_query_modality(query)
        
        # 编码查询
        query_embedding = self._encode_query(query, query_modality)
        
        # 检索多模态文档
        retrieved_docs = self.retriever.retrieve(query_embedding, modality)
        
        # 融合多模态信息
        fused_context = self._fuse_modalities(retrieved_docs)
        
        # 生成回答
        response = self.generator.generate(query, fused_context)
        
        return response
    
    def _detect_query_modality(self, query):
        """检测查询模态"""
        # query可以是文本、图像路径、音频路径等
        if isinstance(query, str):
            # 检查是否是文件路径
            import os
            if os.path.exists(query):
                # 根据文件扩展名判断模态
                ext = os.path.splitext(query)[1].lower()
                
                image_exts = ['.jpg', '.jpeg', '.png', '.gif', '.bmp']
                audio_exts = ['.mp3', '.wav', '.flac', '.m4a']
                video_exts = ['.mp4', '.avi', '.mov', '.mkv']
                
                if ext in image_exts:
                    return "image"
                elif ext in audio_exts:
                    return "audio"
                elif ext in video_exts:
                    return "video"
            
            # 文本查询
            return "text"
        
        # 如果是字典，可能包含多模态信息
        elif isinstance(query, dict):
            modalities = []
            if "text" in query:
                modalities.append("text")
            if "image" in query:
                modalities.append("image")
            if "audio" in query:
                modalities.append("audio")
            
            return "multimodal" if len(modalities) > 1 else modalities[0] if modalities else "text"
        
        return "text"
    
    def _encode_query(self, query, modality):
        """编码查询"""
        if modality == "text":
            return self._encode_text(query)
        
        elif modality == "image":
            return self._encode_image(query)
        
        elif modality == "multimodal":
            # 多模态查询，分别编码各模态
            embeddings = {}
            
            if isinstance(query, dict):
                for mod, content in query.items():
                    if mod == "text":
                        embeddings["text"] = self._encode_text(content)
                    elif mod == "image":
                        embeddings["image"] = self._encode_image(content)
                    # 可以扩展其他模态
            
            return embeddings
        
        else:
            raise ValueError(f"不支持的模态: {modality}")
    
    def _encode_text(self, text):
        """编码文本"""
        encoder = self.encoders.get("text")
        if encoder:
            return encoder["model"].encode(text)
        return None
    
    def _encode_image(self, image_path):
        """编码图像"""
        encoder = self.encoders.get("image")
        if encoder:
            import torch
            from PIL import Image
            
            # 加载图像
            image = Image.open(image_path)
            
            # 处理图像
            inputs = encoder["processor"](
                images=image, 
                return_tensors="pt"
            )
            
            # 编码
            with torch.no_grad():
                image_features = encoder["model"].get_image_features(**inputs)
            
            return image_features.squeeze().cpu().numpy()
        
        return None
    
    def _fuse_modalities(self, documents, strategy=None):
        """融合多模态信息"""
        strategy = strategy or self.fusion_strategy
        
        if strategy == "early":
            return self._early_fusion(documents)
        elif strategy == "late":
            return self._late_fusion(documents)
        elif strategy == "hybrid":
            return self._hybrid_fusion(documents)
        else:
            raise ValueError(f"未知的融合策略: {strategy}")
    
    def _early_fusion(self, documents):
        """早期融合：在特征层面融合"""
        fused_features = {}
        
        for doc in documents:
            for modality, features in doc.get("embeddings", {}).items():
                if modality not in fused_features:
                    fused_features[modality] = []
                fused_features[modality].append(features)
        
        # 对每个模态的特征进行聚合
        aggregated = {}
        for modality, feature_list in fused_features.items():
            if feature_list:
                # 简单平均
                import numpy as np
                aggregated[modality] = np.mean(feature_list, axis=0)
        
        return {"embeddings": aggregated, "documents": documents}
    
    def _late_fusion(self, documents):
        """晚期融合：在决策层面融合"""
        # 分别处理各模态，最后融合结果
        modality_results = {}
        
        for doc in documents:
            modalities = doc.get("modalities", [])
            
            for modality in modalities:
                if modality not in modality_results:
                    modality_results[modality] = []
                modality_results[modality].append(doc)
        
        # 对每个模态的结果进行加权融合
        fused_result = {
            "documents": documents,
            "modality_scores": {}
        }
        
        # 简单的加权融合
        modality_weights = {
            "text": 0.5,
            "image": 0.3,
            "audio": 0.1,
            "video": 0.1
        }
        
        for modality, docs in modality_results.items():
            weight = modality_weights.get(modality, 0.1)
            fused_result["modality_scores"][modality] = {
                "weight": weight,
                "document_count": len(docs)
            }
        
        return fused_result
    
    def _hybrid_fusion(self, documents):
        """混合融合：结合早期和晚期融合"""
        # 先进行早期融合得到特征
        early_fused = self._early_fusion(documents)
        
        # 再进行晚期融合决策
        late_fused = self._late_fusion(documents)
        
        # 结合两者
        return {
            "embeddings": early_fused.get("embeddings", {}),
            "documents": documents,
            "modality_info": late_fused.get("modality_scores", {})
        }
```

### 2. 多模态检索

#### 跨模态检索

```python
class MultimodalRetriever:
    """多模态检索器"""
    
    def __init__(self, encoders, retrieval_strategy="cross_modal"):
        self.encoders = encoders
        self.strategy = retrieval_strategy
        
        # 多模态索引
        self.indices = {
            "text": None,
            "image": None,
            "audio": None,
            "multimodal": None
        }
        
        # 缓存
        self.cache = {}
    
    def build_index(self, multimodal_documents):
        """构建多模态索引"""
        print("构建多模态索引...")
        
        # 分别构建各模态索引
        for modality in ["text", "image", "audio"]:
            if self.encoders.get(modality):
                modality_docs = [
                    doc for doc in multimodal_documents 
                    if modality in doc.get("modalities", [])
                ]
                
                if modality_docs:
                    self._build_modality_index(modality, modality_docs)
        
        # 构建跨模态索引
        self._build_cross_modal_index(multimodal_documents)
        
        print("索引构建完成")
    
    def _build_modality_index(self, modality, documents):
        """构建单模态索引"""
        encoder = self.encoders.get(modality)
        if not encoder:
            return
        
        print(f"构建{modality}模态索引，共{len(documents)}个文档")
        
        # 提取特征
        features = []
        doc_ids = []
        
        for doc in documents:
            doc_id = doc.get("id", hash(str(doc)))
            content = doc.get(modality, "")
            
            if content:
                # 编码内容
                if modality == "text":
                    embedding = encoder["model"].encode(content)
                elif modality == "image":
                    # 图像需要特殊处理
                    embedding = self._encode_image_content(content, encoder)
                else:
                    continue
                
                features.append(embedding)
                doc_ids.append(doc_id)
        
        if features:
            # 创建向量索引（使用FAISS）
            try:
                import faiss
                import numpy as np
                
                features_array = np.array(features).astype('float32')
                dimension = features_array.shape[1]
                
                # 创建索引
                index = faiss.IndexFlatIP(dimension)  # 内积相似度
                index.add(features_array)
                
                # 存储索引
                self.indices[modality] = {
                    "index": index,
                    "doc_ids": doc_ids,
                    "dimension": dimension
                }
                
                print(f"{modality}索引构建完成，维度: {dimension}")
                
            except ImportError:
                print("FAISS未安装，使用简单索引")
                self.indices[modality] = {
                    "features": features,
                    "doc_ids": doc_ids
                }
    
    def _encode_image_content(self, image_content, encoder):
        """编码图像内容"""
        # image_content可以是路径或图像数据
        try:
            import torch
            from PIL import Image
            import io
            
            if isinstance(image_content, str):
                # 文件路径
                image = Image.open(image_content)
            else:
                # 图像数据
                image = Image.open(io.BytesIO(image_content))
            
            # 处理图像
            inputs = encoder["processor"](
                images=image, 
                return_tensors="pt"
            )
            
            # 编码
            with torch.no_grad():
                features = encoder["model"].get_image_features(**inputs)
            
            return features.squeeze().cpu().numpy()
            
        except Exception as e:
            print(f"图像编码失败: {e}")
            return None
    
    def _build_cross_modal_index(self, documents):
        """构建跨模态索引"""
        print("构建跨模态索引...")
        
        # 跨模态索引存储文档的多模态特征
        cross_modal_features = []
        doc_ids = []
        
        for doc in documents:
            doc_id = doc.get("id", hash(str(doc)))
            modalities = doc.get("modalities", [])
            
            # 提取所有可用模态的特征
            modality_features = {}
            
            for modality in modalities:
                if modality in self.encoders:
                    content = doc.get(modality, "")
                    if content:
                        if modality == "text":
                            embedding = self.encoders["text"]["model"].encode(content)
                        elif modality == "image":
                            embedding = self._encode_image_content(content, self.encoders["image"])
                        else:
                            continue
                        
                        if embedding is not None:
                            modality_features[modality] = embedding
            
            # 如果有多个模态，融合特征
            if len(modality_features) > 0:
                # 简单拼接特征
                fused_feature = self._fuse_modality_features(modality_features)
                cross_modal_features.append(fused_feature)
                doc_ids.append(doc_id)
        
        if cross_modal_features:
            try:
                import faiss
                import numpy as np
                
                features_array = np.array(cross_modal_features).astype('float32')
                dimension = features_array.shape[1]
                
                index = faiss.IndexFlatIP(dimension)
                index.add(features_array)
                
                self.indices["multimodal"] = {
                    "index": index,
                    "doc_ids": doc_ids,
                    "dimension": dimension,
                    "feature_type": "fused"
                }
                
                print(f"跨模态索引构建完成，维度: {dimension}")
                
            except ImportError:
                self.indices["multimodal"] = {
                    "features": cross_modal_features,
                    "doc_ids": doc_ids
                }
    
    def _fuse_modality_features(self, modality_features):
        """融合多模态特征"""
        # 简单拼接策略
        fused = []
        
        # 确保顺序一致
        for modality in ["text", "image", "audio"]:
            if modality in modality_features:
                features = modality_features[modality]
                if isinstance(features, np.ndarray):
                    fused.extend(features.flatten())
        
        return np.array(fused)
    
    def retrieve(self, query_embedding, target_modality="multimodal", top_k=10):
        """多模态检索"""
        if target_modality not in self.indices or self.indices[target_modality] is None:
            print(f"{target_modality}索引不可用")
            return []
        
        index_data = self.indices[target_modality]
        
        # 检查缓存
        cache_key = f"{hash(str(query_embedding))}_{target_modality}_{top_k}"
        if cache_key in self.cache:
            return self.cache[cache_key]
        
        # 执行检索
        if "index" in index_data:
            # 使用FAISS索引
            import faiss
            import numpy as np
            
            if isinstance(query_embedding, dict):
                # 多模态查询，需要融合
                query_vector = self._fuse_modality_features(query_embedding)
            else:
                query_vector = query_embedding
            
            # 确保形状正确
            if len(query_vector.shape) == 1:
                query_vector = query_vector.reshape(1, -1)
            
            query_vector = query_vector.astype('float32')
            
            # 检索
            distances, indices = index_data["index"].search(query_vector, top_k)
            
            # 获取文档ID
            doc_ids = []
            for idx in indices[0]:
                if idx < len(index_data["doc_ids"]):
                    doc_ids.append(index_data["doc_ids"][idx])
            
        else:
            # 使用简单线性搜索
            doc_ids = self._linear_search(query_embedding, index_data, top_k)
        
        # 缓存结果
        self.cache[cache_key] = doc_ids
        
        return doc_ids
    
    def _linear_search(self, query_embedding, index_data, top_k):
        """线性搜索（用于没有FAISS的情况）"""
        features = index_data["features"]
        doc_ids = index_data["doc_ids"]
        
        if not features:
            return []
        
        # 计算相似度
        similarities = []
        
        for i, feat in enumerate(features):
            similarity = self._cosine_similarity(query_embedding, feat)
            similarities.append((doc_ids[i], similarity))
        
        # 按相似度排序
        similarities.sort(key=lambda x: x[1], reverse=True)
        
        return [doc_id for doc_id, _ in similarities[:top_k]]
    
    def cross_modal_retrieve(self, query_modality, query_content, target_modality, top_k=10):
        """跨模态检索（如图像检索文本）"""
        # 编码查询
        if query_modality == "text":
            query_embedding = self.encoders["text"]["model"].encode(query_content)
        elif query_modality == "image":
            query_embedding = self._encode_image_content(query_content, self.encoders["image"])
        else:
            raise ValueError(f"不支持的查询模态: {query_modality}")
        
        # 如果目标模态有直接索引，使用它
        if target_modality in self.indices and self.indices[target_modality]:
            return self.retrieve(query_embedding, target_modality, top_k)
        
        # 否则使用跨模态索引
        return self.retrieve(query_embedding, "multimodal", top_k)
```

### 3. 多模态融合与生成

#### 多模态信息融合

```python
class MultimodalFusion:
    """多模态信息融合"""
    
    def __init__(self, fusion_method="attention"):
        self.fusion_method = fusion_method
        
    def fuse(self, modality_data, query=None):
        """融合多模态数据"""
        if self.fusion_method == "concatenation":
            return self._concatenate_fusion(modality_data)
        elif self.fusion_method == "attention":
            return self._attention_fusion(modality_data, query)
        elif self.fusion_method == "transformer":
            return self._transformer_fusion(modality_data)
        elif self.fusion_method == "learned":
            return self._learned_fusion(modality_data)
        else:
            raise ValueError(f"未知的融合方法: {self.fusion_method}")
    
    def _concatenate_fusion(self, modality_data):
        """拼接融合：简单拼接各模态特征"""
        fused_features = []
        
        for modality, data in modality_data.items():
            if isinstance(data, dict) and "embedding" in data:
                features = data["embedding"]
                fused_features.append(features.flatten())
            elif isinstance(data, np.ndarray):
                fused_features.append(data.flatten())
        
        if fused_features:
            return np.concatenate(fused_features)
        
        return None
    
    def _attention_fusion(self, modality_data, query=None):
        """注意力融合：基于注意力的加权融合"""
        import torch
        import torch.nn as nn
        import torch.nn.functional as F
        
        # 提取各模态特征
        modality_features = {}
        for modality, data in modality_data.items():
            if isinstance(data, dict) and "embedding" in data:
                features = data["embedding"]
                if isinstance(features, np.ndarray):
                    modality_features[modality] = torch.FloatTensor(features)
            elif isinstance(data, np.ndarray):
                modality_features[modality] = torch.FloatTensor(data)
        
        if not modality_features:
            return None
        
        # 如果有查询，计算查询相关的注意力
        if query is not None:
            # 编码查询
            query_embedding = torch.FloatTensor(query) if isinstance(query, np.ndarray) else query
            
            # 计算注意力权重
            attention_weights = {}
            total_weight = 0
            
            for modality, features in modality_features.items():
                # 计算查询和特征的相似度作为注意力权重
                if len(features.shape) > 1:
                    features = features.mean(dim=0)  # 平均池化
                
                similarity = F.cosine_similarity(
                    query_embedding.unsqueeze(0),
                    features.unsqueeze(0)
                ).item()
                
                attention_weights[modality] = similarity
                total_weight += similarity
            
            # 归一化权重
            if total_weight > 0:
                for modality in attention_weights:
                    attention_weights[modality] /= total_weight
            else:
                # 平均权重
                for modality in attention_weights:
                    attention_weights[modality] = 1.0 / len(attention_weights)
        
        else:
            # 没有查询，使用平均权重
            weight = 1.0 / len(modality_features)
            attention_weights = {modality: weight for modality in modality_features}
        
        # 加权融合
        fused = None
        for modality, features in modality_features.items():
            weight = attention_weights.get(modality, 0)
            
            if len(features.shape) > 1:
                features = features.mean(dim=0)  # 平均池化
            
            weighted_features = features * weight
            
            if fused is None:
                fused = weighted_features
            else:
                fused += weighted_features
        
        return fused.numpy() if fused is not None else None
    
    def _transformer_fusion(self, modality_data):
        """Transformer融合：使用Transformer编码多模态信息"""
        try:
            import torch
            import torch.nn as nn
            
            # 简化实现：拼接特征后通过线性层
            concatenated = self._concatenate_fusion(modality_data)
            if concatenated is None:
                return None
            
            # 转换为张量
            features = torch.FloatTensor(concatenated).unsqueeze(0)  # 添加批次维度
            
            # 简单的Transformer编码器
            class SimpleTransformer(nn.Module):
                def __init__(self, input_dim, hidden_dim=512, num_layers=2):
                    super().__init__()
                    
                    self.input_projection = nn.Linear(input_dim, hidden_dim)
                    
                    encoder_layer = nn.TransformerEncoderLayer(
                        d_model=hidden_dim,
                        nhead=8,
                        dim_feedforward=2048,
                        dropout=0.1
                    )
                    self.transformer = nn.TransformerEncoder(
                        encoder_layer,
                        num_layers=num_layers
                    )
                    
                    self.output_projection = nn.Linear(hidden_dim, hidden_dim)
                
                def forward(self, x):
                    # x: (batch_size, seq_len, input_dim)
                    x = self.input_projection(x)
                    x = self.transformer(x)
                    x = x.mean(dim=1)  # 序列平均池化
                    x = self.output_projection(x)
                    return x
            
            # 创建模型（输入维度需要匹配）
            input_dim = len(concatenated)
            model = SimpleTransformer(input_dim)
            
            # 前向传播
            with torch.no_grad():
                fused = model(features)
            
            return fused.squeeze().numpy()
            
        except ImportError:
            print("PyTorch未安装，使用拼接融合")
            return self._concatenate_fusion(modality_data)
    
    def _learned_fusion(self, modality_data):
        """学习融合：使用预训练的融合模型"""
        # 这里可以集成预训练的多模态融合模型
        # 如VisualBERT、LXMERT、Uniter等
        
        # 简化实现：使用CLIP的文本-图像融合能力
        if "text" in modality_data and "image" in modality_data:
            try:
                from transformers import CLIPModel, CLIPProcessor
                
                # 加载CLIP模型
                model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32")
                
                # 获取文本和图像特征
                text_data = modality_data["text"]
                image_data = modality_data["image"]
                
                # 这里需要根据实际数据结构调整
                # 简化处理：返回CLIP的联合嵌入
                
                # 实际实现需要更复杂的数据准备
                print("学习融合需要具体的模型和数据准备")
                return self._attention_fusion(modality_data)
                
            except ImportError:
                print("CLIP未安装，使用注意力融合")
                return self._attention_fusion(modality_data)
        
        # 如果没有特定模态组合，使用注意力融合
        return self._attention_fusion(modality_data)
```

#### 多模态生成

```python
class MultimodalGenerator:
    """多模态生成器"""
    
    def __init__(self, generator_type="llm", multimodal_capable=True):
        self.generator_type = generator_type
        self.multimodal_capable = multimodal_capable
        
        if generator_type == "llm":
            self.generator = self._init_llm_generator()
        elif generator_type == "multimodal_llm":
            self.generator = self._init_multimodal_llm()
        else:
            raise ValueError(f"不支持的生成器类型: {generator_type}")
    
    def _init_llm_generator(self):
        """初始化LLM生成器"""
        from langchain.llms import OpenAI
        from langchain.chains import LLMChain
        from langchain.prompts import PromptTemplate
        
        llm = OpenAI(
            model="gpt-4-turbo",
            temperature=0.3,
            max_tokens=1000
        )
        
        # 多模态提示模板
        multimodal_prompt = PromptTemplate(
            input_variables=["query", "text_context", "image_descriptions", "other_modalities"],
            template="""基于以下多模态信息回答问题。

查询: {query}

文本信息:
{text_context}

图像描述:
{image_descriptions}

其他模态信息:
{other_modalities}

请综合所有可用信息，提供准确、全面的回答。
如果不同模态的信息有冲突，请说明并给出最可信的信息。
如果某些模态的信息缺失或不相关，请基于可用信息回答。

回答:"""
        )
        
        return LLMChain(llm=llm, prompt=multimodal_prompt)
    
    def _init_multimodal_llm(self):
        """初始化多模态LLM"""
        # 如GPT-4V、Gemini等多模态模型
        # 这里简化实现
        
        print("多模态LLM需要特定API支持")
        return self._init_llm_generator()
    
    def generate(self, query, multimodal_context):
        """生成多模态回答"""
        # 准备输入数据
        inputs = self._prepare_generation_inputs(query, multimodal_context)
        
        # 生成回答
        if self.generator_type == "llm":
            response = self.generator.run(**inputs)
        else:
            # 多模态LLM处理
            response = self._generate_multimodal_response(query, multimodal_context)
        
        # 后处理
        processed_response = self._postprocess_response(response, multimodal_context)
        
        return processed_response
    
    def _prepare_generation_inputs(self, query, multimodal_context):
        """准备生成输入"""
        # 提取文本上下文
        text_context = ""
        if "documents" in multimodal_context:
            for doc in multimodal_context["documents"][:5]:  # 前5个文档
                if "content" in doc:
                    text_context += f"- {doc['content'][:500]}\n"
        
        # 提取图像描述
        image_descriptions = ""
        if "images" in multimodal_context:
            for img_info in multimodal_context["images"][:3]:  # 前3个图像
                if "description" in img_info:
                    image_descriptions += f"- {img_info['description']}\n"
        
        # 其他模态信息
        other_modalities = ""
        if "audio" in multimodal_context:
            audio_info = multimodal_context["audio"]
            other_modalities += f"音频信息: {audio_info.get('summary', '可用')}\n"
        
        if "video" in multimodal_context:
            video_info = multimodal_context["video"]
            other_modalities += f"视频信息: {video_info.get('summary', '可用')}\n"
        
        return {
            "query": query,
            "text_context": text_context or "无相关文本信息",
            "image_descriptions": image_descriptions or "无相关图像信息",
            "other_modalities": other_modalities or "无其他模态信息"
        }
    
    def _generate_multimodal_response(self, query, multimodal_context):
        """生成多模态响应（简化实现）"""
        # 实际应用中会调用多模态LLM API
        
        # 这里简化为使用文本LLM，但提示中包含多模态信息
        inputs = self._prepare_generation_inputs(query, multimodal_context)
        return self.generator.run(**inputs)
    
    def _postprocess_response(self, response, multimodal_context):
        """后处理响应"""
        # 添加引用来源
        if "documents" in multimodal_context:
            sources = []
            for i, doc in enumerate(multimodal_context["documents"][:3], 1):
                if "metadata" in doc:
                    source = doc["metadata"].get("source", f"文档{i}")
                    sources.append(source)
            
            if sources:
                response += f"\n\n来源: {', '.join(sources)}"
        
        # 添加多模态信息说明
        modality_count = {}
        if "documents" in multimodal_context:
            modality_count["文本"] = len(multimodal_context["documents"])
        
        if "images" in multimodal_context:
            modality_count["图像"] = len(multimodal_context["images"])
        
        if modality_count:
            modality_str = "，".join([f"{k}{v}个" for k, v in modality_count.items()])
            response += f"\n\n（基于{modality_str}信息生成）"
        
        return response
    
    def generate_with_modality_selection(self, query, multimodal_context, preferred_modality=None):
        """基于模态偏好的生成"""
        # 如果用户指定了偏好模态，优先使用该模态信息
        if preferred_modality:
            filtered_context = self._filter_by_modality(multimodal_context, preferred_modality)
            
            if any(filtered_context.values()):
                # 有该模态信息，使用它
                return self.generate(query, filtered_context)
            else:
                # 没有该模态信息，使用所有模态
                print(f"没有{preferred_modality}模态信息，使用所有可用模态")
        
        # 否则使用所有模态
        return self.generate(query, multimodal_context)
    
    def _filter_by_modality(self, multimodal_context, modality):
        """按模态过滤上下文"""
        filtered = {}
        
        if modality == "text":
            if "documents" in multimodal_context:
                filtered["documents"] = multimodal_context["documents"]
        
        elif modality == "image":
            if "images" in multimodal_context:
                filtered["images"] = multimodal_context["images"]
        
        elif modality == "audio":
            if "audio" in multimodal_context:
                filtered["audio"] = multimodal_context["audio"]
        
        elif modality == "video":
            if "video" in multimodal_context:
                filtered["video"] = multimodal_context["video"]
        
        return filtered
```

### 4. 多模态RAG评估

```python
class MultimodalRAGEvaluator:
    """多模态RAG评估器"""
    
    def __init__(self, evaluation_metrics=None):
        self.metrics = evaluation_metrics or {
            "retrieval": ["recall@k", "mrr", "ndcg"],
            "fusion": ["modality_coverage", "fusion_quality"],
            "generation": ["answer_relevance", "factual_accuracy", "multimodal_coherence"]
        }
    
    def evaluate_system(self, system, test_queries, ground_truth):
        """评估多模态RAG系统"""
        results = {
            "retrieval_metrics": {},
            "fusion_metrics": {},
            "generation_metrics": {},
            "overall_score": 0.0
        }
        
        # 评估检索
        retrieval_results = self._evaluate_retrieval(system, test_queries, ground_truth)
        results["retrieval_metrics"] = retrieval_results
        
        # 评估融合
        fusion_results = self._evaluate_fusion(system, test_queries)
        results["fusion_metrics"] = fusion_results
        
        # 评估生成
        generation_results = self._evaluate_generation(system, test_queries, ground_truth)
        results["generation_metrics"] = generation_results
        
        # 计算综合分数
        overall_score = self._compute_overall_score(results)
        results["overall_score"] = overall_score
        
        return results
    
    def _evaluate_retrieval(self, system, test_queries, ground_truth):
        """评估检索性能"""
        retrieval_scores = {
            "recall@5": [],
            "recall@10": [],
            "mrr": [],
            "ndcg@10": []
        }
        
        for query_data in test_queries:
            query = query_data["query"]
            modality = query_data.get("modality", "multimodal")
            
            # 执行检索
            retrieved_docs = system.retriever.retrieve(
                query, 
                modality, 
                top_k=10
            )
            
            # 获取真实相关文档
            relevant_docs = ground_truth.get(query, {}).get("relevant_docs", [])
            
            if relevant_docs:
                # 计算Recall@k
                for k in [5, 10]:
                    recall = self._compute_recall(retrieved_docs[:k], relevant_docs)
                    retrieval_scores[f"recall@{k}"].append(recall)
                
                # 计算MRR
                mrr = self._compute_mrr(retrieved_docs, relevant_docs)
                retrieval_scores["mrr"].append(mrr)
                
                # 计算NDCG@10
                ndcg = self._compute_ndcg(retrieved_docs[:10], relevant_docs)
                retrieval_scores["ndcg@10"].append(ndcg)
        
        # 计算平均分数
        averaged_scores = {}
        for metric, scores in retrieval_scores.items():
            if scores:
                averaged_scores[metric] = sum(scores) / len(scores)
        
        return averaged_scores
    
    def _evaluate_fusion(self, system, test_queries):
        """评估融合性能"""
        fusion_scores = {
            "modality_coverage": [],  # 模态覆盖率
            "fusion_quality": []      # 融合质量（主观评估）
        }
        
        for query_data in test_queries:
            query = query_data["query"]
            
            # 执行完整流程获取融合上下文
            response = system.process_query(query)
            
            # 评估模态覆盖率
            if hasattr(system, 'last_fusion_context'):
                context = system.last_fusion_context
                modality_count = self._count_modalities(context)
                coverage = modality_count / 4.0  # 假设有4种模态
                fusion_scores["modality_coverage"].append(coverage)
            
            # 融合质量需要人工评估或使用LLM评估
            # 这里简化处理
        
        # 计算平均分数
        averaged_scores = {}
        for metric, scores in fusion_scores.items():
            if scores:
                averaged_scores[metric] = sum(scores) / len(scores)
        
        return averaged_scores
    
    def _evaluate_generation(self, system, test_queries, ground_truth):
        """评估生成性能"""
        generation_scores = {
            "answer_relevance": [],
            "factual_accuracy": [],
            "multimodal_coherence": []
        }
        
        for query_data in test_queries:
            query = query_data["query"]
            
            # 生成回答
            response = system.process_query(query)
            
            # 获取真实答案
            true_answer = ground_truth.get(query, {}).get("answer", "")
            
            if true_answer:
                # 使用LLM评估答案相关性
                relevance = self._evaluate_relevance_with_llm(query, response, true_answer)
                generation_scores["answer_relevance"].append(relevance)
                
                # 评估事实准确性
                accuracy = self._evaluate_accuracy_with_llm(response, true_answer)
                generation_scores["factual_accuracy"].append(accuracy)
            
            # 评估多模态一致性
            coherence = self._evaluate_multimodal_coherence(response)
            generation_scores["multimodal_coherence"].append(coherence)
        
        # 计算平均分数
        averaged_scores = {}
        for metric, scores in generation_scores.items():
            if scores:
                averaged_scores[metric] = sum(scores) / len(scores)
        
        return averaged_scores
    
    def _compute_recall(self, retrieved, relevant):
        """计算召回率"""
        if not relevant:
            return 0.0
        
        relevant_set = set(relevant)
        retrieved_set = set(retrieved)
        
        intersection = len(relevant_set & retrieved_set)
        return intersection / len(relevant_set)
    
    def _compute_mrr(self, retrieved, relevant):
        """计算平均倒数排名"""
        if not relevant:
            return 0.0
        
        relevant_set = set(relevant)
        
        for rank, doc in enumerate(retrieved, 1):
            if doc in relevant_set:
                return 1.0 / rank
        
        return 0.0
    
    def _compute_ndcg(self, retrieved, relevant):
        """计算NDCG"""
        if not relevant:
            return 0.0
        
        # 简化实现：假设相关文档得分为1，不相关为0
        dcg = 0.0
        for i, doc in enumerate(retrieved, 1):
            if doc in relevant:
                dcg += 1.0 / np.log2(i + 1)
        
        # 理想DCG
        idcg = 0.0
        for i in range(1, min(len(relevant), len(retrieved)) + 1):
            idcg += 1.0 / np.log2(i + 1)
        
        return dcg / idcg if idcg > 0 else 0.0
    
    def _count_modalities(self, context):
        """统计上下文中的模态数量"""
        modality_keys = ["documents", "images", "audio", "video"]
        count = 0
        
        for key in modality_keys:
            if key in context and context[key]:
                count += 1
        
        return count
    
    def _evaluate_relevance_with_llm(self, query, response, true_answer):
        """使用LLM评估答案相关性"""
        # 简化实现
        # 实际应用中会调用LLM API
        
        # 这里使用简单的文本相似度作为替代
        from sentence_transformers import SentenceTransformer
        import numpy as np
        
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        
        query_embedding = model.encode(query)
        response_embedding = model.encode(response)
        
        similarity = np.dot(query_embedding, response_embedding) / (
            np.linalg.norm(query_embedding) * np.linalg.norm(response_embedding)
        )
        
        return float(similarity)
    
    def _evaluate_accuracy_with_llm(self, response, true_answer):
        """使用LLM评估事实准确性"""
        # 简化实现：使用文本相似度
        from sentence_transformers import SentenceTransformer
        import numpy as np
        
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        
        response_embedding = model.encode(response)
        truth_embedding = model.encode(true_answer)
        
        similarity = np.dot(response_embedding, truth_embedding) / (
            np.linalg.norm(response_embedding) * np.linalg.norm(truth_embedding)
        )
        
        return float(similarity)
    
    def _evaluate_multimodal_coherence(self, response):
        """评估多模态一致性"""
        # 简化实现：检查响应中是否提及多模态信息
        multimodal_keywords = ["图像", "图片", "照片", "音频", "声音", "视频", "视觉", "图表"]
        
        score = 0.0
        for keyword in multimodal_keywords:
            if keyword in response:
                score += 0.1
        
        return min(score, 1.0)
    
    def _compute_overall_score(self, results):
        """计算综合分数"""
        weights = {
            "retrieval": 0.4,
            "fusion": 0.3,
            "generation": 0.3
        }
        
        overall = 0.0
        
        # 检索分数
        retrieval_avg = np.mean(list(results["retrieval_metrics"].values())) if results["retrieval_metrics"] else 0.0
        overall += retrieval_avg * weights["retrieval"]
        
        # 融合分数
        fusion_avg = np.mean(list(results["fusion_metrics"].values())) if results["fusion_metrics"] else 0.0
        overall += fusion_avg * weights["fusion"]
        
        # 生成分数
        generation_avg = np.mean(list(results["generation_metrics"].values())) if results["generation_metrics"] else 0.0
        overall += generation_avg * weights["generation"]
        
        return overall
```

---

## 📝 实践建议

### 1. 重排序实施指南

| 重排序技术 | 适用场景 | 优点 | 缺点 | 推荐使用 |
|-----------|---------|------|------|---------|
| **基于LLM** | 高质量要求、复杂查询 | 深度语义理解、零样本能力 | 成本高、延迟大 | 关键业务、小规模 |
| **交叉编码器** | 平衡精度与速度 | 准确性高、计算适中 | 需要模型推理 | 一般业务场景 |
| **学习排序** | 有标注数据、个性化 | 可优化、可解释 | 需要训练数据 | 有历史数据场景 |

### 2. 多模态RAG实施路线图

```
阶段1: 文本RAG基础
    ↓
阶段2: 添加图像模态
    ↓  
阶段3: 支持跨模态检索
    ↓
阶段4: 多模态融合优化
    ↓
阶段5: 全模态支持
```

### 3. 性能优化矩阵

| 优化维度 | 重排序优化 | 多模态优化 | 综合效果 |
|---------|-----------|-----------|---------|
| **准确性** | +20-40% | +15-30% | +30-50% |
| **延迟** | +50-200ms | +100-500ms | +150-700ms |
| **成本** | +$0.001-0.01/查询 | +$0.005-0.02/查询 | +$0.006-0.03/查询 |
| **用户体验** | 显著改善 | 大幅提升 | 卓越体验 |

---

## 🚀 下一步

完成今天的课程后，您应该能够：

1. 实施多种重排序技术（LLM、交叉编码器、学习排序）
2. 设计多模态RAG系统架构
3. 实现跨模态检索和融合
4. 评估多模态RAG系统性能
5. 优化多模态RAG的准确性和效率

**课程总结**: RAG系统优化是一个系统工程，需要从预处理、检索、后处理到多模态支持全方位优化。通过本课程的三天学习，您已经掌握了RAG系统优化的核心技术和实践方法。

下一课: [[RAG优化-04-高级架构与编排.md]]
