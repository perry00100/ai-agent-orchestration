# AI智能体编排与多智能体系统收藏 🐝

> 收藏AI智能体编排、多智能体协作、蜂群智能、混合专家模型等开源项目

## 项目列表

### 1. ruflo（原 claude-flow v3）

**仓库**: [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | **Fork**: [perry00100/ruflo](https://github.com/perry00100/ruflo)

**定位**: 领先的AI智能体元框架（The leading agent meta-harness）

**核心功能**:
- 部署多智能体蜂群（Multi-player Swarms）
- 协调自主工作流
- 构建对话式AI系统
- 自适应记忆 + 自学习智能
- RAG 集成
- 原生支持 Claude Code / Codex / Hermes

**技术亮点**:
- **Hive Mind System**: 蜂群智能系统（12个后台workers）
- **MoE Routing**: 混合专家模型（8个专家）
- **WASM Agent Booster**: 代码转换加速 352x
- **170+ 编排工具**
- **3-tier routing**: 节省75%成本
- **AIDefence**: AI安全层（<10ms威胁检测）

**数据**: ⭐ 63,057 | Fork 7,425 | TypeScript | 最后更新: 2026-07-05

**视频**: B站/抖音 "Gareth-AI系统" 有介绍视频（👍 313 / 💬 2096）

---

### 2. ruvector

**仓库**: [ruvnet/ruvector](https://github.com/ruvnet/ruvector)

**定位**: PostgreSQL 向量数据库扩展

**核心功能**:
- 77+ SQL 函数
- ~61μs 搜索延迟
- 16,400 QPS

**与 ruflo 关系**: ruflo 的向量智能后端

---

### 3. flow-nexus

**仓库**: [ruvnet/flow-nexus](https://github.com/ruvnet/flow-nexus)

**定位**: 云端蜂群部署平台

**核心功能**:
- 云端多智能体部署
- 分布式蜂群协调
- 实时监控与日志

**与 ruflo 关系**: ruflo 的云端部署组件

---

## 技术栈总览

`
ruflo（智能体编排框架）
    ↓
ruvector（向量数据库）
    ↓
flow-nexus（云端部署）
    ↓
AIDefence（安全层）
`

---

## 相关项目

- [claude-flow-modernization-workshop](https://github.com/AsperitasConsulting/claude-flow-modernization-workshop) - 应用现代化工作坊
- [gemini-flow](https://github.com/clduab11/gemini-flow) - Claude-Flow 的 Gemini CLI 移植版

---

## 使用场景

1. **多智能体协作**: 用 ruflo 编排多个 Claude Code 实例
2. **代码生成加速**: WASM Agent Booster 提升 352x
3. **向量搜索**: ruvector 提供高性能 RAG
4. **云端部署**: flow-nexus 部署分布式智能体

---

*创建时间: 2026-07-05 18:30 | 最后更新: 2026-07-05 18:30*
