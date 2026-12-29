# Teko — Telas, navegação e fluxos (MVP)

> Status: **wireframes de baixa fidelidade validados em 29/12/2026** (ajustes aplicados; alta fidelidade vem depois)
> Base: `docs/requisitos.md` v1.0 · Identidade e textos: `docs/design/identidade-e-conteudo.md`

### Ajustes de validação aplicados (29/12/2026)

- **Topo do menu esquerdo:** ícones — lápis = Editar e **+** = criar — com rótulos de acessibilidade.
- **Criação de hábito e contagem regressiva:** **FAB próprio** em cada uma dessas telas (o FAB de tarefa continua só em telas de tarefa).
- **Kanban no celular:** **1 coluna visível (~85% da largura)** com rolagem horizontal e “espiada” da próxima.
- **Sobreposição na agenda:** blocos **lado a lado dividindo a largura**, com destaque sutil.
- **Heatmap de hábito:** grade estilo GitHub — **semanas nas colunas, dias nas linhas**, rolagem horizontal.
- **Item de tarefa na lista:** **duas linhas** — linha 1: **checkbox + título + data e hora**; linha 2 (quando houver): **tag(s) + indicativo(s) de conteúdo** (notas e anexos). **Prioridade não aparece no item padrão** (fica no detalhe/filtros). **Contexto implícito:** na tela Hoje, o rótulo de data “Hoje” é omitido (já subentendido pela seção), mantendo a hora quando houver; datas diferentes, como “Ontem” em Atrasadas, continuam visíveis.
- **Splash:** curta, com logo Teko (tema claro/escuro).
- **Ilustrações do tour:** vetoriais simples/abstratas em azul.
- **Detalhe da tarefa:** **exatamente três seções** — **Importância e tags → Data, recorrência e lembretes → Notas e anexos** — e **ações ao final**; **não há subtarefas**; checklist fica dentro das notas em Markdown.
- Paleta, tipografia, cores de prioridade, frase de apresentação, ícone provisório e texto “Nada por aqui” aprovados (ver `identidade-e-conteudo.md`).

---

## 1. Mapa de navegação

```text
                         ┌─────────────────────────────┐
                         │  Shell do app (top app bar) │
                         │ ☰  Título            🔍     │
                         └───────────┬─────────────────┘
              ┌──────────────────────┴─────────────────────────┐
              ▼                                                ▼
     ┌────────────────┐    ┌──────────────────┐     ┌─────────────────────┐
     │ Drawer esquerdo │    │ Conteúdo do app  │     │ Barra inferior       │
     │ (sem títulos;   │    │ Hoje · Lista ·   │     │ (rodapé): até 5      │
     │ divisores)      │    │ Lista · Kanban   │     │ ícones sem rótulo    │
     │ Caixa de entrada│    │ Calendário ·     │     │ escolhidos pelo      │
     │ Hoje · Amanhã   │    │ Busca · Hábitos  │     │ usuário; demais      │
     │ Semana · Mês    │    │ Foco · Tarefa ·  │     │ módulos em           │
     │ pastas/listas   │    │ Templates · Tags │     │ Configurações →      │
     │ Concluídas ·    │    │ Smart Lists ·    │     │ Módulos              │
     │ Lixeira ·       │    │ Backup · Config  │     └─────────────────────┘
     │ Não farei ·     │    └──────────────────┘
     │ Tags · Smart    │
     │ Lists           │
     └────────────────┘
```

- **Menu esquerdo:** único menu lateral; abre pelo ícone **☰** no topo **e** deslizando da borda esquerda. 3 seções **sem títulos** (apenas divisores visuais); topo com botões **“Editar”** (modo reordenar com alças) e **“+”** (Nova lista / Nova pasta / Nova tag / Nova Smart List). **Configurações não aparece no menu esquerdo.**
- **Sem menu lateral direito:** o ícone de menu no topo direito foi removido; o topo mantém apenas a busca (e ações contextuais, como o menu de três pontos no detalhe da tarefa).
- **Ícones das visões fixas:** **Caixa de entrada** = bandeja (inbox); **Hoje** = calendário com ponto central; **Amanhã** = calendário com seta para a direita; **Semana** = calendário com barras dos dias; **Mês** = calendário com grade de pontos — família coerente de calendários para as visões de tempo.
- **Barra inferior de módulos:** apenas **ícones sem rótulo** (com descrição de acessibilidade), **limite de 5 no total**. **Configurações é obrigatória e fica fixa como o ícone mais à direita**; o usuário escolhe até **4 outros módulos** (padrão inicial: Calendário, Hábitos, Foco e Configurações). Configurada em **Configurações → Ícones da barra inferior**; módulos fora da barra ficam em **Configurações → Módulos**.
- **Topo minimalista:** título à esquerda e, à direita, **lupa**; em **Hoje/Amanhã/Semana/Mês**, lupa + **três pontos** (Filtro e ordenação); em **listas/kanban**, lupa + **configurações da lista ao lado da lupa** + **três pontos** (Filtro e ordenação). Telas de detalhe e **módulos abertos por Configurações → Módulos** exibem **Voltar** à esquerda e retornam a Configurações; módulos abertos pela barra inferior mantêm o ícone de menu.
- **FAB (+):** aparece **somente** em Hoje, listas/visões e kanban. Nas demais telas, some.
- **Mini-player de foco:** faixa persistente acima da barra inferior enquanto Pomodoro/cronômetro estiver ativo; toque abre a tela Foco.
- **Busca:** lupa no topo de todas as telas principais → tela dedicada.
- **Seções nas listas do usuário:** cada lista do usuário começa com uma única seção **"Sem seção"**; o usuário pode criar, renomear, reordenar e excluir seções em **Configurações da lista → Seções** (a seção padrão não pode ser excluída; excluir outra pergunta se move as tarefas para "Sem seção" ou se exclui as tarefas junto). Na visualização **Lista**, com mais de uma seção as tarefas abertas aparecem agrupadas sob cabeçalhos de seção e **arrastar uma tarefa de uma seção para outra move a tarefa para a seção de destino** (seções vazias ficam visíveis como destino); a **Caixa de entrada** é plana e não tem seções.
- **Modo de visualização único por lista:** cada lista é configurada como **Lista ou Kanban** em **Configurações da lista** (ícone de configurações no topo, **ao lado da lupa**) e pode ser alterado a qualquer momento; a lista abre diretamente nesse modo, **sem seletor de visão no topo**. No **Kanban**, **cada seção da lista vira uma coluna**. Calendário e Agenda em blocos são módulos globais acessados pela barra inferior ou por Configurações → Módulos, não modos de lista.

---

## 2. Fluxos principais

### 2.1 Primeiro uso
```text
Splash curta (logo Teko) → Slide 1 (Boas-vindas) → Slides 2–7 (Tarefas, Lembretes,
Calendário, Hábitos, Foco, Widgets) [Pular disponível] → Termos/Privacidade [Aceitar] →
Configuração inicial (tema; 1º dia da semana) → Permissão de notificação
[Permitir / Agora não] → Hoje
```

### 2.2 Capturar tarefa
```text
Qualquer tela com FAB → toque no + → campo rápido (título, chips de data,
lista, lembrar no horário) → Adicionar
   ├─ permanece aberto e vazio (contador de adicionadas; fecha manualmente)
   └─ “mais” → formulário completo (notas, seção, prioridade, tags, recorrência…)
Sem lista escolhida → Caixa de entrada
```

### 2.3 Concluir / adiar / sonecar
```text
Lista: checkbox (esquerda) OU deslizar para a direita → conclui + Snackbar “Desfazer”
       deslizar para a esquerda → ações · 3 pontos → menu de ações
Notificação: Concluir · Adiar (Hoje/Amanhã/Próxima semana/Escolher data) ·
             Soneca (só o lembrete) · Abrir
Recorrente concluída → próxima ocorrência gerada
```

### 2.4 Planejar
```text
Lista → abre diretamente no modo configurado em Configurações da lista (Lista ou Kanban)
Configurações da lista (ícone de configurações no topo, ao lado da lupa) → Visualização:
  (•) Lista   ( ) Kanban — alterável a qualquer momento, preservando tarefas e seções
Seções da lista (Configurações da lista → Seções, listas do usuário):
  criar, renomear, reordenar e excluir (padrão “Sem seção” não pode ser excluída;
  excluir uma seção com tarefas pergunta se move as tarefas para “Sem seção” ou se exclui junto).
Lista: tarefas abertas agrupadas por seção quando há mais de uma; arrastar tarefa entre seções move para a seção de destino; Caixa de entrada é plana.
Kanban (modo de uma lista): cada seção da lista vira uma coluna; “+” no topo da coluna cria
  tarefa naquela seção; arrastar cartão entre colunas move a tarefa para a seção de destino.
Agenda (barra inferior ou Configurações → Módulos): abre em Dia (00h–24h, rolada na hora atual);
  tocar/arrastar em horário vazio cria tarefa com início/duração preenchidos.
Calendário (barra inferior ou Configurações → Módulos): abre no mês; tocar em um dia → lista do
  dia + adicionar tarefa.
```

### 2.5 Hábitos
```text
Barra inferior (se fixado) ou Configurações → Módulos → Hábitos → resumo no topo + cartões por período (Manhã/Tarde/Noite)
 → tocar em um hábito → detalhe (histórico + heatmap + resumo mês/ano)
 → check rápido no cartão/Hoje ou valor com +/−
 → menu “Arquivados” para reativar/excluir hábitos arquivados
```

### 2.6 Foco
```text
Barra inferior (se fixado) ou Configurações → Módulos → Foco (ou “Iniciar foco” no menu de uma tarefa/hábito)
 → timer grande + seletor Pomodoro/Cronômetro + item vinculado + “manter tela ligada”
 → Iniciar → mini-player + notificação persistente
 → fim do foco: notificação com “Iniciar pausa” (ou pular) → histórico abaixo do timer
```

### 2.7 Backup / importação
```text
Configurações → Backup
 → “Último backup: data/hora” + “Fazer backup agora”
 → backup automático (ativar/desativar; N cópias 1–10, padrão 7; cópia pública opcional)
 → Exportar ZIP (JSON + anexos) ou JSON; ICS (tarefas abertas com data; recorrentes RRULE)
 → Importar (ZIP/JSON): pergunta “criar backup de segurança antes?” → “Substituir tudo ou mesclar?”
 → valida → tela de resumo (contagens) → Concluir
```

### 2.8 Busca
```text
Lupa (topo de qualquer tela principal) → tela de busca
 → histórico das últimas 10 buscas [Limpar sem confirmação]
 → resultados (tarefas; concluídas só com “mostrar concluídas” ativo; sem lixeira)
 → ações rápidas: abrir · concluir · mover para lista
```

### 2.9 Bloqueio
```text
App abre OU volta do segundo plano após o tempo configurado
(Imediato / 1 min / 5 min / 15 min; padrão 1 min) → tela de bloqueio → biometria/PIN
```

---

## 3. Inventário de telas

| # | Tela | Como chegar | Conteúdo principal | Ações-chave |
|---|---|---|---|---|
| 0 | Splash | Abertura | Logo Teko (tema claro/escuro), curta | — |
| 1 | Onboarding (slides) | Primeiro uso | 7 slides ilustrados (boas-vindas + Tarefas, Lembretes, Calendário, Hábitos, Foco, Widgets) | Próximo · Pular |
| 2 | Termos | Após o tour | Links Termos/Política (placeholders) | Aceitar e continuar |
| 3 | Configuração inicial | Após Termos | Tema (claro padrão) · 1º dia da semana (domingo) | Concluir |
| 4 | Permissão de notificação | Após config inicial | Explicação do benefício | Permitir · Agora não |
| 5 | Shell / top app bar | Sempre | ☰ · título · 🔍 (listas: ⚙ configurações da lista + ⋮ filtro e ordenação) | Abrir menu esquerdo · busca · configurações da lista · ⋮ filtro/ordenação |
| 6 | Drawer esquerdo | Ícone ☰ / borda esquerda | 3 seções sem títulos (visões, listas do usuário, itens fixos; sem Configurações) | Editar · + · abrir item |
| 7 | Barra inferior | Rodapé (sempre visível nas telas do app) | Até 5 ícones sem rótulo no total; Configurações obrigatória e fixa à direita + até 4 outros módulos configuráveis (Calendário, Agenda, Eisenhower, Hábitos, Foco, Contagem regressiva, Backup) | Abrir módulo |
| 8 | Hoje | Drawer ou tela inicial | Atrasadas → Tarefas de hoje → Hábitos (por período) | Filtros · concluir · FAB · 3 pontos |
| 9 | Lista (modo Lista) | Drawer (lista configurada como Lista) | Topo: nome + lupa + configurações da lista + ⋮ (Filtro e ordenação); chips · seções + tarefas (Caixa de entrada plana, sem seções) | ⋮ filtro/ordenação · configurações da lista · FAB · concluir |
| 10 | Kanban | Lista configurada com modo Kanban | Colunas = seções da lista; cartões com infos da lista | + na coluna · arrastar cartão |
| 11 | Agenda em blocos | Barra inferior (se fixada) ou Configurações → Módulos | Dia/Semana; 00–24h; blocos; faixa “Sem horário” | Arrastar · redimensionar (15 min) · criar no vazio |
| 12 | Calendário | Barra inferior (se fixado) ou Configurações → Módulos | Mês (padrão) + anual/semana/dia/agenda/multi-dia/multi-semana | Navegar · tocar no dia · config |
| 14 | Matriz de Eisenhower | Barra inferior (se fixada) ou Configurações → Módulos | 4 quadrantes (somente tarefas abertas) | Abrir · concluir · arrastar? |
| 15 | Contagem regressiva | Barra inferior (se fixada) ou Configurações → Módulos | Lista de contagens (ativas e “aconteceu há X dias”) | **FAB próprio** · editar · excluir (confirmar) |
| 16 | Gerenciamento de tag | Toque em tag no menu | Nome/cor da tag + lista de tarefas | Editar · excluir (confirmar) |
| 17 | Editor de Smart List | “+” → Nova Smart List; editar | Nome + construtor de regras linear (E/OU/NÃO) | Adicionar condição · salvar · excluir |
| 18 | Busca | Lupa no topo | Campo de busca · histórico (10) · resultados | Limpar · abrir · concluir · mover |
| 19 | Campo rápido | FAB ou “+” da coluna | Título · chips de data (Hoje/Amanhã/Escolher data) · lista · lembrar no horário | Adicionar · mais · fechar |
| 20 | Detalhe da tarefa | Toque na tarefa | Título editável + 3 seções: Importância e tags · Data, recorrência e lembretes · Notas e anexos | Editar campos · concluir · adiar · 3 pontos · template · duplicar · mover (ações ao final) |
| 21 | Templates | Configurações | Lista de templates | Novo? · editar nome/conteúdo · excluir (confirmar) |
| 22 | Hábitos | Barra inferior (se fixado) ou Configurações → Módulos | Resumo + cartões por período + menu Arquivados | Check rápido · abrir detalhe · **FAB próprio** (novo hábito) |
| 23 | Detalhe do hábito | Toque no hábito | Histórico/heatmap, resumo mês/ano, editar/arquivar/excluir | Editar meta · registrar dia · arquivar · excluir |
| 24 | Foco | Barra inferior (se fixado), Configurações → Módulos ou “Iniciar foco” | Timer grande, seletor, item vinculado, manter tela ligada, histórico abaixo | Iniciar · pausar · encerrar · iniciar pausa |
| 25 | Configurações | Barra inferior (ícone obrigatório fixo à direita) | Seções Barra inferior, Módulos (acesso direto) e Ajustes (categorias) + busca | Abrir categoria · configurar barra · abrir módulo · buscar |
| 26 | Backup | Barra inferior (se fixado), Configurações → Módulos ou Ajustes → Dados e Backup | Último backup + Fazer backup agora, automático, cópias, pasta pública, exportar/importar, apagar dados | Exportar · importar · apagar |
| 27 | Ajuda/FAQ · Sobre · Feedback | Configurações | FAQ local (6 temas), versão, política, feedback | Navegar FAQ · abrir e-mail |
| 28 | Tela de bloqueio | Ao abrir/voltar após tempo | Logo + prompt de biometria/PIN | Desbloquear |
| 29 | Widgets (sistema) | Tela inicial do Android | Hoje · próximo · projeto · adicionar rápido · calendário (mês) · hábito · foco | Ações interativas definidas |
| 30 | Notificações (sistema) | Disparos | Lembrete (título + ações), Constant, Pomodoro, bloco, resumo diário, hábito | Concluir/Adiar/Soneca/Iniciar pausa… |
| 31 | Configurações da lista | Ícone de configurações no topo da lista, ao lado da lupa | Nome + abertas · Aparência (Ícone/Emoji/Cor predefinida ou personalizada) · seletor Visualização (Lista/Kanban) · Seções (listas do usuário; renomear/reordenar/excluir + Nova seção) | Alterar ícone/emoji/cor · alterar modo (aplica na hora) · criar/renomear/reordenar/excluir seção |
| 32 | Configurar barra inferior | Configurações → Ícones da barra inferior | Contador “X de 5” · check por módulo · Configurações fixa à direita (obrigatória) · limite de 5 | Marcar/desmarcar outros ícones · aviso ao exceder 5 |

> O **FAB de tarefa** aparece somente em Hoje, listas/visões e kanban; **Hábitos** e **Contagem regressiva** têm FAB próprio para criar seus itens.

---

## 4. Wireframes de baixa fidelidade

### 4.1 Shell e barra superior
```text
┌──────────────────────────────────────────────┐
│ ☰   Título                     🔍  [⚙]  ⋮    │
└──────────────────────────────────────────────┘
  ☰ = menu esquerdo   🔍 = busca   ⋮ = filtro e ordenação
  [⚙] = configurações da lista (somente em listas/kanban, ao lado da lupa)
  Em Hoje/Amanhã/Semana/Mês não há ⚙: somente 🔍 e ⋮.
  (sem menu lateral direito e sem ícone de menu no topo direito)
```

### 4.2 Drawer esquerdo (sem títulos; divisores visuais)
```text
┌──────────────────────────────┐
│  ✎ (Editar)              +   │
├──────────────────────────────┤
│  Caixa de entrada            │
│  Hoje                        │
│  Amanhã                      │
│  Semana                      │
│  Mês                         │
├──────────────────────────────┤
│  ▾ Casa                      │
│     Compras                  │
│     Tarefas domésticas       │
│  ▸ Trabalho                  │
│  Minha lista solta           │
├──────────────────────────────┤
│  Concluídas                  │
│  Lixeira                     │
│  Não farei                   │
│  Tags                        │
│  Smart Lists                 │
│  Configurações               │
└──────────────────────────────┘
```

### 4.3 Barra inferior de módulos
```text
┌──────────────────────────────────────────────┐
│     [📅]       [♥]       [⏱]       [⚙]      │
└──────────────────────────────────────────────┘
```
> Somente **ícones sem rótulo** (com descrição de acessibilidade), até **5 no total**. **Configurações é obrigatória e fica fixa como o ícone mais à direita**; o usuário escolhe até **4 outros módulos** (padrão inicial: Calendário, Hábitos, Foco e Configurações). Configuração em **Configurações → Ícones da barra inferior**; tentar adicionar um 6º exibe aviso de limite. Módulos fora da barra ficam em **Configurações → Módulos**.

### 4.4 Hoje
> Item de tarefa em **duas linhas**: linha 1 com **checkbox + título + data e hora**; linha 2 com **tag(s) + indicadores de conteúdo** (notas e anexos) quando houver. **Prioridade não aparece no item padrão.** Na tela Hoje, tarefas de hoje **não exibem “Hoje”** (contexto implícito), mas mantêm a **hora** quando houver; datas diferentes (“Ontem” em Atrasadas) continuam visíveis.

```text
┌──────────────────────────────────────────────┐
│ ☰   Hoje                         🔍  ⋮       │
├──────────────────────────────────────────────┤
│  (chips de filtros ativos, quando houver)   │
│                                              │
│  Atrasadas (2)                               │
│  ☐  Pagar conta de luz        Ontem 10:00   │
│     #casa  ▤ 📎                              │
│  ☐  Enviar relatório          Ontem          │
│     #trabalho                                │
│                                              │
│  Tarefas de hoje (3)                         │
│  ☐  Reunião de equipe          15:00         │
│     #trabalho                                │
│  ☐  Comprar pão                               │
│     #compras                                 │
│  ☐  Ler capítulo 3                            │
│     #estudo                                  │
│                                              │
│  Hábitos                                     │
│  Manhã    ○  Beber água                      │
│  Noite    ●  Ler 30 min                      │
│                                              │
├──────────────────────────────────────────────┤
│                                         (+)  │
└──────────────────────────────────────────────┘
```
> Na linha 2, `▤` = notas e `📎` = anexos; os ícones só aparecem quando há conteúdo correspondente. O menu de ações `⋮` de cada item fica à direita.

### 4.5 Lista (modo Lista)
> A lista abre diretamente no modo configurado em **Configurações da lista**; não há seletor de visão no topo. O ícone de configurações no topo, **ao lado da lupa**, abre as Configurações da lista (modo e seções). O menu **⋮** abre **Filtro e ordenação** (Filtrar / Ordenar por). Em listas com mais de uma seção, as tarefas abertas aparecem agrupadas sob cabeçalhos de seção; com apenas a seção padrão “Sem seção”, a lista aparece plana; arrastar uma tarefa entre seções move-a para a seção de destino (inclusive seções vazias). A Caixa de entrada não tem seções.

```text
┌──────────────────────────────────────────────┐
│ ☰   Compras                     🔍  ⚙  ⋮    │
├──────────────────────────────────────────────┤
│  [chip: Alta ✕] [chip: #casa ✕]              │
├──────────────────────────────────────────────┤
│ ── Mercado ─────────────────────────────────  │
│  ☐  Comprar pão                Hoje          │
│     #compras                                 │
│  ☐  Arroz                      Amanhã        │
│     #compras                                 │
│ ── Casa ───────────────────────────────────  │
│  ☐  Feijão                     Amanhã        │
│     #compras                                 │
│ ── Concluídas ──────────────────────────────  │
│  ☑  Leite                      Amanhã        │
│     #compras                                 │
├──────────────────────────────────────────────┤
│                                         (+)  │
└──────────────────────────────────────────────┘
```

### 4.6 Campo rápido (bottom sheet)
```text
┌──────────────────────────────────────────────┐
│  Nova tarefa                             ✕   │
│  ┌────────────────────────────────────────┐  │
│  │  Título da tarefa…                     │  │
│  └────────────────────────────────────────┘  │
│  [Hoje] [Amanhã] [Escolher data]             │
│  [Lista: Caixa de entrada ▾]                 │
│  [⏰ lembrar no horário]            [mais ▾] │
│                                              │
│  Adicionadas: 2            [Adicionar]       │
│  (o campo permanece aberto e vazio)          │
└──────────────────────────────────────────────┘
```

### 4.7 Detalhe da tarefa (rolagem única, três seções)
```text
┌──────────────────────────────────────────────┐
│ ←  Tarefa                              ⋮     │
├──────────────────────────────────────────────┤
│ ☐  [Pagar conta de luz              ]        │
├──────────────────────────────────────────────┤
│ IMPORTÂNCIA E TAGS                           │
│  ( ) Nenhuma  ( ) Baixa  (●) Média  ( ) Alta │
│  #casa  [+ tag]                              │
├──────────────────────────────────────────────┤
│ DATA, RECORRÊNCIA E LEMBRETES                │
│  [Hoje]  [18:00]                             │
│  ↻ Mensal (dia 5)                        ›   │
│  🔔 10 min antes, No horário             ›   │
├──────────────────────────────────────────────┤
│ NOTAS E ANEXOS                               │
│  ┌────────────────────────────────────────┐  │
│  │ - **Pix** até sexta                    │  │
│  │ - [x] Separar boleto                   │  │
│  │ - [ ] Guardar comprovante              │  │
│  └────────────────────────────────────────┘  │
│  📎 boleto.pdf                   [Visualizar]│
├──────────────────────────────────────────────┤
│ [Iniciar foco]  [Adiar]  [Mover]             │
└──────────────────────────────────────────────┘
```
Seções: **Importância e tags → Data, recorrência e lembretes → Notas e anexos**; **ações ao final**. Título e notas são editáveis diretamente; prioridade é escolhida entre **Nenhuma (padrão), Baixa, Média e Alta**; data, hora, tags, lembretes e recorrência abrem seletores/folhas ao tocar. **Checklist fica dentro das notas via Markdown** (`- [ ]` / `- [x]`); **não há subtarefas**. Sem textos explicativos/rodapé.

> **Recorrência (folha):** opções **Diária · Semanal · Mensal · Anual · Personalizada · Por data de conclusão · Em datas específicas** (+ “Não repetir”). “Personalizada” abre os **dias da semana** (Seg–Dom) para marcar/desmarcar e resume em “Seg, Qua, Sex”; “Por data de conclusão” abre quantidade + unidade (dias/semanas/meses) e resume em “X dias após concluir”; “Em datas específicas” abre um **calendário mensal navegável** para marcar/desmarcar vários dias e salvar.
>
> **Data (folha):** calendário mensal navegável para selecionar o dia, com ações **Sem data** e **Salvar**; o dia selecionado fica destacado e “hoje” pode ter contorno discreto.
>
> **Hora (folha):** **relógio duplo em duas etapas**, sem sugestões pré-definidas: primeiro o mostrador de **horas** (24h, anel externo 00–11 e interno 12–23) e, ao escolher a hora, o mostrador de **minutos** (rótulos a cada 5 min + marcações de 1 min); o topo mostra `HH:MM` com a parte ativa destacada, permitindo voltar às horas. Ações **Sem hora** e **Salvar**; não definir (ou usar “Sem hora”) mantém a tarefa sem hora.
>
> **Lembretes (folha):** lista de lembretes atuais (removíveis individualmente, vários por tarefa), atalhos **No horário · 10 min antes · 1h antes · 1 dia antes** e campos de **quantidade + unidade (minutos, horas, dias)** com **Adicionar** para lembretes personalizados (ex.: 2 minutos antes).

### 4.8 Kanban (modo Kanban de uma lista)
> A lista está configurada com **modo Kanban** em Configurações da lista; não há seletor de visão no topo. Cada coluna é uma **seção da lista** (criada/renomeada/reordenada/excluída em Configurações da lista → Seções).

```text
┌──────────────────────────────────────────────┐
│ ☰   Casa                        🔍  ⚙  ⋮    │
├──────────────────────────────────────────────┤
│ ┌ Tarefas domésticas ┐ ┌ Lembretes ─┐ …     │
│ │ + Nova tarefa      │ │ + Nova     │        │
│ │ ┌────────────────┐ │ │ ┌────────┐ │        │
│ │ │ ☐ Lavar roupa  │ │ │ │ ☐ C…   │ │        │
│ │ │ Hoje       ⋮   │ │ │ └────────┘ │        │
│ │ │ #casa          │ │ │            │        │
│ │ └────────────────┘ │ │            │        │
│ └────────────────────┘ └────────────┘        │
└──────────────────────────────────────────────┘
```
No celular: **1 coluna visível (~85% da largura)** com rolagem horizontal e “espiada” da próxima coluna. As colunas são as **seções da lista**, configuradas em **Configurações da lista → Seções**. Arrastar um cartão entre colunas move a tarefa para a seção de destino; excluir uma seção com tarefas pergunta se move para “Sem seção” ou exclui junto. **Sem contagem de abertas, linha de modo/seções ou instruções na tela da lista** — essas informações ficam em Configurações da lista.

### 4.9 Agenda em blocos (visão Dia)
```text
┌──────────────────────────────────────────────┐
│ ☰   Agenda                          🔍      │
│  [Dia] [Semana]        ‹ Hoje ›             │
├──────────────────────────────────────────────┤
│  Sem horário:  [☐ Revisar contrato]          │
├──────────────────────────────────────────────┤
│  08:00 ────────────────────────────────────  │
│  09:00 ┌────────────────────────┐            │
│        │ Reunião de equipe      │ 60 min     │
│  10:00 └────────────────────────┘            │
│  10:30 ┌────────────────────────┐            │
│        │ Escrever proposta      │            │
│  11:15 └────────────────────────┘ (sobreposição lado a lado com destaque)
│  …    (rolável 00h–24h, posicionada na hora atual)
├──────────────────────────────────────────────┤
│                                         (+)  │
└──────────────────────────────────────────────┘
```

### 4.10 Calendário (Mês)
```text
┌──────────────────────────────────────────────┐
│ ☰   Calendário                      🔍      │
│  [Anual] [Mês▼] [Semana] [Dia] [Agenda] …    │
│  ‹            Dezembro 2026            ›     │
│  [filtrar listas ▾]   [títulos ▼ | pontos]  │
├──────────────────────────────────────────────┤
│  Dom     Seg     Ter     Qua     Qui     Sex │
│  29      30      1       2       3       4  │
│  5       6       7       8       9       10  │
│  11      12      13      14      15      16  │
│  (dias com marcadores/até 3 títulos + “mais”)│
└──────────────────────────────────────────────┘
Tocar em um dia → lista do dia (tarefas + hábitos) + “+ Adicionar tarefa”
(com a data já preenchida)
```

### 4.11 Hábitos
```text
┌──────────────────────────────────────────────┐
│ ☰   Hábitos                      ☰?  🔍     │
├──────────────────────────────────────────────┤
│  Resumo: 4 de 6 feitos hoje                  │
│                                              │
│  Manhã                                       │
│  ┌────────────────────────────────────────┐  │
│  │ Beber água        2/8 copos   [ − 2 + ]│  │
│  │ Alongar           10/15 min   [ − + ]  │  │
│  └────────────────────────────────────────┘  │
│  Tarde / Noite …                             │
├──────────────────────────────────────────────┤
│  [Arquivados]                                │
└──────────────────────────────────────────────┘
```

### 4.12 Detalhe do hábito (heatmap)
```text
┌──────────────────────────────────────────────┐
│ ←  Beber água                          ⋮     │
├──────────────────────────────────────────────┤
│  Hoje: 2 de 8 copos        [ − ]  2  [ + ]   │
│  Histórico de dias feitos (calendário/lista) │
│  Mapa de calor anual: grade estilo GitHub    │
│  (semanas nas colunas × dias nas linhas,     │
│   rolagem horizontal)                        │
│  Resumo: 18 dias neste mês · 120 no ano      │
│  Editar meta · Arquivar · Excluir            │
└──────────────────────────────────────────────┘
```

### 4.13 Foco
```text
┌──────────────────────────────────────────────┐
│ ☰   Foco                            🔍      │
├──────────────────────────────────────────────┤
│  [Pomodoro] [Cronômetro]                     │
│                                              │
│                 25:00                        │
│           Foco · ciclo 2 de 4                │
│                                              │
│  Vinculado:  ☐ Pagar conta de luz            │
│  [manter tela ligada ☐]                      │
│        [ Iniciar ]  [ Pausar ]               │
├──────────────────────────────────────────────┤
│  Histórico de sessões                        │
│  Hoje 09:00 · Pomodoro · 25 min · concluída │
│  Hoje 08:10 · Pomodoro · 12 min · interrompida│
└──────────────────────────────────────────────┘
```

### 4.14 Busca
```text
┌──────────────────────────────────────────────┐
│ ←  Buscar tarefas…                           │
├──────────────────────────────────────────────┤
│  Buscas recentes                     Limpar  │
│   reunião · pagar conta · compras            │
├──────────────────────────────────────────────┤
│  Resultados (3)                              │
│  ☐ Pagar conta de luz · Casa · aberta   ⋮    │
│    [abrir] [concluir] [mover]                │
│  ☑ Reunião de equipe · Trabalho · concluída  │
└──────────────────────────────────────────────┘
```

### 4.15 Backup
```text
┌──────────────────────────────────────────────┐
│ ←  Backup                                    │
├──────────────────────────────────────────────┤
│  Último backup: hoje, 08:12                  │
│  [ Fazer backup agora ]                      │
│                                              │
│  Backup automático diário           [ON ●]  │
│  Cópias mantidas                    [ 7 ]    │
│  Cópia em pasta pública (última)    [OFF ○] │
│                                              │
│  Exportar:  [ZIP (JSON + anexos)]  [JSON]   │
│             [ICS (tarefas abertas com data)] │
│  Importar backup (ZIP/JSON)    [Importar…]  │
│                                              │
│  ⚠ Apagar todos os dados            [Apagar…]│
└──────────────────────────────────────────────┘
```

### 4.16 Configurações
```text
┌──────────────────────────────────────────────┐
│ ←  Configurações                             │
│  [ 🔍 Buscar configuração…                 ] │
├──────────────────────────────────────────────┤
│  BARRA INFERIOR                              │
│  ⚙ Ícones da barra inferior     4 de 5   ›  │
│   (Configurações é fixa à direita)           │
│                                              │
│  MÓDULOS                                     │
│  Calendário                                › │
│  Agenda em blocos                          › │
│  Matriz de Eisenhower                      › │
│  Hábitos                                   › │
│  Foco                                      › │
│  Contagem regressiva                       › │
│  Backup                                    › │
│                                              │
│  AJUSTES                                     │
│  Aparência · Tarefas · Notificações          │
│  Hábitos · Foco · Dados e Backup             │
│  Privacidade e Segurança · Ajuda e Sobre     │
└──────────────────────────────────────────────┘
```

### 4.17 Onboarding, permissão, bloqueio e vazio
```text
Tour:  ┌──────────────────────────┐      Termos: ┌──────────────────────────┐
       │   [ilustração]           │              │  Termos e Privacidade    │
       │   Tarefas                │              │  [texto + links]         │
       │   “Anote em segundos…”   │              │  [ Aceitar e continuar ] │
       │  ● ○ ○ ○ ○ ○ ○  [Pular]  │              └──────────────────────────┘
       │          [Próximo]       │
       └──────────────────────────┘

Vazio: ┌──────────────────────────┐      Bloqueio: ┌───────────────────────┐
       │                          │                │        Teko            │
       │      Nada por aqui       │                │  Desbloqueie para usar │
       │                          │                │   [ biometria / PIN ]  │
       └──────────────────────────┘                └────────────────────────┘
```

### 4.18 Notificações (sistema)
```text
Lembrete:   Teko · agora
            Pagar conta de luz
            [Concluir] [Adiar] [Soneca] [Abrir]

Constant:   Teko · lembrete ativo
            Pagar conta de luz
            [Concluir] [Adiar] [Desativar lembrete]

Pomodoro:   Teko · Foco concluído
            [Iniciar pausa] [Pular]

Bloco:      Teko · Bloco concluído — Escrever proposta
            [Concluir] [Dispensar]

Resumo:     Teko · Hoje
            5 tarefas · 2 hábitos pendentes
```

### 4.19 Configurações da lista (minimalista)
```text
┌──────────────────────────────────────────────┐
│ ←  Configurações da lista                    │
├──────────────────────────────────────────────┤
│  Casa                              4 abertas │
│                                              │
│  APARÊNCIA                                   │
│  Ícone  (19 opções em grade)                 │
│  Emoji  [ 🏠 ]                               │
│  Cor    ● ● ● ● ● ● ● ● ● ●  [+]              │
│                                              │
│  VISUALIZAÇÃO                                │
│  ┌──────────────┐ ┌──────────────┐           │
│  │ Lista        │ │ Kanban       │           │
│  └──────────────┘ └──────────────┘           │
│                                              │
│  SEÇÕES                                      │
│  Sem seção                 [✎] [←] [→]       │
│  Tarefas domésticas        [✎] [←] [→] [🗑]  │
│  Lembretes                 [✎] [←] [→] [🗑]  │
│  Tarefas recorrentes       [✎] [←] [→] [🗑]  │
│  [ + Nova seção ]                            │
└──────────────────────────────────────────────┘
```
> Sem textos explicativos, estado “Modo atual” nem botão “Abrir lista”. **Aparência** oferece **19 ícones** (incluindo a bandeja), um campo de **Emoji** para substituir o ícone e **10 cores predefinidas + seletor de cor personalizada (swatch “+”)**; o resultado reflete no topo das configurações e no menu lateral. O seletor **Visualização** aplica o modo imediatamente; **Seções** aparece para listas do usuário, permite **renomear, reordenar, excluir (com confirmação e sem permitir excluir “Sem seção”) e Nova seção**; excluir uma seção com tarefas pergunta se move para “Sem seção” ou exclui junto. Tarefas e seções são preservadas ao trocar o modo. A Caixa de entrada não exibe Seções nem Visualização (fica sempre em Lista).

### 4.20 Configurar barra inferior
```text
┌──────────────────────────────────────────────┐
│ ←  Barra inferior                            │
├──────────────────────────────────────────────┤
│                                       4/5    │
│  ☑ Calendário                                │
│  ☐ Agenda em blocos                          │
│  ☐ Matriz de Eisenhower                      │
│  ☑ Hábitos                                   │
│  ☑ Foco                                      │
│  ☐ Contagem regressiva                       │
│  ☐ Backup                                    │
│  ☑ Configurações            [Fixo à direita] │
└──────────────────────────────────────────────┘
```
> Sem frase explicativa: a tela mostra apenas o contador compacto **4/5** e a lista de módulos. Marcar/desmarcar os outros módulos atualiza a barra inferior na hora; **Configurações não pode ser desmarcada e permanece sempre como o último ícone à direita**. Com 5 selecionados, tentar marcar um 6º não altera a seleção e exibe o aviso de limite. A barra mostra apenas **ícones** (sem rótulos visuais).

---

## 5. Estados e regras transversais

| Situação | Comportamento |
|---|---|
| Vazio | Mensagem genérica única e neutra: **“Nada por aqui”** |
| Tarefa sem data/hora | Não aparece em Hoje; fica na lista de origem ou Caixa de entrada |
| Tarefa com início e prazo | Aparece no dia do início (listas e calendário); atrasada só após o prazo; sem prazo e com início vencido → atrasada |
| Concluídas | Ficam na lista (ocultas por padrão; seção “Concluídas” no fim quando “mostrar concluídas” ativo) e na lista global Concluídas |
| Recorrentes | Futuras pré-visualizadas; editar “esta” vale para esta e futuras; excluir “esta” remove só ela |
| Mover tarefa | Vai para a seção “Sem seção” da lista de destino (ou para a seção escolhida em “Mover para seção”) |
| Excluir seção | Tarefas da seção são movidas para “Sem seção”; seção padrão não pode ser excluída |
| Arrastar tarefa entre seções (Lista) | Move a tarefa para a seção de destino; seções vazias permanecem visíveis como área de soltura |
| Reabrir tarefa | Lembretes futuros não voltam (reconfigurar) |
| Sem permissão de notificação | Explica o impacto e oferece abrir as configurações |
| Erro de backup | Status de erro na tela Backup + notificação discreta |
| Offline | Todas as telas funcionam normalmente; sync é opcional (v0.2) |

---

## 6. Validação e pendências de design

### Validado em 29/12/2026
- Topo do drawer esquerdo: ícones **lápis (Editar)** e **+ (criar)**, com rótulos de acessibilidade.
- **FAB próprio** em Hábitos e em Contagem regressiva (FAB de tarefa só em telas de tarefa).
- **Modo de visualização único por lista** (Lista ou Kanban), configurado e alterável em **Configurações da lista**, sem seletor no topo; **seções personalizáveis nas listas do usuário** (padrão “Sem seção”; no Kanban cada seção vira coluna); Calendário e Agenda em blocos ficam acessíveis pela barra inferior ou por Configurações → Módulos.
- **Sem menu lateral direito:** navegação de módulos por **barra inferior com até 5 ícones sem rótulo**, **Configurações obrigatória e fixa à direita** + até 4 outros módulos configuráveis, e **Configurações → Módulos** para os não fixados; **Configurações fica somente na barra inferior** (fora do menu esquerdo); configuração em **Configurações → Ícones da barra inferior**.
- **Topo minimalista:** lupa; em listas, configurações da lista ao lado da lupa e três pontos com **Filtro e ordenação**; em Hoje/Amanhã/Semana/Mês, lupa + três pontos com Filtro e ordenação.
- **Listas minimalistas:** sem contagem de abertas, linha de modo/seções ou instruções nas telas de lista/kanban; contagem de abertas, modo atual e seções ficam em **Configurações da lista**.
- Kanban no celular: **1 coluna (~85%) + rolagem horizontal** com espiada da próxima.
- Sobreposição na agenda: blocos **lado a lado**, largura dividida, com destaque sutil.
- Heatmap de hábito: **grade estilo GitHub**, semanas nas colunas, dias nas linhas, rolagem horizontal.
- Item de tarefa: **duas linhas** — checkbox + título + data/hora na primeira; tags + indicadores de conteúdo na segunda quando houver; prioridade fora do item padrão; na tela Hoje, tarefas de hoje omitem o rótulo “Hoje” mas mantêm a hora.
- Detalhe da tarefa editável: título e notas editáveis diretamente; data, hora, prioridade, tags, lembretes e recorrência alteráveis por seletores/folhas ao tocar, com salvamento automático.
- Splash curta com logo Teko (claro/escuro); ilustrações vetoriais abstratas em azul.
- Detalhe da tarefa com **exatamente três seções**: **Importância e tags → Data, recorrência e lembretes → Notas e anexos**; ações ao final; título/notas editáveis; prioridade **Nenhuma (padrão), Baixa, Média, Alta**; checklist dentro das notas via Markdown; **sem subtarefas**.
- Paleta, tipografia, prioridades, frase de apresentação, ícone provisório e texto “Nada por aqui” aprovados.

### Ainda a produzir/validar na alta fidelidade
- Wireframes em alta fidelidade e protótipo navegável de todos os fluxos.
- Layout visual dos cartões do kanban e dos widgets (Hoje, próximo, projeto, calendário, hábito, foco).
- Estados específicos de carregamento/erro de importação e backup.
- Especificação visual dos canais de notificação e da tela de bloqueio.
- Textos finais do tour, FAQ, Termos/Política e e-mail de feedback (placeholders atuais).
