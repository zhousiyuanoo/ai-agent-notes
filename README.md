---
tags: []
---

# AI-Agent学习知识仓库导航

## 📚 仓库概述

本仓库是一个系统的AI Agent学习知识库，专注于RAG（检索增强生成）、LangChain、LlamaIndex、GraphRAG等技术栈。内容按照L2学习大纲组织，涵盖从基础概念到高级应用的全方位知识点。 现在扩展了L3 Agent生态与开发实战内容，涵盖从基础概念到多智能体系统的完整技术栈。

## 🗂️ 目录结构

### 1. AI基础
- [AI大模型基础原理与架构](./AI-基础/AI大模型基础原理与架构.md)

### 2. RAG技术栈

#### 2.1 Naive RAG基础
- [Naive-RAG-day01: 基础概念与文档处理](./Naive-RAG/Naive-RAG-day01-基础概念与文档处理.md)
- [Naive-RAG-day02: Embedding与向量数据库](./Naive-RAG/Naive-RAG-day02-Embedding与向量数据库.md)
- [Naive-RAG-day03: 应用实战](./Naive-RAG/Naive-RAG-day03-应用实战.md)

#### 2.2 RAG优化进阶
- [RAG优化-day01: 痛点分析与数据处理](./RAG-优化/RAG优化-day01-痛点分析与数据处理.md)
- [RAG优化-day02: 检索优化](./RAG-优化/RAG优化-day02-检索优化.md)
- [RAG优化-day03: 后检索优化与多模态](./RAG-优化/RAG优化-day03-后检索优化与多模态.md)
- [RAG优化-day04: 高级架构与编排](./RAG-优化/RAG优化-day04-高级架构与编排.md)

#### 2.3 RAG评估体系
- [RAG系统应用评估-day01: 评估方法与指标](./RAG-评估/RAG系统应用评估-day01-评估方法与指标.md)
- [RAG系统应用评估-day02: 应用实战与优化](./RAG-评估/RAG系统应用评估-day02-应用实战与优化.md)

#### 2.4 RAG开源项目
- [RAG开源项目详解](./RAG-开源/RAG开源项目详解.md)

#### 2.5 GraphRAG
- [GraphRAG应用解析](./GraphRAG/GraphRAG应用解析.md)

### 3. LangChain框架

#### 3.1 核心课程
- [LangChain-day01: 基础组件介绍](LangChain-01-基础组件介绍.md)
- [LangChain-day02: 链与记忆机制](LangChain-02-链与记忆机制.md)
- [LangChain-day03: RAG集成与实战](./LangChain/LangChain-day03-RAG集成与实战.md)
- [LangChain-day04: 工具使用与全能助手](./LangChain/LangChain-day04-工具使用与全能助手.md)

#### 3.2 核心抽象与LCEL
- [LangChain核心抽象层与LCEL基础](./LangChain/LangChain核心抽象层与LCEL基础.md)

#### 3.3 高级特性
- [LangChain记忆管理与对话持久化](./LangChain/LangChain记忆管理与对话持久化.md)
- [LangChain结构化输出与提示词工程](./LangChain/LangChain结构化输出与提示词工程.md)

#### 3.4 子文档（详细技术点）
- [异步编排（Async Orchestration）](./LangChain/LangChain-Sub-Doc/异步编排（Async Orchestration）.md)
- [容错与重试（Fault Tolerance & Retry）](./LangChain/LangChain-Sub-Doc/容错与重试（Fault Tolerance & Retry）.md)
- [响应缓存（Response Caching）](./LangChain/LangChain-Sub-Doc/响应缓存（Response Caching）.md)
- [结构化输出（Structured Output）](./LangChain/LangChain-Sub-Doc/结构化输出（Structured Output）.md)

### 4. LlamaIndex框架
- [LlamaIndex-day01: 基础介绍](./LlamaIndex/LlamaIndex-day01-基础介绍.md)
- [LlamaIndex-day02: WorkFlow工作流](./LlamaIndex/LlamaIndex-day02-WorkFlow工作流.md)
- [LlamaIndex与大模型开发-day01: 核心概念与数据加载](./LlamaIndex/LlamaIndex与大模型开发-day01-核心概念与数据加载.md)
- [LlamaIndex与大模型开发-day02: 索引与检索](./LlamaIndex/LlamaIndex与大模型开发-day02-索引与检索.md)

### 5. 大模型微调
- [大模型微调学习路径指南](./大模型微调/大模型微调学习路径指南.md)
- [01-基础认知与数据准备](./大模型微调/01-基础认知与数据准备.md)

### 6. 学习路径指南
- [L2-RAG与LangChain学习路径](./L2-RAG与LangChain学习路径.md)

- [L3-Agent生态与开发实战学习路径](./L3-Agent生态与开发实战学习路径.md)
## 🎯 学习建议

### 学习顺序建议

**第一阶段：基础掌握（1-2周）**
1. 从`AI大模型基础原理与架构`开始，建立基础认知
2. 学习`Naive RAG`三天课程，掌握RAG基础
3. 学习`LangChain-day01到day04`，掌握框架基础

**第二阶段：进阶应用（2-3周）**
1. 学习`RAG优化`系列，掌握高级优化技巧
2. 学习`LlamaIndex`系列，掌握另一主流框架
3. 学习`RAG评估`，掌握系统评估方法

**第三阶段：高级专题（2-3周）**
1. 学习`GraphRAG`，掌握知识图谱增强技术
2. 学习`RAG开源项目`，了解业界最佳实践
3. 学习`大模型微调`，掌握模型定制技术

### 实践建议

1. **边学边练**：每个知识点都尝试编写代码实践
2. **项目驱动**：选择一个实际项目（如企业知识库、智能客服）贯穿学习
3. **笔记整理**：使用Obsidian的双向链接功能建立知识关联
4. **社区参与**：关注开源项目，参与讨论和贡献

## 🔗 知识关联

### 核心概念网络

```
RAG核心概念 → Naive RAG → RAG优化 → RAG评估
    ↓
LangChain框架 → LlamaIndex框架
    ↓
高级应用 → GraphRAG → 开源项目实践
    ↓
模型定制 → 大模型微调
```

### 技术栈关联

- **向量数据库**：在Naive RAG-day02和RAG优化中详细讲解
- **知识图谱**：在GraphRAG中系统讲解
- **评估体系**：在RAG评估中建立完整方法论
- **工程化实践**：在LangChain和LlamaIndex中涵盖

## 📊 进度跟踪

### 学习进度检查清单

- [ ] AI基础理解
- [ ] Naive RAG掌握
- [ ] LangChain框架熟练使用
- [ ] RAG优化技巧掌握
- [ ] LlamaIndex框架了解
- [ ] RAG评估方法掌握
- [ ] GraphRAG理解
- [ ] 开源项目实践
- [ ] 大模型微调基础

### 能力评估

完成本知识库学习后，您应该能够：

1. **技术理解**：深入理解RAG技术栈原理和实现
2. **框架应用**：熟练使用LangChain和LlamaIndex构建应用
3. **问题解决**：诊断和优化RAG系统性能问题
4. **架构设计**：设计企业级AI应用架构
5. **评估优化**：建立完整的RAG系统评估和优化流程

## 🆕 更新日志

- **2024-04-17**：创建GraphRAG应用解析笔记，整理仓库结构
- **2024-04-16**：完善LangChain、LlamaIndex、RAG优化系列笔记
- **2024-04-15**：创建Naive RAG基础系列笔记
- **2024-04-14**：初始化仓库，创建AI基础和大模型微调内容

## 💡 使用建议

### Obsidian使用技巧

1. **双向链接**：使用`[[文件名]]`创建笔记间链接
2. **图谱视图**：使用图谱功能可视化知识关联
3. **标签系统**：使用`#标签`进行分类管理
4. **模板功能**：创建笔记模板提高效率

### 代码实践

每个技术点都包含详细的代码示例，建议：
1. 在本地环境运行示例代码
2. 修改参数观察效果变化
3. 结合实际业务场景进行改造
4. 提交到GitHub仓库进行版本管理

## 🤝 贡献与反馈

本知识库持续更新完善，欢迎：

1. **问题反馈**：发现错误或不准确内容
2. **内容补充**：补充新的知识点或案例
3. **实践案例**：分享实际项目经验
4. **技术交流**：讨论技术难点和最佳实践

---

**记住**：学习AI技术的关键是**理论+实践+持续迭代**。建立完整的知识体系，结合项目实践，不断反思和优化，才能真正掌握这些技术并在实际工作中创造价值。

下一课: [[L2-RAG与LangChain学习路径.md]]
