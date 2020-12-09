# Planejamento Sprint 5

Sprint com equipes individuais, em que cada um deve focar em aplicar princípios de S.O.L.I.D e Clean Code.

Fizemos todas nossas alterações em nosso fork, criando um PR para cada feito dos membros da equipe sem a necessidade de uma Issue específica.

Para melhor rastrearmos pontos críticos a equipe planejou utilizar o Codacy instrumentado no Rocket.Chat.ReactNative (https://app.codacy.com/manual/RocketChat/Rocket.Chat.ReactNative/dashboard?branch=develop), porém com o andamento da sprint foi percebido que muitos arquivos estavam desatualizados.

Com isso, configuramos o nosso fork com o SonarCloud, disponibilizado em (https://sonarcloud.io/dashboard?id=gces-rocket-chat_Rocket.Chat.ReactNative). Esse serviço contribuiu para a equipe melhor rastrear pontos de melhorias.

O SonarCloud é um serviço em nuvem oferecido pela SonarSource e baseado no SonarQube. O SonarQube é uma plataforma open source amplamente adotada para inspecionar continuamente a qualidade do código-fonte e detectar bugs, vulnerabilidades e "code smells" em mais de 20 linguagens de programação.
O SonarCloud lê métricas do código fonte da aplicação enviadas para o serviço para montar um painel para expor as métricas daquele código e através de um mínimo aceitável (Quality Gates) ele te diz onde estão possíveis bugs, "code smells" e outras variáveis.

### Tarefas da Sprint

|Proposta|Autor|
|--|--|
| Refatorar /lib/rocketchat.js trecho utilizado referente a `rooms`  | [Lucas Midlhey](https://github.com/lucasmidlhey)|
| Configuração do SonarCloud, aplicação de clean code focado em evitar duplicações e distribuição de responsabilidades para aplicação do princípio Single Responsibility Principle | [Daniel Maike](https://github.com/DanMke)|
| Refatorar rocketchat.js na parte referente à login e permissões  | [Vitor Leal](https://github.com/vitorl-s)|
| Refatorar o código resposável pela inicialização da criptografia E2E, melhorando a legibilidade do arquivo e removendo os comentários que se tornaram desnecessários  | [Youssef Muhamad](https://github.com/youssef-md) |

-------

# Resultados da Sprint 05

| Autor | PR | Resultados |
|:-------:|--|--|
| [Lucas Midlhey](https://github.com/lucasmidlhey) | [Refact lib](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/2) | Os metodos subscribeRooms e unsubscribeRooms em /lib/rocketchat nao atendiam o primeiro principio do S.O.L.I.D, sendo assim necessário criar um novo arquivo para esta classe atender apenas uma unica responsabilidade. |
| [Daniel Maike](https://github.com/DanMke) | [Refactor - Clean Code and S.O.L.I.D](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/4) | Foi feita a configuração do SonarCloud para o nosso fork, aplicação de clean-code focado em evitar duplicações de arquivos indicados no SonarQube e distribuição de responsabilidades para aplicação do princípio Single Responsibility Principle   em módulos do arquivo principal do fluxo do rocketchat |
| [Eduardo Lima](https://github.com/eduardolimr) | [Refactor connections](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/3) | Os métodos relacionados a lidar com a conexão do usuário também estavam sob responsabilidade pelo /lib/rocketchat.js, ferindo o conceito S do S.O.L.I.D sendo criada uma classe adicional para suprir. |
| [Rogerio Junior](https://github.com/rogerioo)| [Refactor/good practices (Clean Code e SOLID)](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/7)| <ul> <li> Refatoração do componente [InsideStackNavigator](https://github.com/RocketChat/Rocket.Chat.ReactNative/blob/develop/app/stacks/InsideStack.js) que tem a definição de outros componentes no mesmo arquivo resultando em um código de **400 linhas**. Tendo isso, esses componentes foram modularizados nos seus próprios arquivos e com suas respectivas dependências. Eles são importados nos componentes que os utilizam e mantêm o princípio da *Single Responsibility* do **SOLID**. O código agora tem um total de **75 linhas**</li> <li>Para aplicação de **Clean Code** foi feito a refatoração do arquivo [state.js](https://github.com/RocketChat/Rocket.Chat.ReactNative/blob/48b53e852ac35a4b0eded5d75ee24166d06c236d/app/sagas/state.js) que possui trecho de código duplicado, acusado pelo codacy da própria RocketChat. Para solucionar o problema foi feito uma função genérica com um argumento que define qual vai ser o escopo de funcionamento</li> </ul> |
| [Vitor Leal](https://github.com/vitorl-s) | [Refactor permission and login](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/1) | Os métodos relacionados a lidar com login e permissões do usuário também estavam sob responsabilidade do arquivo rocketchat.js, ferindo o conceito S do S.O.L.I.D sendo criada uma classe adicional para suprir. | 
|[Youssef Muhamad](https://github.com/youssef-md) | [Improve encryption readability](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/6) |Aplicando o principio do S do SOLID quebrei toda a lógica da inicialização da criptografia E2E, que possuia muitos comentarios, em funções menores e autoexplicativas (aplicando o Clean Code) |
| Fernando Aguilar |  [Refact solid](https://github.com/gces-rocket-chat/Rocket.Chat.ReactNative/pull/8)| - |