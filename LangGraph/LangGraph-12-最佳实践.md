---
tags:
  - LangGraph
  - 实战应用
  - 最佳实践
  - 高级
---

# LangGraph-12: 最佳实践

## 📖 课程概述

本课程全面总结LangGraph开发和使用的最佳实践，涵盖架构设计、代码编写、性能优化、错误处理、测试策略、团队协作等多个方面。最佳实践是经过实践证明的有效方法和经验总结，遵循这些实践可以提高代码质量、系统性能和开发效率，避免常见问题和陷阱，确保LangGraph应用的稳定、高效和可维护。

---

## 🔍 核心概念

### 是什么（详细概念）

最佳实践是在特定领域或技术中，经过实践证明最有效、最可靠、最安全的方法和经验总结。对于LangGraph来说，最佳实践包括架构设计原则、代码编写规范、性能优化技巧、错误处理策略、测试方法、部署运维指南等，帮助开发者构建高质量、高性能、可维护的工作流应用。

**核心最佳实践概念**：

#### 1. 架构设计最佳实践
- **模块化设计**：将复杂工作流分解为可复用的模块
- **关注点分离**：分离业务逻辑、控制逻辑和基础设施
- **松耦合设计**：减少组件间的依赖，提高可维护性
- **可扩展性设计**：支持系统随着需求增长而扩展
- **容错性设计**：系统能够处理错误和异常情况
- **可观测性设计**：系统易于监控、调试和诊断

#### 2. 代码编写最佳实践
- **命名规范**：使用有意义、一致的命名约定
- **代码结构**：保持代码结构清晰、逻辑分明
- **注释文档**：为关键代码添加适当的注释和文档
- **代码复用**：避免重复代码，提取公共逻辑
- **错误处理**：统一、全面的错误处理机制
- **类型安全**：使用类型注解提高代码可靠性

#### 3. 性能优化最佳实践
- **缓存策略**：合理使用缓存减少重复计算
- **异步处理**：对IO密集型操作使用异步处理
- **资源管理**：合理管理内存、连接等资源
- **算法优化**：选择高效的算法和数据结构
- **并发控制**：合理控制并发数量，避免资源竞争
- **懒加载**：延迟初始化不必要的资源

#### 4. 错误处理最佳实践
- **防御性编程**：假设可能出错的地方都会出错
- **错误分类**：区分不同级别的错误，采取不同处理策略
- **错误恢复**：设计系统能够从错误中恢复
- **错误日志**：记录详细的错误信息，便于排查
- **用户友好**：向用户提供清晰、有用的错误信息
- **监控告警**：对关键错误设置监控告警

#### 5. 测试最佳实践
- **测试金字塔**：平衡单元测试、集成测试和端到端测试
- **测试驱动开发**：先写测试，再写实现代码
- **测试覆盖率**：保持合理的测试覆盖率
- **测试隔离**：测试之间相互独立，不依赖执行顺序
- **模拟与桩**：合理使用模拟对象和桩对象
- **性能测试**：进行负载测试和压力测试

#### 6. 团队协作最佳实践
- **代码规范**：制定并遵守团队代码规范
- **代码审查**：进行严格的代码审查
- **文档维护**：保持文档的及时更新
- **知识共享**：定期进行技术分享和知识传递
- **工具统一**：使用统一的开发工具和流程
- **持续改进**：定期回顾和改进开发实践

**最佳实践的价值**：
1. **提高代码质量**：减少bug，提高代码可读性和可维护性
2. **提高开发效率**：减少重复工作，加速开发过程
3. **提高系统性能**：优化资源使用，提高系统响应速度
4. **降低维护成本**：代码易于理解和修改，降低长期维护成本
5. **提高系统可靠性**：减少系统故障，提高可用性
6. **促进团队协作**：统一的标准和规范，促进团队协作
7. **降低风险**：避免常见问题和陷阱，降低项目风险

**最佳实践实施层次**：
```
战略层 → 架构层 → 设计层 → 代码层 → 运维层
  ↓        ↓        ↓        ↓        ↓
原则方针  架构模式  设计模式  编码规范  运维流程
```

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**适用场景**：
1. **新项目启动**：在新项目开始时建立最佳实践基础
2. **项目重构**：在重构项目时引入最佳实践
3. **团队培训**：用于培训和指导团队成员
4. **代码审查**：作为代码审查的标准和依据
5. **性能优化**：在性能优化时参考最佳实践
6. **故障排查**：在排查问题时参考最佳实践
7. **技术选型**：在选择技术方案时参考最佳实践

**最佳实践的优势**：
- ✅ **提高质量**：显著提高代码和系统质量
- ✅ **提高效率**：减少重复工作和错误
- ✅ **降低风险**：避免常见问题和陷阱
- ✅ **促进协作**：统一标准，促进团队协作
- ✅ **知识传承**：沉淀经验，便于知识传承
- ✅ **持续改进**：建立持续改进的基础
- ✅ **行业认可**：获得行业和社区的认可

**最佳实践的劣势**：
- ❌ **学习成本**：需要时间和精力学习和掌握
- ❌ **实施阻力**：可能遇到习惯性阻力和抵触
- ❌ **过度工程**：可能过度设计，增加不必要复杂度
- ❌ **灵活性降低**：过于严格可能降低灵活性
- ❌ **维护负担**：需要持续维护和更新
- ❌ **适用性问题**：某些实践可能不适用于特定场景
- ❌ **创新抑制**：过于依赖惯例可能抑制创新

**实践选择矩阵**：
```
项目阶段       推荐实践                   优先级
-----------   ---------------------     ----------
启动阶段       架构设计、代码规范         高
开发阶段       编码实践、测试策略         高
测试阶段       测试方法、性能测试         中
部署阶段       部署策略、监控告警         高
运维阶段       运维流程、故障处理         中
优化阶段       性能优化、代码重构         高
```

**最佳实践原则**：
1. **实用性原则**：实践应具有实际应用价值
2. **适度原则**：根据实际情况适度应用实践
3. **持续改进原则**：实践应不断改进和优化
4. **团队共识原则**：实践应获得团队共识
5. **可度量原则**：实践效果应可度量和评估
6. **灵活调整原则**：根据情况灵活调整实践
7. **平衡原则**：在不同目标间找到平衡点

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 1. 架构设计最佳实践
```python
"""
LangGraph架构设计最佳实践示例
"""

from typing import TypedDict, Dict, Any, List, Optional, Callable
from langgraph.graph import StateGraph, END
from abc import ABC, abstractmethod
import logging
from datetime import datetime
import json

# 设置日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# 1. 使用抽象基类定义接口
class WorkflowComponent(ABC):
    """工作流组件抽象基类"""
    
    @abstractmethod
    def execute(self, state: Dict[str, Any]) -> Dict[str, Any]:
        """执行组件逻辑"""
        pass
    
    @abstractmethod
    def validate(self, state: Dict[str, Any]) -> bool:
        """验证输入状态"""
        pass
    
    @abstractmethod
    def get_name(self) -> str:
        """获取组件名称"""
        pass

# 2. 具体的组件实现
class DataValidationComponent(WorkflowComponent):
    """数据验证组件"""
    
    def __init__(self, validation_rules: Dict[str, Callable]):
        self.validation_rules = validation_rules
        self.name = "DataValidationComponent"
    
    def get_name(self) -> str:
        return self.name
    
    def validate(self, state: Dict[str, Any]) -> bool:
        """验证输入状态"""
        required_fields = ['input_data', 'user_id']
        for field in required_fields:
            if field not in state:
                logger.error(f"缺少必需字段: {field}")
                return False
        return True
    
    def execute(self, state: Dict[str, Any]) -> Dict[str, Any]:
        """执行数据验证"""
        if not self.validate(state):
            return {'validation_result': False, 'errors': ['输入验证失败']}
        
        input_data = state['input_data']
        errors = []
        
        # 应用验证规则
        for field, rule in self.validation_rules.items():
            if field in input_data:
                try:
                    if not rule(input_data[field]):
                        errors.append(f"字段 {field} 验证失败")
                except Exception as e:
                    errors.append(f"字段 {field} 验证异常: {str(e)}")
        
        result = {
            'validation_result': len(errors) == 0,
            'errors': errors,
            'validated_at': datetime.now().isoformat()
        }
        
        logger.info(f"数据验证完成: {result['validation_result']}")
        return result

class DataProcessingComponent(WorkflowComponent):
    """数据处理组件"""
    
    def __init__(self, processing_function: Callable):
        self.processing_function = processing_function
        self.name = "DataProcessingComponent"
    
    def get_name(self) -> str:
        return self.name
    
    def validate(self, state: Dict[str, Any]) -> bool:
        return 'input_data' in state
    
    def execute(self, state: Dict[str, Any]) -> Dict[str, Any]:
        """执行数据处理"""
        input_data = state['input_data']
        
        try:
            # 使用配置的处理函数
            processed_data = self.processing_function(input_data)
            
            result = {
                'processed_data': processed_data,
                'processing_time': datetime.now().isoformat(),
                'success': True
            }
            
            logger.info(f"数据处理完成")
            return result
            
        except Exception as e:
            logger.error(f"数据处理失败: {str(e)}")
            return {
                'success': False,
                'error': str(e),
                'processing_time': datetime.now().isoformat()
            }

# 3. 工作流构建器（工厂模式）
class WorkflowBuilder:
    """工作流构建器"""
    
    def __init__(self, workflow_name: str):
        self.workflow_name = workflow_name
        self.components = []
        self.state_type = None
    
    def define_state_type(self, state_fields: Dict[str, type]):
        """定义状态类型"""
        # 动态创建TypedDict
        self.state_type = TypedDict(f'{self.workflow_name}State', state_fields)
        return self
    
    def add_component(self, component: WorkflowComponent):
        """添加组件"""
        self.components.append(component)
        return self
    
    def build(self) -> StateGraph:
        """构建工作流图"""
        if not self.state_type:
            raise ValueError("未定义状态类型")
        
        # 创建图
        graph = StateGraph(self.state_type)
        
        # 添加组件节点
        for component in self.components:
            # 包装组件执行逻辑
            def create_node_func(comp=component):
                def node_func(state: self.state_type):
                    logger.info(f"执行组件: {comp.get_name()}")
                    
                    # 执行组件
                    result = comp.execute(state)
                    
                    # 合并结果到状态
                    new_state = state.copy()
                    new_state.update(result)
                    
                    return new_state
                
                return node_func
            
            graph.add_node(component.get_name(), create_node_func())
        
        # 设置边（线性流程）
        if self.components:
            graph.set_entry_point(self.components[0].get_name())
            
            # 连接所有组件
            for i in range(len(self.components) - 1):
                current = self.components[i].get_name()
                next_node = self.components[i + 1].get_name()
                graph.add_edge(current, next_node)
            
            # 最后连接到END
            graph.add_edge(self.components[-1].get_name(), END)
        
        return graph.compile()

# 使用示例
print("=== 架构设计最佳实践示例 ===")

# 定义验证规则
validation_rules = {
    'amount': lambda x: isinstance(x, (int, float)) and x > 0,
    'currency': lambda x: x in ['USD', 'EUR', 'CNY'],
    'description': lambda x: isinstance(x, str) and len(x) <= 200
}

# 定义处理函数
def process_payment(data):
    """处理支付数据"""
    # 模拟处理逻辑
    processed = data.copy()
    processed['processed_at'] = datetime.now().isoformat()
    processed['status'] = 'processed'
    
    # 模拟业务逻辑
    if data.get('amount', 0) > 10000:
        processed['requires_approval'] = True
    else:
        processed['requires_approval'] = False
    
    return processed

# 创建组件
validation_component = DataValidationComponent(validation_rules)
processing_component = DataProcessingComponent(process_payment)

# 构建工作流
builder = WorkflowBuilder("PaymentProcessingWorkflow")

payment_workflow = (
    builder.define_state_type({
        'input_data': Dict[str, Any],
        'user_id': str,
        'validation_result': Optional[bool],
        'errors': List[str],
        'processed_data': Optional[Dict[str, Any]],
        'success': Optional[bool],
        'error': Optional[str]
    })
    .add_component(validation_component)
    .add_component(processing_component)
    .build()
)

# 测试工作流
test_cases = [
    {
        'input_data': {'amount': 100.50, 'currency': 'USD', 'description': 'Test payment'},
        'user_id': 'user123'
    },
    {
        'input_data': {'amount': -50, 'currency': 'EUR', 'description': 'Invalid amount'},
        'user_id': 'user456'
    },
    {
        'input_data': {'amount': 15000, 'currency': 'CNY', 'description': 'Large payment'},
        'user_id': 'user789'
    }
]

for i, test_case in enumerate(test_cases, 1):
    print(f"\n测试用例 {i}:")
    print(f"输入: {test_case}")
    
    try:
        result = payment_workflow.invoke(test_case)
        print(f"结果: {json.dumps(result, indent=2, ensure_ascii=False)}")
    except Exception as e:
        print(f"执行失败: {str(e)}")
```

#### 2. 代码编写最佳实践
```python
"""
LangGraph代码编写最佳实践示例
"""

from typing import TypedDict, Dict, Any, List, Optional, Union, Callable
from langgraph.graph import StateGraph, END
import logging
from datetime import datetime
from dataclasses import dataclass, asdict
from enum import Enum
import time

# 1. 使用枚举定义状态和错误码
class WorkflowStatus(Enum):
    """工作流状态枚举"""
    PENDING = "pending"
    PROCESSING = "processing" 
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

class ErrorCode(Enum):
    """错误码枚举"""
    VALIDATION_ERROR = "validation_error"
    PROCESSING_ERROR = "processing_error"
    NETWORK_ERROR = "network_error"
    TIMEOUT_ERROR = "timeout_error"
    RESOURCE_ERROR = "resource_error"

# 2. 使用数据类定义数据结构
@dataclass
class WorkflowResult:
    """工作流结果数据类"""
    workflow_id: str
    status: WorkflowStatus
    execution_time: float
    result_data: Optional[Dict[str, Any]] = None
    error_code: Optional[ErrorCode] = None
    error_message: Optional[str] = None
    created_at: str = None
    
    def __post_init__(self):
        if self.created_at is None:
            self.created_at = datetime.now().isoformat()
    
    def to_dict(self):
        return asdict(self)
    
    def is_success(self):
        return self.status == WorkflowStatus.COMPLETED
    
    def get_error_info(self):
        if self.error_code:
            return f"{self.error_code.value}: {self.error_message}"
        return None

@dataclass
class PerformanceMetrics:
    """性能指标数据类"""
    node_name: str
    execution_count: int = 0
    total_time: float = 0.0
    avg_time: float = 0.0
    error_count: int = 0
    success_rate: float = 0.0
    
    def update(self, execution_time: float, success: bool = True):
        """更新指标"""
        self.execution_count += 1
        self.total_time += execution_time
        self.avg_time = self.total_time / self.execution_count
        
        if not success:
            self.error_count += 1
        
        self.success_rate = ((self.execution_count - self.error_count) / 
                            self.execution_count * 100 if self.execution_count > 0 else 0)

# 3. 装饰器模式：添加监控和日志
def monitor_execution(func):
    """执行监控装饰器"""
    def wrapper(state: Dict[str, Any], *args, **kwargs):
        node_name = func.__name__
        start_time = time.time()
        
        try:
            # 记录开始日志
            logging.info(f"[{node_name}] 开始执行")
            
            # 执行原始函数
            result = func(state, *args, **kwargs)
            
            # 计算执行时间
            execution_time = time.time() - start_time
            
            # 记录成功日志
            logging.info(f"[{node_name}] 执行成功，耗时: {execution_time:.3f}秒")
            
            # 添加执行信息到结果
            if isinstance(result, dict):
                result['_execution_info'] = {
                    'node': node_name,
                    'execution_time': execution_time,
                    'timestamp': datetime.now().isoformat()
                }
            
            return result
            
        except Exception as e:
            # 计算执行时间
            execution_time = time.time() - start_time
            
            # 记录错误日志
            logging.error(f"[{node_name}] 执行失败，耗时: {execution_time:.3f}秒，错误: {str(e)}")
            
            # 重新抛出异常
            raise
    
    return wrapper

def retry_on_failure(max_retries: int = 3, delay: float = 1.0):
    """失败重试装饰器"""
    def decorator(func):
        def wrapper(state: Dict[str, Any], *args, **kwargs):
            last_exception = None
            
            for attempt in range(max_retries):
                try:
                    if attempt > 0:
                        logging.warning(f"重试 {func.__name__}，第 {attempt + 1} 次尝试")
                        time.sleep(delay * (2 ** (attempt - 1)))  # 指数退避
                    
                    return func(state, *args, **kwargs)
                    
                except Exception as e:
                    last_exception = e
                    logging.warning(f"{func.__name__} 第 {attempt + 1} 次尝试失败: {str(e)}")
                    continue
            
            # 所有重试都失败
            logging.error(f"{func.__name__} 所有 {max_retries} 次尝试都失败")
            raise last_exception
        
        return wrapper
    
    return decorator

# 4. 上下文管理器：资源管理
class TimerContext:
    """计时上下文管理器"""
    
    def __init__(self, name: str):
        self.name = name
        self.start_time = None
        self.elapsed = None
    
    def __enter__(self):
        self.start_time = time.time()
        logging.info(f"[{self.name}] 开始")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.time() - self.start_time
        
        if exc_type is None:
            logging.info(f"[{self.name}] 完成，耗时: {self.elapsed:.3f}秒")
        else:
            logging.error(f"[{self.name}] 失败，耗时: {self.elapsed:.3f}秒，错误: {exc_val}")
        
        # 不捕获异常
        return False
    
    def get_elapsed(self):
        return self.elapsed

# 5. 节点函数示例（应用最佳实践）
class BestPracticeNodeFunctions:
    """最佳实践节点函数示例"""
    
    @staticmethod
    @monitor_execution
    def validate_input(state: Dict[str, Any]) -> Dict[str, Any]:
        """验证输入节点（应用监控装饰器）"""
        required_fields = ['data', 'user_id', 'request_id']
        
        missing_fields = []
        for field in required_fields:
            if field not in state:
                missing_fields.append(field)
        
        if missing_fields:
            return {
                'validation_result': False,
                'validation_errors': [f"缺少必需字段: {field}" for field in missing_fields],
                'workflow_status': WorkflowStatus.FAILED.value
            }
        
        # 验证数据内容
        data = state.get('data', {})
        errors = []
        
        if 'amount' in data and data['amount'] <= 0:
            errors.append("金额必须大于0")
        
        if 'currency' not in data:
            errors.append("缺少货币类型")
        
        if 'description' in data and len(data['description']) > 500:
            errors.append("描述不能超过500字符")
        
        validation_result = {
            'validation_result': len(errors) == 0,
            'validation_errors': errors,
            'workflow_status': (WorkflowStatus.COMPLETED.value if len(errors) == 0 
                              else WorkflowStatus.FAILED.value)
        }
        
        return validation_result
    
    @staticmethod
    @monitor_execution
    @retry_on_failure(max_retries=3, delay=1.0)
    def process_data(state: Dict[str, Any]) -> Dict[str, Any]:
        """处理数据节点（应用监控和重试装饰器）"""
        # 模拟外部API调用（可能失败）
        import random
        
        data = state.get('data', {})
        
        # 模拟20%的失败率
        if random.random() < 0.2:
            raise Exception("模拟的外部API调用失败")
        
        # 处理逻辑
        processed_data = data.copy()
        processed_data['processed_at'] = datetime.now().isoformat()
        processed_data['processing_id'] = f"proc-{int(time.time())}"
        
        # 模拟业务处理
        if 'amount' in processed_data:
            processed_data['tax'] = processed_data['amount'] * 0.1
            processed_data['total'] = processed_data['amount'] + processed_data['tax']
        
        return {
            'processed_data': processed_data,
            'processing_success': True,
            'workflow_status': WorkflowStatus.PROCESSING.value
        }
    
    @staticmethod
    @monitor_execution
    def save_result(state: Dict[str, Any]) -> Dict[str, Any]:
        """保存结果节点"""
        # 模拟保存到数据库
        with TimerContext("save_to_database") as timer:
            # 模拟数据库操作
            time.sleep(0.1)
            
            result_id = f"result-{int(time.time())}"
            
            result = {
                'result_id': result_id,
                'data': state.get('processed_data', {}),
                'status': 'saved',
                'saved_at': datetime.now().isoformat()
            }
        
        logging.info(f"保存完成，耗时: {timer.get_elapsed():.3f}秒")
        
        return {
            'saved_result': result,
            'workflow_status': WorkflowStatus.COMPLETED.value
        }

# 6. 构建应用最佳实践的工作流
def create_best_practice_workflow() -> StateGraph:
    """创建应用最佳实践的工作流"""
    # 定义状态类型
    WorkflowState = TypedDict('WorkflowState', {
        'data': Dict[str, Any],
        'user_id': str,
        'request_id': str,
        'validation_result': Optional[bool],
        'validation_errors': List[str],
        'processed_data': Optional[Dict[str, Any]],
        'processing_success': Optional[bool],
        'saved_result': Optional[Dict[str, Any]],
        'workflow_status': str,
        '_execution_info': Optional[Dict[str, Any]]
    })
    
    # 创建图
    workflow = StateGraph(WorkflowState)
    
    # 添加节点
    workflow.add_node("validate", BestPracticeNodeFunctions.validate_input)
    workflow.add_node("process", BestPracticeNodeFunctions.process_data)
    workflow.add_node("save", BestPracticeNodeFunctions.save_result)
    
    # 设置入口点
    workflow.set_entry_point("validate")
    
    # 添加条件边
    def after_validation(state: WorkflowState):
        """验证后路由"""
        if state.get('validation_result', False):
            return "process"
        else:
            return END
    
    workflow.add_conditional_edges(
        "validate",
        after_validation,
        {
            "process": "process",
            END: END
        }
    )
    
    # 添加边
    workflow.add_edge("process", "save")
    workflow.add_edge("save", END)
    
    # 编译工作流
    return workflow.compile()

# 演示代码
print("=== 代码编写最佳实践示例 ===")

# 创建并测试工作流
best_practice_workflow = create_best_practice_workflow()

# 测试用例
test_cases = [
    {
        'data': {'amount': 100.0, 'currency': 'USD', 'description': 'Payment'},
        'user_id': 'user123',
        'request_id': 'req-001'
    },
    {
        'data': {'amount': -50.0, 'currency': 'EUR'},
        'user_id': 'user456',
        'request_id': 'req-002'
    },
    {
        'user_id': 'user789',  # 缺少data和request_id
    }
]

for i, test_input in enumerate(test_cases, 1):
    print(f"\n测试用例 {i}:")
    print(f"输入: {test_input}")
    
    try:
        result = best_practice_workflow.invoke(test_input)
        
        # 创建WorkflowResult对象
        workflow_result = WorkflowResult(
            workflow_id=test_input.get('request_id', f'test-{i}'),
            status=WorkflowStatus(result.get('workflow_status', 'failed')),
            execution_time=0.0,  # 实际中会计算
            result_data=result.get('saved_result'),
            error_code=None if result.get('validation_result', True) else ErrorCode.VALIDATION_ERROR,
            error_message='; '.join(result.get('validation_errors', []))
        )
        
        print(f"工作流结果: {workflow_result}")
        print(f"是否成功: {workflow_result.is_success()}")
        
        if workflow_result.error_code:
            print(f"错误信息: {workflow_result.get_error_info()}")
        
    except Exception as e:
        print(f"执行异常: {str(e)}")

# 演示性能指标收集
print("\n=== 性能指标收集演示 ===")

metrics = PerformanceMetrics(node_name="test_node")

# 模拟多次执行
for i in range(10):
    import random
    execution_time = random.uniform(0.05, 0.2)
    success = random.random() > 0.1  # 90%成功率
    
    metrics.update(execution_time, success)
    
    print(f"执行 {i+1}: 时间={execution_time:.3f}s, 成功={success}")

print(f"\n性能指标汇总:")
print(f"  执行次数: {metrics.execution_count}")
print(f"  平均时间: {metrics.avg_time:.3f}s")
print(f"  错误次数: {metrics.error_count}")
print(f"  成功率: {metrics.success_rate:.1f}%")
```

#### 3. 性能优化最佳实践
```python
"""
LangGraph性能优化最佳实践示例
"""

from typing import TypedDict, Dict, Any, List, Optional
from langgraph.graph import StateGraph, END
import asyncio
import time
from datetime import datetime
import functools
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import threading
import multiprocessing
import logging

# 设置日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# 1. 缓存装饰器
def cache_result(ttl_seconds: int = 300):
    """结果缓存装饰器"""
    cache = {}
    cache_lock = threading.Lock()
    
    def decorator(func):
        @functools.wraps(func)
        def wrapper(state: Dict[str, Any], *args, **kwargs):
            # 生成缓存键
            cache_key = json.dumps({
                'func': func.__name__,
                'state': state,
                'args': args,
                'kwargs': kwargs
            }, sort_keys=True)
            
            with cache_lock:
                # 检查缓存
                if cache_key in cache:
                    cached_data, cached_time = cache[cache_key]
                    
                    # 检查是否过期
                    if time.time() - cached_time < ttl_seconds:
                        logger.info(f"缓存命中: {func.__name__}")
                        return cached_data
            
            # 执行函数
            result = func(state, *args, **kwargs)
            
            with cache_lock:
                # 更新缓存
                cache[cache_key] = (result, time.time())
                
                # 清理过期缓存（简单实现）
                if len(cache) > 1000:  # 限制缓存大小
                    oldest_key = min(cache.keys(), key=lambda k: cache[k][1])
                    del cache[oldest_key]
            
            return result
        
        return wrapper
    
    return decorator

# 2. 异步执行装饰器
def async_execution(func):
    """异步执行装饰器"""
    @functools.wraps(func)
    async def wrapper(state: Dict[str, Any], *args, **kwargs):
        # 在线程池中执行
        loop = asyncio.get_event_loop()
        
        # 将同步函数转换为异步
        def sync_func():
            return func(state, *args, **kwargs)
        
        return await loop.run_in_executor(None, sync_func)
    
    return wrapper

# 3. 批量处理装饰器
def batch_processing(batch_size: int = 10, max_wait: float = 0.5):
    """批量处理装饰器"""
    batch_lock = threading.Lock()
    batch_buffer = []
    last_process_time = time.time()
    
    def decorator(func):
        @functools.wraps(func)
        def wrapper(state: Dict[str, Any], *args, **kwargs):
            nonlocal last_process_time
            
            with batch_lock:
                # 添加到批次
                batch_buffer.append((state, args, kwargs))
                
                current_time = time.time()
                time_since_last = current_time - last_process_time
                
                # 检查是否需要处理批次
                if (len(batch_buffer) >= batch_size or 
                    (len(batch_buffer) > 0 and time_since_last >= max_wait)):
                    
                    # 处理批次
                    batch_to_process = batch_buffer.copy()
                    batch_buffer.clear()
                    last_process_time = current_time
                    
                    # 释放锁后处理批次
                    with ThreadPoolExecutor(max_workers=min(len(batch_to_process), 4)) as executor:
                        futures = []
                        
                        for item_state, item_args, item_kwargs in batch_to_process:
                            future = executor.submit(func, item_state, *item_args, **item_kwargs)
                            futures.append(future)
                        
                        # 等待所有完成
                        results = [future.result() for future in futures]
                    
                    # 返回当前项的结果（批次中的第一个）
                    return results[0]
                else:
                    # 等待批次处理
                    # 实际中可能需要更复杂的逻辑
                    pass
        
        return wrapper
    
    return decorator

# 4. 性能优化节点函数示例
class OptimizedNodeFunctions:
    """性能优化节点函数示例"""
    
    # 缓存昂贵计算
    @staticmethod
    @cache_result(ttl_seconds=600)  # 缓存10分钟
    def expensive_computation(state: Dict[str, Any]) -> Dict[str, Any]:
        """昂贵的计算节点（使用缓存）"""
        logger.info("执行昂贵计算...")
        
        # 模拟昂贵计算
        data = state.get('data', {})
        
        # 模拟复杂计算
        import math
        time.sleep(0.5)  # 模拟计算时间
        
        # 模拟计算结果
        if 'values' in data:
            values = data['values']
            result = {
                'sum': sum(values),
                'avg': sum(values) / len(values) if values else 0,
                'min': min(values) if values else None,
                'max': max(values) if values else None,
                'std': math.sqrt(sum((x - sum(values)/len(values))**2 for x in values) / len(values)) if values else 0
            }
        else:
            result = {'computation_result': 'no_data'}
        
        result['computed_at'] = datetime.now().isoformat()
        return {'computation_result': result}
    
    # 异步IO操作
    @staticmethod
    @async_execution
    def fetch_external_data(state: Dict[str, Any]) -> Dict[str, Any]:
        """获取外部数据节点（异步执行）"""
        logger.info("获取外部数据...")
        
        # 模拟网络请求
        time.sleep(0.3)
        
        data = state.get('data', {})
        query = data.get('query', 'default')
        
        # 模拟返回数据
        return {
            'external_data': {
                'query': query,
                'results': [f'result_{i}' for i in range(5)],
                'fetched_at': datetime.now().isoformat()
            }
        }
    
    # 批量数据库操作
    @staticmethod
    @batch_processing(batch_size=5, max_wait=0.3)
    def save_to_database(state: Dict[str, Any]) -> Dict[str, Any]:
        """保存到数据库节点（批量处理）"""
        data = state.get('data', {})
        record_id = data.get('id', f'rec-{int(time.time())}')
        
        # 模拟数据库保存
        time.sleep(0.1)
        
        return {
            'database_result': {
                'id': record_id,
                'saved': True,
                'timestamp': datetime.now().isoformat()
            }
        }
    
    # 并行处理
    @staticmethod
    def parallel_processing(state: Dict[str, Any]) -> Dict[str, Any]:
        """并行处理节点"""
        logger.info("开始并行处理...")
        
        data = state.get('data', {})
        items = data.get('items', [])
        
        if not items:
            return {'parallel_results': []}
        
        # 使用线程池并行处理
        start_time = time.time()
        
        with ThreadPoolExecutor(max_workers=min(len(items), 4)) as executor:
            # 定义处理函数
            def process_item(item):
                # 模拟处理
                time.sleep(0.1)
                return {
                    'item': item,
                    'processed': True,
                    'result': f'processed_{item}'
                }
            
            # 提交所有任务
            futures = [executor.submit(process_item, item) for item in items]
            
            # 收集结果
            results = [future.result() for future in futures]
        
        processing_time = time.time() - start_time
        
        logger.info(f"并行处理完成，处理 {len(items)} 个项目，耗时: {processing_time:.3f}秒")
        
        return {
            'parallel_results': results,
            'processing_time': processing_time,
            'items_count': len(items)
        }
    
    # 懒加载模式
    @staticmethod
    def lazy_initialization(state: Dict[str, Any]) -> Dict[str, Any]:
        """懒加载初始化节点"""
        # 检查是否已初始化
        if 'initialized' not in state:
            logger.info("执行懒加载初始化...")
            
            # 模拟昂贵初始化
            time.sleep(0.2)
            
            # 初始化资源
            initialized_data = {
                'config_loaded': True,
                'connections_established': 3,
                'cache_warmed': False,
                'initialized_at': datetime.now().isoformat()
            }
            
            return {'initialized': initialized_data}
        else:
            logger.info("已初始化，跳过")
            return {}  # 无变化

# 5. 创建优化工作流
async def create_optimized_workflow() -> StateGraph:
    """创建优化的工作流"""
    # 定义状态类型
    OptimizedState = TypedDict('OptimizedState', {
        'data': Dict[str, Any],
        'computation_result': Optional[Dict[str, Any]],
        'external_data': Optional[Dict[str, Any]],
        'database_result': Optional[Dict[str, Any]],
        'parallel_results': Optional[List[Dict[str, Any]]],
        'initialized': Optional[Dict[str, Any]],
        'processing_info': Dict[str, Any]
    })
    
    # 创建图
    workflow = StateGraph(OptimizedState)
    
    # 添加节点
    workflow.add_node("initialize", OptimizedNodeFunctions.lazy_initialization)
    workflow.add_node("compute", OptimizedNodeFunctions.expensive_computation)
    workflow.add_node("fetch_data", OptimizedNodeFunctions.fetch_external_data)
    workflow.add_node("parallel_process", OptimizedNodeFunctions.parallel_processing)
    workflow.add_node("save_db", OptimizedNodeFunctions.save_to_database)
    
    # 设置入口点
    workflow.set_entry_point("initialize")
    
    # 添加边（并行分支）
    workflow.add_edge("initialize", "compute")
    workflow.add_edge("initialize", "fetch_data")
    workflow.add_edge("initialize", "parallel_process")
    
    # 条件边：等待所有并行分支完成
    def after_parallel_branches(state: OptimizedState):
        """并行分支后路由"""
        # 检查所有并行节点是否完成
        required_results = ['computation_result', 'external_data', 'parallel_results']
        
        completed = all(key in state and state[key] is not None for key in required_results)
        
        if completed:
            return "save_db"
        else:
            # 返回当前缺失的结果
            missing = [key for key in required_results if key not in state or state[key] is None]
            logger.info(f"等待结果: {missing}")
            return None  # 继续等待
    
    # 添加条件边（简化：实际中可能需要更复杂的逻辑）
    workflow.add_edge("compute", "save_db")
    workflow.add_edge("fetch_data", "save_db") 
    workflow.add_edge("parallel_process", "save_db")
    
    # 编译工作流
    compiled_workflow = workflow.compile()
    
    # 包装为异步执行
    async def async_invoke(initial_state):
        """异步执行工作流"""
        loop = asyncio.get_event_loop()
        return await loop.run_in_executor(None, compiled_workflow.invoke, initial_state)
    
    return async_invoke

# 演示性能优化
print("=== 性能优化最佳实践示例 ===")

# 测试数据
test_data = {
    'data': {
        'values': list(range(100)),  # 用于昂贵计算
        'query': 'performance_test',  # 用于外部数据
        'id': 'test-001',  # 用于数据库保存
        'items': [f'item_{i}' for i in range(8)]  # 用于并行处理
    }
}

# 测试缓存效果
print("\n1. 缓存优化测试:")
node_func = OptimizedNodeFunctions.expensive_computation

# 第一次执行（缓存未命中）
print("第一次执行（缓存未命中）:")
start = time.time()
result1 = node_func({'data': test_data['data']})
time1 = time.time() - start
print(f"  结果: {result1.get('computation_result', {}).get('sum', 'N/A')}")
print(f"  耗时: {time1:.3f}秒")

# 第二次执行（缓存命中）
print("\n第二次执行（缓存命中）:")
start = time.time()
result2 = node_func({'data': test_data['data']})
time2 = time.time() - start
print(f"  结果: {result2.get('computation_result', {}).get('sum', 'N/A')}")
print(f"  耗时: {time2:.3f}秒")
print(f"  缓存加速: {time1/time2:.1f}x")

# 测试并行处理
print("\n2. 并行处理测试:")
print("开始并行处理...")
start = time.time()
parallel_result = OptimizedNodeFunctions.parallel_processing({'data': test_data['data']})
parallel_time = time.time() - start

print(f"  处理项目数: {parallel_result.get('items_count', 0)}")
print(f"  总耗时: {parallel_time:.3f}秒")

# 计算理论加速比
sequential_time = 0.1 * len(test_data['data']['items'])  # 每个项目0.1秒
if sequential_time > 0:
    speedup = sequential_time / parallel_time
    print(f"  加速比: {speedup:.2f}x")

# 测试异步执行
print("\n3. 异步执行测试:")

async def test_async_execution():
    # 创建异步工作流
    async_workflow = await create_optimized_workflow()
    
    # 异步执行
    print("开始异步执行工作流...")
    start = time.time()
    
    results = await asyncio.gather(
        async_workflow({'data': test_data['data']}),
        async_workflow({'data': {'query': 'test2'}}),
        async_workflow({'data': {'query': 'test3'}}),
        return_exceptions=True
    )
    
    total_time = time.time() - start
    
    print(f"  并发执行3个工作流，总耗时: {total_time:.3f}秒")
    
    # 统计结果
    success_count = sum(1 for r in results if not isinstance(r, Exception))
    print(f"  成功: {success_count}, 失败: {len(results) - success_count}")
    
    return results

# 运行异步测试
asyncio.run(test_async_execution())

# 性能优化建议总结
print("\n=== 性能优化最佳实践总结 ===")
print("1. 缓存策略:")
print("   - 对昂贵计算使用缓存")
print("   - 设置合理的TTL")
print("   - 实现缓存清理机制")
print("   - 考虑分布式缓存用于多实例")

print("\n2. 异步处理:")
print("   - IO密集型操作使用异步")
print("   - 合理控制并发数")
print("   - 使用asyncio或线程池")
print("   - 注意异步上下文管理")

print("\n3. 批量处理:")
print("   - 小操作合并为批量操作")
print("   - 设置合理的批次大小")
print("   - 实现批次超时机制")
print("   - 考虑批量操作的原子性")

print("\n4. 并行处理:")
print("   - CPU密集型操作使用多进程")
print("   - IO密集型操作使用多线程")
print("   - 合理控制工作线程/进程数")
print("   - 注意线程/进程间通信开销")

print("\n5. 懒加载:")
print("   - 延迟初始化昂贵资源")
print("   - 按需加载数据和配置")
print("   - 实现资源复用机制")
print("   - 注意懒加载的线程安全性")

print("\n6. 监控与分析:")
print("   - 监控关键性能指标")
print("   - 分析性能瓶颈")
print("   - 建立性能基准")
print("   - 定期性能测试")
```

#### 4. 错误处理最佳实践
```python
"""
LangGraph错误处理最佳实践示例
"""

from typing import TypedDict, Dict, Any, List, Optional, Union
from langgraph.graph import StateGraph, END
import logging
from datetime import datetime
from enum import Enum
import traceback
import sys

# 配置详细日志
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(filename)s:%(lineno)d - %(message)s',
    handlers=[
        logging.FileHandler('error_handling.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

# 1. 错误分类和枚举
class ErrorSeverity(Enum):
    """错误严重程度"""
    LOW = "low"        # 不影响功能，可以忽略
    MEDIUM = "medium"  # 影响部分功能，需要记录
    HIGH = "high"      # 影响核心功能，需要处理
    CRITICAL = "critical"  # 系统不可用，需要立即处理

class ErrorCategory(Enum):
    """错误类别"""
    VALIDATION = "validation"      # 输入验证错误
    PROCESSING = "processing"      # 处理逻辑错误
    EXTERNAL = "external"          # 外部服务错误
    RESOURCE = "resource"          # 资源错误（内存、磁盘等）
    NETWORK = "network"            # 网络错误
    CONFIGURATION = "configuration" # 配置错误
    UNKNOWN = "unknown"            # 未知错误

# 2. 错误信息类
class ErrorInfo:
    """错误信息"""
    
    def __init__(
        self,
        code: str,
        message: str,
        severity: ErrorSeverity,
        category: ErrorCategory,
        details: Optional[Dict[str, Any]] = None,
        original_exception: Optional[Exception] = None
    ):
        self.code = code
        self.message = message
        self.severity = severity
        self.category = category
        self.details = details or {}
        self.original_exception = original_exception
        self.timestamp = datetime.now().isoformat()
        self.stack_trace = None
        
        if original_exception:
            self.stack_trace = traceback.format_exc()
    
    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        result = {
            'code': self.code,
            'message': self.message,
            'severity': self.severity.value,
            'category': self.category.value,
            'timestamp': self.timestamp,
            'details': self.details
        }
        
        if self.stack_trace:
            result['stack_trace'] = self.stack_trace
        
        return result
    
    def __str__(self) -> str:
        return f"[{self.code}] {self.message} ({self.severity.value}/{self.category.value})"

# 3. 自定义异常类
class WorkflowError(Exception):
    """工作流基础异常"""
    
    def __init__(
        self,
        error_info: ErrorInfo,
        recoverable: bool = False,
        retry_count: int = 0
    ):
        self.error_info = error_info
        self.recoverable = recoverable
        self.retry_count = retry_count
        super().__init__(str(error_info))

class ValidationError(WorkflowError):
    """验证错误"""
    
    def __init__(self, message: str, field: Optional[str] = None, value: Optional[Any] = None):
        details = {}
        if field:
            details['field'] = field
        if value is not None:
            details['value'] = value
        
        error_info = ErrorInfo(
            code="VALIDATION_ERROR",
            message=message,
            severity=ErrorSeverity.MEDIUM,
            category=ErrorCategory.VALIDATION,
            details=details
        )
        
        super().__init__(error_info, recoverable=True)

class ExternalServiceError(WorkflowError):
    """外部服务错误"""
    
    def __init__(self, service_name: str, operation: str, original_error: Optional[Exception] = None):
        details = {
            'service': service_name,
            'operation': operation
        }
        
        error_info = ErrorInfo(
            code="EXTERNAL_SERVICE_ERROR",
            message=f"{service_name}服务调用失败: {operation}",
            severity=ErrorSeverity.HIGH,
            category=ErrorCategory.EXTERNAL,
            details=details,
            original_exception=original_error
        )
        
        # 外部服务错误通常可以重试
        super().__init__(error_info, recoverable=True)

class ResourceExhaustedError(WorkflowError):
    """资源耗尽错误"""
    
    def __init__(self, resource_type: str, current_usage: float, limit: float):
        details = {
            'resource_type': resource_type,
            'current_usage': current_usage,
            'limit': limit,
            'usage_percentage': (current_usage / limit * 100) if limit > 0 else 100
        }
        
        error_info = ErrorInfo(
            code="RESOURCE_EXHAUSTED",
            message=f"{resource_type}资源耗尽: {current_usage}/{limit}",
            severity=ErrorSeverity.CRITICAL,
            category=ErrorCategory.RESOURCE,
            details=details
        )
        
        super().__init__(error_info, recoverable=False)

# 4. 错误处理装饰器
def error_handler(default_return: Optional[Dict[str, Any]] = None):
    """错误处理装饰器"""
    def decorator(func):
        def wrapper(state: Dict[str, Any], *args, **kwargs):
            try:
                return func(state, *args, **kwargs)
            except WorkflowError as e:
                # 工作流已知错误
                logger.warning(f"捕获工作流错误: {e}")
                
                # 记录错误信息到状态
                error_state = {
                    'last_error': e.error_info.to_dict(),
                    'error_count': state.get('error_count', 0) + 1,
                    'recoverable_error': e.recoverable
                }
                
                # 合并默认返回
                if default_return:
                    error_state.update(default_return)
                
                return error_state
            except Exception as e:
                # 未知错误
                logger.error(f"捕获未知错误: {str(e)}", exc_info=True)
                
                # 创建错误信息
                error_info = ErrorInfo(
                    code="UNKNOWN_ERROR",
                    message=str(e),
                    severity=ErrorSeverity.CRITICAL,
                    category=ErrorCategory.UNKNOWN,
                    original_exception=e
                )
                
                error_state = {
                    'last_error': error_info.to_dict(),
                    'error_count': state.get('error_count', 0) + 1,
                    'recoverable_error': False
                }
                
                # 合并默认返回
                if default_return:
                    error_state.update(default_return)
                
                return error_state
        
        return wrapper
    
    return decorator

def retry_with_backoff(
    max_retries: int = 3,
    initial_delay: float = 1.0,
    max_delay: float = 10.0,
    exponential_base: float = 2.0
):
    """带指数退避的重试装饰器"""
    def decorator(func):
        def wrapper(state: Dict[str, Any], *args, **kwargs):
            last_exception = None
            
            for attempt in range(max_retries + 1):  # +1 for the initial attempt
                try:
                    if attempt > 0:
                        # 计算延迟时间
                        delay = min(
                            initial_delay * (exponential_base ** (attempt - 1)),
                            max_delay
                        )
                        
                        logger.info(f"重试 {func.__name__}，第 {attempt} 次重试，等待 {delay:.1f}秒")
                        import time
                        time.sleep(delay)
                    
                    return func(state, *args, **kwargs)
                    
                except WorkflowError as e:
                    last_exception = e
                    
                    # 检查是否可恢复
                    if not e.recoverable:
                        logger.error(f"不可恢复错误，停止重试: {e}")
                        raise
                    
                    # 检查是否达到最大重试次数
                    if attempt >= max_retries:
                        logger.error(f"达到最大重试次数 ({max_retries})，最后错误: {e}")
                        raise
                    
                    logger.warning(f"可恢复错误，准备重试: {e}")
                    continue
                    
                except Exception as e:
                    last_exception = e
                    
                    if attempt >= max_retries:
                        logger.error(f"达到最大重试次数 ({max_retries})，最后错误: {str(e)}")
                        raise
                    
                    logger.warning(f"未知错误，准备重试: {str(e)}")
                    continue
            
            # 理论上不会执行到这里
            raise last_exception
        
        return wrapper
    
    return decorator

# 5. 错误处理节点函数
class ErrorHandlingNodeFunctions:
    """错误处理节点函数"""
    
    @staticmethod
    @error_handler(default_return={'validation_result': False})
    def validate_with_errors(state: Dict[str, Any]) -> Dict[str, Any]:
        """带错误处理的验证节点"""
        data = state.get('data', {})
        
        # 检查必需字段
        required_fields = ['amount', 'currency', 'description']
        missing_fields = []
        
        for field in required_fields:
            if field not in data:
                missing_fields.append(field)
        
        if missing_fields:
            raise ValidationError(
                message="缺少必需字段",
                field=",".join(missing_fields)
            )
        
        # 验证金额
        amount = data['amount']
        if not isinstance(amount, (int, float)):
            raise ValidationError(
                message="金额必须是数字",
                field="amount",
                value=amount
            )
        
        if amount <= 0:
            raise ValidationError(
                message="金额必须大于0",
                field="amount", 
                value=amount
            )
        
        # 验证货币
        valid_currencies = ['USD', 'EUR', 'CNY', 'JPY']
        if data['currency'] not in valid_currencies:
            raise ValidationError(
                message="不支持该货币",
                field="currency",
                value=data['currency']
            )
        
        # 验证描述长度
        if len(data['description']) > 500:
            raise ValidationError(
                message="描述过长",
                field="description",
                value=len(data['description'])
            )
        
        return {
            'validation_result': True,
            'validation_message': '验证通过'
        }
    
    @staticmethod
    @retry_with_backoff(max_retries=3, initial_delay=1.0)
    @error_handler(default_return={'processing_result': False})
    def process_with_retry(state: Dict[str, Any]) -> Dict[str, Any]:
        """带重试的处理节点"""
        # 模拟外部服务调用
        import random
        
        data = state.get('data', {})
        
        # 模拟40%的失败率
        if random.random() < 0.4:
            raise ExternalServiceError(
                service_name="PaymentService",
                operation="process_payment",
                original_error=Exception("模拟的服务调用失败")
            )
        
        # 模拟处理逻辑
        amount = data.get('amount', 0)
        processed_data = data.copy()
        processed_data['processed_at'] = datetime.now().isoformat()
        processed_data['transaction_id'] = f"txn-{int(time.time())}"
        
        # 模拟业务处理
        if amount > 10000:
            processed_data['requires_manual_review'] = True
            processed_data['review_reason'] = '大额交易'
        
        return {
            'processing_result': True,
            'processed_data': processed_data
        }
    
    @staticmethod
    @error_handler(default_return={'final_result': 'error'})
    def finalize_with_error_recovery(state: Dict[str, Any]) -> Dict[str, Any]:
        """带错误恢复的最终处理节点"""
        # 检查之前的错误
        last_error = state.get('last_error')
        error_count = state.get('error_count', 0)
        
        if last_error:
            # 有错误发生，尝试恢复
            error_severity = last_error.get('severity')
            error_category = last_error.get('category')
            
            logger.warning(f"检测到前序错误，尝试恢复: {last_error.get('message')}")
            
            # 根据错误类型采取不同恢复策略
            if error_category == 'validation':
                # 验证错误，返回用户友好的错误信息
                return {
                    'final_result': 'validation_failed',
                    'error_message': '输入数据验证失败，请检查后重试',
                    'error_details': last_error.get('details', {}),
                    'recovered': True
                }
            elif error_category == 'external' and error_severity in ['low', 'medium']:
                # 外部服务错误，可以降级处理
                return {
                    'final_result': 'degraded_service',
                    'message': '服务暂时降级，部分功能可能受限',
                    'recovered': True
                }
            else:
                # 严重错误，无法完全恢复
                return {
                    'final_result': 'failed',
                    'error_message': '处理失败，请稍后重试',
                    'recovered': False,
                    'requires_human_intervention': True
                }
        
        # 无错误，正常处理
        processed_data = state.get('processed_data', {})
        
        return {
            'final_result': 'success',
            'result_data': processed_data,
            'completed_at': datetime.now().isoformat(),
            'message': '处理完成'
        }

# 6. 创建错误处理工作流
def create_error_handling_workflow() -> StateGraph:
    """创建错误处理工作流"""
    # 定义状态类型
    ErrorHandlingState = TypedDict('ErrorHandlingState', {
        'data': Dict[str, Any],
        'validation_result': Optional[bool],
        'validation_message': Optional[str],
        'processing_result': Optional[bool],
        'processed_data': Optional[Dict[str, Any]],
        'final_result': Optional[str],
        'last_error': Optional[Dict[str, Any]],
        'error_count': int,
        'recoverable_error': Optional[bool],
        'error_message': Optional[str],
        'error_details': Optional[Dict[str, Any]],
        'recovered': Optional[bool],
        'requires_human_intervention': Optional[bool]
    })
    
    # 创建图
    workflow = StateGraph(ErrorHandlingState)
    
    # 添加节点
    workflow.add_node("validate", ErrorHandlingNodeFunctions.validate_with_errors)
    workflow.add_node("process", ErrorHandlingNodeFunctions.process_with_retry)
    workflow.add_node("finalize", ErrorHandlingNodeFunctions.finalize_with_error_recovery)
    
    # 设置入口点
    workflow.set_entry_point("validate")
    
    # 添加条件边
    def after_validation(state: ErrorHandlingState):
        """验证后路由"""
        if state.get('validation_result', False):
            return "process"
        else:
            # 验证失败，跳转到最终处理
            return "finalize"
    
    workflow.add_conditional_edges(
        "validate",
        after_validation,
        {
            "process": "process",
            "finalize": "finalize"
        }
    )
    
    # 处理完成后到最终处理
    workflow.add_edge("process", "finalize")
    workflow.add_edge("finalize", END)
    
    # 编译工作流
    return workflow.compile()

# 演示错误处理
print("=== 错误处理最佳实践示例 ===")

# 创建错误处理工作流
error_handling_workflow = create_error_handling_workflow()

# 测试用例
test_cases = [
    # 有效数据
    {
        'data': {
            'amount': 100.0,
            'currency': 'USD',
            'description': '正常支付'
        },
        'error_count': 0
    },
    # 验证失败
    {
        'data': {
            'amount': -50.0,  # 无效金额
            'currency': 'USD',
            'description': '无效金额支付'
        },
        'error_count': 0
    },
    # 缺少必需字段
    {
        'data': {
            'amount': 100.0
            # 缺少currency和description
        },
        'error_count': 0
    },
    # 外部服务可能失败（随机）
    {
        'data': {
            'amount': 200.0,
            'currency': 'EUR', 
            'description': '可能失败的支付'
        },
        'error_count': 0
    }
]

for i, test_input in enumerate(test_cases, 1):
    print(f"\n{'='*50}")
    print(f"测试用例 {i}:")
    print(f"输入数据: {test_input['data']}")
    print('='*50)
    
    try:
        result = error_handling_workflow.invoke(test_input)
        
        # 显示关键结果
        final_result = result.get('final_result', 'unknown')
        error_count = result.get('error_count', 0)
        last_error = result.get('last_error')
        
        print(f"最终结果: {final_result}")
        print(f"错误计数: {error_count}")
        
        if last_error:
            print(f"最后错误: {last_error.get('message', 'N/A')}")
            print(f"错误类别: {last_error.get('category', 'N/A')}")
            print(f"严重程度: {last_error.get('severity', 'N/A')}")
        
        if result.get('recovered'):
            print("状态: 错误已恢复")
        elif result.get('requires_human_intervention'):
            print("状态: 需要人工干预")
        else:
            print("状态: 正常完成")
            
    except Exception as e:
        print(f"工作流执行异常: {str(e)}")
        import traceback
        traceback.print_exc()

# 错误处理最佳实践总结
print("\n=== 错误处理最佳实践总结 ===")
print("1. 错误分类:")
print("   - 按严重程度分类（低、中、高、严重）")
print("   - 按类别分类（验证、处理、外部、资源等）")
print("   - 定义明确的错误码和消息")

print("\n2. 错误传播:")
print("   - 使用自定义异常类")
print("   - 包含详细的错误信息")
print("   - 区分可恢复和不可恢复错误")

print("\n3. 错误处理策略:")
print("   - 重试策略（指数退避）")
print("   - 降级策略")
print("   - 熔断策略")
print("   - 超时控制")

print("\n4. 错误记录:")
print("   - 记录完整的错误上下文")
print("   - 包含堆栈跟踪")
print("   - 结构化错误日志")
print("   - 错误聚合和分析")

print("\n5. 用户反馈:")
print("   - 用户友好的错误消息")
print("   - 适当的错误细节披露")
print("   - 清晰的恢复指导")
print("   - 错误代码引用")

print("\n6. 监控告警:")
print("   - 关键错误实时告警")
print("   - 错误率监控")
print("   - 错误趋势分析")
print("   - 自动错误报告")
```

---

## 💡 最佳实践

### 使用建议
1. **逐步实施**：不要一次性实施所有最佳实践，逐步引入
2. **团队共识**：最佳实践需要团队共识和支持
3. **持续改进**：定期回顾和改进最佳实践
4. **因地制宜**：根据项目特点调整最佳实践
5. **工具支持**：使用工具自动化最佳实践检查
6. **培训教育**：对团队成员进行最佳实践培训
7. **度量评估**：度量最佳实践实施效果

### 常见问题与解决方案
1. **问题1**: 最佳实践与项目进度冲突
   - **解决方案**: 优先实施对项目影响最大的实践，分阶段实施
2. **问题2**: 团队成员抵制最佳实践
   - **解决方案**: 解释实践价值，提供培训，从小处开始
3. **问题3**: 最佳实践过度工程化
   - **解决方案**: 根据项目规模和复杂度选择适当的实践
4. **问题4**: 最佳实践维护困难
   - **解决方案**: 文档化，自动化检查，定期更新
5. **问题5**: 不同最佳实践间冲突
   - **解决方案**: 建立优先级，根据上下文选择

### 性能优化技巧
- **代码层面**: 避免不必要的循环，使用高效数据结构
- **架构层面**: 合理设计模块边界，减少耦合
- **部署层面**: 合理配置资源，使用缓存和CDN
- **运维层面**: 监控性能指标，及时发现瓶颈
- **测试层面**: 性能测试常态化，建立性能基线

### 质量保证策略
1. **代码审查**: 严格执行代码审查流程
2. **自动化测试**: 建立全面的自动化测试套件
3. **静态分析**: 使用静态分析工具检查代码质量
4. **动态分析**: 运行时监控和分析代码行为
5. **安全扫描**: 定期进行安全漏洞扫描
6. **性能测试**: 定期进行性能和负载测试
7. **用户反馈**: 收集和分析用户反馈

### 团队协作规范
- **代码规范**: 统一的代码风格和命名规范
- **提交规范**: 规范的提交消息和分支管理
- **文档规范**: 统一的文档格式和更新流程
- **沟通规范**: 有效的沟通渠道和方式
- **评审规范**: 规范的代码评审流程
- **发布规范**: 规范的发布和部署流程

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-11-部署与生产化]]
- [[软件工程最佳实践]]
- [[代码质量与可维护性]]

### 进阶学习
- [[设计模式与架构模式]]
- [[性能优化深度指南]]
- [[软件测试与质量保证]]

### 实践项目
- [[最佳实践实施案例]]
- [[代码质量改进项目]]
- [[性能优化实战]]

---

## 📚 参考资源

### 官方文档
- [LangGraph最佳实践指南](https://python.langchain.com/docs/langgraph/best_practices/)
- [代码质量指南](https://python.langchain.com/docs/langgraph/code_quality/)
- [性能优化指南](https://python.langchain.com/docs/langgraph/performance/)

### 经典书籍
- **代码质量**: 《代码整洁之道》、《重构》
- **设计模式**: 《设计模式：可复用面向对象软件的基础》
- **架构设计**: 《企业应用架构模式》、《微服务架构设计模式》
- **性能优化**: 《高性能网站建设指南》、《Web性能权威指南》
- **团队协作**: 《人月神话》、《高效能程序员的修炼》

### 工具与框架
- **代码质量**: [Pylint](https://www.pylint.org/), [Flake8](https://flake8.pycqa.org/), [Black](https://black.readthedocs.io/)
- **测试框架**: [pytest](https://docs.pytest.org/), [unittest](https://docs.python.org/3/library/unittest.html)
- **性能分析**: [cProfile](https://docs.python.org/3/library/profile.html), [py-spy](https://github.com/benfred/py-spy)
- **文档生成**: [Sphinx](https://www.sphinx-doc.org/), [MkDocs](https://www.mkdocs.org/)
- **CI/CD**: [GitHub Actions](https://github.com/features/actions), [GitLab CI](https://docs.gitlab.com/ee/ci/)

### 行业标准
- [PEP 8 - Python代码风格指南](https://www.python.org/dev/peps/pep-0008/)
- [PEP 257 - 文档字符串约定](https://www.python.org/dev/peps/pep-0257/)
- [ISO/IEC 25010 软件质量模型](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010)
- [OWASP安全编码实践](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)

### 社区资源
- [Python最佳实践指南](https://docs.python-guide.org/)
- [Real Python教程](https://realpython.com/)
- [Stack Overflow最佳实践讨论](https://stackoverflow.com/questions/tagged/best-practices)
- [GitHub最佳实践](https://docs.github.com/en/get-started/quickstart/github-flow)

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #最佳实践 #代码质量 #性能优化 #错误处理

**完成系列**: ✅ LangGraph学习笔记系列已完成

**系列总结**: 
本LangGraph系列课程从基础概念到高级应用，全面涵盖了LangGraph的核心技术和实践方法：
1. 基础概念与架构设计
2. 图API基础与核心概念  
3. 状态管理与持久化
4. 内存管理与优化
5. 人工介入与协作
6. 工具调用与集成
7. 子图与模块化设计
8. 部署与生产化
9. 最佳实践与质量保证

通过学习本系列，您将掌握使用LangGraph构建复杂、可靠、高性能的工作流系统的能力，能够应对各种业务场景和技术挑战。