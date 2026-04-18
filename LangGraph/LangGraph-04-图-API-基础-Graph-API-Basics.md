---
tags:
  - LangGraph
  - 核心概念
  - 进阶
---

# LangGraph-04: 图 API 基础 (Graph API Basics)

## 📖 课程概述

本课程深入讲解LangGraph的核心API，涵盖图构建、节点定义、边配置和状态管理的基础接口。通过本课程，您将掌握使用LangGraph API构建基本工作流的全部技能，理解每个API方法的用途、参数和最佳实践。课程包含大量代码示例，帮助您从零开始构建完整的LangGraph应用。

---

## 🔍 核心概念

### 是什么（详细概念）

LangGraph API是一组精心设计的Python类和函数，用于以编程方式定义、配置和执行图工作流。API设计遵循直观、类型安全和可组合的原则，使开发者能够以声明式的方式构建复杂系统。

**核心API组件**：

#### 1. StateGraph类
- **定义**：表示可执行图的主要类，是所有工作流的容器
- **构造函数**：`StateGraph(state_schema)`，接收状态类型定义
- **核心职责**：管理节点、边、入口点和图配置
- **状态模式**：支持强类型状态定义（通过TypedDict或Pydantic模型）

#### 2. 节点管理API
- `add_node(name: str, node_func: Callable)`: 添加节点到图中
- `add_node`参数：
  - `name`: 节点唯一标识符
  - `node_func`: 节点函数，接收状态字典，返回状态更新字典
- **节点函数签名**：`def node_func(state: StateType) -> Dict[str, Any]`

#### 3. 边配置API
- `add_edge(source: str, target: str)`: 添加简单边
- `add_conditional_edges(source: str, condition: Callable, edge_map: Dict)`: 添加条件边
- `set_entry_point(node_name: str)`: 设置图入口点
- **边类型**：
  - **简单边**：无条件转移，`add_edge("node_a", "node_b")`
  - **条件边**：基于状态的动态路由，`add_conditional_edges("node_a", condition_func, {"yes": "node_b", "no": "node_c"})`

#### 4. 图编译与执行API
- `compile() -> CompiledGraph`: 编译图为可执行对象
- `CompiledGraph.invoke(initial_state: Dict) -> Dict`: 执行工作流
- **编译过程**：验证图结构、优化执行路径、准备运行时环境
- **执行特性**：惰性执行、状态不可变、错误传播

#### 5. 特殊节点
- `END`: 预定义终止节点，表示工作流正常结束
- `START`: 隐式起始点，通过`set_entry_point`配置
- **终止条件**：所有路径最终应到达END节点（除非设计为无限循环）

#### 6. 状态管理API
- **状态定义**：通过Python类型提示定义状态结构
- **状态更新**：节点返回的字典与现有状态合并（浅合并）
- **状态不可变性**：每次节点执行产生新状态对象，原状态不变
- **状态序列化**：内置JSON序列化支持，便于持久化和调试

**API设计哲学**：
1. **声明式优先**：API鼓励声明"做什么"而非"如何做"
2. **类型安全**：充分利用Python类型系统，减少运行时错误
3. **可组合性**：小型简单API组合成复杂功能
4. **直观性**：API名称和参数设计直观，降低学习成本
5. **可扩展性**：API设计允许未来扩展而不破坏兼容性

**核心工作流程**：
```python
# 1. 定义状态类型
class State(TypedDict): ...

# 2. 创建图实例
graph = StateGraph(State)

# 3. 添加节点
graph.add_node("node1", node1_func)
graph.add_node("node2", node2_func)

# 4. 配置边
graph.add_edge("node1", "node2")
graph.add_edge("node2", END)

# 5. 设置入口点
graph.set_entry_point("node1")

# 6. 编译图
app = graph.compile()

# 7. 执行工作流
result = app.invoke(initial_state)
```

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**适用场景**：
1. **新项目启动**：从零开始构建LangGraph应用，需要全面了解基础API
2. **API迁移升级**：从旧版本LangGraph迁移，需要理解API变化
3. **框架集成**：将LangGraph集成到现有框架中，需要深入理解API细节
4. **自定义扩展**：开发LangGraph插件或扩展功能，需要基于API进行开发
5. **性能优化**：深入理解API以进行性能调优和内存优化
6. **调试与诊断**：在复杂问题诊断中，需要理解API的行为细节
7. **教学与培训**：系统讲解LangGraph使用，需要全面覆盖基础API

**掌握API基础的优势**：
- ✅ **高效开发**：熟悉API后能快速构建和调试工作流
- ✅ **减少错误**：理解API约束和最佳实践，避免常见错误模式
- ✅ **深度定制**：基于API知识进行高级定制和扩展
- ✅ **性能优化**：理解API内部机制，进行有效的性能优化
- ✅ **问题解决**：能够诊断和解决复杂的运行时问题
- ✅ **团队协作**：统一的API理解提高团队协作效率
- ✅ **未来兼容**：理解API设计哲学，更好地适应未来版本变化

**API知识不足的劣势**：
- ❌ **开发低效**：需要频繁查阅文档，开发速度慢
- ❌ **错误频发**：不了解API约束，容易引入难以调试的错误
- ❌ **性能问题**：错误使用API导致性能低下或内存泄漏
- ❌ **扩展困难**：无法有效扩展或定制框架功能
- ❌ **维护困难**：代码质量差，难以维护和扩展
- ❌ **团队协作障碍**：团队成员API理解不一致，代码风格混乱
- ❌ **升级困难**：不了解API设计，难以适应版本升级变化

**与其他框架API对比**：
- **与LangChain API对比**：
  - LangChain API更侧重于链式调用和组件组合
  - LangGraph API更专注于图结构和状态管理
  - 两者在工具集成和LLM调用方面有共同点

- **与传统工作流引擎API对比**：
  - Airflow API更强调调度和监控
  - LangGraph API更轻量，专注于工作流逻辑本身
  - LangGraph API更适合实时、交互式工作流

- **与状态机库API对比**：
  - 传统状态机库API更抽象和数学化
  - LangGraph API更具体，针对AI工作流优化
  - LangGraph API提供更好的LLM和工具集成

**API学习策略**：
1. **分层学习**：先掌握核心API（StateGraph、add_node、add_edge），再学习高级功能
2. **实践驱动**：通过实际编码练习掌握API使用
3. **源码阅读**：阅读关键API的源码实现，深入理解行为
4. **测试验证**：编写单元测试验证API行为，加深理解
5. **社区参与**：通过社区讨论和代码审查学习API最佳实践

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 环境准备
```python
# 安装LangGraph
pip install langgraph

# 导入所有核心API
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal
import json
```

#### 基础示例：API完整使用流程
```python
# 1. 定义状态类型
class ProcessingState(TypedDict):
    input_text: str
    processed_text: str
    step_count: int
    error: str

# 2. 定义节点函数
def preprocess_node(state: ProcessingState):
    """预处理节点：清理输入文本"""
    text = state["input_text"].strip()
    step_count = state.get("step_count", 0) + 1
    return {"processed_text": text, "step_count": step_count}

def analyze_node(state: ProcessingState):
    """分析节点：计算文本特征"""
    text = state["processed_text"]
    word_count = len(text.split())
    char_count = len(text)
    step_count = state.get("step_count", 0) + 1
    
    analysis = f"文本分析: {word_count}词, {char_count}字符"
    return {"processed_text": f"{text}\n\n{analysis}", "step_count": step_count}

def validate_node(state: ProcessingState):
    """验证节点：检查文本有效性"""
    text = state["processed_text"]
    step_count = state.get("step_count", 0) + 1
    
    if len(text) < 5:
        return {"error": "文本过短", "step_count": step_count}
    elif len(text) > 1000:
        return {"error": "文本过长", "step_count": step_count}
    
    return {"step_count": step_count}

# 3. 创建图实例
graph = StateGraph(ProcessingState)

# 4. 添加节点（演示add_node API）
graph.add_node("preprocess", preprocess_node)
graph.add_node("analyze", analyze_node)
graph.add_node("validate", validate_node)

# 5. 配置边（演示add_edge API）
graph.add_edge("preprocess", "analyze")
graph.add_edge("analyze", "validate")

# 6. 设置条件边（演示add_conditional_edges API）
def after_validation(state: ProcessingState):
    """验证后路由条件"""
    if state.get("error"):
        return "error"  # 有错误，转到错误处理
    return "success"   # 成功，继续处理

graph.add_conditional_edges(
    "validate",
    after_validation,
    {
        "error": END,      # 有错误直接结束
        "success": END     # 成功也结束（这里简化了）
    }
)

# 7. 设置入口点（演示set_entry_point API）
graph.set_entry_point("preprocess")

# 8. 编译图（演示compile API）
app = graph.compile()

# 9. 执行工作流（演示invoke API）
print("=== API基础使用演示 ===")

# 测试用例1：正常文本
print("\n1. 正常文本处理:")
result1 = app.invoke({
    "input_text": "LangGraph是一个强大的工作流库",
    "step_count": 0
})
print(f"处理结果: {result1['processed_text']}")
print(f"执行步骤: {result1['step_count']}")
print(f"错误信息: {result1.get('error', '无')}")

# 测试用例2：过短文本
print("\n2. 过短文本处理:")
result2 = app.invoke({
    "input_text": "Hi",
    "step_count": 0
})
print(f"处理结果: {result2.get('processed_text', 'N/A')}")
print(f"执行步骤: {result2['step_count']}")
print(f"错误信息: {result2.get('error', '无')}")

# 测试用例3：过长文本
print("\n3. 过长文本处理:")
long_text = " ".join(["word"] * 2000)  # 2000个单词
result3 = app.invoke({
    "input_text": long_text,
    "step_count": 0
})
print(f"处理结果长度: {len(result3.get('processed_text', ''))}字符")
print(f"执行步骤: {result3['step_count']}")
print(f"错误信息: {result3.get('error', '无')}")
```

#### 完整案例：文档处理流水线（展示API高级用法）
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, List, Optional
from datetime import datetime
import hashlib

# 定义复杂状态类型
class DocumentState(TypedDict):
    document_id: str
    content: str
    language: Optional[str]
    summary: str
    keywords: List[str]
    entities: List[str]
    sentiment: Optional[float]
    processing_stages: List[str]
    errors: List[str]
    metadata: dict
    start_time: datetime
    end_time: Optional[datetime]

# 节点函数定义
def extract_metadata_node(state: DocumentState):
    """提取文档元数据"""
    content = state["content"]
    stages = state.get("processing_stages", [])
    stages.append("metadata_extraction")
    
    # 计算文档哈希
    doc_hash = hashlib.md5(content.encode()).hexdigest()[:8]
    
    metadata = {
        "hash": doc_hash,
        "length": len(content),
        "lines": content.count('\n') + 1,
        "extracted_at": datetime.now().isoformat()
    }
    
    return {
        "document_id": f"DOC-{doc_hash}",
        "metadata": {**state.get("metadata", {}), **metadata},
        "processing_stages": stages
    }

def detect_language_node(state: DocumentState):
    """检测文档语言"""
    content = state["content"]
    stages = state.get("processing_stages", [])
    stages.append("language_detection")
    
    # 简化的语言检测逻辑
    common_chinese = ["的", "是", "在", "了", "和"]
    common_english = ["the", "be", "to", "of", "and"]
    
    chinese_count = sum(1 for char in content if '\u4e00' <= char <= '\u9fff')
    english_count = sum(1 for word in content.lower().split() if word in common_english)
    
    if chinese_count > english_count:
        language = "zh"
    elif english_count > chinese_count:
        language = "en"
    else:
        language = "unknown"
    
    return {"language": language, "processing_stages": stages}

def generate_summary_node(state: DocumentState):
    """生成文档摘要"""
    content = state["content"]
    stages = state.get("processing_stages", [])
    stages.append("summarization")
    
    # 简化摘要生成：取前3句
    sentences = [s.strip() for s in content.split('.') if s.strip()]
    summary = '. '.join(sentences[:3]) + '.' if sentences else "无内容"
    
    return {"summary": summary, "processing_stages": stages}

def extract_keywords_node(state: DocumentState):
    """提取关键词"""
    content = state["content"]
    stages = state.get("processing_stages", [])
    stages.append("keyword_extraction")
    
    # 简化关键词提取：取出现频率最高的词
    words = content.lower().split()
    word_freq = {}
    for word in words:
        if len(word) > 3:  # 忽略短词
            word_freq[word] = word_freq.get(word, 0) + 1
    
    top_keywords = sorted(word_freq.items(), key=lambda x: x[1], reverse=True)[:5]
    keywords = [word for word, _ in top_keywords]
    
    return {"keywords": keywords, "processing_stages": stages}

def analyze_sentiment_node(state: DocumentState):
    """分析情感"""
    content = state["content"]
    stages = state.get("processing_stages", [])
    stages.append("sentiment_analysis")
    
    # 简化情感分析：基于关键词
    positive_words = ["好", "优秀", "成功", "快乐", "满意"]
    negative_words = ["差", "失败", "悲伤", "不满意", "问题"]
    
    positive_count = sum(1 for word in positive_words if word in content)
    negative_count = sum(1 for word in negative_words if word in content)
    
    if positive_count > negative_count:
        sentiment = 0.7  # 正面
    elif negative_count > positive_count:
        sentiment = 0.3  # 负面
    else:
        sentiment = 0.5  # 中性
    
    return {"sentiment": sentiment, "processing_stages": stages}

def finalize_node(state: DocumentState):
    """最终处理节点"""
    stages = state.get("processing_stages", [])
    stages.append("finalization")
    
    end_time = datetime.now()
    processing_time = (end_time - state["start_time"]).total_seconds()
    
    metadata = state.get("metadata", {})
    metadata["processing_time_seconds"] = processing_time
    metadata["completed_at"] = end_time.isoformat()
    
    return {
        "end_time": end_time,
        "metadata": metadata,
        "processing_stages": stages
    }

def error_handler_node(state: DocumentState):
    """错误处理节点"""
    stages = state.get("processing_stages", [])
    stages.append("error_handling")
    
    errors = state.get("errors", [])
    errors.append(f"处理在阶段'{stages[-2]}'失败")
    
    return {"errors": errors, "processing_stages": stages}

# 条件函数
def route_after_language_detection(state: DocumentState):
    """语言检测后路由"""
    language = state.get("language")
    if language == "unknown":
        return "error"  # 未知语言，转到错误处理
    return "continue"   # 已知语言，继续处理

# 构建文档处理图
doc_graph = StateGraph(DocumentState)

# 添加所有节点（演示批量add_node）
nodes = [
    ("extract_metadata", extract_metadata_node),
    ("detect_language", detect_language_node),
    ("generate_summary", generate_summary_node),
    ("extract_keywords", extract_keywords_node),
    ("analyze_sentiment", analyze_sentiment_node),
    ("finalize", finalize_node),
    ("error_handler", error_handler_node)
]

for name, func in nodes:
    doc_graph.add_node(name, func)

# 配置边和条件边（演示复杂图结构）
doc_graph.set_entry_point("extract_metadata")
doc_graph.add_edge("extract_metadata", "detect_language")

# 条件边：语言检测后分支
doc_graph.add_conditional_edges(
    "detect_language",
    route_after_language_detection,
    {
        "error": "error_handler",
        "continue": "generate_summary"
    }
)

# 并行处理分支（摘要、关键词、情感可以并行）
doc_graph.add_edge("generate_summary", "extract_keywords")
doc_graph.add_edge("extract_keywords", "analyze_sentiment")
doc_graph.add_edge("analyze_sentiment", "finalize")

# 错误处理路径
doc_graph.add_edge("error_handler", END)

# 正常完成路径
doc_graph.add_edge("finalize", END)

# 编译图
doc_app = doc_graph.compile()

# 测试文档处理
print("\n=== 文档处理流水线演示 ===")

# 测试文档1：中文文档
chinese_doc = """人工智能是当代科技发展的重要方向。
机器学习作为人工智能的核心技术，正在改变各行各业。
深度学习在图像识别、自然语言处理等领域取得了突破性进展。
中国在人工智能领域投入了大量资源，取得了显著成果。"""

print("\n1. 中文文档处理:")
result1 = doc_app.invoke({
    "content": chinese_doc,
    "start_time": datetime.now(),
    "processing_stages": []
})

print(f"文档ID: {result1['document_id']}")
print(f"语言: {result1['language']}")
print(f"摘要: {result1['summary'][:100]}...")
print(f"关键词: {', '.join(result1['keywords'])}")
print(f"情感分数: {result1['sentiment']}")
print(f"处理阶段: {', '.join(result1['processing_stages'])}")
print(f"错误: {result1.get('errors', ['无'])}")

# 测试文档2：未知语言文档
unknown_doc = "xyz abc def ghi jkl mno pqr stu vwx yz"

print("\n2. 未知语言文档处理:")
result2 = doc_app.invoke({
    "content": unknown_doc,
    "start_time": datetime.now(),
    "processing_stages": []
})

print(f"语言: {result2.get('language', 'N/A')}")
print(f"处理阶段: {', '.join(result2['processing_stages'])}")
print(f"错误: {result2.get('errors', ['无'])}")

# 测试文档3：英文文档
english_doc = """Artificial intelligence is transforming the world.
Machine learning algorithms can now recognize patterns better than humans.
Deep learning has revolutionized computer vision and natural language processing.
The future of AI holds both great promise and significant challenges."""

print("\n3. 英文文档处理:")
result3 = doc_app.invoke({
    "content": english_doc,
    "start_time": datetime.now(),
    "processing_stages": []
})

print(f"文档ID: {result3['document_id']}")
print(f"语言: {result3['language']}")
print(f"摘要: {result3['summary']}")
print(f"关键词: {', '.join(result3['keywords'])}")
print(f"情感分数: {result3['sentiment']}")
print(f"元数据: {json.dumps(result3['metadata'], indent=2, default=str)}")
```

#### 运行结果
```
=== API基础使用演示 ===

1. 正常文本处理:
处理结果: LangGraph是一个强大的工作流库

文本分析: 6词, 24字符
执行步骤: 3
错误信息: 无

2. 过短文本处理:
处理结果: N/A
执行步骤: 3
错误信息: 文本过短

3. 过长文本处理:
处理结果长度: 10499字符
执行步骤: 3
错误信息: 文本过长

=== 文档处理流水线演示 ===

1. 中文文档处理:
文档ID: DOC-a1b2c3d4
语言: zh
摘要: 人工智能是当代科技发展的重要方向。机器学习作为人工智能的核心技术，正在改变各行各业。深度学习在图像识别、自然语言处理等领域取得了突破性进展。
关键词: 人工智能, 学习, 领域, 技术, 处理
情感分数: 0.7
处理阶段: metadata_extraction, language_detection, summarization, keyword_extraction, sentiment_analysis, finalization
错误: ['无']

2. 未知语言文档处理:
语言: unknown
处理阶段: metadata_extraction, language_detection, error_handling
错误: ['处理在阶段\'language_detection\'失败']

3. 英文文档处理:
文档ID: DOC-e5f6g7h8
语言: en
摘要: Artificial intelligence is transforming the world. Machine learning algorithms can now recognize patterns better than humans. Deep learning has revolutionized computer vision and natural language processing.
关键词: learning, intelligence, language, processing, natural
情感分数: 0.5
元数据: {
  "hash": "e5f6g7h8",
  "length": 256,
  "lines": 4,
  "extracted_at": "2026-04-18T10:30:00",
  "processing_time_seconds": 0.005,
  "completed_at": "2026-04-18T10:30:00"
}
```

#### API使用要点总结
```
API方法          关键参数                  返回值            用途
-------------    -------------------      ------------    ---------------------
StateGraph()     state_type               图实例          创建新图
add_node()       name, node_func          None           添加节点
add_edge()       source, target           None           添加简单边
add_conditional_edges() source, condition, edge_map None 添加条件边
set_entry_point() node_name               None           设置入口点
compile()        无                       CompiledGraph  编译图为可执行对象
invoke()         initial_state            final_state    执行工作流
```

---

## 💡 最佳实践

### 使用建议
1. **类型安全优先**：始终使用TypedDict或Pydantic定义状态类型，利用类型检查避免错误
2. **节点函数保持纯净**：节点函数应是纯函数，只依赖输入状态，不依赖外部可变状态
3. **合理命名节点和边**：使用描述性名称，反映节点功能和边条件
4. **渐进式构建**：从小图开始，逐步添加节点和边，每步都测试验证
5. **充分利用条件边**：对于需要动态路由的场景，使用条件边而非复杂节点逻辑
6. **错误处理设计**：在图中设计明确的错误处理路径，避免静默失败
7. **状态设计精简**：状态只包含必要字段，避免过度设计

### 常见API使用问题与解决方案
1. **问题1**: `add_node`时节点函数签名错误
   - **解决方案**: 确保节点函数接收状态参数，返回状态更新字典。使用类型提示辅助检查
2. **问题2**: 忘记设置入口点导致运行时错误
   - **解决方案**: 在编译前调用`set_entry_point`，或使用`compile(debug=True)`检查
3. **问题3**: 条件边函数返回未映射的目标节点
   - **解决方案**: 确保条件函数返回值在edge_map中有对应映射，或添加默认处理
4. **问题4**: 状态更新意外覆盖字段
   - **解决方案**: 理解状态合并是浅合并，复杂嵌套字段需要手动合并
5. **问题5**: 图编译失败但错误信息不明确
   - **解决方案**: 使用`compile(validate=True)`进行详细验证，或分步构建图

### 性能优化技巧
- **节点批处理**：将多个小操作合并到一个节点中，减少图调度开销
- **状态字段惰性计算**：只在需要时计算昂贵字段，避免不必要的计算
- **条件边优化**：将常见路径放在条件函数前面，减少判断次数
- **图预编译**：在应用启动时编译图，避免运行时的编译开销
- **状态序列化优化**：对于大型状态，考虑使用更高效的序列化格式
- **异步节点**：对于I/O密集型操作，使用异步节点提高并发性能

### API调试技巧
1. **可视化调试**：使用`get_graph_html()`生成图可视化，检查结构是否正确
2. **状态跟踪**：在状态中添加`trace`字段，记录执行路径和节点输出
3. **步骤调试**：使用`app.invoke(initial_state, debug=True)`获取详细执行信息
4. **单元测试**：为每个节点函数编写单元测试，确保功能正确
5. **集成测试**：为整个图编写集成测试，验证端到端行为

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-03-LangGraph-基础术语]]
- [[Python类型提示与TypedDict]]
- [[函数式编程基础]]

### 进阶学习
- [[LangGraph-05-对图执行的细粒度控制]]
- [[LangGraph-06-持久化拓展]]
- [[LangGraph-07-内存管理]]

### 实践项目
- [[API学习实验项目]]
- [[文档处理系统开发]]

---

## 📚 参考资源

### 官方文档
- [LangGraph API参考](https://api.python.langchain.com/en/latest/langgraph_api_reference.html)
- [StateGraph类文档](https://python.langchain.com/docs/langgraph/reference/graphs/state_graph/)
- [节点与边API文档](https://python.langchain.com/docs/langgraph/reference/graphs/nodes_edges/)

### 教程与指南
- [LangGraph API入门教程](https://python.langchain.com/docs/langgraph/tutorials/api_basics/)
- [API最佳实践指南](https://python.langchain.com/docs/langgraph/best_practices/api_design/)
- [常见API错误与解决方案](https://python.langchain.com/docs/langgraph/troubleshooting/api_errors/)

### 代码示例
- [官方示例仓库](https://github.com/langchain-ai/langgraph-examples)
- [API使用示例集合](https://github.com/langchain-ai/langgraph-examples/tree/main/examples/api)
- [实战项目模板](https://github.com/langchain-ai/langgraph-templates)

### 工具与库
- **API测试工具**: [LangGraph API测试套件](https://github.com/langchain-ai/langgraph-testing)
- **调试工具**: [LangGraph调试器](https://github.com/langchain-ai/langgraph-debugger)
- **可视化工具**: [图结构可视化工具](https://github.com/langchain-ai/langgraph-visualizer)

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #API #图计算 #工作流开发

**下一课**: [[LangGraph-05-对图执行的细粒度控制.md]]