# Gestão Residencial — Plataforma SaaS Multi-Tenant

> **Aplicação em produção:** [gestao-residencial-9nns.vercel.app](https://gestao-residencial-9nns.vercel.app)
> **Repositório vitrine (código-fonte privado).** Este repositório documenta a arquitetura, decisões técnicas, camada de segurança e estratégia de testes do sistema de gestão residencial e condominial.

## Problema e Contexto
A administração de condomínios e imóveis residenciais envolve contratos individuais, reajustes, rateio de despesas, vistorias com fotos/documentos, comprovantes de pagamento e comunicação com moradores. Sem isolamento rigoroso de dados e resiliência de rede, operações financeiras e cadastrais ficam sujeitas a inconsistências e vazamento entre inquilinos.

## Arquitetura
```mermaid
flowchart LR
    Admin["Painel Administrativo (React 18 + Tailwind v4)"] --> Services["Camada de Serviços & Resiliência (Circuit Breaker, Idempotency, SyncQueue)"]
    Portal["Portal do Inquilino"] --> Services
    Services --> Zod["Validação de Schemas (Zod)"]
    Zod --> Supabase["Supabase (Auth, PostgreSQL, Storage, RPCs)"]
    Supabase --> RLS["Isolamento Multi-Tenant (Fail-Closed RLS — 22 Migrations)"]
    Services --> Docs["Gerador de Documentos (jsPDF, pdfjs-dist, JSZip)"]
    Vercel["Vercel + GitHub Actions (CI & Keep-Alive)"] --> Supabase
```

## Stack Principal
- **Front-End:** React 18, Vite 5, Tailwind CSS v4, TypeScript (`tsc --noEmit` para checagem de tipos)
- **Back-End & Banco de Dados:** Supabase (PostgreSQL, Auth, Row-Level Security, RPCs e Storage)
- **Validação & Documentos:** Zod, `jsPDF`, `pdfjs-dist` e `JSZip`
- **Testes & CI/CD:** Node native test runner (`node --test` com cobertura), Playwright (E2E) e GitHub Actions + Vercel

## Destaques de Engenharia e Segurança
- **Isolamento Multi-Tenant Fail-Closed:** 22 migrations SQL incrementais com políticas RLS (*Row-Level Security*) fechadas por padrão, bloqueio de acesso anônimo e política de senha forte.
- **Resiliência de Rede:** implementação de *Circuit Breaker*, chaves de idempotência (`idempotency`) e fila de sincronização (`syncQueue`) para evitar duplicidade em operações financeiras e de cadastro.
- **Regras Financeiras e Documentais:** cálculo de aluguel, rateio de despesas, reajuste contratual, relatório fiscal e geração/compactação de contratos e vistorias em PDF/ZIP.
- **Qualidade Automatizada:** 22 suítes de testes unitários/integração cobrindo domínio financeiro, portal do inquilino, segurança e resiliência, além de testes E2E com Playwright.
