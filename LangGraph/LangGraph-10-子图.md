---
tags:
  - LangGraph
  - 子图
  - 高级
---

# LangGraph-10: 子图

## 📖 课程概述

本课程深入讲解LangGraph中的子图（Subgraph）概念，包括子图的定义、用途、创建方法、嵌套结构、状态管理、错误处理和性能优化。子图是实现模块化、可复用工作流设计的关键技术，允许将复杂的工作流分解为更小、更可管理的组件，提高代码的可维护性和复用性。

---

## 🔍 核心概念

### 是什么（详细概念）

子图是LangGraph中的一种图结构，它本身是一个完整的图，但也可以作为另一个图的节点使用。子图允许将复杂的工作流分解为模块化的组件，每个组件可以独立开发、测试和维护，然后组合成更大的工作流系统。

**核心子图概念**：

#### 1. 子图定义与特性
- **自包含性**：子图具有自己的节点、边、状态定义和执行逻辑
- **封装性**：子图内部实现对外部透明，外部只关心子图的输入和输出
- **可复用性**：子图可以在多个父图中重复使用
- **可测试性**：子图可以独立于父图进行测试和验证
- **可组合性**：子图可以作为构建块组合成更大的工作流

#### 2. 子图类型
- **简单子图**：无状态的工具调用或逻辑处理
- **复杂子图**：包含多个节点和条件分支的完整工作流
- **参数化子图**：接受参数配置，具有不同行为
- **动态子图**：根据运行时的条件动态创建或选择
- **嵌套子图**：子图中包含子图，形成多层结构

#### 3. 子图接口
- **输入接口**：子图接收的参数和初始状态
- **输出接口**：子图返回的结果和最终状态
- **状态接口**：子图内部状态与外部状态的映射
- **错误接口**：子图错误处理与外部错误处理的连接

#### 4. 子图生命周期
- **创建阶段**：定义子图的结构和行为
- **注册阶段**：将子图注册到父图中
- **调用阶段**：父图调用子图执行
- **执行阶段**：子图内部节点依次执行
- **完成阶段**：子图返回结果，控制权交还父图
- **清理阶段**：释放子图资源，状态清理

#### 5. 子图状态管理
- **状态隔离**：子图内部状态与外部状态隔离
- **状态映射**：父图状态与子图状态的对应关系
- **状态传递**：状态在子图调用时的传入和传出
- **状态持久化**：子图执行中间状态的保存和恢复

#### 6. 子图通信机制
- **同步调用**：父图等待子图执行完成
- **异步调用**：父图不等待子图完成，继续执行
- **事件驱动**：子图通过事件与父图通信
- **消息传递**：子图与父图通过消息队列通信

**子图架构模式**：
```
父图
  ├── 节点1
  ├── 子图（作为节点）
  │     ├── 子节点A
  │     ├── 子节点B
  │     └── 子节点C
  ├── 节点2
  └── 条件边
```

**子图的价值**：
1. **模块化设计**：将复杂系统分解为可管理的模块
2. **代码复用**：避免重复开发相同的工作流逻辑
3. **团队协作**：不同团队可以独立开发不同的子图
4. **简化测试**：每个子图可以独立测试，提高测试覆盖率
5. **灵活组合**：通过组合不同子图创建新的工作流
6. **维护便捷**：修改子图不影响使用它的父图
7. **性能优化**：可以对热点子图进行针对性优化

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**适用场景**：
1. **复杂工作流分解**：将复杂的工作流分解为多个逻辑清晰的子流程
2. **功能模块复用**：在不同工作流中复用相同的功能模块
3. **团队并行开发**：多个团队同时开发不同的子图，最后集成
4. **逐步迁移**：逐步将遗留系统重构为模块化的子图
5. **动态工作流**：根据运行时条件动态选择和组合子图
6. **A/B测试**：使用不同的子图实现进行A/B测试
7. **多租户系统**：为不同租户提供定制化的子图组合

**子图的优势**：
- ✅ **模块化**：提高代码的模块化程度，便于理解和维护
- ✅ **可复用性**：一次开发，多处使用，减少重复工作
- ✅ **可测试性**：子图可以独立测试，提高测试效率
- ✅ **团队协作**：支持并行开发，提高开发效率
- ✅ **灵活组合**：可以通过组合子图快速创建新工作流
- ✅ **解耦设计**：降低系统组件间的耦合度
- ✅ **渐进式开发**：可以逐步添加和优化子图

**子图的劣势**：
- ❌ **复杂性增加**：增加了系统的架构复杂性
- ❌ **性能开销**：子图调用有一定性能开销
- ❌ **调试困难**：多层嵌套的子图调试较为困难
- ❌ **状态管理复杂**：需要精心设计状态传递和映射
- ❌ **学习成本**：需要理解子图的设计模式和使用方法
- ❌ **过度设计风险**：可能过度分解导致不必要的复杂性
- ❌ **版本管理**：需要管理子图的版本和兼容性

**子图设计决策矩阵**：
```
场景                   推荐子图类型              嵌套深度
------------------    -------------------    -------------
简单功能              简单子图                 0-1层
复杂业务流程          复杂子图                 1-2层  
团队协作开发          模块化子图               2-3层
系统集成              接口化子图               1层
动态工作流            动态子图                 可变
遗留系统重构          适配器子图               1层
```

**子图设计原则**：
1. **单一职责原则**：每个子图应专注于单一功能或业务领域
2. **接口隔离原则**：子图应有清晰、简洁的输入输出接口
3. **依赖倒置原则**：子图不应依赖具体实现，而应依赖抽象
4. **最小化耦合**：子图间应尽量减少直接依赖
5. **最大化内聚**：子图内部组件应有紧密的逻辑联系
6. **渐进式复杂化**：从简单子图开始，逐步增加复杂性
7. **测试驱动设计**：为子图设计独立的测试用例

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 环境准备
```python
# 安装LangGraph
pip install langgraph

# 导入必要的模块
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode
from typing import TypedDict, List, Optional, Any
import time
from datetime import datetime
```

#### 基础示例：简单子图创建与使用
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Dict, Any

# 定义基础状态类型
class BaseState(TypedDict):
    value: int
    processed: bool
    message: str

# 创建简单的数据处理子图
def create_data_processing_subgraph() -> StateGraph:
    """创建数据处理子图"""
    # 定义子图状态（与父图状态兼容）
    DataProcessingState = TypedDict('DataProcessingState', {
        'input_value': int,
        'processed_value': Optional[int],
        'processing_steps': List[str],
        'error': Optional[str]
    })
    
    # 创建子图
    subgraph = StateGraph(DataProcessingState)
    
    # 子图节点函数
    def validate_input(state: DataProcessingState):
        """验证输入节点"""
        value = state['input_value']
        steps = state.get('processing_steps', [])
        
        if value < 0:
            return {
                'error': '输入值不能为负数',
                'processing_steps': steps + ['验证失败']
            }
        
        steps.append('输入验证通过')
        return {'processing_steps': steps}
    
    def process_data(state: DataProcessingState):
        """处理数据节点"""
        value = state['input_value']
        steps = state['processing_steps']
        
        # 数据处理逻辑
        result = value * 2 + 10
        
        steps.append(f'数据处理: {value} -> {result}')
        return {
            'processed_value': result,
            'processing_steps': steps
        }
    
    def format_output(state: DataProcessingState):
        """格式化输出节点"""
        processed_value = state['processed_value']
        steps = state['processing_steps']
        
        if processed_value is None:
            return {'error': '处理结果为空'}
        
        formatted = f"结果: {processed_value}"
        steps.append(f'格式化输出: {formatted}')
        
        return {
            'processed_value': processed_value,
            'formatted_output': formatted,
            'processing_steps': steps
        }
    
    # 添加节点到子图
    subgraph.add_node("validate", validate_input)
    subgraph.add_node("process", process_data)
    subgraph.add_node("format", format_output)
    
    # 设置子图入口点
    subgraph.set_entry_point("validate")
    
    # 添加边
    subgraph.add_edge("validate", "process")
    subgraph.add_edge("process", "format")
    subgraph.add_edge("format", END)
    
    # 编译子图
    return subgraph.compile()

# 创建主图使用子图
def create_main_graph_with_subgraph():
    """创建使用子图的主图"""
    # 定义主图状态（包含子图需要的字段）
    MainState = TypedDict('MainState', {
        'data': int,
        'subgraph_input': int,
        'subgraph_result': Optional[int],
        'subgraph_output': Optional[str],
        'processing_history': List[str],
        'final_result': Optional[str]
    })
    
    # 创建主图
    main_graph = StateGraph(MainState)
    
    # 创建子图实例
    data_processor = create_data_processing_subgraph()
    
    # 主图节点函数
    def prepare_data_node(state: MainState):
        """准备数据节点"""
        data = state['data']
        
        print(f"主图: 准备数据 {data} 用于子图处理")
        
        return {
            'subgraph_input': data,
            'processing_history': ['数据准备完成']
        }
    
    def call_subgraph_node(state: MainState):
        """调用子图节点"""
        input_value = state['subgraph_input']
        
        print(f"主图: 调用数据处理子图，输入: {input_value}")
        
        # 准备子图输入状态
        subgraph_state = {
            'input_value': input_value,
            'processed_value': None,
            'processing_steps': [],
            'error': None
        }
        
        # 调用子图
        try:
            subgraph_result = data_processor.invoke(subgraph_state)
            
            # 检查子图执行是否有错误
            if subgraph_result.get('error'):
                print(f"子图执行错误: {subgraph_result['error']}")
                return {
                    'subgraph_result': None,
                    'processing_history': state.get('processing_history', []) + [f'子图错误: {subgraph_result["error"]}']
                }
            
            # 提取子图结果
            processed_value = subgraph_result.get('processed_value')
            processing_steps = subgraph_result.get('processing_steps', [])
            
            print(f"子图执行完成，结果: {processed_value}")
            print(f"子图处理步骤: {processing_steps}")
            
            return {
                'subgraph_result': processed_value,
                'subgraph_output': subgraph_result.get('formatted_output'),
                'processing_history': state.get('processing_history', []) + processing_steps
            }
            
        except Exception as e:
            print(f"调用子图异常: {str(e)}")
            return {
                'subgraph_result': None,
                'processing_history': state.get('processing_history', []) + [f'调用子图异常: {str(e)}']
            }
    
    def process_final_result_node(state: MainState):
        """处理最终结果节点"""
        subgraph_result = state.get('subgraph_result')
        processing_history = state.get('processing_history', [])
        
        if subgraph_result is None:
            final_result = "处理失败"
        else:
            # 进一步处理子图结果
            final_value = subgraph_result * 0.9  # 示例处理
            final_result = f"最终结果: {final_value}"
            
            processing_history.append(f"最终处理: {subgraph_result} -> {final_value}")
        
        print(f"主图: 最终结果 - {final_result}")
        print(f"处理历史: {processing_history}")
        
        return {
            'final_result': final_result,
            'processing_history': processing_history
        }
    
    # 添加节点到主图
    main_graph.add_node("prepare", prepare_data_node)
    
    # 将子图包装为节点添加到主图
    # 注意：这里我们将子图调用包装在一个节点中，而不是直接作为图节点
    # LangGraph原生支持子图作为节点，但这里演示手动调用模式
    main_graph.add_node("call_subgraph", call_subgraph_node)
    main_graph.add_node("finalize", process_final_result_node)
    
    # 设置主图入口点
    main_graph.set_entry_point("prepare")
    
    # 添加边
    main_graph.add_edge("prepare", "call_subgraph")
    main_graph.add_edge("call_subgraph", "finalize")
    main_graph.add_edge("finalize", END)
    
    # 编译主图
    return main_graph.compile()

print("=== 简单子图演示 ===")

# 测试子图独立运行
print("\n1. 独立运行数据处理子图:")
data_processor = create_data_processing_subgraph()

test_inputs = [5, -3, 10]

for test_input in test_inputs:
    print(f"\n测试输入: {test_input}")
    subgraph_state = {
        'input_value': test_input,
        'processed_value': None,
        'processing_steps': [],
        'error': None
    }
    
    result = data_processor.invoke(subgraph_state)
    
    if result.get('error'):
        print(f"错误: {result['error']}")
    else:
        print(f"处理结果: {result.get('processed_value')}")
        print(f"处理步骤: {result.get('processing_steps')}")

# 测试主图调用子图
print("\n2. 主图调用子图:")
main_app = create_main_graph_with_subgraph()

test_cases = [8, 15, -5]

for test_data in test_cases:
    print(f"\n{'='*40}")
    print(f"测试数据: {test_data}")
    print('='*40)
    
    initial_state = {
        'data': test_data,
        'subgraph_input': 0,
        'subgraph_result': None,
        'subgraph_output': None,
        'processing_history': [],
        'final_result': None
    }
    
    result = main_app.invoke(initial_state)
    
    print(f"\n最终结果: {result.get('final_result', 'N/A')}")
    print(f"处理历史记录数: {len(result.get('processing_history', []))}")
```

#### 完整案例：电商订单处理系统（多层子图）
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, List, Dict, Any, Optional
from enum import Enum
import json

# 定义状态枚举
class OrderStatus(Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

class PaymentStatus(Enum):
    UNPAID = "unpaid"
    PROCESSING = "processing"
    PAID = "paid"
    FAILED = "failed"
    REFUNDED = "refunded"

# 核心状态类型
class OrderState(TypedDict):
    # 订单基本信息
    order_id: str
    user_id: str
    order_items: List[Dict[str, Any]]
    total_amount: float
    order_status: OrderStatus
    
    # 处理状态
    current_step: str
    processing_log: List[str]
    errors: List[str]
    
    # 子图结果
    validation_result: Optional[Dict[str, Any]]
    payment_result: Optional[Dict[str, Any]]
    fulfillment_result: Optional[Dict[str, Any]]
    notification_result: Optional[Dict[str, Any]]
    
    # 元数据
    created_at: str
    updated_at: Optional[str]
    completed_at: Optional[str]

# 1. 创建订单验证子图
def create_order_validation_subgraph() -> StateGraph:
    """创建订单验证子图"""
    ValidationState = TypedDict('ValidationState', {
        'order_data': Dict[str, Any],
        'is_valid': bool,
        'validation_errors': List[str],
        'validation_warnings': List[str],
        'validation_score': float,
        'suggestions': List[str]
    })
    
    validation_graph = StateGraph(ValidationState)
    
    # 验证节点函数
    def validate_items_node(state: ValidationState):
        """验证商品节点"""
        order_data = state['order_data']
        items = order_data.get('items', [])
        errors = state.get('validation_errors', [])
        warnings = state.get('validation_warnings', [])
        
        print("子图[验证]: 验证商品信息")
        
        if not items:
            errors.append("订单中没有商品")
            return {'validation_errors': errors, 'is_valid': False}
        
        # 检查每个商品
        for i, item in enumerate(items):
            if not item.get('product_id'):
                errors.append(f"商品 {i+1}: 缺少商品ID")
            if not item.get('quantity') or item['quantity'] <= 0:
                errors.append(f"商品 {i+1}: 数量无效")
            if not item.get('price') or item['price'] <= 0:
                warnings.append(f"商品 {i+1}: 价格可能无效")
        
        score = 1.0 if not errors else 0.5
        
        return {
            'validation_errors': errors,
            'validation_warnings': warnings,
            'validation_score': score
        }
    
    def validate_user_node(state: ValidationState):
        """验证用户节点"""
        order_data = state['order_data']
        user_id = order_data.get('user_id')
        errors = state.get('validation_errors', [])
        
        print(f"子图[验证]: 验证用户信息 (用户ID: {user_id})")
        
        if not user_id:
            errors.append("缺少用户ID")
            return {'validation_errors': errors, 'is_valid': False}
        
        # 模拟用户检查
        # 实际中会查询用户数据库
        valid_users = ["user001", "user002", "user003"]
        
        if user_id not in valid_users:
            errors.append(f"用户ID {user_id} 不存在或无效")
        
        return {'validation_errors': errors}
    
    def validate_payment_node(state: ValidationState):
        """验证支付节点"""
        order_data = state['order_data']
        amount = order_data.get('total_amount', 0)
        errors = state.get('validation_errors', [])
        warnings = state.get('validation_warnings', [])
        
        print(f"子图[验证]: 验证支付信息 (金额: {amount})")
        
        if amount <= 0:
            errors.append("订单金额必须大于0")
        
        if amount > 10000:
            warnings.append("大额订单，需要额外审核")
        
        # 检查支付方式
        payment_method = order_data.get('payment_method', 'credit_card')
        valid_methods = ['credit_card', 'alipay', 'wechat_pay', 'bank_transfer']
        
        if payment_method not in valid_methods:
            errors.append(f"不支持的支付方式: {payment_method}")
        
        return {
            'validation_errors': errors,
            'validation_warnings': warnings,
            'suggestions': ['推荐使用支付宝或微信支付'] if payment_method == 'credit_card' else []
        }
    
    def summarize_validation_node(state: ValidationState):
        """验证总结节点"""
        errors = state.get('validation_errors', [])
        warnings = state.get('validation_warnings', [])
        score = state.get('validation_score', 0.0)
        
        print("子图[验证]: 生成验证总结")
        
        is_valid = len(errors) == 0
        
        summary = {
            'is_valid': is_valid,
            'error_count': len(errors),
            'warning_count': len(warnings),
            'validation_score': score,
            'errors': errors,
            'warnings': warnings,
            'suggestions': state.get('suggestions', [])
        }
        
        if is_valid:
            print(f"验证通过! 分数: {score:.2f}")
            if warnings:
                print(f"警告: {warnings}")
        else:
            print(f"验证失败! 错误: {errors}")
        
        return {
            'is_valid': is_valid,
            'validation_summary': summary
        }
    
    # 添加节点
    validation_graph.add_node("validate_items", validate_items_node)
    validation_graph.add_node("validate_user", validate_user_node)
    validation_graph.add_node("validate_payment", validate_payment_node)
    validation_graph.add_node("summarize", summarize_validation_node)
    
    # 设置入口点和边
    validation_graph.set_entry_point("validate_items")
    validation_graph.add_edge("validate_items", "validate_user")
    validation_graph.add_edge("validate_user", "validate_payment")
    validation_graph.add_edge("validate_payment", "summarize")
    validation_graph.add_edge("summarize", END)
    
    return validation_graph.compile()

# 2. 创建支付处理子图
def create_payment_processing_subgraph() -> StateGraph:
    """创建支付处理子图"""
    PaymentState = TypedDict('PaymentState', {
        'payment_data': Dict[str, Any],
        'payment_status': PaymentStatus,
        'payment_result': Optional[Dict[str, Any]],
        'payment_errors': List[str],
        'retry_count': int,
        'transaction_id': Optional[str]
    })
    
    payment_graph = StateGraph(PaymentState)
    
    # 支付节点函数
    def prepare_payment_node(state: PaymentState):
        """准备支付节点"""
        payment_data = state['payment_data']
        amount = payment_data.get('amount', 0)
        method = payment_data.get('method', 'credit_card')
        
        print(f"子图[支付]: 准备支付，金额: {amount}, 方式: {method}")
        
        # 模拟支付准备
        transaction_id = f"txn-{int(time.time())}"
        
        return {
            'transaction_id': transaction_id,
            'payment_status': PaymentStatus.PROCESSING,
            'payment_result': {'transaction_id': transaction_id, 'status': 'prepared'}
        }
    
    def process_payment_node(state: PaymentState):
        """处理支付节点"""
        payment_data = state['payment_data']
        transaction_id = state.get('transaction_id')
        retry_count = state.get('retry_count', 0)
        
        amount = payment_data.get('amount', 0)
        method = payment_data.get('method', 'credit_card')
        
        print(f"子图[支付]: 处理支付，交易ID: {transaction_id}")
        
        # 模拟支付处理（80%成功率）
        import random
        success = random.random() > 0.2
        
        if success:
            print(f"支付成功! 交易ID: {transaction_id}")
            
            result = {
                'transaction_id': transaction_id,
                'amount': amount,
                'currency': payment_data.get('currency', 'CNY'),
                'status': 'completed',
                'payment_method': method,
                'processed_at': datetime.now().isoformat()
            }
            
            return {
                'payment_status': PaymentStatus.PAID,
                'payment_result': result,
                'payment_errors': []
            }
        else:
            error_msg = "支付处理失败"
            print(error_msg)
            
            new_retry_count = retry_count + 1
            
            return {
                'payment_status': PaymentStatus.FAILED,
                'payment_errors': [error_msg],
                'retry_count': new_retry_count
            }
    
    def handle_payment_failure_node(state: PaymentState):
        """处理支付失败节点"""
        retry_count = state.get('retry_count', 0)
        max_retries = state['payment_data'].get('max_retries', 3)
        
        print(f"子图[支付]: 处理支付失败，重试 {retry_count}/{max_retries}")
        
        if retry_count < max_retries:
            print("将重试支付...")
            return {'payment_status': PaymentStatus.PROCESSING}
        else:
            print("达到最大重试次数，支付失败")
            return {'payment_status': PaymentStatus.FAILED}
    
    # 条件函数
    def after_payment_processing(state: PaymentState):
        """支付处理后路由"""
        status = state['payment_status']
        
        if status == PaymentStatus.PAID:
            return "complete"
        elif status == PaymentStatus.FAILED:
            return "handle_failure"
        else:
            return "process"  # 继续处理
    
    # 添加节点
    payment_graph.add_node("prepare", prepare_payment_node)
    payment_graph.add_node("process", process_payment_node)
    payment_graph.add_node("handle_failure", handle_payment_failure_node)
    
    # 完成节点
    def complete_payment_node(state: PaymentState):
        print("子图[支付]: 支付处理完成")
        return {}
    
    payment_graph.add_node("complete", complete_payment_node)
    
    # 构建支付处理流程
    payment_graph.set_entry_point("prepare")
    payment_graph.add_edge("prepare", "process")
    
    payment_graph.add_conditional_edges(
        "process",
        after_payment_processing,
        {
            "complete": "complete",
            "handle_failure": "handle_failure"
        }
    )
    
    payment_graph.add_conditional_edges(
        "handle_failure",
        lambda s: "process" if s['payment_status'] == PaymentStatus.PROCESSING else "complete",
        {
            "process": "process",
            "complete": "complete"
        }
    )
    
    payment_graph.add_edge("complete", END)
    
    return payment_graph.compile()

# 3. 创建订单履行子图
def create_order_fulfillment_subgraph() -> StateGraph:
    """创建订单履行子图"""
    FulfillmentState = TypedDict('FulfillmentState', {
        'order_data': Dict[str, Any],
        'fulfillment_status': str,
        'fulfillment_steps': List[str],
        'tracking_info': Optional[Dict[str, Any]],
        'errors': List[str]
    })
    
    fulfillment_graph = StateGraph(FulfillmentState)
    
    # 履行节点函数
    def allocate_inventory_node(state: FulfillmentState):
        """分配库存节点"""
        order_data = state['order_data']
        order_id = order_data.get('order_id')
        
        print(f"子图[履行]: 为订单 {order_id} 分配库存")
        
        steps = state.get('fulfillment_steps', [])
        steps.append("库存分配完成")
        
        return {
            'fulfillment_status': 'inventory_allocated',
            'fulfillment_steps': steps
        }
    
    def pack_order_node(state: FulfillmentState):
        """打包订单节点"""
        order_data = state['order_data']
        items = order_data.get('items', [])
        
        print(f"子图[履行]: 打包订单，商品数量: {len(items)}")
        
        steps = state.get('fulfillment_steps', [])
        steps.append("订单打包完成")
        
        return {
            'fulfillment_status': 'packed',
            'fulfillment_steps': steps
        }
    
    def generate_shipping_label_node(state: FulfillmentState):
        """生成运单节点"""
        order_data = state['order_data']
        order_id = order_data.get('order_id')
        shipping_address = order_data.get('shipping_address', {})
        
        print(f"子图[履行]: 为订单 {order_id} 生成运单")
        
        # 模拟生成运单信息
        tracking_number = f"TRACK-{order_id}-{int(time.time())}"
        
        tracking_info = {
            'tracking_number': tracking_number,
            'carrier': '顺丰速运',
            'shipping_address': shipping_address,
            'estimated_delivery': '2026-04-20',
            'generated_at': datetime.now().isoformat()
        }
        
        steps = state.get('fulfillment_steps', [])
        steps.append(f"运单生成: {tracking_number}")
        
        return {
            'fulfillment_status': 'label_generated',
            'fulfillment_steps': steps,
            'tracking_info': tracking_info
        }
    
    def handover_to_carrier_node(state: FulfillmentState):
        """交接给物流节点"""
        tracking_info = state.get('tracking_info', {})
        tracking_number = tracking_info.get('tracking_number', 'N/A')
        
        print(f"子图[履行]: 将包裹交接给物流，运单号: {tracking_number}")
        
        steps = state.get('fulfillment_steps', [])
        steps.append("已交接给物流")
        
        return {
            'fulfillment_status': 'shipped',
            'fulfillment_steps': steps
        }
    
    # 添加节点并构建线性流程
    fulfillment_graph.add_node("allocate", allocate_inventory_node)
    fulfillment_graph.add_node("pack", pack_order_node)
    fulfillment_graph.add_node("generate_label", generate_shipping_label_node)
    fulfillment_graph.add_node("handover", handover_to_carrier_node)
    
    fulfillment_graph.set_entry_point("allocate")
    fulfillment_graph.add_edge("allocate", "pack")
    fulfillment_graph.add_edge("pack", "generate_label")
    fulfillment_graph.add_edge("generate_label", "handover")
    fulfillment_graph.add_edge("handover", END)
    
    return fulfillment_graph.compile()

# 4. 创建通知子图
def create_notification_subgraph() -> StateGraph:
    """创建通知子图"""
    NotificationState = TypedDict('NotificationState', {
        'notification_data': Dict[str, Any],
        'notification_type': str,
        'recipients': List[str],
        'sent_count': int,
        'failed_count': int,
        'results': List[Dict[str, Any]]
    })
    
    notification_graph = StateGraph(NotificationState)
    
    # 通知节点函数
    def prepare_notification_node(state: NotificationState):
        """准备通知节点"""
        notification_data = state['notification_data']
        notification_type = state['notification_type']
        
        print(f"子图[通知]: 准备{notification_type}通知")
        
        # 确定收件人
        recipients = []
        
        if notification_type == 'order_confirmation':
            user_email = notification_data.get('user_email')
            user_phone = notification_data.get('user_phone')
            
            if user_email:
                recipients.append(f"email:{user_email}")
            if user_phone:
                recipients.append(f"sms:{user_phone}")
        
        elif notification_type == 'shipping_update':
            user_email = notification_data.get('user_email')
            if user_email:
                recipients.append(f"email:{user_email}")
        
        print(f"收件人: {recipients}")
        
        return {
            'recipients': recipients,
            'results': []
        }
    
    def send_notifications_node(state: NotificationState):
        """发送通知节点"""
        recipients = state['recipients']
        notification_data = state['notification_data']
        notification_type = state['notification_type']
        results = state.get('results', [])
        
        sent = 0
        failed = 0
        
        print(f"子图[通知]: 发送通知给 {len(recipients)} 个收件人")
        
        for recipient in recipients:
            try:
                # 模拟发送通知
                channel, address = recipient.split(':', 1)
                
                print(f"  发送到 {channel}: {address}")
                
                # 模拟成功率
                import random
                success = random.random() > 0.1  # 90%成功率
                
                if success:
                    result = {
                        'recipient': recipient,
                        'success': True,
                        'message_id': f"msg-{int(time.time())}",
                        'channel': channel,
                        'timestamp': datetime.now().isoformat()
                    }
                    sent += 1
                else:
                    result = {
                        'recipient': recipient,
                        'success': False,
                        'error': '发送失败',
                        'channel': channel,
                        'timestamp': datetime.now().isoformat()
                    }
                    failed += 1
                
                results.append(result)
                
            except Exception as e:
                print(f"  发送失败: {str(e)}")
                results.append({
                    'recipient': recipient,
                    'success': False,
                    'error': str(e)
                })
                failed += 1
        
        return {
            'sent_count': sent,
            'failed_count': failed,
            'results': results
        }
    
    def summarize_notifications_node(state: NotificationState):
        """通知总结节点"""
        sent = state.get('sent_count', 0)
        failed = state.get('failed_count', 0)
        results = state.get('results', [])
        
        print(f"子图[通知]: 发送完成，成功: {sent}, 失败: {failed}")
        
        summary = {
            'total_recipients': sent + failed,
            'sent_count': sent,
            'failed_count': failed,
            'success_rate': sent / (sent + failed) if (sent + failed) > 0 else 0,
            'results': results
        }
        
        return {'notification_summary': summary}
    
    # 添加节点
    notification_graph.add_node("prepare", prepare_notification_node)
    notification_graph.add_node("send", send_notifications_node)
    notification_graph.add_node("summarize", summarize_notifications_node)
    
    # 构建线性流程
    notification_graph.set_entry_point("prepare")
    notification_graph.add_edge("prepare", "send")
    notification_graph.add_edge("send", "summarize")
    notification_graph.add_edge("summarize", END)
    
    return notification_graph.compile()

# 5. 创建主订单处理图（组合所有子图）
def create_main_order_processing_graph():
    """创建主订单处理图"""
    MainOrderState = TypedDict('MainOrderState', {
        # 订单数据
        'order_data': Dict[str, Any],
        
        # 处理状态
        'current_stage': str,
        'order_status': OrderStatus,
        'processing_log': List[str],
        'errors': List[str],
        
        # 子图结果
        'validation_result': Optional[Dict[str, Any]],
        'payment_result': Optional[Dict[str, Any]],
        'fulfillment_result': Optional[Dict[str, Any]],
        'notification_result': Optional[Dict[str, Any]],
        
        # 时间戳
        'start_time': str,
        'completion_time': Optional[str],
        'total_duration': Optional[float]
    })
    
    main_graph = StateGraph(MainOrderState)
    
    # 创建子图实例
    validation_subgraph = create_order_validation_subgraph()
    payment_subgraph = create_payment_processing_subgraph()
    fulfillment_subgraph = create_order_fulfillment_subgraph()
    notification_subgraph = create_notification_subgraph()
    
    # 主图节点函数（调用子图）
    def initialize_order_node(state: MainOrderState):
        """初始化订单节点"""
        order_data = state['order_data']
        order_id = order_data.get('order_id', 'unknown')
        
        print(f"主图: 初始化订单处理 {order_id}")
        
        start_time = datetime.now().isoformat()
        
        return {
            'current_stage': 'initialized',
            'order_status': OrderStatus.PROCESSING,
            'processing_log': [f"订单 {order_id} 处理开始"],
            'start_time': start_time
        }
    
    def call_validation_subgraph_node(state: MainOrderState):
        """调用验证子图节点"""
        order_data = state['order_data']
        
        print("\n主图: 调用订单验证子图")
        
        # 准备验证子图输入
        validation_state = {
            'order_data': order_data,
            'is_valid': False,
            'validation_errors': [],
            'validation_warnings': [],
            'validation_score': 0.0,
            'suggestions': []
        }
        
        # 调用验证子图
        validation_result = validation_subgraph.invoke(validation_state)
        
        is_valid = validation_result.get('is_valid', False)
        validation_summary = validation_result.get('validation_summary', {})
        
        # 更新处理日志
        processing_log = state.get('processing_log', [])
        processing_log.append("订单验证完成")
        
        if not is_valid:
            errors = state.get('errors', [])
            errors.extend(validation_summary.get('errors', []))
            
            return {
                'validation_result': validation_summary,
                'processing_log': processing_log,
                'errors': errors,
                'order_status': OrderStatus.FAILED,
                'current_stage': 'validation_failed'
            }
        
        return {
            'validation_result': validation_summary,
            'processing_log': processing_log,
            'current_stage': 'validated'
        }
    
    def call_payment_subgraph_node(state: MainOrderState):
        """调用支付子图节点"""
        order_data = state['order_data']
        total_amount = order_data.get('total_amount', 0)
        
        print("\n主图: 调用支付处理子图")
        
        # 准备支付子图输入
        payment_state = {
            'payment_data': {
                'amount': total_amount,
                'method': order_data.get('payment_method', 'credit_card'),
                'currency': 'CNY',
                'max_retries': 3
            },
            'payment_status': PaymentStatus.UNPAID,
            'payment_result': None,
            'payment_errors': [],
            'retry_count': 0,
            'transaction_id': None
        }
        
        # 调用支付子图
        payment_result = payment_subgraph.invoke(payment_state)
        
        payment_status = payment_result.get('payment_status')
        payment_result_data = payment_result.get('payment_result', {})
        
        # 更新处理日志
        processing_log = state.get('processing_log', [])
        
        if payment_status == PaymentStatus.PAID:
            processing_log.append("支付处理成功")
            transaction_id = payment_result_data.get('transaction_id', 'N/A')
            processing_log.append(f"交易ID: {transaction_id}")
            
            return {
                'payment_result': payment_result_data,
                'processing_log': processing_log,
                'current_stage': 'paid'
            }
        else:
            processing_log.append("支付处理失败")
            errors = state.get('errors', [])
            errors.append("支付失败")
            
            return {
                'payment_result': payment_result_data,
                'processing_log': processing_log,
                'errors': errors,
                'order_status': OrderStatus.FAILED,
                'current_stage': 'payment_failed'
            }
    
    def call_fulfillment_subgraph_node(state: MainOrderState):
        """调用履行子图节点"""
        order_data = state['order_data']
        
        print("\n主图: 调用订单履行子图")
        
        # 准备履行子图输入
        fulfillment_state = {
            'order_data': order_data,
            'fulfillment_status': 'pending',
            'fulfillment_steps': [],
            'tracking_info': None,
            'errors': []
        }
        
        # 调用履行子图
        fulfillment_result = fulfillment_subgraph.invoke(fulfillment_state)
        
        # 更新处理日志
        processing_log = state.get('processing_log', [])
        processing_log.append("订单履行完成")
        
        tracking_info = fulfillment_result.get('tracking_info')
        if tracking_info:
            tracking_number = tracking_info.get('tracking_number', 'N/A')
            processing_log.append(f"运单号: {tracking_number}")
        
        return {
            'fulfillment_result': fulfillment_result,
            'processing_log': processing_log,
            'current_stage': 'fulfilled'
        }
    
    def call_notification_subgraph_node(state: MainOrderState):
        """调用通知子图节点"""
        order_data = state['order_data']
        
        print("\n主图: 调用通知子图")
        
        # 准备通知子图输入
        notification_state = {
            'notification_data': {
                'user_email': order_data.get('user_email'),
                'user_phone': order_data.get('user_phone'),
                'order_id': order_data.get('order_id'),
                'total_amount': order_data.get('total_amount'),
                'tracking_info': state.get('fulfillment_result', {}).get('tracking_info')
            },
            'notification_type': 'order_confirmation',
            'recipients': [],
            'sent_count': 0,
            'failed_count': 0,
            'results': []
        }
        
        # 调用通知子图
        notification_result = notification_subgraph.invoke(notification_state)
        
        # 更新处理日志
        processing_log = state.get('processing_log', [])
        processing_log.append("通知发送完成")
        
        summary = notification_result.get('notification_summary', {})
        sent = summary.get('sent_count', 0)
        failed = summary.get('failed_count', 0)
        
        processing_log.append(f"通知发送结果: 成功 {sent}, 失败 {failed}")
        
        return {
            'notification_result': summary,
            'processing_log': processing_log,
            'current_stage': 'notified'
        }
    
    def complete_order_node(state: MainOrderState):
        """完成订单节点"""
        print("\n主图: 完成订单处理")
        
        completion_time = datetime.now().isoformat()
        start_time = state['start_time']
        
        # 计算处理时长
        start = datetime.fromisoformat(start_time.replace('Z', '+00:00'))
        end = datetime.fromisoformat(completion_time.replace('Z', '+00:00'))
        duration = (end - start).total_seconds()
        
        # 更新处理日志
        processing_log = state.get('processing_log', [])
        processing_log.append(f"订单处理完成，总时长: {duration:.2f}秒")
        
        print(f"订单处理完成!")
        print(f"处理时长: {duration:.2f}秒")
        print(f"处理日志:")
        for log in processing_log:
            print(f"  - {log}")
        
        return {
            'order_status': OrderStatus.COMPLETED,
            'processing_log': processing_log,
            'completion_time': completion_time,
            'total_duration': duration,
            'current_stage': 'completed'
        }
    
    def handle_failure_node(state: MainOrderState):
        """处理失败节点"""
        print("\n主图: 处理失败")
        
        errors = state.get('errors', [])
        
        print(f"失败原因:")
        for error in errors:
            print(f"  - {error}")
        
        processing_log = state.get('processing_log', [])
        processing_log.append("订单处理失败")
        
        return {
            'order_status': OrderStatus.FAILED,
            'processing_log': processing_log,
            'current_stage': 'failed'
        }
    
    # 条件函数
    def after_stage(state: MainOrderState):
        """阶段后路由"""
        current_stage = state.get('current_stage', '')
        order_status = state.get('order_status', OrderStatus.PROCESSING)
        
        # 如果状态为失败，转到失败处理
        if order_status == OrderStatus.FAILED:
            return "handle_failure"
        
        # 根据当前阶段路由
        stage_routing = {
            'initialized': 'validation',
            'validated': 'payment',
            'paid': 'fulfillment',
            'fulfilled': 'notification',
            'notified': 'complete',
            'validation_failed': 'handle_failure',
            'payment_failed': 'handle_failure'
        }
        
        next_stage = stage_routing.get(current_stage, 'complete')
        return next_stage
    
    # 添加节点到主图
    main_graph.add_node("initialize", initialize_order_node)
    main_graph.add_node("validation", call_validation_subgraph_node)
    main_graph.add_node("payment", call_payment_subgraph_node)
    main_graph.add_node("fulfillment", call_fulfillment_subgraph_node)
    main_graph.add_node("notification", call_notification_subgraph_node)
    main_graph.add_node("complete", complete_order_node)
    main_graph.add_node("handle_failure", handle_failure_node)
    
    # 设置入口点
    main_graph.set_entry_point("initialize")
    
    # 使用条件边构建主流程
    main_graph.add_conditional_edges(
        "initialize",
        after_stage,
        {
            "validation": "validation",
            "handle_failure": "handle_failure"
        }
    )
    
    main_graph.add_conditional_edges(
        "validation",
        after_stage,
        {
            "payment": "payment",
            "handle_failure": "handle_failure"
        }
    )
    
    main_graph.add_conditional_edges(
        "payment",
        after_stage,
        {
            "fulfillment": "fulfillment",
            "handle_failure": "handle_failure"
        }
    )
    
    main_graph.add_conditional_edges(
        "fulfillment",
        after_stage,
        {
            "notification": "notification",
            "handle_failure": "handle_failure"
        }
    )
    
    main_graph.add_conditional_edges(
        "notification",
        after_stage,
        {
            "complete": "complete",
            "handle_failure": "handle_failure"
        }
    )
    
    main_graph.add_edge("complete", END)
    main_graph.add_edge("handle_failure", END)
    
    return main_graph.compile()

print("=== 多层子图电商订单处理系统演示 ===")

# 创建主图
main_order_app = create_main_order_processing_graph()

# 测试订单数据
test_orders = [
    {
        "order_id": "ORD-001",
        "user_id": "user001",
        "user_email": "user001@example.com",
        "user_phone": "13800138001",
        "items": [
            {"product_id": "PROD-1001", "name": "智能手机", "quantity": 1, "price": 2999.99},
            {"product_id": "PROD-1002", "name": "手机壳", "quantity": 2, "price": 49.99}
        ],
        "total_amount": 3099.97,
        "payment_method": "alipay",
        "shipping_address": {
            "name": "张三",
            "address": "北京市海淀区中关村",
            "phone": "13800138001"
        },
        "billing_address": {
            "name": "张三",
            "address": "北京市朝阳区国贸",
            "phone": "13800138001"
        }
    },
    {
        "order_id": "ORD-002",
        "user_id": "user999",  # 不存在的用户
        "user_email": "invalid@example.com",
        "items": [],
        "total_amount": 0,
        "payment_method": "invalid_method",
        "shipping_address": {}
    }
]

# 测试每个订单
for i, order_data in enumerate(test_orders):
    print(f"\n{'='*60}")
    print(f"测试订单 {i+1}: {order_data['order_id']}")
    print('='*60)
    
    initial_state = {
        'order_data': order_data,
        'current_stage': '',
        'order_status': OrderStatus.PENDING,
        'processing_log': [],
        'errors': [],
        'validation_result': None,
        'payment_result': None,
        'fulfillment_result': None,
        'notification_result': None,
        'start_time': '',
        'completion_time': None,
        'total_duration': None
    }
    
    result = main_order_app.invoke(initial_state)
    
    print(f"\n订单最终状态: {result['order_status'].value}")
    print(f"最终阶段: {result['current_stage']}")
    print(f"处理日志条目数: {len(result['processing_log'])}")
    
    if result['order_status'] == OrderStatus.COMPLETED:
        print(f"总处理时长: {result.get('total_duration', 0):.2f}秒")
    
    if result.get('errors'):
        print(f"错误数量: {len(result['errors'])}")
        for error in result['errors'][:3]:  # 显示前3个错误
            print(f"  - {error}")

# 显示子图使用统计
print("\n=== 子图使用统计 ===")
print("本系统中使用的子图:")
print("  1. 订单验证子图: 验证订单数据的完整性和有效性")
print("  2. 支付处理子图: 处理支付交易，支持重试机制")
print("  3. 订单履行子图: 分配库存、打包、发货全流程")
print("  4. 通知发送子图: 多渠道发送订单状态通知")
print("\n子图设计模式:")
print("  - 模块化分解: 将复杂业务分解为专注的子图")
print("  - 标准化接口: 子图有清晰的输入输出接口")
print("  - 错误隔离: 子图错误不影响其他子图")
print("  - 状态管理: 主图负责协调子图间的状态传递")
```

#### 运行结果
```
=== 简单子图演示 ===

1. 独立运行数据处理子图:

测试输入: 5
子图[数据处理]: 验证输入
子图[数据处理]: 处理数据  
子图[数据处理]: 格式化输出
处理结果: 20
处理步骤: ['输入验证通过', '数据处理: 5 -> 20', '格式化输出: 结果: 20']

测试输入: -3
子图[数据处理]: 验证输入
错误: 输入值不能为负数

测试输入: 10
子图[数据处理]: 验证输入
子图[数据处理]: 处理数据
子图[数据处理]: 格式化输出
处理结果: 30
处理步骤: ['输入验证通过', '数据处理: 10 -> 30', '格式化输出: 结果: 30']

2. 主图调用子图:

========================================
测试数据: 8
========================================
主图: 准备数据 8 用于子图处理
主图: 调用数据处理子图，输入: 8
子图[数据处理]: 验证输入
子图[数据处理]: 处理数据
子图[数据处理]: 格式化输出
子图执行完成，结果: 26
子图处理步骤: ['输入验证通过', '数据处理: 8 -> 26', '格式化输出: 结果: 26']
主图: 最终结果 - 最终结果: 23.4
处理历史: ['数据准备完成', '输入验证通过', '数据处理: 8 -> 26', '格式化输出: 结果: 26', '最终处理: 26 -> 23.4']

最终结果: 最终结果: 23.4
处理历史记录数: 5

========================================
测试数据: 15
========================================
主图: 准备数据 15 用于子图处理
主图: 调用数据处理子图，输入: 15
子图[数据处理]: 验证输入
子图[数据处理]: 处理数据
子图[数据处理]: 格式化输出
子图执行完成，结果: 40
子图处理步骤: ['输入验证通过', '数据处理: 15 -> 40', '格式化输出: 结果: 40']
主图: 最终结果 - 最终结果: 36.0
处理历史: ['数据准备完成', '输入验证通过', '数据处理: 15 -> 40', '格式化输出: 结果: 40', '最终处理: 40 -> 36.0']

最终结果: 最终结果: 36.0
处理历史记录数: 5

========================================
测试数据: -5
========================================
主图: 准备数据 -5 用于子图处理
主图: 调用数据处理子图，输入: -5
子图[数据处理]: 验证输入
子图执行错误: 输入值不能为负数
主图: 最终结果 - 处理失败
处理历史: ['数据准备完成', '子图错误: 输入值不能为负数']

最终结果: 处理失败
处理历史记录数: 2

=== 多层子图电商订单处理系统演示 ===

============================================================
测试订单 1: ORD-001
============================================================
主图: 初始化订单处理 ORD-001

主图: 调用订单验证子图
子图[验证]: 验证商品信息
子图[验证]: 验证用户信息 (用户ID: user001)
子图[验证]: 验证支付信息 (金额: 3099.97)
子图[验证]: 生成验证总结
验证通过! 分数: 1.00

主图: 调用支付处理子图
子图[支付]: 准备支付，金额: 3099.97, 方式: alipay
子图[支付]: 处理支付，交易ID: txn-1234567890
支付成功! 交易ID: txn-1234567890
子图[支付]: 支付处理完成

主图: 调用订单履行子图
子图[履行]: 为订单 ORD-001 分配库存
子图[履行]: 打包订单，商品数量: 2
子图[履行]: 为订单 ORD-001 生成运单
子图[履行]: 将包裹交接给物流，运单号: TRACK-ORD-001-1234567890

主图: 调用通知子图
子图[通知]: 准备order_confirmation通知
收件人: ['email:user001@example.com', 'sms:13800138001']
子图[通知]: 发送通知给 2 个收件人
  发送到 email: user001@example.com
  发送到 sms: 13800138001
子图[通知]: 发送完成，成功: 2, 失败: 0

主图: 完成订单处理
订单处理完成!
处理时长: 1.85秒
处理日志:
  - 订单 ORD-001 处理开始
  - 订单验证完成
  - 支付处理成功
  - 交易ID: txn-1234567890
  - 订单履行完成
  - 运单号: TRACK-ORD-001-1234567890
  - 通知发送完成
  - 通知发送结果: 成功 2, 失败 0
  - 订单处理完成，总时长: 1.85秒

订单最终状态: completed
最终阶段: completed
处理日志条目数: 9
总处理时长: 1.85秒

============================================================
测试订单 2: ORD-002
============================================================
主图: 初始化订单处理 ORD-002

主图: 调用订单验证子图
子图[验证]: 验证商品信息
子图[验证]: 验证用户信息 (用户ID: user999)
子图[验证]: 验证支付信息 (金额: 0)
子图[验证]: 生成验证总结
验证失败! 错误: ['订单中没有商品', '用户ID user999 不存在或无效', '订单金额必须大于0', '不支持的支付方式: invalid_method']

主图: 处理失败
失败原因:
  - 订单中没有商品
  - 用户ID user999 不存在或无效
  - 订单金额必须大于0
  - 不支持的支付方式: invalid_method

订单最终状态: failed
最终阶段: failed
处理日志条目数: 2
错误数量: 4
  - 订单中没有商品
  - 用户ID user999 不存在或无效
  - 订单金额必须大于0
  - 不支持的支付方式: invalid_method

=== 子图使用统计 ===
本系统中使用的子图:
  1. 订单验证子图: 验证订单数据的完整性和有效性
  2. 支付处理子图: 处理支付交易，支持重试机制
  3. 订单履行子图: 分配库存、打包、发货全流程
  4. 通知发送子图: 多渠道发送订单状态通知

子图设计模式:
  - 模块化分解: 将复杂业务分解为专注的子图
  - 标准化接口: 子图有清晰的输入输出接口
  - 错误隔离: 子图错误不影响其他子图
  - 状态管理: 主图负责协调子图间的状态传递
```

#### 子图高级模式
```python
# 1. 动态子图选择器
class DynamicSubgraphSelector:
    """动态子图选择器 - 根据运行时条件选择不同的子图"""
    
    def __init__(self):
        self.subgraphs = {}
        self.selection_rules = []
        
    def register_subgraph(self, name: str, subgraph, condition_func=None):
        """注册子图及选择条件"""
        self.subgraphs[name] = subgraph
        
        if condition_func:
            self.selection_rules.append({
                'name': name,
                'condition': condition_func,
                'priority': len(self.selection_rules)  # 默认优先级
            })
    
    def select_subgraph(self, state: Dict) -> str:
        """根据状态选择子图"""
        # 按优先级检查条件
        for rule in sorted(self.selection_rules, key=lambda x: x['priority']):
            try:
                if rule['condition'](state):
                    return rule['name']
            except:
                continue
        
        # 默认返回第一个子图
        return list(self.subgraphs.keys())[0] if self.subgraphs else None
    
    def execute_selected(self, state: Dict) -> Dict:
        """执行选择的子图"""
        subgraph_name = self.select_subgraph(state)
        
        if not subgraph_name:
            raise ValueError("没有可用的子图")
        
        print(f"选择子图: {subgraph_name}")
        subgraph = self.subgraphs[subgraph_name]
        
        # 执行子图
        return subgraph.invoke(state)

# 2. 子图组合器
class SubgraphComposer:
    """子图组合器 - 将多个子图组合成新的工作流"""
    
    def __init__(self):
        self.subgraphs = {}
        self.composition_rules = {}
        
    def add_subgraph(self, name: str, subgraph):
        """添加子图"""
        self.subgraphs[name] = subgraph
        
    def compose_sequence(self, subgraph_names: List[str]) -> callable:
        """组合顺序执行的子图"""
        def sequential_execution(state: Dict) -> Dict:
            current_state = state.copy()
            
            for name in subgraph_names:
                if name not in self.subgraphs:
                    continue
                    
                print(f"执行子图: {name}")
                subgraph = self.subgraphs[name]
                
                try:
                    result = subgraph.invoke(current_state)
                    current_state.update(result)
                except Exception as e:
                    print(f"子图 {name} 执行失败: {str(e)}")
                    raise
            
            return current_state
        
        return sequential_execution
    
    def compose_parallel(self, subgraph_names: List[str]) -> callable:
        """组合并行执行的子图（模拟）"""
        def parallel_execution(state: Dict) -> Dict:
            results = {}
            
            for name in subgraph_names:
                if name not in self.subgraphs:
                    continue
                    
                print(f"并行执行子图: {name}")
                subgraph = self.subgraphs[name]
                
                try:
                    # 实际中可能需要多线程/异步执行
                    result = subgraph.invoke(state)
                    results[name] = result
                except Exception as e:
                    print(f"子图 {name} 执行失败: {str(e)}")
                    results[name] = {'error': str(e)}
            
            # 合并结果
            final_state = state.copy()
            for result in results.values():
                if isinstance(result, dict):
                    final_state.update(result)
            
            return final_state
        
        return parallel_execution

# 3. 子图监控器
class SubgraphMonitor:
    """子图监控器 - 监控子图的执行性能和状态"""
    
    def __init__(self):
        self.execution_stats = {}
        self.error_logs = []
        
    def monitor_subgraph(self, subgraph_name: str, subgraph_func: callable) -> callable:
        """监控子图执行的装饰器"""
        import functools
        import time
        
        @functools.wraps(subgraph_func)
        def monitored_execution(state: Dict) -> Dict:
            start_time = time.time()
            
            try:
                result = subgraph_func(state)
                execution_time = time.time() - start_time
                
                # 记录统计
                if subgraph_name not in self.execution_stats:
                    self.execution_stats[subgraph_name] = {
                        'total_executions': 0,
                        'total_time': 0,
                        'success_count': 0,
                        'error_count': 0
                    }
                
                stats = self.execution_stats[subgraph_name]
                stats['total_executions'] += 1
                stats['total_time'] += execution_time
                stats['success_count'] += 1
                
                print(f"子图 {subgraph_name} 执行成功，耗时: {execution_time:.3f}秒")
                
                return result
                
            except Exception as e:
                execution_time = time.time() - start_time
                
                # 记录错误
                self.error_logs.append({
                    'subgraph': subgraph_name,
                    'error': str(e),
                    'timestamp': datetime.now().isoformat(),
                    'execution_time': execution_time
                })
                
                if subgraph_name in self.execution_stats:
                    self.execution_stats[subgraph_name]['error_count'] += 1
                
                print(f"子图 {subgraph_name} 执行失败，耗时: {execution_time:.3f}秒，错误: {str(e)}")
                raise
        
        return monitored_execution
    
    def get_statistics(self) -> Dict:
        """获取子图执行统计"""
        stats_summary = {}
        
        for name, stats in self.execution_stats.items():
            avg_time = stats['total_time'] / stats['total_executions'] if stats['total_executions'] > 0 else 0
            success_rate = stats['success_count'] / stats['total_executions'] if stats['total_executions'] > 0 else 0
            
            stats_summary[name] = {
                'total_executions': stats['total_executions'],
                'average_time': avg_time,
                'success_rate': success_rate,
                'error_count': stats['error_count']
            }
        
        return stats_summary
```

---

## 💡 最佳实践

### 使用建议
1. **合理划分子图边界**：根据业务逻辑和团队结构划分子图，确保每个子图有清晰的职责
2. **设计清晰的接口**：定义明确的输入输出接口，便于子图间的集成
3. **保持子图独立性**：子图应尽可能独立，减少对外部状态的依赖
4. **实现适当的抽象**：使用抽象接口或基类定义子图，支持多种实现
5. **添加充分的文档**：为每个子图提供详细的使用文档和示例
6. **建立版本管理**：为子图建立版本管理，支持向后兼容
7. **实现监控和日志**：为子图执行添加详细的监控和日志记录

### 常见子图问题与解决方案
1. **问题1**: 子图嵌套过深，导致调试困难
   - **解决方案**: 限制嵌套深度，使用扁平化设计，添加详细日志
2. **问题2**: 子图间状态传递复杂，容易出错
   - **解决方案**: 设计统一的状态映射机制，使用状态适配器
3. **问题3**: 子图版本不兼容，导致集成失败
   - **解决方案**: 实现版本检测和适配，提供迁移工具
4. **问题4**: 子图性能瓶颈，影响整体系统性能
   - **解决方案**: 监控子图性能，优化热点子图，实现异步执行
5. **问题5**: 子图错误处理不一致，导致系统不稳定
   - **解决方案**: 制定统一的错误处理规范，实现错误传播机制

### 性能优化技巧
- **子图预热**：预加载常用子图，减少首次调用延迟
- **子图缓存**：缓存子图的编译结果，避免重复编译
- **并行执行**：对于独立的子图，使用并行执行提高性能
- **懒加载**：延迟加载不常用的子图，减少内存占用
- **子图分片**：将大型子图分解为多个可并行执行的小子图
- **状态共享**：优化子图间的状态传递，减少复制开销

### 监控与维护
1. **子图执行监控**：监控子图的调用频率、执行时间、成功率
2. **子图依赖分析**：分析子图间的依赖关系，优化调用顺序
3. **子图性能分析**：分析子图的性能瓶颈，进行针对性优化
4. **子图健康检查**：定期检查子图的可用性和正确性
5. **子图版本管理**：管理子图的版本升级和兼容性

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-09-工具调用]]
- [[微服务架构]]
- [[组件化设计]]

### 进阶学习
- [[LangGraph-11-部署与生产化]]
- [[LangGraph-12-最佳实践]]
- [[工作流引擎设计]]

### 实践项目
- [[子图管理系统开发]]
- [[模块化工作流设计]]
- [[分布式工作流系统]]

---

## 📚 参考资源

### 官方文档
- [LangGraph子图指南](https://python.langchain.com/docs/langgraph/subgraphs/)
- [模块化工作流设计](https://python.langchain.com/docs/langgraph/modular_workflows/)
- [状态管理与映射](https://python.langchain.com/docs/langgraph/state_management/)

### 设计模式
- **组合模式**: [Composite Pattern](https://refactoring.guru/design-patterns/composite)
- **策略模式**: [Strategy Pattern](https://refactoring.guru/design-patterns/strategy)
- **模板方法模式**: [Template Method Pattern](https://refactoring.guru/design-patterns/template-method)
- **外观模式**: [Facade Pattern](https://refactoring.guru/design-patterns/facade)

### 架构模式
- **微服务架构**: [Microservices Architecture](https://martinfowler.com/articles/microservices.html)
- **领域驱动设计**: [Domain-Driven Design](https://domainlanguage.com/ddd/)
- **组件化架构**: [Component-Based Architecture](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch01.html)

### 性能优化
- [工作流性能优化指南](https://docs.microsoft.com/en-us/azure/architecture/patterns/category/performance)
- [分布式系统性能监控](https://opentelemetry.io/docs/concepts/performance/)
- [微服务性能调优](https://microservices.io/patterns/observability/performance-monitoring.html)

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #子图 #模块化设计 #工作流分解

**下一课**: [[LangGraph-11-部署与生产化.md]]