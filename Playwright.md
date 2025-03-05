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
# 2. Structure of the tests
All test files have .spec.js extension. In this test we have to import one module:
```
const {test} = requiere('@playwright/test');
```
These tests are executed in playwright environment that launches the browser and provides a fresh page to each test.
So to start a new test, we create a test function that takes two arguments. The first one is your actual test case name and the second argument is the function and is were you will write the code. To only run one test case: _test.only()_

```
test("Test example", function(){
//playwright code ->
});
```

## 2.1. Async Await 
Because javascript is asynchronous we use await so that every step is executed. When we use this we have to change the function to async function, like this:
```
test("Test example", async function(){
await ;
});
```
**NOTE:** If the function does not have a name then it is an anonymous function, so instead of writing _function()_, you can write _()=>_

## 2.2. Configuration file
```
export default defineConfig({
  testDir: './tests',
  timeout: 40 * 1000,
  expect: {
    timeout: 40 * 1000,
  },
  use: {
    browserName: 'chromium',
    headless: true,
  },
});
```
**testDir:** the directory were your test are.  
**timeout:** The default is 30 seconds it is going to wait for a locator or component.  
**expect:** The timeout for assertion validations. The default is also 30 seconds.  
**use:** Is for the browser information.  
**use.headless: **The input can be true or false. False -> the browser would be invoked  

## 2.3. Browser context and page fixtures

Browser is a fixture that comes as default with playwright module and is globally available. To use it we have to send it as an parameter of your test function. To let the function know you are going to use playwright fixture we have to wrap between curly braces.

### 2.3.1. Browser context

**newContext():** To open one fresh and new instance of browser we are going to use the context method of the browser fixture.  
**newPage():** It create a new page inside your browser.  
**goto():** Navigate to the desired url.  
```
test("Test example", async ({browser})=>{
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto("www.example.com");
});
```

### 2.3.2. Page fixture
The page fixture can be send into the function as a parameter inside the curly braces:
```
test("Test example", async ({page})=>{
  await page.goto("www.example.com");
});
```

# 3. Assertions
To use expect we have to import it like this:
```
const {test, expect} = require('@playwright/test');
```
**expect(locator).toContainText('string'):** Validate that the text of a locator contains this string.  
**expect(locator).toBeChecked():** Ensures the [locator points to a checked input.  
**expect(locator).isChecked():** Returns whether the element is checked.  
**expect(value).toBeFalsy():** Ensures that value is false in a boolean context  
**expect(value).toBeTruthy():** Ensures that value is true in a boolean context  
**expect(locator).toHaveAttribute(name, options):** Ensures the locator points to an element with given attribute.  

## 3.1. Async await with assertions
When an action is happening inside the expect then we have to use await
```
expect(await page.locator(locator).isChecked()).toBeFalsy();
```

# 4. Basic methods

## 4.1. CSS selector
In playwright you can use CSS selector or xpath to identify an element.

```
await page.locator("#username")
```

**id:** tagname#id or #id  
**Class:** tagname.class or .class  
**CSS based attribute:** [attribute='value']  
**CSS traversing parent to child:** parenttagname >> childtagname  
**Locator based on text:** text=''  

## 4.2. Type into elements
**fill():** method is used to enter something in the edit boxes (type method is deprecated).  
**click():** method is used to click on a button.  
```
await page.locator("#username")fill("username");
await page.locator(".btn").click();
```
## 4.3. Locators with multiple elements
When a locator has multiple elements then we use:
**nth():** to select which element of the array you want (remember an array always starts with cero).  
**first():** to select the first element of the array.  
**last():** to select the last element of the array.  
```
await page.locator("div.block h4").first();
await page.locator("div.block h4").nth(1);
await page.locator("div.block h4").last();
```
### 4.3.1 Wait dynamicaly to load multiple elements
**waitForLoadState():** It will wait till it finish loading the domcontentloaded, load or the networkidle. For the networkidle, it will wait till the network come to idle state. This can be flaky.  
**waitFor():** It is going to wait for an element to load.  

```
await page.waitForLoadState("networkidle");
await page.locator("#btn").first().waitFor();
```
## 4.4. UI components
### 4.4.1. Dropdowns
```
const dropdown = page.locator(locator);
// Single selection matching the value or label
await dropdown.selectOption('blue');

// single selection matching the label
await dropdown.selectOption({ label: 'Blue' });

// multiple selection
await dropdown.selectOption(['red', 'green', 'blue']);
```
### 4.4.2. Radio buttons and checkboxes
```
await page.locator(locator).last().click();
```
To uncheck a checkbox we use:

```
await page.locator(locator).uncheck();
```