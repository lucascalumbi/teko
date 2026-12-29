# Instruções para agentes de código

Este repositório está sendo preparado para implementar o Teko, um app mobile-first de tarefas, lembretes, hábitos e foco.

## Leia primeiro

1. [`docs/plano-implementacao-agente.md`](docs/plano-implementacao-agente.md) — plano detalhado, fases, gates e critérios de aceite.
2. [`docs/arquitetura.md`](docs/arquitetura.md) — stack e arquitetura decididas.
3. [`docs/requisitos.md`](docs/requisitos.md) e [`docs/backlog-mvp.md`](docs/backlog-mvp.md).
4. [`prototype/README.md`](prototype/README.md) — cobertura/limitações do protótipo.
5. [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Regras essenciais

- **Mobile-first:** Android é o foco principal; iOS vem depois; painel web local é um plus opcional.
- **Offline-first:** MVP sem conta, sem backend e sem telemetria por padrão.
- **Stack:** React Native + Expo + TypeScript; módulos nativos em Kotlin/Swift; monorepo com npm workspaces.
- **Não iniciar a Fase 1 antes dos spikes da Fase 0** e da validação humana do Gate 0.
- **Não commitar `internal/`** nem copiar conteúdo interno para `docs/`.
- **Não usar o protótipo como código de produção**; ele é referência de UX.
- **Sem decisões silenciosas:** registrar bibliotecas/decisões em `docs/decisoes-tecnicas.md`; mudanças de arquitetura também em `docs/arquitetura.md`.
- **Sem segredos** (`.env`, keystores, tokens, dados pessoais).
- **Textos de UI em pt-BR**, concisos e sem gírias; código e nomes técnicos em inglês.
- **Commits pequenos**, com typecheck/lint/testes passando antes de cada commit.
- Trabalhar em branch por fase e **parar/reportar ao final de cada gate**.

## Comandos esperados após bootstrap

A serem confirmados na Fase 0 (ainda não inicializado):

```bash
npm install
npm run typecheck
npm run lint
npm run test
npm run mobile
```

## Estado atual

- Documentação, protótipo e estrutura de pastas prontos.
- App ainda não inicializado.
- Próximo passo: **Fase 0** do plano de implementação (bootstrap + spikes técnicos).
