# Planejamento Sprint 1

**Data de Início**: 22/09/2020

**Data de Término**: 06/10/2020

**Duração**: 14 dias

## Equipes:
**Equipe 01**:
- Eduardo Limas
- Lucas Midlhey
- Rodrigo Dadamos
- Youssef Muhamad

**Equipe 02**:
- Daniel Maike
- Fernando Aguilar
- Vitor Leal

### Tarefas da Sprint

|Tarefas|Label|Equipe|
|--|--|--|
| [Inline image data is displayed in web client, but not in mobile client](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2025) | good first issue, bug | Equipe 01|
| [App does not prompt user to enter password for password protected channels](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2258) | improvement, good first issue, help wanted | Equipe 02|

-------


# Resultado Sprint 1

### Equipe 01

| Tarefas | Descrição |
|:-------:|:--:|
| **Issue** | [Inline image data is displayed in web client, but not in mobile client](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2025) |
| **PR** | [[FIX] Display inline image](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2527) |
| **Solução** | Fixemos uma regex que desse match no primeiro link de imagem que encontrasse na mensagem e a renderizamos utilizando o component de attachment |
| **Status** | Em review |

### Equipe 02

| Tarefas | Descrição |
|:-------:|--|
| **Issue** | [App does not prompt user to enter password for password protected channels #2258](https://github.com/RocketChat/Rocket.Chat.ReactNative/issues/2258) |
| **PR** | [App does not prompt user to enter password for password protected channels #2514](https://github.com/RocketChat/Rocket.Chat.ReactNative/pull/2514) |
| **Solução** | Criação de uma entrada para inserção de senha quando o canal está protegido por senha e criação de um status em RoomView para armazenar o atributo joinCode descrito na documentação (https://docs.rocket.chat/api/rest-api/methods/channels/join ) para enviar na postagem quando o canal estiver protegido por senha. |
| **Status** | O PR foi feito com a solução, houveram algumas sugestões no PR e foram acatadas, os conflitos foram solucionados e está esperando o review |

## Justificativas Dívidas
