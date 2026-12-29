# Contribuindo com o Teko

Obrigado pelo interesse em contribuir! O projeto está em fase inicial: a documentação e o protótipo estão prontos, e o app ainda será inicializado.

## Antes de começar

Leia:

- [`README.md`](README.md) — visão geral e estrutura do repositório
- [`docs/arquitetura.md`](docs/arquitetura.md) — stack e arquitetura decididas
- [`docs/requisitos.md`](docs/requisitos.md) — requisitos e regras de negócio
- [`docs/backlog-mvp.md`](docs/backlog-mvp.md) — histórias e critérios de aceite
- [`prototype/README.md`](prototype/README.md) — o que está coberto no protótipo

## Fluxo sugerido

1. Abra uma issue descrevendo o problema ou a proposta antes de mudanças grandes.
2. Crie uma branch curta a partir da branch principal:
   - `feat/...` para funcionalidade
   - `fix/...` para correção
   - `docs/...` para documentação
   - `chore/...` para manutenção
3. Faça commits pequenos e descritivos, preferencialmente em pt-BR ou inglês simples.
4. Abra um Pull Request explicando:
   - o que mudou;
   - por que mudou;
   - como foi testado;
   - issues relacionadas.

## Padrões

- **Documentação e textos do produto:** pt-BR.
- **Código e nomes técnicos:** inglês.
- **Formatação:** respeitar `.editorconfig` (UTF-8, LF, 2 espaços; 4 em Kotlin/Swift).
- **TypeScript:** evitar `any` desnecessário; manter regras de domínio fora da UI.
- **Commits:** mensagens claras; não commitar segredos, `.env`, builds, `node_modules` ou artefatos locais.
- **Testes:** toda correção ou funcionalidade deve vir com testes quando a base de código existir.

## Estrutura do monorepo

- `apps/mobile` — app React Native + Expo
- `apps/web` — painel web complementar
- `packages/core` — domínio compartilhado
- `packages/api-contract` — contratos de API e validações
- `modules/` — módulos nativos Kotlin/Swift
- `prototype/` — protótipo navegável
- `docs/` — documentação pública
- `spikes/` — provas técnicas descartáveis

## Documentos internos

A pasta `internal/` é ignorada pelo Git e não faz parte do repositório público. Não mova análises internas de concorrentes ou planejamento sensível para `docs/`.

## Dúvidas

Abra uma issue com a label mais adequada ou inicie uma discussão no repositório.
