# Goal:

Understand the individual components that make up a single front end to end automated tests.


## File Structure:

### Directories:

- features
- pages
- reports
- stepDefinitions
- support

### Files:

- environment.js
- package.json
- package-lock.json
- protractor.conf.js
- tsconfig.e2e.json
- tsconfig.json


A QA writing tests will primarily be working in the features, pages, and StepDefinitions directories.


## Creating the first test

Install VSCode to edit files: https://code.visualstudio.com/download
### Writing the .feature file

The first building block of any automated test suite is the feature files written in Gherkin.  These steps double as living documentation
of features for your product and acceptance criteria.  Let us take a peek at the login.feature file inside of the directory features:


```cucumber 
Feature: Logging into MyDashboard
   Feature Description: Logging in
   
@login
Scenario: User should be able to log in successfully on Web
    Given I am not logged in
    When I am on the MyDashboard login page
    And I can successfully login
    Then I should see the MyDashboard page
```

A Feature is a collection of Scenarios that describe with Steps the path a user may take to use the application.
Let's take sending an email in Gmail-  "Send an email" would count as the feature, with Scenarios "Compose new  email", "reply to existing email", "forward an existing email" for example.

Let's write a login Gherkin that applies to your project!

### Defining the Steps

The way Cucumber works with Protractor is each Step is tied to a Step Definition.
Let's take a peek at the file login.ts inside of the stepDefinitions folder:

```javascript
const userName = process.env.sso;
const password = process.env.pw;
this.Given(/^I am not logged in$/, (next) => {
    browser.get(browser.baseUrl).then(() => {
        next();
    });
});
```



```javascript
this.Then(/^I can successfully login$/, function (next) {
        const userNameLoc = loginPos.getUserNameField();
        const passwordLoc = loginPos.getPasswordField();
        const loginBtn = loginPos.getLoginBtn();
        const expectedError = `SSO and Password should be correct`;
        const expectedTimeout = 10000;
        const expectedConditions = ExpectedConditions.elementToBeClickable(loginBtn);


        browser.wait(expectedConditions, expectedTimeout, expectedError).then(() => {
            userNameLoc.sendKeys(userName);
            passwordLoc.sendKeys(password);
            loginBtn.click().then(() => next());
        });
    });
```

Above we are defining what the Gherkin statements "Given I am not logged in"  and "And I can successfully login" do.

When we run the command `Username pw=a33-Today url=https://mydashboard.gepower.com tags="@login" npm run e2e -- --dateReport`
we are passing the sso, password, and url to the test framework.  We can see these used in the code blocks above, via `process.env`.
In the the first code block, we see the browser called to navigate to the url provided in the command and then go to the next step.

The pattern for a  basic Step Definition is:
```javascript
this.Given(/^A Step that is in the feature file$/, (next) => { // matches the step in the feature file
    A_Function_you_want_to_run.then(() => { // whatever function you would like to execute, whether clicking, inputting data
        next(); //  next() is called when you are ready to end the Step
    });
});
```
Now in the second code block we have a slightly different pattern, that makes things a little more easier to read.
We start by setting up all the buttons, fields, or other elements on the web page that we want to do an action to or check.

`userNameLoc`, `passwordLoc` are pointing to locations on the page where those elements exist. We will examine how to define those in the next section. The error message we would like displayed if the Step fails is defined, as well as the timeout we want for that step. Finally we have the expectedConditions- we setup a page element that we would like to be interactable before we try to do actions on the page. In this case above, we are waiting for the `loginBtn` to be clickable.

Underneath these definitions we set up the browser to wait until the expectedConditions are true, and then send the username and password we provided in the command we had run, followed by clicking the login button.

### Defining the Page Object

So how does the step definition know where to find the elements it interacts with?
The answer can be found inside the pages directory, in the file login.po.ts:

```javascript
    static getLoginBtn(): ElementFinder {
        return element(by.className('login'));
    }
```
Whenever we have a new page element we want to interact with, the first step is to find that element in Chrome, right click it, and click inspect. The DevTools with highlight the code defining that element- We are looking for a unique identifier for that element. Great identifiers include id, class, name, css, buttonText. The list Protractor supports is here: https://www.protractortest.org/#/api?view=ProtractorBy

Above we have a function called getLoginBtn, which returns the element that matches the class name  "login".


###  In Closing / Miscellaneous tidbits

Above we examined the core parts of writing automated tests: Creating the feature files with Gherkin, linking the feature steps into javascript code that interacts with the web page, and then defining what page elements are being interacted with.

After running your first test, check out the reports directory to see your Cucumber Report!

Also, if you do not want the browser to open every time you run a test, you can add the  parameter `--headless` to the command, an example is in the Readme in this repository- The same test will run, but with headless Chrome!













