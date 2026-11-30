<div align="center">

<img src="../assets/kibito-icon.png" width="140" alt="Logo do Kibito Scribe"/>

# Kibito Scribe

**Transforme vídeos em conteúdo pronto para usar, com uma IA que cita as fontes.**

<a href="README.md">English</a> · <b>Português (Brasil)</b>

<br>

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-cba6f7?labelColor=1e1e2e)](LICENSE)
[![Status](https://img.shields.io/badge/status-constru%C3%ADdo%20em%20p%C3%BAblico-fab387?labelColor=1e1e2e)](#%EF%B8%8F-roadmap)
[![PRs bem-vindos](https://img.shields.io/badge/PRs-bem--vindos-a6e3a1?labelColor=1e1e2e)](#-como-contribuir)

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

## 📖 Sumário

- [Sobre](#-sobre)
- [Para quem é](#-para-quem-%C3%A9)
- [Funcionalidades](#-funcionalidades)
- [Arquitetura](#%EF%B8%8F-arquitetura)
- [Repositórios](#-reposit%C3%B3rios)
- [Stack](#%EF%B8%8F-stack)
- [Roadmap](#%EF%B8%8F-roadmap)
- [Como contribuir](#-como-contribuir)
- [Licença](#-licen%C3%A7a)

## 💡 Sobre

**Kibito Scribe** é uma plataforma open source que transforma vídeos em conteúdo
pronto para usar. Aponte para os seus vídeos e converse com o **Kibito**: ele
transcreve, indexa e gera o material que você precisa, citando o vídeo e o minuto
de onde cada trecho saiu.

O nome é uma homenagem ao Kibito, de Dragon Ball, o assistente fiel que se
teletransporta direto para onde precisa. O Kibito Scribe te leva direto ao momento
certo do vídeo. 🐉

> **Primeiro marco:** transformar uma videoaula em uma apostila completa.

## 🎯 Para quem é

| Público | O que ganha |
|---|---|
| 🎓 **Professores** | Apostilas, resumos e guias de estudo a partir das suas aulas |
| ✍️ **Autores** | Materiais para compartilhar, criados a partir dos seus vídeos |
| 📱 **Criadores e influencers** | Criativos para redes sociais a partir de vídeos e reels: posts em imagem, legendas, roteiros de stories |

Começamos pela educação e expandimos a partir daí.

## ✨ Funcionalidades

- 🎙️ **Transcrição local** com faster-whisper (acelerada por GPU) e cache, para que cada vídeo seja processado uma única vez.
- 🔎 **Busca híbrida** (vetorial + full-text com Reciprocal Rank Fusion), com resultados marcados por timestamp.
- 🪙 **Economia de tokens desde o desenho**: o trabalho pesado (transcrição, divisão em trechos, indexação) roda no servidor MCP, fora do LLM. Os tokens só são gastos na busca e na geração do conteúdo final.
- 🧩 **Formatos de conteúdo plugáveis**: apostilas, resumos, legendas e roteiros de stories são estratégias de geração. Um formato novo é uma estratégia nova, não uma reescrita.
- 🧭 **Citação das fontes**: toda resposta aponta o vídeo e o minuto de origem.
- 🔌 **Nativo em MCP**: o servidor funciona com qualquer cliente MCP (Claude Desktop, Cursor, seus próprios agentes).
- 🔐 **Autenticação e permissões por pasta** para uso com vários usuários.

> As funcionalidades estão sendo construídas fase a fase, em público. Veja o [roadmap](#%EF%B8%8F-roadmap).

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U([Usuário]) --> F[kibito-scribe-front]
    F --> B[kibito-scribe-backend]
    B --> I[kibito-scribe-ia]
    I -- MCP --> M[kibito-scribe-mcp]
    M --> V[(Vídeos)]
    M --> W[faster-whisper]
    M --> P[(Postgres + pgvector)]
```

| Camada | Responsabilidade |
|---|---|
| **MCP** | Dono dos vídeos, das transcrições e do índice vetorial. Faz o processamento pesado e o retrieval, devolvendo só trechos curtos para economizar tokens. |
| **IA** | Decide quais tools chamar e gera o conteúdo (RAG agêntico). |
| **Backend** | Usuários, permissões e configuração dos chats com o Kibito. |
| **Front** | Onde o usuário conversa com o Kibito e recebe o conteúdo. |

O servidor MCP segue **arquitetura hexagonal com SOLID**, aplicada com pragmatismo:
os casos de uso dependem de portas, e Whisper, LLM e banco são adaptadores
trocáveis, testados com fakes.

## 📦 Repositórios

| Repositório | Descrição | Status |
|---|---|---|
| [`kibito-scribe-mcp`](https://github.com/Kibito-Scribe/kibito-scribe-mcp) | Servidor MCP: transcrição, indexação e busca híbrida. | 🚧 |
| [`kibito-scribe-ia`](https://github.com/Kibito-Scribe/kibito-scribe-ia) | Agente de IA especialista em geração de conteúdo. | ⏳ |
| [`kibito-scribe-backend`](https://github.com/Kibito-Scribe/kibito-scribe-backend) | API da plataforma: usuários, permissões e chats. | ⏳ |
| [`kibito-scribe-front`](https://github.com/Kibito-Scribe/kibito-scribe-front) | Interface web. | ⏳ |

## 🛠️ Stack

| Área | Tecnologias |
|---|---|
| Linguagem e ferramentas | Python 3.12, uv, Ruff, Pytest |
| Servidor MCP | MCP Python SDK, faster-whisper |
| IA | LangChain, LangGraph, Langflow |
| Dados | PostgreSQL, pgvector |
| Autenticação | Google (OIDC) |
| Infra | Docker, Docker Compose |
| Backend e front | A definir |

## 🗺️ Roadmap

| Fase | Entrega | Status |
|:---:|---|:---:|
| 0 | Esqueleto dos projetos, ferramentas (uv, ruff, pytest), docker-compose | 🚧 |
| 1 | Núcleo de transcrição com cache (faster-whisper) | ⏳ |
| 2 | Servidor MCP via stdio (`listar_videos`, `transcrever_video`) | ⏳ |
| 3 | Streamable HTTP + autenticação Google | ⏳ |
| 4 | Geração de conteúdo: apostilas e resumos | ⏳ |
| 5 | RAG: indexação e busca híbrida com timestamps | ⏳ |
| 6 | Agente de IA completo (memória, citações) | ⏳ |
| 7 | Usuários e permissões por pasta | ⏳ |
| 8 | Tarefas em background e OAuth para clientes MCP remotos | ⏳ |
| 9 | Formatos para criadores: legendas, roteiros de stories, criativos para redes sociais | ⏳ |

🚧 em andamento · ⏳ planejado · ✅ concluído

O desenvolvimento é documentado no [blog](https://lucaslima18.github.io/kame-house-blog/).

## 🤝 Como contribuir

O Kibito Scribe é construído em público, e a comunidade faz parte disso. Ideias,
issues, críticas à arquitetura e PRs são todos bem-vindos!

1. Abra uma [issue](https://github.com/Kibito-Scribe/kibito-scribe/issues) para conversar sobre a mudança.
2. Faça um fork do repositório e crie uma branch: `git checkout -b feat/minha-feature`.
3. Faça commit das alterações e abra um pull request.

## 📄 Licença

Distribuído sob a [Licença MIT](LICENSE).

<div align="center">

Feito com ☕ por [Lucas Lima](https://github.com/lucaslima18)

</div>
