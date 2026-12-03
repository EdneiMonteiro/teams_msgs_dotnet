# Changelog

Todas as mudanças relevantes deste projeto são registradas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o
versionamento segue [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.0.0] - 2026-12-03

### Adicionado
- Port completo em **.NET 8 LTS** (ASP.NET Core Minimal API + Worker Service) do projeto [`teams_msgs`](https://github.com/EdneiMonteiro/teams_msgs) para envio proativo 1:1 em massa no Microsoft Teams via Bot Framework.
- Arquitetura orientada a eventos com **Azure Service Bus** (Standard, com detecção nativa de duplicatas por `messageId`), **Azure Managed Redis** (Balanced_B0, contadores atômicos via `HINCRBY` e token bucket Lua global para rate limit) e **Azure Table Storage** (armazenamento durável de `conversationReference`).
- Execução em **AKS** com **KEDA** (`azure-servicebus`), **HPA** por CPU na API, **Istio** gerenciado + Gateway API e **cert-manager** (Let's Encrypt).
- Infraestrutura como código em Bicep (`deploy/bicep`), Helm chart (`deploy/helm`), workflows de CI (`ci.yml`) e CD manual via OIDC (`cd.yml`), além de suite xUnit (38 testes) e scripts de teste de carga (`load_test/`).
- Documentação completa com diagramas Mermaid, `SECURITY.md`, `DISCLAIMER.md`, `SUPPORT.md`, `CONTRIBUTING.md` e `CITATION.cff`.
