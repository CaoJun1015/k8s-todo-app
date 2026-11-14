# RAG 知识库搭建完整指南

> **适用人群**：有 Python 基础、了解机器学习概念的开发者/运维人员  
> **预计学习时间**：16-20 小时  
> **学习曲线**：中等偏高（需要理解 Embedding、向量检索等概念）  
> **成本估算**：开发测试阶段约 50-200 元/月（主要来自 LLM API 调用）

---

## 一、什么是 RAG

### 1.1 大语言模型的局限

你可能已经发现，直接问 ChatGPT 关于公司内部文档的问题，它会一本正经地胡说八道。这是因为：

1. **知识截止**：模型训练数据有时间截止点，不知道最新的信息
2. **缺乏私有知识**：模型不知道你的公司文档、内部 wiki、产品手册
3. **幻觉问题**：模型会"编造"看起来合理但实际错误的内容

### 1.2 RAG 的核心思想

RAG（Retrieval-Augmented Generation，检索增强生成）的思路很直接：

**先检索，再生成。**

```
用户提问 → 检索相关文档片段 → 将片段作为上下文 → LLM 生成回答
```

类比一下：你问同事一个问题，同事先去翻手册找到相关章节，然后基于手册内容回答你。这比同事凭记忆回答要准确得多。

### 1.3 RAG vs 微调（Fine-tuning）

| 维度 | RAG | 微调 |
|------|-----|------|
| **原理** | 外部检索补充上下文 | 调整模型参数学习新知识 |
| **成本** | 低（只需向量数据库） | 高（需要 GPU 训练） |
| **更新频率** | 实时（更新文档即可） | 需要重新训练 |
| **可解释性** | 高（可以追溯到源文档） | 低（黑盒） |
| **适用场景** | 知识问答、文档检索 | 风格迁移、特定任务优化 |
| **推荐选择** | **大多数场景首选** | 特定需求才考虑 |

**结论**：对于企业知识库场景，RAG 是更实用、更经济的方案。

---

## 二、技术架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         RAG 系统架构                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   文档源      │    │   文档处理    │    │   向量数据库  │       │
│  │  (PDF/Word/  │───>│  分块/清洗/   │───>│  (Chroma/    │       │
│  │   Markdown)  │    │  Embedding   │    │   Milvus)    │       │
│  └──────────────┘    └──────────────┘    └──────┬───────┘       │
│                                                  │               │
│                                                  ▼               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   用户界面    │<───│   LLM 生成    │<───│   检索模块    │       │
│  │  (Web/API)   │    │  (GPT/Claude/│    │  (相似度     │       │
│  │              │    │   开源模型)   │    │   搜索)      │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 核心组件

1. **文档加载器（Document Loader）**：读取各种格式的文档
2. **文本分块器（Text Splitter）**：将长文档切分成合适大小的片段
3. **嵌入模型（Embedding Model）**：将文本转换为向量表示
4. **向量数据库（Vector Database）**：存储和检索向量
5. **检索器（Retriever）**：根据查询找到最相关的文档片段
6. **语言模型（LLM）**：基于检索结果生成回答

---

## 三、文档处理与分块策略

### 3.1 文档加载

```python
# 安装依赖
# pip install langchain langchain-community unstructured

from langchain_community.document_loaders import (
    PyPDFLoader,
    Docx2txtLoader,
    TextLoader,
    DirectoryLoader,
    UnstructuredMarkdownLoader
)

# 加载单个 PDF
loader = PyPDFLoader("docs/产品手册.pdf")
pages = loader.load()
print(f"共加载 {len(pages)} 页")
print(f"第一页内容：{pages[0].page_content[:200]}")

# 批量加载目录下所有文档
loader = DirectoryLoader(
    "./docs",
    glob="**/*.md",
    loader_cls=UnstructuredMarkdownLoader,
    show_progress=True
)
documents = loader.load()

# 加载 Word 文档
loader = Docx2txtLoader("docs/需求文档.docx")
docs = loader.load()
```

### 3.2 文本分块策略

分块是 RAG 的关键环节。块太大，检索不精确；块太小，丢失上下文。

```python
from langchain.text_splitter import (
    RecursiveCharacterTextSplitter,
    CharacterTextSplitter,
    MarkdownHeaderTextSplitter
)

# 方案1：递归字符分块（最常用）
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,        # 每个块的最大字符数
    chunk_overlap=50,      # 块之间的重叠字符数
    length_function=len,
    separators=["\n\n", "\n", "。", "！", "？", ".", " ", ""]
)
chunks = splitter.split_documents(documents)

# 方案2：按 Markdown 标题分块（保留结构）
headers_to_split_on = [
    ("#", "一级标题"),
    ("##", "二级标题"),
    ("###", "三级标题"),
]
markdown_splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on=headers_to_split_on
)
md_chunks = markdown_splitter.split_text(open("README.md").read())

# 方案3：语义分块（更智能，但更慢）
# pip install langchain-experimental
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai import OpenAIEmbeddings

semantic_splitter = SemanticChunker(
    OpenAIEmbeddings(),
    breakpoint_threshold_type="percentile"
)
semantic_chunks = semantic_splitter.split_documents(documents)
```

**分块策略建议**：

| 文档类型 | 推荐块大小 | 重叠大小 | 分块方式 |
|---------|-----------|---------|---------|
| 技术文档 | 500-800 字符 | 50-100 | 按标题+递归 |
| 法律合同 | 1000-1500 字符 | 100-200 | 按段落 |
| FAQ | 200-400 字符 | 0 | 按问答对 |
| 代码文件 | 按函数/类 | 0 | 按语法结构 |

### 3.3 文档清洗

```python
import re

def clean_text(text: str) -> str:
    """清洗文档文本"""
    # 移除多余空白
    text = re.sub(r'\s+', ' ', text)
    # 移除特殊字符（保留中文、英文、数字、常用标点）
    text = re.sub(r'[^\w\s\u4e00-\u9fff，。！？、；：""''（）]', '', text)
    # 移除页眉页脚常见模式
    text = re.sub(r'第\d+页.*?共\d+页', '', text)
    return text.strip()

# 应用清洗
for doc in documents:
    doc.page_content = clean_text(doc.page_content)
```

---

## 四、Embedding 模型选择

### 4.1 什么是 Embedding

Embedding 是将文本转换为数学向量的过程。语义相似的文本，向量距离更近。

```
"猫坐在垫子上" → [0.2, -0.1, 0.5, ..., 0.3]  (1536维向量)
"小猫趴在地毯上" → [0.19, -0.12, 0.48, ..., 0.28]  (相似)
"今天天气很好" → [-0.3, 0.4, -0.1, ..., 0.7]  (不相似)
```

### 4.2 主流 Embedding 模型对比

| 模型 | 维度 | 中文效果 | 价格 | 推荐场景 |
|------|------|---------|------|---------|
| OpenAI text-embedding-3-small | 1536 | 良好 | $0.02/1M tokens | 英文为主 |
| OpenAI text-embedding-3-large | 3072 | 良好 | $0.13/1M tokens | 高精度需求 |
| 智源 BGE-large-zh | 1024 | **优秀** | 免费 | **中文首选** |
| 智源 BGE-M3 | 1024 | 优秀 | 免费 | 多语言混合 |
| 通义千问 text-embedding-v3 | 1024 | 优秀 | ¥0.0007/千tokens | 阿里云生态 |
| Cohere embed-v3 | 1024 | 良好 | $0.1/1M tokens | 多语言 |

### 4.3 代码实现

```python
# 方案1：使用 OpenAI Embedding
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small",
    openai_api_key="your-api-key"
)

# 方案2：使用本地 BGE 模型（推荐中文场景）
# pip install sentence-transformers
from langchain_huggingface import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="BAAI/bge-large-zh-v1.5",
    model_kwargs={'device': 'cpu'},  # 或 'cuda' 使用 GPU
    encode_kwargs={'normalize_embeddings': True}
)

# 方案3：使用通义千问 Embedding
# pip install dashscope
from langchain_community.embeddings import DashScopeEmbeddings

embeddings = DashScopeEmbeddings(
    model="text-embedding-v3",
    dashscope_api_key="your-api-key"
)

# 测试 Embedding
text = "什么是容器化技术？"
vector = embeddings.embed_query(text)
print(f"向量维度：{len(vector)}")
print(f"前5个值：{vector[:5]}")
```

**本地 vs API 的选择**：

- **本地部署**：数据不出内网，适合敏感数据；需要 GPU 获得较好性能
- **API 调用**：无需管理模型，质量稳定；有网络延迟和数据安全考虑

---

## 五、向量数据库选型

### 5.1 主流向量数据库对比

| 数据库 | 类型 | 适合规模 | 特点 | 推荐场景 |
|--------|------|---------|------|---------|
| **Chroma** | 嵌入式 | <100万向量 | 零配置、Python 原生 | 快速原型、小规模应用 |
| **Milvus** | 分布式 | 千万级+ | 高性能、可扩展 | 生产环境、大规模应用 |
| **Qdrant** | 独立服务 | 百万级 | Rust 实现、高性能 | 中大规模、性能敏感 |
| **FAISS** | 库 | 千万级 | Facebook 开源、纯内存 | 研究、嵌入到应用 |
| **Weaviate** | 独立服务 | 百万级 | GraphQL API、多模态 | 需要丰富查询能力 |
| **Pinecone** | 云服务 | 任意规模 | 全托管、易用 | 不想运维、预算充足 |

### 5.2 Chroma（推荐入门）

```python
# pip install chromadb langchain-chroma

from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings

# 初始化 Embedding
embeddings = OpenAIEmbeddings()

# 创建向量数据库（持久化到本地）
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db",
    collection_name="knowledge_base"
)

# 添加文档
vectorstore.add_documents(new_chunks)

# 相似度搜索
results = vectorstore.similarity_search(
    "如何配置 Kubernetes 集群？",
    k=4  # 返回最相似的4个结果
)

for doc in results:
    print(f"来源：{doc.metadata.get('source', '未知')}")
    print(f"内容：{doc.page_content[:200]}...")
    print("---")

# 带分数的搜索
results_with_scores = vectorstore.similarity_search_with_score(
    "如何配置 Kubernetes 集群？",
    k=4
)
for doc, score in results_with_scores:
    print(f"相似度分数：{score:.4f}")
    print(f"内容：{doc.page_content[:100]}...")
```

### 5.3 Milvus（推荐生产）

```bash
# 使用 Docker 启动 Milvus
docker run -d \
  --name milvus-standalone \
  -p 19530:19530 \
  -p 9091:9091 \
  -v /opt/milvus:/var/lib/milvus \
  milvusdb/milvus:latest \
  milvus run standalone
```

```python
# pip install pymilvus langchain-milvus

from langchain_milvus import Milvus
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings()

# 连接 Milvus 并创建向量库
vectorstore = Milvus.from_documents(
    documents=chunks,
    embedding=embeddings,
    connection_args={"host": "localhost", "port": "19530"},
    collection_name="knowledge_base",
    index_params={
        "metric_type": "L2",
        "index_type": "IVF_FLAT",
        "params": {"nlist": 1024}
    }
)

# 搜索
results = vectorstore.similarity_search("容器化技术", k=4)
```

### 5.4 Qdrant

```bash
# 使用 Docker 启动 Qdrant
docker run -d \
  --name qdrant \
  -p 6333:6333 \
  -p 6334:6334 \
  -v /opt/qdrant:/qdrant/storage \
  qdrant/qdrant
```

```python
# pip install qdrant-client langchain-qdrant

from langchain_qdrant import QdrantVectorStore
from langchain_openai import OpenAIEmbeddings
from qdrant_client import QdrantClient

embeddings = OpenAIEmbeddings()

# 连接 Qdrant
client = QdrantClient(url="http://localhost:6333")

# 创建向量库
vectorstore = QdrantVectorStore.from_documents(
    documents=chunks,
    embedding=embeddings,
    url="http://localhost:6333",
    collection_name="knowledge_base"
)

# 搜索
results = vectorstore.similarity_search("Docker 容器", k=4)
```

---

## 六、LangChain 实现完整 RAG 流程

### 6.1 安装依赖

```bash
pip install langchain langchain-openai langchain-community langchain-chroma
pip install unstructured pypdf docx2txt
pip install sentence-transformers
pip install gradio  # 用于 Web 界面
```

### 6.2 完整实现代码

```python
"""
RAG 知识库完整实现
"""
import os
from typing import List
from pathlib import Path

from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_chroma import Chroma
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import (
    DirectoryLoader,
    PyPDFLoader,
    Docx2txtLoader,
    TextLoader,
    UnstructuredMarkdownLoader
)
from langchain.chains import RetrievalQA
from langchain.prompts import PromptTemplate
from langchain.schema import Document


class KnowledgeBase:
    """RAG 知识库类"""
    
    def __init__(
        self,
        docs_dir: str = "./docs",
        db_dir: str = "./chroma_db",
        embedding_model: str = "openai",  # 或 "local"
        chunk_size: int = 500,
        chunk_overlap: int = 50
    ):
        self.docs_dir = Path(docs_dir)
        self.db_dir = Path(db_dir)
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap
        
        # 初始化 Embedding
        if embedding_model == "openai":
            self.embeddings = OpenAIEmbeddings(
                model="text-embedding-3-small"
            )
        else:
            from langchain_huggingface import HuggingFaceEmbeddings
            self.embeddings = HuggingFaceEmbeddings(
                model_name="BAAI/bge-large-zh-v1.5",
                model_kwargs={'device': 'cpu'},
                encode_kwargs={'normalize_embeddings': True}
            )
        
        # 初始化 LLM
        self.llm = ChatOpenAI(
            model="gpt-4o-mini",
            temperature=0,
            max_tokens=2000
        )
        
        # 初始化或加载向量数据库
        self.vectorstore = None
        self.qa_chain = None
        
    def load_documents(self) -> List[Document]:
        """加载文档"""
        loaders = {
            "*.pdf": PyPDFLoader,
            "*.docx": Docx2txtLoader,
            "*.txt": TextLoader,
            "*.md": UnstructuredMarkdownLoader
        }
        
        all_documents = []
        for glob_pattern, loader_cls in loaders.items():
            loader = DirectoryLoader(
                self.docs_dir,
                glob=f"**/{glob_pattern}",
                loader_cls=loader_cls,
                show_progress=True
            )
            documents = loader.load()
            all_documents.extend(documents)
            print(f"加载 {glob_pattern}: {len(documents)} 个文档")
        
        print(f"共加载 {len(all_documents)} 个文档")
        return all_documents
    
    def split_documents(self, documents: List[Document]) -> List[Document]:
        """文档分块"""
        splitter = RecursiveCharacterTextSplitter(
            chunk_size=self.chunk_size,
            chunk_overlap=self.chunk_overlap,
            length_function=len,
            separators=["\n\n", "\n", "。", "！", "？", ".", " ", ""]
        )
        
        chunks = splitter.split_documents(documents)
        print(f"分块完成：{len(chunks)} 个块")
        return chunks
    
    def build_index(self, force_rebuild: bool = False):
        """构建向量索引"""
        if self.db_dir.exists() and not force_rebuild:
            print("加载已有向量数据库...")
            self.vectorstore = Chroma(
                persist_directory=str(self.db_dir),
                embedding_function=self.embeddings,
                collection_name="knowledge_base"
            )
        else:
            print("构建新的向量数据库...")
            documents = self.load_documents()
            chunks = self.split_documents(documents)
            
            self.vectorstore = Chroma.from_documents(
                documents=chunks,
                embedding=self.embeddings,
                persist_directory=str(self.db_dir),
                collection_name="knowledge_base"
            )
            print("向量数据库构建完成！")
        
        # 初始化 QA 链
        self._setup_qa_chain()
    
    def _setup_qa_chain(self):
        """设置问答链"""
        # 自定义 Prompt
        prompt_template = """基于以下上下文信息回答问题。如果上下文中没有相关信息，请说"根据已有资料，我无法回答这个问题"。

上下文：
{context}

问题：{question}

回答："""
        
        PROMPT = PromptTemplate(
            template=prompt_template,
            input_variables=["context", "question"]
        )
        
        # 创建检索器
        retriever = self.vectorstore.as_retriever(
            search_type="similarity",
            search_kwargs={"k": 4}
        )
        
        # 创建 QA 链
        self.qa_chain = RetrievalQA.from_chain_type(
            llm=self.llm,
            chain_type="stuff",
            retriever=retriever,
            return_source_documents=True,
            chain_type_kwargs={"prompt": PROMPT}
        )
    
    def query(self, question: str) -> dict:
        """查询知识库"""
        if not self.qa_chain:
            raise ValueError("请先调用 build_index() 构建索引")
        
        result = self.qa_chain.invoke({"query": question})
        
        return {
            "answer": result["result"],
            "sources": [
                {
                    "content": doc.page_content[:200],
                    "source": doc.metadata.get("source", "未知")
                }
                for doc in result["source_documents"]
            ]
        }
    
    def add_documents(self, new_docs_dir: str):
        """增量添加文档"""
        if not self.vectorstore:
            raise ValueError("请先调用 build_index() 初始化")
        
        loader = DirectoryLoader(
            new_docs_dir,
            glob="**/*.*",
            loader_cls=TextLoader
        )
        new_docs = loader.load()
        chunks = self.split_documents(new_docs)
        
        self.vectorstore.add_documents(chunks)
        print(f"成功添加 {len(chunks)} 个新文档块")


# 使用示例
if __name__ == "__main__":
    # 初始化知识库
    kb = KnowledgeBase(
        docs_dir="./docs",
        db_dir="./chroma_db",
        embedding_model="local",  # 使用本地模型，无需 API Key
        chunk_size=500,
        chunk_overlap=50
    )
    
    # 构建索引
    kb.build_index(force_rebuild=False)
    
    # 查询
    result = kb.query("什么是 Kubernetes？")
    print("回答：", result["answer"])
    print("\n参考来源：")
    for source in result["sources"]:
        print(f"- {source['source']}: {source['content'][:100]}...")
```

---

## 七、前端界面集成

### 7.1 使用 Gradio 快速搭建 Web 界面

```python
"""
RAG 知识库 Web 界面
"""
import gradio as gr
from knowledge_base import KnowledgeBase

# 初始化知识库
kb = KnowledgeBase(docs_dir="./docs", embedding_model="local")
kb.build_index()

def chat(message, history):
    """对话函数"""
    result = kb.query(message)
    
    # 格式化回答
    answer = result["answer"]
    sources = result["sources"]
    
    # 添加来源信息
    if sources:
        answer += "\n\n**参考来源：**\n"
        for i, source in enumerate(sources, 1):
            answer += f"{i}. {source['source']}\n"
    
    return answer

# 创建界面
demo = gr.ChatInterface(
    fn=chat,
    title="📚 企业知识库问答系统",
    description="基于 RAG 技术的智能问答系统，可以回答关于公司文档的问题",
    examples=[
        "如何申请年假？",
        "公司的报销流程是什么？",
        "Kubernetes 集群如何扩容？"
    ],
    theme=gr.themes.Soft()
)

# 启动服务
demo.launch(
    server_name="0.0.0.0",
    server_port=7860,
    share=False  # 设为 True 可生成公网链接
)
```

### 7.2 使用 Streamlit 搭建界面

```python
"""
Streamlit RAG 界面
"""
import streamlit as st
from knowledge_base import KnowledgeBase

st.set_page_config(
    page_title="知识库问答",
    page_icon="📚",
    layout="wide"
)

st.title("📚 企业知识库问答系统")

# 初始化知识库
@st.cache_resource
def load_knowledge_base():
    kb = KnowledgeBase(docs_dir="./docs", embedding_model="local")
    kb.build_index()
    return kb

kb = load_knowledge_base()

# 侧边栏
with st.sidebar:
    st.header("设置")
    k_results = st.slider("返回结果数量", 1, 10, 4)
    st.divider()
    st.header("文档管理")
    uploaded_files = st.file_uploader(
        "上传文档",
        type=["pdf", "docx", "txt", "md"],
        accept_multiple_files=True
    )
    if uploaded_files and st.button("处理文档"):
        with st.spinner("处理中..."):
            # 保存并处理上传的文件
            st.success(f"已上传 {len(uploaded_files)} 个文件")

# 对话历史
if "messages" not in st.session_state:
    st.session_state.messages = []

# 显示历史消息
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# 用户输入
if prompt := st.chat_input("请输入你的问题"):
    # 显示用户消息
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)
    
    # 生成回答
    with st.chat_message("assistant"):
        with st.spinner("思考中..."):
            result = kb.query(prompt)
            answer = result["answer"]
            
            # 显示回答
            st.markdown(answer)
            
            # 显示来源
            with st.expander("查看参考来源"):
                for source in result["sources"]:
                    st.write(f"**{source['source']}**")
                    st.write(source["content"])
                    st.divider()
    
    st.session_state.messages.append({"role": "assistant", "content": answer})
```

---

## 八、评估与优化

### 8.1 评估指标

```python
"""
RAG 系统评估
"""
from typing import List, Dict
import numpy as np

class RAGEvaluator:
    """RAG 评估器"""
    
    def __init__(self, knowledge_base):
        self.kb = knowledge_base
    
    def evaluate_retrieval(
        self,
        test_cases: List[Dict],
        k: int = 4
    ) -> Dict:
        """评估检索质量"""
        hits = 0
        mrr_scores = []
        
        for case in test_cases:
            query = case["query"]
            expected_sources = case["expected_sources"]
            
            # 获取检索结果
            results = self.kb.vectorstore.similarity_search_with_score(
                query, k=k
            )
            retrieved_sources = [
                doc.metadata.get("source", "") for doc, _ in results
            ]
            
            # 计算命中率
            hit = any(
                source in retrieved_sources 
                for source in expected_sources
            )
            if hit:
                hits += 1
            
            # 计算 MRR (Mean Reciprocal Rank)
            for i, source in enumerate(retrieved_sources):
                if source in expected_sources:
                    mrr_scores.append(1 / (i + 1))
                    break
            else:
                mrr_scores.append(0)
        
        return {
            "hit_rate": hits / len(test_cases),
            "mrr": np.mean(mrr_scores),
            "test_cases": len(test_cases)
        }
    
    def evaluate_generation(
        self,
        test_cases: List[Dict]
    ) -> Dict:
        """评估生成质量"""
        correct = 0
        
        for case in test_cases:
            result = self.kb.query(case["query"])
            answer = result["answer"].lower()
            
            # 简单的关键词匹配（实际项目中可以用 LLM 评估）
            if any(
                keyword.lower() in answer 
                for keyword in case["expected_keywords"]
            ):
                correct += 1
        
        return {
            "accuracy": correct / len(test_cases),
            "test_cases": len(test_cases)
        }


# 使用示例
evaluator = RAGEvaluator(kb)

# 定义测试用例
test_cases = [
    {
        "query": "如何申请年假？",
        "expected_sources": ["HR手册.pdf"],
        "expected_keywords": ["年假", "申请", "OA"]
    },
    {
        "query": "Kubernetes 集群如何扩容？",
        "expected_sources": ["运维手册.md"],
        "expected_keywords": ["扩容", "节点", "kubectl"]
    }
]

# 评估
retrieval_metrics = evaluator.evaluate_retrieval(test_cases)
generation_metrics = evaluator.evaluate_generation(test_cases)

print("检索评估：", retrieval_metrics)
print("生成评估：", generation_metrics)
```

### 8.2 优化策略

#### 8.2.1 检索优化

```python
# 策略1：混合检索（向量 + 关键词）
from langchain.retrievers import EnsembleRetriever
from langchain_community.retrievers import BM25Retriever

# BM25 关键词检索
bm25_retriever = BM25Retriever.from_documents(chunks)
bm25_retriever.k = 4

# 向量检索
vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 4})

# 混合检索
ensemble_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_retriever],
    weights=[0.3, 0.7]  # BM25 权重 30%，向量权重 70%
)

# 策略2：重排序（Reranking）
# pip install cohere
from langchain.retrievers import ContextualCompressionRetriever
from langchain_cohere import CohereRerank

compressor = CohereRerank(model="rerank-v3.5", top_n=3)
compression_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=vector_retriever
)

# 策略3：查询改写
from langchain.prompts import ChatPromptTemplate

query_rewrite_prompt = ChatPromptTemplate.from_template(
    """请将以下用户问题改写为更适合检索的形式，保持原意但更具体：
    
原问题：{query}

改写后的问题："""
)
```

#### 8.2.2 分块优化

```python
# 语义分块
from langchain_experimental.text_splitter import SemanticChunker

semantic_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile",
    breakpoint_threshold_amount=95
)

# 父子分块（Parent-Child Chunking）
# 小块用于检索，大块用于上下文
small_splitter = RecursiveCharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=20
)
large_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=100
)
```

#### 8.2.3 Prompt 优化

```python
# 更好的 Prompt 模板
RAG_PROMPT = """你是一个专业的知识库助手。请严格基于以下参考资料回答问题。

规则：
1. 只使用参考资料中的信息回答，不要添加任何推测
2. 如果参考资料中没有相关信息，明确说明"根据现有资料无法回答"
3. 回答时引用具体的来源文档
4. 使用清晰、专业的语言

参考资料：
{context}

用户问题：{question}

请提供准确、有据可查的回答："""
```

---

## 九、生产部署建议

### 9.1 部署架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    生产部署架构                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   Nginx      │    │   FastAPI    │    │   Worker     │       │
│  │  (负载均衡)  │───>│  (API 服务)  │───>│  (异步任务)  │       │
│  └──────────────┘    └──────┬───────┘    └──────────────┘       │
│                             │                                   │
│                             ▼                                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   Redis      │    │   Milvus     │    │   MinIO      │       │
│  │  (缓存)      │    │  (向量库)    │    │  (文档存储)  │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 Docker Compose 配置

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - MILVUS_HOST=milvus
      - REDIS_HOST=redis
    depends_on:
      - milvus
      - redis
    volumes:
      - ./docs:/app/docs
      - ./models:/app/models
  
  milvus:
    image: milvusdb/milvus:latest
    ports:
      - "19530:19530"
    volumes:
      - milvus_data:/var/lib/milvus
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
  
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - api

volumes:
  milvus_data:
  redis_data:
```

### 9.3 监控指标

```python
# 需要监控的关键指标
metrics = {
    "retrieval_latency": "检索延迟（目标 < 200ms）",
    "generation_latency": "生成延迟（目标 < 3s）",
    "retrieval_hit_rate": "检索命中率（目标 > 80%）",
    "answer_accuracy": "回答准确率（目标 > 85%）",
    "vector_db_size": "向量数据库大小",
    "embedding_cache_hit": "Embedding 缓存命中率"
}
```

---

## 十、成本估算

### 开发测试阶段

| 项目 | 成本 |
|------|------|
| LLM API（GPT-4o-mini） | ¥50-100/月（测试用量） |
| Embedding API | ¥10-20/月 |
| 云服务器（可选） | ¥50-100/月 |
| **合计** | **¥100-200/月** |

### 生产环境

| 规模 | LLM 成本 | 基础设施 | 合计 |
|------|---------|---------|------|
| 小型（<1万文档） | ¥500-1000/月 | ¥200-500/月 | ¥700-1500/月 |
| 中型（1-10万文档） | ¥2000-5000/月 | ¥500-2000/月 | ¥2500-7000/月 |
| 大型（>10万文档） | 定制报价 | ¥2000+/月 | 按需评估 |

**省钱技巧**：
1. 使用开源 Embedding 模型（BGE）替代 API
2. 实现语义缓存，避免重复查询
3. 非高峰期使用更便宜的模型
4. 合理设置 max_tokens 限制输出长度

---

## 十一、学习资源

### 官方文档
- [LangChain 文档](https://python.langchain.com/)
- [Chroma 文档](https://docs.trychroma.com/)
- [Milvus 文档](https://milvus.io/docs)
- [LlamaIndex 文档](https://docs.llamaindex.ai/)

### 推荐课程
- [LangChain 官方教程](https://python.langchain.com/docs/tutorials/)
- [DeepLearning.AI - Building Systems with ChatGPT](https://www.deeplearning.ai/short-courses/)

### 开源项目参考
- [PrivateGPT](https://github.com/zylon-ai/private-gpt) - 私有化 RAG 方案
- [RAGFlow](https://github.com/infiniflow/ragflow) - 开源 RAG 引擎
- [FastGPT](https://github.com/labring/FastGPT) - 可视化 RAG 平台

### 社区
- [LangChain Discord](https://discord.gg/langchain)
- [RAG 相关论文](https://arxiv.org/abs/2005.11401)（原始 RAG 论文）

---

> **最后的建议**：RAG 技术在快速发展，保持关注最新的技术进展。从简单的原型开始，逐步优化检索和生成质量。记住，**数据质量决定上限，技术方案决定下限**。先把文档处理好，再考虑花哨的技术方案。
