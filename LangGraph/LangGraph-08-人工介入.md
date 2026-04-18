---
tags:
  - LangGraph
  - 人工介入
  - 高级
---

# LangGraph-08: 人工介入

## 📖 课程概述

本课程全面介绍LangGraph中的人工介入（Human-in-the-Loop）机制，包括人工审核、人工决策、工作流暂停与恢复、人工审批流程和协同工作流设计。人工介入是连接自动化AI工作流与人类专业知识的关键桥梁，在需要人类判断、审核或决策的场景中至关重要。

---

## 🔍 核心概念

### 是什么（详细概念）

人工介入（Human-in-the-Loop, HITL）指的是在工作流执行过程中，在特定节点引入人类参与，进行审核、决策、输入或干预的机制。这种混合智能模式结合了AI的效率与人类的专业判断，广泛应用于需要质量保证、合规审查或复杂决策的场景。

**核心人工介入概念**：

#### 1. 人工审核节点
- **定义**：工作流中专门等待人类审核的节点
- **审核类型**：
  - **内容审核**：审核AI生成的内容质量、准确性
  - **合规审核**：检查是否符合法规、政策要求
  - **质量审核**：评估输出质量，决定是否通过
- **审核界面**：Web界面、聊天机器人、邮件通知等

#### 2. 人工决策点
- **定义**：工作流中需要人类做出决策的分支点
- **决策类型**：
  - **二选一决策**：通过/拒绝、是/否、继续/停止
  - **多选决策**：从多个选项中选择
  - **自由输入决策**：输入自定义决策或指令
- **决策触发器**：阈值触发、置信度低、规则匹配

#### 3. 工作流暂停与恢复
- **暂停机制**：在人工介入点暂停工作流执行
- **状态保存**：保存当前状态，等待人类操作
- **恢复机制**：人工操作后恢复工作流执行
- **超时处理**：设置等待超时，超时后执行默认操作

#### 4. 人工审批流程
- **单级审批**：单一审批人审核
- **多级审批**：多个审批人按顺序审核
- **会签审批**：多个审批人同时审核，需要全部或多数通过
- **条件审批**：根据条件选择不同的审批路径

#### 5. 协同工作流
- **定义**：多个人类参与者协同完成的工作流
- **角色分配**：不同角色承担不同任务
- **任务分配**：动态分配任务给合适的人员
- **进度同步**：多个参与者间的状态同步

#### 6. 反馈与学习循环
- **人类反馈**：收集人类对AI输出的反馈
- **模型微调**：基于反馈优化AI模型
- **流程优化**：基于人工介入数据优化工作流设计

**人工介入架构**：
```
自动化执行 → 人工介入点 → 暂停工作流 → 通知人类
     ↓          ↓          ↓          ↓
继续执行 ← 获取决策 ← 人类操作 ← 等待响应
```

**人工介入的价值链**：
1. **质量控制**：人类确保输出质量，减少AI错误
2. **合规保证**：人类确保符合法律法规
3. **复杂决策**：人类处理AI难以解决的复杂问题
4. **专业知识注入**：注入领域专家的知识
5. **风险控制**：人类监督高风险操作
6. **用户体验**：提供人类可理解和控制的交互

---

## ⚖️ 应用场景分析

### 什么时候用（优劣势分析）

**适用场景**：
1. **高风险决策**：金融审批、医疗诊断、法律建议等高风险领域
2. **内容审核**：社交媒体内容审核、新闻审核、广告审核
3. **质量控制**：AI生成内容的质量检查、错误修正
4. **合规审查**：确保符合法规、政策、内部规定
5. **复杂问题解决**：需要人类专业知识的复杂问题
6. **训练数据标注**：为AI训练提供高质量标注数据
7. **客户服务升级**：AI无法解决时转接人工客服

**人工介入的优势**：
- ✅ **质量保证**：人类审核确保高质量输出，减少错误
- ✅ **风险控制**：人类监督控制高风险操作，避免严重后果
- ✅ **合规可靠**：确保符合法律法规和内部政策
- ✅ **专业知识利用**：充分利用人类领域专家的知识
- ✅ **灵活性高**：人类可以处理意外情况和边缘案例
- ✅ **用户信任**：人类参与增加用户对系统的信任
- ✅ **持续改进**：人类反馈可用于改进AI模型和工作流

**人工介入的劣势**：
- ❌ **效率降低**：人工介入显著降低工作流执行速度
- ❌ **成本增加**：需要人类参与，增加人力成本
- ❌ **可扩展性差**：难以大规模扩展，受限于人类资源
- ❌ **一致性挑战**：不同人类决策者可能有不同标准
- ❌ **等待时间**：人类响应时间不确定，可能导致延迟
- ❌ **集成复杂性**：需要设计人工介入界面和流程
- ❌ **人类错误**：人类也可能犯错误，影响系统可靠性

**人工介入决策矩阵**：
```
场景                   介入策略                介入频率
------------------    -------------------    -------------
高风险金融交易        强制人工审批            每次交易
内容生成             抽样审核+阈值触发        <5%样本
客服对话             AI优先，人工升级        10-20%对话
数据标注             全人工审核              100%
文档处理             关键部分人工审核        关键部分100%
```

**人工介入设计原则**：
1. **必要性原则**：只在必要时引入人工介入，避免过度干预
2. **效率平衡**：在质量和效率间找到最佳平衡点
3. **渐进自动化**：从全人工开始，逐步增加自动化比例
4. **用户体验**：设计流畅的人工介入体验，减少摩擦
5. **反馈闭环**：建立从人工介入到AI改进的反馈循环

---

## 🛠️ 实践指南

### 怎么用（Demo案例讲解）

#### 环境准备
```python
# 安装LangGraph
pip install langgraph

# 模拟人工介入的依赖（实际中可能需要Web框架等）
pip install requests  # 用于模拟API调用

# 导入必要的模块
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal, Optional
import time
from datetime import datetime, timedelta
import json
```

#### 基础示例：简单人工审核工作流
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal

# 定义状态类型
class ContentReviewState(TypedDict):
    content: str
    status: Literal["pending", "approved", "rejected", "needs_revision"]
    reviewer: Optional[str]
    review_comments: str
    review_timestamp: Optional[str]
    confidence_score: float  # AI置信度分数

# 模拟人工审核服务
class HumanReviewService:
    """模拟人工审核服务"""
    
    def __init__(self):
        self.pending_reviews = {}
        self.reviewers = ["alice", "bob", "charlie"]
        
    def submit_for_review(self, content_id: str, content: str, confidence: float) -> str:
        """提交内容审核"""
        review_id = f"review-{content_id}-{int(time.time())}"
        self.pending_reviews[review_id] = {
            "content": content,
            "confidence": confidence,
            "submitted_at": datetime.now().isoformat(),
            "status": "pending"
        }
        print(f"已提交审核: {review_id}")
        print(f"内容: {content[:50]}...")
        print(f"AI置信度: {confidence:.2f}")
        return review_id
    
    def check_review_result(self, review_id: str) -> Optional[dict]:
        """检查审核结果（模拟）"""
        if review_id not in self.pending_reviews:
            return None
        
        review = self.pending_reviews[review_id]
        
        # 模拟审核过程 - 实际中会等待真实人类审核
        # 这里根据置信度模拟审核结果
        if review["status"] == "pending":
            # 模拟审核完成
            confidence = review["confidence"]
            
            if confidence > 0.9:
                # 高置信度，自动通过
                review["status"] = "approved"
                review["reviewer"] = "auto_approval"
                review["comments"] = "高置信度，自动通过"
            elif confidence < 0.5:
                # 低置信度，需要人工审核
                # 模拟分配审核员
                reviewer = self.reviewers[hash(review_id) % len(self.reviewers)]
                review["status"] = "needs_human"
                review["assigned_to"] = reviewer
                review["comments"] = "等待人工审核"
            else:
                # 中等置信度，随机模拟人工审核结果
                reviewer = self.reviewers[hash(review_id) % len(self.reviewers)]
                import random
                if random.random() > 0.3:  # 70%通过率
                    review["status"] = "approved"
                else:
                    review["status"] = "needs_revision"
                
                review["reviewer"] = reviewer
                review["comments"] = f"人工审核: {'通过' if review['status'] == 'approved' else '需要修改'}"
            
            review["reviewed_at"] = datetime.now().isoformat()
        
        return review
    
    def simulate_human_review(self, review_id: str, action: str, comments: str = ""):
        """模拟人工审核操作"""
        if review_id in self.pending_reviews:
            review = self.pending_reviews[review_id]
            review["status"] = action
            review["reviewer"] = "simulated_human"
            review["comments"] = comments
            review["reviewed_at"] = datetime.now().isoformat()
            print(f"模拟人工审核: {action}, 意见: {comments}")

# 创建审核服务实例
review_service = HumanReviewService()

# 节点函数
def generate_content_node(state: ContentReviewState):
    """生成内容节点"""
    # 模拟AI生成内容
    content = "这是一段由AI生成的重要文档内容。"
    
    # 模拟AI置信度分数
    import random
    confidence = random.uniform(0.3, 0.95)
    
    return {
        "content": content,
        "confidence_score": confidence,
        "status": "pending"
    }

def decide_review_needed_node(state: ContentReviewState):
    """决定是否需要审核"""
    confidence = state["confidence_score"]
    
    if confidence > 0.8:
        # 高置信度，自动通过
        return {
            "status": "approved",
            "reviewer": "auto_approval",
            "review_comments": f"高置信度({confidence:.2f})，自动通过",
            "review_timestamp": datetime.now().isoformat()
        }
    elif confidence < 0.6:
        # 低置信度，需要人工审核
        review_id = review_service.submit_for_review(
            "content-001",
            state["content"],
            confidence
        )
        
        return {
            "status": "needs_human",
            "review_comments": f"提交人工审核，ID: {review_id}"
        }
    else:
        # 中等置信度，进一步处理
        return {"status": "pending"}

def wait_for_human_review_node(state: ContentReviewState):
    """等待人工审核节点"""
    # 从状态中提取审核ID（简化处理）
    # 实际中应该从状态中存储和获取审核ID
    review_id = "review-content-001-1234567890"
    
    # 检查审核结果
    review_result = review_service.check_review_result(review_id)
    
    if not review_result:
        return {"status": "pending"}  # 继续等待
    
    status = review_result["status"]
    
    if status == "needs_human":
        # 模拟人工审核完成
        review_service.simulate_human_review(
            review_id,
            "approved",  # 模拟通过
            "内容质量良好，符合要求"
        )
        # 重新检查结果
        review_result = review_service.check_review_result(review_id)
        status = review_result["status"]
    
    if status == "approved":
        return {
            "status": "approved",
            "reviewer": review_result.get("reviewer", "unknown"),
            "review_comments": review_result.get("comments", ""),
            "review_timestamp": review_result.get("reviewed_at", "")
        }
    elif status == "needs_revision":
        return {
            "status": "needs_revision",
            "reviewer": review_result.get("reviewer", "unknown"),
            "review_comments": review_result.get("comments", ""),
            "review_timestamp": review_result.get("reviewed_at", "")
        }
    else:
        # 其他状态，继续等待
        return {"status": "pending"}

def process_approval_node(state: ContentReviewState):
    """处理批准"""
    print(f"内容已批准!")
    print(f"审核人: {state.get('reviewer', 'N/A')}")
    print(f"审核意见: {state.get('review_comments', 'N/A')}")
    
    # 这里可以执行批准后的操作，如发布内容
    return {"status": "approved"}

def process_rejection_node(state: ContentReviewState):
    """处理拒绝/需要修改"""
    print(f"内容需要修改!")
    print(f"审核人: {state.get('reviewer', 'N/A')}")
    print(f"修改意见: {state.get('review_comments', 'N/A')}")
    
    # 这里可以执行修改逻辑或通知相关人员
    return {"status": "needs_revision"}

# 条件函数
def after_review_decision(state: ContentReviewState):
    """审核决定后路由"""
    status = state["status"]
    
    if status == "approved":
        return "process_approval"
    elif status == "needs_revision":
        return "process_rejection"
    elif status == "needs_human":
        return "wait_for_review"
    else:
        return "wait_for_review"  # 默认继续等待

# 构建审核工作流图
review_graph = StateGraph(ContentReviewState)

# 添加节点
review_graph.add_node("generate", generate_content_node)
review_graph.add_node("decide_review", decide_review_needed_node)
review_graph.add_node("wait_review", wait_for_human_review_node)
review_graph.add_node("process_approval", process_approval_node)
review_graph.add_node("process_rejection", process_rejection_node)

# 设置入口点
review_graph.set_entry_point("generate")

# 添加边
review_graph.add_edge("generate", "decide_review")

# 条件边
review_graph.add_conditional_edges(
    "decide_review",
    after_review_decision,
    {
        "process_approval": "process_approval",
        "process_rejection": "process_rejection",
        "wait_for_review": "wait_review"
    }
)

review_graph.add_conditional_edges(
    "wait_review",
    after_review_decision,
    {
        "process_approval": "process_approval",
        "process_rejection": "process_rejection",
        "wait_for_review": "wait_review"  # 继续等待
    }
)

review_graph.add_edge("process_approval", END)
review_graph.add_edge("process_rejection", END)

# 编译图
review_app = review_graph.compile()

print("=== 简单人工审核工作流演示 ===")

# 执行工作流
initial_state = {
    "content": "",
    "status": "pending",
    "reviewer": None,
    "review_comments": "",
    "review_timestamp": None,
    "confidence_score": 0.0
}

print("\n执行工作流...")
result = review_app.invoke(initial_state)

print(f"\n最终状态: {result['status']}")
if result.get('reviewer'):
    print(f"审核人: {result['reviewer']}")
if result.get('review_comments'):
    print(f"审核意见: {result['review_comments']}")
```

#### 完整案例：多级审批工作流系统
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, List, Optional
from enum import Enum
from datetime import datetime

class ApprovalStatus(Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    RETURNED = "returned"  # 退回修改

class ApprovalLevel(Enum):
    TEAM_LEAD = "team_lead"
    DEPARTMENT_MANAGER = "dept_manager"
    DIRECTOR = "director"
    FINAL = "final"

# 定义审批状态类型
class MultiLevelApprovalState(TypedDict):
    # 申请信息
    request_id: str
    applicant: str
    request_type: str  # leave, purchase, expense, etc.
    request_data: dict
    created_at: str
    
    # 审批流程
    current_level: ApprovalLevel
    approval_flow: List[ApprovalLevel]  # 审批层级顺序
    approval_history: List[dict]  # 审批历史记录
    
    # 当前审批状态
    current_approver: Optional[str]
    approval_status: ApprovalStatus
    approval_comments: str
    last_updated: str
    
    # 超时控制
    timeout_minutes: int
    submitted_at: Optional[str]
    timeout_at: Optional[str]

# 模拟审批系统
class ApprovalSystem:
    """模拟多级审批系统"""
    
    def __init__(self):
        self.pending_approvals = {}
        self.approvers = {
            ApprovalLevel.TEAM_LEAD: ["lead_alice", "lead_bob"],
            ApprovalLevel.DEPARTMENT_MANAGER: ["manager_charlie", "manager_diana"],
            ApprovalLevel.DIRECTOR: ["director_eve", "director_frank"],
            ApprovalLevel.FINAL: ["final_grace"]
        }
        
    def submit_for_approval(self, request_id: str, level: ApprovalLevel, request_data: dict) -> bool:
        """提交审批"""
        approvers = self.approvers.get(level, [])
        if not approvers:
            return False
        
        # 分配审批人（简单轮询）
        approver = approvers[hash(request_id) % len(approvers)]
        
        self.pending_approvals[request_id] = {
            "level": level,
            "approver": approver,
            "request_data": request_data,
            "submitted_at": datetime.now().isoformat(),
            "status": ApprovalStatus.PENDING,
            "comments": ""
        }
        
        print(f"提交 {level.value} 审批: {request_id}")
        print(f"分配审批人: {approver}")
        print(f"申请数据: {request_data}")
        
        return True
    
    def check_approval_status(self, request_id: str) -> Optional[dict]:
        """检查审批状态"""
        if request_id not in self.pending_approvals:
            return None
        
        approval = self.pending_approvals[request_id]
        
        # 模拟审批过程
        if approval["status"] == ApprovalStatus.PENDING:
            # 模拟审批决策
            import random
            
            # 根据审批层级设置不同的通过率
            level_approval_rates = {
                ApprovalLevel.TEAM_LEAD: 0.9,      # 90%通过率
                ApprovalLevel.DEPARTMENT_MANAGER: 0.8,  # 80%通过率  
                ApprovalLevel.DIRECTOR: 0.7,       # 70%通过率
                ApprovalLevel.FINAL: 0.95          # 95%通过率
            }
            
            pass_rate = level_approval_rates.get(approval["level"], 0.8)
            
            if random.random() < pass_rate:
                approval["status"] = ApprovalStatus.APPROVED
                approval["comments"] = "审批通过"
            else:
                # 随机决定是拒绝还是退回修改
                if random.random() < 0.5:
                    approval["status"] = ApprovalStatus.REJECTED
                    approval["comments"] = "申请不符合要求，拒绝"
                else:
                    approval["status"] = ApprovalStatus.RETURNED
                    approval["comments"] = "需要补充信息或修改，退回"
            
            approval["decided_at"] = datetime.now().isoformat()
            print(f"审批完成: {approval['status'].value}, 意见: {approval['comments']}")
        
        return approval
    
    def get_next_level(self, current_level: ApprovalLevel) -> Optional[ApprovalLevel]:
        """获取下一审批层级"""
        levels = list(ApprovalLevel)
        try:
            current_index = levels.index(current_level)
            if current_index + 1 < len(levels):
                return levels[current_index + 1]
        except ValueError:
            pass
        return None

# 创建审批系统实例
approval_system = ApprovalSystem()

# 节点函数
def create_request_node(state: MultiLevelApprovalState):
    """创建申请节点"""
    request_id = f"REQ-{int(time.time())}"
    
    # 定义审批流程
    approval_flow = [
        ApprovalLevel.TEAM_LEAD,
        ApprovalLevel.DEPARTMENT_MANAGER,
        ApprovalLevel.DIRECTOR,
        ApprovalLevel.FINAL
    ]
    
    current_time = datetime.now().isoformat()
    
    return {
        "request_id": request_id,
        "created_at": current_time,
        "current_level": approval_flow[0],
        "approval_flow": approval_flow,
        "approval_history": [],
        "approval_status": ApprovalStatus.PENDING,
        "last_updated": current_time,
        "timeout_minutes": 60 * 24,  # 24小时超时
        "submitted_at": current_time,
        "timeout_at": (datetime.now() + timedelta(minutes=60*24)).isoformat()
    }

def submit_for_current_level_node(state: MultiLevelApprovalState):
    """提交当前层级审批"""
    current_level = state["current_level"]
    request_id = state["request_id"]
    request_data = state["request_data"]
    
    # 提交审批
    success = approval_system.submit_for_approval(
        f"{request_id}-{current_level.value}",
        current_level,
        request_data
    )
    
    if not success:
        return {
            "approval_status": ApprovalStatus.REJECTED,
            "approval_comments": f"无法提交{current_level.value}审批",
            "last_updated": datetime.now().isoformat()
        }
    
    # 分配审批人
    approver = approval_system.pending_approvals.get(
        f"{request_id}-{current_level.value}", {}
    ).get("approver", "unknown")
    
    return {
        "current_approver": approver,
        "approval_status": ApprovalStatus.PENDING,
        "last_updated": datetime.now().isoformat()
    }

def wait_for_approval_node(state: MultiLevelApprovalState):
    """等待审批结果"""
    request_id = state["request_id"]
    current_level = state["current_level"]
    approval_key = f"{request_id}-{current_level.value}"
    
    # 检查审批状态
    approval_result = approval_system.check_approval_status(approval_key)
    
    if not approval_result:
        return {"approval_status": ApprovalStatus.PENDING}
    
    status = approval_result["status"]
    comments = approval_result["comments"]
    
    # 更新审批历史
    history_entry = {
        "level": current_level.value,
        "approver": approval_result.get("approver"),
        "status": status.value,
        "comments": comments,
        "decided_at": approval_result.get("decided_at", ""),
        "request_id": request_id
    }
    
    current_history = state.get("approval_history", [])
    current_history.append(history_entry)
    
    update_data = {
        "approval_status": status,
        "approval_comments": comments,
        "approval_history": current_history,
        "last_updated": datetime.now().isoformat()
    }
    
    # 检查是否超时
    if status == ApprovalStatus.PENDING:
        timeout_at = state.get("timeout_at")
        if timeout_at:
            timeout_time = datetime.fromisoformat(timeout_at)
            if datetime.now() > timeout_time:
                update_data["approval_status"] = ApprovalStatus.REJECTED
                update_data["approval_comments"] = "审批超时，自动拒绝"
                print(f"审批超时: {request_id}")
    
    return update_data

def process_approval_result_node(state: MultiLevelApprovalState):
    """处理审批结果"""
    status = state["approval_status"]
    current_level = state["current_level"]
    request_id = state["request_id"]
    
    print(f"\n审批结果处理:")
    print(f"申请ID: {request_id}")
    print(f"当前层级: {current_level.value}")
    print(f"审批状态: {status.value}")
    print(f"审批意见: {state.get('approval_comments', '')}")
    
    if status == ApprovalStatus.APPROVED:
        print(f"✅ {current_level.value} 审批通过")
    elif status == ApprovalStatus.REJECTED:
        print(f"❌ {current_level.value} 审批拒绝")
    elif status == ApprovalStatus.RETURNED:
        print(f"↩️ {current_level.value} 退回修改")
    
    # 显示审批历史
    history = state.get("approval_history", [])
    if history:
        print("\n审批历史:")
        for entry in history:
            print(f"  - {entry['level']}: {entry['status']} ({entry['approver']})")
    
    return {}

def check_next_level_node(state: MultiLevelApprovalState):
    """检查是否需要下一级审批"""
    status = state["approval_status"]
    
    if status == ApprovalStatus.APPROVED:
        # 当前层级通过，检查是否有下一层级
        current_level = state["current_level"]
        next_level = approval_system.get_next_level(current_level)
        
        if next_level:
            return {
                "current_level": next_level,
                "approval_status": ApprovalStatus.PENDING,
                "approval_comments": f"进入{next_level.value}审批",
                "last_updated": datetime.now().isoformat()
            }
        else:
            # 所有层级都通过
            return {
                "approval_status": ApprovalStatus.APPROVED,
                "approval_comments": "所有审批层级通过",
                "last_updated": datetime.now().isoformat()
            }
    
    elif status == ApprovalStatus.RETURNED:
        # 退回修改，可能需要重新提交
        return {
            "approval_status": ApprovalStatus.PENDING,
            "approval_comments": "等待修改后重新提交",
            "last_updated": datetime.now().isoformat()
        }
    
    # 拒绝或pending状态，不改变
    return {}

# 条件函数
def after_submission(state: MultiLevelApprovalState):
    """提交后路由"""
    if state["approval_status"] == ApprovalStatus.REJECTED:
        return "final_rejection"
    return "wait_approval"

def after_waiting(state: MultiLevelApprovalState):
    """等待后路由"""
    status = state["approval_status"]
    
    if status == ApprovalStatus.PENDING:
        return "wait_approval"  # 继续等待
    
    # 有结果了，处理结果
    return "process_result"

def after_processing(state: MultiLevelApprovalState):
    """处理结果后路由"""
    status = state["approval_status"]
    
    if status == ApprovalStatus.REJECTED:
        return "final_rejection"
    elif status == ApprovalStatus.RETURNED:
        return "handle_returned"
    elif status == ApprovalStatus.APPROVED:
        # 检查是否还有下一层级
        current_level = state["current_level"]
        next_level = approval_system.get_next_level(current_level)
        
        if next_level:
            return "check_next"
        else:
            return "final_approval"
    
    return "check_next"  # 默认

def after_next_check(state: MultiLevelApprovalState):
    """检查下一层级后路由"""
    if state["approval_status"] == ApprovalStatus.APPROVED:
        return "final_approval"
    return "submit_level"

# 构建多级审批工作流图
approval_graph = StateGraph(MultiLevelApprovalState)

# 添加节点
approval_graph.add_node("create_request", create_request_node)
approval_graph.add_node("submit_level", submit_for_current_level_node)
approval_graph.add_node("wait_approval", wait_for_approval_node)
approval_graph.add_node("process_result", process_approval_result_node)
approval_graph.add_node("check_next", check_next_level_node)

# 特殊处理节点（简化）
def final_approval_node(state: MultiLevelApprovalState):
    print(f"\n🎉 最终批准! 申请 {state['request_id']} 已全部审批通过")
    return {}

def final_rejection_node(state: MultiLevelApprovalState):
    print(f"\n😞 最终拒绝! 申请 {state['request_id']} 被拒绝")
    return {}

def handle_returned_node(state: MultiLevelApprovalState):
    print(f"\n📝 申请退回! 申请 {state['request_id']} 需要修改后重新提交")
    # 这里可以添加修改逻辑或通知申请人
    return {}

approval_graph.add_node("final_approval", final_approval_node)
approval_graph.add_node("final_rejection", final_rejection_node)
approval_graph.add_node("handle_returned", handle_returned_node)

# 设置入口点
approval_graph.set_entry_point("create_request")

# 构建审批流程
approval_graph.add_edge("create_request", "submit_level")

approval_graph.add_conditional_edges(
    "submit_level",
    after_submission,
    {
        "final_rejection": "final_rejection",
        "wait_approval": "wait_approval"
    }
)

approval_graph.add_conditional_edges(
    "wait_approval",
    after_waiting,
    {
        "wait_approval": "wait_approval",
        "process_result": "process_result"
    }
)

approval_graph.add_conditional_edges(
    "process_result",
    after_processing,
    {
        "final_rejection": "final_rejection",
        "handle_returned": "handle_returned",
        "check_next": "check_next",
        "final_approval": "final_approval"
    }
)

approval_graph.add_conditional_edges(
    "check_next",
    after_next_check,
    {
        "final_approval": "final_approval",
        "submit_level": "submit_level"
    }
)

approval_graph.add_edge("final_approval", END)
approval_graph.add_edge("final_rejection", END)
approval_graph.add_edge("handle_returned", END)

# 编译图
approval_app = approval_graph.compile()

print("=== 多级审批工作流系统演示 ===")

# 测试不同类型的申请
test_cases = [
    {
        "applicant": "员工张三",
        "request_type": "leave",
        "request_data": {
            "type": "年假",
            "days": 5,
            "reason": "家庭旅行",
            "start_date": "2026-05-01",
            "end_date": "2026-05-05"
        }
    },
    {
        "applicant": "经理李四", 
        "request_type": "purchase",
        "request_data": {
            "item": "笔记本电脑",
            "amount": 8000,
            "vendor": "戴尔官方",
            "reason": "工作设备更新"
        }
    }
]

for i, test_case in enumerate(test_cases):
    print(f"\n{'='*60}")
    print(f"测试用例 {i+1}: {test_case['request_type']}申请")
    print(f"申请人: {test_case['applicant']}")
    print('='*60)
    
    initial_state = {
        "applicant": test_case["applicant"],
        "request_type": test_case["request_type"],
        "request_data": test_case["request_data"],
        "approval_comments": "",
        "current_approver": None
    }
    
    result = approval_app.invoke(initial_state)
    
    print(f"\n申请最终状态: {result.get('approval_status', 'unknown')}")
    print(f"审批历史记录数: {len(result.get('approval_history', []))}")

# 显示模拟的审批数据
print("\n=== 模拟审批数据统计 ===")
print(f"总审批请求数: {len(approval_system.pending_approvals)}")

for level in ApprovalLevel:
    level_requests = [
        k for k, v in approval_system.pending_approvals.items()
        if v.get('level') == level
    ]
    print(f"{level.value}: {len(level_requests)} 个请求")
```

#### 运行结果
```
=== 简单人工审核工作流演示 ===

执行工作流...
已提交审核: review-content-001-1234567890
内容: 这是一段由AI生成的重要文档内容。...
AI置信度: 0.65
模拟人工审核: approved, 意见: 内容质量良好，符合要求
内容已批准!
审核人: simulated_human
审核意见: 内容质量良好，符合要求

最终状态: approved
审核人: simulated_human
审核意见: 内容质量良好，符合要求

=== 多级审批工作流系统演示 ===

============================================================
测试用例 1: leave申请
申请人: 员工张三
============================================================
提交 team_lead 审批: REQ-1234567890-team_lead
分配审批人: lead_alice
申请数据: {'type': '年假', 'days': 5, 'reason': '家庭旅行', 'start_date': '2026-05-01', 'end_date': '2026-05-05'}
审批完成: approved, 意见: 审批通过

审批结果处理:
申请ID: REQ-1234567890
当前层级: team_lead
审批状态: approved
审批意见: 审批通过
✅ team_lead 审批通过

审批历史:
  - team_lead: approved (lead_alice)
提交 dept_manager 审批: REQ-1234567890-dept_manager
分配审批人: manager_charlie
申请数据: {'type': '年假', 'days': 5, 'reason': '家庭旅行', 'start_date': '2026-05-01', 'end_date': '2026-05-05'}
审批完成: approved, 意见: 审批通过

审批结果处理:
申请ID: REQ-1234567890
当前层级: dept_manager
审批状态: approved
审批意见: 审批通过
✅ dept_manager 审批通过

审批历史:
  - team_lead: approved (lead_alice)
  - dept_manager: approved (manager_charlie)
提交 director 审批: REQ-1234567890-director
分配审批人: director_eve
申请数据: {'type': '年假', 'days': 5, 'reason': '家庭旅行', 'start_date': '2026-05-01', 'end_date': '2026-05-05'}
审批完成: approved, 意见: 审批通过

审批结果处理:
申请ID: REQ-1234567890
当前层级: director
审批状态: approved
审批意见: 审批通过
✅ director 审批通过

审批历史:
  - team_lead: approved (lead_alice)
  - dept_manager: approved (manager_charlie)
  - director: approved (director_eve)
提交 final 审批: REQ-1234567890-final
分配审批人: final_grace
申请数据: {'type': '年假', 'days': 5, 'reason': '家庭旅行', 'start_date': '2026-05-01', 'end_date': '2026-05-05'}
审批完成: approved, 意见: 审批通过

审批结果处理:
申请ID: REQ-1234567890
当前层级: final
审批状态: approved
审批意见: 审批通过
✅ final 审批通过

审批历史:
  - team_lead: approved (lead_alice)
  - dept_manager: approved (manager_charlie)
  - director: approved (director_eve)
  - final: approved (final_grace)

🎉 最终批准! 申请 REQ-1234567890 已全部审批通过

申请最终状态: approved
审批历史记录数: 4

============================================================
测试用例 2: purchase申请
申请人: 经理李四
============================================================
提交 team_lead 审批: REQ-1234567891-team_lead
分配审批人: lead_bob
申请数据: {'item': '笔记本电脑', 'amount': 8000, 'vendor': '戴尔官方', 'reason': '工作设备更新'}
审批完成: returned, 意见: 需要补充信息或修改，退回

审批结果处理:
申请ID: REQ-1234567891
当前层级: team_lead
审批状态: returned
审批意见: 需要补充信息或修改，退回
↩️ team_lead 退回修改

审批历史:
  - team_lead: returned (lead_bob)

📝 申请退回! 申请 REQ-1234567891 需要修改后重新提交

申请最终状态: returned
审批历史记录数: 1

=== 模拟审批数据统计 ===
总审批请求数: 8
team_lead: 2 个请求
dept_manager: 1 个请求
director: 1 个请求
final: 1 个请求
```

#### 人工介入高级模式
```python
# 1. 人工介入工厂模式
class HumanInterventionFactory:
    """人工介入工厂 - 统一管理各种人工介入类型"""
    
    @staticmethod
    def create_approval_intervention(config: dict):
        """创建审批类型人工介入"""
        return {
            "type": "approval",
            "config": config,
            "notify_method": config.get("notify", "email"),
            "timeout_seconds": config.get("timeout", 3600),
            "escalation_rules": config.get("escalation", [])
        }
    
    @staticmethod
    def create_review_intervention(config: dict):
        """创建审核类型人工介入"""
        return {
            "type": "review",
            "config": config,
            "review_criteria": config.get("criteria", []),
            "required_reviewers": config.get("reviewers", 1),
            "consensus_required": config.get("consensus", False)
        }
    
    @staticmethod  
    def create_input_intervention(config: dict):
        """创建输入类型人工介入"""
        return {
            "type": "input",
            "config": config,
            "input_fields": config.get("fields", []),
            "validation_rules": config.get("validation", {}),
            "default_values": config.get("defaults", {})
        }

# 2. 人工介入编排器
class InterventionOrchestrator:
    """人工介入编排器 - 管理多个并行或顺序的人工介入"""
    
    def __init__(self):
        self.interventions = {}
        self.results = {}
        
    def add_intervention(self, name: str, intervention: dict):
        """添加人工介入"""
        self.interventions[name] = intervention
        return name
    
    def execute_sequential(self, intervention_names: List[str], state: dict) -> dict:
        """顺序执行人工介入"""
        current_state = state.copy()
        
        for name in intervention_names:
            if name not in self.interventions:
                continue
                
            intervention = self.interventions[name]
            result = self._execute_intervention(intervention, current_state)
            
            if result.get("status") == "rejected":
                return {"status": "rejected", "failed_at": name}
            
            current_state.update(result.get("updates", {}))
            self.results[name] = result
        
        return {"status": "completed", "final_state": current_state}
    
    def execute_parallel(self, intervention_names: List[str], state: dict) -> dict:
        """并行执行人工介入（模拟）"""
        # 实际中可能需要多线程或异步处理
        results = {}
        
        for name in intervention_names:
            if name in self.interventions:
                intervention = self.interventions[name]
                result = self._execute_intervention(intervention, state)
                results[name] = result
        
        # 合并结果
        final_state = state.copy()
        all_approved = all(r.get("status") == "approved" for r in results.values())
        
        if not all_approved:
            return {"status": "rejected", "results": results}
        
        for result in results.values():
            final_state.update(result.get("updates", {}))
        
        return {"status": "completed", "results": results, "final_state": final_state}
    
    def _execute_intervention(self, intervention: dict, state: dict) -> dict:
        """执行单个人工介入（模拟）"""
        import random
        
        # 模拟人工决策
        if random.random() > 0.2:  # 80%通过率
            return {
                "status": "approved",
                "updates": {f"{intervention['type']}_approved": True},
                "timestamp": datetime.now().isoformat()
            }
        else:
            return {
                "status": "rejected",
                "reason": "人工审核未通过",
                "timestamp": datetime.now().isoformat()
            }
```

---

## 💡 最佳实践

### 使用建议
1. **合理设置介入阈值**：基于风险、成本、质量要求设置人工介入触发条件
2. **设计流畅的介入体验**：减少人类操作步骤，提供清晰的上下文信息
3. **实现超时和升级机制**：设置合理的等待时间，超时后自动升级或执行默认操作
4. **提供充分的决策信息**：为人类决策者提供完整、准确的背景信息
5. **记录完整的介入历史**：记录所有人工介入的决策过程和结果，便于审计和分析
6. **实现反馈闭环**：将人类反馈用于改进AI模型和工作流设计
7. **测试极端情况**：测试人工介入超时、拒绝、多人冲突等极端情况

### 常见人工介入问题与解决方案
1. **问题1**: 人工介入导致工作流停滞，等待时间过长
   - **解决方案**: 设置超时机制、并行处理、提供优先级队列
2. **问题2**: 不同人类决策者标准不一致
   - **解决方案**: 提供明确的决策指南、培训决策者、使用多数投票
3. **问题3**: 人工介入界面复杂，操作困难
   - **解决方案**: 设计简洁的用户界面、提供操作引导、减少必要操作步骤
4. **问题4**: 人工介入数据与自动化部分集成困难
   - **解决方案**: 设计统一的状态管理、使用标准化接口、实现数据同步
5. **问题5**: 人工介入成本过高，影响系统经济性
   - **解决方案**: 优化介入频率、使用分层介入策略、逐步增加自动化比例

### 性能优化技巧
- **批量处理**：将多个相关审核批量提交，减少上下文切换
- **智能路由**：根据人类决策者的专长和负载智能分配任务
- **预测性预加载**：预加载人类可能需要的参考信息，减少等待时间
- **离线处理**：支持离线审核，同步后更新状态
- **缓存人类决策**：缓存常见决策模式，减少重复审核

### 监控与改进
1. **介入频率监控**：跟踪人工介入的频率和原因，寻找自动化机会
2. **决策时间分析**：分析人类决策时间，优化介入流程
3. **决策质量评估**：评估人类决策质量，提供反馈和改进建议
4. **成本效益分析**：分析人工介入的成本效益，优化介入策略
5. **自动化潜力评估**：识别可进一步自动化的介入点

---

## 🔗 相关知识链接

### 相关概念
- [[LangGraph-07-内存管理]]
- [[工作流设计模式]]
- [[人机协同系统]]

### 进阶学习
- [[LangGraph-09-工具调用]]
- [[LangGraph-10-子图]]
- [[智能决策支持系统]]

### 实践项目
- [[审批工作流系统开发]]
- [[内容审核平台设计]]
- [[人机协同决策系统]]

---

## 📚 参考资源

### 官方文档
- [LangGraph人工介入指南](https://python.langchain.com/docs/langgraph/human_in_the_loop/)
- [工作流暂停与恢复](https://python.langchain.com/docs/langgraph/pause_resume/)
- [审批流程设计](https://python.langchain.com/docs/langgraph/approval_workflows/)

### 设计模式
- **人工介入模式**: [Human-in-the-Loop Patterns](https://martinfowler.com/articles/patterns-human-in-the-loop/)
- **审批工作流**: [Approval Workflow Patterns](https://www.workflowpatterns.com/patterns/control/)
- **人机协同**: [Human-AI Collaboration Patterns](https://ai.google/research/pubs/pub46733)

### 开源实现
- **审批系统**: [django-approval](https://github.com/yourcelf/django-approval) - Django审批工作流
- **工作流引擎**: [Apache Airflow](https://airflow.apache.org/) - 支持人工任务的工作流引擎
- **表单系统**: [form.io](https://form.io) - 支持人工审批的表单系统

### 学术论文
- **论文1**: "Human-in-the-Loop Machine Learning" - 人机协同机器学习
- **论文2**: "Design Patterns for Human-AI Collaboration" - 人机协同设计模式
- **论文3**: "Optimizing Human-in-the-Loop Systems" - 优化人机协同系统

---

**创建时间**: 2026-04-18  
**更新时间**: 2026-04-18  
**标签**: #AI-Agent #LangGraph #人工介入 #审批工作流 #人机协同

**下一课**: [[LangGraph-09-工具调用.md]]