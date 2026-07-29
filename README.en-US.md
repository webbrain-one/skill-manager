# SkillManager

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-orange.svg)](https://tauri.app/)
[![Rust](https://img.shields.io/badge/Rust-1.77+-orange.svg)](https://rustup.rs/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)

[English](README.en.md)

> Cross-platform Manager for AI Agent Skills — One-stop management for Skills across 23+ platforms

**[📥 Download Latest Version](https://github.com/A-Duang/skill-manager/releases/latest)**

SkillManager is a lightweight desktop application based on [Tauri 2.x](https://tauri.app/) that helps you uniformly manage Agent Skills distributed across various AI platforms. It automatically scans the local file system, identifies installed AI platforms (Claude Code, Cursor, Codex, Trae, etc.), and allows you to manage all platform Skills through an intuitive matrix view and one-click operations.
<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/1c45c094-ca0d-4e1e-b4ff-656bb13d479a" />

## Why SkillManager?

With the explosion of the AI Agent ecosystem, developers often use multiple AI platforms simultaneously, each with its own Skill directory and management method. Manually syncing, installing, and updating Skills across different platforms is cumbersome. SkillManager solves this:

- **Auto Discovery** — Scans the local file system to automatically identify installed AI platforms.
- **Unified Management** — View the installation status of Skills for all platforms in a single interface.
- **One-Click Operations** — Browse GitHub repositories and install Skills to specified platforms with one click.
- **Matrix View** — A cross-matrix of Skill × Platform for instant clarity.
- **Cross-Platform Sync** — Batch sync Skills from one platform to others.

## Features

### Core Functions

- **Dashboard** — Overview of statistics for all platforms and Skills.
- **Platform Management** — Automatically detects 23+ built-in platforms; supports custom platforms and path overrides.
- **Skill Browser** — View the list and details of installed Skills for each platform.
- **Matrix View** — A cross-installation status matrix of Skills and platforms.
- **Online Market** — Enter a GitHub repository URL, browse Skills within the repo, and install them to a target platform with one click.
- **Cross-Platform Sync** — Select a source platform and sync all its Skills to other platforms.
- <img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/f46848d8-d005-44c7-b553-bb15f77d62bf" />
  Platform Sync
<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/3b78027e-99f0-4205-bad1-c10c9d2e8b30" />
Git Download
<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/0b80a74f-4766-4c6b-8bc3-9f1374f15a51" />


### Technical Highlights

- **Pure File System Operations** — Reading and writing are done directly on the local file system without external CLI dependencies.
- **GitHub API Integration** — Browse repositories, download Skill files, and copy them directly to the target platform directory via the GitHub API.
- **Windows Compatibility** — Correctly handles Windows Junction Points (`mklink /J`) by using `fs::metadata` instead of `entry.file_type`.
- **Bilingual Support** — Built-in i18n support for one-click switching between Chinese and English interfaces.
- **Cross-Platform** — Supports Windows, macOS, and Linux.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Tauri 2.x |
| Frontend | React 19 + TypeScript + Vite |
| State Management | Zustand |
| Styling | Tailwind CSS |
| Backend | Rust (tokio + serde + reqwest) |

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [Rust](https://rustup.rs/) >= 1.77.2
- [Tauri 2.x Environment](https://v2.tauri.app/start/prerequisites/) (Configure C++ build toolchain etc. according to official docs)

### Installation and Execution

```bash
git clone https://github.com/A-Duang/skill-manager.git
cd skill-manager
npm install
npx tauri dev
```

### Build Release Version

```bash
npx tauri build
```

Build artifacts are located in `src-tauri/target/release/bundle/`.

## Project Structure

```
skill-manager/
├── package.json               # Frontend dependencies and scripts
├── vite.config.ts             # Vite configuration
├── index.html                 # Entry HTML
├── src/                       # React Frontend
│   ├── components/            # UI Components
│   │   ├── Dashboard/         # Dashboard
│   │   ├── SkillBrowser/      # Skill Browser
│   │   ├── SkillDetail/       # Skill Detail
│   │   ├── MatrixView/        # Matrix View
│   │   ├── Market/            # Online Market (GitHub repo browser)
│   │   ├── PlatformManager/   # Platform Management
│   │   ├── InstallDialog/     # Install Dialog
│   │   ├── Settings/          # Settings
│   │   └── Layout/            # Layout (Sidebar)
│   ├── stores/appStore.ts     # Zustand state management
│   ├── types/index.ts         # TypeScript type definitions
│   ├── i18n/                  # Internationalization (CN/EN)
│   └── App.tsx                # Root Component
└── src-tauri/                 # Rust Backend
    ├── Cargo.toml             # Rust dependencies
    ├── tauri.conf.json        # Tauri configuration
    └── src/
        ├── lib.rs             # Tauri command registration
        ├── parser.rs          # SKILL.md parser
        ├── platform_registry.rs  # Platform registry
        ├── types.rs           # Data structures
        └── commands/
            ├── filesystem.rs  # File system scanning
            ├── install.rs     # File copy installation / cross-platform sync
            ├── github.rs      # GitHub API integration
            └── config.rs      # Configuration management
```

## How It Works

```
┌─────────────────────────────────────────────────┐
│              SkillManager GUI                    │
│              (React + TypeScript)                │
├─────────────────────────────────────────────────┤
│                Tauri invoke()                    │
├──────────────────┬──────────────────────────────┤
│   Read Ops (Rust) │      Install Ops (Rust)       │
│   Direct std::fs  │   GitHub API + File Copy      │
│   ┌───────────┐   │   ┌───────────────────────┐  │
│   │ Scan Platforms│   │   │ Browse GitHub Repos     │  │
│   │ List Skills  │   │   │ Download Skill Files    │  │
│   │ Read Details  │   │   │ Copy to Target Dir      │  │
│   │ Statistics    │   │   │ Cross-Platform Sync    │  │
│   └───────────┘   │   └───────────────────────┘  │
├──────────────────┴──────────────────────────────┤
│              Local File System                    │
│  ~/.claude/skills/  ~/.cursor/skills/  ...      │
└─────────────────────────────────────────────────┘
```

## Configuration

The SkillManager configuration file is located at `~/.skillmanager/config.json` and supports:

- Custom platform definitions
- Platform path overrides
- Custom Skill directories
- GitHub Token (for accessing private repositories)

## Supported Platforms

Built-in support for 23+ AI platforms, including but not limited to:

Claude Code · Cursor · Codex · Trae CN · Windsurf · OpenClaw · Gemini CLI · Roo Code · Cline · Aider · Continue · Amazon Q · GitHub Copilot · OpenCode · Void · Sweep · gptme · Avante · CodeCompanion · AgentOps · Trae Solo · WorkBuddy · Qclaw

> See [platform_registry.rs](src-tauri/src/platform_registry.rs) for the full list.

Adding custom platforms is supported; see the "Settings" page in the app for details.

## Skill Format

Each Skill is a directory containing a `SKILL.md` file, using YAML frontmatter to define metadata:

```markdown
---
name: my-skill
description: "A useful skill for AI agents"
---

# Skill content...
```

## Development

```bash
# Frontend development server (Hot Reload, Port 5173)
npm run dev

# Full development mode (Frontend + Rust Backend)
npx tauri dev

# Linting
npm run lint

# Rust tests
cd src-tauri && cargo test
```

## Roadmap

- [x] P0 — Platform detection, Skill browsing, Matrix view, Online market
- [ ] P1 — Skill editor, Action history/undo, Team configuration, Notifications
- [ ] P2 — Visual Skill editor, Multi-device sync, Plugin system

## Contribution

Contributions are welcome!

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open-sourced under the [MIT License](LICENSE).

## Acknowledgements

- [Tauri](https://tauri.app/) — Cross-platform desktop application framework
- [React](https://react.dev/) · [Vite](https://vitejs.dev/) · [Tailwind CSS](https://tailwindcss.com/)
