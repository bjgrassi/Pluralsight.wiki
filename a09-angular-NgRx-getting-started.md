_Texto:_ https://github.com/DeborahK/Angular-NgRx-GettingStarted

_Vídeo:_ **Introduction : Getting the Most from This Course**
***

Store
- Single container for application state; 
- organize application state by feature; 
- Name the feature slice with the feature name; Initialize the store;

Actions
- Represents an event that changes the state of the application

Reducer
- Responds to dispatched actions;
- Replaces the state tree with the new state;
- Spread the state as needed

Dispatching an Action
- Often done in response to a user action or an operation

Subscribing to the Store
- Often done in the ngOnInit lifecycle hook;
- Receives notifications when the state changes

**First Look at NgRx : Checklists and Summary**
***

Install browser Redux DevTools extension

Install the package -> `ng add @ngrx/store-devtools`

Initialize @ngrx/store-devtools module

**Developer Tools and Debugging : Installing the Tools**
***

![Immutable vs Mutable Array Methods](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a09-angular-NgRx-getting-started/src/assets/wiki/01.PNG)

**Performing Update Operations: Processing the Success and Fail Actions**
***

![State Path](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a09-angular-NgRx-getting-started/src/assets/wiki/02.PNG)

**Final Words: Recap**
