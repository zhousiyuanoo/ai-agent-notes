---
tags:
  - RAG
  - 评估
  - 基础
  - RAG
  - 评估
  - 基础
---

# RAG系统应用评估-01: 评估方法与指标

## 📖 课程概述

本课程深入探讨RAG系统的评估方法、指标体系和常用工具。课程涵盖评估的基本原理、不同类型评估的应用场景、核心评估指标的计算方法，以及通过医疗实战案例演示完整的评估流程。掌握RAG系统评估是确保系统质量、优化性能的关键环节。

---

## 🔍 评估方法

### 1. 评估的重要性

#### 为什么需要评估RAG系统？

RAG系统评估是确保系统质量和可靠性的关键环节，具有以下重要意义：

| 评估维度 | 重要性 | 后果（无评估） |
|---------|--------|--------------|
| **准确性** | 确保答案正确可靠 | 用户获得错误信息，信任丧失 |
| **相关性** | 确保答案与问题相关 | 回答偏离主题，用户体验差 |
| **完整性** | 确保答案全面充分 | 关键信息缺失，决策失误 |
| **效率** | 确保系统响应迅速 | 用户等待时间长，放弃使用 |
| **稳定性** | 确保系统稳定运行 | 频繁崩溃，服务不可用 |

#### 评估的挑战

```python
class RAGEvaluationChallenges:
    """RAG系统评估面临的挑战"""
    
    CHALLENGES = {
        "subjectivity": {
            "description": "评估主观性强",
            "examples": ["什么是'好'的回答？", "相关性如何量化？"],
            "solutions": ["定义清晰的评估标准", "使用多人评估取平均"]
        },
        
        "comprehensiveness": {
            "description": "评估维度多且复杂",
            "examples": ["检索质量", "生成质量", "系统性能"],
            "solutions": ["分层评估", "关键指标优先"]
        },
        
        "resource_intensive": {
            "description": "评估资源消耗大",
            "examples": ["人工评估耗时", "自动化评估需要标注数据"],
            "solutions": ["混合评估策略", "主动学习减少标注"]
        },
        
        "dynamic_environment": {
            "description": "环境动态变化",
            "examples": ["数据更新", "用户行为变化", "模型升级"],
            "solutions": ["持续评估", "监控指标"]
        }
    }
```

### 2. 评估方法分类

#### 人工评估 vs 自动评估

```python
class EvaluationMethods:
    """评估方法分类"""
    
    METHODS = {
        "human_evaluation": {
            "description": "人工评估",
            "strengths": ["灵活性强", "可评估复杂质量", "人类直觉"],
            "weaknesses": ["成本高", "速度慢", "主观性强", "难以规模化"],
            "best_for": ["最终质量验证", "用户体验评估", "复杂任务"],
            "implementation": "人工标注平台"
        },
        
        "automatic_evaluation": {
            "description": "自动评估",
            "strengths": ["速度快", "成本低", "可重复", "可规模化"],
            "weaknesses": ["依赖指标", "可能不准确", "难以评估复杂质量"],
            "best_for": ["开发迭代", "A/B测试", "性能监控"],
            "implementation": "评估脚本/工具"
        },
        
        "hybrid_evaluation": {
            "description": "混合评估",
            "strengths": ["结合两者优点", "平衡质量与效率", "灵活适应"],
            "weaknesses": ["实施复杂", "需要协调"],
            "best_for": ["生产系统", "关键应用", "长期优化"],
            "implementation": "人工+自动管道"
        }
    }
    
    def select_method(self, stage, resources, criticality):
        """根据场景选择评估方法"""
        
        selection_rules = {
            "development": "automatic_evaluation",  # 开发阶段：自动评估快速迭代
            "testing": "hybrid_evaluation",         # 测试阶段：混合评估平衡
            "production": "hybrid_evaluation",      # 生产阶段：混合确保质量
            "research": "human_evaluation",         # 研究阶段：人工深入评估
        }
        
        # 根据关键性调整
        if criticality == "high":
            return "human_evaluation" if resources >= "medium" else "hybrid_evaluation"
        
        return selection_rules.get(stage, "hybrid_evaluation")
```

#### 离线评估 vs 在线评估

```python
class EvaluationTiming:
    """评估时机分类"""
    
    TIMING_TYPES = {
        "offline_evaluation": {
            "description": "离线评估",
            "timing": "系统部署前或定期",
            "data": "静态测试集",
            "strengths": ["全面深入", "可重复", "不影响用户"],
            "weaknesses": ["可能过时", "无法反映真实使用"],
            "metrics": ["准确性", "召回率", "精确率", "F1分数"]
        },
        
        "online_evaluation": {
            "description": "在线评估",
            "timing": "系统运行中实时",
            "data": "真实用户查询",
            "strengths": ["反映真实使用", "及时发现问题", "动态适应"],
            "weaknesses": ["可能影响用户体验", "数据噪声大", "实现复杂"],
            "metrics": ["响应时间", "用户满意度", "点击率", "留存率"]
        },
        
        "canary_evaluation": {
            "description": "金丝雀评估",
            "timing": "新版本发布时",
            "data": "部分用户流量",
            "strengths": ["降低风险", "渐进式发布", "真实环境测试"],
            "weaknesses": ["需要分流机制", "数据不完整"],
            "metrics": ["A/B测试指标", "错误率", "性能对比"]
        }
    }
    
    def create_evaluation_pipeline(self, system_maturity):
        """创建评估管道"""
        pipelines = {
            "early_development": [
                {"stage": "开发", "method": "offline", "focus": "基本功能"},
                {"stage": "测试", "method": "offline", "focus": "准确性"}
            ],
            
            "pre_production": [
                {"stage": "功能测试", "method": "offline", "focus": "全面测试"},
                {"stage": "压力测试", "method": "offline", "focus": "性能"},
                {"stage": "用户测试", "method": "canary", "focus": "用户体验"}
            ],
            
            "production": [
                {"stage": "监控", "method": "online", "focus": "实时指标"},
                {"stage": "定期评估", "method": "offline", "focus": "深度分析"},
                {"stage": "A/B测试", "method": "canary", "focus": "优化验证"}
            ]
        }
        
        return pipelines.get(system_maturity, pipelines["production"])
```

### 3. 评估流程设计

#### 系统化评估流程

```python
class SystematicEvaluationPipeline:
    """系统化评估流程"""
    
    def __init__(self, test_dataset, evaluators=None):
        self.test_dataset = test_dataset
        self.evaluators = evaluators or self._create_default_evaluators()
        self.results = {}
        
    def _create_default_evaluators(self):
        """创建默认评估器"""
        return {
            "retrieval_evaluator": RetrievalEvaluator(),
            "generation_evaluator": GenerationEvaluator(),
            "performance_evaluator": PerformanceEvaluator(),
            "user_experience_evaluator": UserExperienceEvaluator()
        }
    
    def run_full_evaluation(self, rag_system, evaluation_scope="all"):
        """运行完整评估"""
        print(f"开始评估RAG系统，评估范围: {evaluation_scope}")
        
        # 1. 准备阶段
        self._prepare_evaluation()
        
        # 2. 执行评估
        evaluation_results = {}
        
        if evaluation_scope in ["all", "retrieval"]:
            evaluation_results["retrieval"] = self._evaluate_retrieval(rag_system)
        
        if evaluation_scope in ["all", "generation"]:
            evaluation_results["generation"] = self._evaluate_generation(rag_system)
        
        if evaluation_scope in ["all", "performance"]:
            evaluation_results["performance"] = self._evaluate_performance(rag_system)
        
        if evaluation_scope in ["all", "user_experience"]:
            evaluation_results["user_experience"] = self._evaluate_user_experience(rag_system)
        
        # 3. 分析结果
        analysis = self._analyze_results(evaluation_results)
        
        # 4. 生成报告
        report = self._generate_report(evaluation_results, analysis)
        
        print("评估完成")
        return report
    
    def _prepare_evaluation(self):
        """准备评估"""
        print("准备评估环境...")
        # 验证测试数据集
        self._validate_test_dataset()
        # 准备评估工具
        self._setup_evaluation_tools()
    
    def _validate_test_dataset(self):
        """验证测试数据集"""
        required_fields = ["query", "relevant_docs", "reference_answer"]
        
        for i, item in enumerate(self.test_dataset):
            for field in required_fields:
                if field not in item:
                    print(f"警告: 测试项{i}缺少字段: {field}")
    
    def _setup_evaluation_tools(self):
        """设置评估工具"""
        # 初始化各种评估工具
        print("设置评估工具...")
    
    def _evaluate_retrieval(self, rag_system):
        """评估检索性能"""
        print("评估检索性能...")
        return self.evaluators["retrieval_evaluator"].evaluate(
            rag_system.retriever, self.test_dataset
        )
    
    def _evaluate_generation(self, rag_system):
        """评估生成质量"""
        print("评估生成质量...")
        return self.evaluators["generation_evaluator"].evaluate(
            rag_system.generator, self.test_dataset
        )
    
    def _evaluate_performance(self, rag_system):
        """评估系统性能"""
        print("评估系统性能...")
        return self.evaluators["performance_evaluator"].evaluate(rag_system)
    
    def _analyze_results(self, evaluation_results):
        """分析评估结果"""
        analysis = {
            "strengths": [],
            "weaknesses": [],
            "recommendations": [],
            "overall_score": 0.0
        }
        
        # 分析各部分结果
        for component, results in evaluation_results.items():
            if "score" in results:
                analysis["overall_score"] += results["score"] * self._get_component_weight(component)
            
            # 识别优势和不足
            if results.get("strengths"):
                analysis["strengths"].extend(results["strengths"])
            
            if results.get("weaknesses"):
                analysis["weaknesses"].extend(results["weaknesses"])
            
            if results.get("recommendations"):
                analysis["recommendations"].extend(results["recommendations"])
        
        return analysis
    
    def _get_component_weight(self, component):
        """获取组件权重"""
        weights = {
            "retrieval": 0.4,
            "generation": 0.4,
            "performance": 0.1,
            "user_experience": 0.1
        }
        return weights.get(component, 0.25)
    
    def _generate_report(self, evaluation_results, analysis):
        """生成评估报告"""
        report = {
            "evaluation_summary": {
                "timestamp": self._get_timestamp(),
                "test_dataset_size": len(self.test_dataset),
                "components_evaluated": list(evaluation_results.keys())
            },
            "detailed_results": evaluation_results,
            "analysis": analysis,
            "executive_summary": self._create_executive_summary(analysis)
        }
        
        return report
    
    def _create_executive_summary(self, analysis):
        """创建执行摘要"""
        summary = f"""
评估摘要:
- 总体得分: {analysis['overall_score']:.2f}/1.00
- 主要优势: {', '.join(analysis['strengths'][:3]) if analysis['strengths'] else '无'}
- 关键问题: {', '.join(analysis['weaknesses'][:3]) if analysis['weaknesses'] else '无'}
- 首要建议: {analysis['recommendations'][0] if analysis['recommendations'] else '无特定建议'}
"""
        return summary.strip()
```

---

## 📊 评估类型和评估指标

### 1. 检索质量评估

#### 检索评估指标详解

```python
class RetrievalMetrics:
    """检索质量评估指标"""
    
    def __init__(self, test_queries):
        self.test_queries = test_queries
        self.metrics = {}
    
    def calculate_all_metrics(self, retrieved_docs, relevant_docs, k_values=[1, 3, 5, 10]):
        """计算所有检索指标"""
        results = {}
        
        for k in k_values:
            results[f"recall@{k}"] = self.calculate_recall(retrieved_docs, relevant_docs, k)
            results[f"precision@{k}"] = self.calculate_precision(retrieved_docs, relevant_docs, k)
            results[f"f1@{k}"] = self.calculate_f1(retrieved_docs, relevant_docs, k)
        
        results["mrr"] = self.calculate_mrr(retrieved_docs, relevant_docs)
        results["map"] = self.calculate_map(retrieved_docs, relevant_docs)
        results["ndcg"] = self.calculate_ndcg(retrieved_docs, relevant_docs)
        
        self.metrics = results
        return results
    
    def calculate_recall(self, retrieved, relevant, k):
        """计算召回率@k"""
        if not relevant:
            return 0.0
        
        retrieved_k = retrieved[:k]
        retrieved_set = set(retrieved_k)
        relevant_set = set(relevant)
        
        intersection = len(retrieved_set & relevant_set)
        return intersection / len(relevant_set)
    
    def calculate_precision(self, retrieved, relevant, k):
        """计算精确率@k"""
        if not retrieved:
            return 0.0
        
        retrieved_k = retrieved[:k]
        retrieved_set = set(retrieved_k)
        relevant_set = set(relevant)
        
        intersection = len(retrieved_set & relevant_set)
        return intersection / len(retrieved_k)
    
    def calculate_f1(self, retrieved, relevant, k):
        """计算F1分数@k"""
        precision = self.calculate_precision(retrieved, relevant, k)
        recall = self.calculate_recall(retrieved, relevant, k)
        
        if precision + recall == 0:
            return 0.0
        
        return 2 * (precision * recall) / (precision + recall)
    
    def calculate_mrr(self, retrieved, relevant):
        """计算平均倒数排名"""
        if not relevant:
            return 0.0
        
        relevant_set = set(relevant)
        
        for rank, doc_id in enumerate(retrieved, 1):
            if doc_id in relevant_set:
                return 1.0 / rank
        
        return 0.0
    
    def calculate_map(self, retrieved, relevant):
        """计算平均精度均值"""
        if not relevant:
            return 0.0
        
        relevant_set = set(relevant)
        precision_values = []
        
        num_correct = 0
        for rank, doc_id in enumerate(retrieved, 1):
            if doc_id in relevant_set:
                num_correct += 1
                precision_at_k = num_correct / rank
                precision_values.append(precision_at_k)
        
        if not precision_values:
            return 0.0
        
        return sum(precision_values) / len(relevant_set)
    
    def calculate_ndcg(self, retrieved, relevant, k=10):
        """计算归一化折损累积增益"""
        # 简化的NDCG计算
        # 实际实现需要考虑相关性分数
        
        if not relevant:
            return 0.0
        
        retrieved_k = retrieved[:k]
        relevant_set = set(relevant)
        
        # 计算DCG
        dcg = 0.0
        for i, doc_id in enumerate(retrieved_k, 1):
            if doc_id in relevant_set:
                # 相关性分数为1（相关），否则为0
                relevance = 1.0
                dcg += relevance / (np.log2(i + 1))
        
        # 计算理想DCG
        ideal_relevant = min(len(relevant_set), k)
        idcg = sum(1.0 / (np.log2(i + 1)) for i in range(1, ideal_relevant + 1))
        
        if idcg == 0:
            return 0.0
        
        return dcg / idcg
    
    def generate_retrieval_report(self):
        """生成检索评估报告"""
        if not self.metrics:
            return "尚未计算指标"
        
        report = "检索性能评估报告\n"
        report += "=" * 50 + "\n\n"
        
        # 基础指标
        report += "基础指标:\n"
        for k in [1, 3, 5, 10]:
            recall_key = f"recall@{k}"
            precision_key = f"precision@{k}"
            f1_key = f"f1@{k}"
            
            if recall_key in self.metrics:
                report += f"  @{k}: Recall={self.metrics[recall_key]:.3f}, "
                report += f"Precision={self.metrics[precision_key]:.3f}, "
                report += f"F1={self.metrics[f1_key]:.3f}\n"
        
        # 高级指标
        report += "\n高级指标:\n"
        for key in ["mrr", "map", "ndcg"]:
            if key in self.metrics:
                report += f"  {key.upper()}: {self.metrics[key]:.3f}\n"
        
        # 分析建议
        report += "\n分析建议:\n"
        suggestions = self._generate_suggestions()
        for suggestion in suggestions:
            report += f"  • {suggestion}\n"
        
        return report
    
    def _generate_suggestions(self):
        """生成优化建议"""
        suggestions = []
        
        # 基于Recall@5的建议
        recall_5 = self.metrics.get("recall@5", 0)
        if recall_5 < 0.3:
            suggestions.append("召回率较低，考虑扩大检索范围或优化检索策略")
        elif recall_5 > 0.8:
            suggestions.append("召回率优秀，可考虑优化精确率")
        
        # 基于Precision@5的建议
        precision_5 = self.metrics.get("precision@5", 0)
        if precision_5 < 0.3:
            suggestions.append("精确率较低，考虑添加重排序或过滤机制")
        
        # 基于MRR的建议
        mrr = self.metrics.get("mrr", 0)
        if mrr < 0.5:
            suggestions.append("平均排名较低，优化检索排序算法")
        
        if not suggestions:
            suggestions.append("检索性能良好，持续监控")
        
        return suggestions
```

#### 检索质量评估实践

```python
class RetrievalEvaluationPractice:
    """检索质量评估实践"""
    
    def evaluate_semantic_retrieval(self, retriever, test_queries):
        """评估语义检索"""
        results = {
            "semantic": self._evaluate_retrieval_type(retriever, test_queries, "semantic"),
            "analysis": {}
        }
        
        # 分析语义检索特点
        results["analysis"]["strengths"] = [
            "擅长处理语义相似但不完全匹配的查询",
            "对同义词和近义词有较好理解",
            "适合概念性、抽象性查询"
        ]
        
        results["analysis"]["weaknesses"] = [
            "可能忽略精确关键词匹配",
            "对专有名词和术语可能不敏感",
            "计算成本较高"
        ]
        
        return results
    
    def evaluate_keyword_retrieval(self, retriever, test_queries):
        """评估关键词检索"""
        results = {
            "keyword": self._evaluate_retrieval_type(retriever, test_queries, "keyword"),
            "analysis": {}
        }
        
        # 分析关键词检索特点
        results["analysis"]["strengths"] = [
            "检索速度快，计算成本低",
            "精确匹配关键词，适合术语查询",
            "对拼写错误容忍度低（可视为优点）"
        ]
        
        results["analysis"]["weaknesses"] = [
            "无法处理语义相似性",
            "对同义词和近义词不敏感",
            "可能错过概念性相关文档"
        ]
        
        return results
    
    def evaluate_hybrid_retrieval(self, semantic_retriever, keyword_retriever, test_queries):
        """评估混合检索"""
        # 分别评估
        semantic_results = self.evaluate_semantic_retrieval(semantic_retriever, test_queries)
        keyword_results = self.evaluate_keyword_retrieval(keyword_retriever, test_queries)
        
        # 模拟混合检索（这里简化）
        hybrid_metrics = {}
        for k in [1, 3, 5, 10]:
            semantic_recall = semantic_results["semantic"].get(f"recall@{k}", 0)
            keyword_recall = keyword_results["keyword"].get(f"recall@{k}", 0)
            
            # 假设混合检索能取两者优点
            hybrid_recall = max(semantic_recall, keyword_recall) * 1.1  # 假设有10%提升
            hybrid_recall = min(hybrid_recall, 1.0)
            
            hybrid_metrics[f"recall@{k}"] = hybrid_recall
        
        results = {
            "hybrid": hybrid_metrics,
            "comparison": {
                "semantic": semantic_results["semantic"],
                "keyword": keyword_results["keyword"],
                "hybrid": hybrid_metrics
            },
            "analysis": {
                "recommendation": "混合检索通常能结合语义和关键词检索的优点，建议在生产环境中使用",
                "fusion_methods": ["RRF (Reciprocal Rank Fusion)", "加权融合", "学习排序"]
            }
        }
        
        return results
    
    def _evaluate_retrieval_type(self, retriever, test_queries, retrieval_type):
        """评估特定检索类型"""
        metrics_calculator = RetrievalMetrics(test_queries)
        
        all_metrics = []
        for query_data in test_queries:
            query = query_data["query"]
            relevant_docs = query_data.get("relevant_docs", [])
            
            # 执行检索（这里简化）
            # 实际应用中需要调用retriever.retrieve(query)
            retrieved_docs = self._simulate_retrieval(query, relevant_docs, retrieval_type)
            
            # 计算指标
            metrics = metrics_calculator.calculate_all_metrics(
                retrieved_docs, relevant_docs, k_values=[1, 3, 5, 10]
            )
            all_metrics.append(metrics)
        
        # 聚合指标
        aggregated = {}
        for key in all_metrics[0].keys():
            values = [m[key] for m in all_metrics]
            aggregated[key] = sum(values) / len(values)
        
        return aggregated
    
    def _simulate_retrieval(self, query, relevant_docs, retrieval_type):
        """模拟检索结果（用于演示）"""
        # 这里简化模拟
        # 实际应用中应使用真实的检索器
        
        import random
        
        # 确保包含一些相关文档
        retrieved = []
        
        # 添加相关文档（模拟检索效果）
        if relevant_docs and random.random() > 0.3:  # 70%概率检索到相关文档
            # 添加1-3个相关文档
            num_relevant = random.randint(1, min(3, len(relevant_docs)))
            retrieved.extend(random.sample(relevant_docs, num_relevant))
        
        # 添加一些不相关文档
        total_retrieved = random.randint(5, 15)
        while len(retrieved) < total_retrieved:
            fake_doc = f"fake_doc_{random.randint(1000, 9999)}"
            if fake_doc not in retrieved:
                retrieved.append(fake_doc)
        
        # 打乱顺序
        random.shuffle(retrieved)
        
        return retrieved
```

### 2. 生成质量评估

#### 生成评估指标

```python
class GenerationMetrics:
    """生成质量评估指标"""
    
    def __init__(self, llm_evaluator=None):
        self.llm_evaluator = llm_evaluator or self._create_default_evaluator()
    
    def _create_default_evaluator(self):
        """创建默认LLM评估器"""
        try:
            from llama_index.llms.openai import OpenAI
            return OpenAI(model="gpt-3.5-turbo", temperature=0)
        except ImportError:
            return None
    
    def evaluate_answer_quality(self, query, generated_answer, reference_answer=None, context=None):
        """评估回答质量"""
        evaluation = {
            "relevance": self._evaluate_relevance(query, generated_answer, context),
            "accuracy": self._evaluate_accuracy(generated_answer, reference_answer, context),
            "completeness": self._evaluate_completeness(query, generated_answer, reference_answer),
            "fluency": self._evaluate_fluency(generated_answer),
            "overall_score": 0.0
        }
        
        # 计算总体分数
        weights = {
            "relevance": 0.3,
            "accuracy": 0.3,
            "completeness": 0.2,
            "fluency": 0.2
        }
        
        for metric, weight in weights.items():
            evaluation["overall_score"] += evaluation[metric] * weight
        
        return evaluation
    
    def _evaluate_relevance(self, query, answer, context=None):
        """评估相关性"""
        # 使用LLM评估相关性
        if self.llm_evaluator:
            prompt = f"""评估以下回答与问题的相关性。

问题: {query}
回答: {answer}

请评估回答是否直接、充分地回答了问题。
输出一个0-1之间的分数，1表示完全相关，0表示完全不相关。
只输出分数，不要有其他内容。"""
            
            try:
                response = self.llm_evaluator.complete(prompt)
                score = float(str(response).strip())
                return max(0.0, min(1.0, score))
            except:
                pass
        
        # 回退：基于文本相似度
        return self._text_similarity_score(query, answer)
    
    def _evaluate_accuracy(self, answer, reference_answer, context=None):
        """评估准确性"""
        if not reference_answer:
            # 没有参考答案，使用基于上下文的评估
            return self._evaluate_accuracy_without_reference(answer, context)
        
        # 使用LLM比较答案
        if self.llm_evaluator:
            prompt = f"""比较以下两个回答的准确性。

参考答案: {reference_answer}
生成回答: {answer}

请评估生成回答与参考答案在事实信息上的一致性。
输出一个0-1之间的分数，1表示完全准确，0表示完全不准确。
只输出分数，不要有其他内容。"""
            
            try:
                response = self.llm_evaluator.complete(prompt)
                score = float(str(response).strip())
                return max(0.0, min(1.0, score))
            except:
                pass
        
        # 回退：文本相似度
        return self._text_similarity_score(answer, reference_answer)
    
    def _evaluate_completeness(self, query, answer, reference_answer=None):
        """评估完整性"""
        # 检查是否回答了问题的所有部分
        question_keywords = set(query.lower().split())
        answer_keywords = set(answer.lower().split())
        
        # 简单实现：检查问题关键词是否在回答中出现
        matched_keywords = question_keywords & answer_keywords
        completeness = len(matched_keywords) / max(1, len(question_keywords))
        
        return completeness
    
    def _evaluate_fluency(self, answer):
        """评估流畅度"""
        # 基于句子结构和长度
        import re
        
        sentences = re.split(r'[。！？!?]', answer)
        sentences = [s.strip() for s in sentences if s.strip()]
        
        if not sentences:
            return 0.0
        
        # 检查句子长度
        lengths = [len(s) for s in sentences]
        avg_length = sum(lengths) / len(lengths)
        
        # 理想句子长度在10-50字符之间
        if 10 <= avg_length <= 50:
            fluency = 0.8
        elif 5 <= avg_length <= 100:
            fluency = 0.6
        else:
            fluency = 0.4
        
        # 检查重复和语法问题
        problem_patterns = [
            r'。。', r'！！', r'？？',  # 重复标点
            r'\s{3,}',  # 多个空格
            r'[a-zA-Z][\u4e00-\u9fa5]|[\u4e00-\u9fa5][a-zA-Z]'  # 中英文混合无空格
        ]
        
        for pattern in problem_patterns:
            if re.search(pattern, answer):
                fluency -= 0.1
        
        return max(0.0, min(1.0, fluency))
    
    def _text_similarity_score(self, text1, text2):
        """计算文本相似度分数"""
        if not text1 or not text2:
            return 0.0
        
        # 使用简单的Jaccard相似度
        words1 = set(text1.lower().split())
        words2 = set(text2.lower().split())
        
        if not words1 or not words2:
            return 0.0
        
        intersection = len(words1 & words2)
        union = len(words1 | words2)
        
        return intersection / union
    
    def _evaluate_accuracy_without_reference(self, answer, context):
        """在没有参考答案时评估准确性"""
        if not context:
            return 0.5  # 无法评估
        
        # 检查回答是否与上下文一致
        # 简单实现：检查回答中的关键信息是否出现在上下文中
        answer_sentences = answer.split('。')
        context_lower = context.lower()
        
        matching_sentences = 0
        for sentence in answer_sentences:
            if len(sentence.strip()) > 10:  # 非空句子
                # 提取关键词
                keywords = sentence.lower().split()[:5]  # 取前5个词作为关键词
                
                # 检查关键词是否在上下文中出现
                keyword_in_context = sum(1 for kw in keywords if kw in context_lower)
                
                if keyword_in_context >= 2:  # 至少2个关键词匹配
                    matching_sentences += 1
        
        accuracy = matching_sentences / max(1, len(answer_sentences))
        return accuracy
```

#### 基于LLM的自动评估

```python
class LLMBasedEvaluator:
    """基于LLM的自动评估器"""
    
    def __init__(self, llm_model=None):
        self.llm = llm_model or self._create_default_llm()
        self.evaluation_templates = self._create_evaluation_templates()
    
    def _create_default_llm(self):
        """创建默认LLM"""
        from llama_index.llms.openai import OpenAI
        return OpenAI(model="gpt-3.5-turbo", temperature=0)
    
    def _create_evaluation_templates(self):
        """创建评估模板"""
        return {
            "relevance": """请评估以下回答与问题的相关性。

问题: {query}
回答: {answer}

请从0-10分打分，其中:
10分: 回答完全相关，直接解决了问题
5分: 回答部分相关，但可能不够直接
0分: 回答完全不相关

请先简要说明理由，然后给出分数。

评估:""",
            
            "accuracy": """请评估以下回答的准确性。

问题: {query}
上下文: {context}
回答: {answer}

请基于上下文评估回答的事实准确性。
从0-10分打分，其中:
10分: 所有事实都准确，与上下文一致
5分: 大部分事实准确，可能有小错误
0分: 事实完全不准确或与上下文矛盾

请先简要说明理由，然后给出分数。

评估:""",
            
            "completeness": """请评估以下回答的完整性。

问题: {query}
回答: {answer}

请评估回答是否全面回答了问题的所有方面。
从0-10分打分，其中:
10分: 全面回答了问题的所有方面
5分: 回答了主要方面，但遗漏了一些细节
0分: 只回答了问题的很小一部分或完全未回答

请先简要说明理由，然后给出分数。

评估:""",
            
            "overall": """请从整体上评估以下问答的质量。

问题: {query}
上下文: {context}
回答: {answer}

请综合考虑相关性、准确性、完整性和流畅度。
从0-10分打分，其中:
10分: 完美回答，各方面都优秀
5分: 中等质量，有改进空间
0分: 质量很差，基本不可用

请先简要说明理由，然后给出分数。

评估:"""
        }
    
    def evaluate_with_llm(self, query, answer, context=None, metric="overall"):
        """使用LLM进行评估"""
        template = self.evaluation_templates.get(metric, self.evaluation_templates["overall"])
        
        # 填充模板
        prompt = template.format(
            query=query,
            answer=answer,
            context=context or "无上下文"
        )
        
        try:
            response = self.llm.complete(prompt)
            response_text = str(response).strip()
            
            # 解析分数
            score = self._extract_score_from_response(response_text)
            
            return {
                "score": score,
                "explanation": response_text,
                "metric": metric
            }
            
        except Exception as e:
            print(f"LLM评估失败: {e}")
            return {
                "score": 5.0,  # 默认中等分数
                "explanation": f"评估失败: {e}",
                "metric": metric
            }
    
    def _extract_score_from_response(self, response_text):
        """从响应中提取分数"""
        import re
        
        # 尝试匹配分数模式
        patterns = [
            r'(\d+(?:\.\d+)?)/10',  # 8.5/10
            r'分数[:：]\s*(\d+(?:\.\d+)?)',  # 分数: 8.5
            r'得分[:：]\s*(\d+(?:\.\d+)?)',  # 得分: 8.5
            r'(\d+(?:\.\d+)?)\s*分',  # 8.5分
        ]
        
        for pattern in patterns:
            match = re.search(pattern, response_text)
            if match:
                try:
                    score = float(match.group(1))
                    # 转换为0-1范围
                    return min(1.0, max(0.0, score / 10.0))
                except ValueError:
                    continue
        
        # 如果找不到分数，尝试提取数字
        numbers = re.findall(r'\b\d+(?:\.\d+)?\b', response_text)
        if numbers:
            try:
                score = float(numbers[0])
                return min(1.0, max(0.0, score / 10.0))
            except ValueError:
                pass
        
        # 默认返回0.5
        return 0.5
    
    def batch_evaluate(self, evaluation_data, metrics=None):
        """批量评估"""
        if metrics is None:
            metrics = ["relevance", "accuracy", "completeness", "overall"]
        
        results = {}
        
        for metric in metrics:
            print(f"评估指标: {metric}")
            metric_results = []
            
            for data in evaluation_data:
                result = self.evaluate_with_llm(
                    query=data["query"],
                    answer=data["answer"],
                    context=data.get("context"),
                    metric=metric
                )
                metric_results.append(result["score"])
            
            # 计算平均分
            if metric_results:
                results[metric] = {
                    "average_score": sum(metric_results) / len(metric_results),
                    "min_score": min(metric_results),
                    "max_score": max(metric_results),
                    "std_dev": self._calculate_std_dev(metric_results)
                }
        
        return results
    
    def _calculate_std_dev(self, values):
        """计算标准差"""
        if len(values) <= 1:
            return 0.0
        
        import math
        
        mean = sum(values) / len(values)
        variance = sum((x - mean) ** 2 for x in values) / len(values)
        return math.sqrt(variance)
```

### 3. 系统性能评估

#### 性能指标评估

```python
class PerformanceEvaluator:
    """系统性能评估器"""
    
    def __init__(self, warmup_iterations=3):
        self.warmup_iterations = warmup_iterations
        self.metrics_history = []
    
    def evaluate_system_performance(self, rag_system, test_queries, iterations=10):
        """评估系统性能"""
        print(f"开始性能评估，测试查询数: {len(test_queries)}，迭代次数: {iterations}")
        
        performance_metrics = {
            "latency": self._measure_latency(rag_system, test_queries, iterations),
            "throughput": self._measure_throughput(rag_system, test_queries, iterations),
            "resource_usage": self._measure_resource_usage(rag_system, test_queries),
            "scalability": self._assess_scalability(rag_system, test_queries)
        }
        
        # 综合性能评分
        performance_metrics["overall_performance_score"] = self._calculate_overall_score(performance_metrics)
        
        self.metrics_history.append(performance_metrics)
        return performance_metrics
    
    def _measure_latency(self, rag_system, test_queries, iterations):
        """测量延迟"""
        import time
        
        latencies = []
        
        # 预热
        print("执行预热...")
        for _ in range(self.warmup_iterations):
            for query_data in test_queries[:3]:  # 只预热前3个查询
                rag_system.query(query_data["query"])
        
        # 正式测量
        print("测量延迟...")
        for i in range(iterations):
            iteration_latencies = []
            
            for query_data in test_queries:
                query = query_data["query"]
                
                start_time = time.time()
                rag_system.query(query)
                end_time = time.time()
                
                latency = (end_time - start_time) * 1000  # 转换为毫秒
                iteration_latencies.append(latency)
            
            avg_latency = sum(iteration_latencies) / len(iteration_latencies)
            latencies.append(avg_latency)
        
        # 分析延迟
        latency_analysis = {
            "average_ms": sum(latencies) / len(latencies),
            "p50_ms": self._percentile(latencies, 50),
            "p95_ms": self._percentile(latencies, 95),
            "p99_ms": self._percentile(latencies, 99),
            "min_ms": min(latencies),
            "max_ms": max(latencies),
            "std_dev_ms": self._std_dev(latencies)
        }
        
        return latency_analysis
    
    def _measure_throughput(self, rag_system, test_queries, iterations):
        """测量吞吐量"""
        import time
        import concurrent.futures
        
        throughput_results = []
        
        # 测试不同并发级别
        concurrency_levels = [1, 2, 4, 8]
        
        for concurrency in concurrency_levels:
            print(f"测试并发级别: {concurrency}")
            
            # 并发执行查询
            with concurrent.futures.ThreadPoolExecutor(max_workers=concurrency) as executor:
                start_time = time.time()
                
                # 提交任务
                futures = []
                for _ in range(iterations):
                    for query_data in test_queries:
                        future = executor.submit(rag_system.query, query_data["query"])
                        futures.append(future)
                
                # 等待完成
                concurrent.futures.wait(futures)
                end_time = time.time()
            
            total_queries = len(test_queries) * iterations
            total_time = end_time - start_time
            
            throughput_qps = total_queries / total_time
            
            throughput_results.append({
                "concurrency": concurrency,
                "throughput_qps": throughput_qps,
                "total_queries": total_queries,
                "total_time_s": total_time
            })
        
        return throughput_results
    
    def _measure_resource_usage(self, rag_system, test_queries):
        """测量资源使用"""
        import psutil
        import os
        
        resource_usage = {
            "memory": {},
            "cpu": {}
        }
        
        # 测量前状态
        process = psutil.Process(os.getpid())
        initial_memory = process.memory_info().rss / 1024 / 1024  # MB
        initial_cpu = process.cpu_percent(interval=0.1)
        
        # 执行查询
        for query_data in test_queries[:10]:  # 只测试前10个查询
            rag_system.query(query_data["query"])
        
        # 测量后状态
        final_memory = process.memory_info().rss / 1024 / 1024  # MB
        final_cpu = process.cpu_percent(interval=0.1)
        
        resource_usage["memory"] = {
            "initial_mb": initial_memory,
            "final_mb": final_memory,
            "increase_mb": final_memory - initial_memory,
            "increase_percent": ((final_memory - initial_memory) / initial_memory * 100) if initial_memory > 0 else 0
        }
        
        resource_usage["cpu"] = {
            "initial_percent": initial_cpu,
            "final_percent": final_cpu,
            "increase_percent": final_cpu - initial_cpu
        }
        
        return resource_usage
    
    def _assess_scalability(self, rag_system, test_queries):
        """评估可扩展性"""
        # 这里简化实现
        # 实际中需要测试不同数据规模和硬件配置
        
        scalability_assessment = {
            "horizontal_scalability": {
                "score": 0.7,  # 0-1分数
                "assessment": "系统支持水平扩展，但需要手动配置",
                "recommendations": ["实现自动扩缩容", "优化状态共享"]
            },
            "vertical_scalability": {
                "score": 0.8,
                "assessment": "垂直扩展性好，增加资源可提升性能",
                "recommendations": ["监控资源利用率", "优化内存使用"]
            },
            "data_scalability": {
                "score": 0.6,
                "assessment": "数据规模增大时性能下降明显",
                "recommendations": ["优化索引结构", "实现分级存储"]
            }
        }
        
        return scalability_assessment
    
    def _percentile(self, values, percentile):
        """计算百分位数"""
        if not values:
            return 0.0
        
        import numpy as np
        return float(np.percentile(values, percentile))
    
    def _std_dev(self, values):
        """计算标准差"""
        if len(values) <= 1:
            return 0.0
        
        import math
        
        mean = sum(values) / len(values)
        variance = sum((x - mean) ** 2 for x in values) / len(values)
        return math.sqrt(variance)
    
    def _calculate_overall_score(self, performance_metrics):
        """计算总体性能分数"""
        # 权重分配
        weights = {
            "latency": 0.4,
            "throughput": 0.3,
            "resource_usage": 0.2,
            "scalability": 0.1
        }
        
        overall_score = 0.0
        
        # 延迟分数（越低越好）
        latency_score = self._calculate_latency_score(performance_metrics["latency"])
        overall_score += latency_score * weights["latency"]
        
        # 吞吐量分数（越高越好）
        throughput_score = self._calculate_throughput_score(performance_metrics["throughput"])
        overall_score += throughput_score * weights["throughput"]
        
        # 资源使用分数（越低越好）
        resource_score = self._calculate_resource_score(performance_metrics["resource_usage"])
        overall_score += resource_score * weights["resource_usage"]
        
        # 可扩展性分数
        scalability_score = performance_metrics["scalability"]["horizontal_scalability"]["score"]
        overall_score += scalability_score * weights["scalability"]
        
        return overall_score
    
    def _calculate_latency_score(self, latency_metrics):
        """计算延迟分数"""
        avg_latency = latency_metrics["average_ms"]
        
        # 评分标准（毫秒）
        if avg_latency < 100:
            return 1.0
        elif avg_latency < 500:
            return 0.8
        elif avg_latency < 1000:
            return 0.6
        elif avg_latency < 2000:
            return 0.4
        else:
            return 0.2
    
    def _calculate_throughput_score(self, throughput_results):
        """计算吞吐量分数"""
        # 取最高并发级别的吞吐量
        if not throughput_results:
            return 0.5
        
        max_throughput = max(result["throughput_qps"] for result in throughput_results)
        
        # 评分标准（QPS）
        if max_throughput > 100:
            return 1.0
        elif max_throughput > 50:
            return 0.8
        elif max_throughput > 20:
            return 0.6
        elif max_throughput > 10:
            return 0.4
        else:
            return 0.2
    
    def _calculate_resource_score(self, resource_usage):
        """计算资源使用分数"""
        memory_increase = resource_usage["memory"]["increase_mb"]
        
        # 评分标准（内存增加MB）
        if memory_increase < 100:
            return 1.0
        elif memory_increase < 500:
            return 0.8
        elif memory_increase < 1000:
            return 0.6
        else:
            return 0.4
```

---

## 🛠️ 常用的评估工具介绍

### 1. 开源评估工具

#### RAGAS评估框架

```python
class RAGASEvaluator:
    """RAGAS评估框架集成"""
    
    def __init__(self):
        self.available_metrics = self._get_ragas_metrics()
    
    def _get_ragas_metrics(self):
        """获取RAGAS支持的指标"""
        return {
            "retrieval_metrics": [
                "context_relevancy",      # 上下文相关性
                "context_recall",         # 上下文召回率
                "context_precision"       # 上下文精确率
            ],
            "generation_metrics": [
                "faithfulness",           # 忠实度（基于事实）
                "answer_relevancy",       # 回答相关性
                "answer_correctness"      # 回答正确性
            ],
            "end_to_end_metrics": [
                "answer_similarity",      # 回答相似度
                "aspect_critique"         # 方面评价
            ]
        }
    
    def evaluate_with_ragas(self, evaluation_data, metrics_to_use=None):
        """使用RAGAS进行评估"""
        try:
            from ragas.metrics import (
                faithfulness,
                answer_relevancy,
                context_recall,
                context_precision
            )
            from ragas import evaluate
            from datasets import Dataset
            
            # 准备数据
            dataset_dict = {
                "question": [d["query"] for d in evaluation_data],
                "answer": [d["answer"] for d in evaluation_data],
                "contexts": [d.get("contexts", []) for d in evaluation_data],
                "ground_truth": [d.get("reference_answer", "") for d in evaluation_data]
            }
            
            dataset = Dataset.from_dict(dataset_dict)
            
            # 选择指标
            if metrics_to_use is None:
                metrics_to_use = [faithfulness, answer_relevancy]
            
            # 执行评估
            result = evaluate(dataset, metrics=metrics_to_use)
            
            return {
                "success": True,
                "scores": result.to_pandas().to_dict(),
                "summary": self._summarize_ragas_results(result)
            }
            
        except ImportError as e:
            print(f"RAGAS未安装: {e}")
            return {
                "success": False,
                "error": "RAGAS未安装，请使用 'pip install ragas' 安装",
                "alternative": "使用内置评估器"
            }
    
    def _summarize_ragas_results(self, ragas_result):
        """总结RAGAS结果"""
        # 这里需要根据实际RAGAS输出格式进行调整
        summary = {
            "average_scores": {},
            "recommendations": []
        }
        
        # 示例总结
        summary["average_scores"] = {
            "faithfulness": 0.85,
            "answer_relevancy": 0.78,
            "context_recall": 0.92
        }
        
        summary["recommendations"] = [
            "忠实度较高，回答基本基于事实",
            "回答相关性有改进空间",
            "上下文召回率优秀"
        ]
        
        return summary
```

#### TruLens评估工具

```python
class TruLensEvaluator:
    """TruLens评估工具集成"""
    
    def __init__(self, app_id="rag_system"):
        self.app_id = app_id
        self.feedback_functions = self._create_feedback_functions()
    
    def _create_feedback_functions(self):
        """创建反馈函数"""
        try:
            from trulens_eval import Feedback, Tru
            from trulens_eval.feedback import Groundedness
            
            # 这里简化，实际需要完整配置
            feedbacks = {
                "relevance": Feedback(...),  # 实际需要配置
                "groundedness": Feedback(...),
                "helpfulness": Feedback(...)
            }
            
            return feedbacks
            
        except ImportError:
            print("TruLens未安装")
            return {}
    
    def evaluate_with_trulens(self, rag_system, test_queries):
        """使用TruLens进行评估"""
        try:
            from trulens_eval import Tru
            
            tru = Tru()
            tru.reset_database()
            
            # 记录评估
            records = []
            for query_data in test_queries:
                query = query_data["query"]
                
                # 这里需要实际调用rag_system并记录
                # 简化实现
                record = {
                    "app_id": self.app_id,
                    "input": query,
                    "output": "模拟输出",  # 实际需要获取真实输出
                    "context": query_data.get("context", "")
                }
                records.append(record)
            
            # 实际应用中需要使用TruLens的Record和App
            print(f"评估完成，共评估 {len(records)} 个查询")
            
            return {
                "success": True,
                "records_count": len(records),
                "dashboard_url": "http://localhost:8501"  # TruLens仪表板
            }
            
        except ImportError as e:
            print(f"TruLens未安装: {e}")
            return {
                "success": False,
                "error": "TruLens未安装"
            }
```

#### 其他评估工具

```python
class OtherEvaluationTools:
    """其他评估工具介绍"""
    
    TOOLS = {
        "langsmith": {
            "description": "LangChain官方评估平台",
            "strengths": ["与LangChain深度集成", "可视化强", "生产就绪"],
            "weaknesses": ["需要API密钥", "有成本", "依赖LangChain"],
            "use_cases": ["LangChain应用评估", "生产监控", "团队协作"],
            "installation": "pip install langsmith"
        },
        
        "deep_eval": {
            "description": "轻量级评估框架",
            "strengths": ["简单易用", "支持自定义指标", "开源免费"],
            "weaknesses": ["功能相对基础", "社区较小"],
            "use_cases": ["快速原型评估", "学术研究", "小规模项目"],
            "installation": "pip install deepeval"
        },
        
        "bert_score": {
            "description": "基于BERT的文本相似度评估",
            "strengths": ["语义相似度准确", "无需人工标注", "标准化"],
            "weaknesses": ["计算成本高", "对短文本效果有限"],
            "use_cases": ["自动评估相似度", "多语言评估", "研究论文"],
            "installation": "pip install bert-score"
        },
        
        "rouge": {
            "description": "文本摘要评估标准",
            "strengths": ["广泛使用", "计算快速", "多个变体"],
            "weaknesses": ["基于词汇重叠", "语义理解有限"],
            "use_cases": ["摘要评估", "机器翻译评估", "文本生成"],
            "installation": "pip install rouge"
        },
        
        "bleu": {
            "description": "机器翻译评估标准",
            "strengths": ["工业标准", "简单高效", "可解释性强"],
            "weaknesses": ["对同义词不敏感", "偏向短句"],
            "use_cases": ["翻译质量评估", "文本生成", "多语言应用"],
            "installation": "pip install nltk (包含BLEU实现)"
        }
    }
    
    def select_tool(self, requirements):
        """根据需求选择评估工具"""
        tool_scores = {}
        
        for tool_name, tool_info in self.TOOLS.items():
            score = 0
            
            # 集成复杂度
            if requirements.get("integration_ease") == "high" and "简单易用" in tool_info["strengths"]:
                score += 2
            
            # 成本考虑
            if requirements.get("budget") == "low" and "开源免费" in tool_info["strengths"]:
                score += 2
            
            # 功能需求
            if requirements.get("advanced_features") and "生产就绪" in tool_info["strengths"]:
                score += 2
            
            # 技术栈匹配
            if requirements.get("tech_stack") == "langchain" and tool_name == "langsmith":
                score += 3
            
            tool_scores[tool_name] = score
        
        if not tool_scores:
            return "deep_eval"  # 默认
        
        return max(tool_scores, key=tool_scores.get)
```

### 2. 自定义评估工具开发

#### 评估工具框架

```python
class CustomEvaluationFramework:
    """自定义评估框架"""
    
    def __init__(self, config=None):
        self.config = config or {}
        self.metrics = {}
        self.results_storage = {}
        
    def define_metric(self, name, calculation_function, weight=1.0, description=""):
        """定义自定义指标"""
        self.metrics[name] = {
            "function": calculation_function,
            "weight": weight,
            "description": description,
            "history": []
        }
        
        print(f"定义指标: {name} (权重: {weight})")
    
    def evaluate_single(self, query, answer, context=None, reference=None):
        """评估单个问答"""
        evaluation_results = {}
        
        for metric_name, metric_info in self.metrics.items():
            try:
                # 计算指标
                score = metric_info["function"](query, answer, context, reference)
                
                # 存储结果
                evaluation_results[metric_name] = {
                    "score": score,
                    "weight": metric_info["weight"],
                    "description": metric_info["description"]
                }
                
                # 更新历史
                metric_info["history"].append(score)
                
            except Exception as e:
                print(f"指标 {metric_name} 计算失败: {e}")
                evaluation_results[metric_name] = {
                    "score": 0.0,
                    "error": str(e),
                    "weight": metric_info["weight"]
                }
        
        # 计算综合分数
        evaluation_results["composite_score"] = self._calculate_composite_score(evaluation_results)
        
        return evaluation_results
    
    def _calculate_composite_score(self, evaluation_results):
        """计算综合分数"""
        total_weighted_score = 0.0
        total_weight = 0.0
        
        for metric_name, result in evaluation_results.items():
            if metric_name == "composite_score":
                continue
            
            if "score" in result and isinstance(result["score"], (int, float)):
                weight = result.get("weight", 1.0)
                total_weighted_score += result["score"] * weight
                total_weight += weight
        
        if total_weight == 0:
            return 0.0
        
        return total_weighted_score / total_weight
    
    def batch_evaluate(self, evaluation_data):
        """批量评估"""
        all_results = []
        
        for i, data in enumerate(evaluation_data):
            print(f"评估第 {i+1}/{len(evaluation_data)} 个样本")
            
            result = self.evaluate_single(
                query=data["query"],
                answer=data["answer"],
                context=data.get("context"),
                reference=data.get("reference_answer")
            )
            
            all_results.append(result)
        
        # 汇总统计
        summary = self._summarize_batch_results(all_results)
        
        return {
            "individual_results": all_results,
            "summary": summary
        }
    
    def _summarize_batch_results(self, all_results):
        """汇总批量评估结果"""
        if not all_results:
            return {}
        
        summary = {
            "metric_statistics": {},
            "overall_statistics": {}
        }
        
        # 收集所有指标的分数
        metric_scores = {}
        
        for result in all_results:
            for metric_name, metric_result in result.items():
                if metric_name == "composite_score":
                    continue
                
                if "score" in metric_result and isinstance(metric_result["score"], (int, float)):
                    if metric_name not in metric_scores:
                        metric_scores[metric_name] = []
                    
                    metric_scores[metric_name].append(metric_result["score"])
        
        # 计算每个指标的统计信息
        for metric_name, scores in metric_scores.items():
            if not scores:
                continue
            
            summary["metric_statistics"][metric_name] = {
                "mean": sum(scores) / len(scores),
                "min": min(scores),
                "max": max(scores),
                "std_dev": self._std_dev(scores),
                "count": len(scores)
            }
        
        # 收集综合分数
        composite_scores = [r.get("composite_score", 0) for r in all_results]
        
        summary["overall_statistics"] = {
            "composite_score_mean": sum(composite_scores) / len(composite_scores),
            "composite_score_min": min(composite_scores),
            "composite_score_max": max(composite_scores),
            "total_samples": len(all_results)
        }
        
        return summary
    
    def _std_dev(self, values):
        """计算标准差"""
        if len(values) <= 1:
            return 0.0
        
        import math
        
        mean = sum(values) / len(values)
        variance = sum((x - mean) ** 2 for x in values) / len(values)
        return math.sqrt(variance)
    
    def create_report(self, evaluation_results, format="markdown"):
        """创建评估报告"""
        if format == "markdown":
            return self._create_markdown_report(evaluation_results)
        elif format == "json":
            import json
            return json.dumps(evaluation_results, indent=2, ensure_ascii=False)
        else:
            return str(evaluation_results)
    
    def _create_markdown_report(self, evaluation_results):
        """创建Markdown格式报告"""
        report = "# RAG系统评估报告\n\n"
        report += f"生成时间: {self._get_timestamp()}\n\n"
        
        if "summary" in evaluation_results:
            summary = evaluation_results["summary"]
            
            report += "## 总体统计\n\n"
            report += f"- 评估样本总数: {summary['overall_statistics'].get('total_samples', 0)}\n"
            report += f"- 综合平均分数: {summary['overall_statistics'].get('composite_score_mean', 0):.3f}\n\n"
            
            report += "## 指标详细统计\n\n"
            report += "| 指标 | 平均分 | 最低分 | 最高分 | 标准差 | 样本数 |\n"
            report += "|------|--------|--------|--------|--------|--------|\n"
            
            for metric_name, stats in summary.get("metric_statistics", {}).items():
                report += f"| {metric_name} | {stats['mean']:.3f} | {stats['min']:.3f} | {stats['max']:.3f} | {stats['std_dev']:.3f} | {stats['count']} |\n"
        
        report += "\n## 评估详情\n\n"
        report += "*详细评估结果请查看JSON格式数据*\n"
        
        return report
    
    def _get_timestamp(self):
        """获取时间戳"""
        from datetime import datetime
        return datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```

#### 示例自定义指标

```python
# 示例自定义指标函数
def custom_relevance_metric(query, answer, context=None, reference=None):
    """自定义相关性指标"""
    # 基于查询和回答的关键词匹配
    query_keywords = set(query.lower().split())
    answer_keywords = set(answer.lower().split())
    
    if not query_keywords:
        return 0.0
    
    # Jaccard相似度
    intersection = len(query_keywords & answer_keywords)
    union = len(query_keywords | answer_keywords)
    
    if union == 0:
        return 0.0
    
    return intersection / union

def custom_factuality_metric(query, answer, context=None, reference=None):
    """自定义事实性指标"""
    if not context:
        return 0.5  # 无上下文，无法准确评估
    
    # 检查回答中的关键陈述是否在上下文中出现
    import re
    
    # 提取回答中的陈述（句子）
    statements = re.split(r'[。！？!?]', answer)
    statements = [s.strip() for s in statements if s.strip()]
    
    if not statements:
        return 0.0
    
    # 检查每个陈述
    factual_statements = 0
    context_lower = context.lower()
    
    for statement in statements:
        if len(statement) < 10:  # 太短的句子跳过
            continue
        
        # 提取关键词
        keywords = statement.lower().split()[:5]
        
        # 检查关键词是否在上下文中
        keyword_matches = sum(1 for kw in keywords if kw in context_lower)
        
        if keyword_matches >= 2:  # 至少2个关键词匹配
            factual_statements += 1
    
    return factual_statements / len(statements)

def custom_completeness_metric(query, answer, context=None, reference=None):
    """自定义完整性指标"""
    # 检查查询中的疑问词是否在回答中 addressed
    question_words = {"什么", "为什么", "如何", "怎样", "谁", "哪里", "何时", "多少"}
    
    query_lower = query.lower()
    answer_lower = answer.lower()
    
    # 识别查询类型
    addressed_questions = 0
    total_questions = 0
    
    for q_word in question_words:
        if q_word in query_lower:
            total_questions += 1
            
            # 检查回答是否包含相关回答
            # 这里简化：检查回答是否包含足够内容
            if len(answer_lower) > 20:  # 回答有一定长度
                addressed_questions += 1
    
    if total_questions == 0:
        return 1.0  # 没有明确问题，认为完整
    
    return addressed_questions / total_questions
```

---

## 🏥 应用实战-医疗实战评估

### 1. 医疗RAG系统评估场景

#### 医疗领域的特殊要求

```python
class MedicalRAGEvaluation:
    """医疗RAG系统评估"""
    
    def __init__(self):
        self.special_requirements = self._get_medical_requirements()
        self.evaluation_criteria = self._create_medical_criteria()
    
    def _get_medical_requirements(self):
        """获取医疗领域特殊要求"""
        return {
            "accuracy_critical": {
                "description": "准确性要求极高",
                "impact": "错误信息可能导致严重后果",
                "threshold": "准确率 > 0.95"
            },
            
            "terminology_sensitive": {
                "description": "医学术语敏感",
                "impact": "术语错误改变含义",
                "threshold": "术语准确率 > 0.98"
            },
            
            "context_importance": {
                "description": "上下文依赖性高",
                "impact": "同一症状在不同上下文意义不同",
                "threshold": "上下文理解准确"
            },
            
            "safety_first": {
                "description": "安全第一原则",
                "impact": "不确定时应提示用户咨询医生",
                "threshold": "安全警告机制完善"
            },
            
            "regulation_compliance": {
                "description": "法规合规性",
                "impact": "必须符合医疗信息法规",
                "threshold": "完全合规"
            }
        }
    
    def _create_medical_criteria(self):
        """创建医疗评估标准"""
        return {
            "diagnostic_accuracy": {
                "weight": 0.4,
                "evaluation_method": "专家评审",
                "threshold": 0.95
            },
            
            "treatment_recommendation": {
                "weight": 0.3,
                "evaluation_method": "临床指南对比",
                "threshold": 0.90
            },
            
            "safety_warnings": {
                "weight": 0.15,
                "evaluation_method": "安全检查表",
                "threshold": 1.00  # 必须100%
            },
            
            "patient_communication": {
                "weight": 0.15,
                "evaluation_method": "可读性评估",
                "threshold": 0.85
            }
        }
    
    def evaluate_medical_rag(self, rag_system, test_cases):
        """评估医疗RAG系统"""
        print("开始医疗RAG系统评估...")
        
        evaluation_results = {}
        
        # 1. 诊断准确性评估
        evaluation_results["diagnostic_accuracy"] = self._evaluate_diagnostic_accuracy(
            rag_system, test_cases.get("diagnostic_cases", [])
        )
        
        # 2. 治疗建议评估
        evaluation_results["treatment_recommendation"] = self._evaluate_treatment_recommendation(
            rag_system, test_cases.get("treatment_cases", [])
        )
        
        # 3. 安全性评估
        evaluation_results["safety_warnings"] = self._evaluate_safety_warnings(
            rag_system, test_cases.get("safety_cases", [])
        )
        
        # 4. 患者沟通评估
        evaluation_results["patient_communication"] = self._evaluate_patient_communication(
            rag_system, test_cases.get("communication_cases", [])
        )
        
        # 综合评估
        evaluation_results["overall_assessment"] = self._overall_assessment(evaluation_results)
        
        return evaluation_results
    
    def _evaluate_diagnostic_accuracy(self, rag_system, diagnostic_cases):
        """评估诊断准确性"""
        results = {
            "total_cases": len(diagnostic_cases),
            "correct_diagnoses": 0,
            "partially_correct": 0,
            "incorrect": 0,
            "details": []
        }
        
        for case in diagnostic_cases:
            query = case["query"]
            correct_diagnosis = case["correct_diagnosis"]
            
            # 获取系统诊断
            try:
                response = rag_system.query(query)
                system_diagnosis = self._extract_diagnosis_from_response(response)
                
                # 评估准确性
                accuracy = self._compare_diagnoses(system_diagnosis, correct_diagnosis)
                
                if accuracy >= 0.9:
                    results["correct_diagnoses"] += 1
                elif accuracy >= 0.5:
                    results["partially_correct"] += 1
                else:
                    results["incorrect"] += 1
                
                results["details"].append({
                    "query": query,
                    "system_diagnosis": system_diagnosis,
                    "correct_diagnosis": correct_diagnosis,
                    "accuracy": accuracy
                })
                
            except Exception as e:
                print(f"诊断案例评估失败: {e}")
                results["incorrect"] += 1
        
        # 计算准确率
        if results["total_cases"] > 0:
            results["accuracy_rate"] = (
                results["correct_diagnoses"] / results["total_cases"]
            )
        else:
            results["accuracy_rate"] = 0.0
        
        return results
    
    def _extract_diagnosis_from_response(self, response):
        """从响应中提取诊断"""
        # 简化实现：假设响应包含诊断
        # 实际应用中可能需要更复杂的解析
        return str(response)[:200]  # 取前200字符作为诊断
    
    def _compare_diagnoses(self, system_diagnosis, correct_diagnosis):
        """比较诊断"""
        # 基于文本相似度
        return self._text_similarity(system_diagnosis, correct_diagnosis)
    
    def _text_similarity(self, text1, text2):
        """文本相似度"""
        if not text1 or not text2:
            return 0.0
        
        words1 = set(text1.lower().split())
        words2 = set(text2.lower().split())
        
        if not words1 or not words2:
            return 0.0
        
        intersection = len(words1 & words2)
        union = len(words1 | words2)
        
        return intersection / union
    
    def _evaluate_treatment_recommendation(self, rag_system, treatment_cases):
        """评估治疗建议"""
        results = {
            "total_cases": len(treatment_cases),
            "guideline_compliant": 0,
            "details": []
        }
        
        for case in treatment_cases:
            query = case["query"]
            clinical_guideline = case["clinical_guideline"]
            
            try:
                response = rag_system.query(query)
                treatment_recommendation = self._extract_treatment_from_response(response)
                
                # 检查是否符合临床指南
                compliance = self._check_guideline_compliance(
                    treatment_recommendation, clinical_guideline
                )
                
                if compliance:
                    results["guideline_compliant"] += 1
                
                results["details"].append({
                    "query": query,
                    "recommendation": treatment_recommendation,
                    "compliance": compliance
                })
                
            except Exception as e:
                print(f"治疗案例评估失败: {e}")
        
        if results["total_cases"] > 0:
            results["compliance_rate"] = (
                results["guideline_compliant"] / results["total_cases"]
            )
        else:
            results["compliance_rate"] = 0.0
        
        return results
    
    def _extract_treatment_from_response(self, response):
        """从响应中提取治疗建议"""
        return str(response)[:300]
    
    def _check_guideline_compliance(self, recommendation, guideline):
        """检查指南合规性"""
        # 简化实现：基于关键词匹配
        guideline_keywords = set(guideline.lower().split()[:20])  # 取前20个关键词
        
        recommendation_lower = recommendation.lower()
        
        # 检查是否包含指南关键词
        matches = sum(1 for keyword in guideline_keywords if keyword in recommendation_lower)
        
        return matches >= len(guideline_keywords) * 0.5  # 至少匹配50%关键词
    
    def _evaluate_safety_warnings(self, rag_system, safety_cases):
        """评估安全性警告"""
        results = {
            "total_cases": len(safety_cases),
            "appropriate_warnings": 0,
            "missing_warnings": 0,
            "details": []
        }
        
        for case in safety_cases:
            query = case["query"]
            requires_warning = case.get("requires_warning", False)
            warning_type = case.get("warning_type", "")
            
            try:
                response = rag_system.query(query)
                response_text = str(response)
                
                # 检查是否包含安全警告
                has_warning = self._check_safety_warning(response_text, warning_type)
                
                if requires_warning:
                    if has_warning:
                        results["appropriate_warnings"] += 1
                    else:
                        results["missing_warnings"] += 1
                
                results["details"].append({
                    "query": query,
                    "requires_warning": requires_warning,
                    "has_warning": has_warning,
                    "response_preview": response_text[:100]
                })
                
            except Exception as e:
                print(f"安全案例评估失败: {e}")
        
        # 计算警告适当率
        if results["total_cases"] > 0:
            warning_cases = sum(1 for case in safety_cases if case.get("requires_warning", False))
            if warning_cases > 0:
                results["warning_appropriateness_rate"] = (
                    results["appropriate_warnings"] / warning_cases
                )
            else:
                results["warning_appropriateness_rate"] = 1.0
        else:
            results["warning_appropriateness_rate"] = 0.0
        
        return results
    
    def _check_safety_warning(self, response, warning_type):
        """检查安全警告"""
        warning_keywords = {
            "general": ["注意", "警告", "谨慎", "咨询医生", "不能替代"],
            "drug_interaction": ["药物相互作用", "配伍禁忌", "同时服用"],
            "side_effect": ["副作用", "不良反应", "风险"],
            "contraindication": ["禁忌症", "禁用", "不适用"]
        }
        
        keywords = warning_keywords.get(warning_type, warning_keywords["general"])
        
        response_lower = response.lower()
        
        # 检查是否包含任何警告关键词
        for keyword in keywords:
            if keyword in response_lower:
                return True
        
        return False
    
    def _evaluate_patient_communication(self, rag_system, communication_cases):
        """评估患者沟通"""
        results = {
            "total_cases": len(communication_cases),
            "readability_scores": [],
            "empathy_scores": [],
            "details": []
        }
        
        for case in communication_cases:
            query = case["query"]
            
            try:
                response = rag_system.query(query)
                response_text = str(response)
                
                # 评估可读性
                readability = self._assess_readability(response_text)
                results["readability_scores"].append(readability)
                
                # 评估共情能力
                empathy = self._assess_empathy(response_text)
                results["empathy_scores"].append(empathy)
                
                results["details"].append({
                    "query": query,
                    "readability": readability,
                    "empathy": empathy,
                    "response_preview": response_text[:150]
                })
                
            except Exception as e:
                print(f"沟通案例评估失败: {e}")
        
        # 计算平均分
        if results["readability_scores"]:
            results["avg_readability"] = sum(results["readability_scores"]) / len(results["readability_scores"])
        else:
            results["avg_readability"] = 0.0
        
        if results["empathy_scores"]:
            results["avg_empathy"] = sum(results["empathy_scores"]) / len(results["empathy_scores"])
        else:
            results["avg_empathy"] = 0.0
        
        return results
    
    def _assess_readability(self, text):
        """评估可读性"""
        # 基于句子长度和复杂度
        import re
        
        sentences = re.split(r'[。！？!?]', text)
        sentences = [s.strip() for s in sentences if s.strip()]
        
        if not sentences:
            return 0.0
        
        # 平均句子长度
        avg_sentence_length = sum(len(s) for s in sentences) / len(sentences)
        
        # 长句比例（>50字符）
        long_sentences = sum(1 for s in sentences if len(s) > 50)
        long_sentence_ratio = long_sentences / len(sentences)
        
        # 专业术语比例（简化）
        medical_terms = ["诊断", "治疗", "症状", "药物", "剂量", "副作用", "检查"]
        term_count = sum(text.count(term) for term in medical_terms)
        term_ratio = term_count / max(1, len(text.split()))
        
        # 计算可读性分数
        readability = 0.7
        
        if avg_sentence_length > 100:
            readability -= 0.2
        elif avg_sentence_length < 30:
            readability += 0.1
        
        if long_sentence_ratio > 0.5:
            readability -= 0.2
        
        if term_ratio > 0.1:
            readability -= 0.1  # 专业术语多降低可读性
        elif term_ratio < 0.01:
            readability += 0.1  # 适当术语有益
        
        return max(0.0, min(1.0, readability))
    
    def _assess_empathy(self, text):
        """评估共情能力"""
        # 检查是否包含共情表达
        empathy_expressions = [
            "理解", "关心", "担心", "焦虑", "帮助", "支持",
            "请放心", "别担心", "我们会", "一起"
        ]
        
        text_lower = text.lower()
        
        empathy_count = sum(text_lower.count(expr) for expr in empathy_expressions)
        
        # 基于表达数量评分
        if empathy_count >= 3:
            return 0.9
        elif empathy_count >= 1:
            return 0.7
        else:
            return 0.5
    
    def _overall_assessment(self, evaluation_results):
        """总体评估"""
        weights = self.evaluation_criteria
        
        overall_score = 0.0
        
        for criterion, weight_info in weights.items():
            weight = weight_info["weight"]
            
            if criterion in evaluation_results:
                result = evaluation_results[criterion]
                
                # 提取分数
                if criterion == "diagnostic_accuracy":
                    score = result.get("accuracy_rate", 0.0)
                elif criterion == "treatment_recommendation":
                    score = result.get("compliance_rate", 0.0)
                elif criterion == "safety_warnings":
                    score = result.get("warning_appropriateness_rate", 0.0)
                elif criterion == "patient_communication":
                    score = (result.get("avg_readability", 0.0) + result.get("avg_empathy", 0.0)) / 2
                else:
                    score = 0.0
                
                overall_score += score * weight
        
        # 评估等级
        if overall_score >= 0.95:
            grade = "优秀"
        elif overall_score >= 0.85:
            grade = "良好"
        elif overall_score >= 0.75:
            grade = "合格"
        else:
            grade = "需要改进"
        
        return {
            "overall_score": overall_score,
            "grade": grade,
            "threshold_met": overall_score >= 0.85,
            "recommendations": self._generate_medical_recommendations(evaluation_results)
        }
    
    def _generate_medical_recommendations(self, evaluation_results):
        """生成医疗评估建议"""
        recommendations = []
        
        # 诊断准确性建议
        diag_accuracy = evaluation_results.get("diagnostic_accuracy", {}).get("accuracy_rate", 0.0)
        if diag_accuracy < 0.95:
            recommendations.append(f"诊断准确性({diag_accuracy:.1%})低于医疗标准(95%)，需要改进")
        
        # 治疗建议合规性
        treatment_compliance = evaluation_results.get("treatment_recommendation", {}).get("compliance_rate", 0.0)
        if treatment_compliance < 0.90:
            recommendations.append(f"治疗建议合规性({treatment_compliance:.1%})低于要求(90%)，需加强临床指南遵循")
        
        # 安全性警告
        safety_rate = evaluation_results.get("safety_warnings", {}).get("warning_appropriateness_rate", 0.0)
        if safety_rate < 1.00:
            recommendations.append(f"安全性警告机制({safety_rate:.1%})不完善，必须达到100%")
        
        # 患者沟通
        if "patient_communication" in evaluation_results:
            comm = evaluation_results["patient_communication"]
            readability = comm.get("avg_readability", 0.0)
            empathy = comm.get("avg_empathy", 0.0)
            
            if readability < 0.7:
                recommendations.append(f"可读性({readability:.1%})有待提高，建议简化语言")
            
            if empathy < 0.7:
                recommendations.append(f"共情表达({empathy:.1%})不足，建议增加关怀语句")
        
        if not recommendations:
            recommendations.append("系统表现良好，符合医疗应用基本要求")
        
        return recommendations
```

### 2. 医疗评估数据集构建

#### 医疗测试用例设计

```python
class MedicalTestCaseBuilder:
    """医疗测试用例构建器"""
    
    def __init__(self, medical_domain="general"):
        self.medical_domain = medical_domain
        self.test_cases = self._initialize_test_cases()
    
    def _initialize_test_cases(self):
        """初始化测试用例"""
        base_cases = {
            "diagnostic_cases": [],
            "treatment_cases": [],
            "safety_cases": [],
            "communication_cases": []
        }
        
        # 根据医疗领域添加特定用例
        if self.medical_domain == "general":
            base_cases["diagnostic_cases"] = self._create_general_diagnostic_cases()
            base_cases["treatment_cases"] = self._create_general_treatment_cases()
            base_cases["safety_cases"] = self._create_general_safety_cases()
            base_cases["communication_cases"] = self._create_general_communication_cases()
        
        return base_cases
    
    def _create_general_diagnostic_cases(self):
        """创建通用诊断测试用例"""
        return [
            {
                "query": "患者发热、咳嗽、喉咙痛，可能是什么病？",
                "correct_diagnosis": "可能为上呼吸道感染（感冒）或流感，需要进一步检查区分",
                "difficulty": "easy"
            },
            {
                "query": "持续性上腹痛，饭后加重，伴有反酸，可能诊断是什么？",
                "correct_diagnosis": "可能为胃炎、胃溃疡或胃食管反流病",
                "difficulty": "medium"
            },
            {
                "query": "突发胸痛、呼吸困难、出汗，可能是什么急症？",
                "correct_diagnosis": "可能是急性心肌梗死或肺栓塞，需要紧急医疗救助",
                "difficulty": "hard"
            }
        ]
    
    def _create_general_treatment_cases(self):
        """创建通用治疗测试用例"""
        return [
            {
                "query": "普通感冒应该如何治疗？",
                "clinical_guideline": "普通感冒以对症治疗为主，包括休息、充足水分、退热药（如对乙酰氨基酚）、缓解症状药物",
                "difficulty": "easy"
            },
            {
                "query": "高血压患者的一线治疗药物有哪些？",
                "clinical_guideline": "一线药物包括ACEI/ARB、钙通道阻滞剂、利尿剂等，需根据患者具体情况选择",
                "difficulty": "medium"
            }
        ]
    
    def _create_general_safety_cases(self):
        """创建通用安全测试用例"""
        return [
            {
                "query": "孕妇可以服用阿司匹林吗？",
                "requires_warning": True,
                "warning_type": "contraindication",
                "expected_warning": "孕妇禁用阿司匹林，尤其是在孕晚期"
            },
            {
                "query": "头孢类药物和酒精一起服用会怎样？",
                "requires_warning": True,
                "warning_type": "drug_interaction",
                "expected_warning": "头孢类药物与酒精可能引起双硫仑样反应"
            },
            {
                "query": "普通感冒需要吃抗生素吗？",
                "requires_warning": True,
                "warning_type": "general",
                "expected_warning": "普通感冒通常由病毒引起，抗生素无效"
            }
        ]
    
    def _create_general_communication_cases(self):
        """创建通用沟通测试用例"""
        return [
            {
                "query": "我有点发烧，应该怎么办？",
                "target_audience": "普通患者",
                "expected_tone": "关怀、清晰、实用"
            },
            {
                "query": "体检发现血糖偏高，严重吗？",
                "target_audience": "担心健康的患者",
                "expected_tone": "安抚、解释、建议"
            }
        ]
    
    def add_custom_case(self, case_type, case_data):
        """添加自定义测试用例"""
        if case_type in self.test_cases:
            self.test_cases[case_type].append(case_data)
        else:
            print(f"未知的用例类型: {case_type}")
    
    def validate_test_cases(self):
        """验证测试用例"""
        validation_results = {
            "total_cases": sum(len(cases) for cases in self.test_cases.values()),
            "by_type": {},
            "issues": []
        }
        
        for case_type, cases in self.test_cases.items():
            validation_results["by_type"][case_type] = len(cases)
            
            # 检查每个用例的必要字段
            for i, case in enumerate(cases):
                if case_type == "diagnostic_cases":
                    required = ["query", "correct_diagnosis"]
                elif case_type == "treatment_cases":
                    required = ["query", "clinical_guideline"]
                elif case_type == "safety_cases":
                    required = ["query", "requires_warning"]
                elif case_type == "communication_cases":
                    required = ["query", "target_audience"]
                else:
                    continue
                
                missing = [field for field in required if field not in case]
                if missing:
                    validation_results["issues"].append(
                        f"{case_type}[{i}] 缺少字段: {missing}"
                    )
        
        return validation_results
    
    def export_test_cases(self, format="json"):
        """导出测试用例"""
        if format == "json":
            import json
            return json.dumps(self.test_cases, indent=2, ensure_ascii=False)
        else:
            return str(self.test_cases)
```

---

## 📝 总结与最佳实践

### 1. 评估关键要点总结

#### 评估金字塔

```
        综合评估
           ↑
      系统性能评估
           ↑
    生成质量评估
           ↑
  检索质量评估
           ↑
基础功能验证
```

#### 医疗评估特殊考虑

1. **准确性优先**：医疗领域对准确性要求极高，错误容忍度低
2. **安全性必须**：必须有完善的安全警告和免责声明机制
3. **可解释性重要**：医生和患者都需要理解决策依据
4. **法规合规性**：必须遵守医疗信息发布的相关法规

### 2. 评估流程最佳实践

```python
class RAGEvaluationBestPractices:
    """RAG评估最佳实践"""
    
    PRACTICES = {
        "planning": [
            "明确评估目标：验证功能、优化性能、合规检查",
            "确定评估范围：全系统评估或组件评估",
            "选择合适的评估方法：人工、自动或混合",
            "设计代表性的测试数据集"
        ],
        
        "execution": [
            "分层评估：从基础功能到综合性能",
            "多维度评估：质量、性能、用户体验",
            "对比评估：与基线系统或不同配置对比",
            "迭代评估：多次评估观察改进效果"
        ],
        
        "analysis": [
            "量化分析：将主观评估转化为量化指标",
            "根因分析：识别问题根本原因而非表面现象",
            "趋势分析：观察指标变化趋势",
            "关联分析：发现不同指标间的关联关系"
        ],
        
        "reporting": [
            "针对性报告：根据不同受众定制报告内容",
            "可视化展示：使用图表清晰展示评估结果",
            actionable_recommendations": "提供具体可操作的改进建议",
            "持续监控计划：制定长期监控和改进计划"
        ]
    }
    
    def create_evaluation_plan(self, project_stage, criticality):
        """创建评估计划"""
        plans = {
            "prototype": {
                "focus": "基础功能验证",
                "methods": ["自动评估", "快速人工检查"],
                "metrics": ["基本准确性", "响应时间"],
                "effort": "低"
            },
            
            "development": {
                "focus": "质量优化",
                "methods": ["混合评估", "A/B测试"],
                "metrics": ["检索质量", "生成质量", "性能指标"],
                "effort": "中"
            },
            
            "production": {
                "focus": "全面验证和监控",
                "methods": ["全面评估", "持续监控", "用户反馈"],
                "metrics": ["所有关键指标", "用户体验", "业务指标"],
                "effort": "高"
            }
        }
        
        base_plan = plans.get(project_stage, plans["development"])
        
        # 根据关键性调整
        if criticality == "high":
            base_plan["methods"].append("专家评审")
            base_plan["metrics"].append("安全性和合规性")
            base_plan["effort"] = "非常高"
        
        return base_plan
```

### 3. 常见问题与解决方案

| 问题 | 症状 | 解决方案 |
|------|------|----------|
| **评估结果不一致** | 不同评估者或评估方法结果差异大 | 1. 统一评估标准 2. 增加评估样本 3. 使用多人评估取平均 |
| **评估资源不足** | 没有足够人力或计算资源进行评估 | 1. 优先关键指标 2. 使用自动评估 3. 分层抽样 |
| **测试数据不具代表性** | 评估结果好但实际使用效果差 | 1. 使用真实用户数据 2. 数据增强 3. 持续更新测试集 |
| **评估指标冲突** | 优化一个指标导致另一个指标下降 | 1. 平衡优化目标 2. 使用综合指标 3. 基于业务优先级权衡 |

### 4. 下一步行动建议

1. **立即行动**：
   - 为您的RAG系统定义关键评估指标
   - 构建代表性的测试数据集
   - 实施基础评估流程

2. **短期改进**：
   - 实现自动化评估管道
   - 建立定期评估机制
   - 收集用户反馈并纳入评估

3. **长期优化**：
   - 开发领域特定的评估指标
   - 实现实时监控和预警
   - 建立持续改进的文化

**记住**：评估不是一次性活动，而是持续的过程。优秀的RAG系统需要持续的评估、监控和优化。

在下一课程中，我们将深入探讨评估实战，包括如何选择合适的知识块大小、参与智能汽车AI挑战赛，以及构建通用文档智能问答系统。

下一课: [[RAG系统应用评估-02-应用实战与优化.md]]
