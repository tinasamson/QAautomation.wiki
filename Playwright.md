# 1. How to start: Instalation and execution
## 1.1 Instalation
Create the folder were you want to create your project and then run this command:

```
npm init playwright
```
It would install all the depencies you need and then it would be asked is you want to work with typescript or with javascript and other configuration questions.

Then playwright would create all the files and folders you need. The folder structure would be:
```
- test
  - example.spec.js
- package-lock.json
- package.json
- playwright.config.js
```
Were playwright.config.js is your configuration file for your entire test project.

## 1.2. Usefull commands:
For running the end-to-end tests:
```
npx playwright test
```
To start the interactive UI mode:
```
npx playwright test --ui
```
To run the tests only on desktop chrome:
```
npx playwright test --project=chromium
```
To run the tests in a specific file:
```
npx playwright test example
```
To run the tests in debug mode:
```
npx playwright test --debug
```
# 2. How to write your first test
All test files have .spec.js extension. In this test we have to import one module:
```
const {test} = requiere('@playwright/test');
```
These test are executed in playwright environment that launches the browser and provides a fresh page to each test.
So to start a new test, we create a test function that takes two arguments. The first one is your actual test case name and the second argument is the function and is were you will write the code.

```
test("Test example", function(){
//playwright code ->
});
```
## 2.1. Async Await 
Because javascript is asynchronous we use await so that every step is executed. When we use this we have to change the function to async function, like this:
```
test("Test example", async function(){
await();
});
```