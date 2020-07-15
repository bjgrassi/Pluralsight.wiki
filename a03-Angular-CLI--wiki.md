`ng new my-dream-app`

`cd my-dream app`

`ng doc component` abre a página de components do angular.io

VÍDEO: **Overview: Test Driving the Angular CLI**
***

`ng -v` tbm verifica o SO da máquina

**Angular CLI Setup and Verification: Installing and Verifying the Angular CLI**

`npm list -g @angular/cli --depth=0` vai listar todas as dependências globais q se igualam ao nome no @

**Angular CLI Setup and Verification: Angular CLI Installation**

`ng new ngtest --skipt-install` instala somente os arquivos angular e **não roda o npm install**. Bem mais rápido e pode ser usado pra quando estiver sem internet

**Angular CLI Setup and Verification: Generating and Exploring a New App**

`c .`  Atalho pra abrir o VS Code com a pasta atual do terminal

**Angular CLI Setup and Verification: Generating and Exploring a New App**

_.editorconfig_ tem a configuração da quantidade de espaços de identação do angular

**Angular CLI Setup and Verification: Generating and Exploring a New App**

#extensions: Angular Essentials;

**Angular CLI Setup and Verification: Angular Extensions for VS Code**

cli.angular.io, angular.io, github/angular/angular-cli

**Angular CLI Setup and Verification: Angular CLI Resources**
***

#selector #prefix - O prefixo no seletor evita conflitos com palavras reservadas da programação

EX: `<app-div>` Ok; `<div>` Not ok. 

OBS: É possível mudar o valor default no angular.json, de _app_ pra outro prefixo. EX: <hey-algo>

`ng new --help ` dá pra ver os comandos, atalhos dos comandos e explicações

EX: ng new m-app --skip-tests --prefix acme --skip-install --style scss

**Generating a New Angular Application: Angular CLI JSON File**

`ng serve --help`

**Generating a New Angular Application: Common App Generation Flags**

![Linting](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/1-Generating-a-New-Angular-Application.PNG)

`ng lint my-app --help`

![Linting](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/2-Generating-a-New-Angular-Application.PNG)

`ng config --help`

Lint estilizou os erros para serem lidos de foma amigável

![Linting](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/3-Generating-a-New-Angular-Application.PNG)

`ng lint my-app --fix` corrige os erros da aplicação (teve exemplo no .ts)

**Generating a New Angular Application: Linting**
***

"The Angular CLI generates from blueprints" EX: `ng g c my-component`

**Generating Code from Blueprints: Blueprints**

![Component Blueprints and Options](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/4-Generating-Code-from-Blueprints.PNG)

**Generating Code from Blueprints: Component Blueprints and Options**

`ng g d test --flat false -d` Simula a adição de uma diretiva sem criar uma pasta. O `-d` é responsável por simular, evitando a alteração da aplicação

**Generating Code from Blueprints: Generating Directives**

`ng g p shared/my-pype -m other.module` Adiciona o pipe no módulo desejado. **Sempre bom usar o -d pra simular**

**Generating Code from Blueprints: Generating Pipes**

**"practice with `--dry-run` option"**. Seu atalho é o `-d`, mencionado anteriormente

**Generating Code from Blueprints: Configuration and Resources for Out-of-the-Box Blueprints**

Se escrever `a-path` num arquivo .ts e selecionar `a-route-path-eager` pelo intelicense, gera o código pra configurar o nome das rotas e o component

OBS: Tem que ter a extensão do começo salva no vs code

![Emmet Abreviation](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/5-Generating-Routing-Features.PNG)

Emmet Abreviation

**Generating Routing Features: Generating a New Routing App**

Examples for the core fundamentals of Angular: https://angular2-first-look.azurewebsites.net/

**Generating Routing Features: Generating a New Module with Routing**
***

![Exploring a Development Build](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/6-Building-and-Serving.PNG)

`npx webpack-bundle-analyzer dist/angular-routing/stats.json` Uma página que mostra como a aplicação está organizada. Tem muito mais pra estudar sobre os **tipos de building de produção**!

**Building and Serving: Exploring a Development Build and Its Bundles**

`ng build --help`

**Building and Serving: Production Builds**

`ng serve --port 9999 -o` Abre a aplicação na porta 9999

**Building and Serving: Exploring Angular Serving Options**
***

Esconder o terminal com `Command+J` no Mac

**Running Unit and End to End Tests: Executing Unit Tests**

![Running Unit and End to End Tests](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/7-Running-Unit%20and-End-to-End%20Tests.PNG)

**Running Unit and End to End Tests: CLI Testing Options**

![Running Unit and End to End Tests](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/8-Running-Unit%20and-End-to-End%20Tests.PNG)

**Running Unit and End to End Tests: Code Coverage**
***

![ng update](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a03-angular-cli--wiki/9-Tooling-Features.PNG)

`--dryRun` é ótimo pra verificar como ficará o resultado dos diretórios sem mexer na aplicação. É recomendado usar uma nova branch ou commitar todas as edições antes de atualizar

**Tooling Features: Updating Angular**


`ng g application inside-app` Cria um projeto dentro de um projeto

**Tooling Features: Workspaces**

Inteface do Angular CLI: angularconsole.com/

**Tooling Features: Angular Console**