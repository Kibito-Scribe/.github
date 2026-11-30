<div align="center">

<img src="../assets/kibito-icon.png" width="140" alt="Logo do Kibito Scribe"/>

# Kibito Scribe

**Turn videos into ready-to-use content, with an AI that cites its sources.**

<b>English</b> · <a href="README.pt-BR.md">Português (Brasil)</a>

<br>

[![License: MIT](https://img.shields.io/badge/license-MIT-cba6f7?labelColor=1e1e2e)](LICENSE)
[![Status](https://img.shields.io/badge/status-building%20in%20public-fab387?labelColor=1e1e2e)](#%EF%B8%8F-roadmap)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-a6e3a1?labelColor=1e1e2e)](#-contributing)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Langflow](https://img.shields.io/badge/Langflow-7528FC?style=for-the-badge)
![Whisper](https://img.shields.io/badge/faster--whisper-412991?style=for-the-badge&logo=openai&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

</div>

---

## 📖 Table of contents

- [About](#-about)
- [Who is it for](#-who-is-it-for)
- [Features](#-features)
- [Architecture](#%EF%B8%8F-architecture)
- [Repositories](#-repositories)
- [Tech stack](#%EF%B8%8F-tech-stack)
- [Roadmap](#%EF%B8%8F-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

## 💡 About

**Kibito Scribe** is an open-source platform that turns videos into ready-to-use
content. Point it at your videos and chat with **Kibito**: it transcribes, indexes
and generates the material you need, citing the video and timestamp each excerpt
came from.

The name is a tribute to Kibito from Dragon Ball, the loyal attendant who teleports
straight to where he's needed. Kibito Scribe takes you straight to the right
moment of the video. 🐉

> **First milestone:** turn a video lesson into a complete handout.

## 🎯 Who is it for

| Audience | What they get |
|---|---|
| 🎓 **Teachers** | Handouts, summaries and study guides from their lessons |
| ✍️ **Authors** | Shareable material built from their videos |
| 📱 **Creators & influencers** | Social media creatives from videos and reels: image posts, captions, story scripts |

We start with education and expand from there.

## ✨ Features

- 🎙️ **Local transcription** with faster-whisper (GPU-accelerated), cached so each video is processed only once.
- 🔎 **Hybrid search** (vector + full-text with Reciprocal Rank Fusion), with timestamped results.
- 🪙 **Token-efficient by design**: the heavy lifting (transcription, chunking, indexing) runs in the MCP server, outside the LLM. Tokens are only spent on retrieval and on generating the final content.
- 🧩 **Pluggable content formats**: handouts, summaries, captions and story scripts are generation strategies. A new format means a new strategy, not a rewrite.
- 🧭 **Source citations**: every answer points to the video and minute it came from.
- 🔌 **MCP-native**: the server works with any MCP client (Claude Desktop, Cursor, your own agents).
- 🔐 **Authentication and per-folder permissions** for multi-user setups.

> Features are being built phase by phase, in public. See the [roadmap](#%EF%B8%8F-roadmap).

## 🏗️ Architecture

```mermaid
flowchart LR
    U([User]) --> F[kibito-scribe-front]
    F --> B[kibito-scribe-backend]
    B --> I[kibito-scribe-ia]
    I -- MCP --> M[kibito-scribe-mcp]
    M --> V[(Videos)]
    M --> W[faster-whisper]
    M --> P[(Postgres + pgvector)]
```

| Layer | Responsibility |
|---|---|
| **MCP** | Owns videos, transcripts and the vector index. Does the heavy processing and retrieval, returning only short excerpts to save tokens. |
| **IA** | Decides which tools to call and generates the content (agentic RAG). |
| **Backend** | Users, permissions and Kibito chat configuration. |
| **Front** | Where users chat with Kibito and get their content. |

The MCP server follows a **hexagonal architecture with SOLID**, applied pragmatically:
use cases depend on ports, and Whisper, the LLM and the database are swappable
adapters, tested with fakes.

## 📦 Repositories

| Repository | Description | Status |
|---|---|---|
| [`kibito-scribe-mcp`](https://github.com/Kibito-Scribe/kibito-scribe-mcp) | MCP server: transcription, indexing and hybrid search. | 🚧 |
| [`kibito-scribe-ia`](https://github.com/Kibito-Scribe/kibito-scribe-ia) | AI agent specialized in content generation. | ⏳ |
| [`kibito-scribe-backend`](https://github.com/Kibito-Scribe/kibito-scribe-backend) | Platform API: users, permissions and chats. | ⏳ |
| [`kibito-scribe-front`](https://github.com/Kibito-Scribe/kibito-scribe-front) | Web interface. | ⏳ |

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| Language & tooling | Python 3.12, uv, Ruff, Pytest |
| MCP server | MCP Python SDK, faster-whisper |
| AI | LangChain, LangGraph, Langflow |
| Data | PostgreSQL, pgvector |
| Auth | Google (OIDC) |
| Infra | Docker, Docker Compose |
| Backend & front | To be defined |

## 🗺️ Roadmap

| Phase | Deliverable | Status |
|:---:|---|:---:|
| 0 | Project skeleton, tooling (uv, ruff, pytest), docker-compose | 🚧 |
| 1 | Transcription core with cache (faster-whisper) | ⏳ |
| 2 | MCP server via stdio (`listar_videos`, `transcrever_video`) | ⏳ |
| 3 | Streamable HTTP + Google authentication | ⏳ |
| 4 | Content generation: handouts and summaries | ⏳ |
| 5 | RAG: indexing and hybrid search with timestamps | ⏳ |
| 6 | Full AI agent (memory, citations) | ⏳ |
| 7 | Users and per-folder permissions | ⏳ |
| 8 | Background jobs and OAuth for remote MCP clients | ⏳ |
| 9 | Creator formats: captions, story scripts, social media creatives | ⏳ |

🚧 in progress · ⏳ planned · ✅ done

The development is documented on the [blog](https://lucaslima18.github.io/kame-house-blog/).

## 🤝 Contributing

Kibito Scribe is built in public, and the community is part of it. Ideas, issues,
architecture critiques and PRs are all welcome!

1. Open an [issue](https://github.com/Kibito-Scribe/kibito-scribe/issues) to discuss the change.
2. Fork the repository and create a branch: `git checkout -b feat/my-feature`.
3. Commit your changes and open a pull request.

## 📄 License

Distributed under the [MIT License](LICENSE).

<div align="center">

Made with ☕ by [Lucas Lima](https://github.com/lucaslima18)

</div>
