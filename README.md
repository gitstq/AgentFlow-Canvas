# AgentFlow-Canvas
AI Agent Workflow Visual Orchestration Engine

Zero-dependency, browser-based visual workflow builder for AI Agents.

## Quick Start

Simply open `index.html` in any modern browser:

```bash
# Option 1: Direct open
open index.html

# Option 2: Local server (recommended for full features)
python3 -m http.server 8080
# Then visit http://localhost:8080
```

## Features

- 12 Node Types: Agent, Tool, LLM, Condition, Transform, Input, Output, Memory, HTTP, Code, Merge, Delay
- Drag & Drop node creation
- Visual connection wiring with bezier curves
- 5 built-in workflow templates
- Real-time simulation with animated execution flow
- Export to JSON / Mermaid / PNG
- Import from JSON
- Dark / Light theme
- Undo / Redo history
- Minimap navigation
- Zoom & Pan
- Auto-save to localStorage
- Zero dependencies - single HTML file

## Node Types

| Type | Icon | Description |
|------|------|-------------|
| Agent | 🤖 | AI Agent with configurable model and system prompt |
| Tool | 🔧 | Function tool node for API calls |
| LLM | 🧠 | Language model inference node |
| Condition | 🔀 | Conditional branching |
| Transform | 🔄 | Data transformation (Extract, Filter, Map, etc.) |
| Input | 📥 | Workflow input variable |
| Output | 📤 | Workflow output |
| Memory | 💾 | Shared memory storage |
| HTTP | 🌐 | HTTP request node |
| Code | 📝 | Custom code execution |
| Merge | 🔗 | Merge multiple inputs |
| Delay | ⏱️ | Time delay node |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| V | Select tool |
| C | Connect tool |
| Space | Toggle simulation |
| Delete/Backspace | Delete selected |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+S | Export JSON |
| Ctrl+A | Select all |

## Templates

- **Basic Chat Agent** - Simple LLM chat workflow
- **RAG Pipeline** - Retrieval-Augmented Generation
- **Multi-Agent Collaboration** - Multiple agents with shared memory
- **Tool Calling Agent** - Agent with tool use loop
- **Data Processing Pipeline** - ETL-style workflow

## License

MIT License
