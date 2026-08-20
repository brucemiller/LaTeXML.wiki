# Gemiwi

<p align="center">
  <img src="docs/images/banner.svg" alt="Gemiwi Banner" width="1200">
</p>

<p align="center">
  <strong>AI-powered application builder, development workspace, and autonomous build platform.</strong>
</p>

<p align="center">
  <a href="https://github.com/Gemiwi/gemiwi/actions"><img src="https://img.shields.io/badge/build-passing-brightgreen" alt="Build"></a>
  <a href="https://github.com/Gemiwi/gemiwi/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License"></a>
  <a href="https://github.com/Gemiwi/gemiwi"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs"></a>
</p>

---

## Overview

Gemiwi is an **AI-first development workspace** designed to help developers build, run, inspect, preview, and iterate on applications from a unified interface.

The platform combines AI interaction, build automation, workspace management, development tools, templates, integrations, package libraries, live activity monitoring, and application preview.

<p align="center">
  <img src="docs/images/architecture.svg" alt="Gemiwi Architecture" width="900">
</p>

---

## Workflow

```
Describe → AI → Build → Execute → Preview → Iterate
```

Instead of switching between multiple development tools, users can interact with Gemiwi and let the platform coordinate the development workflow.

---

## Quick Start

<p align="center">
  <img src="docs/images/install.svg" alt="Installation" width="700">
</p>

<p align="center">
  <img src="docs/images/bash.svg" alt="Terminal Execution" width="1000">
</p>

### Prerequisites

- **Node.js** 20+
- **npm** or **yarn**
- **Git**
- **Go** 1.22+ (for backend agent)

### Installation

```bash
# Clone the repository
git clone https://github.com/Gemiwi/gemiwi.git
cd gemiwi

# Install dependencies
npm install

# Start development server
npm run dev -- --host 0.0.0.0
```

Open http://127.0.0.1:5173 in your browser.

### Configuration

```bash
# Copy environment file
cp .env.example .env

# Edit with your credentials
nano .env
```

Required environment variables:

```env
PORT=8787
MODEL_PORT=8788

# AI Providers
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GEMINI_API_KEY=
OPENROUTER_API_KEY=

# OAuth (optional)
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
SESSION_SECRET=
```

---

## Core Features

### AI Chat

Gemiwi provides an AI conversational interface for interacting with the development workspace.

- Ask technical questions
- Generate code
- Request application changes
- Ask the AI to build applications
- Select AI models
- Use automatic model routing
- Trigger build operations
- Receive build results
- Inspect generated applications

### Build Agent

The Build Agent converts natural-language instructions into application development tasks.

```
User Request → AI Model → Build Agent → Workspace → Application Build → Preview
```

### Activity Monitor

Real-time visibility into workspace operations:
- Build operations
- Agent activity
- Workspace events
- File operations
- Errors
- Build results
- Runtime status

### Preview

Inspect generated applications in a browser-style preview environment.

### Tools

- **Build Agent** - Build and execute applications
- **Preview** - Run and inspect generated apps
- **Code Runner** - Execute code in the sandbox
- **File Manager** - Inspect workspace files
- **Git** - Branches, commits and changes
- **Package Manager** - Manage project dependencies

### Templates

Start from production-ready foundations:
- Landing Page
- SaaS Dashboard
- AI Chat
- Portfolio
- E-commerce
- API Service

### Integrations

- GitHub
- VS Code
- npm
- Vercel
- Cloudflare
- Webhooks

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Dashboard" width="800">
  <br>
  <em>Main Dashboard</em>
</p>

<p align="center">
  <img src="docs/screenshots/ai-chat.png" alt="AI Chat" width="800">
  <br>
  <em>AI Chat Interface</em>
</p>

<p align="center">
  <img src="docs/screenshots/tools.png" alt="Tools" width="800">
  <br>
  <em>Build Tools</em>
</p>

---

## Demo

<p align="center">
  <img src="docs/demo/gemiwi-demo.gif" alt="Gemiwi Demo" width="800">
  <br>
  <em>Demo GIF</em>
</p>

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | React 19 + Vite 6 |
| Backend | Go 1.22 |
| AI Gateway | Go + OpenAI / Anthropic / Gemini |
| Styling | Custom CSS (Carbon-inspired dark theme) |
| Icons | Carbon Icons React |

---

## Development

### Run Frontend

```bash
npm run dev -- --host 0.0.0.0
```

### Run Backend

```bash
cd backend
go run .
```

### Build Production

```bash
npm run build
```

### Run Tests

```bash
npm test
```

---

## Project Structure

```
gemiwi/
├── backend/
│   ├── go.mod
│   ├── main.go
│   └── gemiwi-agent
├── frontend/
│   └── src/
│       ├── main.jsx
│       └── carbon.css
├── model-gateway/
│   ├── go.mod
│   ├── main.go
│   └── gemiwi-model-gateway
├── src/
│   ├── main.jsx
│   └── carbon.css
├── public/
│   └── index.html
├── docs/
│   ├── demo/
│   ├── images/
│   └── screenshots/
├── gemiwi.js
├── gemiwi-agent.js
├── gemiwi-build.js
├── gemiwi-tools.js
├── server.js
├── index.html
├── vite.config.js
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
├── setup-gemiwi.sh
├── start-gemiwi.sh
└── rebuild-gemiwi.sh
```

---

## API Endpoints

### Health

```bash
GET http://127.0.0.1:8787/api/health
```

### Events

```bash
GET http://127.0.0.1:8787/api/events
```

### Files

```bash
GET http://127.0.0.1:8787/api/files
```

### Chat

```bash
POST http://127.0.0.1:8787/api/chat
Content-Type: application/json

{
  "prompt": "Build a modern landing page"
}
```

### Preview

```bash
GET http://127.0.0.1:8787/preview
```

---

## Sponsors / Nhà tài trợ

<p align="center">
  <img src="docs/images/sponsors-bg.svg" alt="Sponsors" width="1000">
</p>

<p align="center">
  <a href="https://github.com/sponsors/Gemiwi">
    <img src="https://img.shields.io/badge/Sponsor-Gemiwi-8b5cf6?style=for-the-badge&logo=github" alt="Sponsor">
  </a>
</p>

---

## Roadmap

- [x] AI Chat interface
- [x] Build Agent
- [x] Activity Monitor
- [x] Preview
- [ ] Advanced AI model routing
- [ ] More free AI providers
- [ ] Streaming AI responses
- [ ] Real-time terminal
- [ ] File editor
- [ ] Integrated Git interface
- [ ] GitHub authentication
- [ ] Repository import/export
- [ ] VS Code integration
- [ ] Extension marketplace
- [ ] Package marketplace
- [ ] Template marketplace
- [ ] Deployment integrations
- [ ] Cloud workspace
- [ ] Multi-user collaboration

---

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

MIT License - see the [LICENSE](LICENSE) file for details.

---

## Links

- **GitHub:** https://github.com/Gemiwi/gemiwi
- **Project:** Gemiwi - AI Development Workspace

---

<p align="center">
  <img src="docs/images/logo.svg" alt="Gemiwi" width="40" height="40">
  <br>
  <strong>Build with AI. Develop faster. Preview instantly. Iterate continuously.</strong>
</p>
