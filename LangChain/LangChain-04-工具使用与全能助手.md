---
tags:
  - LangChain
  - 工具调用
  - 进阶
---

# LangChain-04: 工具使用与全能助手实战

## 📖 课程概述

本课程深入探讨LangChain中工具（Tools）的高级用法，以及如何构建基于工具的全能助手。课程内容包括企业知识库RAG实战、工具集成、数据库查询工具开发，以及个人全能助手的构建。

---

## 🔧 应用实战-基于Langchain的企业知识库RAG

### 企业知识库RAG架构设计

#### 1. 架构概述

企业知识库RAG系统需要处理多种文档格式、支持多用户并发访问、确保数据安全，并提供准确的检索结果。典型架构包括：

```
用户界面 → API网关 → RAG引擎 → 向量数据库
                     ↓
                 文档处理管道 → 对象存储
```

#### 2. 多文档类型支持

```python
from langchain_community.document_loaders import (
    PyPDFLoader,           # PDF文档
    UnstructuredWordDocumentLoader,  # Word文档
    UnstructuredExcelLoader,         # Excel表格
    UnstructuredPowerPointLoader,    # PPT文档
    TextLoader,           # 纯文本
    CSVLoader,            # CSV文件
    WebBaseLoader,        # 网页内容
    DirectoryLoader       # 批量加载
)

class EnterpriseDocumentProcessor:
    """企业文档处理器"""
    
    def __init__(self, supported_formats=None):
        self.supported_formats = supported_formats or {
            '.pdf': PyPDFLoader,
            '.docx': UnstructuredWordDocumentLoader,
            '.xlsx': UnstructuredExcelLoader,
            '.pptx': UnstructuredPowerPointLoader,
            '.txt': TextLoader,
            '.csv': CSVLoader,
            '.md': TextLoader,
        }
    
    def load_documents(self, file_paths):
        """加载多个文档"""
        all_documents = []
        
        for file_path in file_paths:
            file_ext = os.path.splitext(file_path)[1].lower()
            
            if file_ext in self.supported_formats:
                try:
                    loader_class = self.supported_formats[file_ext]
                    loader = loader_class(file_path)
                    documents = loader.load()
                    
                    # 添加元数据
                    for doc in documents:
                        doc.metadata.update({
                            "source": file_path,
                            "file_type": file_ext,
                            "loaded_at": datetime.now().isoformat()
                        })
                    
                    all_documents.extend(documents)
                    print(f"成功加载: {file_path} ({len(documents)}个文档块)")
                except Exception as e:
                    print(f"加载失败 {file_path}: {e}")
            else:
                print(f"不支持的文件格式: {file_ext}")
        
        return all_documents
    
    def process_directory(self, directory_path):
        """处理整个目录的文档"""
        documents = []
        
        for root, _, files in os.walk(directory_path):
            for file in files:
                file_path = os.path.join(root, file)
                file_docs = self.load_documents([file_path])
                documents.extend(file_docs)
        
        print(f"总共加载 {len(documents)} 个文档块")
        return documents
```

#### 3. 智能分块策略

```python
from langchain.text_splitter import (
    RecursiveCharacterTextSplitter,
    TokenTextSplitter,
    MarkdownTextSplitter
)

class EnterpriseTextSplitter:
    """企业级文本分割器"""
    
    def __init__(self):
        # 通用分割器
        self.general_splitter = RecursiveCharacterTextSplitter(
            chunk_size=1000,
            chunk_overlap=200,
            separators=["\n\n", "\n", "。", "！", "？", ".", "!", "?", "，", ",", " ", ""]
        )
        
        # 代码分割器
        self.code_splitter = RecursiveCharacterTextSplitter(
            chunk_size=800,
            chunk_overlap=100,
            separators=["\n\n", "\n", ";", "}", "{", " ", ""]
        )
        
        # Markdown分割器
        self.markdown_splitter = MarkdownTextSplitter(
            chunk_size=1200,
            chunk_overlap=200
        )
    
    def smart_split(self, documents):
        """智能分割文档"""
        chunks = []
        
        for doc in documents:
            content = doc.page_content
            metadata = doc.metadata
            
            # 根据文档类型选择分割器
            if metadata.get("file_type") == '.md':
                splitter = self.markdown_splitter
            elif self._contains_code(content):
                splitter = self.code_splitter
            else:
                splitter = self.general_splitter
            
            # 执行分割
            doc_chunks = splitter.split_text(content)
            
            # 创建新的文档块
            for i, chunk_text in enumerate(doc_chunks):
                chunk_metadata = metadata.copy()
                chunk_metadata.update({
                    "chunk_id": f"{hash(content)}_{i}",
                    "chunk_index": i,
                    "total_chunks": len(doc_chunks)
                })
                
                chunks.append(Document(
                    page_content=chunk_text,
                    metadata=chunk_metadata
                ))
        
        return chunks
    
    def _contains_code(self, text):
        """检测文本是否包含代码"""
        code_patterns = [
            r"def\s+\w+",  # 函数定义
            r"class\s+\w+",  # 类定义
            r"import\s+\w+",  # 导入语句
            r"print\(",  # 打印语句
            r"if\s+.*:",  # 条件语句
            r"for\s+.*:",  # 循环语句
            r"=\s*[\[{]",  # 列表/字典赋值
        ]
        
        for pattern in code_patterns:
            if re.search(pattern, text):
                return True
        
        return False
```

#### 4. 企业级RAG系统实现

```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings
from langchain.chains import RetrievalQA
from langchain.llms import OpenAI
import hashlib

class EnterpriseRAGSystem:
    """企业级RAG系统"""
    
    def __init__(self, embedding_model="text-embedding-3-small"):
        self.embedding_model = OpenAIEmbeddings(model=embedding_model)
        self.vector_store = None
        self.qa_chain = None
        
    def build_knowledge_base(self, documents, persist_path=None):
        """构建知识库"""
        print("开始构建知识库...")
        
        # 处理文档
        processor = EnterpriseDocumentProcessor()
        processed_docs = processor.load_documents(documents)
        
        splitter = EnterpriseTextSplitter()
        chunks = splitter.smart_split(processed_docs)
        
        print(f"文档处理完成: {len(chunks)} 个块")
        
        # 构建向量存储
        self.vector_store = FAISS.from_documents(
            chunks, 
            self.embedding_model
        )
        
        # 持久化存储
        if persist_path:
            self.vector_store.save_local(persist_path)
            print(f"知识库已保存到: {persist_path}")
        
        # 创建QA链
        retriever = self.vector_store.as_retriever(
            search_type="similarity",
            search_kwargs={"k": 5}
        )
        
        self.qa_chain = RetrievalQA.from_chain_type(
            llm=OpenAI(model="gpt-4-turbo", temperature=0.1),
            chain_type="stuff",
            retriever=retriever,
            return_source_documents=True,
            chain_type_kwargs={
                "prompt": self._get_custom_prompt()
            }
        )
        
        print("知识库构建完成")
        return self
    
    def query(self, question, user_context=None):
        """查询知识库"""
        if not self.qa_chain:
            raise ValueError("请先构建知识库")
        
        # 添加上下文
        query_with_context = question
        if user_context:
            query_with_context = f"{user_context}\n\n问题: {question}"
        
        # 执行查询
        result = self.qa_chain({"query": query_with_context})
        
        return {
            "answer": result["result"],
            "sources": [
                {
                    "content": doc.page_content[:500],
                    "metadata": doc.metadata
                }
                for doc in result["source_documents"]
            ]
        }
    
    def _get_custom_prompt(self):
        """获取自定义提示词"""
        from langchain.prompts import PromptTemplate
        
        template = """你是一个企业知识库助手，请基于提供的上下文信息回答问题。
        
        上下文信息:
        {context}
        
        用户问题: {question}
        
        回答要求:
        1. 基于上下文信息回答，不要编造信息
        2. 如果上下文没有相关信息，请说明"根据现有知识库，无法回答此问题"
        3. 回答要专业、准确、简洁
        4. 如果涉及多个要点，请分点说明
        
        答案:"""
        
        return PromptTemplate(
            template=template,
            input_variables=["context", "question"]
        )
    
    def add_feedback_loop(self, question, answer, user_feedback):
        """添加反馈循环"""
        # 记录查询和反馈
        feedback_record = {
            "question": question,
            "answer": answer,
            "feedback": user_feedback,
            "timestamp": datetime.now().isoformat()
        }
        
        # 保存到日志
        self._save_feedback(feedback_record)
        
        # 根据反馈优化检索
        if user_feedback.get("rating") == "poor":
            self._optimize_retrieval(question, answer, user_feedback)
    
    def _save_feedback(self, record):
        """保存反馈记录"""
        import json
        
        feedback_file = "feedback_log.json"
        
        try:
            with open(feedback_file, 'r') as f:
                feedbacks = json.load(f)
        except FileNotFoundError:
            feedbacks = []
        
        feedbacks.append(record)
        
        with open(feedback_file, 'w') as f:
            json.dump(feedbacks, f, indent=2)
    
    def _optimize_retrieval(self, question, answer, feedback):
        """优化检索策略"""
        # 记录需要优化的查询
        optimization_log = {
            "question": question,
            "provided_answer": answer,
            "expected_answer": feedback.get("expected", ""),
            "optimization_timestamp": datetime.now().isoformat()
        }
        
        # 这里可以添加实际的优化逻辑，比如：
        # 1. 调整检索参数
        # 2. 重新索引相关文档
        # 3. 添加同义词扩展
        print(f"检索优化记录: {optimization_log}")

# 使用示例
def demo_enterprise_rag():
    # 初始化系统
    rag_system = EnterpriseRAGSystem()
    
    # 构建知识库
    documents = [
        "企业文档/员工手册.pdf",
        "企业文档/产品说明.docx",
        "企业文档/技术规范.md"
    ]
    
    rag_system.build_knowledge_base(
        documents,
        persist_path="./enterprise_kb"
    )
    
    # 查询示例
    questions = [
        "公司的请假流程是什么？",
        "产品的主要功能有哪些？",
        "技术规范中的安全要求是什么？"
    ]
    
    for question in questions:
        result = rag_system.query(question)
        print(f"问题: {question}")
        print(f"答案: {result['answer'][:200]}...")
        print(f"来源: {len(result['sources'])} 个文档")
        print("-" * 50)
    
    return rag_system
```

---

## 🛠️ Langchain中工具的使用

### 1. 工具（Tools）基础概念

#### 什么是工具
在LangChain中，**工具（Tools）** 是LLM可以调用的外部函数或API。工具允许LLM执行其无法直接完成的操作，如搜索网络、查询数据库、执行计算等。

#### 工具的核心组件
1. **工具函数**：实际执行操作的Python函数
2. **工具描述**：描述工具功能的文本，用于LLM理解何时使用
3. **工具参数**：定义工具所需的输入参数
4. **工具返回**：格式化工具执行结果

### 2. 创建自定义工具

```python
from langchain.tools import BaseTool
from typing import Type, Optional
from pydantic import BaseModel, Field
import requests

# 定义工具参数模型
class WeatherQueryInput(BaseModel):
    """天气查询工具的输入参数"""
    city: str = Field(description="城市名称，例如：北京、上海")
    date: Optional[str] = Field(
        default="today", 
        description="查询日期，例如：today、tomorrow、2024-01-01"
    )

class WeatherTool(BaseTool):
    """天气查询工具"""
    
    name = "weather_query"
    description = "查询指定城市的天气信息"
    args_schema: Type[BaseModel] = WeatherQueryInput
    
    def _run(self, city: str, date: str = "today") -> str:
        """执行天气查询"""
        try:
            # 这里使用模拟数据，实际可以调用天气API
            weather_data = {
                "北京": {
                    "today": {"temp": "25°C", "condition": "晴天", "humidity": "40%"},
                    "tomorrow": {"temp": "23°C", "condition": "多云", "humidity": "50%"}
                },
                "上海": {
                    "today": {"temp": "28°C", "condition": "小雨", "humidity": "80%"},
                    "tomorrow": {"temp": "26°C", "condition": "阴天", "humidity": "75%"}
                }
            }
            
            if city in weather_data:
                if date in weather_data[city]:
                    weather = weather_data[city][date]
                    return f"{city}{date}的天气：温度{weather['temp']}，{weather['condition']}，湿度{weather['humidity']}"
                else:
                    return f"找不到{city}在{date}的天气信息"
            else:
                return f"找不到{city}的天气信息"
        
        except Exception as e:
            return f"查询天气时出错: {str(e)}"
    
    async def _arun(self, city: str, date: str = "today") -> str:
        """异步执行天气查询"""
        return self._run(city, date)

# 使用工具
weather_tool = WeatherTool()
print(weather_tool.run({"city": "北京", "date": "today"}))
```

### 3. 多工具集成

```python
from langchain.agents import initialize_agent, AgentType
from langchain.tools import Tool
from langchain.llms import OpenAI
import math
import datetime

# 创建计算工具
class CalculatorTool(BaseTool):
    name = "calculator"
    description = "执行数学计算，支持加减乘除、幂运算、平方根等"
    
    def _run(self, expression: str) -> str:
        """执行计算"""
        try:
            # 安全地评估数学表达式
            allowed_names = {
                "abs": abs, "round": round, "pow": pow, "sqrt": math.sqrt,
                "sin": math.sin, "cos": math.cos, "tan": math.tan,
                "pi": math.pi, "e": math.e
            }
            
            # 创建安全的环境
            code = compile(expression, "<string>", "eval")
            for name in code.co_names:
                if name not in allowed_names:
                    raise ValueError(f"不允许使用函数或变量: {name}")
            
            result = eval(expression, {"__builtins__": {}}, allowed_names)
            return f"计算结果: {result}"
        
        except Exception as e:
            return f"计算错误: {str(e)}"

# 创建时间工具
class TimeTool(BaseTool):
    name = "get_current_time"
    description = "获取当前日期和时间"
    
    def _run(self, timezone: str = "Asia/Shanghai") -> str:
        """获取当前时间"""
        from datetime import datetime
        import pytz
        
        try:
            tz = pytz.timezone(timezone)
            current_time = datetime.now(tz)
            return f"当前时间({timezone}): {current_time.strftime('%Y-%m-%d %H:%M:%S')}"
        except Exception as e:
            return f"获取时间失败: {str(e)}"

# 创建单位转换工具
class UnitConverterTool(BaseTool):
    name = "unit_converter"
    description = "单位转换工具，支持长度、重量、温度等单位的转换"
    
    def _run(self, value: float, from_unit: str, to_unit: str) -> str:
        """执行单位转换"""
        conversions = {
            # 长度
            ("m", "km"): lambda x: x / 1000,
            ("km", "m"): lambda x: x * 1000,
            ("m", "cm"): lambda x: x * 100,
            ("cm", "m"): lambda x: x / 100,
            
            # 重量
            ("kg", "g"): lambda x: x * 1000,
            ("g", "kg"): lambda x: x / 1000,
            ("kg", "lb"): lambda x: x * 2.20462,
            ("lb", "kg"): lambda x: x / 2.20462,
            
            # 温度
            ("C", "F"): lambda x: (x * 9/5) + 32,
            ("F", "C"): lambda x: (x - 32) * 5/9,
        }
        
        key = (from_unit, to_unit)
        if key in conversions:
            result = conversions[key](value)
            return f"{value} {from_unit} = {result:.2f} {to_unit}"
        else:
            return f"不支持从{from_unit}到{to_unit}的转换"

# 创建文件搜索工具
class FileSearchTool(BaseTool):
    name = "file_search"
    description = "在指定目录中搜索包含特定内容的文件"
    
    def _run(self, directory: str, search_text: str, file_pattern: str = "*.txt") -> str:
        """搜索文件"""
        import os
        import re
        
        results = []
        
        for root, _, files in os.walk(directory):
            for file in files:
                if file.endswith(file_pattern.replace("*", "")):
                    file_path = os.path.join(root, file)
                    
                    try:
                        with open(file_path, 'r', encoding='utf-8') as f:
                            content = f.read()
                            
                            if re.search(search_text, content, re.IGNORECASE):
                                results.append({
                                    "file": file_path,
                                    "matches": len(re.findall(search_text, content, re.IGNORECASE))
                                })
                    except Exception:
                        continue
        
        if results:
            result_text = f"找到 {len(results)} 个匹配的文件:\n"
            for i, result in enumerate(results[:5], 1):  # 限制显示5个
                result_text += f"{i}. {result['file']} ({result['matches']}处匹配)\n"
            
            if len(results) > 5:
                result_text += f"... 还有 {len(results) - 5} 个文件未显示"
            
            return result_text
        else:
            return f"在{directory}中未找到包含'{search_text}'的文件"

# 初始化多工具代理
def create_multi_tool_agent():
    """创建多工具代理"""
    
    # 创建工具列表
    tools = [
        WeatherTool(),
        CalculatorTool(),
        TimeTool(),
        UnitConverterTool(),
        FileSearchTool()
    ]
    
    # 初始化LLM
    llm = OpenAI(model="gpt-4-turbo", temperature=0.1)
    
    # 创建代理
    agent = initialize_agent(
        tools=tools,
        llm=llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
        verbose=True,
        handle_parsing_errors=True,
        max_iterations=5
    )
    
    return agent

# 使用示例
def demo_multi_tool_agent():
    agent = create_multi_tool_agent()
    
    queries = [
        "北京今天的天气怎么样？",
        "计算15的平方根加上20除以4的结果",
        "现在是什么时间？",
        "把10公里转换成米",
        "搜索当前目录下包含'LangChain'的文本文件"
    ]
    
    for query in queries:
        print(f"\n问题: {query}")
        try:
            response = agent.run(query)
            print(f"回答: {response}")
        except Exception as e:
            print(f"错误: {e}")
```

---

## 💾 应用实战-使用工具查询数据库表

### 1. 数据库工具设计

```python
from langchain.tools import BaseTool
from typing import Type, List, Dict, Any
from pydantic import BaseModel, Field
import sqlite3
import pandas as pd

# 定义数据库查询参数
class DatabaseQueryInput(BaseModel):
    """数据库查询输入参数"""
    query: str = Field(description="SQL查询语句")
    database_path: str = Field(
        default=":memory:",
        description="数据库文件路径，默认为内存数据库"
    )

class DatabaseTool(BaseTool):
    """数据库查询工具"""
    
    name = "database_query"
    description = "执行SQL查询并返回结果"
    args_schema: Type[BaseModel] = DatabaseQueryInput
    
    def _run(self, query: str, database_path: str = ":memory:") -> str:
        """执行SQL查询"""
        try:
            # 连接到数据库
            conn = sqlite3.connect(database_path)
            
            # 执行查询
            df = pd.read_sql_query(query, conn)
            
            # 关闭连接
            conn.close()
            
            # 格式化结果
            if df.empty:
                return "查询结果为空"
            else:
                # 限制返回行数
                display_rows = min(10, len(df))
                result_text = f"查询结果 ({len(df)} 行，显示前 {display_rows} 行):\n\n"
                
                # 添加表格头部
                headers = " | ".join(df.columns)
                result_text += headers + "\n"
                result_text += "-" * len(headers) + "\n"
                
                # 添加数据行
                for i in range(display_rows):
                    row = " | ".join([str(df.iloc[i][col])[:30] for col in df.columns])
                    result_text += row + "\n"
                
                if len(df) > display_rows:
                    result_text += f"\n... 还有 {len(df) - display_rows} 行未显示"
                
                return result_text
        
        except Exception as e:
            return f"数据库查询错误: {str(e)}"

# 数据库管理工具
class DatabaseManagerTool(BaseTool):
    """数据库管理工具"""
    
    name = "database_manager"
    description = "管理数据库，包括创建表、插入数据、查看表结构等"
    
    def _run(self, operation: str, **kwargs) -> str:
        """执行数据库管理操作"""
        db_path = kwargs.get("database_path", ":memory:")
        
        try:
            conn = sqlite3.connect(db_path)
            cursor = conn.cursor()
            
            if operation == "create_table":
                table_name = kwargs["table_name"]
                columns = kwargs["columns"]
                
                # 构建CREATE TABLE语句
                column_defs = ", ".join(columns)
                sql = f"CREATE TABLE IF NOT EXISTS {table_name} ({column_defs})"
                
                cursor.execute(sql)
                conn.commit()
                
                return f"表 '{table_name}' 创建成功"
            
            elif operation == "insert_data":
                table_name = kwargs["table_name"]
                data = kwargs["data"]
                
                # 插入数据
                if isinstance(data, list) and len(data) > 0:
                    # 获取列名
                    columns = list(data[0].keys())
                    placeholders = ", ".join(["?"] * len(columns))
                    
                    # 构建INSERT语句
                    sql = f"INSERT INTO {table_name} ({', '.join(columns)}) VALUES ({placeholders})"
                    
                    # 插入所有行
                    for row in data:
                        values = [row[col] for col in columns]
                        cursor.execute(sql, values)
                    
                    conn.commit()
                    return f"成功插入 {len(data)} 行数据到 '{table_name}'"
                else:
                    return "没有数据可插入"
            
            elif operation == "list_tables":
                cursor.execute("SELECT name FROM sqlite_master WHERE type='table'")
                tables = cursor.fetchall()
                
                if tables:
                    table_list = "\n".join([f"- {table[0]}" for table in tables])
                    return f"数据库中的表:\n{table_list}"
                else:
                    return "数据库中没有表"
            
            elif operation == "describe_table":
                table_name = kwargs["table_name"]
                
                # 获取表结构
                cursor.execute(f"PRAGMA table_info({table_name})")
                columns = cursor.fetchall()
                
                if columns:
                    column_info = "\n".join([
                        f"- {col[1]} ({col[2]})" for col in columns
                    ])
                    return f"表 '{table_name}' 的结构:\n{column_info}"
                else:
                    return f"表 '{table_name}' 不存在或没有列"
            
            else:
                return f"不支持的操作: {operation}"
        
        except Exception as e:
            return f"数据库操作错误: {str(e)}"
        
        finally:
            conn.close()

# 智能数据库查询工具（自然语言转SQL）
class SmartDatabaseQueryTool(BaseTool):
    """智能数据库查询工具"""
    
    name = "smart_database_query"
    description = "将自然语言问题转换为SQL查询并执行"
    
    def __init__(self, database_path=":memory:"):
        super().__init__()
        self.database_path = database_path
        self.db_tool = DatabaseTool()
        
    def _run(self, question: str) -> str:
        """将自然语言问题转换为SQL查询"""
        from langchain.llms import OpenAI
        from langchain.chains import LLMChain
        from langchain.prompts import PromptTemplate
        
        # 首先获取数据库模式
        schema = self._get_database_schema()
        
        # 创建提示模板
        template = """你是一个SQL专家。请根据数据库模式将自然语言问题转换为SQL查询。

数据库模式:
{schema}

自然语言问题: {question}

要求:
1. 只返回SQL查询语句，不要有其他解释
2. 使用标准的SQL语法
3. 确保查询语法正确
4. 如果问题不明确或无法转换为SQL，返回"无法转换为SQL查询"

SQL查询:"""
        
        prompt = PromptTemplate(
            template=template,
            input_variables=["schema", "question"]
        )
        
        # 创建LLM链
        llm = OpenAI(model="gpt-4-turbo", temperature=0)
        chain = LLMChain(llm=llm, prompt=prompt)
        
        # 生成SQL查询
        sql_query = chain.run(schema=schema, question=question)
        
        # 清理SQL查询
        sql_query = sql_query.strip()
        if sql_query.startswith("```sql"):
            sql_query = sql_query[6:]
        if sql_query.endswith("```"):
            sql_query = sql_query[:-3]
        sql_query = sql_query.strip()
        
        # 检查是否无法转换
        if "无法转换为SQL查询" in sql_query:
            return sql_query
        
        # 执行SQL查询
        return self.db_tool.run({
            "query": sql_query,
            "database_path": self.database_path
        })
    
    def _get_database_schema(self):
        """获取数据库模式"""
        try:
            conn = sqlite3.connect(self.database_path)
            cursor = conn.cursor()
            
            # 获取所有表
            cursor.execute("SELECT name FROM sqlite_master WHERE type='table'")
            tables = cursor.fetchall()
            
            schema = []
            
            for table in tables:
                table_name = table[0]
                
                # 获取表结构
                cursor.execute(f"PRAGMA table_info({table_name})")
                columns = cursor.fetchall()
                
                # 格式化列信息
                column_defs = []
                for col in columns:
                    column_defs.append(f"{col[1]} {col[2]}")
                
                schema.append(f"表: {table_name}\n列: {', '.join(column_defs)}")
            
            conn.close()
            
            return "\n\n".join(schema) if schema else "数据库为空"
        
        except Exception as e:
            return f"获取数据库模式失败: {str(e)}"

# 使用示例
def demo_database_tools():
    """演示数据库工具的使用"""
    
    # 创建数据库
    db_manager = DatabaseManagerTool()
    
    # 创建员工表
    db_manager.run({
        "operation": "create_table",
        "table_name": "employees",
        "columns": [
            "id INTEGER PRIMARY KEY",
            "name TEXT NOT NULL",
            "department TEXT",
            "salary REAL",
            "hire_date TEXT"
        ]
    })
    
    # 插入示例数据
    employee_data = [
        {"id": 1, "name": "张三", "department": "技术部", "salary": 15000.0, "hire_date": "2022-01-15"},
        {"id": 2, "name": "李四", "department": "销售部", "salary": 12000.0, "hire_date": "2022-03-20"},
        {"id": 3, "name": "王五", "department": "技术部", "salary": 18000.0, "hire_date": "2021-11-10"},
        {"id": 4, "name": "赵六", "department": "市场部", "salary": 10000.0, "hire_date": "2023-02-28"},
        {"id": 5, "name": "钱七", "department": "技术部", "salary": 16000.0, "hire_date": "2022-09-05"}
    ]
    
    db_manager.run({
        "operation": "insert_data",
        "table_name": "employees",
        "data": employee_data
    })
    
    # 创建项目表
    db_manager.run({
        "operation": "create_table",
        "table_name": "projects",
        "columns": [
            "project_id INTEGER PRIMARY KEY",
            "project_name TEXT NOT NULL",
            "manager_id INTEGER",
            "budget REAL",
            "status TEXT"
        ]
    })
    
    project_data = [
        {"project_id": 101, "project_name": "AI助手开发", "manager_id": 1, "budget": 500000.0, "status": "进行中"},
        {"project_id": 102, "project_name": "市场推广", "manager_id": 4, "budget": 200000.0, "status": "已完成"},
        {"project_id": 103, "project_name": "系统升级", "manager_id": 3, "budget": 300000.0, "status": "进行中"}
    ]
    
    db_manager.run({
        "operation": "insert_data",
        "table_name": "projects",
        "data": project_data
    })
    
    # 使用数据库查询工具
    db_tool = DatabaseTool()
    
    queries = [
        "SELECT * FROM employees LIMIT 3",
        "SELECT department, AVG(salary) as avg_salary FROM employees GROUP BY department",
        "SELECT e.name, e.department, p.project_name FROM employees e JOIN projects p ON e.id = p.manager_id"
    ]
    
    print("=== 直接SQL查询 ===")
    for query in queries:
        print(f"\n查询: {query}")
        result = db_tool.run({"query": query})
        print(result)
    
    # 使用智能查询工具
    print("\n=== 智能查询（自然语言转SQL） ===")
    smart_tool = SmartDatabaseQueryTool()
    
    natural_queries = [
        "显示所有员工的信息",
        "每个部门的平均工资是多少？",
        "哪些员工是项目经理？他们管理什么项目？",
        "工资超过15000的员工有哪些？"
    ]
    
    for query in natural_queries:
        print(f"\n问题: {query}")
        result = smart_tool.run(query)
        print(f"回答: {result[:300]}...")
```

---

## 🤖 应用实战-基于Langchain的个人全能助手

### 1. 全能助手架构设计

个人全能助手需要集成多种功能，包括信息查询、任务管理、文件操作、智能对话等。架构设计如下：

```
用户输入 → 意图识别 → 工具路由 → 执行工具 → 结果生成
                     ↓
                 工具库（天气、计算、数据库、文件、Web搜索等）
```

### 2. 意图识别模块

```python
from typing import List, Dict, Any
import re

class IntentRecognizer:
    """意图识别器"""
    
    def __init__(self):
        self.intent_patterns = {
            "weather": [
                r"天气|气象|温度|下雨|晴天",
                r"weather|temperature|rain"
            ],
            "calculation": [
                r"计算|算一下|等于多少|加减|乘除",
                r"calculate|compute|math"
            ],
            "time": [
                r"时间|现在几点|日期|今天几号",
                r"time|date|now|current"
            ],
            "database": [
                r"查询|数据|表格|记录|员工|项目",
                r"query|database|table|record"
            ],
            "file": [
                r"文件|文档|搜索|查找|打开",
                r"file|document|search|find"
            ],
            "web_search": [
                r"搜索|查找|百度|谷歌|新闻",
                r"search|google|baidu|news"
            ],
            "task": [
                r"任务|待办|提醒|安排|计划",
                r"task|todo|reminder|schedule"
            ],
            "conversation": [
                r"聊天|对话|说说|聊聊|你好",
                r"chat|talk|hello|hi"
            ]
        }
    
    def recognize(self, text: str) -> Dict[str, Any]:
        """识别文本意图"""
        text_lower = text.lower()
        
        # 检测意图
        detected_intents = []
        confidence_scores = {}
        
        for intent, patterns in self.intent_patterns.items():
            score = 0
            
            for pattern in patterns:
                matches = re.findall(pattern, text_lower, re.IGNORECASE)
                score += len(matches) * 2  # 每个匹配加2分
            
            if score > 0:
                detected_intents.append(intent)
                confidence_scores[intent] = score
        
        # 确定主要意图
        if detected_intents:
            primary_intent = max(confidence_scores, key=confidence_scores.get)
            confidence = confidence_scores[primary_intent] / 10  # 归一化到0-1
            
            return {
                "primary_intent": primary_intent,
                "confidence": min(confidence, 1.0),
                "all_intents": detected_intents,
                "scores": confidence_scores
            }
        else:
            return {
                "primary_intent": "conversation",
                "confidence": 0.5,
                "all_intents": ["conversation"],
                "scores": {"conversation": 5}
            }
    
    def extract_entities(self, text: str, intent: str) -> Dict[str, Any]:
        """提取实体信息"""
        entities = {}
        
        if intent == "weather":
            # 提取城市
            city_patterns = [r"北京|上海|广州|深圳|杭州|南京|成都"]
            for pattern in city_patterns:
                matches = re.findall(pattern, text)
                if matches:
                    entities["city"] = matches[0]
                    break
            
            # 提取日期
            date_patterns = [r"今天|明天|后天|昨天|(\d{4}[-/]\d{1,2}[-/]\d{1,2})"]
            for pattern in date_patterns:
                matches = re.findall(pattern, text)
                if matches:
                    if isinstance(matches[0], tuple):
                        entities["date"] = matches[0][0]
                    else:
                        entities["date"] = matches[0]
                    break
        
        elif intent == "calculation":
            # 提取数学表达式
            expression_pattern = r"[\d+\-*/^().\s]+"
            matches = re.findall(expression_pattern, text)
            if matches:
                # 找到最长的匹配（很可能是表达式）
                entities["expression"] = max(matches, key=len).strip()
        
        elif intent == "database":
            # 提取查询关键词
            query_keywords = re.findall(r"查询|查找|搜索|哪些|什么", text)
            if query_keywords:
                entities["action"] = "query"
            
            # 提取表名
            table_patterns = [r"员工|项目|用户|产品|订单"]
            for pattern in table_patterns:
                matches = re.findall(pattern, text)
                if matches:
                    entities["table"] = matches[0]
                    break
        
        return entities
```

### 3. 全能助手实现

```python
from langchain.agents import initialize_agent, AgentType
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain
import os

class PersonalAssistant:
    """个人全能助手"""
    
    def __init__(self, name="小智"):
        self.name = name
        self.memory = ConversationBufferMemory(
            memory_key="chat_history",
            return_messages=True
        )
        
        # 初始化工具
        self.tools = self._initialize_tools()
        
        # 初始化代理
        self.agent = self._initialize_agent()
        
        # 初始化对话链
        self.conversation_chain = ConversationChain(
            llm=OpenAI(model="gpt-4-turbo", temperature=0.7),
            memory=self.memory,
            verbose=False
        )
        
        # 意图识别器
        self.intent_recognizer = IntentRecognizer()
    
    def _initialize_tools(self):
        """初始化工具集"""
        tools = [
            WeatherTool(),
            CalculatorTool(),
            TimeTool(),
            UnitConverterTool(),
            FileSearchTool(),
            DatabaseTool(),
            DatabaseManagerTool(),
            SmartDatabaseQueryTool(),
        ]
        
        # 添加Web搜索工具（如果可用）
        try:
            from langchain_community.tools import DuckDuckGoSearchRun
            search_tool = DuckDuckGoSearchRun()
            search_tool.name = "web_search"
            search_tool.description = "在互联网上搜索最新信息"
            tools.append(search_tool)
        except ImportError:
            print("注意: DuckDuckGoSearchRun未安装，Web搜索功能不可用")
        
        # 添加任务管理工具
        class TaskManagerTool(BaseTool):
            name = "task_manager"
            description = "管理个人任务，包括添加、查看、完成任务"
            
            def __init__(self):
                super().__init__()
                self.tasks = []
            
            def _run(self, action: str, **kwargs) -> str:
                if action == "add":
                    task = kwargs.get("task", "")
                    priority = kwargs.get("priority", "medium")
                    
                    task_id = len(self.tasks) + 1
                    new_task = {
                        "id": task_id,
                        "task": task,
                        "priority": priority,
                        "status": "pending",
                        "created_at": datetime.now().isoformat()
                    }
                    
                    self.tasks.append(new_task)
                    return f"已添加任务: {task} (优先级: {priority})"
                
                elif action == "list":
                    if not self.tasks:
                        return "当前没有任务"
                    
                    result = "当前任务列表:\n"
                    for task in self.tasks:
                        if task["status"] == "pending":
                            result += f"- [{task['id']}] {task['task']} (优先级: {task['priority']})\n"
                    
                    return result
                
                elif action == "complete":
                    task_id = kwargs.get("task_id")
                    
                    for task in self.tasks:
                        if task["id"] == task_id:
                            task["status"] = "completed"
                            task["completed_at"] = datetime.now().isoformat()
                            return f"任务 {task_id} 已完成: {task['task']}"
                    
                    return f"未找到任务 {task_id}"
                
                elif action == "clear":
                    completed_count = len([t for t in self.tasks if t["status"] == "completed"])
                    self.tasks = [t for t in self.tasks if t["status"] == "pending"]
                    return f"已清除 {completed_count} 个已完成任务"
                
                else:
                    return f"不支持的操作: {action}"
        
        tools.append(TaskManagerTool())
        
        return tools
    
    def _initialize_agent(self):
        """初始化代理"""
        llm = OpenAI(model="gpt-4-turbo", temperature=0.3)
        
        agent = initialize_agent(
            tools=self.tools,
            llm=llm,
            agent=AgentType.CHAT_CONVERSATIONAL_REACT_DESCRIPTION,
            memory=self.memory,
            verbose=False,
            handle_parsing_errors=True,
            max_iterations=5,
            agent_kwargs={
                "system_message": f"""你是{self.name}，一个个人全能助手。
                你的能力包括：
                1. 查询天气信息
                2. 执行数学计算
                3. 获取当前时间
                4. 单位转换
                5. 文件搜索
                6. 数据库查询
                7. 任务管理
                8. Web搜索（如果可用）
                
                请根据用户的问题选择最合适的工具。
                如果用户只是聊天，请友好地回应。
                如果无法处理，请礼貌地说明。"""
            }
        )
        
        return agent
    
    def process_query(self, query: str) -> str:
        """处理用户查询"""
        # 识别意图
        intent_result = self.intent_recognizer.recognize(query)
        primary_intent = intent_result["primary_intent"]
        confidence = intent_result["confidence"]
        
        print(f"识别意图: {primary_intent} (置信度: {confidence:.2f})")
        
        # 根据意图选择处理方式
        if primary_intent == "conversation" and confidence < 0.7:
            # 使用对话链处理一般聊天
            response = self.conversation_chain.run(query)
            return response
        
        elif primary_intent == "task":
            # 任务管理有专门的处理逻辑
            return self._handle_task_query(query)
        
        else:
            # 使用代理处理工具调用
            try:
                response = self.agent.run(query)
                return response
            except Exception as e:
                # 如果代理失败，回退到对话链
                error_msg = f"处理请求时出错: {str(e)}"
                print(error_msg)
                return self.conversation_chain.run(f"{query}（刚才出错了，请重新表达）")
    
    def _handle_task_query(self, query: str) -> str:
        """处理任务管理查询"""
        # 提取任务信息
        if "添加" in query or "add" in query.lower():
            # 提取任务内容
            task_match = re.search(r"添加任务[:：]?(.+)|add task[:：]?(.+)", query)
            if task_match:
                task_content = task_match.group(1) or task_match.group(2)
                
                # 提取优先级
                priority = "medium"
                if "重要" in query or "urgent" in query.lower():
                    priority = "high"
                elif "一般" in query or "normal" in query.lower():
                    priority = "medium"
                elif "低" in query or "low" in query.lower():
                    priority = "low"
                
                # 调用任务管理工具
                for tool in self.tools:
                    if tool.name == "task_manager":
                        return tool.run({
                            "action": "add",
                            "task": task_content.strip(),
                            "priority": priority
                        })
        
        elif "查看" in query or "list" in query.lower():
            for tool in self.tools:
                if tool.name == "task_manager":
                    return tool.run({"action": "list"})
        
        elif "完成" in query or "complete" in query.lower():
            # 提取任务ID
            id_match = re.search(r"任务\s*(\d+)|task\s*(\d+)", query)
            if id_match:
                task_id = int(id_match.group(1) or id_match.group(2))
                
                for tool in self.tools:
                    if tool.name == "task_manager":
                        return tool.run({
                            "action": "complete",
                            "task_id": task_id
                        })
        
        # 默认使用代理处理
        try:
            return self.agent.run(query)
        except:
            return "我理解了您想管理任务，但没完全明白您的具体需求。请明确说'添加任务：内容'或'查看任务'。"
    
    def chat(self):
        """启动聊天模式"""
        print(f"你好！我是{self.name}，你的个人全能助手。")
        print("我可以帮你查询天气、计算、管理任务、搜索文件等。")
        print("输入'退出'或'quit'结束对话。\n")
        
        while True:
            try:
                user_input = input("你: ").strip()
                
                if user_input.lower() in ["退出", "quit", "exit", "bye"]:
                    print(f"{self.name}: 再见！期待下次为您服务。")
                    break
                
                if not user_input:
                    continue
                
                # 处理查询
                response = self.process_query(user_input)
                print(f"{self.name}: {response}\n")
            
            except KeyboardInterrupt:
                print(f"\n{self.name}: 对话被中断，再见！")
                break
            except Exception as e:
                print(f"{self.name}: 抱歉，出错了: {str(e)}")

# 使用示例
def demo_personal_assistant():
    """演示个人全能助手"""
    assistant = PersonalAssistant(name="小智")
    
    # 测试各种查询
    test_queries = [
        "你好！",
        "北京今天的天气怎么样？",
        "计算一下15乘以28加上37除以4的结果",
        "现在是什么时间？",
        "把5英里转换成公里",
        "添加任务：准备会议材料",
        "查看我的任务",
        "查询数据库中的员工信息",
        "搜索当前目录下包含'python'的文件"
    ]
    
    print("=== 个人全能助手演示 ===\n")
    
    for query in test_queries:
        print(f"你: {query}")
        response = assistant.process_query(query)
        print(f"助手: {response[:200]}..." if len(response) > 200 else f"助手: {response}")
        print("-" * 50)
    
    # 启动交互式聊天
    # assistant.chat()

# 运行演示
if __name__ == "__main__":
    demo_personal_assistant()
```

### 4. 助手优化和扩展

#### 个性化设置

```python
class PersonalizedAssistant(PersonalAssistant):
    """个性化助手"""
    
    def __init__(self, name="小智", user_profile=None):
        super().__init__(name)
        self.user_profile = user_profile or {}
        
        # 加载用户偏好
        self.preferences = self._load_preferences()
        
        # 个性化工具
        self.personalized_tools = self._create_personalized_tools()
    
    def _load_preferences(self):
        """加载用户偏好"""
        preferences_file = "assistant_preferences.json"
        
        try:
            import json
            with open(preferences_file, 'r', encoding='utf-8') as f:
                return json.load(f)
        except FileNotFoundError:
            return {
                "preferred_city": "北京",
                "temperature_unit": "C",
                "language": "zh-CN",
                "task_reminder_time": "09:00",
                "frequent_searches": []
            }
    
    def _create_personalized_tools(self):
        """创建个性化工具"""
        # 个性化天气工具
        class PersonalizedWeatherTool(WeatherTool):
            def _run(self, city=None, date="today"):
                # 如果没有指定城市，使用用户偏好的城市
                if not city and hasattr(self, 'assistant'):
                    city = self.assistant.preferences.get("preferred_city", "北京")
                
                return super()._run(city, date)
        
        personalized_weather = PersonalizedWeatherTool()
        personalized_weather.assistant = self
        
        return [personalized_weather]
    
    def process_query(self, query: str) -> str:
        """个性化处理查询"""
        # 记录常用查询
        self._record_query(query)
        
        # 添加个性化上下文
        if "天气" in query and "城市" not in query:
            query = f"{query}（城市：{self.preferences['preferred_city']}）"
        
        # 调用父类方法
        response = super().process_query(query)
        
        # 个性化响应
        response = self._personalize_response(response)
        
        return response
    
    def _record_query(self, query: str):
        """记录查询"""
        # 添加到常用搜索
        if len(query) < 50:  # 避免记录太长的查询
            self.preferences["frequent_searches"].append({
                "query": query,
                "timestamp": datetime.now().isoformat()
            })
            
            # 保持最近20条记录
            self.preferences["frequent_searches"] = self.preferences["frequent_searches"][-20:]
            
            # 保存偏好
            self._save_preferences()
    
    def _personalize_response(self, response: str) -> str:
        """个性化响应"""
        # 根据用户偏好调整响应
        if "温度" in response and "°C" in response:
            if self.preferences.get("temperature_unit") == "F":
                # 转换为华氏度（简化版）
                response = response.replace("°C", "°F")
                response += "（已转换为华氏度）"
        
        # 添加个性化问候
        if self.user_profile.get("name"):
            if "你好" in response or "您好" in response:
                response = response.replace("你好", f"你好，{self.user_profile['name']}")
        
        return response
    
    def _save_preferences(self):
        """保存偏好设置"""
        import json
        
        preferences_file = "assistant_preferences.json"
        with open(preferences_file, 'w', encoding='utf-8') as f:
            json.dump(self.preferences, f, ensure_ascii=False, indent=2)
```

#### 助手技能扩展

```python
class ExtendedAssistant(PersonalizedAssistant):
    """扩展功能助手"""
    
    def __init__(self, name="小智", user_profile=None):
        super().__init__(name, user_profile)
        
        # 添加扩展工具
        self.tools.extend(self._create_extended_tools())
        
        # 重新初始化代理
        self.agent = self._initialize_agent()
    
    def _create_extended_tools(self):
        """创建扩展工具"""
        extended_tools = []
        
        # 邮件发送工具
        class EmailTool(BaseTool):
            name = "send_email"
            description = "发送电子邮件"
            
            def _run(self, to: str, subject: str, body: str) -> str:
                # 模拟发送邮件
                return f"已发送邮件给 {to}\n主题: {subject}\n内容: {body[:100]}..."
        
        extended_tools.append(EmailTool())
        
        # 日程管理工具
        class CalendarTool(BaseTool):
            name = "calendar_manager"
            description = "管理个人日程"
            
            def __init__(self):
                super().__init__()
                self.events = []
            
            def _run(self, action: str, **kwargs) -> str:
                if action == "add_event":
                    event = {
                        "title": kwargs.get("title", "未命名事件"),
                        "date": kwargs.get("date", datetime.now().date().isoformat()),
                        "time": kwargs.get("time", "00:00"),
                        "description": kwargs.get("description", ""),
                        "reminder": kwargs.get("reminder", False)
                    }
                    
                    self.events.append(event)
                    return f"已添加日程: {event['title']} ({event['date']} {event['time']})"
                
                elif action == "view_events":
                    if not self.events:
                        return "当前没有日程安排"
                    
                    # 按日期排序
                    sorted_events = sorted(self.events, key=lambda x: x["date"])
                    
                    result = "近期日程:\n"
                    for event in sorted_events[:5]:  # 显示最近5个
                        result += f"- {event['date']} {event['time']}: {event['title']}\n"
                    
                    return result
                
                else:
                    return f"不支持的操作: {action}"
        
        extended_tools.append(CalendarTool())
        
        # 新闻摘要工具
        class NewsSummarizerTool(BaseTool):
            name = "news_summarizer"
            description = "获取并摘要新闻"
            
            def _run(self, topic: str = "科技", count: int = 3) -> str:
                # 模拟获取新闻
                news_topics = {
                    "科技": [
                        "AI助手技术取得新突破",
                        "量子计算研究进展",
                        "自动驾驶技术商业化"
                    ],
                    "财经": [
                        "股市今日震荡上涨",
                        "央行发布最新货币政策",
                        "科技公司财报亮眼"
                    ],
                    "体育": [
                        "国际足球赛事最新结果",
                        "奥运会筹备进展",
                        "电竞比赛冠军产生"
                    ]
                }
                
                if topic in news_topics:
                    news_list = news_topics[topic][:count]
                    summary = f"{topic}新闻摘要:\n" + "\n".join([f"- {news}" for news in news_list])
                    return summary
                else:
                    return f"暂无{topic}相关的新闻"
        
        extended_tools.append(NewsSummarizerTool())
        
        return extended_tools
```

---

## 📝 实践建议

### 1. 工具设计最佳实践

| 实践 | 说明 | 示例 |
|------|------|------|
| 明确职责 | 每个工具只做一件事 | 天气工具只查询天气，不处理时间 |
| 良好描述 | 工具描述要清晰准确 | "查询指定城市的天气信息" |
| 错误处理 | 工具内部要有错误处理 | 捕获异常并返回友好错误信息 |
| 参数验证 | 验证输入参数的有效性 | 检查城市名称是否有效 |
| 性能优化 | 考虑工具的执行效率 | 使用缓存减少重复查询 |

### 2. 助手优化策略

- **用户反馈学习**：记录用户对回答的反馈，优化后续回答
- **个性化适配**：根据用户习惯调整工具偏好和响应方式
- **上下文理解**：维护对话上下文，提供连贯的交互体验
- **技能扩展**：定期添加新工具，扩展助手能力
- **性能监控**：监控工具执行时间，优化慢速工具

### 3. 安全考虑

```python
class SafeAssistant(PersonalAssistant):
    """安全增强的助手"""
    
    def __init__(self, name="小智", safe_mode=True):
        super().__init__(name)
        self.safe_mode = safe_mode
        self.restricted_commands = [
            "rm -rf", "format", "delete all", "drop table", 
            "shutdown", "reboot", "密码", "password"
        ]
    
    def process_query(self, query: str) -> str:
        """安全处理查询"""
        # 安全检查
        if self.safe_mode:
            safe_check = self._check_safety(query)
            if not safe_check["safe"]:
                return f"安全限制: {safe_check['reason']}"
        
        # 执行父类处理
        return super().process_query(query)
    
    def _check_safety(self, query: str) -> Dict[str, Any]:
        """检查查询安全性"""
        query_lower = query.lower()
        
        # 检查危险命令
        for cmd in self.restricted_commands:
            if cmd in query_lower:
                return {
                    "safe": False,
                    "reason": f"检测到可能危险的命令: {cmd}"
                }
        
        # 检查敏感信息
        sensitive_patterns = [
            r"\b\d{6}\b",  # 6位数字（可能是密码）
            r"\b\d{3}-\d{4}-\d{4}\b",  # 电话号码
            r"\b\d{18}\b",  # 18位身份证号
        ]
        
        for pattern in sensitive_patterns:
            if re.search(pattern, query):
                return {
                    "safe": False,
                    "reason": "检测到可能的敏感信息"
                }
        
        return {"safe": True, "reason": ""}
```

---

## 🚀 下一步

完成今天的课程后，您需要做到：

1. 构建企业级知识库RAG系统
2. 创建和使用LangChain自定义工具
3. 开发数据库查询和管理工具
4. 构建个人全能助手并集成多种工具
5. 优化助手性能和用户体验

**建议练习**：
1. 为企业知识库添加新的文档类型支持
2. 创建一个新的自定义工具（如股票查询、翻译工具等）
3. 扩展个人助手的功能（如添加笔记管理、健康追踪等）
4. 实现助手的多语言支持

**恭喜完成L2阶段LangChain全部课程！**