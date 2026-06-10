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

## 🎉 Introduction

**AgentFlow Canvas** is a zero-dependency, browser-based visual workflow orchestration engine for AI Agents. Build complex AI Agent workflows through intuitive drag-and-drop operations, with real-time simulation, multi-format export, and zero setup required.

### Inspiration

This project is inspired by the thriving AI Agent ecosystem on GitHub Trending (such as agent-skills, superpowers, hermes-agent, etc.), aiming to provide a lightweight, zero-barrier visual orchestration tool for AI Agent workflow design.

## ✨ Core Features

- 🎨 **12 Node Types** — Agent, Tool, LLM, Condition, Transform, Input, Output, Memory, HTTP, Code, Merge, Delay
- 🖱️ **Drag & Drop** — Drag nodes from the sidebar to the canvas with snap-to-grid
- 🔗 **Visual Connections** — Bezier curve wiring with port auto-snapping
- 📋 **5 Built-in Templates** — Basic Chat, RAG Pipeline, Multi-Agent, Tool Calling, Data Pipeline
- ▶️ **Live Simulation** — Animated workflow execution visualization
- 📤 **Multi-format Export** — JSON / Mermaid / PNG
- 📥 **JSON Import** — Load saved workflows
- 🌙 **Dark/Light Themes** — One-click toggle
- ↩️ **Undo/Redo** — 50-step history
- 🗺️ **Minimap Navigation** — Global view with viewport indicator
- 🔍 **Zoom & Pan** — Mouse wheel zoom, drag to pan
- 💾 **Auto-save** — localStorage persistence
- 📦 **Zero Dependencies** — Single HTML file, open in any browser

## 🚀 Quick Start

### Option 1: Direct Open (Simplest)

Double-click `index.html` to open in your browser.

### Option 2: Local Server (Recommended)

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# Then visit http://localhost:8080
```

### Option 3: Online

Deploy to GitHub Pages or any static file hosting service.

## 📖 User Guide

### Creating Workflows

1. **Add Nodes** — Drag node types from the left panel to the canvas, or double-click to quick-add
2. **Connect Nodes** — Drag from output ports (right side) to input ports (left side)
3. **Configure Nodes** — Select a node and edit properties in the right panel
4. **Quick Connect** — Double-click a node to quickly add a downstream connected node

### Node Types

| Type | Icon | Description | Configurable Properties |
|------|------|-------------|------------------------|
| Agent | 🤖 | AI Agent node | Model (GPT-4o/Claude 3.5/GLM-5.1/DeepSeek/Qwen/Local LLM), Temperature, Max Tokens, System Prompt |
| Tool | 🔧 | Function tool node | Tool name, description, timeout |
| LLM | 🧠 | Language model inference | Provider (OpenAI/Anthropic/Google/DeepSeek/ZhipuAI/Ollama), model name, streaming |
| Condition | 🔀 | Conditional branching | Condition expression |
| Transform | 🔄 | Data transformation | Operation (Extract/Filter/Map/Reduce/Sort/Format JSON/Template), expression |
| Input | 📥 | Workflow input | Variable name, data type, default value |
| Output | 📤 | Workflow output | Output name, format (JSON/Text/Markdown/HTML) |
| Memory | 💾 | Shared memory | Scope (workflow/session/global), key name |
| HTTP | 🌐 | HTTP request | Method, URL, Headers |
| Code | 📝 | Custom code | Language (JavaScript/Python/TypeScript), code content |
| Merge | 🔗 | Merge inputs | Strategy (Concat/Zip/Interleave/First Non-null) |
| Delay | ⏱️ | Time delay | Duration (ms) |

### Built-in Templates

| Template | Description |
|----------|-------------|
| **Basic Chat Agent** | Simple LLM chat workflow |
| **RAG Pipeline** | Retrieval-Augmented Generation (vector search + web search + LLM) |
| **Multi-Agent Collaboration** | Multi-agent collaboration (conditional routing + shared memory + merge) |
| **Tool Calling Agent** | Tool calling loop (Agent + condition check + tool execution) |
| **Data Processing Pipeline** | ETL pipeline (HTTP fetch + transform + code processing + HTTP push) |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `V` | Select tool |
| `C` | Connect tool |
| `Space` | Toggle simulation |
| `Delete` / `Backspace` | Delete selected |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+S` | Export JSON |
| `Ctrl+A` | Select all |

### Export Formats

- **JSON** — Complete workflow definition for import and restore
- **Mermaid** — Mermaid flowchart code, embeddable in documentation
- **PNG** — Canvas screenshot at 2x resolution

## 💡 Design Philosophy & Roadmap

### Design Principles

1. **Zero Dependencies** — Single HTML file contains all code, no installation needed
2. **File-first** — Workflows stored as JSON, version-controllable and shareable
3. **Convention over Configuration** — Standard node types with sensible defaults
4. **Progressive Complexity** — Start from simple templates, build complex workflows incrementally

### Roadmap

- [ ] **v1.1** — Node grouping/collapse, context menu, node search
- [ ] **v1.2** — Custom node types, node template saving
- [ ] **v1.3** — Workflow version diff, collaborative editing (CRDT)
- [ ] **v2.0** — Real LLM API integration, workflow execution engine

## 📦 Deployment Guide

### GitHub Pages

```bash
git checkout -b gh-pages
git push -u origin gh-pages
# Go to Settings > Pages and select gh-pages branch
```

### Any Static Hosting

Upload `index.html` to any static file hosting service:
- Vercel / Netlify / Cloudflare Pages
- Nginx / Apache
- OSS / S3 + CDN

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

---

<p align="center">
  Made with ❤️ by AgentFlow Team<br/>
  <sub>Inspired by the AI Agent ecosystem on GitHub Trending</sub>
</p>
