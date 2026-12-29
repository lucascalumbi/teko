# Teko: tarefas e lembretes — Documentação do projeto (fechamento do MVP)

> **Status:** linha de base do MVP fechada em **29/12/2026**
> **Produto:** Teko: tarefas e lembretes — app Android pessoal de tarefas, lembretes, hábitos e foco
> **Mercado/escopo:** uso pessoal · Android 8.0+ (API 26) · somente celulares, retrato · local-first (sem conta) · gratuito

---

## 1. Documentos do projeto

| Documento | Conteúdo |
|---|---|
| `docs/requisitos.md` (v1.0) | Requisitos funcionais (RF), não funcionais (RNF), regras de negócio, modelo de dados, fases e pendências |
| `docs/arquitetura.md` | Decisão de stack e arquitetura: React Native + Expo, módulos nativos, monorepo e painel web local opcional |
| `docs/backlog-mvp.md` | Histórias de usuário com critérios de aceite (68 histórias do MVP + nota de US-53 removida) |
| `docs/design/identidade-e-conteudo.md` | Proposta inicial de identidade visual, tokens de cor/tipografia, tom de voz, textos do tour, FAQ e microcopy |
| `docs/design/telas-e-fluxos.md` | Mapa de navegação, fluxos principais, inventário de telas e wireframes de baixa fidelidade |
| `prototype/index.html` + `prototype/README.md` | Protótipo navegável em HTML/CSS/JS (arquivo único, offline), com dados fictícios e cobertura dos fluxos principais |
| [`README.md`](../README.md) | Visão geral do repositório, estrutura de pastas e próximos passos |
| `docs/plano-implementacao-agente.md` | Plano detalhado de implementação por fases para agentes de código |

> Documentos internos de pesquisa de mercado e benchmark não fazem parte deste repositório público.

---

## 2. Números da linha de base

| Métrica | Valor |
|---|---|
| Histórias de usuário (MVP) | **68** |
| Habilitadores técnicos | **12** (EN-01 a EN-12) |
| Esforço estimado | **376 SP** (311 em histórias + 65 em habilitadores), ±30–40% — reestimar após os spikes com a stack definida |
| Ondas de entrega | **6** (Onda 0 a Onda 5) |
| Rodadas de levantamento/detalhamento | 12 rodadas de perguntas estruturadas |

### Ondas e marcos

| Onda | Foco | SP | Acumulado | Marco |
|---|---|---:|---:|---|
| 0 | Fundação técnica | 26 | 26 | Base pronta |
| 1 | Núcleo de tarefas e lembretes | 100 | 126 | **Alpha interno** |
| 2 | Organização, recorrência e dados | 104 | 230 | **MVP núcleo / Beta fechado** |
| 3 | Planejamento e visualizações | 70 | 300 | **Beta aberto** |
| 4 | Hábitos e foco | 52 | 352 | **Release Candidate** |
| 5 | Lançamento e polimento | 24 | 376 | **1.0** |

### Cenários de prazo (sprint de 2 semanas)
- **1 dev** (~16 SP/sprint): ~24–27 sprints (~11–12 meses).
- **2 devs** (~30 SP/sprint): ~13–15 sprints (~6–7 meses).
- **MVP núcleo (Ondas 0–2, 230 SP):** ~15 sprints solo (~7 meses) ou ~8 sprints com 2 devs (~4 meses).
- Recomendação: tratar as **Ondas 0–2** como primeiro release candidato e as Ondas 3–5 como atualizações.

---

## 3. O que está no MVP (resumo)

- **Tarefas:** criação rápida (FAB + campo rápido expansível, chips Hoje/Amanhã/Escolher data, campo de lista), edição com salvamento automático, detalhe em rolagem única com três seções (Importância e tags; Data, recorrência e lembretes; Notas e anexos) e ações ao final, anexos (imagens, PDFs, documentos comuns; até 25 MB; visualização interna), notas Markdown com checklist embutido (sem subtarefas), prioridade Nenhuma (padrão)/Baixa/Média/Alta, prazos/início, templates de tarefa, duplicar (com anexos), mover (menu/drag), concluir (checkbox/swipe com desfazer), "não farei", lixeira (esvaziada manualmente), edição em lote.
- **Listas e organização:** Caixa de entrada (nome fixo, sem seções), pastas (1 nível, colapsáveis no menu), **listas do usuário com seções personalizáveis** (padrão **"Sem seção"**, não excluível; criar/renomear/reordenar/excluir em Configurações da lista; excluir com tarefas pergunta se move para "Sem seção" ou exclui junto), cor/ícone/emoji na criação e em Configurações da lista, tags (com criação na hora e tela de gerenciamento), busca dedicada (lupa no topo, histórico das últimas 10, ações rápidas), Smart Lists com regras lineares E/OU/NÃO, ordenação por visão e filtros rápidos (bottom sheet + chips).
- **Recorrência:** diária, semanal, mensal, anual, personalizada (dias da semana, ex.: seg/qua/sex), por data de conclusão (ex.: 3 dias após concluir) e em datas específicas (seleção de dias em calendário); ocorrências perdidas com teto de 90; edição/exclusão "esta e as futuras" vs "todas" (preservando passadas/concluídas); pré-visualização de ocorrências futuras.
- **Lembretes:** múltiplos e ilimitados por tarefa; ações na notificação (concluir, adiar com escolha rápida, soneca, abrir); soneca flexível; Constant Reminder (intervalos 1/5/10/15/30/60 min, padrão 5, ações na notificação persistente); notificação de término (concluir/dispensar); lembrete diário 08:00; sem avisos automáticos de atraso; confiabilidade pós-reboot/fuso/DST.
- **Visualizações:** Hoje (Atrasadas → Tarefas de hoje → Hábitos), Amanhã, Semana, Mês, Concluídas, Lixeira, Não farei, Tags, Smart Lists; calendário completo (mês padrão, listas participantes e exibição configuráveis); agenda em blocos de tempo (dia padrão, 00–24h, 15 min, criar em horário vazio, arrastar/redimensionar, sobreposição com aviso); **cada lista tem um único modo de visualização (Lista ou Kanban)** — na Lista, tarefas agrupadas por seção quando há mais de uma (Caixa de entrada plana); no Kanban, **cada seção da lista vira uma coluna**; Matriz de Eisenhower; contagem regressiva; widgets Android variados e interativos.
- **Hábitos:** entidade separada, sem streak; tipos feito/não feito, repetições (unidade livre) e tempo; metas diária/semanal/personalizada (X por período ou a cada N dias); dias ativos × meta semanal; períodos do dia; registro retroativo; valor com +/− e regra de meta; lembretes com ação; arquivamento/reativação; histórico + resumo mês/ano + heatmap opcional.
- **Foco:** Pomodoro (25/5/15 a cada 4, customizável, ciclos configuráveis), cronômetro, "Iniciar foco" no item + tela Foco, mini-player e notificação persistente, funcionamento em segundo plano, pausa manual com ação "Iniciar pausa", manter tela ligada opcional, histórico de sessões abaixo do timer (inclui interrompidas).
- **Dados, backup e segurança:** offline-first sem conta; backup automático diário (cópia do banco SQLite criptografado + anexos; 1–10 cópias, padrão 7; ativável/desativável; cópia opcional na pasta pública só a última; falha gera status de erro + notificação discreta); backup manual ZIP (JSON + anexos) ou JSON com senha opcional, ICS somente tarefas abertas com data (recorrentes em RRULE); importação com validação, pergunta de backup de segurança, substituir/mesclar (mesmo ID atualizado pelo backup), resumo; apagar todos os dados com confirmação forte e volta ao onboarding; biometria/PIN (Imediato/1/5/15 min, padrão 1) + banco criptografado.
- **Navegação e UX:** menu lateral esquerdo (3 seções sem títulos; sem Configurações) + barra inferior de módulos com até 5 ícones sem rótulo no total, sendo **Configurações obrigatória e fixa à direita** + até 4 outros módulos configuráveis (padrão Calendário, Hábitos, Foco, Configurações); módulos fora da barra e configuração dos outros ícones em Configurações; topo minimalista com lupa, configurações da lista ao lado da lupa e três pontos para filtro e ordenação; Configurações da lista com Aparência (ícones, emoji opcional no lugar do ícone, cores predefinidas ou personalizada), Visualização (Lista/Kanban) e Seções (listas do usuário); ordem editável ("Editar menu"); botão "+" para criar; onboarding (tour em slides → Termos → config inicial → permissão) + dicas contextuais; tema claro inicial + azul; fontes e alto contraste; configurações em categorias com busca; FAQ offline; feedback por e-mail; notificações com controles individuais e privacidade.

---

## 4. Fora do MVP / futuro

- **v0.2:** login opcional + sync/backup na nuvem (backend e método a definir), integração com calendário do aparelho, quiet hours.
- **Futuro:** captura por voz/AI, AI Assistant, importação de concorrentes, MCP/URL Scheme, Apple Watch, lembrete por localização/e-mail, fuso para viagens, conquistas, painel geral de estatísticas, listas compartilhadas, atribuir/comentários, notas adesivas desktop, apps iOS/desktop/web, Quick Ball.
- **Fora do escopo:** NLP, extensão de navegador/captura por e-mail, Siri/Atalhos/Alexa, ruídos brancos, Apple Health, Slack/Notion/Zapier/IFTTT, cobrança/assinatura.

---

## 5. Deliberadamente adiado para o fechamento executivo

1. **Backend do sync e método de login** (v0.2). A stack mobile já foi decidida em `docs/arquitetura.md` (React Native + Expo/TypeScript).
2. **Design detalhado:** wireframes/telas de todos os fluxos, identidade visual (logo/ícone), temas, aparência de widgets/notificações.
3. **Conteúdo final:** textos do tour, FAQ, Termos de Uso, Política de Privacidade, URLs e e-mail de feedback (placeholders no MVP).
4. **QA:** plano de testes detalhado (matriz de dispositivos/fabricantes, fuso/DST, reboot, permissões, acessibilidade) e critérios de aceite visuais.
5. **Reestimativa:** Planning Poker após os spikes da stack definida (hoje 376 SP, ±30–40%).

---

## 6. Próximos passos sugeridos

1. Validar esta linha de base (produto) e congelar mudanças de escopo.
2. **Validado em 29/12/2026:** wireframes/fluxos de baixa fidelidade e identidade/conteúdo aprovados em `docs/design/`. **Protótipo navegável entregue** em `prototype/index.html` (ver `prototype/README.md`); falta validar o protótipo e finalizar textos/placeholders (tour, FAQ, Termos/Política, URLs e e-mail de feedback).
3. Executar os spikes técnicos da arquitetura escolhida (`docs/arquitetura.md`) e reestimar as histórias.
4. Protótipos técnicos das maiores riscos: lembretes/alarmes exatos e bateria, recorrência com ocorrências perdidas, blocos de tempo, banco criptografado + biometria, widgets e segundo plano.
5. Refinar backlog em histórias de desenvolvimento com critérios de aceite visuais e plano de QA.
6. Executar por ondas (0 → 5), usando "MVP núcleo" (Ondas 0–2) como primeiro release candidato.
