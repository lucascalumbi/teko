# Teko — Protótipo navegável

Protótipo interativo de média/alta fidelidade do MVP, construído em **um único arquivo HTML/CSS/JS** (sem dependências, funciona offline): [`index.html`](./index.html).

> **Status:** protótipo para validação de fluxos, navegação, layout e microinterações. Os dados são fictícios, vivem em memória e **não persistem ao recarregar**. Não há código de produção nem integração com Android.

## Como abrir

- Abra `prototype/index.html` em qualquer navegador moderno (Chrome, Firefox, Edge ou Safari).
- Em telas grandes o protótipo aparece dentro de uma moldura de celular (390 × 844) com uma barra de controles acima: **Onboarding** (reinicia o primeiro uso) e **Tema escuro** (alterna claro/escuro).
- Em telas pequenas (até 520 px de largura) o app ocupa a tela inteira, sem a barra de controles.

## O que está navegável

### Fluxos principais

- **Onboarding:** 7 slides do tour → Termos/Privacidade (placeholders) → configuração inicial (tema **Claro/Escuro/Sistema** e primeiro dia da semana) → permissão de notificações (permitir/agora não).
- **Menu esquerdo:** seções sem títulos (Caixa de entrada, Hoje, Amanhã, Semana, Mês; pastas e listas do usuário; Concluídas, Lixeira, Não farei, Tags e Smart Lists). Pastas expandem/recolhem; **Nova lista**, **Nova pasta**, **Nova tag** e **Nova Smart List** funcionam pelo botão “+” do menu. Listas de exemplo: Compras, Casa, Trabalho e Projetos.
- **Barra inferior de módulos:** ícones **sem rótulo** (com rótulo de acessibilidade), **limite de 5 no total**. **Configurações é obrigatória e fica fixa como o ícone mais à direita**; o usuário escolhe até **4 outros módulos**. Padrão inicial: Calendário, Hábitos, Foco e Configurações. Módulos abertos por **Configurações → Módulos** exibem **Voltar** e retornam a Configurações.
- **Hoje:** seções Atrasadas, Tarefas de hoje (sem o rótulo “Hoje” nas tarefas de hoje), Hábitos; filtros e ordenação reais; chips de filtros ativos; concluir com desfazer; concluídas opcionais.
- **Seções nas listas do usuário:** cada lista do usuário começa com uma única seção **“Sem seção”**, que pode ser renomeada e reordenada, mas não excluída. Em **Configurações da lista → Seções** é possível criar, renomear, reordenar e excluir seções; ao excluir uma seção com tarefas, o app pergunta se deve **mover as tarefas para “Sem seção” ou excluir as tarefas junto**. A **Caixa de entrada** é plana, não tem seções e fica sempre no modo **Lista**.
- **Modo de visualização por lista (Lista ou Kanban):** listas do usuário abrem diretamente no seu modo configurado; **não há seletor de visão no topo**. Em **Lista**, tarefas abertas são agrupadas por seção quando há mais de uma (seções vazias permanecem visíveis) e é possível **arrastar uma tarefa entre seções** (mouse ou toque longo + arrastar). Em **Kanban**, **cada seção da lista vira uma coluna**; “+” por coluna cria tarefa naquela seção e arrastar cartões entre colunas move a tarefa para a seção de destino (mouse ou toque longo + arrastar).
- **Topo das listas:** **lupa (busca)**, **configurações da lista** ao lado da lupa e **três pontos** com **Filtro e ordenação**, **Selecionar tarefas** e ordenação real (Hora de início, Prioridade, Prazo, Manual, Criação). Filtros reais por prioridade, tag, data, recorrência e mostrar concluídas.
- **Edição em lote:** em **⋮ → Selecionar tarefas**, marque várias tarefas e use **Ações**: concluir, mover para lista (com escolha de seção se necessário), alterar data, alterar prioridade, adicionar/remover tags e excluir.
- **Configurações da lista (minimalista):** nome + quantidade de abertas; **Aparência** com **Ícone** (19 opções), **Emoji** (substitui o ícone), **Cor** (10 predefinidas + cor personalizada); **Visualização** (Lista/Kanban, somente listas do usuário); **Seções** nas listas do usuário com renomear, reordenar, excluir e **Nova seção**. Sem textos explicativos, “Modo atual” nem “Abrir lista”.
- **Quick add:** FAB em Hoje/listas, “+” nas colunas do Kanban e clique em horário vazio da agenda; título, chips **Hoje/Amanhã/Escolher data** (abre o calendário; permite “Sem data”), lista, **seletor de seção** para listas do usuário com seções, lembrete e “mais”. O campo permanece aberto com contador; **“mais” cria a tarefa e abre o detalhe da tarefa**.
- **Mover tarefa:** **Mover para lista** pelo menu de ações; se a lista de destino tiver várias seções, o app pede a **seção de destino**; caso contrário, vai para “Sem seção”. Também há **Mover para seção** na própria lista.
- **Detalhe da tarefa:** título editável + **exatamente três seções** — **Importância e tags** (Nenhuma padrão, Baixa, Média, Alta + tags); **Data, recorrência e lembretes** (data por calendário, hora por relógio duplo em duas etapas, recorrência completa, múltiplos lembretes); **Notas e anexos** (notas Markdown com alternância **Editar/Visualizar** e checklist `- [ ]`/`- [x]`, anexo com **pré-visualização interna simulada**) — e **ações ao final** (Iniciar foco, Adiar, Mover). **Sem subtarefas.** Ações no menu “⋮”: concluir/reabrir, adiar, mover para lista, mover para seção, duplicar, **salvar como template** (com nome), não farei, excluir para a Lixeira.
- **Templates:** salvos a partir de uma tarefa, listados em **Configurações → Tarefas** com opção de excluir.
- **Agenda em blocos:** **00h–24h**, visões **Dia e Semana**, tarefas sem horário em faixa compacta, blocos com sobreposição lado a lado e criação ao clicar em horário vazio; blocos podem ser **arrastados** e **redimensionados** (em passos de 15 min) com mouse/ponteiro; rolagem abre próxima à hora atual.
- **Calendário:** visão **Mês** (simplificada no protótipo), navegação entre meses, exibição Títulos/Pontos e painel do dia selecionado com “Adicionar tarefa”.
- **Matriz de Eisenhower:** quatro quadrantes com tarefas de exemplo; concluir remove da matriz; abrir abre o detalhe.
- **Hábitos:** resumo do dia, agrupamento por período (Manhã/Tarde/Noite), tipos feito/não feito, repetições e tempo com +/−, arquivados com reativação, FAB para novo hábito, detalhe com **estatísticas reais** (dias feitos no mês/ano conforme o histórico do protótipo) e **mapa de calor anual** derivado do histórico.
- **Foco:** Pomodoro e Cronômetro, iniciar/pausar/continuar/encerrar, manter tela ligada, item vinculado, histórico de sessões e **mini-player** persistente nas demais telas.
- **Contagem regressiva:** criar e **editar** título, data e hora; exibe tempo restante ou “aconteceu há X dias”; não gera notificações.
- **Tags:** tela de listagem e gerenciamento de tag (nome, cor, tarefas vinculadas), criação e exclusão.
- **Smart Lists:** criação/edição com regras lineares (E/OU/NÃO) por Título, Tag, Prioridade, Lista e Recorrência; resultados recalculados.
- **Busca:** busca por título/tags, buscas recentes com limpar, opção “Mostrar concluídas” e resultados com ações.
- **Configurações:** sem campo de busca visual; seções **Barra inferior**, **Módulos** e **Ajustes**:
  - **Aparência:** Tema (Claro/Escuro/**Sistema**), Fundo, Densidade das listas, Tamanho da fonte e Alto contraste.
  - **Tarefas:** lista padrão para novas tarefas, prioridade padrão e gerenciamento de templates.
  - **Notificações:** controles individuais (tarefas, hábitos, resumo diário + horário, término de bloco, Constant Reminder, Pomodoro/cronômetro, sons, vibração, ocultar na tela de bloqueio).
  - **Hábitos:** ocultar hábitos do calendário e acesso aos arquivados.
  - **Foco** e **Privacidade e Segurança** permanecem placeholders neste protótipo.
- **Backup:** último backup, backup manual, automático, cópias 1–10, cópia pública, importação simulada com backup prévio e resumo, e “Apagar todos os dados” com confirmação forte que zera o protótipo e reabre o onboarding. Exportações ZIP/JSON/ICS continuam como placeholders.
- **Ajuda e Sobre:** FAQ local com 6 temas, botão de feedback (placeholder) e links de Termos/Privacidade como placeholder.
- **Tema claro/escuro/Sistema** com a paleta azul aprovada (#2563EB / #60A5FA), atualizável pelo onboarding e por Configurações → Aparência.

## O que é simulado ou está fora deste protótipo

- **Sem persistência:** recarregar a página reinicia os dados de exemplo.
- **Sem backend/Android real:** notificações, alarmes, widgets, permissões do sistema, biometria, banco criptografado, compartilhamento de arquivos e execução em segundo plano são apenas representados visualmente ou por mensagens.
- **Placeholders explícitos:** exportações de backup (ZIP/JSON/ICS), pré-visualização real de anexo, exportação/importação reais de arquivos, ajustes de Foco e Privacidade e Segurança, links/URLs finais de Termos/Privacidade e e-mail de feedback.
- **Dados estáticos de exemplo:** calendário fixo em dezembro/2026 e contagens relativas a 29/12/2026; Eisenhower usa itens de exemplo; listas e seções usam tarefas de exemplo (com datas relativas simplificadas); labels de período simplificados. O calendário do protótipo foi simplificado para a visão Mês.
- **Gestos:** o arraste entre seções/colunas funciona com mouse (HTML5 drag and drop) e há suporte básico a **toque longo + arrastar** via Pointer Events; swipe para concluir, pinch e arrastar blocos na agenda com gesto nativo ainda não são simulados. A agenda usa arraste/redimensionamento por ponteiro.
- **Seleção em lote:** entra pelo menu **⋮ → Selecionar tarefas**; o toque longo na tarefa é usado para arrastar tarefas em listas com seções.

## Rastreabilidade

- Requisitos e regras: `docs/requisitos.md`
- Backlog e critérios de aceite: `docs/backlog-mvp.md`
- Planejamento e ondas: `docs/planejamento-mvp.md`
- Identidade, copy e microcopy: `docs/design/identidade-e-conteudo.md`
- Fluxos, inventário de telas e wireframes: `docs/design/telas-e-fluxos.md`

## Próximos passos sugeridos

1. Validar as decisões implementadas no protótipo.
2. Comparar stacks (Kotlin + Compose, KMP + Compose Multiplatform, Flutter, React Native/Expo), escolher a arquitetura e reestimar as histórias.
3. Rodar protótipos técnicos dos riscos (alarmes exatos/reboot, recorrência com ocorrências perdidas, blocos de tempo, SQLCipher + biometria, widgets e segundo plano).
4. Substituir placeholders (URLs de Termos/Privacidade, e-mail de feedback, textos finais do tour/FAQ, logo/ícone definitivos) antes do lançamento.
