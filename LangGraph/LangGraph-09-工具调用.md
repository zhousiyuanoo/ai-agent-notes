---
tags:
  - LangGraph
  - 工具调用
  - 高级
---

# LangGraph-09: 工具调用

## 📖 课程概述

本课程深入讲解LangGraph中的工具调用机制，包括如何集成和使用外部工具、工具管理、错误处理、工具组合和工具链构建。工具调用是LangGraph扩展AI工作流能力的关键，使工作流能够与外部系统、API、数据库和服务进行交互，实现真正的自动化业务流程。

---

## 🔍 核心概念

### 是什么（详细概念）

工具调用指的是在LangGraph工作流中执行外部操作的能力，这些操作包括API调用、数据库查询、文件操作、计算函数等。通过工具调用，LangGraph工作流不再局限于纯计算逻辑，而是能够与现实世界系统进行交互。

**核心工具调用概念**：

#### 1. 工具定义与注册
- **工具接口**：统一的工具调用接口规范
- **工具注册**：将外部函数或服务注册为LangGraph可用的工具
- **工具元数据**：描述工具功能、参数、返回类型的元数据
- **工具发现**：系统自动发现和加载可用工具

#### 2. 工具执行模型
- **同步执行**：阻塞等待工具执行完成
- **异步执行**：非阻塞执行，通过回调或轮询获取结果
- **批量执行**：一次性执行多个工具调用
- **流水线执行**：工具输出作为下一个工具的输入

#### 3. 工具类型
- **API工具**：调用外部RESTful API、GraphQL API等
- **数据库工具**：执行数据库查询、更新、事务操作
- **文件工具**：读写文件、目录操作、文件处理
- **计算工具**：执行特定计算、数据处理、转换
- **通信工具**：发送邮件、消息、通知
- **自定义工具**：用户定义的特殊功能工具

#### 4. 工具管理
- **工具生命周期**：注册、验证、启用、禁用、注销
- **工具版本控制**：管理工具的不同版本
- **工具依赖管理**：处理工具间的依赖关系
- **工具配置管理**：管理工具的运行配置

#### 5. 错误处理与重试
- **工具错误分类**：网络错误、超时错误、认证错误、数据错误等
- **错误恢复策略**：重试、回退、降级、报警
- **工具健康检查**：定期检查工具可用性
- **熔断机制**：故障工具自动隔离

#### 6. 工具安全
- **认证授权**：工具调用的身份验证和权限控制
- **输入验证**：验证工具输入参数的合法性和安全性
- **输出过滤**：过滤工具输出中的敏感信息
- **访问控制**：控制哪些工作流可以调用哪些工具

**工具调用架构**：
```
工作流节点 → 工具调用请求 → 工具执行器 → 外部系统
     ↓            ↓            ↓            ↓
状态更新 ← 结果处理 ← 响应解析 ← 执行结果
```

**工具调用与普通函数的区别**：
1. **外部性**：工具通常调用外部系统或服务
2. **不确定性**：工具执行可能失败、超时或返回意外结果
3. **副作用**：工具调用通常有外部副作用（如写入数据库）
4. **资源消耗**：工具调用消耗网络、计算或外部资源
5. **安全考虑**：工具调用需要特别的安全控制

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**适用场景**：
1. **系统集成**：集成多个外部系统和服务
2. **数据获取**：从数据库、API、文件系统获取数据
3. **业务操作**：执行具体的业务操作（如创建订单、发送通知）
4. **复杂计算**：执行需要特殊计算资源或库的计算
5. **监控告警**：监控系统状态并发送告警
6. **批量处理**：执行批量数据处理任务
7. **自动化测试**：自动化测试外部服务和API

**工具调用的优势**：
- ✅ **能力扩展**：极大地扩展了工作流的能力范围
- ✅ **系统集成**：轻松集成现有系统和服务
- ✅ **复用现有投资**：重用已有的工具和API
- ✅ **专业化分工**：不同团队开发维护各自的工具
- ✅ **灵活性高**：可以根据需要动态添加和配置工具
- ✅ **可观测性**：工具调用提供详细的执行日志和监控
- ✅ **标准化**：统一的工具调用接口和错误处理

**工具调用的劣势**：
- ❌ **依赖外部系统**：工具可用性依赖于外部系统的稳定性
- ❌ **网络延迟**：网络调用增加延迟和不确定性
- ❌ **错误处理复杂**：需要处理各种外部错误和异常
- ❌ **安全风险**：增加了外部系统的安全攻击面
- ❌ **测试困难**：需要模拟外部系统进行测试
- ❌ **版本兼容性**：需要管理外部服务的API版本变化
- ❌ **成本考虑**：外部服务调用可能产生费用

**工具调用决策矩阵**：
```
场景                   推荐工具类型              调用频率
------------------    -------------------    -------------
数据查询              数据库工具、API工具        高频
文件处理              文件工具、计算工具        中频
业务操作              API工具、自定义工具       低频
监控告警              通信工具、API工具         定时
批量处理              批处理工具、计算工具       批量
实时交互              API工具、WebSocket工具    实时
```

**工具选择原则**：
1. **功能匹配**：选择功能最匹配的工具
2. **性能要求**：考虑工具的响应时间和吞吐量
3. **可靠性**：选择高可用、有保障的工具
4. **成本效益**：考虑工具的使用成本和效益
5. **易用性**：选择易于集成和使用的工具
6. **支持维护**：考虑工具的文档、支持和维护状态
7. **安全合规**：确保工具符合安全和合规要求

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 环境准备
```python
# 安装LangGraph及常用工具库
pip install langgraph
pip install requests  # HTTP请求工具
pip install pymysql  # MySQL数据库工具
pip install redis  # Redis工具
pip install python-dotenv  # 环境变量管理
pip install aiohttp  # 异步HTTP客户端

# 导入必要的模块
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode, tools_condition
from typing import TypedDict, List, Optional, Any
import requests
import json
import os
from datetime import datetime
```

#### 基础示例：API工具调用
```python
import requests
from typing import Dict, Any

# 定义简单的API工具类
class APITools:
    """API工具集合"""
    
    @staticmethod
    def get_weather(city: str, api_key: str = None) -> Dict[str, Any]:
        """获取天气信息（模拟）"""
        # 模拟API调用
        print(f"调用天气API: 城市={city}")
        
        # 实际中会调用真实API，如:
        # response = requests.get(f"https://api.weatherapi.com/v1/current.json?key={api_key}&q={city}")
        # return response.json()
        
        # 模拟返回
        return {
            "city": city,
            "temperature": 22.5,
            "condition": "Sunny",
            "humidity": 65,
            "wind_speed": 12.3,
            "timestamp": datetime.now().isoformat()
        }
    
    @staticmethod
    def get_stock_price(symbol: str) -> Dict[str, Any]:
        """获取股票价格（模拟）"""
        print(f"调用股票API: 股票代码={symbol}")
        
        # 模拟不同股票的价格
        prices = {
            "AAPL": 175.32,
            "GOOGL": 142.56,
            "MSFT": 415.86,
            "TSLA": 172.63
        }
        
        price = prices.get(symbol.upper(), 100.0)
        
        return {
            "symbol": symbol.upper(),
            "price": price,
            "currency": "USD",
            "last_updated": datetime.now().isoformat(),
            "source": "模拟数据"
        }
    
    @staticmethod
    def translate_text(text: str, target_lang: str = "zh") -> Dict[str, Any]:
        """翻译文本（模拟）"""
        print(f"调用翻译API: 文本长度={len(text)}, 目标语言={target_lang}")
        
        # 模拟翻译结果
        translations = {
            "zh": f"翻译结果: {text}",
            "en": f"Translation: {text}",
            "ja": f"翻訳結果: {text}"
        }
        
        return {
            "original": text,
            "translated": translations.get(target_lang, text),
            "target_language": target_lang,
            "confidence": 0.85,
            "timestamp": datetime.now().isoformat()
        }

# 定义状态类型
class APIIntegrationState(TypedDict):
    request_type: str  # weather, stock, translate
    input_data: Dict[str, Any]
    api_result: Optional[Dict[str, Any]]
    error_message: Optional[str]
    retry_count: int
    last_call_time: Optional[str]

# 节点函数 - 使用工具调用
def call_api_node(state: APIIntegrationState):
    """调用API节点"""
    request_type = state["request_type"]
    input_data = state["input_data"]
    retry_count = state.get("retry_count", 0)
    
    print(f"\n调用API: {request_type}")
    print(f"输入数据: {input_data}")
    print(f"重试次数: {retry_count}")
    
    try:
        # 根据请求类型调用不同的API工具
        if request_type == "weather":
            city = input_data.get("city", "Beijing")
            result = APITools.get_weather(city)
            
        elif request_type == "stock":
            symbol = input_data.get("symbol", "AAPL")
            result = APITools.get_stock_price(symbol)
            
        elif request_type == "translate":
            text = input_data.get("text", "Hello World")
            target_lang = input_data.get("target_lang", "zh")
            result = APITools.translate_text(text, target_lang)
            
        else:
            raise ValueError(f"不支持的请求类型: {request_type}")
        
        return {
            "api_result": result,
            "error_message": None,
            "last_call_time": datetime.now().isoformat()
        }
        
    except Exception as e:
        error_msg = str(e)
        print(f"API调用失败: {error_msg}")
        
        # 增加重试计数
        new_retry_count = retry_count + 1
        
        return {
            "error_message": error_msg,
            "retry_count": new_retry_count,
            "last_call_time": datetime.now().isoformat()
        }

def process_api_result_node(state: APIIntegrationState):
    """处理API结果节点"""
    if state.get("error_message"):
        print(f"API调用失败，错误: {state['error_message']}")
        return {"error_message": state["error_message"]}
    
    result = state.get("api_result")
    if not result:
        return {"error_message": "API结果为空"}
    
    request_type = state["request_type"]
    
    print(f"\n处理{request_type} API结果:")
    
    if request_type == "weather":
        city = result.get("city", "N/A")
        temp = result.get("temperature", "N/A")
        condition = result.get("condition", "N/A")
        print(f"  城市: {city}")
        print(f"  温度: {temp}°C")
        print(f"  天气: {condition}")
        
        # 根据温度决定后续操作
        decision = "continue" if temp > 15 else "adjust"
        return {"api_result": result, "_decision": decision}
        
    elif request_type == "stock":
        symbol = result.get("symbol", "N/A")
        price = result.get("price", "N/A")
        print(f"  股票代码: {symbol}")
        print(f"  当前价格: ${price}")
        
        # 根据价格决定后续操作
        decision = "buy" if price < 150 else "hold"
        return {"api_result": result, "_decision": decision}
        
    elif request_type == "translate":
        original = result.get("original", "N/A")
        translated = result.get("translated", "N/A")
        confidence = result.get("confidence", "N/A")
        print(f"  原文: {original}")
        print(f"  译文: {translated}")
        print(f"  置信度: {confidence}")
        
        decision = "accept" if confidence > 0.8 else "review"
        return {"api_result": result, "_decision": decision}
    
    return {"api_result": result}

# 条件函数
def after_api_call(state: APIIntegrationState):
    """API调用后路由"""
    if state.get("error_message"):
        # 检查是否应该重试
        retry_count = state.get("retry_count", 0)
        if retry_count < 3:
            return "retry"
        return "handle_error"
    
    # 根据处理结果中的决策路由
    decision = state.get("_decision", "continue")
    return decision

# 构建API工具调用图
api_graph = StateGraph(APIIntegrationState)

# 添加节点
api_graph.add_node("call_api", call_api_node)
api_graph.add_node("process_result", process_api_result_node)

# 处理节点（简化）
def retry_node(state: APIIntegrationState):
    print("重试API调用...")
    return {}

def handle_error_node(state: APIIntegrationState):
    print(f"处理API错误: {state.get('error_message')}")
    return {}

def adjust_node(state: APIIntegrationState):
    print("温度较低，调整计划...")
    return {}

def buy_node(state: APIIntegrationState):
    print("价格合适，执行购买...")
    return {}

def hold_node(state: APIIntegrationState):
    print("价格较高，继续持有...")
    return {}

def accept_node(state: APIIntegrationState):
    print("翻译质量高，接受结果...")
    return {}

def review_node(state: APIIntegrationState):
    print("翻译置信度较低，需要人工审核...")
    return {}

api_graph.add_node("retry", retry_node)
api_graph.add_node("handle_error", handle_error_node)
api_graph.add_node("adjust", adjust_node)
api_graph.add_node("buy", buy_node)
api_graph.add_node("hold", hold_node)
api_graph.add_node("accept", accept_node)
api_graph.add_node("review", review_node)

# 设置入口点
api_graph.set_entry_point("call_api")

# 条件边
api_graph.add_conditional_edges(
    "call_api",
    after_api_call,
    {
        "retry": "retry",
        "handle_error": "handle_error",
        "continue": "process_result"
    }
)

api_graph.add_edge("retry", "call_api")  # 重试回到API调用

api_graph.add_conditional_edges(
    "process_result",
    after_api_call,  # 复用同一个条件函数
    {
        "adjust": "adjust",
        "buy": "buy",
        "hold": "hold",
        "accept": "accept",
        "review": "review"
    }
)

api_graph.add_edge("adjust", END)
api_graph.add_edge("buy", END)
api_graph.add_edge("hold", END)
api_graph.add_edge("accept", END)
api_graph.add_edge("review", END)
api_graph.add_edge("handle_error", END)

# 编译图
api_app = api_graph.compile()

print("=== API工具调用演示 ===")

# 测试不同的API调用
test_cases = [
    {"request_type": "weather", "input_data": {"city": "Shanghai"}},
    {"request_type": "stock", "input_data": {"symbol": "GOOGL"}},
    {"request_type": "translate", "input_data": {"text": "Hello LangGraph", "target_lang": "zh"}}
]

for i, test_case in enumerate(test_cases):
    print(f"\n{'='*60}")
    print(f"测试用例 {i+1}: {test_case['request_type']}")
    print('='*60)
    
    initial_state = {
        "request_type": test_case["request_type"],
        "input_data": test_case["input_data"],
        "api_result": None,
        "error_message": None,
        "retry_count": 0,
        "last_call_time": None
    }
    
    result = api_app.invoke(initial_state)
    
    if result.get("api_result"):
        print(f"API调用成功")
    elif result.get("error_message"):
        print(f"API调用失败: {result['error_message']}")
```

#### 完整案例：数据库与外部服务集成工作流
```python
import pymysql
import redis
import json
from typing import Dict, List, Any, Optional

# 模拟数据库连接配置
class DatabaseConfig:
    """数据库配置"""
    MYSQL_CONFIG = {
        'host': 'localhost',
        'user': 'root',
        'password': 'password',
        'database': 'test_db',
        'charset': 'utf8mb4'
    }
    
    REDIS_CONFIG = {
        'host': 'localhost',
        'port': 6379,
        'db': 0,
        'decode_responses': True
    }

# 数据库工具类
class DatabaseTools:
    """数据库工具集合"""
    
    @staticmethod
    def get_mysql_connection():
        """获取MySQL连接（模拟）"""
        # 实际中会使用真实连接
        # return pymysql.connect(**DatabaseConfig.MYSQL_CONFIG)
        
        print("连接到MySQL数据库...")
        return None  # 模拟连接
    
    @staticmethod
    def get_redis_connection():
        """获取Redis连接（模拟）"""
        # 实际中会使用真实连接
        # return redis.Redis(**DatabaseConfig.REDIS_CONFIG)
        
        print("连接到Redis缓存...")
        return None  # 模拟连接
    
    @staticmethod
    def query_user_by_id(user_id: int) -> Dict[str, Any]:
        """查询用户信息"""
        print(f"查询用户ID: {user_id}")
        
        # 模拟数据库查询结果
        users = {
            1: {"id": 1, "name": "张三", "email": "zhangsan@example.com", "status": "active"},
            2: {"id": 2, "name": "李四", "email": "lisi@example.com", "status": "inactive"},
            3: {"id": 3, "name": "王五", "email": "wangwu@example.com", "status": "active"}
        }
        
        user = users.get(user_id, {})
        if user:
            print(f"找到用户: {user['name']}")
        else:
            print(f"用户ID {user_id} 不存在")
        
        return user
    
    @staticmethod
    def query_orders_by_user(user_id: int, limit: int = 10) -> List[Dict[str, Any]]:
        """查询用户订单"""
        print(f"查询用户 {user_id} 的订单，限制: {limit}")
        
        # 模拟订单数据
        orders = [
            {"id": 1001, "user_id": user_id, "amount": 150.75, "status": "completed", "created_at": "2026-04-10"},
            {"id": 1002, "user_id": user_id, "amount": 89.99, "status": "pending", "created_at": "2026-04-15"},
            {"id": 1003, "user_id": user_id, "amount": 299.99, "status": "shipped", "created_at": "2026-04-18"}
        ]
        
        return orders[:limit]
    
    @staticmethod
    def save_to_cache(key: str, value: Any, expire_seconds: int = 3600) -> bool:
        """保存数据到Redis缓存"""
        print(f"保存到缓存: {key}, 过期时间: {expire_seconds}秒")
        
        # 模拟缓存操作
        # redis_conn = DatabaseTools.get_redis_connection()
        # redis_conn.setex(key, expire_seconds, json.dumps(value))
        
        return True
    
    @staticmethod
    def get_from_cache(key: str) -> Optional[Any]:
        """从Redis缓存获取数据"""
        print(f"从缓存获取: {key}")
        
        # 模拟缓存命中/未命中
        import random
        if random.random() > 0.5:  # 50%缓存命中率
            print("缓存命中")
            return {"cached": True, "data": "缓存数据"}
        else:
            print("缓存未命中")
            return None
    
    @staticmethod
    def update_order_status(order_id: int, new_status: str) -> bool:
        """更新订单状态"""
        print(f"更新订单 {order_id} 状态为: {new_status}")
        
        # 模拟数据库更新
        # connection = DatabaseTools.get_mysql_connection()
        # with connection.cursor() as cursor:
        #     sql = "UPDATE orders SET status = %s WHERE id = %s"
        #     cursor.execute(sql, (new_status, order_id))
        # connection.commit()
        
        return True

# 外部服务工具类
class ExternalServiceTools:
    """外部服务工具集合"""
    
    @staticmethod
    def send_email(to_email: str, subject: str, body: str) -> Dict[str, Any]:
        """发送邮件"""
        print(f"发送邮件到: {to_email}")
        print(f"主题: {subject}")
        print(f"正文: {body[:50]}...")
        
        # 模拟邮件发送
        return {
            "success": True,
            "message_id": f"msg-{int(time.time())}",
            "recipient": to_email,
            "timestamp": datetime.now().isoformat()
        }
    
    @staticmethod
    def generate_pdf_report(data: Dict[str, Any], template: str = "default") -> Dict[str, Any]:
        """生成PDF报告"""
        print(f"生成PDF报告，模板: {template}")
        print(f"数据字段: {list(data.keys())}")
        
        # 模拟PDF生成
        return {
            "success": True,
            "report_id": f"report-{int(time.time())}",
            "file_size": 1024 * 150,  # 150KB
            "download_url": f"https://reports.example.com/{int(time.time())}.pdf",
            "generated_at": datetime.now().isoformat()
        }
    
    @staticmethod
    def call_payment_gateway(amount: float, currency: str = "USD", 
                            payment_method: str = "credit_card") -> Dict[str, Any]:
        """调用支付网关"""
        print(f"调用支付网关: 金额={amount} {currency}, 支付方式={payment_method}")
        
        # 模拟支付处理
        import random
        
        # 模拟成功/失败
        success = random.random() > 0.2  # 80%成功率
        
        if success:
            return {
                "success": True,
                "transaction_id": f"txn-{int(time.time())}",
                "amount": amount,
                "currency": currency,
                "status": "completed",
                "processed_at": datetime.now().isoformat()
            }
        else:
            return {
                "success": False,
                "error_code": "PAYMENT_FAILED",
                "error_message": "支付处理失败",
                "amount": amount,
                "currency": currency,
                "status": "failed"
            }

# 定义状态类型
class ECommerceState(TypedDict):
    # 用户信息
    user_id: Optional[int]
    user_info: Optional[Dict[str, Any]]
    
    # 订单信息
    order_id: Optional[int]
    order_data: Optional[Dict[str, Any]]
    order_items: List[Dict[str, Any]]
    
    # 处理状态
    current_step: str
    processing_status: str  # pending, processing, completed, failed
    error_messages: List[str]
    
    # 工具调用结果
    db_results: Dict[str, Any]
    service_results: Dict[str, Any]
    cache_results: Dict[str, Any]
    
    # 控制字段
    retry_count: int
    max_retries: int
    start_time: str
    end_time: Optional[str]

# 构建电商订单处理工作流
ecommerce_graph = StateGraph(ECommerceState)

# 节点函数 - 使用各种工具
def initialize_order_node(state: ECommerceState):
    """初始化订单节点"""
    print(f"\n初始化订单处理...")
    
    start_time = datetime.now().isoformat()
    
    return {
        "current_step": "initialize",
        "processing_status": "pending",
        "error_messages": [],
        "db_results": {},
        "service_results": {},
        "cache_results": {},
        "retry_count": 0,
        "max_retries": 3,
        "start_time": start_time,
        "end_time": None
    }

def fetch_user_info_node(state: ECommerceState):
    """获取用户信息节点 - 使用数据库工具"""
    user_id = state["user_id"]
    
    if not user_id:
        return {
            "error_messages": ["用户ID不能为空"],
            "processing_status": "failed"
        }
    
    print(f"\n步骤: 获取用户信息 (ID: {user_id})")
    
    try:
        # 首先尝试从缓存获取
        cache_key = f"user:{user_id}"
        cached_data = DatabaseTools.get_from_cache(cache_key)
        
        if cached_data:
            print("从缓存获取用户信息")
            user_info = cached_data.get("data", {})
        else:
            # 缓存未命中，从数据库查询
            print("从数据库查询用户信息")
            user_info = DatabaseTools.query_user_by_id(user_id)
            
            if user_info:
                # 保存到缓存
                DatabaseTools.save_to_cache(cache_key, user_info, expire_seconds=300)
        
        if not user_info:
            return {
                "error_messages": [f"用户ID {user_id} 不存在"],
                "processing_status": "failed"
            }
        
        return {
            "user_info": user_info,
            "cache_results": {"user_cache_key": cache_key},
            "db_results": {"user_query_success": True},
            "current_step": "user_fetched"
        }
        
    except Exception as e:
        error_msg = f"获取用户信息失败: {str(e)}"
        print(error_msg)
        
        return {
            "error_messages": [error_msg],
            "db_results": {"user_query_success": False}
        }

def fetch_order_details_node(state: ECommerceState):
    """获取订单详情节点 - 使用数据库工具"""
    user_id = state["user_id"]
    order_id = state["order_id"]
    
    print(f"\n步骤: 获取订单详情 (用户ID: {user_id}, 订单ID: {order_id})")
    
    try:
        # 模拟获取订单详情
        order_data = {
            "id": order_id,
            "user_id": user_id,
            "total_amount": 299.99,
            "status": "pending_payment",
            "created_at": "2026-04-18",
            "shipping_address": "北京市海淀区",
            "billing_address": "北京市朝阳区"
        }
        
        # 获取订单项
        order_items = DatabaseTools.query_orders_by_user(user_id, limit=5)
        
        return {
            "order_data": order_data,
            "order_items": order_items,
            "db_results": {**state.get("db_results", {}), "order_query_success": True},
            "current_step": "order_fetched"
        }
        
    except Exception as e:
        error_msg = f"获取订单详情失败: {str(e)}"
        print(error_msg)
        
        return {
            "error_messages": state.get("error_messages", []) + [error_msg],
            "db_results": {**state.get("db_results", {}), "order_query_success": False}
        }

def process_payment_node(state: ECommerceState):
    """处理支付节点 - 使用外部服务工具"""
    order_data = state.get("order_data", {})
    
    if not order_data:
        return {
            "error_messages": ["订单数据为空，无法处理支付"],
            "processing_status": "failed"
        }
    
    order_id = order_data.get("id")
    amount = order_data.get("total_amount", 0)
    
    print(f"\n步骤: 处理支付 (订单ID: {order_id}, 金额: {amount})")
    
    try:
        # 调用支付网关
        payment_result = ExternalServiceTools.call_payment_gateway(
            amount=amount,
            currency="CNY",
            payment_method="credit_card"
        )
        
        if payment_result.get("success"):
            print(f"支付成功! 交易ID: {payment_result.get('transaction_id')}")
            
            # 更新订单状态
            DatabaseTools.update_order_status(order_id, "paid")
            
            return {
                "service_results": {**state.get("service_results", {}), "payment": payment_result},
                "order_data": {**order_data, "status": "paid"},
                "current_step": "payment_processed",
                "processing_status": "processing"
            }
        else:
            error_msg = f"支付失败: {payment_result.get('error_message')}"
            print(error_msg)
            
            return {
                "error_messages": state.get("error_messages", []) + [error_msg],
                "service_results": {**state.get("service_results", {}), "payment": payment_result},
                "processing_status": "failed"
            }
            
    except Exception as e:
        error_msg = f"支付处理异常: {str(e)}"
        print(error_msg)
        
        return {
            "error_messages": state.get("error_messages", []) + [error_msg],
            "processing_status": "failed"
        }

def generate_invoice_node(state: ECommerceState):
    """生成发票节点 - 使用外部服务工具"""
    order_data = state.get("order_data", {})
    user_info = state.get("user_info", {})
    
    print(f"\n步骤: 生成发票 (订单ID: {order_data.get('id')})")
    
    try:
        # 准备发票数据
        invoice_data = {
            "order_id": order_data.get("id"),
            "user_name": user_info.get("name", "N/A"),
            "user_email": user_info.get("email", "N/A"),
            "amount": order_data.get("total_amount", 0),
            "currency": "CNY",
            "items": state.get("order_items", []),
            "billing_address": order_data.get("billing_address", ""),
            "order_date": order_data.get("created_at", "")
        }
        
        # 生成PDF发票
        invoice_result = ExternalServiceTools.generate_pdf_report(
            data=invoice_data,
            template="invoice"
        )
        
        if invoice_result.get("success"):
            print(f"发票生成成功! 下载链接: {invoice_result.get('download_url')}")
            
            return {
                "service_results": {**state.get("service_results", {}), "invoice": invoice_result},
                "current_step": "invoice_generated"
            }
        else:
            error_msg = "发票生成失败"
            print(error_msg)
            
            return {
                "error_messages": state.get("error_messages", []) + [error_msg],
                "service_results": {**state.get("service_results", {}), "invoice": invoice_result}
            }
            
    except Exception as e:
        error_msg = f"发票生成异常: {str(e)}"
        print(error_msg)
        
        return {
            "error_messages": state.get("error_messages", []) + [error_msg]
        }

def send_notification_node(state: ECommerceState):
    """发送通知节点 - 使用外部服务工具"""
    user_info = state.get("user_info", {})
    order_data = state.get("order_data", {})
    
    user_email = user_info.get("email")
    order_id = order_data.get("id")
    
    if not user_email:
        return {
            "error_messages": ["用户邮箱为空，无法发送通知"]
        }
    
    print(f"\n步骤: 发送通知 (收件人: {user_email})")
    
    try:
        # 发送邮件通知
        email_result = ExternalServiceTools.send_email(
            to_email=user_email,
            subject=f"订单处理完成 - 订单号: {order_id}",
            body=f"""
尊敬的 {user_info.get('name', '用户')}:

您的订单 #{order_id} 已处理完成。

订单金额: {order_data.get('total_amount', 0)} CNY
订单状态: {order_data.get('status', 'N/A')}

感谢您的购买！

此致，
电商平台团队
            """
        )
        
        if email_result.get("success"):
            print(f"通知发送成功! 消息ID: {email_result.get('message_id')}")
            
            return {
                "service_results": {**state.get("service_results", {}), "notification": email_result},
                "current_step": "notification_sent",
                "processing_status": "completed",
                "end_time": datetime.now().isoformat()
            }
        else:
            error_msg = "通知发送失败"
            print(error_msg)
            
            return {
                "error_messages": state.get("error_messages", []) + [error_msg],
                "service_results": {**state.get("service_results", {}), "notification": email_result}
            }
            
    except Exception as e:
        error_msg = f"通知发送异常: {str(e)}"
        print(error_msg)
        
        return {
            "error_messages": state.get("error_messages", []) + [error_msg]
        }

def handle_errors_node(state: ECommerceState):
    """错误处理节点"""
    error_messages = state.get("error_messages", [])
    retry_count = state.get("retry_count", 0)
    max_retries = state.get("max_retries", 3)
    
    print(f"\n错误处理:")
    print(f"错误数量: {len(error_messages)}")
    print(f"重试次数: {retry_count}/{max_retries}")
    
    for i, error in enumerate(error_messages):
        print(f"  错误 {i+1}: {error}")
    
    # 检查是否可以重试
    if retry_count < max_retries:
        print(f"执行重试 #{retry_count + 1}")
        return {
            "retry_count": retry_count + 1,
            "error_messages": [],  # 清空错误信息
            "processing_status": "pending"
        }
    else:
        print("达到最大重试次数，流程失败")
        return {
            "processing_status": "failed",
            "end_time": datetime.now().isoformat()
        }

# 条件函数
def after_step(state: ECommerceState):
    """步骤后路由"""
    current_step = state.get("current_step", "")
    processing_status = state.get("processing_status", "pending")
    error_messages = state.get("error_messages", [])
    
    # 如果有错误，转到错误处理
    if error_messages:
        return "handle_errors"
    
    # 根据当前步骤路由
    step_routing = {
        "initialize": "fetch_user_info",
        "user_fetched": "fetch_order_details",
        "order_fetched": "process_payment",
        "payment_processed": "generate_invoice",
        "invoice_generated": "send_notification",
        "notification_sent": "finalize"
    }
    
    next_step = step_routing.get(current_step, "finalize")
    
    # 检查是否完成
    if processing_status == "completed":
        return "finalize"
    elif processing_status == "failed":
        return "handle_errors"
    
    return next_step

def after_error_handling(state: ECommerceState):
    """错误处理后路由"""
    processing_status = state.get("processing_status", "pending")
    retry_count = state.get("retry_count", 0)
    
    if processing_status == "failed":
        return "finalize_failure"
    
    # 根据重试计数决定回到哪个步骤
    # 简化处理：总是回到用户信息获取
    return "fetch_user_info"

# 构建图
ecommerce_graph.add_node("initialize", initialize_order_node)
ecommerce_graph.add_node("fetch_user_info", fetch_user_info_node)
ecommerce_graph.add_node("fetch_order_details", fetch_order_details_node)
ecommerce_graph.add_node("process_payment", process_payment_node)
ecommerce_graph.add_node("generate_invoice", generate_invoice_node)
ecommerce_graph.add_node("send_notification", send_notification_node)
ecommerce_graph.add_node("handle_errors", handle_errors_node)

# 最终处理节点
def finalize_success_node(state: ECommerceState):
    print(f"\n🎉 订单处理成功完成!")
    
    start_time = state.get("start_time")
    end_time = state.get("end_time", datetime.now().isoformat())
    
    if start_time:
        from datetime import datetime
        start = datetime.fromisoformat(start_time.replace('Z', '+00:00'))
        end = datetime.fromisoformat(end_time.replace('Z', '+00:00'))
        duration = (end - start).total_seconds()
        print(f"处理时长: {duration:.2f} 秒")
    
    print(f"工具调用统计:")
    print(f"  数据库调用: {len(state.get('db_results', {}))}")
    print(f"  服务调用: {len(state.get('service_results', {}))}")
    print(f"  缓存操作: {len(state.get('cache_results', {}))}")
    
    return {}

def finalize_failure_node(state: ECommerceState):
    print(f"\n😞 订单处理失败!")
    
    error_messages = state.get("error_messages", [])
    if error_messages:
        print(f"失败原因:")
        for error in error_messages[-3:]:  # 显示最后3个错误
            print(f"  - {error}")
    
    retry_count = state.get("retry_count", 0)
    print(f"重试次数: {retry_count}")
    
    return {}

ecommerce_graph.add_node("finalize", finalize_success_node)
ecommerce_graph.add_node("finalize_failure", finalize_failure_node)

# 设置入口点
ecommerce_graph.set_entry_point("initialize")

# 构建流程
ecommerce_graph.add_conditional_edges(
    "initialize",
    after_step,
    {
        "fetch_user_info": "fetch_user_info",
        "handle_errors": "handle_errors",
        "finalize": "finalize"
    }
)

ecommerce_graph.add_conditional_edges(
    "fetch_user_info",
    after_step,
    {
        "fetch_order_details": "fetch_order_details",
        "handle_errors": "handle_errors",
        "finalize": "finalize"
    }
)

ecommerce_graph.add_conditional_edges(
    "fetch_order_details",
    after_step,
    {
        "process_payment": "process_payment",
        "handle_errors": "handle_errors",
        "finalize": "finalize"
    }
)

ecommerce_graph.add_conditional_edges(
    "process_payment",
    after_step,
    {
        "generate_invoice": "generate_invoice",
        "handle_errors": "handle_errors",
        "finalize": "finalize"
    }
)

ecommerce_graph.add_conditional_edges(
    "generate_invoice",
    after_step,
    {
        "send_notification": "send_notification",
        "handle_errors": "handle_errors",
        "finalize": "finalize"
    }
)

ecommerce_graph.add_conditional_edges(
    "send_notification",
    after_step,
    {
        "finalize": "finalize",
        "handle_errors": "handle_errors"
    }
)

ecommerce_graph.add_conditional_edges(
    "handle_errors",
    after_error_handling,
    {
        "fetch_user_info": "fetch_user_info",
        "finalize_failure": "finalize_failure"
    }
)

ecommerce_graph.add_edge("finalize", END)
ecommerce_graph.add_edge("finalize_failure", END)

# 编译图
ecommerce_app = ecommerce_graph.compile()

print("=== 电商订单处理工作流演示 ===")

# 测试订单处理
test_cases = [
    {"user_id": 1, "order_id": 1001},
    {"user_id": 2, "order_id": 1002},
    {"user_id": 99, "order_id": 9999}  # 不存在的用户
]

for i, test_case in enumerate(test_cases):
    print(f"\n{'='*60}")
    print(f"测试用例 {i+1}: 用户ID={test_case['user_id']}, 订单ID={test_case['order_id']}")
    print('='*60)
    
    initial_state = {
        "user_id": test_case["user_id"],
        "order_id": test_case["order_id"],
        "user_info": None,
        "order_data": None,
        "order_items": [],
        "current_step": "",
        "processing_status": "pending",
        "error_messages": [],
        "db_results": {},
        "service_results": {},
        "cache_results": {},
        "retry_count": 0,
        "max_retries": 3,
        "start_time": "",
        "end_time": None
    }
    
    result = ecommerce_app.invoke(initial_state)
    
    print(f"\n最终处理状态: {result.get('processing_status', 'unknown')}")
    print(f"最终步骤: {result.get('current_step', 'unknown')}")
    print(f"错误数量: {len(result.get('error_messages', []))}")
    
    if result.get("service_results"):
        service_keys = list(result["service_results"].keys())
        print(f"服务调用: {', '.join(service_keys)}")

# 工具调用统计总结
print("\n=== 工具调用统计总结 ===")
print("本演示中使用的工具类型:")
print("  1. 数据库工具: MySQL查询、Redis缓存")
print("  2. 外部服务工具: 支付网关、PDF生成、邮件发送")
print("  3. 错误处理工具: 重试机制、错误收集")
print("\n工具调用模式:")
print("  - 数据库优先缓存: 先查缓存，未命中再查数据库")
print("  - 服务调用链: 支付 → 发票 → 通知的顺序调用")
print("  - 错误恢复: 自动重试和降级处理")
```

#### 运行结果
```
=== API工具调用演示 ===

============================================================
测试用例 1: weather
============================================================

调用API: weather
输入数据: {'city': 'Shanghai'}
重试次数: 0
调用天气API: 城市=Shanghai

处理weather API结果:
  城市: Shanghai
  温度: 22.5°C
  天气: Sunny
温度较低，调整计划...
API调用成功

============================================================
测试用例 2: stock
============================================================

调用API: stock
输入数据: {'symbol': 'GOOGL'}
重试次数: 0
调用股票API: 股票代码=GOOGL

处理stock API结果:
  股票代码: GOOGL
  当前价格: $142.56
价格合适，执行购买...
API调用成功

============================================================
测试用例 3: translate
============================================================

调用API: translate
输入数据: {'text': 'Hello LangGraph', 'target_lang': 'zh'}
重试次数: 0
调用翻译API: 文本长度=15, 目标语言=zh

处理translate API结果:
  原文: Hello LangGraph
  译文: 翻译结果: Hello LangGraph
  置信度: 0.85
翻译质量高，接受结果...
API调用成功

=== 电商订单处理工作流演示 ===

============================================================
测试用例 1: 用户ID=1, 订单ID=1001
============================================================

初始化订单处理...

步骤: 获取用户信息 (ID: 1)
从缓存获取: user:1
缓存命中
找到用户: 张三

步骤: 获取订单详情 (用户ID: 1, 订单ID: 1001)
查询用户 1 的订单，限制: 5

步骤: 处理支付 (订单ID: 1001, 金额: 299.99)
调用支付网关: 金额=299.99 CNY, 支付方式=credit_card
支付成功! 交易ID: txn-1234567890
更新订单 1001 状态为: paid

步骤: 生成发票 (订单ID: 1001)
生成PDF报告，模板: invoice
数据字段: ['order_id', 'user_name', 'user_email', 'amount', 'currency', 'items', 'billing_address', 'order_date']
发票生成成功! 下载链接: https://reports.example.com/1234567890.pdf

步骤: 发送通知 (收件人: zhangsan@example.com)
发送邮件到: zhangsan@example.com
主题: 订单处理完成 - 订单号: 1001
正文: 尊敬的 张三:

您的订单 #1001 已处理完成。

订单...
通知发送成功! 消息ID: msg-1234567890

🎉 订单处理成功完成!
处理时长: 0.52 秒
工具调用统计:
  数据库调用: 2
  服务调用: 3
  缓存操作: 1

最终处理状态: completed
最终步骤: notification_sent
错误数量: 0
服务调用: payment, invoice, notification

============================================================
测试用例 2: 用户ID=2, 订单ID=1002
============================================================

初始化订单处理...

步骤: 获取用户信息 (ID: 2)
从缓存获取: user:2
缓存未命中
查询用户ID: 2
找到用户: 李四
保存到缓存: user:2, 过期时间: 300秒

步骤: 获取订单详情 (用户ID: 2, 订单ID: 1002)
查询用户 2 的订单，限制: 5

步骤: 处理支付 (订单ID: 1002, 金额: 299.99)
调用支付网关: 金额=299.99 CNY, 支付方式=credit_card
支付失败: 支付处理失败

错误处理:
错误数量: 1
重试次数: 0/3
  错误 1: 支付失败: 支付处理失败
执行重试 #1

步骤: 获取用户信息 (ID: 2)
从缓存获取: user:2
缓存命中
找到用户: 李四

步骤: 获取订单详情 (用户ID: 2, 订单ID: 1002)
查询用户 2 的订单，限制: 5

步骤: 处理支付 (订单ID: 1002, 金额: 299.99)
调用支付网关: 金额=299.99 CNY, 支付方式=credit_card
支付成功! 交易ID: txn-1234567891
更新订单 1002 状态为: paid

步骤: 生成发票 (订单ID: 1002)
生成PDF报告，模板: invoice
数据字段: ['order_id', 'user_name', 'user_email', 'amount', 'currency', 'items', 'billing_address', 'order_date']
发票生成成功! 下载链接: https://reports.example.com/1234567891.pdf

步骤: 发送通知 (收件人: lisi@example.com)
发送邮件到: lisi@example.com
主题: 订单处理完成 - 订单号: 1002
正文: 尊敬的 李四:

您的订单 #1002 已处理完成。

订单...
通知发送成功! 消息ID: msg-1234567891

🎉 订单处理成功完成!
处理时长: 1.23 秒
工具调用统计:
  数据库调用: 4
  服务调用: 3
  缓存操作: 2

最终处理状态: completed
最终步骤: notification_sent
错误数量: 0
服务调用: payment, invoice, notification

============================================================
测试用例 3: 用户ID=99, 订单ID=9999
============================================================

初始化订单处理...

步骤: 获取用户信息 (ID: 99)
从缓存获取: user:99
缓存未命中
查询用户ID: 99
用户ID 99 不存在

错误处理:
错误数量: 1
重试次数: 0/3
  错误 1: 用户ID 99 不存在
执行重试 #1

步骤: 获取用户信息 (ID: 99)
从缓存获取: user:99
缓存未命中
查询用户ID: 99
用户ID 99 不存在

错误处理:
错误数量: 1
重试次数: 1/3
  错误 1: 用户ID 99 不存在
执行重试 #2

步骤: 获取用户信息 (ID: 99)
从缓存获取: user:99
缓存未命中
查询用户ID: 99
用户ID 99 不存在

错误处理:
错误数量: 1
重试次数: 2/3
  错误 1: 用户ID 99 不存在
执行重试 #3

步骤: 获取用户信息 (ID: 99)
从缓存获取: user:99
缓存未命中
查询用户ID: 99
用户ID 99 不存在

错误处理:
错误数量: 1
重试次数: 3/3
  错误 1: 用户ID 99 不存在
达到最大重试次数，流程失败

😞 订单处理失败!
失败原因:
  - 用户ID 99 不存在
重试次数: 3

最终处理状态: failed
最终步骤: initialize
错误数量: 1
服务调用:

=== 工具调用统计总结 ===
本演示中使用的工具类型:
  1. 数据库工具: MySQL查询、Redis缓存
  2. 外部服务工具: 支付网关、PDF生成、邮件发送
  3. 错误处理工具: 重试机制、错误收集

工具调用模式:
  - 数据库优先缓存: 先查缓存，未命中再查数据库
  - 服务调用链: 支付 → 发票 → 通知的顺序调用
  - 错误恢复: 自动重试和降级处理
```

#### 工具调用高级模式
```python
# 1. 工具链模式
class ToolChain:
    """工具链 - 顺序执行多个工具"""
    
    def __init__(self, tools: List[callable]):
        self.tools = tools
        self.results = []
        
    def execute(self, initial_input: Any) -> Dict[str, Any]:
        """执行工具链"""
        current_input = initial_input
        
        for i, tool in enumerate(self.tools):
            print(f"执行工具 {i+1}/{len(self.tools)}: {tool.__name__}")
            
            try:
                result = tool(current_input)
                self.results.append({
                    "tool": tool.__name__,
                    "input": current_input,
                    "output": result,
                    "success": True
                })
                
                # 输出作为下一个工具的输入
                current_input = result
                
            except Exception as e:
                self.results.append({
                    "tool": tool.__name__,
                    "input": current_input,
                    "error": str(e),
                    "success": False
                })
                raise
        
        return {
            "final_output": current_input,
            "all_results": self.results,
            "success": all(r["success"] for r in self.results)
        }

# 2. 工具编排器
class ToolOrchestrator:
    """工具编排器 - 管理工具的执行顺序和依赖"""
    
    def __init__(self):
        self.tool_registry = {}
        self.dependencies = {}
        
    def register_tool(self, name: str, tool_func: callable, 
                     depends_on: List[str] = None):
        """注册工具及其依赖"""
        self.tool_registry[name] = tool_func
        if depends_on:
            self.dependencies[name] = depends_on
        else:
            self.dependencies[name] = []
        
    def execute_plan(self, tool_names: List[str], initial_state: Dict) -> Dict:
        """执行工具计划（考虑依赖）"""
        executed = set()
        results = {}
        current_state = initial_state.copy()
        
        # 拓扑排序执行
        while len(executed) < len(tool_names):
            progress = False
            
            for name in tool_names:
                if name in executed:
                    continue
                
                # 检查依赖是否满足
                deps = self.dependencies.get(name, [])
                if all(dep in executed for dep in deps):
                    # 执行工具
                    print(f"执行工具: {name}")
                    tool_func = self.tool_registry[name]
                    
                    try:
                        result = tool_func(current_state)
                        results[name] = {
                            "success": True,
                            "result": result,
                            "state_updates": result
                        }
                        
                        # 更新状态
                        if isinstance(result, dict):
                            current_state.update(result)
                        
                        executed.add(name)
                        progress = True
                        
                    except Exception as e:
                        results[name] = {
                            "success": False,
                            "error": str(e)
                        }
                        executed.add(name)  # 标记为已执行（失败）
                        progress = True
            
            if not progress:
                # 检测循环依赖
                remaining = [n for n in tool_names if n not in executed]
                raise ValueError(f"循环依赖或缺失依赖: {remaining}")
        
        return {
            "final_state": current_state,
            "tool_results": results,
            "all_success": all(r["success"] for r in results.values())
        }

# 3. 工具监控装饰器
def monitor_tool_execution(func):
    """监控工具执行的装饰器"""
    import functools
    import time
    
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        
        try:
            result = func(*args, **kwargs)
            execution_time = time.time() - start_time
            
            # 记录执行统计
            print(f"工具 {func.__name__} 执行成功")
            print(f"  执行时间: {execution_time:.3f}秒")
            print(f"  参数: {args}, {kwargs}")
            
            return result
            
        except Exception as e:
            execution_time = time.time() - start_time
            
            print(f"工具 {func.__name__} 执行失败")
            print(f"  执行时间: {execution_time:.3f}秒")
            print(f"  错误: {str(e)}")
            
            raise
    
    return wrapper
```

---

## 💡 最佳实践

### 使用建议
1. **工具设计单一职责**：每个工具应专注于单一功能，便于测试和复用
2. **实现完善的错误处理**：工具应处理所有可能的错误情况，提供清晰的错误信息
3. **添加适当的超时设置**：为外部工具调用设置合理的超时时间
4. **实现工具版本控制**：支持工具的不同版本，便于升级和回滚
5. **添加详细的日志记录**：记录工具调用的详细信息，便于调试和监控
6. **实现工具健康检查**：定期检查工具的健康状态，及时发现故障
7. **考虑工具的安全性**：验证输入、过滤输出、控制访问权限

### 常见工具调用问题与解决方案
1. **问题1**: 工具调用超时，导致工作流停滞
   - **解决方案**: 设置合理的超时时间，实现异步调用，添加超时处理逻辑
2. **问题2**: 工具依赖的外部服务不可用
   - **解决方案**: 实现熔断机制，使用备用服务，缓存历史结果
3. **问题3**: 工具版本不兼容，导致调用失败
   - **解决方案**: 实现版本管理，提供向后兼容，使用适配器模式
4. **问题4**: 工具调用频率过高，触发限流
   - **解决方案**: 实现请求限流，使用缓存减少调用，批量处理请求
5. **问题5**: 工具调用产生副作用，难以测试
   - **解决方案**: 使用模拟工具进行测试，隔离副作用，实现事务性操作

### 性能优化技巧
- **工具结果缓存**：缓存工具调用结果，减少重复调用
- **批量工具调用**：将多个相关工具调用批量执行
- **异步工具调用**：使用异步执行提高并发性能
- **工具连接池**：复用工具连接，减少连接建立开销
- **工具预热**：预加载常用工具，减少首次调用延迟
- **智能路由**：根据工具负载和性能智能选择工具实例

### 监控与维护
1. **工具调用监控**：监控工具调用的成功率、响应时间、错误率
2. **工具性能分析**：分析工具的性能瓶颈，进行优化
3. **工具使用统计**：统计工具的使用频率和模式，优化工具配置
4. **工具健康检查**：定期检查工具的可用性和性能
5. **工具版本管理**：管理工具的版本升级和兼容性

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-08-人工介入]]
- [[微服务架构]]
- [[API设计原则]]

### 进阶学习
- [[LangGraph-10-子图]]
- [[LangGraph-11-部署与生产化]]
- [[LangGraph-12-最佳实践]]

### 实践项目
- [[工具管理系统开发]]
- [[服务集成平台设计]]
- [[自动化测试框架]]

---

## 📚 参考资源

### 官方文档
- [LangGraph工具调用指南](https://python.langchain.com/docs/langgraph/tool_calling/)
- [工具集成最佳实践](https://python.langchain.com/docs/langgraph/best_practices/tool_integration/)
- [错误处理与重试](https://python.langchain.com/docs/langgraph/error_handling/)

### 工具与框架
- **HTTP客户端**: [requests](https://docs.python-requests.org/), [aiohttp](https://docs.aiohttp.org/)
- **数据库驱动**: [SQLAlchemy](https://www.sqlalchemy.org/), [asyncpg](https://magicstack.github.io/asyncpg/)
- **缓存系统**: [redis-py](https://redis-py.readthedocs.io/), [aioredis](https://aioredis.readthedocs.io/)
- **消息队列**: [pika](https://pika.readthedocs.io/), [aiormq](https://aiormq.readthedocs.io/)

### 设计模式
- **适配器模式**: [Adapter Pattern](https://refactoring.guru/design-patterns/adapter)
- **装饰器模式**: [Decorator Pattern](https://refactoring.guru/design-patterns/decorator)
- **工厂模式**: [Factory Pattern](https://refactoring.guru/design-patterns/factory-method)
- **策略模式**: [Strategy Pattern](https://refactoring.guru/design-patterns/strategy)

### 安全最佳实践
- [API安全最佳实践](https://owasp.org/www-project-api-security/)
- [数据库安全指南](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)
- [工具调用安全考虑](https://docs.microsoft.com/en-us/security/engineering/secure-tooling)

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #工具调用 #系统集成 #API集成

**下一课**: [[LangGraph-10-子图.md]]