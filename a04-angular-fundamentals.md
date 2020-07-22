***
# run npm server (Terminal 1) and npm start (Terminal 2)
***

_Texto:_ [jcoop.io/angular-practice-exercises/](jcoop.io/angular-practice-exercises/)

_Vídeo:_ **Getting Started with Angular: Practice Exercises**
***

Passando dados da filha pra mae

Child:

`HTML: <button (click)="handleClickMe()> Click me</button>`

`TS: @Output() eventClick = new EventEmitter()`

`handleClickMe() { this.eventClick.emit(this.event.name) }`

Parent:

`HTML: <div (eventClick)="handleEventClicked($event)" </div>`

`TS: handleEventClicked(data) { console.log(data)`

**Creating and Communicating Between Angular Components: Communicating with Parent Components Using @Output**
***

[BEM.com](BEM.com) [SMACSS.com](SMACSS.com)

**Creating and Communicating Between Angular Components: Exploring Angular's CSS Encapsulation**
***

Longhand: { provide: EventRouteActivator, useClass: EventRouteActivator }

Shorthand: EventRouteActivator

provide é o token que procura por algo no registro da injeção de dependência e useClass (pode ser outra propriedade) é o objeto criado pela instância (nesse exemplo seria a classe)

**Understanding Angular's Dependency Injection: The useClass Provider**
***

`npm run server` (Terminal 1)

`npm start` (Terminal 2)

**Communicating with the Server Using HTTP, Observables, and Rx: Preparing to Store Data on the Server**
***

![Isolated vs Integrated tests](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a04-angular-fundamentals/src/assets/wiki/1-Unit-Testing-Your-Angular-Code.PNG)

**Unit Testing Your Angular Code: Introduction**
***

Lazy-loading: Carregamento sob demanda; quando o usuário faz requisição.

Angular tem configuração pra habilitar o carregamento de todos os módulos automaticamente:

App.module:

`RouterModule.forRoot(appRoutes, {preloadingStategy: PreloadAllModules})`

**Taking an Angular App to Production: Optimistic Bundle Downloading**