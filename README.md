# CampusPulse - 校园舆情智能监测系统

CampusPulse 是一个专为高校辅导员和学生工作管理者设计的智能化舆情监测与情感分析平台。

平台能够自动化采集多渠道（微博、知乎、抖音等）的校园相关讨论内容，利用先进的 NLP 技术进行情感倾向分析与风险评估，并通过可视化仪表盘实时呈现校园舆论态势，辅助管理者及时发现潜在风险并做出决策。

> **核心特性**：内置数据采集引擎（无需第三方服务）、多 Agent 协同分析、RAG 知识库增强、全平台舆情覆盖。

## 🛠 技术架构

| 模块 | 技术选型 |
|---|---|
| **前端** | React 19 + Vite + Recharts + React Router |
| **后端** | FastAPI + Uvicorn |
| **AI 引擎** | LangChain + LangGraph + DeepSeek API |
| **数据存储** | MySQL + ChromaDB + HuggingFace Embeddings |
| **数据采集** | httpx + MediaCrawler + Playwright |
| **协议标准** | MCP (Model Context Protocol) |

## ✨ 主要功能

### 1. 全网舆情采集

- **被动热点监测**：实时监控微博热搜、知乎热榜、B站等 12 个主流平台热点，自动筛选涉及校园的关键词内容，掌握全网舆论风向。
- **深度精准爬取（核心）**：基于 **MediaCrawler** 与 **Playwright** 的深度搜索引擎，支持自定义关键词（如 “XX大学 食堂”、“XX大学 评教”），精准覆盖微博、知乎、小红书、抖音、快手、B站、贴吧 7 大平台。
  - *注：支持扫码登录，模拟真实用户行为，数据采集更稳定。*

### 2. 智能情感分析

- **多模态分析引擎**：
  - **快速分析器**：基于词典与规则的毫秒级快速初筛。
  - **深度语义理解**：调用 DeepSeek 大模型进行上下文深度理解与意图识别。
  - **集成投票机制**：结合多种分析结果加权投票，显著提升准确率。

### 3. 多 Agent 协同研判

采用 **LangGraph** 构建的多智能体协作网络：
- **CoordinatorAgent**（指挥官）：统筹调度各路专家 Agent。
- **Sentiment/Topic/Risk Agent**（分析专家）：专项负责情感判定、话题聚类与风险评级。
- **ReviewDecisionAgent**（审核官）：模拟人工审核逻辑，自动根据风险等级排序。
- **KnowledgeAgent**（知识库）：通过 RAG 技术检索校规校纪及历史处置案例，提供决策依据。
- **ReportAgent**（速记员）：自动生成专业的舆情分析报告。

### 4. 决策辅助可视化

提供全方位的可视化管理界面：
- **舆情总览**：关键指标实时看板。
- **监测中心**：多维度数据筛选与查询。
- **预警中心**：高风险事件自动弹窗报警。
- **智能分析**：与 Multi-Agent 系统直接对话交互。
- **报告生成**：一键导出日/周/月度舆情研判报告。

---

## 🚀 快速开始

### 前置要求

- **环境**：Python 3.10+, Node.js 18+, MySQL 8.0+
- **浏览器**：Chrome 或 Edge（用于 CDP 协议调用）

### 1. 安装依赖

**后端依赖**
```bash
# Python
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
# 推荐使用国内镜像加速
# pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

**前端依赖**
```bash
cd web
npm install
cd ..
```

### 2. 系统配置

复制环境变量模板并填入配置：

```bash
cp .env.example .env
```

编辑 `.env` 文件，配置 DeepSeek API 和 MySQL 连接信息（`.env.example` 中已有示例）：

```env
DEEPSEEK_API_KEY=your_api_key_here
DEEPSEEK_API_BASE=https://api.deepseek.com

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password_here
MYSQL_DATABASE=campus_sentiment
```

创建数据库：
```sql
CREATE DATABASE campus_sentiment CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 3. 初始化与启动

**初始化数据** (建表并生成测试数据)
```bash
python scripts/generate_data.py
```

**启动后端服务** (Terminal 1)
```bash
python api/main.py
# 服务地址: http://localhost:8000
# API文档: http://localhost:8000/docs
```

**启动前端服务** (Terminal 2)
```bash
cd web && npm run dev
# 访问地址: http://localhost:5173
```

### 4. 首次采集测试

为了启用深度爬取功能，首次运行需要进行扫码登录：

1. 打开浏览器访问 `http://localhost:8000/docs`。
2. 找到 `POST /api/collector/keyword-crawl` 接口。
3. 点击 "Try it out"，设置 `headless` 为 `false`：
   ```json
   {
     "keywords": ["XX大学"],
     "platforms": ["wb"],
     "max_notes": 5,
     "headless": false,
     "import_to_db": true
   }
   ```
4. 点击 "Execute"，系统将自动打开浏览器，请扫描二维码登录微博。
5. 登录成功后，后续任务即可将 `headless` 设为 `true` 进行后台静默采集。

### 支持的爬取平台

| 代码 | 平台 | 代码 | 平台 |
|---|---|---|---|
| `wb` | 微博 | `dy` | 抖音 |
| `zhihu` | 知乎 | `ks` | 快手 |
| `xhs` | 小红书 | `bili` | B站 |
| `tieba` | 贴吧 | | |

---

## 🐳 Docker 部署 (推荐)

适合云服务器快速部署。

### 1. 配置环境

```bash
cp .env.example .env
# 确保填写了 DEEPSEEK_API_KEY 和 MYSQL_PASSWORD
```

### 2. 一键启动

```bash
docker compose up -d --build
```

- **前端访问**：`http://服务器IP/`
- **后端文档**：`http://服务器IP:8000/docs`
- **数据库端口**：3306 (默认暴露，可按需关闭)

### 3. 常用运维命令

```bash
# 查看日志
docker compose logs -f

# 更新代码并重建
git pull
docker compose up -d --build

# 停止服务
docker compose down
```

---

## 📂 项目结构概览

```
CampusPulse/
├── api/                    # FastAPI 接口定义
├── src/
│   ├── agents/             # LangGraph 智能体定义
│   ├── crawler/            # 爬虫与数据采集模块
│   ├── database/           # 数据库模型与连接
│   ├── sentiment/          # 情感分析核心算法
│   ├── workflows/          # 工作流编排
│   ├── services/           # 业务逻辑服务
│   ├── skills/             # 可插拔工具技能
│   └── config.py           # 全局配置
├── web/                    # React 前端项目
│   ├── src/pages/          # 页面组件
│   └── src/services/       # 前端 API 请求
├── scripts/                # 辅助脚本
└── docker-compose.yml      # 全栈部署编排
```

## ❓ 常见问题 (FAQ)

**Q: 扫码登录时浏览器没有响应？**
A: 正常现象，请等待页面资源加载完成。如果二维码过期，请关闭弹出的浏览器窗口，在 Swagger 中重新点击 Execute。

**Q: 采集任务执行报错 "Browser closed unexpectedly"?**
A: 开发环境下，`uvicorn` 的自动重载机制可能会错误地杀死爬虫子进程。请确保 `api/main.py` 启动参数中包含 `reload_excludes=["**/MediaCrawler/**"]`。

**Q: MediaCrawler 目录为空？**
A: 请确保 submodule 已正确拉取，或手动执行：
`git clone https://github.com/NanmiCoder/MediaCrawler "src/crawler/MediaCrawler"`

**Q: 修改了关键词没生效？**
A: 只有新采集的数据会应用新关键词。后端默认关键词配置在 `src/crawler/crawler_pipeline.py`，前端采集页面的预设词在 `web/src/pages/CollectorPage.jsx`。

## 📄 开源许可

本项目遵循 MIT 许可证。
深度爬取引擎基于 [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)，请遵守其相关开源协议及各平台的使用规范。
