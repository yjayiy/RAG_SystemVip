# EduRAG 集成问答系统 - 架构分析

## 系统概述

这是一个基于 MySQL 问答 + RAG (检索增强生成) 的智能教育问答系统，支持多学科知识问答。

---

## 系统架构图

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                  用户界面层                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │ FastAPI Web │  │   WebSocket │  │  静态前端   │  │   CLI 模式   │          │
│  │   接口      │  │   流式接口   │  │  (HTML/JS)  │  │  (交互式)   │          │
│  └──────┬──────┘  └──────┬──────┘  └─────────────┘  └─────────────┘          │
└─────────┼────────────────┼─────────────────────────────────────────────────────┘
          │                │
          └────────┬───────┘
                   │
┌──────────────────▼──────────────────────────────────────────────────────────────┐
│                            应用集成层 (new_main.py)                              │
│                    ┌───────────────────────────┐                                │
│                    │   IntegratedQASystem      │                                │
│                    └──────────────┬────────────┘                                │
│                                   │                                             │
│              ┌────────────────────┼────────────────────┐                       │
│              │                    │                    │                       │
│         问候语检测          会话历史管理       BM25+RAG 路由                     │
│                                                                                 │
└──────────────────┬───────────────────────────────────────────┬──────────────────┘
                   │                                           │
         ┌─────────▼──────────┐                    ┌──────────▼──────────┐
         │    MySQL 问答系统  │                    │     RAG 问答系统     │
         │   (mysql_qa/)      │                    │     (rag_qa/)        │
         └─────────┬──────────┘                    └──────────┬──────────┘
                   │                                           │
    ┌──────────────┼──────────────┐            ┌───────────────┼───────────────┐
    │              │              │            │               │               │
┌───▼───┐    ┌───▼───┐   ┌─────▼──────┐ ┌────▼────┐   ┌──────▼──────┐  ┌────▼────┐
│Redis  │    │ MySQL │   │  BM25检索  │ │向量存储 │   │ RAG 核心   │  │ 文档处理│
│缓存   │    │数据库  │   │           │ │(Milvus)│   │ 系统      │  │ 加载器  │
└───────┘    └───────┘   └────────────┘ └─────────┘   └─────────────┘  └─────────┘
                                                       │
                                          ┌────────────┼────────────┐
                                          │            │            │
                                     ┌────▼───┐  ┌────▼───┐  ┌─────▼────┐
                                     │查询分类│  │策略选择│  │ 提示词   │
                                     │器     │  │器     │  │ 模板    │
                                     └────────┘  └────────┘  └──────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                                基础设施层                                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────────────┐     │
│  │  配置管理   │  │  日志记录   │  │  大语言模型 │  │     向量模型      │     │
│  │  (config)   │  │  (logger)   │  │ (Qwen/Dash) │  │  (BGE-M3/Reranker)│     │
│  └─────────────┘  └─────────────┘  └─────────────┘  └───────────────────┘     │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 模块功能详解

### 1. 应用集成层 (new_main.py)
**核心类**: `IntegratedQASystem`

| 功能 | 描述 |
|------|------|
| 会话管理 | 存储和检索最近 5 轮对话历史到 MySQL |
| 路由决策 | 通过 BM25 检索判断使用 MySQL 答案还是 RAG |
| 流式输出 | 支持 RAG 系统的流式 token 输出 |
| DashScope API | 封装 Qwen 大模型调用 |

**核心方法**:
- `query()`: 主查询方法，负责路由和返回答案
- `_fetch_recent_history()`: 获取会话历史
- `update_session_history()`: 更新会话历史

---

### 2. MySQL 问答系统 (mysql_qa/)

#### 2.1 数据库模块 ([mysql_client.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/mysql_qa/db/mysql_client.py))
**表结构**: `jpkb` (知识库表) + `conversations` (会话表)

| 表 | 字段 | 用途 |
|----|------|------|
| jpkb | id, subject_name, question, answer | 存储预设学科问答对 |
| conversations | id, session_id, question, answer, timestamp | 存储用户对话历史 |

#### 2.2 缓存模块 ([redis_client.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/mysql_qa/cache/redis_client.py))
- 使用 Redis 缓存高频查询的答案
- Key 格式: `answer:{query}`

#### 2.3 检索模块 ([bm25_search.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/mysql_qa/retrieval/bm25_search.py))
- 使用 BM25 算法进行关键词匹配检索
- 阈值判断: 相似度 > 0.85 直接返回 MySQL 答案，否则走 RAG

---

### 3. RAG 问答系统 (rag_qa/)

#### 3.1 向量存储 ([vector_store.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/core/vector_store.py))
**技术栈**: Milvus + BGE-M3

| 功能 | 实现 |
|------|------|
| 混合检索 | 稠密向量(IP) + 稀疏向量(IP) 加权融合 |
| 重排序 | 使用 BGE-Reranker-large 进行结果重排序 |
| 父子块 | 检索子块，返回父块作为上下文 |
| 学科过滤 | 支持按 source 字段筛选学科类别 |

**Milvus Schema**:
```
id (PK), text, dense_vector (1024d), sparse_vector, 
parent_id, parent_content, source, timestamp
```

#### 3.2 RAG 核心系统 ([rag_system.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/core/rag_system.py))
**核心流程**:

1. **查询分类** (`QueryClassifier`): 判断是"通用知识"还是"专业咨询"
   - 通用知识: 直接调用 LLM
   - 专业咨询: 走 RAG 流程

2. **检索策略选择** (`StrategySelector`):
   - 直接检索
   - 回溯问题检索 (Backtracking)
   - 子查询检索 (Subqueries)
   - 假设文档检索 (HyDE)

3. **文档检索与融合**:
   - 执行对应策略的检索
   - 去重、重排序
   - 返回 Top-M 文档作为上下文

4. **答案生成**: 构建 Prompt，调用 LLM 生成答案

#### 3.3 文档处理 ([document_processor.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/core/document_processor.py))
支持多种文档格式:
- PDF ([edu_pdfloader.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/edu_document_loaders/edu_pdfloader.py))
- PPT/PPTX ([edu_pptloader.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/edu_document_loaders/edu_pptloader.py))
- Word ([edu_docloader.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/edu_document_loaders/edu_docloader.py))
- 图片 OCR ([edu_ocr.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/rag_qa/edu_document_loaders/edu_ocr.py))

**分块策略**: 父子块 (Parent-Child Chunking)
- 父块: 1200 字符
- 子块: 300 字符
- 重叠: 50 字符

---

### 4. API 层 ([app.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/app.py))

| 接口 | 方法 | 功能 |
|------|------|------|
| / | GET | 重定向到前端页面 |
| /api/create_session | POST | 创建新会话 |
| /api/history/{session_id} | GET | 获取会话历史 |
| /api/history/{session_id} | DELETE | 清除会话历史 |
| /api/query | POST | 非流式查询 |
| /api/stream | WebSocket | 流式查询 |
| /api/sources | GET | 获取有效学科列表 |

---

### 5. 基础设施层

#### 配置管理 ([base/config.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/base/config.py))
- 从 `config.ini` 读取配置
- 支持 MySQL、Redis、Milvus、LLM 配置

#### 日志记录 ([base/logger.py](file:///d:/BaiduNetdiskDownload/第八阶段/eduRAG项目资料/资料/完整代码/integrated_qa_system/base/logger.py))
- 统一日志格式
- 输出到文件和控制台

---

## 数据流向

### 查询流程

```
用户查询
    │
    ▼
┌─────────────────────────────┐
│   问候语检测 (正则匹配)      │ ──是──> 返回预设回复
└─────────────┬───────────────┘
              │ 否
              ▼
┌─────────────────────────────┐
│   BM25 检索 MySQL 知识库     │
└─────────────┬───────────────┘
              │
      ┌───────┴───────┐
      │ 相似度 >0.85? │
      └───────┬───────┘
          是   │   否
              └───────────┐
                          ▼
              ┌─────────────────────────┐
              │   调用 RAG 系统          │
              └───────────┬─────────────┘
                          │
              ┌───────────▼─────────────┐
              │  1. 查询分类 (BERT)      │
              │  2. 检索策略选择         │
              │  3. 混合检索 (Milvus)    │
              │  4. 重排序 (Reranker)    │
              │  5. LLM 生成答案         │
              └───────────┬─────────────┘
                          │
                          ▼
              ┌─────────────────────────┐
              │   更新会话历史到 MySQL   │
              └───────────┬─────────────┘
                          │
                          ▼
                    返回答案给用户
```

---

## 核心技术栈

| 层级 | 技术 |
|------|------|
| Web 框架 | FastAPI + WebSocket |
| 数据库 | MySQL (知识库/会话), Redis (缓存) |
| 向量数据库 | Milvus |
| 嵌入模型 | BGE-M3 (稠密+稀疏) |
| 重排序模型 | BGE-Reranker-large |
| 查询分类 | BERT (微调模型) |
| 大语言模型 | Qwen (通过 DashScope API) |
| 文档处理 | PyMuPDF, python-pptx, python-docx, RapidOCR |
| 文本分块 | 中文递归分块 + 模型分块 |
| 检索算法 | BM25 + 混合向量检索 + 重排序 |

---

## 支持的学科

- `ai`: 人工智能
- `java`: Java 开发
- `test`: 软件测试
- `ops`: 运维
- `bigdata`: 大数据

---

## 文件结构总览

```
integrated_qa_system/
├── app.py                    # FastAPI 主应用
├── api.py                    # 简化版 API
├── new_main.py               # 集成系统核心
├── config.ini                # 配置文件
├── requirments.txt           # 依赖列表
├── base/                     # 基础模块
│   ├── config.py            # 配置管理
│   └── logger.py            # 日志
├── mysql_qa/                 # MySQL 问答系统
│   ├── db/
│   │   └── mysql_client.py
│   ├── cache/
│   │   └── redis_client.py
│   ├── retrieval/
│   │   └── bm25_search.py
│   └── data/                # CSV 数据
├── rag_qa/                   # RAG 问答系统
│   ├── core/
│   │   ├── rag_system.py
│   │   ├── vector_store.py
│   │   ├── document_processor.py
│   │   ├── query_classifier.py
│   │   ├── strategy_selector.py
│   │   ├── prompts.py
│   │   └── bert_query_classifier/  # 分类模型
│   ├── edu_document_loaders/ # 文档加载器
│   ├── edu_text_spliter/     # 文本分块
│   ├── models/               # 本地模型 (BGE-M3, Reranker)
│   └── data/                 # 待处理文档
└── static/                   # 前端静态文件
    └── src/
```
