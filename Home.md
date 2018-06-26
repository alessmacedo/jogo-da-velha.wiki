## 1 AngularJS
AngularJS é um framework em javascript, de código aberto e que é mantido pelo Google. Seu objetivo é aumentar aplicativos que podem ser acessados por um navegador web e tem como padrão o MVVM (Model-View-View-Model), em um esforço para facilitar tanto o desenvolvimento quanto o teste dos aplicativos.

O framework AngularJS funciona através da leitura de páginas HTML, que tem embutido nelas atributos adicionais personalizados em suas tags. Angular interpreta esses atributos como as diretivas para ligar partes de entrada ou saída de página para um modelo que é representado por variáveis em padrão ​​javaScript. Os valores dessas variáveis ​​javaScript podem ser configurados manualmente no código ou recuperado a partir de recursos JSON estáticos ou dinâmicos.

O Angular JS disponibiliza recursos cmpletos para facilitar a criação de um aplicativo CRUD: 
- Vinculação de dados, 
- Diretrizes básicas de modelos, 
- Validação de formulários, 
- Roteamento, 
- Romponentes reutilizáveis 
- Injeção de dependência.

Angular segue o padrão MVC da engenharia de Software e encoraja o baixo acoplamento entre apresentação, dados e componentes lógicos.

## 1.2 Motivação AngularJS
O AngularJS surgiu a partir da necessidade de evolução dos frameworks de Javascript. O Javascript é uma linguagem de programação web frontend, isso é, programação ligada à interface com o usuário.

Não é o primeiro framework popular que surgiu  neste sentido. Muitos outros são utilizados por desenvolvedores, a exemplo do jQuery, que é uma biblioteca que facilita o controle de elementos de uma página HTML, também chamado de DOM. Outros exemplos de frameworks de Javascript: Javascript MVC, Backbone.js, Knockout.

Com o passar dos anos, tornou-se tendência que linguagem que é executada no lado do cliente (navegador) pudesse também ser executada no lado do servidor, gerando a plataforma NODE.JS (um interpretador de código JavaScript), hoje em dia mundialmente conhecida e utilizada.

## 2 Vantagens e Desvantagens

### 2.1 Vantagens:
- Produtividade: desenvolvido para que necessite de menos código possível.
- Foco no que importa: Angular é relativo a lógica de negócio, graças a estrutura direta e objetiva.
- Fácil entendimento: é extremamente declarativo, sendo fácil entender o funcionamento das aplicações apenas lendo o HTML.
- Componentização: Angular JS pode ser estilizado facilmente usando HTML e CSS, de forma independente de regra de negócio 
  ou da lógica de comportamento da tela.
- Testes Unitários: Criar e manter testes unitários para AngularJS é relativamente simples.

## 2.2 Desvantagens:
- Não é a solução para todos os seus problemas
- Aplicações que deve oferecer suporte a browsers desatualizados (IE 7,8), não devem utilizar Angular.
- Ele é Flexível, e quando este elemento não esta acompanhando de uma padrão de organização previamente estabelecido, a 
  flexibilidade se torna bagunça, e mais dor de cabeça.
- O Angular compila todos os elementos do HTML antes de mostra-los no browser, exatamente tudo na aplicação é compilado, 
  data-binding, directivas, etc… isso pode impactar no tempo de carregamento e no browser utilizado.

## 3 Instalação e Configuração
### 3.1 Visual Studio Code
O Visual Studio Code é um editor de código-fonte desenvolvido pela Microsoft para Windows, Linux e macOS. Ele inclui suporte para depuração, controle Git incorporado, realce de sintaxe, complementação inteligente de código, snippets e refatoração de código. Ele também é customizável, fazendo com que os usuários possam mudar o tema do editor, teclas de atalho e preferências.
Download: https://code.visualstudio.com/

### 3.2 NodeJS
O Node.js é um interpretador de código JavaScript com o código aberto, focado em migrar o Javascript do lado do cliente para servidores. Seu objetivo é ajudar programadores na criação de aplicações de alta escalabilidade, com códigos capazes de manipular dezenas de milhares de conexões simultâneas, numa única máquina física.
Download: https://nodejs.org/en/

### 3.3 AngularCLI
Para utilizar o Angular CLI é realizar a sua instalação e, para tal, é necessário ter o Node.JS instalado.
Com o Node.JS instalado, temos à disposição o comando npm, necessário para instalar o Angular CLI. Neste ponto, será preciso abrir o terminal do seu sistema operacional e digitar a instrução:

- npm install -g "arroba"angular/cli

Essa instrução, normalmente, requer um bom tempo para que seja concluída, pois diversas bibliotecas do Node.JS serão obtidas através da internet. Concluída a instalação, o Angular CLI está à nossa disposição através do comando ng, que é um programa para ser executado a partir da linha de comando e para o qual podemos passar diversos parâmetros. É dessa forma que criamos um novo projeto em Angular, criamos artefatos, realizamos o build do projeto, entre outras opções.

### Canal
https://www.youtube.com/channel/UCv8vVstERQ5q6c7HeMZKlxQ/videos?disable_polymer=1

### Canal2 https://www.youtube.com/channel/UCXxhzN7wIzEQ6X2J1D1so2g