# Arquitetura e decisão de stack — Teko

> **Status:** decisão registrada em 29/12/2026  
> **Escopo:** arquitetura inicial do MVP mobile e do painel web complementar  
> **Relacionados:** `docs/requisitos.md`, `docs/planejamento-mvp.md`, `prototype/README.md`

---

## 1. Contexto

O Teko é um app **mobile-first**, com foco em **Android** (API 26+) e **iOS** como segunda plataforma em horizonte de **6–12 meses**. O uso principal é local-first, offline e sem conta.

Além do app mobile, existe um **plus opcional**: um painel web para o usuário organizar suas tarefas pelo computador. Esse painel não é um produto web completo nem um backend de sincronização; a ideia inicial é que o próprio celular Android possa servir o painel na rede local.

Os requisitos concentram riscos em recursos nativos:

- alarmes exatos, reboot e otimização de bateria;
- notificações persistentes e ações na notificação;
- widgets interativos;
- Pomodoro/cronômetro e Constant Reminder em segundo plano;
- banco local criptografado, biometria/PIN e backup;
- servidor local opcional no Android para o painel web.

A equipe não tem experiência prévia com as stacks avaliadas, mas tem facilidade de aprendizado.

---

## 2. Decisão

### 2.1 Stack escolhida

- **Mobile (Android e iOS):** **React Native + Expo**, em **TypeScript**
- **Painel web complementar:** **React + TypeScript** (SPA estática; pode ser servida pelo celular na rede local)
- **Regras e contratos compartilhados:** pacotes TypeScript em monorepo (`core`, `api-contract`)
- **Módulos nativos Android:** **Kotlin**
- **Módulos nativos iOS:** **Swift**
- **Banco local:** SQLite com criptografia (SQLCipher ou equivalente) — biblioteca exata a validar em spike
- **Backend/sync na nuvem:** fora do MVP; definido posteriormente para v0.2

### 2.2 Por que React Native + Expo

1. **Mobile-first com uma base principal de aprendizado:** TypeScript/React atende Android, iOS e o painel web.
2. **iOS em 6–12 meses:** React Native + Expo permite compartilhar a maior parte da UI e da lógica entre Android e iOS.
3. **Equipe nova:** React/TypeScript tem ecossistema amplo, documentação abundante e reaproveitamento imediato no painel web.
4. **Painel web complementar:** React + TypeScript permite compartilhar tipos, validações e contrato de API com o mobile.
5. **Recursos nativos isoláveis:** alarmes, widgets, foreground service e criptografia podem ficar em módulos Kotlin/Swift expostos via Expo Modules API.
6. **Evolução sem backend obrigatório:** o app mobile continua local-first e offline; o servidor local no celular é apenas um transporte opcional.

### 2.3 Decisões relacionadas

- **Sem backend/cloud no MVP:** o celular é a fonte da verdade local.
- **Web é um plus opcional:** o painel local inicialmente será **Android-only**, na mesma rede Wi-Fi.
- **iOS não será host local em segundo plano:** limitações de execução em background do iOS impedem um servidor persistente confiável; no iOS, o painel web dependerá de backend/relay no futuro, se existir.
- **Sem login no MVP:** pareamento local por QR Code/token para o painel; autenticação de conta fica para o sync da v0.2.
- **Timeline foi removida** do escopo anteriormente; não faz parte da arquitetura.

---

## 3. Estrutura do monorepo

```text
teko/
  apps/
    mobile/                    # (a criar) React Native + Expo + TypeScript (Android/iOS)
    web/                       # (a criar) React/TypeScript — painel web complementar
  packages/
    core/                      # (a criar) domínio: modelos, tarefas, seções, filtros, ordenação, recorrência, validações
    api-contract/              # (a criar) contratos de API, tipos e validação (ex.: Zod)
    config/                    # (a criar) configs compartilhadas (TS, lint, testes)
  modules/
    teko-native-android/       # (a criar) Kotlin: alarmes, reboot, foreground service, widget, biometria, servidor local
    teko-native-ios/           # (a criar) Swift: notificações, WidgetKit, Keychain, biometria
  backend/                     # futuro (v0.2): API/sync/login — não faz parte do MVP
  spikes/                      # provas técnicas descartáveis
  docs/                        # requisitos, backlog, planejamento, arquitetura e design
  prototype/                   # protótipo navegável (HTML/CSS/JS)
```

### Responsabilidades

- **`apps/mobile`**
  - telas, navegação, temas, listas, Kanban, detalhe de tarefa;
  - configurações, filtros, busca, ações em lote;
  - integração com banco local e módulos nativos;
  - agendamento e reagendamento de lembretes via domínio.

- **`packages/core`**
  - regras independentes de UI e de plataforma;
  - modelos, prioridades, seções, filtros, ordenação, recorrência, validações e regras de backup;
  - deve permanecer portável para web e futuros clientes.

- **`packages/api-contract`**
  - contrato único para o transporte local (celular como host) e o futuro backend/sync;
  - DTOs, schemas de validação e versionamento do contrato.

- **Módulos nativos**
  - somente o que não existe de forma confiável em JavaScript/Expo;
  - superfície mínima e bem tipada para o TypeScript;
  - sem regras de UI.

---

## 4. Camadas do app mobile

```text
UI (React Native + Expo Router)
        ↓
Features / ViewModels / hooks
        ↓
Core (domínio + casos de uso)
        ↓
Repositories / Data sources
   ├── SQLite criptografado + anexos locais
   ├── Preferências (DataStore/armazenamento seguro)
   └── Serviços nativos (Kotlin/Swift)
```

Princípios:

- **Local-first:** o app funciona 100% offline e sem conta.
- **Domínio separado da UI e do Android/iOS:** regras em TypeScript puro em `packages/core`.
- **Repositórios como fronteira:** trocar SQLite, transporte local ou futuro sync sem reescrever telas.
- **Serviços nativos por trás de interfaces:** alarmes, widgets, background e biometria são chamados por contrato, não espalhados pela UI.
- **Sem escrita direta no banco pelo painel web:** toda alteração passa pelo domínio do app, incluindo reagendamento de lembretes.

---

## 5. Recursos nativos e módulos

### 5.1 Android (Kotlin)

- **Alarmes exatos e lembretes:** `AlarmManager`, permissões de alarme exato, `BroadcastReceiver` de reboot e reagendamento.
- **Notificações:** canais, ações (concluir, adiar, soneca, abrir), notificação persistente de progresso.
- **Foreground service:** Pomodoro/cronômetro, Constant Reminder e, opcionalmente, hospedagem do painel local.
- **Widgets:** Glance/RemoteViews com ações interativas.
- **Segurança:** Android Keystore, BiometricPrompt, banco criptografado.
- **Servidor local (opcional):** módulo Kotlin em foreground service expondo API local autenticada.
- **Compartilhamento/backup:** SAF (Storage Access Framework) para exportar/importar arquivos.

### 5.2 iOS (Swift)

- Notificações locais e ações;
- WidgetKit;
- Keychain e biometria;
- limitações de execução em segundo plano, timers e Live Activities;
- sem hospedagem local persistente do painel web.

### 5.3 Expo

- Usar **Expo SDK** para o que for estável e suportado;
- usar **Expo Modules API / config plugins** para módulos Kotlin/Swift próprios;
- usar **Development Build** (`expo-dev-client`) e `expo prebuild` quando necessário;
- **Expo Go não é suficiente** para validar alarmes exatos, widgets, foreground service ou servidor local.

---

## 6. Painel web local (plus opcional)

### 6.1 Escopo inicial

O painel web serve para **organizar tarefas pelo computador**. Escopo inicial proposto:

- visão de tarefas, listas e seções;
- criar/editar tarefa (título, notas, data, prioridade, tags, lista/seção);
- concluir/reabrir, mover entre listas/seções e excluir;
- busca e filtros básicos;
- atualização em tempo real ou polling curto.

Fora do escopo inicial do painel: hábitos, foco, widgets, configurações avançadas e backup.

### 6.2 Funcionamento

1. Usuário ativa **“Painel local”** nas configurações do app Android.
2. App inicia um **foreground service** com notificação persistente.
3. App sobe um servidor HTTP/HTTPS local em uma porta definida.
4. Computador e celular precisam estar na mesma rede Wi-Fi.
5. Usuário escaneia um **QR Code** com URL e token de pareamento.
6. Navegador abre o painel web (SPA estática servida pelo celular ou carregada localmente) e conversa com a API local.
7. Usuário pode encerrar o painel no app ou por timeout; dispositivos pareados podem ser revogados.

### 6.3 Segurança mínima

- nunca expor SQLite diretamente;
- exigir pareamento e token de sessão;
- permitir revogar dispositivos;
- limitar a interface de rede local;
- avaliar HTTPS local/certificado e política de aviso do navegador em spike;
- exigir app desbloqueado para parear novo dispositivo;
- registrar/limitar tentativas de acesso;
- se houver bloqueio por biometria/PIN, definir se o painel exige sessão desbloqueada.

### 6.4 Limitações assumidas

- só funciona com o celular ligado, com o app ativo em foreground service e na mesma rede;
- não funciona em redes com isolamento de clientes;
- não funciona remotamente sem backend/relay;
- no iOS não haverá host local persistente;
- consumo de bateria e políticas de fabricantes precisam ser monitorados;
- escrita pelo painel precisa passar pelo domínio para manter lembretes e dados consistentes.

---

## 7. API e sync

O contrato em `packages/api-contract` deve servir tanto para o servidor local quanto para o futuro backend/sync.

- **MVP:** transporte local no Android (opcional); mobile continua sendo a fonte da verdade.
- **v0.2:** definir backend, autenticação e sincronização (resolução de conflitos, versionamento, backup na nuvem).
- **Web futura:** o mesmo painel React pode conversar com o transporte local ou com a API na nuvem, conforme o modo escolhido.

Decisões ainda pendentes:
- provedor/tecnologia do backend;
- método de login;
- modelo de sincronização e conflitos;
- biblioteca de banco local e implementação SQLCipher;
- biblioteca de estado/navegação/testes;
- estratégia de atualizações (EAS Update ou builds próprios);
- estratégia de TLS/pareamento do servidor local.

---

## 8. Alternativas consideradas

### Kotlin + Jetpack Compose nativo
- **Prós:** melhor integração nativa Android, menor risco em alarmes/widgets/foreground.
- **Contras:** maior custo para iOS em 6–12 meses; UI Android não é reaproveitada no iOS; web continuaria separada.
- **Motivo para não escolher agora:** prazo de iOS e equipe nova tornam o custo de duas bases mobile maior.

### Kotlin Multiplatform + Compose Multiplatform
- **Prós:** compartilha lógica e UI entre Android e iOS; excelente para servidor local Android reutilizando domínio Kotlin.
- **Contras:** maior complexidade de setup e aprendizado (Kotlin, Gradle/KMP, Xcode/Swift, CMP); ecossistema menor para equipe iniciante.
- **Motivo para não escolher agora:** React Native + Expo oferece caminho mais direto para uma equipe nova, com iOS em 6–12 meses e web em React/TypeScript. Pode ser reavaliado se o painel local e a profundidade nativa Android/iOS se tornarem prioridade central.

### Flutter
- **Prós:** boa consistência visual e produtividade mobile.
- **Contras:** Dart é uma stack separada do painel web; recursos nativos críticos continuam exigindo plugins/código nativo; web complementar não se beneficia da mesma linguagem.
- **Motivo para não escolher:** menor sinergia com o painel web e sem vantagem clara sobre React Native para o perfil da equipe.

---

## 9. Consequências e riscos

### Consequências positivas
- uma base principal (TypeScript/React) para Android, iOS e web;
- iOS viável em 6–12 meses;
- domínio e contratos desacoplados de plataforma;
- servidor local opcional sem exigir backend no MVP.

### Riscos a validar em spikes
1. **Alarmes exatos + reboot + otimização de bateria** em Android 8+ e fabricantes diferentes.
2. **Foreground service** para Pomodoro/Constant Reminder e servidor local sob restrições do Android 14+.
3. **Acesso do servidor local ao banco criptografado e ao domínio** com o app em segundo plano.
4. **Servidor local + HTTPS/pareamento** e funcionamento em redes domésticas reais.
5. **Widgets Android** via Expo Module/Glance e depois WidgetKit no iOS.
6. **SQLCipher + biometria + backup/restauração**.
7. **Compatibilidade iOS** de notificações, background e widgets.

### Decisão de escopo
O painel web local é um **plus**, não um requisito do núcleo mobile. Se o spike demonstrar custo alto, ele pode ser adiado ou simplificado sem bloquear o lançamento do app mobile.

---

## 10. Próximos passos

1. Validar os spikes técnicos na ordem de risco.
2. Reestimar histórias e habilitadores em SP com a stack definida.
3. Detalhar o contrato de API local em `packages/api-contract`.
4. Definir bibliotecas de banco, estado, navegação e testes após os spikes.
5. Escolher backend/login/sync apenas quando a v0.2 entrar no planejamento.
6. Implementar primeiro o núcleo mobile; painel local entra como entrega opcional posterior.
