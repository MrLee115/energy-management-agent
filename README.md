<div align="center">
<h1>能源管理Agent - 基于AI Agent的能源管理与分析平台</h1>

[![](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=ffffff)](docker-compose.yml)
[![License](https://img.shields.io/github/license/bitcookies/winrar-keygen.svg?logo=github)](LICENSE)

</div>

## 核心特性

- **智能能源监控**：基于 AI Agent 实时监控能源消耗、设备运行状态，支持异常告警与趋势预测
- **知识库（RAG）**：存储能源行业知识、设备手册、运维规范，支持 Embedding / Rerank 配置
- **智能分析**：基于大模型对能源数据进行深度分析，提供优化建议与决策支持
- **设备管理**：支持主流工业协议的设备接入，统一管理能源相关设备
- **平台与工程化**：Vue + FastAPI 架构，支持 Docker 与生产级部署

## 你可以用能源管理Agent做什么？

- 构建 **面向能源车间的智能监控与分析系统**
- 将设备手册 / 运维文档 / 能源数据快速转化为可查询的知识库
- 使用 AI Agent 进行能源消耗分析、异常检测与优化建议
- 搭建多智能体协作系统，实现能源管理的自动化与智能化

## 最新动态

<details>
<summary>[2026/05] v1.0.0 版本发布</summary>

### 新增

- 基于大模型技术的能源管理专用平台，融合知识库与AI Agent能力
- 全面去除原项目品牌信息，重新定制为能源管理Agent
- 优化智能体配置，预置能源管理相关工具与技能
- 完善能源数据分析与可视化能力

</details>

## 快速开始

克隆代码，并初始化

```
git clone <your-repo-url>
cd 能源车间知识管理工具

# Linux/macOS
./scripts/init.sh

# Windows PowerShell
.\scripts\init.ps1
```

然后需要使用 docker 启动项目

```
docker compose up --build
```

等待启动完成后，访问 `http://localhost:5173`

## 技术架构

| 层级 | 技术 | 用途 |
|------|------|------|
| 前端 | Vue.js 3, Vite, Ant Design Vue | 现代响应式 UI 框架与组件库 |
| 后端 API | FastAPI, Uvicorn | 高性能异步 Python Web 框架 |
| Agent 框架 | LangGraph v1 | 声明式 Agent 编排与状态管理 |
| 知识库 | LightRAG, Milvus | 基于向量存储的 RAG 实现 |
| 图数据库 | Neo4j | 知识图谱存储与查询 |
| 文档处理 | MinerU, PaddleX, RapidOCR | 多格式文档解析与 OCR |
| 任务队列 | Redis, PostgreSQL Workers | 异步任务处理 |
| 对象存储 | MinIO | 文件与文档存储 |
| 关系型数据库 | PostgreSQL | 元数据与用户数据持久化 |
| 部署 | Docker, Docker Compose | 容器化部署与编排 |

## 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

---

<div align="center">

**让能源管理更智能、更高效、更可控**

</div>
