= Testing

1. To run test open the Busdrive directory in the Terminal
2. type: npm install #to install all the necessary directories.
3. type: karma start karma.conf.js

Problems: Unknown error.


=Travis CI

Travis CI (https://travis-ci.org/) is an open source system to run your written test automatically every time someone commits changes to a branch or the master repository. For this only go to the Homepage of Travis CI an log in with your Github account. Through the Travis file in our Project the system knows what to install and what to do to run the tests.

**Hilfe wird benötigt bei error message beseitigung in travi-ci.org und bei den Unit Test coding.**

=Karma

Karma (https://karma-runner.github.io) is an open source test runner which runs predefined JavaScript tests inside a browser (in our case PhantomJS). Thereby it works with almost every testing framework (e.g. Jasmine). It also preprocesses the tests so they can run inside of the browser correctly.

**Hilfe wird beim Beseitigen von Error Nachrichten benötigt, die unter anderem durch fehlende Typings der App entstehen**

=Jasmine

Jasmine (http://jasmine.github.io/) is a framework for behavior-driven JavaScript testing.
Here (http://jasmine.github.io/edge/introduction.html) you can find an introduction on how to write tests (called 'specs') with Jasmine. Every spec should contain one `describe` and at least one `it` to define a test case.  
The files should be named like this: `*Spec.ts`  
They should be in: `BusDriveApp/test/**/`

**Unit Tests müssen noch geschrieben werden.**

