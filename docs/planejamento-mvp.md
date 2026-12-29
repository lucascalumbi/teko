# Planejamento do MVP — Revisão de histórias, estimativas e ondas

> Data: 28/12/2026
> Base: `docs/backlog-mvp.md` (61 histórias originais, AC atualizados) e `docs/requisitos.md` (v0.7)
> Método: revisão crítica das histórias → ajustes (dividir/mesclar/esclarecer) → estimativa em story points (Fibonacci: 1, 2, 3, 5, 8) → priorização em ondas com dependências.
> Premissa importante: **a stack foi definida em 29/12/2026** (`docs/arquitetura.md`: React Native + Expo/TypeScript, com módulos nativos Kotlin/Swift e painel web local opcional em React/TypeScript). As estimativas seguem relativas, com incerteza de **±30–40%**, a recalibrar após os spikes técnicos e a reestimativa.

---

## 1. Revisão e ajustes nas histórias

### 1.1 Resumo dos ajustes

| Original | Ajuste | Motivo / resultado |
|---|---|---|
| US-01 | Dividida em **US-01A** (onboarding inicial + configuração) e **US-01B** (tour guiado pelos módulos) | O tour completo depende de todos os módulos existirem; US-01B vai para a Onda 5 |
| US-08 | Dividida em **US-08A** (campos básicos) e **US-08B** (notas em Markdown) | Tamanho e dependências (tags/seção chegam na Onda 2); Markdown vira entrega própria |
| US-13 | Dividida em **US-13A** (subtarefas) e **US-13B** (checklists) | São funcionalidades e UIs distintas |
| US-33 | Dividida em **US-33A** (notificação de término) e **US-33B** (lembrete diário panorâmico) | Duas entregas independentes; término depende dos blocos de tempo (Onda 3) |
| US-35 | **Incorporada** a US-32 (Constant Reminder) e US-50/US-51 (Pomodoro/cronômetro em segundo plano) | Era critério transversal de notificações em andamento; não precisa de história própria |
| US-37 | **Redefinida e dividida** em **US-37A** (kanban por seções: configuração e visualização) e **US-37B** (arrastar cartões entre seções) | Novo modelo: cada seção da lista vira uma coluna no Kanban; seções são criadas/renomeadas/reordenadas/excluídas nas Configurações da lista; total menor (5 + 3 = 8 SP) |
| US-38 | Dividida em **US-38A** (agenda dia/semana + criar blocos) e **US-38B** (arrastar/redimensionar 15 min) | Separa visualização básica da interação de arrastar/redimensionar; US-39 passa a depender de 38A/38B |
| US-40 | Dividida em **US-40A** (mensal, semanal, diário, agenda) e **US-40B** (anual, multi-dia, multi-semana) | 7 visões de calendário é grande demais para uma história |
| US-54 | Dividida em **US-54A** (widgets base) e **US-54B** (widgets extras + interativos) | Widgets de hábito/foco dependem das Ondas 4; US-54B vai para a Onda 4 |
| US-56 | Convertida em **critério transversal de DoD** (offline) | É uma propriedade de qualidade, não uma entrega isolada |
| US-58 | **Esclarecida**: exportar JSON completo + exportar subconjunto ICS; importar apenas JSON | Importação de ICS fica fora do escopo |
| US-42 | **Regra definida**: Importante = prioridade alta/urgente; Urgente = atrasada ou prazo ≤ 48h | Sem prazo = não urgente; demais combinações nos respectivos quadrantes |
| US-59 | Escopo reduzido à **UI/fluxo de bloqueio** (biometria/PIN) | Criptografia do banco/anexos/backup vira habilitador técnico (EN-03/EN-10) |
| Modelo de tarefa | **Status intermediário removido** (sem "Em andamento" nem "cancelada") | Tarefa é aberta ou concluída/reaberta; simplifica US-08A, US-12, filtros, kanban e Eisenhower |
| Hábitos | **Streak removido**; hábitos ganham tipos (feito/não feito, repetições, tempo), progresso parcial + check manual, metas diária/semanal/personalizada, dias ativos opcionais, agrupamento por período do dia, histórico + resumo mês/ano (mapa de calor opcional) e timer para hábitos por tempo | US-45 a US-47 reescritas; US-47 ajustada para 5 SP (resumo + heatmap opcional) |
| — | Nova **US-62** — Central de configurações | Hub para tela inicial, tema, primeiro dia, bloqueio, backup, privacidade, Pomodoro |
| — | Nova **US-63** — Hardening de acessibilidade e desempenho | Auditoria e correções antes do lançamento |
| — | Novos **habilitadores técnicos (EN-01 a EN-12)** | Fundação (arquitetura, banco criptografado, agendador de alarmes, recorrência, timers, widgets etc.) |

**Resultado:** 61 histórias originais → **69 histórias revisadas** (US-01A…US-63, com sufixos A/B) + **12 habilitadores técnicos**.

### 1.2 Critérios de aceite das histórias novas/divididas (resumo)

- **US-01A — Onboarding inicial + configuração** (3): boas-vindas + configuração inicial (tema claro padrão, primeiro dia domingo, tela inicial Hoje), com opção de pular; exibido só no primeiro uso.
- **US-01B — Tour guiado pelos módulos** (3): tour por tarefas, lembretes, calendário, hábitos e foco; pode ser pulado e revisto nas configurações.
- **US-08A — Editar tarefa: campos básicos** (5): editar título, notas (texto), lista, prioridade, prazo, início, duração/término; tags e seção habilitadas quando disponíveis (Onda 2); **sem status**; alterações refletem em todas as visões.
- **US-08B — Notas em Markdown** (3): renderização de títulos, negrito, listas e links; alternância editar/visualizar.
- **US-13A — Subtarefas** (5): criar/editar/excluir subtarefas; concluir/reabrir individual; indicador de progresso; concluir a pai não avisa e não altera subtarefas.
- **US-13B — Checklists** (3): itens simples com marcar/desmarcar e progresso; itens aceitam lembretes próprios (via US-29).
- **US-33A — Notificação de término** (3): tarefa com bloco (início + duração/término) notifica no fim do bloco com ações concluir/estender; reagenda se o bloco mudar.
- **US-33B — Lembrete diário panorâmico** (3): notificação diária em horário configurável com o resumo do dia; ativável/desativável.
- **US-37A — Kanban por seções: configuração e visualização** (5): modo exclusivo definido em **Configurações da lista → Visualização = Kanban** (sem seletor de visão no topo; alterável a qualquer momento preservando tarefas e seções); **cada seção da lista vira uma coluna**; seções são criadas/renomeadas/reordenadas/excluídas em **Configurações da lista → Seções**; a seção padrão **"Sem seção"** não pode ser excluída; excluir uma seção move suas tarefas para **"Sem seção"** (com confirmação); cada coluna exibe as tarefas da sua seção; configuração salva por lista; sem agrupamentos automáticos.
- **US-37B — Kanban: mover cartões entre seções** (3): arrastar cartão de uma coluna para outra **move a tarefa para a seção de destino**; ordenação manual dentro da coluna é respeitada; mudança reflete nas demais visões.
- **US-46 — Registrar hábitos e progresso** (5): marcar/desmarcar hoje e qualquer data passada; tipos feito/não feito, repetições e tempo; progresso parcial + check manual; hábitos por tempo aceitam lançamento manual ou timer; **sem streak**.
- **US-47 — Histórico e resumo de hábitos** (5): histórico de dias feitos (calendário/lista) + resumo com dias feitos no mês e no ano (mapa de calor anual por semana como complemento visual, a confirmar no design) no detalhe do hábito e visão geral na tela Hábitos; sem streak.
- **US-50 — Pomodoro** (8): ao terminar a fase de foco, o app notifica e **aguarda o usuário iniciar a pausa manualmente** (sem início automático); sessão pode ser vinculada a tarefa, hábito por tempo ou ser livre.
- **US-38A — Agenda em blocos: visão e criação** (8): visão dia/semana; criar bloco por início + duração ou início + término; faixa "Sem horário"; blocos posicionados no horário.
- **US-38B — Agenda: arrastar e redimensionar** (5): arrastar altera início; redimensionar adiciona/remove blocos de 15 min; alterações refletem na tarefa.
- **US-40A — Calendário: mensal, semanal, diário e agenda** (8): navegação entre as 4 visões; marcadores nos dias; tocar no dia lista tarefas.
- **US-40B — Calendário: anual, multi-dia e multi-semana** (5): visões restantes com marcadores e navegação.
- **US-54A — Widgets base** (8): tarefas de hoje, próximo lembrete/tarefa, adicionar rápido e projeto (lista escolhida na configuração do widget); atualização após alterações no app.
- **US-54B — Widgets extras e interativos** (8): widgets de calendário, hábito e foco; interatividade (concluir/check rápido) e tela de bloqueio.
- **US-62 — Central de configurações** (5): tela organizada em **categorias com busca interna** (Aparência, Tarefas, Notificações, Hábitos, Foco, Dados/Backup, Privacidade/Segurança, Ajuda/Sobre), com acessos para tela inicial, tema, primeiro dia da semana, densidade das listas (compacta/padrão/confortável), atalhos de soneca, ocultar hábitos do calendário, privacidade das notificações, **controles individuais por tipo de notificação**, **alto contraste e tamanho de fonte interno**, **esconder conteúdo em apps recentes (configurável)**, bloqueio, backup (ativável/desativável + N cópias), privacidade, Pomodoro (incluindo modo de contagem de ciclos), **FAQ local offline + feedback pelo app de e-mail (texto pré-preenchido + dados técnicos)**, **Apagar todos os dados (confirmação forte, pergunta sobre cópia pública, volta ao onboarding)** e sobre; preferências persistem.
- **US-63 — Hardening de acessibilidade e desempenho** (8): auditoria TalkBack/contraste/alvos/escala de fonte e desempenho (listas grandes, scroll ~60 fps, bateria) com correções.
- **US-42 (ajustada)**: Importante = prioridade alta/urgente; Urgente = atrasada ou prazo ≤ 48h; sem prazo = não urgente.
- **US-58 (ajustada)**: exportação manual em ZIP (JSON + anexos) ou somente JSON, com senha opcional; importação pergunta se substitui tudo ou mescla; exportação ICS (somente exportação).
- **US-57 (ajustada)**: backup automático diário = cópia do banco SQLite criptografado + anexos; cópias configuráveis (padrão 7); interno privado + cópia opcional em pasta pública.
- **US-35 (incorporada)**: notificação persistente com progresso passa a ser critério de US-32 (Constant Reminder) e US-50/US-51 (Pomodoro/cronômetro).

### 1.3 Decisões de produto incorporadas (28/12/2026)

- **Kanban**: abandonado o kanban padrão (a fazer / em andamento / concluído). O kanban é um **modo de visualização exclusivo de uma lista**, definido em **Configurações da lista → Visualização = Kanban** (sem seletor de visão no topo; pode ser alterado a qualquer momento); **cada seção da lista vira uma coluna**; seções são criadas/renomeadas/reordenadas/excluídas nas Configurações da lista (padrão **"Sem seção"**, não excluível); excluir uma seção move suas tarefas para **"Sem seção"**; arrastar cartão move a tarefa para a seção de destino; somente seções/colunas personalizadas.
- **Status da tarefa**: removido o status intermediário. Tarefa é aberta ou concluída/reaberta.
- **Matriz de Eisenhower**: Importante = prioridade alta ou urgente; Urgente = atrasada ou prazo ≤ 48h; sem prazo = não urgente.
- **ICS**: somente exportação (subconjunto de tarefas como eventos). Importação de backup continua apenas por JSON.
- **Ocorrências perdidas**: teto automático de **90 ocorrências mais recentes**; as excedentes não são geradas, com aviso discreto no detalhe da série. Lista de "Tarefas puladas" não existe: pular uma ocorrência = excluí-la.
- **Navegação e visões**: menu lateral esquerdo (3 seções e ordem definida pelo usuário; sem Configurações) + **barra inferior de módulos configuráveis** (ícones sem rótulo, limite de 5 no total, **Configurações obrigatória e fixa à direita** + até 4 outros módulos, padrão Calendário/Hábitos/Foco/Configurações); módulos fora da barra e configuração dos outros ícones ficam em Configurações (Módulos e Ícones da barra inferior). "Amanhã" e "Semana" sem atrasadas (atrasadas ficam em Hoje); "Mês" = lista de tarefas do mês corrente; "Todas" via busca/filtros.
- **Outros refinamentos**: busca textual só de tarefas; filtros rápidos (prioridade, tags, datas, recorrência, concluídas); tarefa rápida sem lista vai sempre para a Caixa de entrada; "não farei" encerra sem contar como concluída e vai para "Tarefas não feitas"; calendário exibe tarefas e hábitos (ocultáveis); lembrete diário = tarefas + hábitos pendentes; notificação de lembrete mostra somente título + ações (com opção de ocultar conteúdo na tela de bloqueio); backup automático = banco SQLite criptografado + anexos, manual = ZIP JSON+anexos ou JSON com senha opcional e importação pergunta substituir ou mesclar; widgets com 6 ações interativas; hábitos com dias ativos, período do dia, resumo mês/ano + heatmap opcional; sessões de foco listadas na tela Foco.
- **Templates**: só de tarefa, criados pelo usuário (sem templates embutidos); criados por "Salvar como template", usados pelo FAB/menu de nova tarefa e gerenciados na Central de configurações; guardam título, notas (com checklist Markdown), tags, prioridade e lembretes relativos; lista/seção/datas são escolhidas na criação.
- **Constant Reminder**: intervalos de 1, 5, 10, 15, 30 ou 60 min; padrão 5 min.
- **Smart Lists**: critérios do MVP: tags, prioridade, datas (prazo/início), lista/pasta, recorrência e texto no título.
- **Lixeira**: apenas tarefas; restauráveis e esvaziada manualmente (sem prazo automático); listas e hábitos excluem com confirmação, sem lixeira. Tarefas concluídas ficam em "Concluídas" indefinidamente até exclusão.
- **Backup**: cópias configuráveis (padrão 7), armazenamento interno privado + cópia opcional em pasta pública.
- **Pomodoro**: ao terminar o foco, notifica e aguarda o usuário iniciar a pausa manualmente.
- **Hábitos**: sem streak; tipos feito/não feito, repetições (ex.: 30 flexões) e tempo (ex.: 30 min); metas diária/semanal/personalizada; dias ativos opcionais (fora deles não conta como não feito); agrupamento por período do dia (Manhã/Tarde/Noite); progresso parcial + check manual; histórico de dias feitos + resumo de dias no mês e no ano (mapa de calor anual opcional); registro retroativo em qualquer data; tempo manual ou por timer (cronômetro/Pomodoro vinculado ao hábito); hábitos podem ser ocultados do calendário.
- **Menus**: menu lateral esquerdo com 3 seções: (1) listas do app — Caixa de entrada, Hoje (inclui atrasadas), Amanhã, Semana, Mês (lista do mês corrente); (2) pastas e listas do usuário (pasta = agrupamento visual; listas podem ficar fora de pastas); (3) Tarefas concluídas, Tarefas excluídas, Tarefas não feitas, Tags e Smart Lists. **Barra inferior**: ícones sem rótulo, limite de 5 no total; **Configurações é obrigatória e fixa à direita** + até 4 módulos escolhidos pelo usuário entre Calendário, Agenda em blocos de tempo, Matriz de Eisenhower, Hábitos, Foco, Contagem regressiva e Backup; seleção em Configurações → Ícones da barra inferior; módulos fora da barra em Configurações → Módulos. Ordem dos itens de cada seção definida pelo usuário no modo "Editar menu". "Todas" via busca/filtros; Amanhã/Semana sem atrasadas.
- **"Não farei"**: encerra a tarefa sem contar como concluída; vai para "Tarefas não feitas" e entra no histórico como encerrada; em recorrente, gera a próxima ocorrência normalmente; pode ser reaberta. Lista "Tarefas puladas" não existe mais; pular = excluir.
- **Busca e filtros**: busca textual só de tarefas; filtros rápidos: prioridade, tags, datas, recorrência, mostrar/ocultar concluídas. Tarefa rápida sem lista vai sempre para a Caixa de entrada.
- **Calendário, notificações e widgets**: calendário exibe tarefas e hábitos (hábitos ocultáveis nas configurações); lembrete diário = tarefas do dia + hábitos pendentes; notificações mostram detalhes por padrão com opção de ocultar; widgets permitem concluir tarefa, adicionar tarefa, marcar/desmarcar hábito, iniciar/pausar timer de foco, abrir tarefa/tela e navegar entre dias no calendário.
- **Sessões de foco**: histórico geral de atividades removido do MVP; a tela Foco lista as sessões realizadas.
- **Datas e visões (refinamento 29/12)**: tarefas podem ter data + hora, data sem hora ou sem data/hora; sem data/hora não aparecem em Hoje (ficam na lista/Caixa de entrada). Tarefa com início e prazo em dias diferentes aparece nos dois dias. Ocorrências futuras de recorrentes são pré-visualizadas nas listas e no calendário; o calendário é uma visualização das tarefas das listas que têm data (+ hábitos, ocultáveis). Notas Markdown concentram o checklist; não há subtarefas (ajuste posterior).
- **Lembretes (refinamento 29/12)**: chip "lembrar no horário" sugerido ao definir data/hora; atalhos de soneca configuráveis + qualquer data/hora; sem avisos automáticos de atraso (apenas lembretes definidos + resumo diário).
- **Outros (refinamento 29/12)**: "não farei" pode ser reaberta ou excluída (vai para Tarefas excluídas); hábitos com meta personalizada = X vezes por período OU a cada N dias e unidade em texto livre; cartões do kanban mostram as mesmas informações de uma tarefa na lista; dicas contextuais leves e dispensáveis por módulo; densidade das listas configurável.
- **Rodada final 29/12**: idioma **somente pt-BR**; **Calendário** e **Matriz de Eisenhower** como módulos globais (acessados pela barra inferior configurável ou por Configurações; Calendário abre mensal por padrão e alterna visões); **Smart Lists** na 3ª seção do menu esquerdo junto a Tags; ordem do Hoje: Atrasadas → Tarefas de hoje → Hábitos; tarefa com início e prazo aparece **só no dia do início** e atrasa só após o prazo, e **Adiar desloca início e prazo juntos**; lembrete de dia inteiro sugere **09:00** configurável; **Quick Ball fora do MVP** (US-55 cai de 5 para 3 SP); ICS exporta **todas as tarefas com data**; backup manual inclui **tudo** (tarefas, listas, hábitos, configurações, sessões de foco e anexos); Pomodoro com contagem de ciclos **configurável** (clássico ou diária); **controles individuais por tipo de notificação**; acessibilidade extra com **alto contraste + fonte interna**. **Total ajustado: 381 SP** (US-55 −2 SP; demais refinamentos absorvidos).
- **Rodada 29/12 (2)**: **arquivamento removido** (tarefas e listas); anexos = **imagens, PDFs e documentos comuns** (pré-visualização, 25 MB); **subtarefas e pastas em 1 nível**; excluir seção move tarefas para "Sem seção"; biblioteca de hábitos = **lista simples de exemplos**; em dias fora dos dias ativos o hábito pode ser configurado por hábito para aparecer ou não no Hoje; em repetições/tempo o hábito **só conta como feito com valor ≥ meta** (valor menor fica parcial); timer de hábito por tempo é **sempre cronômetro livre**; ação **"Iniciar foco"** no item + tela de Foco; notificação de término com ações **concluir/dispensar**; **som/vibração seguem o padrão do sistema**; esconder conteúdo em apps recentes **configurável** com bloqueio ativo; **Ajuda/FAQ + feedback por e-mail**; **Apagar todos os dados** com confirmação forte.
- **Rodada 29/12 (3)**: **Caixa de entrada com nome fixo** (não renomeia nem exclui); **tarefas concluídas permanecem na lista** e ficam **ocultas por padrão** por visão, com "Tarefas concluídas" como **filtro global**; toda criação de tarefa tem **campo de lista** (padrão: lista/coluna atual ou Caixa de entrada); no kanban, concluídas ocultas por padrão e nova tarefa vai para a lista da coluna; **calendário**: tocar no dia abre lista do dia + adicionar tarefa com a data; **Eisenhower**: somente tarefas abertas; **Smart Lists com lógica E/OU/NÃO** (US-24: 8 → **13 SP**); hábitos: dia sem registro conta como **não feito**, hábitos podem ser **arquivados** (mantêm histórico e reativam), notificação de repetições/tempo **preenche a meta e marca feito**; cópia pública do backup mantém **apenas a última cópia**; "Apagar todos os dados" **pergunta se apaga a cópia pública**; **aceite explícito de Termos/Privacidade** no onboarding; resumo diário padrão **08:00**; tela de Foco com opção **"manter tela ligada"**; anexos **sem limite total fixo** (mostrar espaço usado). **Total ajustado: 386 SP** (US-24 +5 SP).
- **Rodada 29/12 (4)**: edição de tarefa com **salvamento automático**; detalhe em **rolagem única com seções**; campo rápido **permanece aberto e vazio** para adições em sequência (contador); seleção em lote por **toque longo + botão "Selecionar"**; duplicar copia **tudo, inclusive anexos**; calendário mensal com exibição configurável (títulos + "mais" ou marcadores) e **escolha das listas participantes**; agenda abre em **Dia** e **tocar/arrastar em horário vazio cria tarefa** com início/duração preenchidos; pastas **expandem/recolhem no menu**; hábitos com **ordem manual** e arquivados em **Hábitos → Arquivados**; templates com **edição de nome e conteúdo**; "Apagar todos os dados" **volta ao onboarding**; FAQ **local offline**; busca em **tela dedicada com histórico recente**; orientação **somente retrato**. **Estimativas mantidas em 386 SP** (refinamentos absorvidos).
- **Rodada 29/12 (5)**: menu de ações da tarefa por **ícone de três pontos**; **deslizar à direita conclui / à esquerda abre ações**; estados vazios com **mensagem padrão neutra**; ordem do menu em **modo "Editar menu"** com alças; configurações em **categorias + busca**; widgets: hábito (todos ou selecionados), foco ocioso (iniciar Pomodoro/cronômetro livre), próximo vazio ("Nada agendado" + adicionar tarefa); notificação de lembrete mostra **somente título + ações**; **histórico geral de atividades removido do MVP** (US-53 removida −5 SP; ficam só sessões de foco na tela Foco); alterar meta de hábito vale **de hoje em diante** (histórico mantém meta antiga); feedback via **app de e-mail (texto pré-preenchido + dados técnicos)**; backup automático **ativável/desativável** + N cópias; exportação manual pelo **seletor de compartilhar/salvar do Android**; anexos com **pré-visualização interna** + abrir em app externo. **Total ajustado: 381 SP** (68 histórias + 12 habilitadores).
- **Rodada 29/12 (6)**: menus abrem por **ícones no topo + deslizar das bordas**; modo **"Editar menu"** pelo botão **"Editar" no topo do menu esquerdo**; ação **"Adiar" na notificação** abre escolha rápida (Hoje, Amanhã, Próxima semana, Escolher data); atalhos de lembrete: **no horário, 10 min antes, 1h antes, 1 dia antes + Personalizado**; item na lista tem corpo em **duas linhas**: **checkbox + título + data e hora** na primeira, **tag(s) + indicadores de conteúdo** na segunda quando houver (sem prioridade no item padrão); subtarefas **não indentadas** na lista (só no detalhe da pai; com data própria nas visões globais); concluídas visíveis em **seção "Concluídas" no fim da lista**; **Timeline** com barra do início até o prazo; agenda com faixa **00h–24h** rolável na hora atual; cores por **cor da lista** (hábitos com cor própria); hábitos com valor por **campo numérico +/−** e metas semanais/personalizadas aparecendo **todos os dias da semana, mesmo após bater a meta**; **histórico de sessões de foco abaixo do timer** na tela Foco; **widget de calendário** = mês compacto (tocar no dia abre o app) e **widget Hoje** = tarefas de hoje + hábitos pendentes; **tela de Backup** com data/hora do último backup + botão **"Fazer backup agora"**. **Estimativas mantidas em 381 SP**. *(Nota posterior: a Timeline foi removida do escopo em 29/12 — ver ajuste abaixo.)*
- **Rodada 29/12 (7)**: chips de data no campo rápido: **Hoje, Amanhã, Escolher data**; **mover tarefa** por menu "Mover" (3 pontos) e arrastando até a lista no menu; **"Salvar como template"** no menu de 3 pontos + detalhe; excluir tarefa vai direto para Tarefas excluídas **sem Snackbar de desfazer**; tocar em **tag** abre tela de gerenciamento (nome, cor) com lista; topo da lista é minimalista: **nome + lupa + configurações da lista ao lado da lupa + três pontos (Filtro e ordenação)** (contagem de abertas e modo/colunas ficam em Configurações da lista); **countdown** após a data mostra "aconteceu há X dias" até exclusão e **não notifica**; meta de hábito **"a cada N dias"** conta a partir da **última conclusão**; concluir tarefa durante foco **não encerra o timer**; **sessões interrompidas** aparecem no histórico de foco com tempo decorrido; resumo diário **não notifica sem pendências**; **ICS** exporta somente **tarefas abertas com data**; formato padrão **24h e DD/MM/AAAA**; falha de backup gera **status de erro + notificação discreta**; ao **mesclar** backup, mesmo ID é **atualizado pelos dados do backup**. **Estimativas mantidas em 381 SP**.
- **Rodada 29/12 (8)**: botão **"+" no topo do menu esquerdo** (Nova lista, Nova pasta, Nova tag, Nova Smart List); Smart Lists criadas/editadas em **tela de regras**; ordem do onboarding **Tour → Termos → configuração inicial → permissão**; editar **"esta ocorrência"** de recorrente vale para **esta e todas as futuras** (excluir "esta" remove só ela; "todas" = série inteira); semana dos hábitos segue o **primeiro dia configurado** (domingo); pausa do Pomodoro iniciada por **ação "Iniciar pausa" na notificação + botão na tela Foco**; Constant Reminder com ações **Concluir, Adiar, Desativar lembrete**; lembrete de hábito já feito é **cancelado** no restante do dia; ICS de recorrente em **série RRULE**; apps recentes **mostram** conteúdo por padrão (esconder é opcional); fonte interna em **Pequeno/Padrão/Grande/Extra grande**; resultados de busca com ações **abrir, concluir, mover para lista**; no campo rápido a tarefa vai para **"Sem seção"** (seletor no formulário completo); widget de hábito vazio com **"Nenhum hábito para hoje" + atalho**; concluir por deslizar mostra **Snackbar de Desfazer**. **Estimativas mantidas em 381 SP**.
- **Rodada 29/12 (9 — casos de borda)**: "todas as ocorrências" preserva passadas/concluídas (age sobre ocorrências abertas passadas e futuras); recorrência por conclusão tem primeira ocorrência normal (data opcional, sem data não atrasa); futuras pré-visualizadas podem ser editadas/excluídas com a mesma regra; tarefa com início e prazo aparece no calendário no **dia do início**; tarefa **só com início** fica atrasada após o início vencer; excluir tarefa leva **subtarefas e anexos** para a lixeira (lembretes cancelados; restaurar traz tudo; sem lista original → Caixa de entrada); hábito "a cada N dias" **não tem prazo até a primeira conclusão**; **dias ativos definem o Hoje** e a meta semanal vale por cima; reativar hábito arquivado **restaura lembretes**; importação mostra **resumo com contagens**, **valida antes de aplicar** (arquivo inválido = erro sem alterar nada; versões suportadas com conversão) e **substituir tudo substitui a lixeira**; "não farei" **cancela lembretes e remove o bloco da agenda**; **título até 200 caracteres** e notas sem limite prático. **Estimativas mantidas em 381 SP**.
- **Rodada 29/12 (10 — identidade, telas e conteúdo)**: nome **"Teko: tarefas e lembretes"** (logo/ícone placeholder até design final); tom de voz **conciso e direto, pt-BR, sem gírias**; **cor de destaque azul**; tour inicial em **slides ilustrados (um por módulo, Próximo/Pular)**; onboarding **sem escolha de tela inicial** (Hoje por padrão); **FAB somente em Hoje, listas/visões e kanban**; cabeçalho do Hoje só com **título "Hoje" + ícones**; filtros em **bottom sheet + chips de filtros ativos**; kanban com **“+” no topo de cada coluna** e colunas configuradas nas **Configurações da lista**; tela Hábitos com **resumo + cartões por período**; tela Foco com **timer grande + seletor + item vinculado + histórico abaixo**; **confirmação** antes de excluir lista, seção da lista, hábito, pasta, tag, template, contagem regressiva, esvaziar lixeira e apagar todos os dados; **Termos/Política/e-mail de feedback com placeholders** até o lançamento; **FAQ local** cobrindo os 6 temas (tarefas/listas/lembretes; permissões/notificações/bateria; hábitos e metas; Pomodoro e foco; backup/exportação/importação; privacidade/bloqueio/dados). **Estimativas mantidas em 381 SP**.
- **Rodada 29/12 (11)**: menu esquerdo **sem títulos de seção** (apenas divisores visuais); listas fixas rotuladas **"Concluídas", "Lixeira", "Não farei"**; **lupa no topo de todas as telas principais**; busca guarda **últimas 10 buscas**, inclui concluídas só se "mostrar concluídas" estiver ativo e **não inclui a lixeira**; tour com slides: boas-vindas + **Tarefas, Lembretes, Calendário, Hábitos, Foco e Widgets**; estados vazios com **mensagem genérica única** ("Nada por aqui"); widgets configurados **no configurador do Android ao adicionar**; subtarefa com data fica **oculta das visões globais quando a tarefa pai é concluída**; mover tarefa para outra lista → **"Sem seção"**; **reabrir** tarefa concluída/"não farei" **não restaura lembretes futuros** (reconfigurar); reduzir valor de hábito abaixo da meta → **volta a "não feito"**; antes de importar (substituir/mesclar), **perguntar se quer criar backup de segurança** dos dados atuais. **Estimativas mantidas em 381 SP**.
- **Rodada 29/12 (12 — detalhes finais)**: nome curto no launcher **“Teko”**; **Smart Lists** com condições em **sequência linear** E/OU/NÃO (**sem grupos/parênteses**) → US-24 volta de 13 para **8 SP** (−5); **tag criada na hora** no campo de tags; **criação de lista pede cor e ícone**; tempo de bloqueio configurável (**Imediato, 1 min, 5 min, 15 min; padrão 1 min**); backup automático com **1 a 10 cópias (padrão 7)**; botão **“Limpar”** do histórico de buscas **sem confirmação**; 2ª seção vazia quando não há listas/pastas do usuário; **Concluídas, Não farei e Lixeira** com ordenação padrão **manual por arrastar**. **Total ajustado: 376 SP** (68 histórias + 65 SP em habilitadores).
- **Ajustes pós-protótipo 29/12**: na tela Hoje, tarefas de hoje omitem o rótulo "Hoje" (contexto implícito; datas diferentes como "Ontem" em Atrasadas continuam visíveis); **cada lista tem um único modo de visualização — Lista ou Kanban —, definido e alterável em Configurações da lista**, sem seletor de visão no topo; tarefas e seções são preservadas ao alternar; **Agenda em blocos** passa a ser módulo global (barra inferior ou Configurações → Módulos). **Menu lateral direito removido**: módulos migram para uma **barra inferior de ícones sem rótulo (limite de 5 no total)**, com **Configurações obrigatória e fixa como o ícone mais à direita** e até 4 outros módulos escolhidos pelo usuário (padrão Calendário/Hábitos/Foco/Configurações); os demais módulos ficam em **Configurações → Módulos**, e a escolha dos outros ícones fica em **Configurações → Ícones da barra inferior**; **Configurações fica somente na barra inferior** (não aparece no menu esquerdo). **Topo minimalista**: lupa, configurações da lista ao lado da lupa e **três pontos** com Filtro e ordenação; **Item de tarefa em duas linhas**: checkbox + título + data/hora na primeira linha; tags + indicadores de conteúdo (notas e anexos) na segunda; prioridade fora do item padrão; **detalhe da tarefa com exatamente três seções** — Importância e tags (Nenhuma padrão, Baixa, Média, Alta), Data/recorrência/lembretes e Notas/anexos (checklist Markdown dentro das notas; **sem subtarefas**) —, título/notas diretos e data, hora, tags, lembretes e recorrência por seletores, com salvamento automático e **ações ao final**; **Recorrência**: Diária, Semanal, Mensal, Anual, Personalizada (dias da semana, ex.: seg/qua/sex), Por data de conclusão (ex.: 3 dias após concluir) e Em datas específicas (calendário para selecionar dias); **Data** no detalhe abre calendário para selecionar o dia (com “Sem data”); **Hora** abre um relógio duplo em duas etapas (primeiro horas em mostrador 24h com anel externo/interno, depois minutos), sem sugestões (sem definir/Sem hora = tarefa sem hora); **Lembretes** permitem vários por tarefa, atalhos rápidos e campos de quantidade + unidade (minutos, horas, dias) para lembretes personalizados; **Minimalismo nas listas**: sem contagem de abertas, linha de modo/seções ou instruções nas telas de lista/kanban; essas informações ficam em **Configurações da lista**, que também é minimalista: nome + abertas, **Aparência** (19 ícones, campo de Emoji para substituir o ícone, 10 cores predefinidas + seletor de cor personalizada), seletor segmentado **Visualização** (Lista/Kanban) e **Seções** nas listas do usuário, sem textos explicativos, “Modo atual” nem “Abrir lista”. **Estimativas mantidas em 376 SP** (US-44 reescrita como configuração do modo de visualização por lista; subtarefas/checklists removidos e prioridade "urgente" removida — reestimar US-13 e prioridades na próxima revisão).
- **Decisões pós-protótipo 29/12 (implementadas no protótipo)**: seção padrão “Sem seção” continua **renomável e reordenável** (não excluível); excluir seção com tarefas **pergunta se move para “Sem seção” ou exclui junto**; quick add em lista do usuário tem **seletor de seção**, “Escolher data” abre calendário e “mais” cria e abre o detalhe; **Caixa de entrada travada em Lista**; seções vazias visíveis; bloco único “Concluídas” mantido; mover para lista com várias seções pede a **seção de destino**; **filtros/ordenação reais**; **ações em lote completas**; **edição de contagem regressiva**, **pré-visualização de anexo**, **visualização Markdown** e **templates** aprofundados; **Tema Sistema** em onboarding/Configurações; **Aparência** com fundo, densidade, fonte e alto contraste; telas de **Tarefas, Notificações e Hábitos** em Ajustes; campo de busca de Configurações removido; **Agenda 00h–24h, Dia/Semana, arrastar/redimensionar**; **Calendário simplificado em Mês** no protótipo; **heatmap e estatísticas reais de hábitos**; **criação de listas, pastas, tags e Smart Lists**; arraste por **toque longo** no celular; logo/textos legais seguem como placeholders; **reestimativa de SP permanece adiada até a escolha da stack**. **Resíduos documentais corrigidos nesta rodada.**
- **Ajuste pós-protótipo 29/12 (seções e remoção da Timeline)**: **listas do usuário voltam a ter seções personalizáveis** — por padrão uma única seção **"Sem seção"** (não excluível), com criação/renomeação/reordenação/exclusão em **Configurações da lista → Seções**; excluir uma seção move suas tarefas para **"Sem seção"**; a **Caixa de entrada continua sem seções**; na visualização Lista as tarefas abertas são agrupadas por seção quando há mais de uma e **arrastar uma tarefa entre seções move a tarefa para a seção de destino** (inclusive seções vazias); na visualização **Kanban**, **cada seção vira uma coluna** (substituindo o antigo modelo de colunas como listas próprias ocultas); **Timeline foi removida do escopo** (modos restantes: Lista e Kanban; US-41 removida; protótipo atualizado). **Estimativas continuam pendentes de reestimativa após as mudanças de escopo.**

---

## 2. Ondas de entrega

Cada onda é um incremento potencialmente instalável (alpha/beta interno). Ondas priorizam **risco técnico + dependências + valor ao usuário**.

### Onda 0 — Fundação técnica (26 SP, 0 histórias + 5 habilitadores)

| ID | Item | SP |
|---|---|---|
| EN-01 | Setup do projeto, CI e padrões de código | 5 |
| EN-02 | Arquitetura em camadas + shell de navegação (drawer) | 5 |
| EN-03 | Banco local criptografado, migrações e repositórios | 8 |
| EN-07 | Design system base (temas, componentes, acessibilidade) | 5 |
| EN-11 | Harness de testes, CI e base de crash opt-in | 3 |
| **Total** | | **26** |

### Onda 1 — Núcleo de tarefas e lembretes (82 SP em histórias + 18 SP em habilitadores = 100 SP)

**Objetivo:** app já utilizável para capturar, organizar o básico e receber lembretes confiáveis.

| ID | História | SP | Depende de |
|---|---|---|---|
| US-01A | Onboarding inicial + configuração | 3 | EN-02, EN-07 |
| US-02 | Menu lateral esquerdo (3 seções + ordem do usuário; sem Configurações) + barra inferior configurável (ícones, máx. 5, Configurações obrigatória à direita; demais módulos em Configurações) | 5 | EN-02 |
| US-03 | Tela inicial configurável | 2 | US-62 |
| US-04 | Permissão de notificações (onboarding/contexto) | 3 | US-01A |
| US-05 | Alarmes exatos + guia de bateria | 3 | EN-05, US-04 |
| US-07 | Criar tarefa: FAB + campo rápido expansível | 5 | US-16 |
| US-08A | Editar tarefa: campos básicos | 5 | US-07 |
| US-09 | Concluir/reabrir com desfazer | 3 | US-07 |
| US-10 | Adiar tarefa | 3 | EN-05, US-07 |
| US-11 | Arquivar, duplicar, excluir tarefa | 3 | US-07 |
| US-12 | Tarefas atrasadas | 2 | US-08A |
| US-16 | Listas/projetos | 5 | EN-03 |
| US-17 | Arquivar/excluir lista | 3 | US-16 |
| US-29 | Múltiplos lembretes + checklist | 5 | EN-05, US-08A |
| US-30 | Notificação com ações | 3 | US-29 |
| US-31 | Soneca flexível | 3 | US-30 |
| US-34 | Confiabilidade de lembretes | 5 | EN-05, US-29 |
| US-36 | Visões fixas (Hoje/Amanhã/Semana/Mês etc.) + lista + filtros rápidos | 8 | US-07, US-16 |
| US-59 | Bloqueio do app (biometria/PIN) | 3 | EN-03 |
| US-61 | Data, virada do dia e fuso horário | 5 | EN-06 |
| US-62 | Central de configurações | 5 | US-02 |
| | **Subtotal histórias** | **82** | |
| EN-05 | Agendador de lembretes/alarmes + pós-reboot + permissões | 8 | EN-03 |
| EN-06 | Motor de datas/fuso/DST + virada do dia | 5 | EN-03 |
| EN-10 | Storage/criptografia de anexos + engine de backup/export | 5 | EN-03 |
| | **Subtotal habilitadores** | **18** | |
| | **Total da onda** | **100** | |

### Onda 2 — Organização, recorrência e dados (96 SP em histórias + 8 SP em habilitador = 104 SP)

**Objetivo:** tarefas completas (subtarefas, anexos, templates, filtros, recorrência) e proteção de dados (backup/exportação).

| ID | História | SP | Depende de |
|---|---|---|---|
| US-08B | Notas em Markdown | 3 | US-08A |
| US-13A | Subtarefas | 5 | US-07 |
| US-13B | Checklists | 3 | US-07 |
| US-14 | Anexos e imagens | 8 | US-08A, EN-10 |
| US-15 | Edição em lote | 5 | US-36 |
| US-18 | Pastas de listas | 3 | US-16 |
| US-19 | Seções personalizáveis nas listas do usuário | 3 | US-16 |
| US-20 | Tags globais | 3 | US-08A |
| US-21 | Busca textual | 3 | US-07 |
| US-22 | Ordenação e filtros rápidos por visão | 5 | US-36 |
| US-23 | Templates de tarefa | 5 | US-08A, US-13B, US-20 |
| US-24 | Smart Lists / filtros personalizados (lógica linear E/OU/NÃO, sem grupos) | 8 | US-07, US-20, US-22 |
| US-25 | Configurar recorrência e término | 5 | EN-04, US-08A |
| US-26 | Concluir/editar/adiar recorrente | 5 | US-25, US-09 |
| US-27 | Repetir pela data de conclusão | 3 | EN-04, US-25 |
| US-28 | Ocorrências perdidas e conclusão atrasada (teto 90) | 5 | EN-04, US-25 |
| US-32 | Constant Reminder (intervalos 1/5/10/15/30/60; padrão 5) | 5 | EN-05, US-29 |
| US-33B | Lembrete diário panorâmico | 3 | EN-05, US-36 |
| US-57 | Backup automático diário (banco SQLite criptografado + anexos; cópias configuráveis) | 8 | EN-10, EN-03 |
| US-58 | Exportar (ZIP JSON+anexos ou JSON, senha opcional) e importar (substituir ou mesclar) | 8 | EN-10 |
| | **Subtotal histórias** | **96** | |
| EN-04 | Motor de recorrência (RRULE, perdidas com teto 90, conclusão) | 8 | EN-03, EN-06 |
| | **Total da onda** | **104** | |

### Onda 3 — Planejamento e visualizações (67 SP em histórias + 3 SP em habilitador = 70 SP)

**Objetivo:** kanban por seções, agenda em blocos, calendário completo, Eisenhower, countdown, widgets base e captura rápida.

| ID | História | SP | Depende de |
|---|---|---|---|
| US-33A | Notificação de término de bloco | 3 | US-38A, EN-05 |
| US-37A | Kanban por seções: configuração e visualização | 5 | US-36 |
| US-37B | Kanban: mover cartões entre seções | 3 | US-37A |
| US-38A | Agenda em blocos: visão e criação | 8 | US-08A |
| US-38B | Agenda: arrastar e redimensionar (15 min) | 5 | US-38A |
| US-39 | Arrastar tarefa sem horário + conflitos | 5 | US-38A, US-38B |
| US-40A | Calendário: mensal, semanal, diário e agenda | 8 | US-07 |
| US-40B | Calendário: anual, multi-dia e multi-semana | 5 | US-40A |
| US-42 | Matriz de Eisenhower | 3 | US-08A |
| US-43 | Contagem regressiva (countdown) | 3 | EN-03 |
| US-44 | Modo de visualização único por lista (Configurações da lista) | 3 | US-36, US-37A |
| US-54A | Widgets base (hoje, próximo, adicionar, projeto) | 8 | US-36, US-07, EN-09 |
| US-55 | Captura rápida (compartilhar, atalhos; sem Quick Ball) | 3 | US-07 |
| | **Subtotal histórias** | **67** | |
| EN-09 | Infraestrutura de widgets (atualização, background, config) | 3 | EN-02 |
| | **Total da onda** | **70** | |

### Onda 4 — Hábitos e foco (47 SP em histórias + 5 SP em habilitador = 52 SP)

**Objetivo:** habit tracker completo, Pomodoro/cronômetro em segundo plano, sessões de foco na tela Foco e widgets extras.

| ID | História | SP | Depende de |
|---|---|---|---|
| US-45 | Criar hábitos e metas | 5 | EN-03, US-36 |
| US-46 | Registrar hábitos e progresso (parcial + check manual + timer) | 5 | US-45 |
| US-47 | Histórico e resumo de hábitos (dias no mês/ano + heatmap opcional) | 5 | US-46 |
| US-48 | Hábitos no Hoje e no calendário | 3 | US-45, US-36, US-40A |
| US-49 | Lembretes de hábitos | 3 | US-45, EN-05 |
| US-50 | Pomodoro (pausa iniciada manualmente) | 8 | US-07 |
| US-51 | Pomodoro em segundo plano + mini-player | 5 | US-50, EN-08 |
| US-52 | Cronômetro (também para hábitos por tempo) | 5 | EN-08 |
| US-54B | Widgets extras: calendário, hábito, foco + interativos | 8 | US-54A, US-45, US-50, US-40A |
| | **Subtotal histórias** | **47** | |
| EN-08 | Serviço de timer em segundo plano + notificação persistente + mini-player base | 5 | EN-02 |
| | **Total da onda** | **52** | |

### Onda 5 — Lançamento e polimento (19 SP em histórias + 5 SP em habilitador = 24 SP)

**Objetivo:** completar a experiência (tour, temas), privacidade e qualidade para lançamento.

| ID | História | SP | Depende de |
|---|---|---|---|
| US-01B | Tour guiado pelos módulos | 3 | Módulos das Ondas 1–4 |
| US-06 | Aparência e temas completos | 5 | EN-07, US-62 |
| US-60 | Analytics/crash opt-in e privacidade | 3 | EN-11, US-62 |
| US-63 | Hardening de acessibilidade e desempenho | 8 | Todas as ondas |
| | **Subtotal histórias** | **19** | |
| EN-12 | Preparação de lançamento (assets, política de privacidade, ficha da loja, beta) | 5 | — |
| | **Total da onda** | **24** | |

---

## 3. Resumo das ondas e marcos

| Onda | Foco | Histórias | SP histórias | SP habilitadores | SP total | Acumulado | Marco |
|---|---|---|---|---|---|---|---|
| 0 | Fundação técnica | — | — | 26 | 26 | 26 | Base pronta |
| 1 | Núcleo de tarefas e lembretes | 21 | 82 | 18 | 100 | 126 | **Alpha interno** |
| 2 | Organização, recorrência e dados | 20 | 96 | 8 | 104 | 230 | **MVP núcleo / Beta fechado** |
| 3 | Planejamento e visualizações | 14 | 67 | 3 | 70 | 300 | **Beta aberto** |
| 4 | Hábitos e foco | 9 | 47 | 5 | 52 | 352 | **Release Candidate** |
| 5 | Lançamento e polimento | 4 | 19 | 5 | 24 | 376 | **1.0** |
| **Total** | | **68** | **311** | **65** | **376** | | |

---

## 4. Estimativas de prazo (cenários)

Premissas de velocidade (a calibrar após 2–3 sprints):
- Sprint de **2 semanas**.
- **1 dev:** ~16 SP/sprint (faixa 14–20).
- **2 devs:** ~30 SP/sprint (faixa 26–36).
- Incerteza de **±30–40%** enquanto a stack não for escolhida.

| Onda | SP total | 1 dev (sprints) | 2 devs (sprints) |
|---|---|---|---|
| 0 — Fundação | 26 | 2 | 1 |
| 1 — Núcleo | 100 | 7 | 4 |
| 2 — Organização/dados | 104 | 7 | 4 |
| 3 — Planejamento | 70 | 5 | 3 |
| 4 — Hábitos/foco | 52 | 4 | 2 |
| 5 — Lançamento | 24 | 2 | 1 |
| **Total** | **376** | **~24–27 sprints (~11–12 meses)** | **~13–15 sprints (~6–7 meses)** |

**Marcos intermediários:**
- **Alpha interno (Ondas 0–1, 126 SP):** ~8 sprints solo (~4 meses) ou ~4–5 sprints com 2 devs (~2–2,5 meses).
- **MVP núcleo (Ondas 0–2, 230 SP):** ~15 sprints solo (~7 meses) ou ~8 sprints com 2 devs (~4 meses).
- **Beta aberto (Ondas 0–3, 300 SP):** ~19 sprints solo (~9,5 meses) ou ~10 sprints com 2 devs (~5 meses).
- **1.0 completo (Ondas 0–5, 376 SP):** ver tabela acima.

> Observação: o escopo definido como MVP é grande (376 SP). Para validar valor mais cedo, recomendo tratar as **Ondas 0–2 como primeiro release candidato ("MVP núcleo")** e as Ondas 3–5 como atualizações, sem mudar o escopo final do MVP.

---

## 5. Recomendação de recorte (se precisar acelerar)

Se o prazo apertar, estes itens são os candidatos mais naturais a ir para depois do 1.0 (sem comprometer o núcleo de tarefas + lembretes):
- **US-40B** (calendário anual/multi-dia/multi-semana) — 5 SP
- **US-54B** (widgets extras de hábito/foco) — 8 SP
- **US-06** completo (40+ temas/fundos/sons) — começar com 6–8 temas — 5 SP
- **US-24** Smart Lists com regras avançadas — começar com filtros simples — 8 SP
- **US-50/51** Pomodoro/cronômetro — se o foco inicial for só tarefas/lembretes — 18 SP

---

## 6. Riscos e decisões pendentes

**Riscos monitorados**
1. **Stack definida, spikes pendentes** — React Native + Expo/TypeScript decidida em `docs/arquitetura.md`; ainda é preciso validar em spikes os pontos nativos (alarmes exatos/reboot, foreground service, widgets, criptografia/biometria e servidor local). Reestimar com Planning Poker após os spikes.
2. **Confiabilidade de lembretes no Android** — permissões de alarmes exatos, otimização de bateria por fabricante e pós-reboot: protótipo técnico já na Onda 0/1 (US-05, US-34, EN-05).
3. **Restrições de segundo plano no Android 14+** — validar tipo de foreground service e políticas de bateria para Pomodoro/cronômetro e Constant Reminder.
4. **Tamanho do MVP** — estimativa atual de **376 SP** (após refinamentos de 28–29/12); recalibrar em Planning Poker após os spikes da stack definida e reavaliar cortes da seção 5 se necessário.
5. **Volume de ocorrências perdidas** — teto de 90 mais recentes; as excedentes não são geradas (sem lista de puladas), com aviso discreto no detalhe da série.

**Decisões de produto resolvidas em 28/12/2026** (detalhes nas seções 1.2 e 1.3): Eisenhower, ICS (somente exportação), ocorrências perdidas (teto 90; excedentes não são geradas, com aviso discreto; sem lista de puladas — pular = excluir), kanban por seções (cada seção da lista vira uma coluna; seções criadas/renomeadas/reordenadas/excluídas em Configurações da lista; excluir seção move tarefas para “Sem seção”; modo exclusivo definido nas Configurações da lista, alterável), status removido, templates (somente do usuário; conteúdo definido; salvar da tarefa/FAB/Configurações), intervalos do Constant Reminder, backup (automático = banco SQLite criptografado + anexos; manual = ZIP JSON+anexos ou JSON com senha opcional; importar pergunta substituir ou mesclar; cópias configuráveis padrão 7; interno + cópia pública opcional), lixeira apenas de tarefas (esvaziada manualmente), tarefas concluídas mantidas indefinidamente, Smart Lists (tags, prioridade, datas, lista/pasta, recorrência, título), Pomodoro com pausa manual, hábitos sem streak (tipos feito/não feito, repetições e tempo; progresso parcial + check manual; metas diária/semanal/personalizada; dias ativos opcionais; agrupamento por período do dia; histórico + resumo mês/ano + heatmap opcional; timer para hábitos por tempo; ocultáveis do calendário), **menu lateral esquerdo + barra inferior configurável** (esquerdo com 3 seções — listas do app, pastas/listas do usuário, concluídas/excluídas/não feitas/tags/Smart Lists —, ordem definida pelo usuário; barra inferior com ícones sem rótulo, limite de 5 no total, Configurações obrigatória e fixa à direita + até 4 outros módulos, padrão Calendário/Hábitos/Foco/Configurações; demais módulos e configuração dos outros ícones em Configurações), **"não farei"** (encerra sem contar como concluída; lista própria; recorrente gera próxima), busca só de tarefas, filtros rápidos (prioridade, tags, datas, recorrência, concluídas), tarefa rápida sem lista vai para a Caixa de entrada, calendário com tarefas e hábitos (hábitos ocultáveis), resumo diário com tarefas + hábitos pendentes, notificação de lembrete com somente título + ações (opção de ocultar conteúdo), widgets com 6 ações interativas e sessões de foco listadas na tela Foco (histórico geral removido).
