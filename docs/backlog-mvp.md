# Backlog do MVP — Histórias de usuário e critérios de aceite

> Data: 27/12/2026
> Base: `docs/requisitos.md` e `docs/arquitetura.md`
> Nota (27/12/2026): revisão das histórias, estimativas em story points e priorização em ondas em `docs/planejamento-mvp.md` (algumas histórias foram divididas/mescladas; a numeração original deste arquivo é a referência).
> Escopo: somente **MVP** (Android, celulares). Itens de v0.2 e futuro ficam fora deste backlog.
> Formato: `Como <papel>, quero <ação> para <benefício>` + critérios de aceite no formato Dado/Quando/Então (ou lista verificável).
> Legenda de prioridade: todas as histórias abaixo são **Essencial (MVP)**.

**Resumo:** 10 épicos · 60 histórias (US-01 a US-61; US-41 removida com a retirada da Timeline)

---

## Épico 1 — Onboarding, navegação e configurações iniciais

### US-01 — Onboarding completo e configuração inicial
**Como** novo usuário, **quero** um tour guiado e uma configuração inicial rápida **para** entender os módulos e começar com o app do meu jeito.
**Requisitos:** RF-112, RF-111, RF-70, RF-72
**Critérios de aceite:**
- No primeiro uso, a ordem é: **tour em slides ilustrados** (boas-vindas + um slide por módulo: Tarefas, Lembretes, Calendário, Hábitos, Foco e Widgets; com Próximo/Pular) → **aceite explícito de Termos/Política de Privacidade** (com links) → **configuração inicial** (tema e primeiro dia da semana; sem escolha de tela inicial) → **permissão de notificação**; a tela inicial fica **Hoje** por padrão.
- Ao final do tour, o usuário pode revisar/alterar **tema** (padrão **claro**) e **primeiro dia da semana** (padrão **domingo**).
- O onboarding é exibido uma única vez; concluído o tour, o app abre na tela inicial configurada (padrão **Hoje**).
- O tour pode ser pulado e não bloqueia o uso do app.
- No primeiro uso de cada módulo, exibir **dicas contextuais leves e dispensáveis**.

### US-02 — Navegação por menu lateral esquerdo + barra inferior configurável
**Como** usuário, **quero** navegar pelo menu esquerdo e por uma barra inferior com os módulos que mais uso **para** acessar listas, visões e módulos sem poluir a tela.
**Requisitos:** RF-110, RF-120
**Critérios de aceite:**
- O app **não** usa barra de abas fixa tradicional com todos os módulos nem menu lateral direito; a navegação principal usa **um menu lateral esquerdo** + **barra inferior de módulos configuráveis**.
- **Menu esquerdo** tem 3 seções **sem títulos (apenas divisores visuais)**: (1) listas do app — Caixa de entrada, Hoje, Amanhã, Semana (próximos 7 dias), Mês (lista de tarefas do mês corrente); (2) pastas e listas do usuário (pasta = agrupamento visual; listas podem ficar fora de pastas); (3) **Concluídas, Lixeira, Não farei**, Tags e Smart Lists. **Configurações não aparece no menu esquerdo.**
- **Barra inferior** contém **apenas ícones sem rótulo** (com descrição de acessibilidade), com **limite de 5 no total**. **Configurações é item obrigatório e fixo como o ícone mais à direita** (não pode ser removido); o usuário escolhe até **4 outros módulos** entre Calendário, Agenda em blocos de tempo, Matriz de Eisenhower, Hábitos, Foco, Contagem regressiva e Backup. Padrão inicial: Calendário, Hábitos, Foco e Configurações.
- Ao tentar adicionar um 6º ícone (ou mais de 4 módulos além de Configurações), bloquear e avisar o limite.
- A escolha dos outros ícones da barra é feita em **Configurações → Ícones da barra inferior**; **Configurações** aparece como “Fixo à direita” e não pode ser desmarcada. Os módulos fora da barra continuam acessíveis em **Configurações → Módulos**.
- **Configurações** fica somente na barra inferior, fixa à direita.
- O **ícone de menu no topo direito é removido**; o topo mantém apenas busca (e ações contextuais, como o menu de três pontos no detalhe da tarefa).
- A ordem dos itens dentro de cada seção do menu esquerdo é definida pelo usuário no modo **"Editar menu"**, com alças de arrastar.
- O menu esquerdo abre por **ícone no topo + deslizando a partir da borda esquerda**; o item da tela atual aparece destacado.
- O modo **"Editar menu"** (alças de arrastar) é acessado pelo botão **"Editar" no topo do menu esquerdo**.
- O botão **"+" no topo do menu esquerdo** abre: **Nova lista, Nova pasta, Nova tag, Nova Smart List**.

### US-03 — Tela inicial configurável
**Como** usuário, **quero** escolher a tela que abre ao iniciar o app **para** começar direto no que mais uso.
**Requisitos:** RF-111
**Critérios de aceite:**
- Em Configurações, a opção "Tela inicial" oferece: **Hoje** (padrão), **Última tela usada** e **lista/visão fixa**.
- Ao escolher uma lista/visão fixa, o app exige a seleção da lista/visão.
- Ao abrir o app, a tela configurada é exibida; com "Hoje", abre sempre no Hoje.

### US-04 — Permissão de notificações no onboarding e em contexto
**Como** usuário, **quero** entender por que o app precisa de notificações **para** conceder a permissão com segurança.
**Requisitos:** RF-44, RF-113
**Critérios de aceite:**
- Durante o onboarding, o app explica o benefício antes de solicitar a permissão de notificações (Android 13+).
- Se o usuário negar, o app continua funcional e, ao criar o primeiro lembrete, reexplica o motivo e oferece abrir as configurações do sistema.
- Se a permissão já estiver concedida, o app não pede novamente.
- O estado da permissão é verificado ao criar/ativar lembretes.

### US-05 — Alarmes exatos e otimização de bateria
**Como** usuário, **quero** ser guiado a habilitar alarmes exatos e isenção de bateria **para** que meus lembretes cheguem no horário.
**Requisitos:** RF-44
**Critérios de aceite:**
- Ao criar/ativar o primeiro lembrete, o app solicita a permissão de alarmes exatos (Android 12+), com explicação antes.
- O app oferece um guia passo a passo de otimização de bateria com instruções por fabricante.
- O app verifica periodicamente se as configurações necessárias seguem habilitadas e avisa quando algo estiver desativado.
- Se o usuário não conceder alarmes exatos, o lembrete ainda é salvo e o app informa que a entrega pode atrasar.

### US-06 — Aparência e temas
**Como** usuário, **quero** personalizar a aparência do app **para** deixá-lo confortável e com a minha cara.
**Requisitos:** RF-70
**Critérios de aceite:**
- É possível escolher tema claro, escuro ou seguir o sistema (padrão inicial: claro).
- Estão disponíveis 40+ temas, cor de destaque, fundos de lista, sons e opções de notificação.
- As preferências são aplicadas imediatamente e persistem entre sessões.

---

## Épico 2 — Tarefas

### US-07 — Criar tarefa com campo rápido expansível
**Como** usuário, **quero** criar uma tarefa em poucos toques **para** capturar ideias sem interromper o que estou fazendo.
**Requisitos:** RF-10, RF-115
**Critérios de aceite:**
- Em telas de tarefas, um FAB abre um **campo rápido** com foco no título e chips de **data** e **lista**.
- Toda criação tem **campo de lista**: o padrão é a **lista/coluna atual** (ou a **Caixa de entrada** quando não houver contexto de lista); se o usuário não escolher, a tarefa vai para a Caixa de entrada.
- Chips rápidos de data no campo: **Hoje, Amanhã, Escolher data**.
- No **campo rápido** a tarefa fica diretamente na lista escolhida.
- Ao confirmar, a tarefa é salva com os campos escolhidos e aparece nas visões correspondentes.
- O botão "mais" expande o campo para o formulário completo, mantendo o que já foi digitado.
- Título vazio não cria tarefa; o app indica o campo obrigatório.
- Após adicionar uma tarefa, o campo rápido **permanece aberto e vazio** para adicionar várias em sequência (com contador de adicionadas); fecha manualmente.

### US-08 — Editar tarefa e campos
**Como** usuário, **quero** editar todos os detalhes de uma tarefa **para** manter o planejamento completo.
**Requisitos:** RF-10, RF-11, RF-12, RF-19
**Critérios de aceite:**
- A tarefa possui: título (obrigatório, **até 200 caracteres**), notas em **Markdown** (**sem limite prático**, incluindo checklist com `- [ ]` / `- [x]`), lista, tags, prioridade (**nenhuma por padrão**, baixa, média, alta), prazo, início, duração ou hora de término, recorrência e lembretes. **Não há status intermediário** — a tarefa é aberta ou concluída/reaberta. **Não há subtarefas.**
- As datas podem ser: **data + hora**, **data sem hora** (dia inteiro) ou **sem data/hora**. Ao definir data/hora, o app sugere o chip **"lembrar no horário"**; em dia inteiro, sugere **09:00** (configurável).
- As notas renderizam Markdown (títulos, negrito, listas, links e checklist) após salvar.
- Ao abrir o detalhe da tarefa, é possível **alterar diretamente título e notas** e, ao tocar nos campos, **alterar data, hora, prioridade, tags, lembretes e recorrência** por seletores/folhas; as mudanças são salvas automaticamente e refletidas imediatamente em todas as visões.
- Tocar na **data** abre um **calendário mensal navegável** para selecionar o dia (com opção “Sem data”); tocar na **hora** abre um **relógio duplo em duas etapas**: primeiro as **horas** (mostrador 24h com anel externo/interno) e depois os **minutos**, **sem sugestões pré-definidas**; não definir (ou usar “Sem hora”) mantém a tarefa sem hora.
- Alterações são salvas automaticamente ao alterar/sair e refletidas imediatamente em todas as visões.
- A tela de detalhe usa **rolagem única com exatamente três seções** — **Importância e tags**; **Data, recorrência e lembretes**; **Notas e anexos** — e as **ações da tarefa ficam ao final de todas as seções**.
- A prioridade é exibida como opções **Nenhuma (padrão), Baixa, Média e Alta** no detalhe e usada nos filtros; **não aparece no item padrão da lista**.

### US-09 — Concluir e reabrir tarefa
**Como** usuário, **quero** concluir uma tarefa com um toque e poder desfazer **para** registrar progresso sem medo de errar.
**Requisitos:** RF-16, RF-116
**Critérios de aceite:**
- Na lista, um **checkbox à esquerda** conclui a tarefa; um Snackbar oferece **Desfazer**.
- **Deslizar a tarefa para a direita conclui (com o mesmo Snackbar de Desfazer do checkbox)**; **deslizar para a esquerda abre as ações**; o ícone de **três pontos** em cada tarefa também abre o menu de ações (toque longo = seleção em lote).
- Ao concluir, a tarefa registra a data de conclusão e **permanece na lista onde estava**; cada lista/visão pode mostrar ou ocultar concluídas (**padrão: ocultas**); a lista **"Tarefas concluídas"** é um filtro global de todas as concluídas de todas as listas.
- Ao reabrir, a tarefa volta ao estado aberta na mesma lista e o histórico de conclusão é atualizado; **lembretes futuros não voltam automaticamente** (precisam ser reconfigurados).
- Lembretes futuros da tarefa concluída deixam de disparar.
- A tarefa concluída permanece disponível **indefinidamente** (na lista, se "mostrar concluídas" estiver ativo, ou na lista global "Tarefas concluídas") até o usuário excluí-la (exclusão vai para a lixeira).
- Quando "mostrar concluídas" está ativo numa lista, as concluídas aparecem em uma **seção separada "Concluídas" no fim da lista**.

### US-10 — Adiar tarefa
**Como** usuário, **quero** adiar uma tarefa para outra data **para** reprogramá-la rapidamente.
**Requisitos:** RF-14
**Critérios de aceite:**
- As ações de adiar oferecem: Hoje, Amanhã, Próxima semana e escolher data.
- Adiar desloca **início e prazo juntos** pela mesma diferença quando ambos existirem (ou o único campo existente); mantém a duração do bloco e **reagenda os lembretes**.
- Em tarefa recorrente, adiar altera apenas a ocorrência atual, sem deslocar a série.
- Em uma notificação, "adiar" reprograma a tarefa; "soneca" altera apenas o lembrete (US-32).

### US-11 — Duplicar, excluir e marcar como "não farei"
**Como** usuário, **quero** duplicar, excluir ou marcar uma tarefa como "não farei" **para** organizar meu histórico e reaproveitar itens.
**Requisitos:** RF-10, RF-09, RF-95
**Critérios de aceite:**
- **Não existe ação de arquivar tarefa**; para tirar das ativas, usar **"não farei"** ou **excluir**.
- Marcar como **"não farei"** encerra a tarefa **sem contar como concluída**, move para "Tarefas não feitas" e registra no histórico como encerrada; em recorrente, gera a próxima ocorrência normalmente; **lembretes são cancelados e o bloco some da agenda**. Em "Tarefas não feitas" pode ser **reaberta** ou **excluída** (vai para "Tarefas excluídas").
- Duplicar cria uma cópia com os campos da tarefa **inclusive anexos** (exceto histórico de conclusão).
- A ação **"Salvar como template"** fica no menu de três pontos da tarefa e no detalhe.
- Excluir envia a tarefa **diretamente para "Tarefas excluídas"** (lixeira) **junto com seus anexos**, cancelando seus lembretes e **sem Snackbar de desfazer**; tarefas concluídas também podem ser excluídas de Concluídas. Restaurar traz tarefa e anexos de volta; se a **lista original não existe mais**, a tarefa restaurada vai para a **Caixa de entrada**.
- **Mover tarefa:** pelo menu **"Mover"** (três pontos; escolhe a lista) **ou arrastando a tarefa até a lista no menu lateral**; ao mudar para uma lista com várias seções, o app pede a **seção de destino**; caso contrário, a tarefa vai para a seção **"Sem seção"**; em listas com seções, a ação **"Mover para seção"** permite escolher a seção.
- Na lixeira, a tarefa pode ser restaurada ou excluída definitivamente; a lixeira é esvaziada manualmente pelo usuário, sem prazo automático.
- Listas e hábitos não passam pela lixeira (exclusão com confirmação).

### US-12 — Tarefas atrasadas
**Como** usuário, **quero** identificar facilmente tarefas atrasadas **para** não perder prazos.
**Requisitos:** RF-15
**Critérios de aceite:**
- Uma tarefa é considerada atrasada quando está aberta e tem **prazo vencido** (`prazo < agora`) ou, **sem prazo, tem o início já vencido** (`início < agora`).
- Tarefas atrasadas são destacadas visualmente e exibidas na lista **Hoje** (não em Amanhã/Semana); também acessíveis via busca/filtros.
- Ao concluir ou reagendar, a tarefa deixa de aparecer como atrasada.

### US-13 — Notas Markdown com checklist embutido
**Como** usuário, **quero** escrever notas em Markdown e incluir checklists dentro delas **para** registrar detalhes e passos sem criar subtarefas.
**Requisitos:** RF-19, RF-30
**Critérios de aceite:**
- As notas aceitam Markdown (títulos, negrito, listas, links) e **checklist dentro das próprias notas** usando `- [ ]` e `- [x]`.
- **Não existem subtarefas** nem campo de checklist separado; o checklist faz parte das notas.
- O indicador de conteúdo do item de tarefa considera notas e anexos.

### US-14 — Anexos e imagens
**Como** usuário, **quero** anexar imagens e arquivos às tarefas **para** ter contexto junto do que preciso fazer.
**Requisitos:** RF-17
**Critérios de aceite:**
- É possível anexar arquivos pela edição da tarefa; **tipos permitidos: imagens, PDFs e documentos comuns**; os anexos ficam armazenados localmente e protegidos pela criptografia do banco/arquivos.
- Arquivos de até **25 MB** são aceitos; acima disso ou de tipo não permitido, o app bloqueia com aviso claro.
- Imagens e PDFs têm **pré-visualização interna** + opção de abrir em app externo; imagens podem ser comprimidas/redimensionadas conforme configuração.
- É possível abrir/visualizar e remover anexos.
- **Não há limite total fixo** de armazenamento de anexos (limitado ao espaço do aparelho); as configurações mostram o espaço usado.

### US-15 — Edição em lote
**Como** usuário, **quero** selecionar várias tarefas e aplicar uma ação em massa **para** organizar listas grandes rapidamente.
**Requisitos:** RF-34
**Critérios de aceite:**
- É possível entrar em modo de seleção por **toque longo em uma tarefa** e/ou pelo **botão "Selecionar"** no menu da lista/visão, e marcar várias tarefas.
- Ações disponíveis em lote: concluir, mover para lista, alterar data, alterar prioridade, adicionar/remover tags e excluir.
- O app informa quantas tarefas foram afetadas e oferece desfazer quando aplicável.

---

## Épico 3 — Listas, organização, busca e ordenação

### US-16 — Listas/projetos
**Como** usuário, **quero** criar listas/projetos com nome, cor e ícone **para** separar contextos de tarefas.
**Requisitos:** RF-20
**Critérios de aceite:**
- Existe a lista padrão **Caixa de entrada**, com **nome fixo** — não pode ser renomeada nem excluída. A Caixa de entrada **não tem seções** e fica **sempre no modo Lista**; as **listas do usuário têm seções personalizáveis** (padrão: uma única seção **"Sem seção"**).
- O usuário cria listas com nome, cor, ícone e ordem personalizável; **cor e ícone são pedidos já na criação** da lista e podem ser **alterados depois em Configurações da lista → Aparência**.
- Em **Aparência**, há **várias opções de ícone**, um campo para usar um **emoji personalizado no lugar do ícone**, além de **cores predefinidas + seletor de cor personalizada** definida pelo usuário; ícone/emoji e cor refletem no menu e na lista.
- Tarefas podem ser movidas entre listas; ao mover para outra lista com várias seções, o app pede a **seção de destino**; caso contrário, a tarefa vai para a seção **"Sem seção"** da lista de destino.
- A lista vazia exibe estado vazio orientando a criar uma tarefa.

### US-17 — Excluir lista
**Como** usuário, **quero** excluir listas **para** manter o menu limpo sem perder tarefas por acidente.
**Requisitos:** RF-21
**Critérios de aceite:**
- **Não há arquivamento de listas** (nem tela de listas arquivadas).
- Ao excluir uma lista com tarefas, o app pergunta: **mover as tarefas para a Caixa de entrada** ou **excluir tudo** (com confirmação); listas não passam pela lixeira.
- Ao excluir uma lista vazia, basta uma confirmação.

### US-18 — Pastas de listas
**Como** usuário, **quero** agrupar listas em pastas **para** organizar projetos por área da vida.
**Requisitos:** RF-27
**Critérios de aceite:**
- É possível criar, renomear, reordenar e excluir pastas; **somente um nível de pasta (sem subpastas)**.
- Listas podem ser movidas para dentro/fora de pastas.
- No menu lateral, listas aparecem agrupadas por pasta, respeitando a ordem; pastas funcionam como grupos **colapsáveis** (expandir/recolher as listas no próprio menu).
- Excluir uma pasta não exclui as listas; elas voltam para a raiz (com confirmação).

### US-19 — Seções personalizáveis nas listas do usuário
**Como** usuário, **quero** criar seções dentro das minhas listas **para** organizar as tarefas por assunto, com a opção de vê-las como colunas no Kanban.
**Requisitos:** RF-20, RF-28
**Critérios de aceite:**
- A **Caixa de entrada** não possui seções; cada **lista do usuário** começa com uma única seção chamada **"Sem seção"**.
- Em **Configurações da lista → Seções**, o usuário pode **criar, renomear, reordenar e excluir** seções.
- A seção padrão **"Sem seção"** pode ser renomeada e reordenada, mas **não pode ser excluída**.
- Ao excluir uma seção com tarefas, com confirmação, o app pergunta se deve **mover as tarefas para "Sem seção" ou excluir as tarefas junto**.
- Na visualização **Lista**, as tarefas abertas são agrupadas por seção (cabeçalhos de seção) quando a lista tem mais de uma seção; com apenas a seção padrão, a lista aparece plana.
- Na visualização **Lista** com mais de uma seção, o usuário pode **arrastar uma tarefa de uma seção para outra** para movê-la para a seção de destino; seções vazias permanecem visíveis como áreas de destino.
- No campo rápido, listas do usuário com seções exibem **seletor de seção** (padrão "Sem seção").
- Na visualização **Kanban**, cada seção da lista vira uma coluna, na ordem configurada.
- Ao mover uma tarefa para outra lista com várias seções, o app pede a **seção de destino**; caso contrário, ela vai para a seção **"Sem seção"** da lista de destino; em listas com seções, a ação **"Mover para seção"** permite escolher a seção.

### US-20 — Tags globais
**Como** usuário, **quero** etiquetar tarefas com tags globais **para** cruzar contextos entre listas.
**Requisitos:** RF-22
**Critérios de aceite:**
- Tags têm nome e cor opcional e são compartilhadas entre todas as listas; é possível **criar uma tag na hora, digitando no campo de tags da tarefa**.
- Tocar em uma tag no menu abre a **tela de gerenciamento da tag** (nome, cor) com a lista de tarefas.
- É possível filtrar por uma ou várias tags; o filtro mostra tarefas que contenham as tags selecionadas.
- Excluir uma tag a remove das tarefas sem excluir as tarefas.

### US-21 — Busca textual
**Como** usuário, **quero** buscar tarefas por texto **para** encontrá-las rapidamente.
**Requisitos:** RF-23
**Critérios de aceite:**
- A busca é aberta pela **lupa no topo de todas as telas principais**, em **tela dedicada**, com **histórico das últimas 10 buscas recentes**; o botão **"Limpar" remove todo o histórico sem confirmação**.
- A busca inclui tarefas concluídas **somente se “mostrar concluídas” estiver ativo** e **não inclui tarefas na lixeira**.
- A busca cobre **somente tarefas** (não hábitos, listas ou anexos), encontrando por título, descrição/notas e tags.
- Nos resultados é possível **abrir, concluir e mover/adicionar à lista rapidamente**.
- Os resultados mostram a lista e se a tarefa está aberta ou concluída; tocar abre o detalhe.
- Busca vazia não mostra resultados; sem correspondência, exibe estado vazio.

### US-22 — Ordenação e filtros rápidos por visão
**Como** usuário, **quero** configurar a ordenação e os filtros de cada lista/visão **para** ver as tarefas na ordem que faz sentido para mim.
**Requisitos:** RF-24, RF-25, RF-26, RF-36
**Critérios de aceite:**
- Cada visão (lista, tag e visão global) tem sua própria configuração de ordenação.
- Modos disponíveis: **hora de início (padrão)**, prioridade, prazo, manual (arrastar) e criação.
- Na ordenação padrão, tarefas sem horário ficam ao final; empates são resolvidos pela **hora de início** como critério secundário.
- No modo manual, a ordem por arrastar é preservada ao reabrir a visão.
- Alterar a ordenação de uma visão não afeta as demais.
- Filtros rápidos disponíveis na visão: **prioridade, tags, datas (hoje, semana, atrasadas, sem data), recorrência e mostrar/ocultar concluídas**.
- O **menu de três pontos no topo à direita** abre **“Filtro e ordenação”** (Filtrar / Ordenar por); **Filtrar** abre um **bottom sheet** e filtros ativos aparecem como **chips abaixo do topo**.

### US-23 — Templates de tarefa
**Como** usuário, **quero** salvar modelos de tarefa **para** criar tarefas repetitivas sem redigitar tudo.
**Requisitos:** RF-29
**Critérios de aceite:**
- O template é criado por "Salvar como template" a partir de uma tarefa, usado na criação de nova tarefa pelo FAB/menu e gerenciado na Central de configurações, onde **nome e conteúdo podem ser editados** (além de excluir).
- O template guarda: título, notas (com checklist Markdown), tags, prioridade e lembretes relativos; lista e datas são escolhidas na criação, e os lembretes relativos são recalculados a partir do novo prazo/início.
- Existem apenas templates de **tarefa** criados pelo usuário (sem templates embutidos e sem templates de lista/projeto).
- Após criar a tarefa, alterações no template não afetam tarefas já criadas.

### US-24 — Smart Lists / filtros personalizados
**Como** usuário, **quero** criar listas dinâmicas por regras **para** ver automaticamente o que atende a critérios como prioridade, tag e prazo.
**Requisitos:** RF-35
**Critérios de aceite:**
- A Smart List é criada/editada pelo botão **"+" do menu → tela de regras** (nome + critérios em **sequência linear** combinados com **E, OU e NÃO** — AND/OR/NOT, **sem grupos/parênteses**), usando os critérios do MVP: **tags, prioridade, datas (prazo/início), lista/pasta, recorrência e texto no título** (sem critérios de notas/anexos).
- Os resultados são recalculados dinamicamente conforme as tarefas mudam.
- Tarefas não são adicionadas manualmente a uma Smart List; elas aparecem apenas pelas regras.
- A Smart List aparece na **3ª seção do menu lateral esquerdo**, junto a Tags e demais listas do app, e respeita a ordenação configurada para ela.

---

## Épico 4 — Recorrência

### US-25 — Configurar recorrência e término
**Como** usuário, **quero** configurar tarefas recorrentes flexíveis **para** automatizar rotinas.
**Requisitos:** RF-50, RF-51
**Critérios de aceite:**
- Tipos disponíveis: **diária**, **semanal**, **mensal**, **anual**, **personalizada**, **por data de conclusão** (ex.: 3 dias após concluir) e **em datas específicas** — nesta última, abre uma **visualização de calendário** para o usuário selecionar os dias.
- "Personalizada" permite marcar/desmarcar os **dias da semana** (ex.: seg, qua e sex) e mostra o resumo (ex.: “Seg, Qua, Sex”).
- "Por data de conclusão" permite informar quantidade + unidade (dias, semanas ou meses) e mostra o resumo (ex.: “3 dias após concluir”).
- "Em datas específicas" permite navegar entre meses e marcar/desmarcar vários dias no calendário antes de salvar.
- A configuração pode ser criada e editada no detalhe da tarefa, com pré-visualização das próximas ocorrências.
- Ocorrências futuras da série são **pré-visualizadas nas listas e no calendário** (apenas a ocorrência do dia entra em Hoje).

### US-26 — Concluir, editar e adiar recorrente
**Como** usuário, **quero** que a série recorrente se comporte de forma previsível **para** não perder o controle das rotinas.
**Requisitos:** RF-52, RF-53, RF-54
**Critérios de aceite:**
- Concluir uma ocorrência gera automaticamente a próxima ocorrência e mantém a concluída no histórico.
- Ao editar ou excluir uma tarefa de série, o app pergunta se a ação vale para **"esta ocorrência"** ou **"todas as ocorrências"**: ao **editar "esta ocorrência"**, a mudança vale para **esta e todas as futuras**; ao **excluir "esta ocorrência"**, remove **somente ela**; **"todas"** vale para todas as ocorrências **abertas** (passadas em aberto e futuras), **preservando passadas/concluídas**; excluir "todas" remove as abertas/futuras, preservando o histórico concluído.
- **Ocorrências futuras pré-visualizadas** podem ser editadas/excluídas antes de serem geradas, com a mesma regra ("esta e as futuras" ou "todas").
- Adiar uma ocorrência altera apenas aquela ocorrência, sem deslocar as demais.

### US-27 — Repetir pela data de conclusão
**Como** usuário, **quero** que algumas tarefas se repitam a partir do dia em que eu as concluir **para** acompanhar rotinas que dependem da conclusão (ex.: trocar filtro 3 meses após concluir).
**Requisitos:** RF-50
**Critérios de aceite:**
- É possível escolher o modo "repetir pela data de conclusão" com intervalo em dias, semanas ou meses.
- A **primeira ocorrência é normal** (data opcional; sem data **não atrasa**); a próxima ocorrência é calculada a partir da data/hora de conclusão + intervalo.
- Enquanto não concluída, não há nova ocorrência gerada.

### US-28 — Ocorrências perdidas e conclusão atrasada
**Como** usuário, **quero** que o app trate ocorrências perdidas de séries por calendário **para** não perder dias pendentes nem bagunçar a série.
**Requisitos:** RF-57, RF-58
**Critérios de aceite:**
- Quando uma série por calendário (ex.: diária) fica pendente por vários dias, as ocorrências vencidas são geradas como tarefas atrasadas até o dia atual, com **teto automático das 90 ocorrências mais recentes** (as mais antigas **não são geradas**).
- O detalhe da série exibe um **aviso discreto** sobre as ocorrências antigas não geradas (ex.: "45 ocorrências antigas não foram geradas"); **pular uma ocorrência = excluí-la** (vai para "Tarefas excluídas"; não existe lista de puladas).
- Ao concluir uma ocorrência atrasada de uma série por calendário, a próxima ocorrência é calculada pela **data original da série**, sem deslocar a série.

---

## Épico 5 — Lembretes e notificações

### US-29 — Múltiplos lembretes por tarefa
**Como** usuário, **quero** adicionar quantos lembretes quiser **para** ser avisado no momento certo.
**Requisitos:** RF-40
**Critérios de aceite:**
- É possível adicionar lembretes absolutos (data/hora) e relativos ao prazo/início (ex.: 1 dia antes, 1h antes, no horário).
- Não há limite de quantidade de lembretes por tarefa: o usuário pode criar **vários lembretes** na mesma tarefa e removê-los individualmente.
- Ao adicionar lembrete em tarefa com data/hora, há atalhos rápidos **No horário, 10 min antes, 1h antes, 1 dia antes** e um formulário com **quantidade** (ex.: 2) e **unidade** (**minutos, horas, dias**) para criar lembretes personalizados.
- Remover/alterar prazo ou lembretes reagenda os disparos corretamente.

### US-30 — Notificação com ações
**Como** usuário, **quero** agir direto na notificação **para** não precisar abrir o app.
**Requisitos:** RF-41
**Critérios de aceite:**
- A notificação de lembrete aparece no horário e mostra **somente o título + ações**: **Concluir**, **Adiar**, **Soneca** e **Abrir tarefa** (respeitando a opção de ocultar conteúdo na tela de bloqueio).
- A ação **"Adiar"** abre uma escolha rápida na própria notificação: **Hoje, Amanhã, Próxima semana, Escolher data**.
- Concluir marca a tarefa como concluída (e gera a próxima ocorrência, se recorrente).
- Adiar reprograma a tarefa; Soneca altera apenas o lembrete; Abrir leva ao detalhe da tarefa.
- Após qualquer ação, a notificação é atualizada/removida de acordo.

### US-31 — Soneca flexível
**Como** usuário, **quero** escolher qualquer data/hora para ser lembrado de novo **para** adiar só o aviso sem mexer na tarefa.
**Requisitos:** RF-42
**Critérios de aceite:**
- Os atalhos de soneca são **configuráveis nas preferências**, e sempre há a opção de escolher **qualquer data/hora**.
- A soneca altera **apenas o lembrete**; prazo e início da tarefa permanecem iguais.
- Alterar prazo/início ou concluir a tarefa reagenda/cancela os lembretes pendentes.

### US-32 — Constant Reminder
**Como** usuário, **quero** que o app insista em uma tarefa até eu concluí-la **para** não esquecer algo importante.
**Requisitos:** RF-46, RF-89
**Critérios de aceite:**
- Ao ativar o Constant Reminder, o app repete a notificação nos intervalos de **1, 5, 10, 15, 30 ou 60 min** (padrão **5 min**).
- A repetição para quando a tarefa é concluída ou quando o usuário desativa o Constant Reminder.
- Enquanto ativo, há notificação persistente indicando que o Constant Reminder está ativo, com as ações **Concluir, Adiar e Desativar lembrete**.
- O comportamento sobrevive a reboot do aparelho.

### US-33 — Notificação de término e lembrete diário
**Como** usuário, **quero** ser avisado quando um bloco termina e receber um resumo do dia **para** me manter no ritmo e começar bem o dia.
**Requisitos:** RF-47, RF-48, RF-89
**Critérios de aceite:**
- Ao definir um bloco de tempo com término, o app notifica no horário de término com as ações **Concluir** e **Dispensar**.
- O lembrete diário panorâmico dispara no horário configurável com o resumo das tarefas do dia; **se não houver tarefas nem hábitos pendentes, não notificar**.
- É possível ativar/desativar cada um separadamente nas configurações.

### US-34 — Confiabilidade de lembretes
**Como** usuário, **quero** que meus lembretes sejam confiáveis **para** poder depender do app.
**Requisitos:** RF-43, RF-44
**Critérios de aceite:**
- Após reiniciar o aparelho ou atualizar o app, os lembretes pendentes são reagendados.
- Mudanças de fuso horário e horário de verão não disparam lembretes na hora errada (ver US-61).
- O app orienta claramente sobre permissões e otimização de bateria quando necessário (US-04, US-05).

### US-35 — Notificações em andamento (equivalente Android)
**Como** usuário, **quero** acompanhar atividades em andamento **para** ver progresso sem abrir o app.
**Requisitos:** RF-89, RF-66
**Critérios de aceite:**
- Pomodoro/cronômetro em execução e Constant Reminder ativo exibem **notificação persistente com progresso**.
- As notificações são atualizadas em tempo real e removidas ao encerrar a atividade.
- Toque na notificação abre a tela correspondente no app.

---

## Épico 6 — Visualizações e planejamento

### US-36 — Visões fixas e visualização em lista
**Como** usuário, **quero** acessar visões prontas e uma lista organizada **para** ver o que importa em cada momento.
**Requisitos:** RF-60, RF-61
**Critérios de aceite:**
- Visões fixas do app: **Caixa de entrada**, **Hoje** (inclui atrasadas), **Amanhã**, **Semana (próximos 7 dias)**, **Mês (lista de tarefas do mês corrente)**, **Concluídas**, **Lixeira**, **Não farei**, **Tags** e **Smart Lists**; "Todas" fica acessível via busca/filtros. Concluídas, Não farei e Lixeira têm ordenação padrão **manual por arrastar**.
- **Amanhã** e **Semana** mostram apenas o período (não incluem atrasadas).
- A visualização em lista agrupa as tarefas abertas por seção nas listas do usuário (quando há mais de uma seção) e respeita a ordenação e os filtros da visão; a Caixa de entrada é plana; o **topo é minimalista**: nome à esquerda e, à direita, **lupa (busca)**, **configurações da lista** (ao lado da lupa) e **três pontos** que abrem **Filtro e ordenação** (Filtrar / Ordenar por), **sem contagem de tarefas abertas nem textos explicativos de modo/instruções**; contagem de abertas, modo atual e seções ficam em **Configurações da lista**. Filtros ativos aparecem como chips abaixo do topo.
- Em **Hoje**, **Amanhã**, **Semana** e **Mês**, o topo à direita exibe **lupa + três pontos** (Filtro e ordenação).
- Corpo padrão do item em **duas linhas**: na mesma linha, **checkbox + título + data e hora**; na linha abaixo (quando houver), **tag(s) + indicativo(s) de conteúdo** (ícones de notas e anexos). **Prioridade não aparece no item padrão** (fica no detalhe e nos filtros). Na tela Hoje, tarefas de hoje **não exibem o rótulo "Hoje"** (contexto implícito), mantendo a hora quando houver e datas diferentes como "Ontem" em Atrasadas.
- Quando "mostrar concluídas" está ativo, as concluídas ficam em uma **seção separada "Concluídas" no fim da lista**.
- Hoje exibe as tarefas do dia (prazo/início para hoje) e as atrasadas; hábitos aparecem em seção separada, agrupados por período do dia (US-48).
- O cabeçalho da tela Hoje exibe **somente o título "Hoje" + ícones** (sem data/resumo no topo).
- Tarefa com **início e prazo** aparece **somente no dia do início** (e fica atrasada **apenas após o prazo**); sem início, aparece no dia do prazo; tarefas **sem data/hora não aparecem em Hoje** e ficam na sua lista (ou Caixa de entrada).
- Na tela Hoje, as seções aparecem na ordem: **Atrasadas → Tarefas de hoje → Hábitos**.

### US-37 — Kanban por seções da lista
**Como** usuário, **quero** exibir uma lista em Kanban com suas seções como colunas **para** organizar diferentes categorias de tarefas lado a lado.
**Requisitos:** RF-62
**Critérios de aceite:**
- Kanban é um dos **modos exclusivos de visualização da lista**, definido em **Configurações da lista → Visualização = Kanban** (não há seletor de visão no topo).
- As colunas do Kanban são as **seções da própria lista**, na ordem definida em **Configurações da lista → Seções**; criar, renomear, reordenar ou excluir uma seção reflete diretamente nas colunas.
- Trocar o modo para Lista — e depois voltar para Kanban — preserva tarefas e seções.
- Nova tarefa em uma coluna pelo botão **"+" no topo de cada coluna** (a seção daquela coluna já vem selecionada no campo rápido).
- Cada coluna exibe as tarefas da sua seção, respeitando a ordenação da lista.
- Arrastar um cartão entre colunas **move a tarefa para a seção de destino**.
- Excluir uma seção com tarefas, com confirmação, pergunta se deve **mover as tarefas para "Sem seção" ou excluir as tarefas junto**; a seção padrão "Sem seção" pode ser renomeada/reordenada, mas não excluída.
- A configuração das seções/colunas (nomes e ordem) é salva por lista e persiste ao reabrir.
- Cada cartão exibe as **mesmas informações que uma tarefa na lista**.
- Tarefas concluídas ficam **ocultas por padrão** nas colunas; a lista/quadro pode ativar "mostrar concluídas".
- Não existem modos de agrupamento automático por status/prioridade; o Kanban tem somente colunas personalizadas (seções da lista).

### US-38 — Agenda em blocos de tempo
**Como** usuário, **quero** posicionar tarefas em blocos de tempo **para** planejar meu dia e semana.
**Requisitos:** RF-63
**Critérios de aceite:**
- A agenda é um **módulo global** acessado pela **barra inferior** (se o ícone Agenda estiver fixado) ou por **Configurações → Módulos** (não é um modo de lista) e oferece visão de **dia** e **semana**, abrindo na **visão Dia por padrão**, com faixa **00h–24h rolável** posicionada na hora atual.
- O usuário define um bloco por **início + duração** ou **início + hora de término**.
- Tocar/arrastar em um **horário vazio** abre a criação de tarefa com **início e duração preenchidos**.
- Arrastar um bloco altera o horário de início; redimensionar adiciona/remove blocos de **15 min**.
- Tarefas sem horário ficam na faixa "Sem horário" (US-39).
- A visualização respeita as tarefas recorrentes e ocorrências do dia.

### US-39 — Arrastar tarefa sem horário e conflitos
**Como** usuário, **quero** agendar tarefas sem horário arrastando-as para a agenda e ser avisado de conflitos **para** decidir o que fazer.
**Requisitos:** RF-65
**Critérios de aceite:**
- Ao arrastar uma tarefa sem horário para a agenda, o app pede início e duração/término, **sugerindo 30 min**.
- Após confirmar, o bloco é criado no horário escolhido e a tarefa sai da faixa "Sem horário" do dia.
- Blocos sobrepostos são **permitidos** e sinalizados com **aviso visual** (lado a lado/destacados).
- Cancelar o diálogo não altera a tarefa.

### US-40 — Calendário completo
**Como** usuário, **quero** visualizar tarefas no calendário em várias escalas **para** planejar diferentes horizontes de tempo.
**Requisitos:** RF-64
**Critérios de aceite:**
- O calendário é um **módulo global** acessado pela **barra inferior** (se fixado) ou por **Configurações → Módulos**, abre no **modo mensal por padrão** e permite alternar para anual, semanal, diário, agenda, multi-dia e multi-semana.
- O calendário é uma forma de visualizar as **tarefas das listas que têm data** (incluindo ocorrências futuras de recorrentes) e os **hábitos** (que podem ser ocultados nas configurações); contagens regressivas ficam em tela própria; tarefa com início e prazo aparece **no dia do início** (como nas listas).
- Dias com tarefas exibem marcadores; tocar em um dia abre a **lista do dia (tarefas + hábitos)** com botão para **adicionar tarefa já com a data preenchida**.
- A exibição do calendário mensal é **configurável** (títulos compactos + "mais" ou somente marcadores) e o usuário pode **escolher quais listas aparecem no calendário**.
- As cores de tarefas e hábitos no calendário e na agenda seguem a **cor da lista** do item (hábitos com cor própria).

### US-42 — Matriz de Eisenhower automática
**Como** usuário, **quero** priorizar tarefas em uma matriz de Eisenhower gerada automaticamente **para** decidir o que é urgente e importante.
**Requisitos:** RF-76
**Critérios de aceite:**
- A matriz é acessada pela **barra inferior** (se fixada) ou por **Configurações → Módulos**, exibe **somente tarefas abertas**, e mostra os quatro quadrantes derivados automaticamente: **Importante** = prioridade alta; **Urgente** = atrasada ou com prazo em até 48h; sem prazo = não urgente; demais combinações vão para os respectivos quadrantes.
- Alterar prioridade ou prazo move a tarefa para o quadrante correspondente.
- Tocar em uma tarefa abre o detalhe; é possível concluir a tarefa a partir da matriz.

### US-43 — Contagem regressiva
**Como** usuário, **quero** criar contagens regressivas para datas importantes **para** acompanhar marcos e eventos.
**Requisitos:** RF-77
**Critérios de aceite:**
- É possível criar contagens com título e data/hora alvo.
- A contagem exibe o tempo restante atualizado e destaca quando o evento chega; **após a data alvo, continua mostrando "aconteceu há X dias" até o usuário excluir** (não é excluída automaticamente).
- A contagem regressiva **não gera notificações** (apenas exibe a contagem).
- Contagens podem ser editadas e excluídas.

### US-44 — Modo de visualização único por lista (configurável)
**Como** usuário, **quero** escolher o modo de visualização de cada lista nas Configurações da lista — Lista ou Kanban — **para** que ela abra diretamente nesse formato, podendo alterá-lo quando eu quiser.
**Requisitos:** RF-114
**Critérios de aceite:**
- Listas do usuário têm **exatamente um** modo de visualização ativo: **Lista ou Kanban**, definido em **Configurações da lista → Visualização** e alterável a qualquer momento; a **Caixa de entrada fica sempre em Lista** e não exibe seletor de Visualização.
- **Não existe seletor de visão no topo** nem troca rápida entre modos dentro da lista; a lista abre diretamente no modo configurado.
- Ao alterar o modo, as tarefas são preservadas e as seções/colunas ficam salvas para quando o modo Kanban for reativado; filtros e ordenação não são perdidos.
- **Configurações da lista** exibem: nome + abertas, Aparência, Visualização (Lista/Kanban) e, para listas do usuário, **Seções** (renomear, reordenar, excluir seções não padrão, Nova seção); a Caixa de entrada não exibe Seções.
- **Calendário** e **Agenda em blocos de tempo** não são modos de lista: são módulos globais acessados pela **barra inferior** (se fixados) ou por **Configurações → Módulos**.

---

## Épico 7 — Hábitos

### US-45 — Criar hábitos e metas
**Como** usuário, **quero** acompanhar hábitos separados das tarefas **para** construir rotinas.
**Requisitos:** RF-80
**Critérios de aceite:**
- Hábitos são uma entidade separada de tarefas, com registro diário próprio.
- É possível criar hábitos com nome, ícone, cor e um dos tipos: **feito/não feito**, **repetições** (ex.: 30 flexões, com **unidade em texto livre** — flexões, páginas, copos etc.) ou **tempo** (ex.: 30 min de leitura).
- A meta pode ser **diária**, **semanal** ou **personalizada** (**X vezes por período**, ex.: 3x/semana ou 10x/mês, **ou a cada N dias**, cujo prazo conta **a partir da última conclusão**; se **nunca foi concluído, não tem prazo** até a primeira conclusão); opcionalmente o hábito pode ter **dias ativos** (ex.: seg/qua/sex) — **dias ativos definem quando aparece no Hoje**; em dias fora, o hábito pode ser configurado, por hábito, para **aparecer ou não no Hoje** (se não aparecer, não conta como não feito) — e um **período do dia** (Manhã, Tarde ou Noite). Hábitos com **meta semanal/personalizada** aparecem nos dias ativos configurados (ou todos os dias, se não houver dias ativos), mesmo após atingir a meta; a meta semanal vale por cima dos dias ativos.
- **Alterar a meta de um hábito vale de hoje em diante**; o histórico anterior mantém a meta antiga (dias passados não são recalculados).
- Existe uma biblioteca com uma **lista simples de exemplos** de hábitos para começar rapidamente (sem categorias).
- A **semana dos hábitos** (metas semanais/personalizadas) segue o **primeiro dia da semana configurado** (domingo por padrão).
- Hábitos podem ser **arquivados** (mantêm histórico, saem do Hoje e dos lembretes, podem ser reativados em **Hábitos → Arquivados**; ao reativar, **os lembretes configurados voltam automaticamente**) ou **excluídos** com confirmação, sem lixeira, sem afetar tarefas.
- A ordem dos hábitos é **manual por arrastar** dentro de cada período do dia.

### US-46 — Registrar hábitos e progresso
**Como** usuário, **quero** registrar meus hábitos e o progresso em qualquer data **para** manter o histórico correto.
**Requisitos:** RF-81, RF-93
**Critérios de aceite:**
- É possível marcar/desmarcar o hábito hoje e em **qualquer data passada**; **dia passado sem registro conta como não feito** no resumo (podendo ser corrigido depois).
- Hábitos feito/não feito: registrar apenas feito ou não feito.
- Hábitos por repetições/tempo: o valor é informado em **campo numérico com botões +/−** (digitação direta permitida), registrando **progresso parcial** (ex.: 20/30 flexões; 15/30 min); o hábito **só conta como feito quando o valor registrado é igual ou maior que a meta** — valor menor fica registrado como parcial (não feito); **reduzir depois o valor abaixo da meta volta o hábito a "não feito" automaticamente**.
- Hábitos por tempo aceitam lançamento manual de minutos ou **timer sempre livre (cronômetro) vinculado ao hábito**.
- **Não há streak/sequência**; o registro é o histórico de dias feitos/não feitos.

### US-47 — Histórico e resumo de hábitos
**Como** usuário, **quero** ver o histórico dos meus hábitos e um resumo simples **para** acompanhar o que foi feito sem pressão de sequência.
**Requisitos:** RF-81, RF-119
**Critérios de aceite:**
- Cada hábito tem uma tela de detalhe com **histórico de dias feitos** (calendário/lista) e **resumo com dias feitos no mês e no ano** (com **mapa de calor anual por semana** como complemento visual, a confirmar no design).
- A tela Hábitos traz um **resumo no topo** e **cartões por período** (Manhã/Tarde/Noite) com progresso do dia; tocar em um cartão abre o detalhe com histórico/heatmap.
- A tela Hábitos traz uma **visão geral** com o resumo dos hábitos.
- **Não há streak nem gráficos avançados**; os registros refletem dados atuais e retroativos.

### US-48 — Hábitos no Hoje e no calendário
**Como** usuário, **quero** ver e marcar meus hábitos no Hoje e no calendário **para** integrá-los à rotina do dia.
**Requisitos:** RF-82, RF-118
**Critérios de aceite:**
- No Hoje, os hábitos aparecem em **seção separada abaixo das tarefas**, com check rápido, **agrupados por período do dia** (Manhã, Tarde, Noite) quando definido.
- Em dias fora dos **dias ativos** do hábito, ele só aparece no Hoje se configurado no próprio hábito; se não aparecer, não conta como não feito.
- Hábitos com **meta semanal/personalizada** aparecem **todos os dias da semana, mesmo após atingir a meta**.
- Marcar no Hoje atualiza o registro do dia e o histórico/resumo.
- Hábitos aparecem no calendário nos dias correspondentes; as configurações permitem **ocultar hábitos do calendário**.

### US-49 — Lembretes de hábitos
**Como** usuário, **quero** receber lembretes dos meus hábitos **para** não esquecer de praticá-los.
**Requisitos:** RF-83
**Critérios de aceite:**
- É possível configurar **um ou mais horários** de lembrete por hábito.
- A notificação traz ação para **marcar o hábito como feito** diretamente; em hábitos por repetições/tempo, a ação **preenche a meta automaticamente e marca feito** (o usuário pode editar o valor depois).
- Se o hábito **já foi marcado como feito no dia**, os lembretes restantes daquele dia para aquele hábito são **cancelados**.
- Ao marcar pela notificação, o registro do dia é atualizado e a notificação é removida.
- Os lembretes seguem as regras de confiabilidade (US-34).

---

## Épico 8 — Foco, produtividade e histórico

### US-50 — Pomodoro
**Como** usuário, **quero** usar um timer Pomodoro com intervalos customizáveis **para** focar em uma tarefa.
**Requisitos:** RF-90
**Critérios de aceite:**
- Durações padrão: **25 min foco / 5 min pausa curta / 15 min pausa longa a cada 4 ciclos**, todas customizáveis.
- Só conta como pomodoro concluído o **ciclo de foco encerrado sem interrupção**; pausas não contam.
- A sessão pode ser vinculada a uma tarefa, a um hábito por tempo ou ser livre (ação **"Iniciar foco"** no menu do item + tela de Foco); o tempo é acumulado na tarefa/hábito. **Concluir a tarefa durante a sessão não encerra o timer** (continua até o fim).
- É possível definir uma estimativa de pomodoros por tarefa e acompanhar o progresso.
- Notificações avisam o fim de cada fase; ao terminar o foco, a notificação traz a ação **"Iniciar pausa"** e o app **aguarda o usuário iniciar a pausa manualmente** (sem início automático), com botão também na tela Foco e opção de pular a pausa.
- A contagem de ciclos para a pausa longa é **configurável**: ciclo clássico (4 focos → pausa longa → contador zera) ou contagem diária (4 em 4 focos no dia).
- A tela de Foco tem a opção **"manter tela ligada"** (desligada por padrão).
- A tela Foco destaca **timer grande + seletor Pomodoro/Cronômetro + item vinculado (tarefa/hábito)**, e lista as **sessões realizadas em uma seção abaixo do timer** (data/hora, duração e vínculo); sessões **interrompidas antes do fim aparecem marcadas como interrompidas, com o tempo decorrido**.

### US-51 — Pomodoro em segundo plano e mini-player
**Como** usuário, **quero** que o Pomodoro continue rodando fora do app e acompanhar o tempo em qualquer tela **para** não precisar manter o app aberto.
**Requisitos:** RF-90, RF-89, RF-117
**Critérios de aceite:**
- Com o app em segundo plano ou fechado, o timer continua correndo e mantém **notificação persistente** com progresso e ações pausar/encerrar.
- Dentro do app, um **mini-player persistente** aparece em todas as telas, com tempo restante e pausar/encerrar; tocar abre a tela de foco.
- Ao encerrar a sessão, a notificação e o mini-player somem.

### US-52 — Cronômetro
**Como** usuário, **quero** registrar tempo em uma tarefa com um cronômetro **para** medir quanto tempo dediquei a ela.
**Requisitos:** RF-91
**Critérios de aceite:**
- O cronômetro conta de forma crescente e pode ser vinculado a uma tarefa, a um hábito por tempo ou ser livre (ação **"Iniciar foco"** no menu do item + tela de Foco); para hábitos por tempo, o cronômetro é sempre livre.
- Continua rodando em segundo plano com notificação persistente e mini-player, como o Pomodoro.
- Ao encerrar, o tempo é somado ao tempo registrado da tarefa ou ao progresso do hábito.

### US-53 — Histórico de atividades — REMOVIDA DO MVP
> Removida do escopo do MVP em 29/12/2026. O histórico geral de atividades não será implementado agora; no MVP, apenas a tela **Foco** lista as **sessões de foco** (Pomodoro/cronômetro) realizadas (RF-92). O histórico de hábitos e as listas Concluídas/Excluídas/Não feitas continuam existindo normalmente.

---

## Épico 9 — Widgets e captura rápida

### US-54 — Widgets configuráveis
**Como** usuário, **quero** widgets na tela inicial para ver o que importa e agir sem abrir o app.
**Requisitos:** RF-66
**Critérios de aceite:**
- Widgets disponíveis: **tarefas de hoje**, **próximo lembrete/tarefa**, **tarefas de um projeto específico**, **adicionar tarefa rapidamente**, **calendário**, **hábito** e **foco**; cada widget é **configurado no configurador do Android ao ser adicionado à tela inicial**.
- No widget de projeto, a lista é escolhida **na configuração do próprio widget**, permitindo vários widgets de projetos diferentes.
- Widget de hábito: configurável para mostrar **todos os hábitos ativos do dia ou hábitos selecionados** (por widget); sem hábitos ativos no dia, mostra **"Nenhum hábito para hoje" + atalho para a tela Hábitos**.
- Widget de foco **ocioso**: botões para iniciar **Pomodoro** ou **cronômetro livre**.
- Widget de próximo **vazio**: mostra **"Nada agendado" + atalho para adicionar tarefa**.
- Widgets são interativos e funcionam na tela de bloqueio quando suportado. Ações disponíveis: **concluir tarefa**, **adicionar tarefa rapidamente**, **marcar/desmarcar hábito**, **iniciar/pausar timer de foco** e **abrir a tarefa/tela relacionada**.
- **Widget de calendário**: mês compacto com dias marcados; tocar em um dia abre o app (sem navegação entre dias no widget).
- **Widget "Hoje"**: mostra **tarefas de hoje + hábitos pendentes**.
- Os dados do widget são atualizados após alterações no app.

### US-55 — Captura rápida
**Como** usuário, **quero** capturar tarefas por compartilhamento, Quick Ball e atalhos **para** registrar algo sem abrir o app manualmente.
**Requisitos:** RF-18
**Critérios de aceite:**
- Texto compartilhado de outros apps abre a criação rápida com o texto preenchido no título.
- **Quick Ball não faz parte do MVP** (captura apenas por compartilhamento, atalhos e widgets).
- Atalhos do sistema permitem criar tarefa/tarefa rápida; atalhos de teclado funcionam quando aplicável.
- Após salvar, o usuário recebe confirmação.

---

## Épico 10 — Dados, backup, segurança e privacidade

### US-56 — Uso 100% offline e sem conta
**Como** usuário, **quero** usar o app sem cadastro e sem internet **para** ter privacidade e disponibilidade.
**Requisitos:** RF-01, RNF-01
**Critérios de aceite:**
- O app é utilizável por completo sem login e sem conexão de rede.
- Nenhuma funcionalidade essencial fica bloqueada offline.
- Não há coleta obrigatória de dados de conta.

### US-57 — Backup automático local diário
**Como** usuário, **quero** que o app faça backup automático dos meus dados **para** recuperá-los em caso de falha.
**Requisitos:** RF-07
**Critérios de aceite:**
- O app gera backup local automático **diário** (ao final do dia ou com o app ocioso) = **cópia do banco SQLite criptografado + anexos**, no armazenamento interno privado do app.
- O backup automático pode ser **ativado/desativado** nas configurações; as últimas **N cópias configuráveis (1 a 10, padrão 7)** são mantidas no armazenamento interno; opcionalmente, uma cópia pode ser gravada em pasta pública escolhida pelo usuário, mantendo **apenas a última cópia**.
- Existe restauração/recuperação a partir de uma cópia local em caso de falha/corrupção.
- O backup local não exige conta ou internet.
- Se o backup automático **falhar** (ex.: sem espaço), a tela de Backup mostra **status de erro** e o app envia uma **notificação discreta**.
- A tela de Backup exibe **data/hora do último backup + botão "Fazer backup agora"**.

### US-58 — Exportar e importar backup manual
**Como** usuário, **quero** exportar e importar meus dados manualmente **para** trocar de aparelho ou guardar uma cópia externa.
**Requisitos:** RF-05
**Critérios de aceite:**
- A exportação manual gera um **ZIP com JSON + anexos** (ou somente JSON), com **senha opcional**, incluindo **tudo** (tarefas, listas, hábitos, configurações, sessões de foco e anexos), salvo pelo **seletor de compartilhar/salvar do Android**; também é possível exportar **somente tarefas abertas com data** como eventos em **ICS** (somente exportação; tarefas recorrentes saem como **série completa em RRULE**; importação de ICS fica fora do escopo).
- Antes de importar (substituir ou mesclar), o app **pergunta se o usuário quer criar um backup de segurança dos dados atuais**.
- A importação de backup (ZIP/JSON) **valida o arquivo antes de aplicar** e **pergunta se substitui tudo ou mescla** os dados; **substituir tudo substitui também a lixeira atual** pela do backup; ao **mesclar**, itens com o **mesmo ID são atualizados pelos dados do backup**; arquivo inválido mostra **erro claro sem alterar nada**; versões suportadas são importadas com **conversão**; em caso de erro, o app informa sem corromper os dados atuais.
- Após importar, exibir **tela de resumo com contagem do que entrou/foi atualizado + botão Concluir**.
- A exportação funciona offline.
- A opção **"Apagar todos os dados"** (Configurações) remove dados locais e backups internos com **confirmação forte**, sugere exportar backup antes, **pergunta se apaga também a cópia pública** e, após apagar, o app **volta ao onboarding como no primeiro uso** (termos, configurações e dados zerados).

### US-59 — Bloqueio do app e criptografia local
**Como** usuário, **quero** proteger o acesso ao app com biometria/PIN e criptografia **para** resguardar minha privacidade.
**Requisitos:** RF-75, RNF-05
**Critérios de aceite:**
- É possível ativar/desativar o bloqueio por biometria/PIN nas configurações.
- Quando ativado, o app exige desbloqueio **ao abrir** e **ao voltar do segundo plano** com tempo configurável: **Imediato, 1 min, 5 min ou 15 min (padrão 1 min)**.
- Banco local, anexos e backups são criptografados.
- Com o bloqueio ativo, é possível configurar para **esconder o conteúdo na pré-visualização de apps recentes**; o **padrão é mostrar**.
- Se a biometria falhar, o PIN/recurso alternativo do dispositivo é oferecido.

### US-60 — Privacidade: analytics e crash opt-in
**Como** usuário, **quero** decidir se compartilho dados de uso e falhas **para** ter controle sobre minha privacidade.
**Requisitos:** RNF-06, RNF-11
**Critérios de aceite:**
- A coleta de uso/crash é **desativada por padrão** (opt-in explícito).
- Com a coleta desligada, o app funciona normalmente e não envia eventos.
- É possível ativar/desativar a qualquer momento nas configurações.
- Existem opções para exportar e excluir os dados do usuário.

### US-61 — Data, virada do dia e fuso horário
**Como** usuário, **quero** que datas e horários se comportem corretamente **para** não ter surpresas ao dormir tarde ou viajar.
**Requisitos:** RF-43, RF-72, RNF-09
**Critérios de aceite:**
- O dia vira às **00:00 no fuso local** (Hoje, hábitos, atrasadas).
- Ao mudar o fuso do aparelho, tarefas com horário mantêm o **horário local (parede)** no novo fuso.
- Recorrência e lembretes são calculados no fuso local e sobrevivem a mudanças de fuso/DST.
- O primeiro dia da semana segue a configuração (padrão domingo).

---

## Definição de pronto (DoD) geral

Para toda história do MVP:
- Critérios de aceite atendidos e demonstráveis.
- Testes unitários para regras de negócio envolvidas (recorrência, ordenação, hábitos, agendamento).
- Funciona offline e com dados persistentes após fechar/reabrir o app.
- Textos em pt-BR, acessibilidade básica (TalkBack, contraste, alvo de toque, escala de fonte).
- Estados vazios exibem **mensagem genérica única e neutra** (ex.: “Nada por aqui”).
- Sem crashes conhecidos nos fluxos críticos; desempenho aceitável em aparelho médio.
- Dados sensíveis protegidos conforme RNF-05 (criptografia/biometria).

## Fora deste backlog (v0.2 e futuro)

- **v0.2:** login opcional + sync/backup na nuvem, integração com calendário do aparelho, quiet hours.
- **Fora do MVP (avaliar no futuro):** Quick Ball.
- **Futuro:** voz/AI, AI Assistant, importação de concorrentes, MCP/URL Scheme, Apple Watch, lembrete por localização/e-mail, fuso para viagens, conquistas, painel geral de estatísticas, listas compartilhadas, atribuir/comentários, notas adesivas desktop, apps iOS/desktop/web.
