# Planejamento Sprint 4

## Equipes:
**Equipe 01:**
- Vitor Leal
- Rodrigo Dadamos

**Equipe 02:**
- Youssef Muhamad
- Rogério Júnior

**Equipe 03:**
- Eduardo Limas
- Lucas Midlhey

**Equipe 04:**
- Fernando Aguilar
- Daniel Maike


### Tarefas da Sprint

|Issue|Equipe|
|--|--|
| Refatorar [[FIX] Replies don't render images](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2564) | Equipe 01|
| [Wrong styling on E2E banner](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2629) | Equipe 02 |
| [Add "New message" text to notifications when "Show Message" is set to false](https://github.com/RocketChat/Rocket.Chat/issues/10364) | Equipe 02 |
| Refatorar [[NEW] Start app on Startup (Android)](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2587) | Equipe 03|
| Refatorar [[IMPROVEMENT] Respect delete-own-message permission ](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2551) | Equipe 03|
| Criar testes para [[FIX] App does not prompt user to enter password for password protected channels](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2514) | Equipe 04|
-------

# Resultados da Sprint 04

O [PR do Quick Actions](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2552) não foi mais atualizado devido ao não entendimento completo para recuperar as ultimas salas do usuário(requisito necessário para finalizar a issue), e a priorização de outras issues do server.

### Equipe 01

| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [[FIX] Replies don't render images](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/704) |
| **PR** | [[FIX] Replies don't render images](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2564) |
| **Solução** | Refatorar componente de imagens, attachments e reply |
| **Status** | Review |

### Equipe 02

| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [Wrong styling on E2E banner](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2629) |
| **PR** | [[FIX] Wrong styling on E2E banner](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2631) |
| **Solução** | - |
| **Status** | Review |

| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [Add "New message" text to notifications when "Show Message" is set to false](https://github.com/RocketChat/Rocket.Chat/issues/10364) |
| **PR** | [[FIX] Add fallback message when show notification content is disabled](https://github.com/RocketChat/Rocket.Chat/pull/19516) |
| **Solução** | Foi necessário confirar o FCM para testar o PR |
| **Status** | Review |

### Equipe 03
| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [Start app on Startup (Android)](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2121) |
| **PR** | [Start app on Startup (Android)](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2587) |
| **Solução** | - |
| **Status** | Review |

| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [insert delete-own-message permission](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/1276) |
| **PR** | [Respect delete-own-message permission](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2551) |
| **Solução** | - |
| **Status** | Review |

### Equipe 04
| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [App does not prompt user to enter password for password protected channels #2258](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2258) |
| **PR** | [App does not prompt user to enter password for password protected channels #2514](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2514) |
| **Solução** | A issue havia sido feita na sprint 1 e para essa sprint foram iniciados os testes E2E solicitados |
| **Status** | Testes em andamento |