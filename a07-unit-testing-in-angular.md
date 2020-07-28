_Texto:_ Os códigos de testes end to end funcionam igual em qualquer framework

_Vídeo:_ **Course Introduction: Course Introduction**
***

O curso não vai falar de TDD (Test first vs test after)

https://github.com/joeeames/PSAngularUnitTestingCourse

**Course Introduction: The Demo Application**
***

End to End Testing
- Live running application
- Tests exercise live application

Unit Testing
- A single "unit" of code (unit entre aspas porque as vezes é mais que uma única classe)

Integration and Functional Testing
- More than a unit, less than the complete application

**Course Introduction: Testing Overview**
***

Mock é uma classe que parece com a classe real, mas nós controlamos o que ela faz. Utilizada pra falsificar serviços, para não precisarmos fazer requisição HTTP

**Course Introduction: Mocking**
***

Karma - Test Runner no browser

Jasmine/Mocha/Chai - Cria Mocks

**Course Introduction: Tools of Unit Testing with Angular**
***

Structuring Tests
- Arrange all necessary preconditions and inputs
- Act on the object or class under test
- Assert that the expected results have occured

**Course Introduction: Writing Good Unit Tests**
***

Deep integration tests -> testam os filhos dos components
HttpTestingController foi usado pra fazer requisições HTTP

**Deep Integration Tests: Summary**
***

Principles of testing:
Dont test the famework, test yout code

**Testing DOM Interaction and Routing Components: Testing with ActivatedRoute**
***

- Should prefer isolated tests; easy to perform
- To test template, use integration tests; only when needed; 
- prefer shallown than deep; deep only when is really needed

**Advanced Topics: Course Summary**