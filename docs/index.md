---
# https://vitepress.dev/reference/default-theme-home-page
layout: home

hero:
  name: "能源管理Agent"
  text: "基于AI Agent的能源管理与分析平台"
  tagline: 基于 LangGraph v1 + Vue.js + FastAPI + LightRAG，构建能源数据、设备监控与智能分析一体化平台
  image:
    src: /bb.png
    alt: 能源管理Agent
  actions:
    - theme: brand
      text: 快速开始
      link: /intro/quick-start
    - theme: alt
      text: 智能体开发
      link: /agents/agents-config

features:
  - title: ⚡ 能源监控
    details: 全天候能源数据实时监控与告警，支持多维度能耗分析与趋势预测
  - title: 🔧 智能分析
    details: 基于大模型的能源数据分析，提供优化建议与决策支持
  - title: 📊 设备管理
    details: 支持主流工业协议的设备接入管理，统一监控设备运行状态
---

## 项目定位

能源管理Agent 不是单一的监控面板，而是一个面向能源管理场景的 AI Agent 平台。它把 AI Agent、知识库、知识图谱和设备管理放在同一套系统里，适合从能源监控到智能分析的全链路场景。

你可以用它完成这些事情：

- 构建面向能源车间的智能监控与AI分析系统
- 将设备手册、运维文档、能源数据转为可检索、可推理的知识资产
- 基于 LangGraph v1 搭建多智能体协作系统，实现能源管理自动化
- 为能源管理系统提供可管理、可扩展的 AI 能力底座

## 文档入口

- [快速开始](/intro/quick-start)：完成环境初始化、容器启动与首次登录
- [项目简介](/intro/project-overview)：了解整体定位、技术栈与核心能力
- [知识库与知识图谱](/intro/knowledge-base)：查看知识导入、检索与图谱能力
- [智能体开发](/agents/agents-config)：配置 Agent、Tools、MCP、Skills 与中间件
- [生产部署](/advanced/deployment)：了解部署方式与上线建议
