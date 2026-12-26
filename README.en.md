[🇹🇷 Türkçe](README.md) | 🇬🇧 English

# Modular Organization Platform

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL_18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white) ![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) 

## 📌 Overview

A platform for groups of organizations, designed with a **modular architecture**: new modules are added on top of a shared core, design system and API contracts. The learning module is being built first.

> 🚧 Under active development.

## 📈 Development statistics

| 16 pull requests | 16 issues | 8 branches |
| :---: | :---: | :---: |

## 🧩 Monorepo components

| Component | Responsibility | Technology |
| --- | --- | --- |
| Backend | Modular API and shared platform layer | Go, pgx, PostgreSQL |
| Contracts | API and event definitions | OpenAPI |
| Identity UI | Sign-in screens | React 19, Vite |
| Panel apps | Per-module management interfaces | React 19, Tailwind CSS |
| Design system | Shared UI components and design tokens | Radix UI, Lucide |
| API client | Typed client generated from the contract | openapi-typescript |

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Backend | Go, pgx, oapi-codegen, goose |
| Database | PostgreSQL 18 |
| Web | React 19, TypeScript, Vite, Tailwind CSS, Radix UI |
| Monorepo | pnpm workspaces, Turborepo |
| Testing and quality | Go testing, Vitest, Testing Library, ESLint |
| Environment | Docker Compose, Caddy, Mailpit |

## ⚙️ Engineering approach

- **Contract-first API:** server and client types come from the same OpenAPI definition
- **Versioned database:** schema changes are managed with migrations
- **Shared design system:** panels use the same components
- Reproducible local environment with Docker

## 🔄 Development and release process

```mermaid
flowchart LR
    A[Issue] --> B[Development] --> C[Pull request] --> D[Review and testing] --> E[Staging] --> F[Production]
```

| Stage | What happens |
| --- | --- |
| Planning | Work is defined and an issue is opened |
| Development | The change is made on a separate branch |
| Quality control | The pull request is tested |
| Staging | The change is verified in a production-like environment |
| Production | The approved version is released |

## 👤 My role: Technical Team Lead

I managed the flow from defining the work to putting it live:

- **Planning:** Turning needs into issues
- **Quality control:** Testing pull requests
- **Staging releases:** Deploying changes to staging and verifying them
- **Production releases:** Shipping approved versions

---

> 🔒 This is a private codebase. Source code, business logic and client information are not shared.
