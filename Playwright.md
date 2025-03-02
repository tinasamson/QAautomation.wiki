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
Were playwright.config.js is your test runner/configuration for your entire test project.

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
All test files have .spec.js extension 
