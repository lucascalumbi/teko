# Plano de implementação para agentes — Teko

> **Objetivo:** guiar um agente de código na implementação do MVP do Teko de forma incremental, verificável e alinhada às decisões de produto, design e arquitetura.
>
> **Fontes de verdade:** `docs/requisitos.md`, `docs/backlog-mvp.md`, `docs/design/`, `prototype/index.html`, `docs/arquitetura.md`.
>
> **Estado do repositório:** documentação, protótipo e monorepo vazio preparado. Nenhum app foi inicializado ainda.

---

## 1. Regras obrigatórias para o agente

1. **Ler antes de codar:** `README.md`, `docs/arquitetura.md`, `docs/requisitos.md`, `docs/backlog-mvp.md`, `prototype/README.md` e o protótipo quando a tarefa envolver UI/UX.
2. **Mobile-first:** o app Android é o produto principal. O painel web local é um plus opcional; não pode bloquear o núcleo mobile.
3. **Offline-first/local-first:** o MVP funciona sem conta, sem login e sem backend. Não adicionar telemetria, analytics ou chamadas de rede por padrão.
4. **Não usar `internal/` como fonte pública:** a pasta `internal/` é ignorada pelo Git e contém material interno. Nunca commitar nem copiar conteúdo dela para `docs/`.
5. **Protótipo é referência de UX, não código de produção:** não editar `prototype/` para implementar o app, salvo solicitação explícita.
6. **Textos da interface em pt-BR**, concisos e sem gírias. Código, nomes técnicos, branches e commits preferencialmente em inglês.
7. **Sem decisões silenciosas de arquitetura:** bibliotecas relevantes, mudanças de schema ou exceções ao plano devem ser registradas em `docs/decisoes-tecnicas.md` e, se alterarem a arquitetura, em `docs/arquitetura.md`.
8. **Sem segredos:** nunca commitar `.env`, chaves, keystores, certificados, tokens ou dados reais de usuário.
9. **Commits pequenos e verificáveis:** um commit por entrega lógica; rodar tipos, lint e testes antes de commitar.
10. **Ramos e gates:** criar uma branch por fase (`feat/fase-00-...` etc.); não fazer push direto em `main`/`master` sem autorização. Ao final de cada fase, parar e relatar entregáveis, testes, riscos e decisões pendentes para validação humana.
11. **Definição de pronto (DoD) por entrega:**
    - critérios de aceite da história/etapa atendidos;
    - testes automatizados relevantes passando;
    - TypeScript sem erros e lint limpo;
    - sem erros/avisos no console em fluxos principais;
    - acessibilidade básica (labels, contraste, alvos de toque);
    - documentação/decisões atualizadas;
    - nenhum item de `internal/` incluído.

---

## 2. Decisões já congeladas

- **Mobile:** React Native + Expo + TypeScript.
- **Web complementar:** React + TypeScript (SPA); entrega opcional posterior.
- **Nativos:** Kotlin no Android e Swift no iOS via Expo Modules API.
- **Monorepo:** npm workspaces.
- **Banco local:** SQLite criptografado (SQLCipher ou equivalente) — biblioteca escolhida e comprovada no spike da Fase 0.
- **Sem backend/sync/login no MVP.**
- **Android primeiro**, iOS em 6–12 meses.
- **Timeline removida** do produto.
- **Seções:** listas do usuário têm seções (padrão “Sem seção”); Caixa de entrada é plana e sempre Lista.
- **Protótipo validado:** usar como referência visual e de microcopy, mas implementar regras completas dos requisitos/backlog, não apenas o que o protótipo simula.

---

## 3. Ambiente e ferramentas esperadas

- Node.js LTS (fixar versão em `.nvmrc`/`.node-version`).
- Git e GitHub CLI opcional.
- Android Studio, Android SDK + emulador ou dispositivo físico; `adb`.
- JDK 17 (ou versão exigida pela versão atual do Gradle/Expo).
- Xcode + CocoaPods (somente para a fase iOS, em macOS).
- VS Code ou editor com suporte a TypeScript/ESLint.
- `npm` como gerenciador de pacotes (workspaces).

---

## 4. Estratégia de execução

- **Spikes primeiro:** validar os riscos nativos antes de construir o app inteiro.
- **Fatias verticais:** cada fase entrega algo executável no Android e persistido no banco.
- **Core fora da UI:** regras de tarefas, filtros, ordenação, recorrência, validação e contratos ficam em `packages/core` e `packages/api-contract`.
- **Sem telas grandes de uma vez:** construir telas e componentes conforme as histórias da fase.
- **Testes desde o início:** testes de domínio em Vitest, UI em Jest + React Native Testing Library e testes manuais/guiados em dispositivo.
- **Gate humano ao final de cada fase:** o agente deve pausar e apresentar um relatório antes da próxima.

---

## 5. Fases

### Fase 0 — Bootstrap do monorepo e spikes técnicos

**Objetivo:** deixar o projeto executável e reduzir os riscos nativos antes de investir no app completo.

#### 0.1 Estrutura e tooling
- Remover `.gitkeep` da pasta que for inicializada.
- Criar `package.json` raiz com workspaces (`apps/*`, `packages/*`).
- Criar `.nvmrc`/`.node-version` e configurar TypeScript strict/lint/format compartilhados em `packages/config`.
- Inicializar `apps/mobile` com Expo + TypeScript + Expo Router (verificar versão estável atual na documentação oficial; usar flags não interativas).
- Configurar scripts raiz: `typecheck`, `lint`, `test`, `mobile`.
- Adicionar GitHub Actions inicial (`ci.yml`) para instalar, typecheck, lint e rodar testes de `packages/*`/mobile quando houver código.
- Adicionar `docs/decisoes-tecnicas.md` para registrar decisões e resultados dos spikes.

**Aceite:** `npm install`, `npm run typecheck`, `npm run lint` e app Expo abrindo em Android (dev build/emulador) funcionam a partir de um clone limpo.

#### 0.2 Spikes obrigatórios (pasta `spikes/`, tempo-box de 1–2 dias cada)
Cada spike deve ser mínimo, descartável e documentado em `docs/decisoes-tecnicas.md` com: objetivo, abordagem, resultados, limitações, decisão e riscos restantes.

1. **Alarmes exatos + reboot + notificação com ações (Android)**
   - Agendar lembrete exato no futuro; notificar com ações (concluir/adiar/soneca/abrir);
   - Reagendar após reboot e após mudança de horário/fuso;
   - Testar permissões Android 12+ e comportamento em um fabricante/emulador.
   - **Saída:** biblioteca/estratégia escolhida para agendamento no Android.

2. **Foreground service + timers**
   - Rodar Pomodoro/cronômetro e/ou Constant Reminder em segundo plano com notificação persistente e ações;
   - Testar restrições Android 14+ (tipo de serviço, bateria, app fechado).
   - **Saída:** tipo de serviço, arquitetura Kotlin/Expo Module e limitações documentadas.

3. **Banco local criptografado + biometria**
   - Abrir SQLite criptografado, executar migrações/transações básicas e guardar chave no Keystore/BiometricPrompt;
   - Avaliar `op-sqlite`/SQLCipher vs alternativas (suporte a Expo prebuild, New Architecture, acesso nativo, backup).
   - **Saída:** biblioteca escolhida + estratégia de chaves/migrações.

4. **Widget Android**
   - Widget mínimo com dados do app e ação interativa via Glance/RemoteViews em Expo Module;
   - Avaliar atualização, limitações e esforço.
   - **Saída:** decisão de biblioteca/abordagem e risco para iOS/WidgetKit.

5. **Servidor local + painel web (Android)**
   - Módulo Kotlin expondo endpoint autenticado simples em foreground service;
   - QR/token de pareamento e acesso via navegador na mesma rede;
   - Avaliar HTTPS/certificado local, CORS, descoberta e acesso ao domínio/banco criptografado com app em segundo plano.
   - **Saída:** GO/NO-GO para o painel local no MVP e desenho do contrato `api-contract`.

#### Gate 0
Parar e apresentar: decisões técnicas, bibliotecas escolhidas, riscos, esforço restante e proposta de reestimativa. Não iniciar a Fase 1 sem validação humana dos spikes.

---

### Fase 1 — Fundação do app, domínio e dados

**Objetivo:** app Android executável com shell visual, banco criptografado e domínio testável.

**Entregáveis:**
- `packages/core`:
  - modelos e tipos: Task, List, Section, Folder, Tag, Reminder, Recurrence, Habit, HabitLog, Countdown, FocusSession, Settings etc. (começar pelo núcleo necessário às Fases 1–3);
  - utilitários de data/hora local, IDs, prioridade, ordenação e filtros;
  - validações puras e testes unitários (Vitest).
- `packages/api-contract`:
  - schemas Zod/DTOs de tarefas/listas/seções e envelope de erro/versionamento.
- `apps/mobile`:
  - tema claro/escuro/Sistema com tokens aprovados (`prototype/` e `docs/design/identidade-e-conteudo.md`);
  - fontes/densidade/contraste preparados via tokens;
  - navegação base (Expo Router) e shell inicial;
  - banco SQLite criptografado, migrações e repositórios;
  - armazenamento seguro de chave/credenciais;
  - componentes base: botão, chip, campo, sheet, ícone, estado vazio, task row.
- CI rodando typecheck/lint/testes.

**Aceite:** app abre no Android, persiste e lê dados criptografados, tema funciona, testes de domínio e banco passam.

---

### Fase 2 — Listas, seções e tarefas (núcleo)

**Objetivo:** fluxo principal de organização de tarefas funcionando de ponta a ponta no Android.

**Escopo:**
- Caixa de entrada (fixa, sem seções, sempre Lista).
- Pastas, listas do usuário e seções:
  - padrão “Sem seção” renomeável/reordenável, não excluível;
  - criar/renomear/reordenar/excluir seção; exclusão com escolha mover para “Sem seção” ou excluir tarefas junto;
  - seções vazias visíveis.
- Modos Lista e Kanban por lista do usuário; sem seletor no topo.
- Configurações da lista: nome, aparência (ícones/emoji/cor), visualização, seções.
- Tarefas:
  - criação rápida com seletor de lista/seção, chips Hoje/Amanhã/Escolher data, “Sem data”, “mais” abre detalhe;
  - item em duas linhas conforme design; checkbox com concluir/desfazer; menu de ações;
  - detalhe com **três seções**: Importância e tags; Data, recorrência e lembretes; Notas e anexos; ações ao final;
  - prioridade Nenhuma/Baixa/Média/Alta; tags; notas; anexos (armazenamento local + visualização);
  - data por calendário, hora por relógio duplo 24h em duas etapas, sem sugestões;
  - mover para lista (pedir seção se destino tiver várias), mover para seção, duplicar, salvar template, não farei, excluir para lixeira;
  - concluídas ocultas por padrão e bloco único “Concluídas” no fim quando ativado.
- Lista/Kanban:
  - agrupamento por seção na Lista;
  - arrastar tarefa entre seções (toque longo + arrastar e mouse/pointer);
  - Kanban: cada seção é uma coluna, “+” por coluna, arrastar cartões entre colunas;
  - conflito visual claro durante arraste.
- Testes: domínio de seções/ordenação/filtros; UI dos fluxos principais; persistência após reabrir.

**Aceite:** criar lista com seções, criar tarefas, editar detalhe, mover entre seções/listas, alternar Lista/Kanban e reabrir mantendo tudo.

---

### Fase 3 — Lembretes, recorrência e agendamento nativo

**Objetivo:** lembretes confiáveis e recorrência completa.

**Escopo:**
- Motor de recorrência em `packages/core`:
  - diária, semanal, mensal, anual, personalizada (dias da semana), por data de conclusão, em datas específicas, não repetir;
  - ocorrências perdidas com teto de 90 mais recentes;
  - edição/exclusão “esta e futuras” vs “todas” preservando histórico concluído;
  - pré-visualização de ocorrências futuras;
  - testes de DST/fuso/virada de dia.
- Lembretes múltiplos:
  - atalhos (No horário, 10 min, 1h, 1 dia antes), quantidade + unidade (minutos/horas/dias), remoção;
  - Constant Reminder (1/5/10/15/30/60; padrão 5), notificação persistente com ações;
  - notificação de término de bloco com concluir/dispensar;
  - lembrete diário às 08:00 configurável, sem notificar sem pendências;
  - soneca/adiar com atalhos configuráveis + qualquer data/hora;
  - reagendamento ao editar/concluir/excluir, reboot, mudança de horário/fuso.
- Integração Android nativa baseada no spike; ações da notificação chamam o domínio do app.
- UI completa de data/hora/recorrência/lembretes no detalhe.

**Aceite:** cenários de teste manuais e automatizados cobrindo criação, disparo, reboot, adiamento, conclusão, ocorrências perdidas e recorrência.

---

### Fase 4 — Organização, busca, filtros e produtividade

**Escopo:**
- Busca dedicada com histórico das últimas 10 buscas, limpar sem confirmação, incluir concluídas só quando ativado, excluir lixeira.
- Filtros reais (prioridade, tags, datas, recorrência, mostrar concluídas) e ordenação real (hora de início, prioridade, prazo, manual, criação) por visão.
- Smart Lists com regras lineares E/OU/NÃO e tela de regras.
- Templates: salvar de tarefa, usar na criação, listar/editar/excluir.
- Ações em lote: modo seleção, concluir, mover, alterar data/prioridade, tags e excluir.
- Visões fixas: Concluídas, Lixeira (esvaziar com confirmação), Não farei.
- Tags: criação inline, gerenciamento de nome/cor, tela da tag com tarefas.
- Pastas/lista: edição e exclusão com confirmação e opções definidas.
- Edição de menu (ordem do drawer) se prevista no backlog.

**Aceite:** fluxos de busca/filtro/ordenação refletem dados reais; Smart List recalcula; lote e lixeira funcionam e persistem.

---

### Fase 5 — Visões globais e módulos de planejamento

**Escopo:**
- Hoje (Atrasadas → Tarefas de hoje → Hábitos), Amanhã, Semana, Mês.
- Calendário completo:
  - mês padrão + anual/semanal/diário/agenda/multi-dia/multi-semana;
  - tarefas com data + hábitos ocultáveis; listas participantes;
  - dia selecionado e adicionar tarefa com data;
  - configuração de exibição títulos/pontos.
- Agenda em blocos:
  - dia/semana, 00h–24h rolável na hora atual, passos de 15 min;
  - criar ao tocar/arrastar em horário vazio;
  - arrastar/redimensionar; sobreposição com aviso visual;
  - faixa “Sem horário” e arrastar para agenda com sugestão de 30 min.
- Matriz de Eisenhower (somente abertas; Importante=Alta; Urgente=atrasada/≤48h).
- Contagem regressiva: criar/editar/excluir; “aconteceu há X dias”; sem notificações.
- Atalhos de integração entre tarefas/módulos (abrir detalhe, concluir).

**Aceite:** dados reais alimentam todas as visões; interações de agenda persistem; calendário reflete listas/hábitos conforme configuração.

---

### Fase 6 — Hábitos e Foco

**Escopo hábitos:**
- CRUD de hábitos: feito/não feito, repetições (unidade livre), tempo;
- metas diária, semanal e personalizada (X por período ou a cada N dias);
- dias ativos, período do dia (Manhã/Tarde/Noite), ordem manual;
- registro de hoje e datas passadas, progresso parcial, regra valor ≥ meta;
- arquivamento/reativação e exclusão com confirmação;
- histórico, resumo mês/ano, mapa de calor anual real;
- lembretes de hábitos com ação “marcar como feito”;
- ocultar hábitos do calendário;
- integração com Hoje e calendário.

**Escopo Foco:**
- Pomodoro configurável e cronômetro;
- iniciar/pausar/continuar/encerrar; ciclo de foco, pausa manual com ação “Iniciar pausa”;
- foreground service + notificação persistente;
- mini-player persistente; “manter tela ligada” opcional;
- vínculo com tarefa/hábito/livre; histórico de sessões (inclui interrompidas).

**Aceite:** hábitos persistem com histórico correto; timers continuam em segundo plano; ações de notificação atualizam estado.

---

### Fase 7 — Configurações, onboarding, segurança e backup

**Escopo:**
- Onboarding na ordem: tour em slides → Termos/Privacidade (placeholders configuráveis) → configuração inicial (tema e primeiro dia da semana; sem escolher tela inicial) → permissão de notificações; dicas contextuais.
- Configurações completas por categoria:
  - Aparência: tema claro/escuro/Sistema, fundo, densidade, fonte, alto contraste;
  - Tarefas: padrões, templates;
  - Notificações: controles por tipo, lembrete diário/horário, sons/vibração, privacidade;
  - Hábitos e Foco;
  - Dados e Backup;
  - Privacidade e Segurança;
  - Ajuda e Sobre: FAQ local, links/placeholders, feedback.
- Bloqueio por biometria/PIN (tempos configuráveis; esconder conteúdo em apps recentes).
- Backup:
  - automático local diário (banco criptografado + anexos; N cópias 1–10, padrão 7; pasta pública opcional com só a última cópia; status de erro);
  - manual ZIP (JSON + anexos) ou JSON com senha opcional; ICS só exportação de tarefas abertas com data;
  - importação com validação, pergunta de backup de segurança, substituir/mesclar, resumo e erros claros;
  - apagar todos os dados com confirmação forte, pergunta sobre cópia pública e retorno ao onboarding.
- Templates e configurações persistidas.

**Aceite:** ciclo de backup/restauração e apagar dados testados; bloqueio funciona; onboarding roda só no primeiro uso.

---

### Fase 8 — Widgets, painel web local (plus) e polimento

**Escopo widgets Android:**
- Widgets: Hoje, próximo, projeto/lista específica, adicionar rápido, calendário (mês compacto), hábito e foco; ações interativas e tela de bloqueio conforme requisitos.
- Atualização após mudanças no app e interações nativas chamando domínio.

**Escopo painel web local (opcional; somente se spike 5 der GO):**
- `apps/web`: React/TypeScript SPA de tarefas (listas, seções, tags, datas, prioridade, concluir/mover/excluir, busca/filtros).
- Servidor local Android em foreground service, pareamento via QR/token, API versionada via `packages/api-contract`, HTTPS/token conforme decisão do spike, revogação de dispositivos.
- Toda escrita passa pelo domínio do app e reagenda lembretes; nunca SQLite direto.
- Documentar limitações: mesma rede, celular ligado, Android-only inicialmente.
- Se inviável no prazo/risco, registrar decisão e adiar sem bloquear o MVP mobile.

**Escopo QA/polimento:**
- acessibilidade (TalkBack, contraste, alvos de toque, escala de fonte);
- desempenho em aparelho médio e listas grandes;
- estados vazios "Nada por aqui", mensagens e microcopy;
- testes de regressão dos fluxos críticos;
- builds de release Android/assinatura (sem segredos no repo).

**Aceite:** widgets funcionam; painel local (se GO) organiza tarefas de ponta a ponta; critérios de acessibilidade/performance básicos atendidos.

---

### Fase 9 — Porte iOS (após Android MVP estável, 6–12 meses)

**Escopo:**
- Aproveitar `packages/core`, `packages/api-contract` e UI React Native/Expo;
- Implementar módulos Swift: notificações locais/ações, WidgetKit, Keychain/biometria, limitações de background/Live Activities;
- Adaptar navegação/gestos/ícones/permissões iOS;
- Testar em dispositivo físico e TestFlight;
- Servidor local persistente **não** será suportado no iOS; painel web remoto dependerá de backend futuro.

**Aceite:** paridade funcional definida com o produto para iOS; limitações documentadas.

---

### Fora do plano inicial (v0.2+)

- Backend, login e sync na nuvem.
- Painel web remoto/acesso fora da rede local (depende de backend/relay).
- Integração com calendário do aparelho, quiet hours.
- Funcionalidades de futuro do backlog (voz/IA, Apple Watch, etc.).

---

## 6. Estrutura de pastas alvo durante a implementação

```text
teko/
  apps/
    mobile/
      app/                      # rotas Expo Router
      src/
        components/
        features/
        data/
        services/
        theme/
        hooks/
      assets/
      modules/                  # módulos Expo locais, se necessário
      app.config.ts
    web/
      src/
  packages/
    core/
      src/
      tests/
    api-contract/
      src/
    config/
  modules/
    teko-native-android/
    teko-native-ios/
  spikes/
  docs/
  prototype/
```

Regras:
- Regras de negócio não ficam em componentes de tela.
- Acesso ao banco passa por repositórios.
- Chamadas nativas ficam encapsuladas em serviços/módulos com interfaces tipadas.
- Dados de demonstração, se usados, são `dev`/`fixtures` e nunca incluem dados reais.

---

## 7. Matriz de verificação por fase

| Fase | Verificação mínima |
|---|---|
| 0 | Spikes executáveis + decisões documentadas + app Expo buildando |
| 1 | Typecheck/lint/testes; abrir app; persistir dado criptografado |
| 2 | Criar/editar/mover/concluir tarefas; seções e Kanban; reabrir preserva dados |
| 3 | Lembrete dispara; reboot reagenda; recorrência e ocorrências perdidas testadas |
| 4 | Filtros/ordenação reais; busca; Smart List; lote; lixeira |
| 5 | Hoje/Amanhã/Semana/Mês; calendário; agenda arrastável; Eisenhower; countdown |
| 6 | Hábitos com histórico/heatmap; Pomodoro/cronômetro em background |
| 7 | Onboarding; backup/importação; bloqueio; apagar dados |
| 8 | Widgets; painel local (se GO); acessibilidade/performance; release build |
| 9 | iOS com módulos nativos e paridade acordada |

---

## 8. Riscos e regras de parada

Parar e pedir decisão humana se:
- spike de alarmes exatos/reboot ou foreground service falhar ou exigir mudança de escopo;
- o banco criptografado não funcionar com a biblioteca escolhida ou com o servidor local;
- o servidor local não conseguir acessar o domínio/banco com segurança;
- uma tarefa exigir mudança de requisito ou de UX já validada;
- surgir necessidade de backend/sync antes da v0.2;
- uma fase passar muito do tempo estimado sem entregável verificável.

Riscos principais já conhecidos:
- limitações de fabricantes Android para background/alarmes;
- concorrência de acesso ao banco entre app e servidor local;
- HTTPS/pareamento local no navegador;
- restrições de background/widgets no iOS;
- escopo grande do MVP — priorizar Ondas 0–2/ fatias verticais primeiro.

---

## 9. Ordem de execução imediata

1. Fase 0.1 — bootstrap e tooling.
2. Fase 0.2 — spikes 1 (alarmes/reboot), 2 (foreground service), 3 (SQLCipher/biometria); depois 4 (widget) e 5 (servidor local).
3. Relatório do Gate 0 + reestimativa de SP.
4. Fase 1 — fundação, domínio, banco e shell.
5. Fase 2 — listas, seções e tarefas (primeiro fluxo completo).
6. Seguir fases 3–9 conforme priorização e capacidade da equipe.
