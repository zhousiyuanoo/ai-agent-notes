---
tags:
  - RAG
  - 优化
  - 基础
---

# RAG优化-02: 检索优化

## 📖 课程概述

本课程深入探讨RAG系统中的检索优化技术，包括预检索（Pre-Retrieval）优化和检索过程优化。课程涵盖查询优化、索引优化、检索算法优化以及实时性能调优策略，帮助构建高效、准确的RAG检索系统。

---

## 🔧 Pre-Retrieval预检索优化

### 1. 查询预处理和优化

#### 查询理解深度分析

```python
class AdvancedQueryAnalyzer:
    """高级查询分析器"""
    
    def __init__(self, nlp_model=None):
        self.nlp_model = nlp_model or self._load_default_model()
        self.query_cache = {}
        
    def analyze_query(self, query, user_context=None, session_history=None):
        """深度分析查询"""
        analysis = {
            "original_query": query,
            "normalized_query": self._normalize_query(query),
            "basic_analysis": self._basic_analysis(query),
            "semantic_analysis": self._semantic_analysis(query),
            "pragmatic_analysis": self._pragmatic_analysis(query, user_context, session_history),
            "optimization_suggestions": []
        }
        
        # 生成优化建议
        suggestions = self._generate_optimization_suggestions(analysis)
        analysis["optimization_suggestions"] = suggestions
        
        # 应用优化
        optimized_queries = self._apply_optimizations(query, suggestions)
        analysis["optimized_queries"] = optimized_queries
        
        return analysis
    
    def _normalize_query(self, query):
        """查询标准化"""
        import re
        
        # 转换为小写（英文）
        normalized = query.lower()
        
        # 标准化标点
        normalized = re.sub(r'[？?]', '?', normalized)
        normalized = re.sub(r'[！!]', '!', normalized)
        normalized = re.sub(r'[，,]', ',', normalized)
        normalized = re.sub(r'[。.]', '.', normalized)
        
        # 移除多余空格
        normalized = re.sub(r'\s+', ' ', normalized).strip()
        
        return normalized
    
    def _basic_analysis(self, query):
        """基础分析"""
        import jieba
        import jieba.analyse
        
        # 分词
        words = jieba.lcut(query)
        
        # 提取关键词
        keywords = jieba.analyse.extract_tags(
            query, 
            topK=10, 
            withWeight=True
        )
        
        # 词性标注
        pos_tags = jieba.posseg.lcut(query)
        
        # 计算查询复杂度
        complexity_score = self._calculate_complexity(query, words)
        
        return {
            "words": words,
            "keywords": keywords,
            "pos_tags": [(word.word, word.flag) for word in pos_tags],
            "word_count": len(words),
            "complexity_score": complexity_score
        }
    
    def _semantic_analysis(self, query):
        """语义分析"""
        from sentence_transformers import SentenceTransformer
        import numpy as np
        
        # 加载模型
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        
        # 生成查询嵌入
        query_embedding = model.encode(query)
        
        # 分析查询类型
        query_type = self._classify_query_type_semantic(query, query_embedding)
        
        # 提取语义角色
        semantic_roles = self._extract_semantic_roles(query)
        
        return {
            "embedding": query_embedding.tolist(),
            "embedding_dim": len(query_embedding),
            "query_type": query_type,
            "semantic_roles": semantic_roles
        }
    
    def _pragmatic_analysis(self, query, user_context, session_history):
        """语用分析（考虑上下文）"""
        analysis = {}
        
        # 用户上下文分析
        if user_context:
            analysis["user_profile"] = self._analyze_user_context(user_context)
            
            # 个性化查询扩展
            personalized_terms = self._get_personalized_terms(user_context)
            analysis["personalized_terms"] = personalized_terms
        
        # 会话历史分析
        if session_history:
            analysis["session_context"] = self._analyze_session_history(session_history)
            
            # 识别会话主题
            session_topic = self._identify_session_topic(session_history)
            analysis["session_topic"] = session_topic
            
            # 检测查询演进
            query_evolution = self._analyze_query_evolution(query, session_history)
            analysis["query_evolution"] = query_evolution
        
        # 意图推测
        inferred_intent = self._infer_intent(query, user_context, session_history)
        analysis["inferred_intent"] = inferred_intent
        
        return analysis
    
    def _calculate_complexity(self, query, words):
        """计算查询复杂度"""
        if len(words) == 0:
            return 0.0
        
        # 基于以下因素计算复杂度：
        # 1. 查询长度
        length_factor = min(len(query) / 100, 1.0)
        
        # 2. 词汇多样性
        unique_words = set(words)
        diversity_factor = len(unique_words) / len(words)
        
        # 3. 句法复杂度（简单版）
        # 计算平均词长
        avg_word_length = sum(len(word) for word in words) / len(words)
        syntax_factor = min(avg_word_length / 5, 1.0)
        
        # 4. 语义复杂度（基于实体数量）
        entity_count = self._count_entities(query)
        semantic_factor = min(entity_count / 5, 1.0)
        
        # 综合评分
        complexity = (length_factor * 0.2 + 
                     diversity_factor * 0.3 + 
                     syntax_factor * 0.2 + 
                     semantic_factor * 0.3)
        
        return min(complexity, 1.0)
    
    def _classify_query_type_semantic(self, query, embedding):
        """语义分类查询类型"""
        # 预定义的查询类型嵌入
        query_type_embeddings = {
            "factual": self.nlp_model.encode("什么是人工智能的定义"),
            "procedural": self.nlp_model.encode("如何安装Python包"),
            "comparative": self.nlp_model.encode("比较Python和Java的优缺点"),
            "analytical": self.nlp_model.encode("分析人工智能对社会的影响"),
            "summarization": self.nlp_model.encode("总结这篇文章的主要内容")
        }
        
        # 计算相似度
        similarities = {}
        for qtype, type_embedding in query_type_embeddings.items():
            similarity = self._cosine_similarity(embedding, type_embedding)
            similarities[qtype] = similarity
        
        # 返回最相似的类型
        return max(similarities, key=similarities.get)
    
    def _extract_semantic_roles(self, query):
        """提取语义角色（简化版）"""
        roles = {}
        
        # 使用规则提取
        import re
        
        # 提取动作（动词）
        verbs = re.findall(r'(\w+)[了着过]|(\w+)是|如何(\w+)', query)
        if verbs:
            roles["action"] = verbs[0]
        
        # 提取对象
        # 简单的基于"的"的提取
        if "的" in query:
            parts = query.split("的")
            if len(parts) > 1:
                roles["object"] = parts[-1]
        
        # 提取属性
        attr_keywords = ["大小", "颜色", "价格", "时间", "地点"]
        for keyword in attr_keywords:
            if keyword in query:
                roles["attribute"] = keyword
                break
        
        return roles
    
    def _analyze_user_context(self, user_context):
        """分析用户上下文"""
        analysis = {}
        
        if isinstance(user_context, dict):
            # 分析用户兴趣
            if "interests" in user_context:
                analysis["interests"] = user_context["interests"]
            
            # 分析用户专业领域
            if "domain" in user_context:
                analysis["domain"] = user_context["domain"]
            
            # 分析查询历史
            if "query_history" in user_context:
                history_analysis = self._analyze_query_history(user_context["query_history"])
                analysis["history_patterns"] = history_analysis
        
        return analysis
    
    def _get_personalized_terms(self, user_context):
        """获取个性化术语"""
        personalized_terms = []
        
        if isinstance(user_context, dict):
            # 从用户兴趣中提取术语
            if "interests" in user_context:
                interests = user_context["interests"]
                for interest in interests[:3]:  # 取前3个兴趣
                    # 为每个兴趣生成相关术语
                    related_terms = self._get_related_terms(interest)
                    personalized_terms.extend(related_terms)
            
            # 从专业领域中提取术语
            if "domain" in user_context:
                domain = user_context["domain"]
                domain_terms = self._get_domain_terms(domain)
                personalized_terms.extend(domain_terms)
        
        return list(set(personalized_terms))[:10]  # 去重并限制数量
    
    def _analyze_session_history(self, session_history):
        """分析会话历史"""
        analysis = {
            "query_count": len(session_history),
            "recent_queries": session_history[-3:] if len(session_history) >= 3 else session_history,
            "session_duration": None
        }
        
        # 计算会话持续时间（如果有时间戳）
        if len(session_history) >= 2:
            if "timestamp" in session_history[0] and "timestamp" in session_history[-1]:
                from datetime import datetime
                start_time = datetime.fromisoformat(session_history[0]["timestamp"])
                end_time = datetime.fromisoformat(session_history[-1]["timestamp"])
                analysis["session_duration"] = (end_time - start_time).total_seconds()
        
        # 分析查询模式
        if len(session_history) >= 3:
            query_pattern = self._detect_query_pattern(session_history)
            analysis["query_pattern"] = query_pattern
        
        return analysis
    
    def _identify_session_topic(self, session_history):
        """识别会话主题"""
        if not session_history:
            return None
        
        # 提取所有查询的关键词
        all_keywords = []
        for query_data in session_history[-5:]:  # 最近5个查询
            query_text = query_data.get("query", "")
            if query_text:
                keywords = jieba.analyse.extract_tags(query_text, topK=5)
                all_keywords.extend(keywords)
        
        # 找出最频繁的关键词
        from collections import Counter
        if all_keywords:
            keyword_counts = Counter(all_keywords)
            most_common = keyword_counts.most_common(3)
            return [keyword for keyword, count in most_common]
        
        return None
    
    def _analyze_query_evolution(self, current_query, session_history):
        """分析查询演进"""
        if len(session_history) < 2:
            return "initial_query"
        
        # 获取前一个查询
        previous_query = session_history[-1].get("query", "")
        
        # 分析变化类型
        evolution_type = self._classify_evolution_type(current_query, previous_query)
        
        return {
            "previous_query": previous_query,
            "evolution_type": evolution_type,
            "specificity_change": self._calculate_specificity_change(current_query, previous_query)
        }
    
    def _infer_intent(self, query, user_context, session_history):
        """推测意图"""
        # 基于查询内容
        intent_from_query = self._detect_intent_from_query(query)
        
        # 基于用户上下文
        intent_from_context = None
        if user_context:
            intent_from_context = self._infer_intent_from_context(query, user_context)
        
        # 基于会话历史
        intent_from_history = None
        if session_history:
            intent_from_history = self._infer_intent_from_history(query, session_history)
        
        # 综合意图
        if intent_from_context:
            return intent_from_context
        elif intent_from_history:
            return intent_from_history
        else:
            return intent_from_query
    
    def _generate_optimization_suggestions(self, analysis):
        """生成优化建议"""
        suggestions = []
        
        # 基于查询复杂度的建议
        complexity = analysis["basic_analysis"]["complexity_score"]
        if complexity < 0.3:
            suggestions.append("query_too_simple")
        elif complexity > 0.8:
            suggestions.append("query_too_complex")
        
        # 基于查询类型的建议
        query_type = analysis["semantic_analysis"]["query_type"]
        if query_type == "factual":
            suggestions.append("expand_factual_terms")
        elif query_type == "procedural":
            suggestions.append("add_step_keywords")
        elif query_type == "comparative":
            suggestions.append("add_comparison_terms")
        
        # 基于会话历史的建议
        if analysis["pragmatic_analysis"].get("session_topic"):
            suggestions.append("include_session_topic")
        
        # 基于个性化术语的建议
        if analysis["pragmatic_analysis"].get("personalized_terms"):
            suggestions.append("include_personalized_terms")
        
        return suggestions
    
    def _apply_optimizations(self, original_query, suggestions):
        """应用优化"""
        optimized_queries = [original_query]
        
        for suggestion in suggestions:
            if suggestion == "query_too_simple":
                # 为简单查询添加上下文
                expanded = self._expand_simple_query(original_query)
                optimized_queries.append(expanded)
            
            elif suggestion == "query_too_complex":
                # 简化复杂查询
                simplified = self._simplify_complex_query(original_query)
                optimized_queries.append(simplified)
            
            elif suggestion == "expand_factual_terms":
                # 扩展事实性术语
                expanded = self._expand_factual_terms(original_query)
                optimized_queries.append(expanded)
            
            elif suggestion == "add_step_keywords":
                # 为流程查询添加步骤关键词
                enhanced = self._add_step_keywords(original_query)
                optimized_queries.append(enhanced)
            
            elif suggestion == "include_session_topic":
                # 包含会话主题
                session_topic = self.current_session_topic
                if session_topic:
                    enhanced = f"{original_query} ({' '.join(session_topic)})"
                    optimized_queries.append(enhanced)
        
        return list(set(optimized_queries))  # 去重
```

#### 查询扩展和重写策略

```python
class QueryExpander:
    """查询扩展器"""
    
    def __init__(self, expansion_methods=None):
        self.methods = expansion_methods or [
            self._synonym_expansion,
            self._related_term_expansion,
            self._query_decomposition,
            self._back_translation,
            self._llm_based_expansion
        ]
    
    def expand_query(self, query, context=None, max_expansions=5):
        """扩展查询"""
        expansions = []
        
        for method in self.methods[:max_expansions]:
            try:
                expanded = method(query, context)
                if expanded and expanded != query:
                    expansions.append(expanded)
            except Exception as e:
                print(f"查询扩展方法 {method.__name__} 失败: {e}")
        
        # 确保有足够的不同扩展
        unique_expansions = list(set(expansions))
        
        # 如果扩展不足，添加一些基本变体
        if len(unique_expansions) < max_expansions:
            basic_variants = self._generate_basic_variants(query, max_expansions - len(unique_expansions))
            unique_expansions.extend(basic_variants)
        
        return unique_expansions[:max_expansions]
    
    def _synonym_expansion(self, query, context=None):
        """同义词扩展"""
        synonym_dict = {
            "电脑": ["计算机", "PC", "笔记本电脑", "台式机"],
            "手机": ["智能手机", "移动电话", "cellular phone", "移动设备"],
            "优点": ["优势", "好处", "长处", "强项", "益处"],
            "缺点": ["不足", "弱点", "短处", "缺陷", "弊端"],
            "价格": ["价钱", "费用", "成本", "售价", "价位"],
            "方法": ["方式", "办法", "方案", "策略", "途径"],
            "问题": ["疑问", "难题", "困难", "挑战", "issue"],
            "解决": ["处理", "应对", "化解", "消除", "fix"]
        }
        
        expanded_query = query
        for term, synonyms in synonym_dict.items():
            if term in query:
                # 随机选择一个同义词替换
                import random
                synonym = random.choice(synonyms)
                expanded_query = expanded_query.replace(term, synonym)
        
        return expanded_query if expanded_query != query else None
    
    def _related_term_expansion(self, query, context=None):
        """相关术语扩展"""
        # 基于领域知识库的相关术语
        domain_related_terms = {
            "人工智能": ["机器学习", "深度学习", "神经网络", "自然语言处理", "计算机视觉"],
            "编程": ["代码", "开发", "软件工程", "算法", "数据结构"],
            "健康": ["医疗", "保健", "健身", "营养", "疾病预防"],
            "金融": ["投资", "理财", "股票", "基金", "风险管理"]
        }
        
        expanded_terms = []
        for domain, terms in domain_related_terms.items():
            if domain in query:
                # 添加相关术语
                expanded_terms.extend(terms[:2])  # 每个领域加2个术语
        
        if expanded_terms:
            return f"{query} {' '.join(expanded_terms)}"
        
        return None
    
    def _query_decomposition(self, query, context=None):
        """查询分解"""
        # 将复杂查询分解为多个简单查询
        decomposition_rules = [
            (r"(.+)和(.+)的区别", ["{}是什么", "{}是什么", "比较{}和{}"]),
            (r"(.+)的优缺点", ["{}的优点", "{}的缺点"]),
            (r"如何(.+)", ["{}的步骤", "{}的方法", "{}的教程"])
        ]
        
        for pattern, templates in decomposition_rules:
            match = re.match(pattern, query)
            if match:
                decomposed = []
                for template in templates:
                    try:
                        decomposed_query = template.format(*match.groups())
                        decomposed.append(decomposed_query)
                    except:
                        continue
                
                if decomposed:
                    return " ".join(decomposed)
        
        return None
    
    def _back_translation(self, query, context=None):
        """回译扩展"""
        # 通过翻译到其他语言再翻译回来实现扩展
        try:
            # 这里简化为模拟回译
            # 实际应用中可以使用翻译API
            
            # 模拟翻译到英文
            translations_to_en = {
                "人工智能": "artificial intelligence",
                "机器学习": "machine learning",
                "深度学习": "deep learning",
                "自然语言处理": "natural language processing"
            }
            
            translated = query
            for cn, en in translations_to_en.items():
                if cn in translated:
                    translated = translated.replace(cn, en)
            
            # 模拟翻译回中文
            translations_to_cn = {
                "artificial intelligence": "人工智能技术",
                "machine learning": "机器学习算法",
                "deep learning": "深度学习模型",
                "natural language processing": "自然语言处理系统"
            }
            
            back_translated = translated
            for en, cn in translations_to_cn.items():
                if en in back_translated:
                    back_translated = back_translated.replace(en, cn)
            
            return back_translated if back_translated != query else None
        
        except Exception:
            return None
    
    def _llm_based_expansion(self, query, context=None):
        """基于LLM的扩展"""
        try:
            from langchain.llms import OpenAI
            from langchain.prompts import PromptTemplate
            
            llm = OpenAI(model="gpt-4-turbo", temperature=0.3)
            
            prompt = PromptTemplate(
                template="""请为以下查询生成一个改进版本，使其更容易被检索系统理解。
                原查询: {query}
                
                要求:
                1. 保持原意不变
                2. 添加必要的上下文信息
                3. 使查询更具体、明确
                4. 使用更标准的术语
                
                改进后的查询:""",
                input_variables=["query"]
            )
            
            chain = prompt | llm
            expanded = chain.invoke({"query": query})
            
            return expanded.strip() if expanded and expanded != query else None
        
        except Exception:
            return None
    
    def _generate_basic_variants(self, query, n):
        """生成基本变体"""
        variants = []
        
        # 添加问号变体
        if not query.endswith("？") and not query.endswith("?"):
            variants.append(query + "？")
        
        # 词序重排（如果查询足够长）
        words = query.split()
        if len(words) > 3:
            import random
            for _ in range(min(n, 2)):
                shuffled = words.copy()
                random.shuffle(shuffled)
                variant = " ".join(shuffled)
                variants.append(variant)
        
        # 添加修饰词
        modifiers = ["详细", "具体", "全面", "最新"]
        for modifier in modifiers[:min(n, len(modifiers))]:
            if modifier not in query:
                variants.append(f"{modifier} {query}")
        
        return variants[:n]
```

### 2. 查询路由和分片

#### 智能查询路由

```python
class QueryRouter:
    """查询路由器"""
    
    def __init__(self, index_metadata, routing_strategy="semantic"):
        self.index_metadata = index_metadata
        self.strategy = routing_strategy
        
        # 加载路由模型
        self.routing_model = self._load_routing_model()
        
        # 缓存路由决策
        self.routing_cache = {}
    
    def route_query(self, query, query_analysis, available_indices):
        """路由查询到最相关的索引"""
        # 检查缓存
        cache_key = f"{query}_{str(available_indices)}"
        if cache_key in self.routing_cache:
            return self.routing_cache[cache_key]
        
        # 计算每个索引的相关性分数
        index_scores = {}
        
        for index_name in available_indices:
            index_info = self.index_metadata.get(index_name, {})
            
            if self.strategy == "semantic":
                score = self._semantic_routing_score(query, query_analysis, index_info)
            elif self.strategy == "hybrid":
                score = self._hybrid_routing_score(query, query_analysis, index_info)
            else:
                score = self._default_routing_score(query, query_analysis, index_info)
            
            index_scores[index_name] = score
        
        # 选择分数最高的索引
        sorted_indices = sorted(index_scores.items(), key=lambda x: x[1], reverse=True)
        
        # 构建路由决策
        routing_decision = {
            "primary_index": sorted_indices[0][0] if sorted_indices else None,
            "primary_score": sorted_indices[0][1] if sorted_indices else 0,
            "all_scores": index_scores,
            "recommended_indices": [idx for idx, score in sorted_indices[:3] if score > 0.3],
            "routing_strategy": self.strategy
        }
        
        # 缓存决策
        self.routing_cache[cache_key] = routing_decision
        
        return routing_decision
    
    def _semantic_routing_score(self, query, query_analysis, index_info):
        """语义路由分数"""
        score = 0.0
        
        # 基于查询类型匹配
        query_type = query_analysis.get("semantic_analysis", {}).get("query_type", "general")
        index_types = index_info.get("supported_query_types", [])
        
        if query_type in index_types:
            score += 0.4
        elif "general" in index_types:
            score += 0.2
        
        # 基于领域匹配
        query_domains = self._extract_query_domains(query_analysis)
        index_domains = index_info.get("domains", [])
        
        domain_overlap = len(set(query_domains) & set(index_domains))
        if domain_overlap > 0:
            score += min(0.3, domain_overlap * 0.1)
        
        # 基于内容新鲜度
        if query_analysis.get("basic_analysis", {}).get("requires_freshness", False):
            index_freshness = index_info.get("freshness_score", 0.5)
            score += index_freshness * 0.2
        
        return min(score, 1.0)
    
    def _hybrid_routing_score(self, query, query_analysis, index_info):
        """混合路由分数"""
        # 结合语义、统计和性能因素
        semantic_score = self._semantic_routing_score(query, query_analysis, index_info)
        statistical_score = self._statistical_routing_score(query, query_analysis, index_info)
        performance_score = self._performance_routing_score(index_info)
        
        # 加权组合
        final_score = (
            semantic_score * 0.5 +
            statistical_score * 0.3 +
            performance_score * 0.2
        )
        
        return final_score
    
    def _default_routing_score(self, query, query_analysis, index_info):
        """默认路由分数"""
        # 基于关键词匹配
        keywords = query_analysis.get("basic_analysis", {}).get("keywords", [])
        index_keywords = index_info.get("keywords", [])
        
        keyword_matches = 0
        for kw, weight in keywords:
            if kw in index_keywords:
                keyword_matches += 1
        
        score = min(keyword_matches / 5, 1.0) * 0.5
        
        # 基于索引大小（偏好中等大小的索引）
        index_size = index_info.get("size", 0)
        if 1000 <= index_size <= 100000:
            score += 0.3
        elif index_size > 100000:
            score += 0.1
        
        return min(score, 1.0)
    
    def _extract_query_domains(self, query_analysis):
        """提取查询领域"""
        domains = []
        
        # 从关键词中提取领域
        keywords = query_analysis.get("basic_analysis", {}).get("keywords", [])
        keyword_to_domain = {
            "人工智能": "ai",
            "机器学习": "ai",
            "深度学习": "ai",
            "编程": "programming",
            "代码": "programming",
            "健康": "health",
            "医疗": "health",
            "金融": "finance",
            "投资": "finance",
            "教育": "education",
            "学习": "education"
        }
        
        for kw, weight in keywords:
            if kw in keyword_to_domain:
                domain = keyword_to_domain[kw]
                if domain not in domains:
                    domains.append(domain)
        
        return domains
    
    def _statistical_routing_score(self, query, query_analysis, index_info):
        """统计路由分数"""
        score = 0.0
        
        # 基于历史成功率
        historical_success = index_info.get("historical_success_rate", 0.5)
        score += historical_success * 0.4
        
        # 基于查询长度适配
        query_length = len(query)
        optimal_length_range = index_info.get("optimal_query_length", (10, 50))
        
        if optimal_length_range[0] <= query_length <= optimal_length_range[1]:
            score += 0.3
        elif query_length < optimal_length_range[0]:
            score += 0.1
        else:
            score += 0.2
        
        # 基于时间因素（如果索引有更新时间信息）
        if "last_update" in index_info:
            from datetime import datetime, timedelta
            last_update = datetime.fromisoformat(index_info["last_update"])
            days_since_update = (datetime.now() - last_update).days
            
            if days_since_update < 7:
                score += 0.3
            elif days_since_update < 30:
                score += 0.2
            else:
                score += 0.1
        
        return min(score, 1.0)
    
    def _performance_routing_score(self, index_info):
        """性能路由分数"""
        score = 0.0
        
        # 基于检索延迟
        avg_latency = index_info.get("average_latency_ms", 100)
        if avg_latency < 50:
            score += 0.5
        elif avg_latency < 100:
            score += 0.3
        elif avg_latency < 200:
            score += 0.1
        
        # 基于并发能力
        max_concurrency = index_info.get("max_concurrent_queries", 10)
        if max_concurrency > 50:
            score += 0.3
        elif max_concurrency > 20:
            score += 0.2
        else:
            score += 0.1
        
        # 基于可用性
        availability = index_info.get("availability", 0.99)
        score += availability * 0.2
        
        return min(score, 1.0)
```

#### 索引分片策略

```python
class IndexShardingStrategy:
    """索引分片策略"""
    
    def __init__(self, sharding_method="semantic"):
        self.method = sharding_method
        
    def create_shards(self, documents, n_shards=4, **kwargs):
        """创建分片"""
        if self.method == "semantic":
            return self._semantic_sharding(documents, n_shards, **kwargs)
        elif self.method == "temporal":
            return self._temporal_sharding(documents, n_shards, **kwargs)
        elif self.method == "size_based":
            return self._size_based_sharding(documents, n_shards, **kwargs)
        elif self.method == "hybrid":
            return self._hybrid_sharding(documents, n_shards, **kwargs)
        else:
            raise ValueError(f"未知的分片方法: {self.method}")
    
    def _semantic_sharding(self, documents, n_shards, **kwargs):
        """语义分片"""
        from sklearn.cluster import KMeans
        import numpy as np
        
        # 提取文档嵌入
        embeddings = []
        valid_docs = []
        
        for doc in documents:
            if "embedding" in doc.metadata:
                embeddings.append(doc.metadata["embedding"])
                valid_docs.append(doc)
            else:
                # 如果没有嵌入，计算一个
                embedding = self._compute_document_embedding(doc.page_content)
                doc.metadata["embedding"] = embedding
                embeddings.append(embedding)
                valid_docs.append(doc)
        
        if not embeddings:
            return [documents]  # 无法分片
        
        embeddings_array = np.array(embeddings)
        
        # 使用K-means聚类
        kmeans = KMeans(n_clusters=n_shards, random_state=42)
        cluster_labels = kmeans.fit_predict(embeddings_array)
        
        # 根据聚类结果分片
        shards = [[] for _ in range(n_shards)]
        
        for doc, label in zip(valid_docs, cluster_labels):
            shards[label].append(doc)
        
        # 添加分片元数据
        shard_metadata = []
        for i, shard in enumerate(shards):
            centroid = kmeans.cluster_centers_[i]
            shard_metadata.append({
                "shard_id": i,
                "document_count": len(shard),
                "centroid": centroid.tolist(),
                "keywords": self._extract_shard_keywords(shard),
                "size_bytes": sum(len(doc.page_content.encode('utf-8')) for doc in shard)
            })
        
        return {
            "shards": shards,
            "metadata": shard_metadata,
            "method": "semantic",
            "cluster_quality": self._evaluate_clustering_quality(embeddings_array, cluster_labels)
        }
    
    def _temporal_sharding(self, documents, n_shards, **kwargs):
        """时间分片"""
        # 提取时间信息
        dated_docs = []
        undated_docs = []
        
        for doc in documents:
            timestamp = self._extract_timestamp(doc.metadata)
            if timestamp:
                dated_docs.append((doc, timestamp))
            else:
                undated_docs.append(doc)
        
        # 按时间排序
        dated_docs.sort(key=lambda x: x[1])
        
        # 创建时间分片
        shards = []
        
        if dated_docs:
            # 计算时间范围
            time_range = dated_docs[-1][1] - dated_docs[0][1]
            shard_duration = time_range / n_shards
            
            # 分配文档到分片
            current_shard = []
            current_end_time = dated_docs[0][1] + shard_duration
            
            for doc, timestamp in dated_docs:
                if timestamp <= current_end_time or len(current_shard) < len(dated_docs) // n_shards:
                    current_shard.append(doc)
                else:
                    shards.append(current_shard)
                    current_shard = [doc]
                    current_end_time = timestamp + shard_duration
            
            if current_shard:
                shards.append(current_shard)
        
        # 处理无时间戳的文档
        if undated_docs:
            # 均匀分配到现有分片
            for i, doc in enumerate(undated_docs):
                shard_idx = i % len(shards) if shards else 0
                if shards:
                    shards[shard_idx].append(doc)
                else:
                    # 如果没有分片，创建一个
                    shards.append([doc])
        
        # 确保有n_shards个分片
        while len(shards) < n_shards:
            shards.append([])
        
        # 添加分片元数据
        shard_metadata = []
        for i, shard in enumerate(shards):
            if shard:
                timestamps = [self._extract_timestamp(doc.metadata) for doc in shard]
                timestamps = [ts for ts in timestamps if ts]
                
                if timestamps:
                    time_range = (min(timestamps), max(timestamps))
                else:
                    time_range = (None, None)
            else:
                time_range = (None, None)
            
            shard_metadata.append({
                "shard_id": i,
                "document_count": len(shard),
                "time_range": time_range,
                "size_bytes": sum(len(doc.page_content.encode('utf-8')) for doc in shard)
            })
        
        return {
            "shards": shards,
            "metadata": shard_metadata,
            "method": "temporal"
        }
    
    def _size_based_sharding(self, documents, n_shards, **kwargs):
        """基于大小的分片"""
        # 计算每个文档的大小
        doc_sizes = []
        for doc in documents:
            size = len(doc.page_content.encode('utf-8'))
            doc_sizes.append((doc, size))
        
        # 按大小排序
        doc_sizes.sort(key=lambda x: x[1], reverse=True)
        
        # 使用最佳适应算法分配
        shards = [[] for _ in range(n_shards)]
        shard_sizes = [0] * n_shards
        
        for doc, size in doc_sizes:
            # 找到当前最小的分片
            min_shard_idx = shard_sizes.index(min(shard_sizes))
            shards[min_shard_idx].append(doc)
            shard_sizes[min_shard_idx] += size
        
        # 添加分片元数据
        shard_metadata = []
        for i, (shard, size) in enumerate(zip(shards, shard_sizes)):
            shard_metadata.append({
                "shard_id": i,
                "document_count": len(shard),
                "size_bytes": size,
                "avg_document_size": size / len(shard) if shard else 0
            })
        
        return {
            "shards": shards,
            "metadata": shard_metadata,
            "method": "size_based",
            "size_balance": self._calculate_size_balance(shard_sizes)
        }
    
    def _hybrid_sharding(self, documents, n_shards, **kwargs):
        """混合分片"""
        # 首先按语义分片
        semantic_result = self._semantic_sharding(documents, n_shards // 2, **kwargs)
        
        # 然后对每个语义分片进行时间分片
        final_shards = []
        final_metadata = []
        
        for i, semantic_shard in enumerate(semantic_result["shards"]):
            if semantic_shard:
                # 对语义分片进行时间分片
                temporal_shards = self._temporal_sharding(
                    semantic_shard, 
                    max(2, n_shards // len(semantic_result["shards"])),
                    **kwargs
                )["shards"]
                
                # 添加前缀标识
                for j, temp_shard in enumerate(temporal_shards):
                    if temp_shard:
                        final_shards.append(temp_shard)
                        final_metadata.append({
                            "shard_id": f"semantic_{i}_temporal_{j}",
                            "document_count": len(temp_shard),
                            "semantic_cluster": i,
                            "temporal_segment": j,
                            "size_bytes": sum(len(doc.page_content.encode('utf-8')) for doc in temp_shard)
                        })
        
        return {
            "shards": final_shards,
            "metadata": final_metadata,
            "method": "hybrid",
            "original_semantic_clusters": len(semantic_result["shards"])
        }
    
    def _compute_document_embedding(self, content):
        """计算文档嵌入"""
        from sentence_transformers import SentenceTransformer
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        
        # 如果文档太长，取前1000字符
        if len(content) > 1000:
            content = content[:1000]
        
        embedding = model.encode(content)
        return embedding.tolist()
    
    def _extract_shard_keywords(self, shard_docs, top_n=10):
        """提取分片关键词"""
        if not shard_docs:
            return []
        
        # 合并所有文档内容
        all_content = " ".join([doc.page_content for doc in shard_docs])
        
        # 提取关键词
        import jieba.analyse
        keywords = jieba.analyse.extract_tags(all_content, topK=top_n)
        
        return keywords
    
    def _extract_timestamp(self, metadata):
        """提取时间戳"""
        # 从元数据中提取时间信息
        timestamp_fields = ["timestamp", "created_at", "updated_at", "date", "publish_date"]
        
        for field in timestamp_fields:
            if field in metadata:
                value = metadata[field]
                try:
                    from datetime import datetime
                    if isinstance(value, str):
                        # 尝试解析常见时间格式
                        for fmt in ["%Y-%m-%d", "%Y-%m-%d %H:%M:%S", "%Y/%m/%d", "%Y年%m月%d日"]:
                            try:
                                return datetime.strptime(value, fmt)
                            except:
                                continue
                    elif isinstance(value, datetime):
                        return value
                except:
                    continue
        
        return None
    
    def _evaluate_clustering_quality(self, embeddings, labels):
        """评估聚类质量"""
        from sklearn.metrics import silhouette_score
        
        if len(set(labels)) < 2:
            return 0.0
        
        try:
            score = silhouette_score(embeddings, labels)
            return max(score, 0.0)  # 确保非负
        except:
            return 0.0
    
    def _calculate_size_balance(self, shard_sizes):
        """计算大小平衡度"""
        if not shard_sizes:
            return 1.0
        
        avg_size = sum(shard_sizes) / len(shard_sizes)
        if avg_size == 0:
            return 1.0
        
        # 计算相对标准差
        variance = sum((size - avg_size) ** 2 for size in shard_sizes) / len(shard_sizes)
        std_dev = variance ** 0.5
        cv = std_dev / avg_size  # 变异系数
        
        # 转换为平衡度 (0-1, 1表示完全平衡)
        balance = 1 / (1 + cv)
        return balance
```

### 3. 缓存和预取优化

#### 多级缓存系统

```python
class MultiLevelCache:
    """多级缓存系统"""
    
    def __init__(self, cache_levels=None):
        self.levels = cache_levels or [
            {"name": "L1", "type": "memory", "max_size": 1000, "ttl": 300},  # 5分钟
            {"name": "L2", "type": "redis", "max_size": 10000, "ttl": 3600},  # 1小时
            {"name": "L3", "type": "disk", "max_size": 100000, "ttl": 86400}  # 1天
        ]
        
        # 初始化缓存实例
        self.caches = self._initialize_caches()
        
        # 缓存统计
        self.stats = {
            "hits": {level["name"]: 0 for level in self.levels},
            "misses": {level["name"]: 0 for level in self.levels},
            "evictions": {level["name"]: 0 for level in self.levels}
        }
    
    def _initialize_caches(self):
        """初始化缓存实例"""
        caches = {}
        
        for level in self.levels:
            if level["type"] == "memory":
                caches[level["name"]] = MemoryCache(
                    max_size=level["max_size"],
                    ttl=level["ttl"]
                )
            elif level["type"] == "redis":
                caches[level["name"]] = RedisCache(
                    max_size=level["max_size"],
                    ttl=level["ttl"]
                )
            elif level["type"] == "disk":
                caches[level["name"]] = DiskCache(
                    max_size=level["max_size"],
                    ttl=level["ttl"]
                )
        
        return caches
    
    def get(self, key):
        """获取缓存值"""
        # 从L1到L3逐级查找
        for level_name in ["L1", "L2", "L3"]:
            cache = self.caches.get(level_name)
            if cache:
                value = cache.get(key)
                if value is not None:
                    # 命中，更新统计
                    self.stats["hits"][level_name] += 1
                    
                    # 提升到更高级缓存（如果不在L1）
                    if level_name != "L1":
                        self._promote_to_l1(key, value)
                    
                    return value
        
        # 未命中
        for level_name in ["L1", "L2", "L3"]:
            self.stats["misses"][level_name] += 1
        
        return None
    
    def set(self, key, value, ttl=None):
        """设置缓存值"""
        # 设置到所有缓存级别
        for level_name, cache in self.caches.items():
            level_ttl = ttl or self._get_level_ttl(level_name)
            cache.set(key, value, ttl=level_ttl)
    
    def _promote_to_l1(self, key, value):
        """提升到L1缓存"""
        l1_cache = self.caches.get("L1")
        if l1_cache:
            l1_cache.set(key, value, ttl=self._get_level_ttl("L1"))
    
    def _get_level_ttl(self, level_name):
        """获取缓存级别的TTL"""
        for level in self.levels:
            if level["name"] == level_name:
                return level["ttl"]
        return 300
    
    def get_stats(self):
        """获取缓存统计"""
        total_hits = sum(self.stats["hits"].values())
        total_misses = sum(self.stats["misses"].values())
        total_requests = total_hits + total_misses
        
        if total_requests > 0:
            hit_rate = total_hits / total_requests
        else:
            hit_rate = 0
        
        return {
            "hits": self.stats["hits"],
            "misses": self.stats["misses"],
            "evictions": self.stats["evictions"],
            "total_hits": total_hits,
            "total_misses": total_misses,
            "total_requests": total_requests,
            "hit_rate": hit_rate
        }
    
    def clear(self, level=None):
        """清理缓存"""
        if level:
            cache = self.caches.get(level)
            if cache:
                cache.clear()
        else:
            for cache in self.caches.values():
                cache.clear()

class MemoryCache:
    """内存缓存"""
    
    def __init__(self, max_size=1000, ttl=300):
        self.max_size = max_size
        self.ttl = ttl
        self.cache = {}
        self.access_times = {}
        
    def get(self, key):
        """获取值"""
        if key in self.cache:
            entry = self.cache[key]
            
            # 检查是否过期
            import time
            if time.time() - entry["timestamp"] > self.ttl:
                del self.cache[key]
                del self.access_times[key]
                return None
            
            # 更新访问时间
            self.access_times[key] = time.time()
            return entry["value"]
        
        return None
    
    def set(self, key, value, ttl=None):
        """设置值"""
        import time
        
        ttl = ttl or self.ttl
        
        # 如果缓存已满，淘汰最久未使用的
        if len(self.cache) >= self.max_size:
            self._evict_lru()
        
        self.cache[key] = {
            "value": value,
            "timestamp": time.time(),
            "ttl": ttl
        }
        self.access_times[key] = time.time()
    
    def _evict_lru(self):
        """淘汰最久未使用的条目"""
        if not self.access_times:
            return
        
        # 找到最久未使用的key
        lru_key = min(self.access_times, key=self.access_times.get)
        
        del self.cache[lru_key]
        del self.access_times[lru_key]
    
    def clear(self):
        """清空缓存"""
        self.cache.clear()
        self.access_times.clear()

class SemanticCache:
    """语义缓存"""
    
    def __init__(self, similarity_threshold=0.85, embedding_model=None):
        self.similarity_threshold = similarity_threshold
        self.embedding_model = embedding_model or self._load_default_model()
        self.cache_entries = []  # 存储(embedding, query, response)
        
    def get_similar(self, query, top_k=3):
        """获取语义相似的缓存条目"""
        if not self.cache_entries:
            return []
        
        # 计算查询嵌入
        query_embedding = self.embedding_model.encode(query)
        
        # 计算与所有缓存条目的相似度
        similarities = []
        for entry in self.cache_entries:
            cached_embedding, cached_query, cached_response = entry
            similarity = self._cosine_similarity(query_embedding, cached_embedding)
            
            if similarity >= self.similarity_threshold:
                similarities.append((similarity, cached_query, cached_response))
        
        # 按相似度排序
        similarities.sort(key=lambda x: x[0], reverse=True)
        
        return similarities[:top_k]
    
    def add(self, query, response):
        """添加新的缓存条目"""
        # 计算查询嵌入
        query_embedding = self.embedding_model.encode(query)
        
        # 添加到缓存
        self.cache_entries.append((query_embedding, query, response))
        
        # 限制缓存大小
        if len(self.cache_entries) > 1000:
            self.cache_entries = self.cache_entries[-1000:]
    
    def _load_default_model(self):
        """加载默认模型"""
        from sentence_transformers import SentenceTransformer
        return SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
```

#### 预测性预取

```python
class PredictivePrefetcher:
    """预测性预取器"""
    
    def __init__(self, prediction_model=None, prefetch_window=5):
        self.prediction_model = prediction_model
        self.prefetch_window = prefetch_window
        self.query_history = []
        self.patterns = {}
        
    def record_query(self, query, context=None):
        """记录查询"""
        self.query_history.append({
            "query": query,
            "timestamp": datetime.now().isoformat(),
            "context": context
        })
        
        # 保持历史长度
        if len(self.query_history) > 100:
            self.query_history = self.query_history[-100:]
        
        # 更新模式
        self._update_patterns()
    
    def predict_next_queries(self, current_query, n_predictions=3):
        """预测下一个查询"""
        predictions = []
        
        # 基于序列模式
        sequence_patterns = self._find_sequence_patterns(current_query)
        predictions.extend(sequence_patterns[:n_predictions])
        
        # 基于语义相似性
        if len(predictions) < n_predictions:
            semantic_similar = self._find_semantic_similar(current_query)
            predictions.extend(semantic_similar[:n_predictions - len(predictions)])
        
        # 基于会话主题
        if len(predictions) < n_predictions:
            session_topic_related = self._find_session_topic_related(current_query)
            predictions.extend(session_topic_related[:n_predictions - len(predictions)])
        
        return predictions[:n_predictions]
    
    def prefetch_data(self, predicted_queries, retrieval_system):
        """预取数据"""
        prefetched_data = {}
        
        for query in predicted_queries:
            try:
                # 执行预取检索
                results = retrieval_system.retrieve(query, limit=3)
                prefetched_data[query] = results
            except Exception as e:
                print(f"预取查询 '{query}' 失败: {e}")
        
        return prefetched_data
    
    def _update_patterns(self):
        """更新查询模式"""
        if len(self.query_history) < 3:
            return
        
        # 分析查询序列模式
        sequences = []
        for i in range(len(self.query_history) - 2):
            seq = (
                self.query_history[i]["query"],
                self.query_history[i+1]["query"],
                self.query_history[i+2]["query"]
            )
            sequences.append(seq)
        
        # 统计序列频率
        from collections import Counter
        seq_counts = Counter(sequences)
        
        # 更新模式库
        for seq, count in seq_counts.items():
            if count >= 2:  # 至少出现2次
                pattern_key = seq[:2]  # 以前两个查询作为模式键
                next_query = seq[2]
                
                if pattern_key not in self.patterns:
                    self.patterns[pattern_key] = {}
                
                if next_query not in self.patterns[pattern_key]:
                    self.patterns[pattern_key][next_query] = 0
                
                self.patterns[pattern_key][next_query] += count
    
    def _find_sequence_patterns(self, current_query):
        """查找序列模式"""
        predictions = []
        
        # 查找当前查询作为序列第二部分的情况
        for pattern_key, next_queries in self.patterns.items():
            if len(pattern_key) >= 2 and pattern_key[1] == current_query:
                # 找到模式，预测下一个查询
                for next_query, count in sorted(next_queries.items(), key=lambda x: x[1], reverse=True):
                    predictions.append((next_query, count, "sequence_pattern"))
        
        return [pred[0] for pred in predictions]
    
    def _find_semantic_similar(self, current_query):
        """查找语义相似的查询"""
        if len(self.query_history) < 2:
            return []
        
        # 计算当前查询与历史查询的语义相似性
        similarities = []
        
        from sentence_transformers import SentenceTransformer
        model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')
        current_embedding = model.encode(current_query)
        
        for i, hist_query in enumerate(self.query_history[:-1]):
            hist_embedding = model.encode(hist_query["query"])
            similarity = self._cosine_similarity(current_embedding, hist_embedding)
            
            if similarity > 0.7:
                # 找到相似的查询，看它后面跟了什么查询
                if i + 1 < len(self.query_history):
                    next_query = self.query_history[i + 1]["query"]
                    similarities.append((next_query, similarity, "semantic_similar"))
        
        # 按相似度排序
        similarities.sort(key=lambda x: x[1], reverse=True)
        
        return [sim[0] for sim in similarities]
    
    def _find_session_topic_related(self, current_query):
        """查找会话主题相关的查询"""
        # 提取当前会话的主题
        session_topic = self._extract_session_topic()
        
        if not session_topic:
            return []
        
        # 查找历史中同一主题下的查询序列
        topic_queries = []
        
        for i, hist_query in enumerate(self.query_history):
            if self._belongs_to_topic(hist_query["query"], session_topic):
                # 检查这个查询后面跟了什么
                if i + 1 < len(self.query_history):
                    next_query = self.query_history[i + 1]["query"]
                    if self._belongs_to_topic(next_query, session_topic):
                        topic_queries.append((next_query, 1.0, "topic_related"))
        
        # 去重
        unique_queries = []
        seen = set()
        
        for query, score, source in topic_queries:
            if query not in seen:
                seen.add(query)
                unique_queries.append(query)
        
        return unique_queries
    
    def _extract_session_topic(self):
        """提取会话主题"""
        if not self.query_history:
            return None
        
        # 使用最近5个查询提取关键词
        recent_queries = [q["query"] for q in self.query_history[-5:]]
        all_text = " ".join(recent_queries)
        
        import jieba.analyse
        keywords = jieba.analyse.extract_tags(all_text, topK=3)
        
        return keywords
    
    def _belongs_to_topic(self, query, topic_keywords):
        """检查查询是否属于某个主题"""
        for keyword in topic_keywords:
            if keyword in query:
                return True
        
        return False
```

---

## 🔍 检索过程优化

### 1. 混合检索算法优化

#### 自适应混合检索

```python
class AdaptiveHybridRetriever:
    """自适应混合检索器"""
    
    def __init__(self, vector_retriever, keyword_retriever, adaptation_strategy="dynamic"):
        self.vector_retriever = vector_retriever
        self.keyword_retriever = keyword_retriever
        self.adaptation_strategy = adaptation_strategy
        
        # 自适应参数
        self.vector_weight = 0.6
        self.keyword_weight = 0.4
        self.adaptation_history = []
        
        # 性能统计
        self.performance_stats = {
            "vector_success": 0,
            "keyword_success": 0,
            "hybrid_success": 0,
            "total_queries": 0
        }
    
    def retrieve(self, query, query_analysis=None, limit=10):
        """自适应检索"""
        self.performance_stats["total_queries"] += 1
        
        # 分析查询特征
        query_features = self._analyze_query_features(query, query_analysis)
        
        # 动态调整权重
        if self.adaptation_strategy == "dynamic":
            self._adapt_weights(query_features)
        
        # 并行执行两种检索
        vector_results = self.vector_retriever.retrieve(query, limit=limit * 2)
        keyword_results = self.keyword_retriever.retrieve(query, limit=limit * 2)
        
        # 融合结果
        fused_results = self._fuse_results(
            vector_results, 
            keyword_results, 
            query_features
        )
        
        # 记录性能
        self._record_performance(query_features, fused_results)
        
        return fused_results[:limit]
    
    def _analyze_query_features(self, query, query_analysis):
        """分析查询特征"""
        features = {}
        
        if query_analysis:
            # 使用已有的分析
            features.update(query_analysis)
        else:
            # 基础特征分析
            features["query_length"] = len(query)
            features["word_count"] = len(query.split())
            
            # 检测查询类型
            features["query_type"] = self._classify_query_type(query)
            
            # 计算术语特异性
            features["term_specificity"] = self._calculate_term_specificity(query)
        
        # 计算向量检索适用性
        features["vector_suitability"] = self._calculate_vector_suitability(features)
        
        # 计算关键词检索适用性
        features["keyword_suitability"] = self._calculate_keyword_suitability(features)
        
        return features
    
    def _classify_query_type(self, query):
        """分类查询类型"""
        query_lower = query.lower()
        
        type_patterns = {
            "factual": ["是什么", "什么是", "定义", "解释"],
            "procedural": ["如何", "怎么", "步骤", "方法", "教程"],
            "comparative": ["比较", "区别", "优劣", "vs", "对比"],
            "list": ["哪些", "列表", "种类", "类型"],
            "analytical": ["分析", "为什么", "原因", "影响", "评价"]
        }
        
        for qtype, patterns in type_patterns.items():
            for pattern in patterns:
                if pattern in query_lower:
                    return qtype
        
        return "general"
    
    def _calculate_term_specificity(self, query):
        """计算术语特异性"""
        # 简单实现：基于术语是否常见
        common_terms = ["的", "了", "在", "是", "我", "有", "和", "就", 
                       "不", "人", "都", "一", "上", "也", "很"]
        
        words = query.split()
        if not words:
            return 0.0
        
        specific_count = 0
        for word in words:
            if word not in common_terms and len(word) > 1:
                specific_count += 1
        
        return specific_count / len(words)
    
    def _calculate_vector_suitability(self, features):
        """计算向量检索适用性"""
        suitability = 0.5  # 基础分数
        
        # 基于查询类型
        query_type = features.get("query_type", "general")
        if query_type in ["factual", "analytical"]:
            suitability += 0.3
        elif query_type == "procedural":
            suitability += 0.1
        
        # 基于术语特异性
        term_specificity = features.get("term_specificity", 0.5)
        if term_specificity > 0.7:
            suitability += 0.2
        elif term_specificity < 0.3:
            suitability -= 0.1
        
        # 基于查询长度
        query_length = features.get("query_length", 0)
        if query_length > 20:
            suitability += 0.1
        elif query_length < 5:
            suitability -= 0.2
        
        return max(0.0, min(1.0, suitability))
    
    def _calculate_keyword_suitability(self, features):
        """计算关键词检索适用性"""
        suitability = 0.5  # 基础分数
        
        # 基于查询类型
        query_type = features.get("query_type", "general")
        if query_type in ["procedural", "list"]:
            suitability += 0.3
        
        # 基于术语特异性
        term_specificity = features.get("term_specificity", 0.5)
        if 0.4 <= term_specificity <= 0.7:
            suitability += 0.2
        elif term_specificity > 0.7:
            suitability += 0.1
        
        # 基于查询长度
        query_length = features.get("query_length", 0)
        if 5 <= query_length <= 15:
            suitability += 0.2
        
        return max(0.0, min(1.0, suitability))
    
    def _adapt_weights(self, query_features):
        """动态调整权重"""
        vector_suitability = query_features.get("vector_suitability", 0.5)
        keyword_suitability = query_features.get("keyword_suitability", 0.5)
        
        # 基于适用性调整权重
        total_suitability = vector_suitability + keyword_suitability
        if total_suitability > 0:
            self.vector_weight = vector_suitability / total_suitability
            self.keyword_weight = keyword_suitability / total_suitability
        
        # 基于历史性能微调
        self._adjust_based_on_history()
    
    def _adjust_based_on_history(self):
        """基于历史性能调整"""
        if len(self.adaptation_history) < 5:
            return
        
        # 分析最近的成功率
        recent_history = self.adaptation_history[-10:]
        
        vector_success_rate = sum(1 for h in recent_history if h.get("best_retriever") == "vector") / len(recent_history)
        keyword_success_rate = sum(1 for h in recent_history if h.get("best_retriever") == "keyword") / len(recent_history)
        
        # 微调权重
        adjustment = 0.05
        if vector_success_rate > keyword_success_rate + 0.1:
            self.vector_weight = min(0.8, self.vector_weight + adjustment)
            self.keyword_weight = max(0.2, self.keyword_weight - adjustment)
        elif keyword_success_rate > vector_success_rate + 0.1:
            self.keyword_weight = min(0.8, self.keyword_weight + adjustment)
            self.vector_weight = max(0.2, self.vector_weight - adjustment)
    
    def _fuse_results(self, vector_results, keyword_results, query_features):
        """融合结果"""
        fusion_method = self._select_fusion_method(query_features)
        
        if fusion_method == "weighted_rrf":
            return self._weighted_rrf_fusion(vector_results, keyword_results)
        elif fusion_method == "interleaved":
            return self._interleaved_fusion(vector_results, keyword_results)
        else:
            return self._reciprocal_rank_fusion(vector_results, keyword_results)
    
    def _select_fusion_method(self, query_features):
        """选择融合方法"""
        query_type = query_features.get("query_type", "general")
        
        if query_type == "factual":
            return "weighted_rrf"
        elif query_type == "comparative":
            return "interleaved"
        else:
            return "reciprocal_rank_fusion"
    
    def _weighted_rrf_fusion(self, vector_results, keyword_results):
        """加权RRF融合"""
        k = 60
        doc_scores = {}
        
        # 处理向量结果
        for rank, doc in enumerate(vector_results, 1):
            doc_id = doc.get("id", hash(doc.get("content", "")))
            rrf_score = self.vector_weight / (k + rank)
            
            doc_scores[doc_id] = {
                "doc": doc,
                "score": rrf_score,
                "sources": ["vector"]
            }
        
        # 处理关键词结果
        for rank, doc in enumerate(keyword_results, 1):
            doc_id = doc.get("id", hash(doc.get("content", "")))
            rrf_score = self.keyword_weight / (k + rank)
            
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
        
        return [item["doc"] for item in sorted_docs]
    
    def _interleaved_fusion(self, vector_results, keyword_results):
        """交错融合"""
        fused = []
        
        # 交替取结果
        max_len = max(len(vector_results), len(keyword_results))
        
        for i in range(max_len):
            if i < len(vector_results):
                fused.append(vector_results[i])
            if i < len(keyword_results):
                fused.append(keyword_results[i])
        
        # 去重
        seen_ids = set()
        deduplicated = []
        
        for doc in fused:
            doc_id = doc.get("id", hash(doc.get("content", "")))
            if doc_id not in seen_ids:
                seen_ids.add(doc_id)
                deduplicated.append(doc)
        
        return deduplicated
    
    def _reciprocal_rank_fusion(self, vector_results, keyword_results):
        """倒数排名融合"""
        k = 60
        doc_scores = {}
        
        # 处理向量结果
        for rank, doc in enumerate(vector_results, 1):
            doc_id = doc.get("id", hash(doc.get("content", "")))
            rrf_score = 1 / (k + rank)
            
            doc_scores[doc_id] = {
                "doc": doc,
                "score": rrf_score,
                "sources": ["vector"]
            }
        
        # 处理关键词结果
        for rank, doc in enumerate(keyword_results, 1):
            doc_id = doc.get("id", hash(doc.get("content", "")))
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
        
        return [item["doc"] for item in sorted_docs]
    
    def _record_performance(self, query_features, results):
        """记录性能"""
        # 评估哪种检索器贡献更大
        vector_count = sum(1 for doc in results if "vector" in doc.get("sources", []))
        keyword_count = sum(1 for doc in results if "keyword" in doc.get("sources", []))
        
        if vector_count > keyword_count:
            best_retriever = "vector"
            self.performance_stats["vector_success"] += 1
        elif keyword_count > vector_count:
            best_retriever = "keyword"
            self.performance_stats["keyword_success"] += 1
        else:
            best_retriever = "hybrid"
            self.performance_stats["hybrid_success"] += 1
        
        # 记录到历史
        self.adaptation_history.append({
            "timestamp": datetime.now().isoformat(),
            "query_features": query_features,
            "best_retriever": best_retriever,
            "weights": {"vector": self.vector_weight, "keyword": self.keyword_weight},
            "result_count": len(results)
        })
        
        # 保持历史长度
        if len(self.adaptation_history) > 100:
            self.adaptation_history = self.adaptation_history[-100:]
```

### 2. 近似最近邻搜索优化

#### HNSW参数优化

```python
class HNSWOptimizer:
    """HNSW优化器"""
    
    def __init__(self, default_params=None):
        self.default_params = default_params or {
            "M": 16,           # 每个节点的最大连接数
            "ef_construction": 200,  # 构建时的动态候选列表大小
            "ef_search": 50,   # 搜索时的动态候选列表大小
            "max_elements": 10000  # 索引最大元素数
        }
        
        self.param_ranges = {
            "M": (4, 64),
            "ef_construction": (50, 500),
            "ef_search": (10, 200)
        }
        
        self.performance_log = []
    
    def optimize_for_dataset(self, dataset_characteristics, performance_requirements):
        """为数据集优化参数"""
        # 分析数据集特征
        dataset_analysis = self._analyze_dataset(dataset_characteristics)
        
        # 基于特征选择初始参数
        initial_params = self._select_initial_params(dataset_analysis)
        
        # 基于性能要求调整
        tuned_params = self._tune_for_performance(initial_params, performance_requirements)
        
        return tuned_params
    
    def _analyze_dataset(self, characteristics):
        """分析数据集特征"""
        analysis = {}
        
        # 数据集大小
        n_elements = characteristics.get("n_elements", 1000)
        analysis["size_category"] = self._categorize_size(n_elements)
        
        # 向量维度
        dimension = characteristics.get("dimension", 768)
        analysis["dimension_category"] = self._categorize_dimension(dimension)
        
        # 数据分布
        distribution = characteristics.get("distribution", "unknown")
        analysis["distribution"] = distribution
        
        # 查询模式
        query_pattern = characteristics.get("query_pattern", "random")
        analysis["query_pattern"] = query_pattern
        
        return analysis
    
    def _categorize_size(self, n_elements):
        """分类数据集大小"""
        if n_elements < 1000:
            return "small"
        elif n_elements < 10000:
            return "medium"
        elif n_elements < 100000:
            return "large"
        else:
            return "very_large"
    
    def _categorize_dimension(self, dimension):
        """分类向量维度"""
        if dimension < 100:
            return "low"
        elif dimension < 500:
            return "medium"
        elif dimension < 1000:
            return "high"
        else:
            return "very_high"
    
    def _select_initial_params(self, dataset_analysis):
        """选择初始参数"""
        params = self.default_params.copy()
        
        size_category = dataset_analysis["size_category"]
        dimension_category = dataset_analysis["dimension_category"]
        
        # 基于数据集大小调整M
        if size_category == "small":
            params["M"] = 8
        elif size_category == "medium":
            params["M"] = 16
        elif size_category == "large":
            params["M"] = 32
        else:  # very_large
            params["M"] = 48
        
        # 基于维度调整ef_construction
        if dimension_category == "low":
            params["ef_construction"] = 100
        elif dimension_category == "medium":
            params["ef_construction"] = 200
        elif dimension_category == "high":
            params["ef_construction"] = 300
        else:  # very_high
            params["ef_construction"] = 400
        
        # 基于查询模式调整ef_search
        query_pattern = dataset_analysis.get("query_pattern", "random")
        if query_pattern == "clustered":
            params["ef_search"] = 30
        elif query_pattern == "diverse":
            params["ef_search"] = 80
        else:  # random
            params["ef_search"] = 50
        
        return params
    
    def _tune_for_performance(self, initial_params, requirements):
        """基于性能要求调优"""
        tuned_params = initial_params.copy()
        
        # 调整以符合延迟要求
        if "max_latency_ms" in requirements:
            max_latency = requirements["max_latency_ms"]
            
            if max_latency < 10:
                # 极低延迟要求
                tuned_params["ef_search"] = max(10, tuned_params["ef_search"] // 2)
                tuned_params["M"] = max(4, tuned_params["M"] // 2)
            
            elif max_latency < 50:
                # 低延迟要求
                tuned_params["ef_search"] = max(20, tuned_params["ef_search"] * 2 // 3)
            
            elif max_latency > 200:
                # 高延迟容忍
                tuned_params["ef_search"] = min(200, tuned_params["ef_search"] * 2)
        
        # 调整以符合精度要求
        if "min_recall" in requirements:
            min_recall = requirements["min_recall"]
            
            if min_recall > 0.95:
                # 高精度要求
                tuned_params["ef_search"] = min(200, tuned_params["ef_search"] * 2)
                tuned_params["ef_construction"] = min(500, tuned_params["ef_construction"] * 3 // 2)
            
            elif min_recall < 0.8:
                # 低精度容忍
                tuned_params["ef_search"] = max(10, tuned_params["ef_search"] // 2)
        
        # 调整以符合内存限制
        if "max_memory_mb" in requirements:
            max_memory = requirements["max_memory_mb"]
            
            # 估算内存使用
            estimated_memory = self._estimate_memory_usage(tuned_params)
            
            if estimated_memory > max_memory:
                # 需要减少内存使用
                # 减少M对内存影响最大
                while estimated_memory > max_memory and tuned_params["M"] > 4:
                    tuned_params["M"] = max(4, tuned_params["M"] - 4)
                    estimated_memory = self._estimate_memory_usage(tuned_params)
        
        return tuned_params
    
    def _estimate_memory_usage(self, params):
        """估算内存使用"""
        # 简化的内存估算公式
        # HNSW内存 ≈ M * n_elements * (dimension * 4 + overhead)
        
        n_elements = params.get("max_elements", 10000)
        M = params.get("M", 16)
        dimension = 768  # 假设维度
        
        # 每个向量的内存（浮点数）
        vector_memory = dimension * 4  # 4 bytes per float
        
        # 图连接的内存
        connections_memory = M * 4 * 2  # 每个连接存储邻居ID和距离
        
        # 总内存（字节）
        total_bytes = n_elements * (vector_memory + connections_memory)
        
        # 转换为MB
        total_mb = total_bytes / (1024 * 1024)
        
        # 加上索引开销（估计为20%）
        total_mb *= 1.2
        
        return total_mb
    
    def evaluate_params(self, params, test_dataset):
        """评估参数性能"""
        import time
        import hnswlib
        
        # 创建测试索引
        dimension = test_dataset["dimension"]
        n_elements = min(params["max_elements"], len(test_dataset["vectors"]))
        
        index = hnswlib.Index(space='cosine', dim=dimension)
        index.init_index(
            max_elements=n_elements,
            ef_construction=params["ef_construction"],
            M=params["M"]
        )
        
        # 添加数据
        vectors = test_dataset["vectors"][:n_elements]
        index.add_items(vectors)
        
        # 测试查询性能
        test_queries = test_dataset.get("queries", vectors[:10])
        
        latencies = []
        recalls = []
        
        for query in test_queries:
            start_time = time.time()
            
            # 设置ef_search
            index.set_ef(params["ef_search"])
            
            # 执行查询
            labels, distances = index.knn_query(query, k=10)
            
            end_time = time.time()
            latency = (end_time - start_time) * 1000  # 转换为毫秒
            latencies.append(latency)
            
            # 计算召回率（如果有ground truth）
            if "ground_truth" in test_dataset:
                gt = test_dataset["ground_truth"][len(recalls)]
                retrieved = set(labels[0])
                relevant = set(gt[:10])
                
                if relevant:
                    recall = len(retrieved & relevant) / len(relevant)
                    recalls.append(recall)
        
        # 计算统计
        avg_latency = sum(latencies) / len(latencies) if latencies else 0
        avg_recall = sum(recalls) / len(recalls) if recalls else 0
        
        # 记录性能
        performance = {
            "params": params.copy(),
            "avg_latency_ms": avg_latency,
            "avg_recall": avg_recall,
            "memory_mb": self._estimate_memory_usage(params),
            "test_time": datetime.now().isoformat()
        }
        
        self.performance_log.append(performance)
        
        return performance
    
    def auto_tune(self, dataset_characteristics, requirements, n_iterations=20):
        """自动调优"""
        import random
        
        best_performance = None
        best_params = None
        
        for i in range(n_iterations):
            # 生成候选参数
            if i == 0:
                # 第一次使用基于规则的参数
                candidate_params = self._select_initial_params(dataset_characteristics)
            else:
                # 后续迭代随机搜索
                candidate_params = self._generate_random_params()
            
            # 基于要求调整
            candidate_params = self._tune_for_performance(candidate_params, requirements)
            
            # 评估性能（在实际应用中需要使用测试数据集）
            # 这里简化为模拟评估
            simulated_performance = self._simulate_performance(candidate_params, dataset_characteristics)
            
            # 计算适应度分数
            fitness = self._calculate_fitness(simulated_performance, requirements)
            
            # 更新最佳参数
            if best_performance is None or fitness > best_performance["fitness"]:
                best_performance = {
                    "params": candidate_params,
                    "performance": simulated_performance,
                    "fitness": fitness,
                    "iteration": i
                }
                best_params = candidate_params
        
        return best_performance
    
    def _generate_random_params(self):
        """生成随机参数"""
        params = {}
        
        for param_name, (min_val, max_val) in self.param_ranges.items():
            if param_name == "M":
                # M通常为4的倍数
                value = random.randint(min_val // 4, max_val // 4) * 4
            else:
                value = random.randint(min_val, max_val)
            
            params[param_name] = value
        
        params["max_elements"] = self.default_params["max_elements"]
        
        return params
    
    def _simulate_performance(self, params, dataset_characteristics):
        """模拟性能（用于演示）"""
        # 在实际应用中应使用真实评估
        
        # 基于参数的简单模拟
        latency_factor = (params["ef_search"] / 50) * (params["M"] / 16)
        recall_factor = min(1.0, params["ef_search"] / 100)
        
        simulated = {
            "latency_ms": 10 * latency_factor,
            "recall": 0.8 * recall_factor,
            "memory_mb": self._estimate_memory_usage(params)
        }
        
        return simulated
    
    def _calculate_fitness(self, performance, requirements):
        """计算适应度分数"""
        fitness = 0.0
        
        # 延迟分数
        if "max_latency_ms" in requirements:
            max_latency = requirements["max_latency_ms"]
            latency = performance["latency_ms"]
            
            if latency <= max_latency:
                latency_score = 1.0
            else:
                latency_score = max(0.0, 1.0 - (latency - max_latency) / max_latency)
            
            fitness += latency_score * 0.4
        
        # 召回分数
        if "min_recall" in requirements:
            min_recall = requirements["min_recall"]
            recall = performance["recall"]
            
            if recall >= min_recall:
                recall_score = 1.0
            else:
                recall_score = max(0.0, recall / min_recall)
            
            fitness += recall_score * 0.4
        
        # 内存分数
        if "max_memory_mb" in requirements:
            max_memory = requirements["max_memory_mb"]
            memory = performance["memory_mb"]
            
            if memory <= max_memory:
                memory_score = 1.0
            else:
                memory_score = max(0.0, 1.0 - (memory - max_memory) / max_memory)
            
            fitness += memory_score * 0.2
        
        return fitness
```

### 3. 实时性能监控和调优

```python
class RealTimePerformanceMonitor:
    """实时性能监控器"""
    
    def __init__(self, alert_thresholds=None):
        self.alert_thresholds = alert_thresholds or {
            "latency_p95_ms": 1000,
            "error_rate": 0.05,
            "memory_usage_percent": 80,
            "queue_length": 100
        }
        
        self.metrics_history = {
            "latency": [],
            "throughput": [],
            "error_rate": [],
            "memory_usage": [],
            "cache_hit_rate": []
        }
        
        self.alerts = []
        self.last_alert_time = {}
    
    def record_metric(self, metric_name, value, timestamp=None):
        """记录指标"""
        if timestamp is None:
            timestamp = datetime.now()
        
        entry = {
            "timestamp": timestamp,
            "value": value,
            "metric": metric_name
        }
        
        self.metrics_history[metric_name].append(entry)
        
        # 保持历史长度
        if len(self.metrics_history[metric_name]) > 1000:
            self.metrics_history[metric_name] = self.metrics_history[metric_name][-1000:]
        
        # 检查是否需要告警
        self._check_alerts(metric_name, value, timestamp)
    
    def _check_alerts(self, metric_name, value, timestamp):
        """检查告警"""
        threshold = self.alert_thresholds.get(metric_name)
        
        if threshold is None:
            return
        
        # 检查是否超过阈值
        if value > threshold:
            # 检查是否最近已经告警过
            last_alert = self.last_alert_time.get(metric_name)
            
            if last_alert is None or (timestamp - last_alert).total_seconds() > 300:  # 5分钟冷却
                # 生成告警
                alert = {
                    "timestamp": timestamp,
                    "metric": metric_name,
                    "value": value,
                    "threshold": threshold,
                    "severity": self._determine_severity(metric_name, value, threshold)
                }
                
                self.alerts.append(alert)
                self.last_alert_time[metric_name] = timestamp
                
                # 触发告警处理
                self._handle_alert(alert)
    
    def _determine_severity(self, metric_name, value, threshold):
        """确定告警严重性"""
        exceed_ratio = value / threshold
        
        if exceed_ratio > 2.0:
            return "critical"
        elif exceed_ratio > 1.5:
            return "high"
        elif exceed_ratio > 1.2:
            return "medium"
        else:
            return "low"
    
    def _handle_alert(self, alert):
        """处理告警"""
        metric_name = alert["metric"]
        severity = alert["severity"]
        
        print(f"[{severity.upper()}] 告警: {metric_name} = {alert['value']} > {alert['threshold']}")
        
        # 根据告警类型采取行动
        if metric_name == "latency_p95_ms":
            self._handle_latency_alert(alert)
        elif metric_name == "error_rate":
            self._handle_error_alert(alert)
        elif metric_name == "memory_usage_percent":
            self._handle_memory_alert(alert)
    
    def _handle_latency_alert(self, alert):
        """处理延迟告警"""
        # 可能的优化措施
        optimizations = [
            "增加ef_search参数以降低召回率换取速度",
            "减少检索的top_k数量",
            "启用更激进的缓存策略",
            "减少查询复杂度分析",
            "分流部分查询到备用系统"
        ]
        
        print("建议优化措施:")
        for i, opt in enumerate(optimizations[:3], 1):
            print(f"  {i}. {opt}")
    
    def get_performance_summary(self, time_window_minutes=30):
        """获取性能摘要"""
        import statistics
        
        summary = {}
        now = datetime.now()
        window_start = now - timedelta(minutes=time_window_minutes)
        
        for metric_name, history in self.metrics_history.items():
            # 过滤时间窗口内的数据
            recent_values = [
                entry["value"] for entry in history
                if entry["timestamp"] >= window_start
            ]
            
            if recent_values:
                summary[metric_name] = {
                    "count": len(recent_values),
                    "mean": statistics.mean(recent_values),
                    "median": statistics.median(recent_values),
                    "p95": self._percentile(recent_values, 95),
                    "p99": self._percentile(recent_values, 99),
                    "min": min(recent_values),
                    "max": max(recent_values)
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
    
    def detect_anomalies(self, metric_name, window_size=20, std_threshold=2.0):
        """检测异常点"""
        history = self.metrics_history.get(metric_name, [])
        
        if len(history) < window_size * 2:
            return []
        
        # 提取最近的值
        recent_values = [entry["value"] for entry in history[-window_size*2:]]
        
        anomalies = []
        
        for i in range(window_size, len(recent_values)):
            # 使用滑动窗口
            window = recent_values[i-window_size:i]
            current_value = recent_values[i]
            
            # 计算统计
            import statistics
            try:
                window_mean = statistics.mean(window)
                window_std = statistics.stdev(window) if len(window) > 1 else 0
                
                if window_std > 0:
                    z_score = abs(current_value - window_mean) / window_std
                    
                    if z_score > std_threshold:
                        timestamp = history[-len(recent_values)+i]["timestamp"]
                        anomalies.append({
                            "timestamp": timestamp,
                            "metric": metric_name,
                            "value": current_value,
                            "window_mean": window_mean,
                            "z_score": z_score
                        })
            except:
                continue
        
        return anomalies
    
    def generate_optimization_recommendations(self, performance_summary):
        """生成优化建议"""
        recommendations = []
        
        # 延迟优化建议
        latency_p95 = performance_summary.get("latency", {}).get("p95", 0)
        if latency_p95 > 500:
            recommendations.append({
                "category": "latency",
                "priority": "high",
                "suggestion": "减少向量检索的ef_search参数，从50降至30",
                "expected_improvement": "延迟降低30-40%",
                "risk": "可能降低召回率2-5%"
            })
        
        # 内存优化建议
        memory_usage = performance_summary.get("memory_usage", {}).get("mean", 0)
        if memory_usage > 70:
            recommendations.append({
                "category": "memory",
                "priority": "medium",
                "suggestion": "启用向量量化，将向量从float32转换为int8",
                "expected_improvement": "内存使用减少75%",
                "risk": "可能降低检索精度3-8%"
            })
        
        # 缓存优化建议
        cache_hit_rate = performance_summary.get("cache_hit_rate", {}).get("mean", 0)
        if cache_hit_rate < 0.3:
            recommendations.append({
                "category": "cache",
                "priority": "low",
                "suggestion": "增加语义缓存容量和TTL",
                "expected_improvement": "缓存命中率提升20-30%",
                "risk": "内存使用增加10-20%"
            })
        
        return recommendations
```

---

## 📝 实践建议

### 1. 检索优化实施优先级

| 优化类别 | 具体技术 | 预期效果 | 实施难度 | 优先级 |
|---------|---------|---------|---------|--------|
| **查询优化** | 查询扩展、重写 | 检索相关性+20-30% | 低 | 高 |
| **索引优化** | HNSW参数调优 | 检索速度+50-100% | 中 | 高 |
| **缓存优化** | 多级缓存、语义缓存 | 缓存命中率+30-50% | 低 | 中 |
| **路由优化** | 智能查询路由 | 资源利用率+20-40% | 中 | 中 |
| **预取优化** | 预测性预取 | 首字节时间-30-50% | 高 | 低 |

### 2. 性能监控指标体系

```python
class RAGPerformanceDashboard:
    """RAG性能仪表板"""
    
    def __init__(self, monitoring_endpoints):
        self.monitors = {
            "latency": LatencyMonitor(),
            "accuracy": AccuracyMonitor(),
            "resource": ResourceMonitor(),
            "business": BusinessMetricsMonitor()
        }
        
    def get_comprehensive_report(self):
        """获取综合报告"""
        report = {
            "summary": self._generate_summary(),
            "detailed_metrics": self._collect_detailed_metrics(),
            "anomalies": self._detect_anomalies(),
            "recommendations": self._generate_recommendations(),
            "trends": self._analyze_trends()
        }
        
        return report
    
    def _generate_summary(self):
        """生成摘要"""
        summary = {
            "overall_health": "healthy",  # healthy, degraded, critical
            "key_metrics": {
                "p95_latency_ms": 0,
                "accuracy": 0,
                "throughput_qps": 0,
                "error_rate": 0
            },
            "alerts": {
                "critical": 0,
                "warning": 0,
                "info": 0
            }
        }
        
        return summary
```

### 3. 持续优化工作流

```
监控 → 分析 → 实验 → 部署 → 验证
  ↑                           ↓
  └───────────────────────────┘
```

1. **监控**：实时收集性能指标
2. **分析**：识别瓶颈和优化机会
3. **实验**：A/B测试优化策略
4. **部署**：生产环境部署验证的优化
5. **验证**：验证优化效果，形成闭环

---

## 🚀 下一步

完成今天的课程后，您应该能够：

1. 实施预检索优化策略，包括查询分析和扩展
2. 设计智能查询路由和索引分片方案
3. 优化混合检索算法和参数配置
4. 实现高效的缓存和预取机制
5. 建立实时性能监控和自动调优系统

**下一课**：RAG优化-03 - 后检索优化与多模态

下一课: [[RAG优化-03-后检索优化与多模态.md]]
