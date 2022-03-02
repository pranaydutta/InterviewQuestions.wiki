*  Angular supports unit testing and end to end testing.
* Angular has native supports jasmine ,karma and protarctor framework
* We can also use of any other framework of our choice like mocha.
* We write our unit test in jasmine framework.
* We ran our unit test in karma framework.
* For E2E- we use protarctor framework
   -the protarctor framework written in top of webdriver.
* Angular cli has build in command that can help us do unit testing as well as E2E testing.
* Understand the difference between unit testing and e2e testing.

Two Type Of Testing:
==========================
1. Unit Tests: .spec.ts
2. End to end Tests: .e2e-spec.ts
 -Whenever you see a file with .spec.ts it means this unit test script.
 - Whenever you see file inside e2e folder, it means this is End to end test scripts
 - This is the folder where you will see all your end to end test script
 - e2e-spec.ts

 - All of our end to end test scripts should be inside the e2e folder.
 - Unit test can be any folder - in respective folder
 - The best practice the unit test keep inside the where your code is.
 - We will need configuration for running our test.
   -  karma config file --> /src/karma.config.js
   - Protractor Config file -->protractor.conf.js
   -  We can make configuration changes for unit tests and e2e tests.
  - We can to a lot of thing w r t to testing.
    - code coverage reports.
    - configuring ports.
    - configuring test skip
    - which one to execute etc.
 - We can test any and all aspect of angular application.
    - the purpose of test to test our application logic not angular framework.
 - We can extend our angular application to work and test with other frameworks
    -mocha
    -cucumber
  - coverage
   -All the test report and code coverage details are captured in this folder.


Main.ts:
=========
 - This is the starting point of Angular application.
 - Appmodule is default bootstrap module.
 - This is not bootstrap css framwork
 - Here is the bootstrap which module to laod first  when our app starts.
 - We can configure which module to start when our app loads.
 - Using platfarmBrowserDynamic we start and let angular know which module to load.
 -

Test.ts:
 - Is the file where we write unit test for mail.ts


--we configure test config in Angular.json



-- The test can be components, service, pipe, directives etc


Unit Test:
 - to run test  we use "ng test"
 - default port is 9876

Commonly uses options:
 --browsers=browser
 --code-coverage
 --karmaConfig=karmaConfig
 --main=main
 --configuration=configuration
 -progress=true|false


 


 - 

   - 

 
