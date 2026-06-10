<p align="center">
  <img src="logo.jpg" alt="AgentFlow Canvas Logo" width="120" height="120" />
</p>

<h1 align="center">AgentFlow Canvas</h1>

<p align="center">
  <strong>AI Agent Workflow Visual Orchestration Engine</strong><br/>
  Zero-dependency, browser-based visual workflow builder for AI Agents
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.0.0-blue" alt="Version" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License" />
  <img src="https://img.shields.io/badge/zero--dependencies-✓-success" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/browser-Chrome%20%7C%20Firefox%20%7C%20Safari%20%7C%20Edge-orange" alt="Browser Support" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-TW.md">繁體中文</a>
</p>

---

## 🎉 项目介绍

**AgentFlow Canvas** 是一款零依赖、纯浏览器端的 AI Agent 工作流可视化编排引擎。通过直观的拖拽操作，即可快速构建复杂的 AI Agent 工作流，支持实时模拟执行、多格式导出，开箱即用。

### 灵感来源

本项目灵感来源于 GitHub Trending 上的热门 AI Agent 工具生态（如 agent-skills、superpowers、hermes-agent 等），旨在为 AI Agent 工作流设计提供一个轻量级、零门槛的可视化编排工具。

## ✨ 核心特性

- 🎨 **12 种节点类型** — Agent、Tool、LLM、Condition、Transform、Input、Output、Memory、HTTP、Code、Merge、Delay
- 🖱️ **拖拽创建** — 从侧边栏拖拽节点到画布，支持网格对齐
- 🔗 **可视化连线** — 贝塞尔曲线连接，端口自动吸附
- 📋 **5 套内置模板** — 基础对话、RAG 管线、多Agent协作、工具调用、数据处理
- ▶️ **实时模拟** — 动画展示工作流执行过程
- 📤 **多格式导出** — JSON / Mermaid / PNG
- 📥 **JSON 导入** — 加载已保存的工作流
- 🌙 **暗色/亮色主题** — 一键切换
- ↩️ **撤销/重做** — 50 步历史记录
- 🗺️ **小地图导航** — 全局视图快速定位
- 🔍 **缩放与平移** — 鼠标滚轮缩放，拖拽平移
- 💾 **自动保存** — localStorage 持久化
- 📦 **零依赖** — 单个 HTML 文件，浏览器直接打开

## 🚀 快速开始

### 方式一：直接打开（最简单）

双击 `index.html` 文件，即可在浏览器中使用。

### 方式二：本地服务器（推荐）

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# 然后访问 http://localhost:8080
```

### 方式三：在线体验

直接访问 GitHub Pages（如已部署）或任意静态文件托管服务。

## 📖 详细使用指南

### 创建工作流

1. **添加节点** — 从左侧面板拖拽节点类型到画布，或双击面板项快速添加
2. **连接节点** — 从输出端口（右侧）拖拽到输入端口（左侧）创建连接
3. **配置节点** — 选中节点后在右侧属性面板编辑参数
4. **双击节点** — 快速添加下游连接节点

### 节点类型详解

| 类型 | 图标 | 说明 | 可配置属性 |
|------|------|------|------------|
| Agent | 🤖 | AI Agent 节点 | 模型选择（GPT-4o/Claude 3.5/GLM-5.1/DeepSeek/Qwen/Local LLM）、Temperature、Max Tokens、System Prompt |
| Tool | 🔧 | 函数工具节点 | 工具名称、描述、超时时间 |
| LLM | 🧠 | 语言模型推理 | Provider（OpenAI/Anthropic/Google/DeepSeek/ZhipuAI/Ollama）、模型名、流式输出 |
| Condition | 🔀 | 条件分支 | 条件表达式 |
| Transform | 🔄 | 数据转换 | 操作类型（Extract/Filter/Map/Reduce/Sort/Format JSON/Template）、表达式 |
| Input | 📥 | 工作流输入 | 变量名、数据类型、默认值 |
| Output | 📤 | 工作流输出 | 输出名、格式（JSON/Text/Markdown/HTML） |
| Memory | 💾 | 共享记忆 | 作用域（workflow/session/global）、键名 |
| HTTP | 🌐 | HTTP 请求 | Method、URL、Headers |
| Code | 📝 | 自定义代码 | 语言（JavaScript/Python/TypeScript）、代码内容 |
| Merge | 🔗 | 合并输入 | 策略（Concat/Zip/Interleave/First Non-null） |
| Delay | ⏱️ | 延时节点 | 延时时长（ms） |

### 内置模板

| 模板 | 说明 |
|------|------|
| **Basic Chat Agent** | 简单的 LLM 对话工作流 |
| **RAG Pipeline** | 检索增强生成管线（向量搜索 + 网络搜索 + LLM） |
| **Multi-Agent Collaboration** | 多 Agent 协作（条件路由 + 共享记忆 + 合并） |
| **Tool Calling Agent** | 工具调用循环（Agent + 条件判断 + 工具执行） |
| **Data Processing Pipeline** | 数据处理管线（HTTP 获取 + 转换 + 代码处理 + HTTP 推送） |

### 键盘快捷键

| 按键 | 功能 |
|------|------|
| `V` | 选择工具 |
| `C` | 连接工具 |
| `Space` | 启动/停止模拟 |
| `Delete` / `Backspace` | 删除选中元素 |
| `Ctrl+Z` | 撤销 |
| `Ctrl+Y` | 重做 |
| `Ctrl+S` | 导出 JSON |
| `Ctrl+A` | 全选 |

### 导出格式

- **JSON** — 完整工作流定义，可用于导入恢复
- **Mermaid** — Mermaid 流程图代码，可直接嵌入文档
- **PNG** — 画布截图，2x 高清分辨率

## 💡 设计思路与迭代规划

### 设计理念

1. **零依赖原则** — 单个 HTML 文件包含所有代码，无需安装任何依赖
2. **文件优先** — 工作流以 JSON 格式存储，可版本控制、可分享
3. **Convention over Configuration** — 标准节点类型预置合理默认值
4. **渐进式复杂度** — 从简单模板开始，逐步构建复杂工作流

### 迭代规划

- [ ] **v1.1** — 节点分组/折叠、右键菜单、搜索节点
- [ ] **v1.2** — 自定义节点类型、节点模板保存
- [ ] **v1.3** — 工作流版本对比、协作编辑（CRDT）
- [ ] **v2.0** — 实际 LLM API 集成、工作流执行引擎

## 📦 打包与部署指南

### 部署到 GitHub Pages

```bash
# 推送到 gh-pages 分支
git checkout -b gh-pages
git push -u origin gh-pages
# 在仓库 Settings > Pages 中选择 gh-pages 分支
```

### 部署到任意静态托管

只需将 `index.html` 上传到任意支持静态文件的托管服务即可：
- Vercel / Netlify / Cloudflare Pages
- Nginx / Apache
- OSS / S3 + CDN

## 🤝 贡献指南

欢迎贡献！请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解详情。

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 发起 Pull Request

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。

---

<p align="center">
  Made with ❤️ by AgentFlow Team<br/>
  <sub>Inspired by the AI Agent ecosystem on GitHub Trending</sub>
</p>
