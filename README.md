# Teko: tarefas e lembretes

App mobile-first de tarefas, lembretes, hábitos e foco — Android primeiro, com iOS planejado em 6–12 meses e um painel web local opcional.

> **Estado atual:** requisitos, backlog, design, arquitetura e protótipo navegável concluídos. O app ainda **não foi inicializado** — a próxima etapa é validar os spikes técnicos e criar o projeto em `apps/mobile`.

## Stack decidida

- **Mobile (Android/iOS):** React Native + Expo + TypeScript
- **Painel web complementar:** React + TypeScript
- **Módulos nativos:** Kotlin (Android) e Swift (iOS)
- **Monorepo:** npm workspaces (a configurar junto com o primeiro app)
- **Semântica local-first:** sem conta e sem backend no MVP; sync/login na v0.2

Decisão completa em [`docs/arquitetura.md`](docs/arquitetura.md).

## Estrutura do repositório

```text
teko/
├── apps/
│   ├── mobile/                    # (a criar) app React Native + Expo
│   └── web/                       # (a criar) painel web complementar
├── packages/
│   ├── core/                      # (a criar) domínio compartilhado em TypeScript
│   ├── api-contract/              # (a criar) contratos de API e validações
│   └── config/                    # (a criar) configs compartilhadas (TS, lint, testes)
├── modules/
│   ├── teko-native-android/       # (a criar) módulo Kotlin/Expo Modules
│   └── teko-native-ios/           # (a criar) módulo Swift/Expo Modules
├── backend/                       # futuro (v0.2): API, login e sync
├── spikes/                        # provas técnicas descartáveis
├── prototype/                     # protótipo navegável em HTML/CSS/JS
├── docs/                          # requisitos, backlog, design, arquitetura
├── .editorconfig
├── .gitattributes
├── .gitignore
└── README.md
```

As pastas vazias possuem `.gitkeep` apenas para manter a estrutura no Git; remova o `.gitkeep` da pasta quando o projeto correspondente for inicializado.

## Documentação

- [`docs/README.md`](docs/README.md) — índice geral da documentação
- [`docs/plano-implementacao-agente.md`](docs/plano-implementacao-agente.md) — plano detalhado de implementação para agentes
- [`AGENTS.md`](AGENTS.md) — instruções resumidas para agentes de código
- [`docs/arquitetura.md`](docs/arquitetura.md) — stack, monorepo, módulos nativos, painel web local e riscos
- [`docs/requisitos.md`](docs/requisitos.md) — requisitos e regras de negócio
- [`docs/backlog-mvp.md`](docs/backlog-mvp.md) — histórias e critérios de aceite
- [`docs/planejamento-mvp.md`](docs/planejamento-mvp.md) — ondas, estimativas e riscos (roadmap interno)
- [`prototype/index.html`](prototype/index.html) — protótipo navegável
- [`prototype/README.md`](prototype/README.md) — cobertura e limitações do protótipo

## Próximos passos

1. Executar os spikes técnicos em `spikes/` (alarmes exatos/reboot, foreground service, widgets, SQLCipher/biometria e servidor local Android).
2. Reestimar o backlog em SP com a stack definida.
3. Inicializar o app Expo em `apps/mobile` e configurar os workspaces do monorepo.
4. Implementar primeiro o núcleo mobile; painel web local entra como entrega opcional posterior.

## Convenções iniciais

- Documentação em pt-BR.
- Código e nomes técnicos em inglês; textos da interface em pt-BR.
- Commits pequenos e descritivos.
- Não commitar segredos, `.env`, builds, `node_modules`, artefatos nativos gerados ou dados locais.


## Open source e contribuição

Este repositório está sendo preparado para ser público e, futuramente, open source.

- [`CONTRIBUTING.md`](CONTRIBUTING.md) — como contribuir
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — código de conduta
- [`SECURITY.md`](SECURITY.md) — como reportar vulnerabilidades
- **Licença:** [MIT](LICENSE) — projeto open source.

Documentos internos de pesquisa de mercado/benchmark ficam fora do repositório público (pasta `internal/`, ignorada pelo Git).
