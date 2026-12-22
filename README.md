# Gestão Residencial (Verumo) — Plataforma SaaS Multi-Tenant

> **Aplicação em produção:** [gestao-residencial-9nns.vercel.app](https://gestao-residencial-9nns.vercel.app)  
> **Repositório vitrine (código-fonte privado).** Este repositório documenta a arquitetura, decisões técnicas, camada de segurança, billing e estratégia de testes do sistema.

## Problema e Contexto
A administração de condomínios e imóveis residenciais envolve contratos individuais, reajustes, rateio de despesas, leitura de medidores, vistorias com fotos/documentos, comprovantes de pagamento e comunicação com moradores. Sem isolamento rigoroso de dados, controle de quotas por plano e resiliência de rede, operações financeiras e cadastrais ficam sujeitas a inconsistências e vazamento entre inquilinos.

## Arquitetura
```mermaid
flowchart LR
    Admin["Painel Admin & Portal do Inquilino (React 18 + Tailwind v4 + PWA)"] --> Ports["Arquitetura Hexagonal (Ports & Adapters)"]
    Ports --> Services["Serviços, LGPD & Resiliência (Circuit Breaker, Idempotency, SyncQueue)"]
    Services --> Zod["Validação de Schemas (Zod)"]
    Admin --> Stripe["Stripe Checkout & Billing API (/api/billing)"]
    Stripe --> Supabase["Supabase (Auth, PostgreSQL, Storage, RPCs)"]
    Zod --> Supabase
    Supabase --> RLS["Isolamento Multi-Tenant & Feature Gates (Fail-Closed RLS — 32 Migrations)"]
    Services --> Docs["Gerador de Documentos (jsPDF, pdfjs-dist, JSZip)"]
    Vercel["Vercel (Analytics, Speed Insights) + GitHub Actions (CI & Keep-Alive)"] --> Admin
```

## Stack Principal
- **Front-End & PWA:** React 18, Vite 5, Tailwind CSS v4, TypeScript (`tsc --noEmit`), Service Worker v7 (PWA), SEO e acessibilidade (a11y)
- **Back-End, Billing & Banco de Dados:** Supabase (PostgreSQL, Auth, Row-Level Security, RPCs e Storage), Stripe Checkout & Billing API (`/api/billing`)
- **Validação & Documentos:** Zod, `jsPDF`, `pdfjs-dist` e `JSZip`
- **Observabilidade, Testes & CI/CD:** `@vercel/analytics`, `@vercel/speed-insights`, Node native test runner (`node --test` com cobertura), Playwright (E2E) e GitHub Actions + Vercel

## Destaques de Engenharia, Segurança e Produto
- **Arquitetura Hexagonal:** separação clara entre `ports/`, `adapters/`, `services/`, `schemas/` e `server/`, facilitando testes isolados e evolução do domínio.
- **Isolamento Multi-Tenant & Feature Gates no Banco:** 32 migrations SQL incrementais (`fase1` a `fase31`) com políticas RLS (*Row-Level Security*) fail-closed, quotas por plano (`billing_accounts`) e bloqueio de acesso anônimo.
- **Billing SaaS com Stripe:** checkout completo, controle de planos (`plano_free_basico` e planos pagos) e sincronização de quotas no Supabase.
- **Compliance & Experiência:** serviço dedicado de **LGPD**, leitura de medidores (`leituras_medidores`), tours guiados de onboarding e geração de contratos/vistorias em PDF/ZIP.
- **Resiliência de Rede:** *Circuit Breaker*, chaves de idempotência (`idempotency`) e fila de sincronização (`syncQueue`) para evitar duplicidade em operações financeiras.
- **Qualidade Automatizada:** 27 suítes de testes unitários/integração (cobrindo billing, LGPD, medidores, domínio financeiro, portal do inquilino, segurança e resiliência) + testes E2E com Playwright.
