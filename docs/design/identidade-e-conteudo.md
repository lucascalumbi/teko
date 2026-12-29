# Teko — Identidade visual e conteúdo (MVP)

> Status: **proposta validada em 29/12/2026** (ajustes aplicados; arte final na alta fidelidade)
> Base: `docs/requisitos.md` v1.0
> Regra: textos **concisos e diretos**, em pt-BR, **sem gírias**; cor de destaque padrão **azul**.

### Decisões de validação (29/12/2026)

- **Paleta aprovada:** azul `#2563EB` (claro) / `#60A5FA` (escuro) + tokens de superfície/texto/erro/sucesso/aviso.
- **Tipografia aprovada:** Roboto do sistema + escala + tamanhos internos Pequeno/Padrão/Grande/Extra grande.
- **Cores de prioridade aprovadas:** alta laranja, média azul, baixa cinza-azulado; nenhuma (padrão) sem marcação (usar em barras/ícones discretos, não no texto).
- **Frase de apresentação aprovada:** “Tarefas, lembretes, hábitos e foco em um só lugar. Funciona offline e sem conta.”
- **Estado vazio aprovado:** “Nada por aqui”.
- **Ícone provisório aprovado:** quadrado arredondado azul com check branco estilizado.
- **Ilustrações do tour aprovadas:** vetoriais simples/abstratas em azul.

---

## 1. Marca

| Item | Definição |
|---|---|
| Nome | **Teko** |
| Assinatura | **Teko: tarefas e lembretes** |
| Nome no launcher | **Teko** |
| Personalidade | Calmo, direto, organizado, confiável, sem ruído |
| Promessa | “Tarefas, lembretes, hábitos e foco em um só lugar — sem conta e sem internet.” |
| Logo provisório | **Aprovado:** quadrado arredondado azul com check branco estilizado + wordmark “teko” em minúsculas; **placeholder** até a arte final |

### Tom de voz — exemplos

| Em vez de… | Usar… |
|---|---|
| “Opa! Você ainda não tem nenhuma tarefa cadastrada por aqui!” | “Nada por aqui” |
| “Você tem 3 tarefas atrasadas, hein!” | “3 atrasadas” |
| “Deseja realmente prosseguir com a exclusão?” | “Excluir tarefa?” |
| “Sua tarefa foi concluída com sucesso!” | “Tarefa concluída” |

---

## 2. Cores (tokens)

Tema padrão inicial: **claro**. Cor de destaque padrão: **azul**. Seguir contraste mínimo 4.5:1 para texto.

### Tema claro

| Token | Hex | Uso |
|---|---|---|
| `primary` | `#2563EB` | Ações principais, FAB, seleção, links |
| `onPrimary` | `#FFFFFF` | Texto/ícone sobre primário |
| `primaryContainer` | `#DBEAFE` | Chips ativos, destaques suaves |
| `onPrimaryContainer` | `#1E3A8A` | Texto sobre container primário |
| `background` | `#F8FAFC` | Fundo geral |
| `surface` | `#FFFFFF` | Cards, sheets, barras |
| `surfaceVariant` | `#F1F5F9` | Campos, agrupamentos |
| `onSurface` | `#0F172A` | Texto principal |
| `onSurfaceVariant` | `#475569` | Texto secundário, ícones |
| `outline` | `#CBD5E1` | Bordas e divisores |
| `error` | `#DC2626` | Erros, exclusão, urgência |
| `success` | `#16A34A` | Conclusão, hábitos feitos |
| `warning` | `#D97706` | Avisos (atraso, sobreposição) |

### Tema escuro

| Token | Hex | Uso |
|---|---|---|
| `primary` | `#60A5FA` | Ações principais, FAB, seleção |
| `onPrimary` | `#0B1220` | Texto sobre primário |
| `primaryContainer` | `#1E3A8A` | Chips ativos |
| `onPrimaryContainer` | `#DBEAFE` | Texto sobre container |
| `background` | `#0B1220` | Fundo geral |
| `surface` | `#111827` | Cards, sheets |
| `surfaceVariant` | `#1F2937` | Campos, agrupamentos |
| `onSurface` | `#F1F5F9` | Texto principal |
| `onSurfaceVariant` | `#94A3B8` | Texto secundário |
| `outline` | `#334155` | Bordas e divisores |

> Prioridades: **nenhuma (padrão)** = sem marcação, baixa = cinza-azulado, média = azul, alta = laranja (sem prioridade "urgente").

---

## 3. Tipografia e escala

- Família: **fonte do sistema (Roboto)**; sem fonte customizada no MVP.
- Tamanhos internos (acessibilidade): **Pequeno / Padrão / Grande / Extra grande**, além de “seguir o sistema”.
- Referência (escala Padrão):

| Estilo | Tamanho / peso | Uso |
|---|---|---|
| Timer (Display) | 64–72 sp, leve | Timer grande da tela Foco |
| Título de tela | 28 sp, medium | “Hoje”, “Hábitos”, “Foco” |
| Título de seção | 18 sp, semibold | Cabeçalhos de seção |
| Corpo | 16 sp, regular | Tarefas, textos |
| Secundário | 14 sp, regular | Datas, tags, legendas |
| Rótulo | 14 sp, medium | Botões, chips, abas |
| Legenda | 12 sp, regular | Contadores, metadados |

---

## 4. Espaçamento, formas e componentes

- Grid base **4 dp**; margem lateral **16 dp**; separação padrão **8/12/16 dp**.
- Cantos: cards **12 dp**; bottom sheets **16 dp** no topo; FAB **16 dp**; chips/botões **pill**.
- FAB **56 dp**, ícone de “+”, visível apenas em **Hoje, listas/visões e kanban**.
- Densidade das listas: **Compacta / Padrão / Confortável** (altera altura da linha e respiro; conteúdo do item é o mesmo).
- Componentes base (Material 3): checkbox circular, chips, bottom sheet, snackbar, diálogo, top app bar, navigation drawer, swipe actions, progress ring (hábitos), mini-player de foco.

### Splash screen
- **Aprovado:** splash curta com o logo Teko (check branco em quadrado azul), adaptada ao tema claro/escuro, exibida apenas enquanto o app carrega.

### Acessibilidade e movimento
- Alvos de toque ≥ **48 dp**; foco visível; rótulos semânticos (TalkBack).
- Modo **alto contraste** opcional; tamanhos de fonte internos; respeitar “remover animações” do sistema.
- Transições curtas (150–250 ms); evitar animação como única indicação de estado.

---

## 5. Onboarding — slides do tour

Ordem: **Tour (7 slides, com ilustrações vetoriais simples/abstratas em azul) → Termos → configuração inicial → permissão de notificação**. Botões “Próximo” e “Pular” no tour.

| # | Título | Texto sugerido |
|---|---|---|
| 1 | Bem-vindo ao Teko | “Tarefas, lembretes, hábitos e foco em um só lugar. Funciona offline e sem conta.” |
| 2 | Tarefas | “Anote em segundos: título, data e lista. Detalhe depois.” |
| 3 | Lembretes | “Receba avisos no horário, adie ou soneca direto na notificação.” |
| 4 | Calendário | “Planeje o dia e a semana, com blocos de tempo e visões de calendário.” |
| 5 | Hábitos | “Acompanhe rotinas por dia, repetições ou tempo — sem cobrança de sequência.” |
| 6 | Foco | “Use Pomodoro ou cronômetro e veja o tempo registrado na tarefa.” |
| 7 | Widgets | “Veja tarefas e hábitos na tela inicial e adicione tarefas sem abrir o app.” |

**Termos (após o tour):** “Para continuar, leia e aceite os Termos de Uso e a Política de Privacidade.” com links `[URL_TERMOS]` e `[URL_PRIVACIDADE]` e botão “Aceitar e continuar”.

**Configuração inicial:** tema (**claro** padrão / escuro / sistema) e primeiro dia da semana (**domingo** padrão). Sem escolha de tela inicial.

**Permissão de notificação:** “O Teko precisa de notificações para avisar sobre lembretes e hábitos. Você pode mudar isso depois nas configurações.” Botões “Permitir” e “Agora não”.

**Dicas contextuais (uma por módulo, dispensáveis):**
- Tarefas: “Toque no + para anotar uma tarefa. Sem lista escolhida, ela vai para a Caixa de entrada.”
- Calendário: “Toque em um dia para ver e adicionar tarefas.”
- Hábitos: “Toque em um hábito para ver o histórico.”
- Foco: “Escolha Pomodoro ou cronômetro e inicie.”
- Busca: “A lupa está no topo de todas as telas.”

---

## 6. FAQ local offline (temas e respostas iniciais)

### Tarefas, listas e lembretes
- **Por que minha tarefa não aparece em Hoje?** Tarefas sem data e hora ficam na lista de origem (ou na Caixa de entrada). Tarefas com data aparecem no dia do início (ou do prazo, se não houver início).
- **Como funcionam as tarefas recorrentes?** Escolha a frequência e o fim. Ao concluir, a próxima é gerada; ao editar, escolha “esta ocorrência” (vale para esta e as futuras) ou “todas” (abertas e futuras, preservando as concluídas).
- **Adiar e sonecar são diferentes?** Sim: adiar reprograma a tarefa e os lembretes; sonecar adia apenas o lembrete.

### Permissões, notificações e bateria
- **Meu lembrete atrasou. O que fazer?** Verifique permissão de notificações, alarmes exatos e a otimização de bateria do fabricante em Configurações → Notificações.
- **Como desligar um tipo de notificação?** Configurações → Notificações permite ativar/desativar cada tipo individualmente (tarefas, hábitos, resumo diário, término de bloco, Constant Reminder, Pomodoro/cronômetro).

### Hábitos e metas
- **Como funciona a meta “a cada N dias”?** O prazo conta a partir da última conclusão; se o hábito nunca foi concluído, não há prazo até a primeira conclusão.
- **Posso corrigir um dia passado?** Sim. Dias passados sem registro contam como não feitos e podem ser corrigidos no detalhe do hábito.

### Pomodoro e foco
- **O que conta como um pomodoro concluído?** Apenas o ciclo de foco concluído sem interrupção; pausas não contam.
- **Como inicio a pausa?** Ao terminar o foco, use a ação “Iniciar pausa” na notificação ou o botão na tela Foco; você pode pular a pausa.

### Backup, exportação e importação
- **Onde ficam meus backups?** No armazenamento interno do app, diariamente (1 a 10 cópias, padrão 7). Opcionalmente, uma cópia na pasta pública (apenas a última).
- **Qual a diferença entre backup e ICS?** O backup (ZIP com JSON + anexos) restaura todo o app; o ICS exporta apenas tarefas abertas com data para um calendário externo.

### Privacidade, bloqueio e dados
- **Onde ficam meus dados?** Somente no aparelho; não há conta nem envio de dados por padrão.
- **Como esconder o conteúdo?** No bloqueio do app, você pode optar por esconder o conteúdo nas notificações e na pré-visualização de apps recentes.

---

## 7. Microcopy padrão

- **Estado vazio genérico:** “Nada por aqui”.
- **Confirmações (título / ações):**
  - Excluir lista com tarefas: “Excluir lista?” → “Mover tarefas para a Caixa de entrada” · “Excluir tudo” · “Cancelar”.
  - Excluir seção: “Excluir [nome]?” → “Excluir” · “Cancelar” (aviso: as tarefas da seção vão para “Sem seção”).
  - Excluir hábito: “Excluir hábito?” → “Excluir” · “Cancelar”.
  - Excluir pasta: “Excluir pasta?” → “As listas voltam para a raiz.” → “Excluir” · “Cancelar”.
  - Excluir tag / template / contagem regressiva: “Excluir …?” → “Excluir” · “Cancelar”.
  - Esvaziar lixeira: “Esvaziar lixeira?” → “Excluir definitivamente” · “Cancelar”.
  - Apagar todos os dados: “Apagar todos os dados?” → aviso + “Exportar backup antes” + pergunta “Apagar também a cópia pública?” → “Apagar tudo” · “Cancelar”.
- **Exclusão de tarefa:** não mostra confirmação nem “Desfazer” — vai direto para **Lixeira**.
- **Concluir (checkbox/deslizar):** Snackbar “Tarefa concluída” + “Desfazer”.
- **Backup:** “Último backup: hoje, 08:12” · botão “Fazer backup agora” · erro: “Não foi possível fazer o backup. Verifique o espaço disponível.”
- **Importação:** “Substituir tudo ou mesclar?” · “Criar backup de segurança antes?” · resumo “Importação concluída: 120 tarefas, 15 hábitos, 8 listas.”
- **Notificação de lembrete:** título apenas + ações “Concluir” · “Adiar” · “Soneca” · “Abrir”.
- **Constant Reminder (persistente):** “Lembrete ativo: [título]” + ações “Concluir” · “Adiar” · “Desativar lembrete”.
- **Pomodoro:** fim do foco: “Foco concluído” → “Iniciar pausa” · “Pular”; notificação persistente com “Pausar” · “Encerrar”.
- **Término de bloco:** “Bloco concluído: [título]” → “Concluir” · “Dispensar”.
- **Resumo diário (08:00):** “Hoje: 5 tarefas · 2 hábitos pendentes” (não envia se não houver pendências).
- **Widgets:** “Nada agendado” + “Adicionar tarefa”; “Nenhum hábito para hoje” + atalho para Hábitos.
- **Permissão negada:** “Sem permissão de notificações, os lembretes não aparecem. Abrir configurações?”

### Placeholders até o lançamento
- Termos de Uso: `[URL_TERMOS]`
- Política de Privacidade: `[URL_PRIVACIDADE]`
- E-mail de feedback: `[EMAIL_FEEDBACK]`

### Rótulos fixos
- Nome no launcher: **Teko**.
- Listas fixas: **Concluídas**, **Lixeira**, **Não farei**.
- Cabeçalho do Hoje: apenas **“Hoje”** + ícones.
- Menu esquerdo sem títulos de seção (apenas divisores visuais).
- Barra inferior: até **5 ícones sem rótulo** (com descrição de acessibilidade) no total; **Configurações é obrigatória e fixa à direita** + até 4 outros módulos configuráveis; padrão: **Calendário, Hábitos, Foco, Configurações**.
- Topo: **lupa**; em listas, **configurações da lista ao lado da lupa** e **três pontos** para **Filtro e ordenação** (Filtrar / Ordenar por).
- Configurações: seções **Barra inferior**, **Módulos** e **Ajustes**; rótulos **“Ícones da barra inferior”**, **“Fixo à direita”**, **“Módulos”**, **“Filtro e ordenação”**, **“Filtrar”**, **“Ordenar por”** e aviso **“Limite de 5 ícones na barra inferior”**.
- Configurações da lista: **Visualização** com opções únicas **Lista** e **Kanban**; **Seções** nas listas do usuário (com **Nova seção**, renomear, reordenar e excluir; “Sem seção” é padrão e não pode ser excluída).

---

## 8. Itens de design ainda a produzir (próxima etapa)

- Wireframes em alta fidelidade e protótipo navegável (este documento traz o esqueleto de baixa fidelidade em `telas-e-fluxos.md`).
- Logo/ícone definitivos, paleta de 40+ temas e fundos de lista.
- Ilustrações (se houver) e ícones customizados.
- Textos finais do tour, FAQ, Termos/Política e ficha da Play Store.
- Especificação visual de widgets e notificações.
