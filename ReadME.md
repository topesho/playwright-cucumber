## PLAYWRIGHT CUCUMBER TEST 
[UDEMY COURSE](https://ibm-learning.udemy.com/course/master-playwright-docker-cucumber-jenkins/learn/lecture/44143832#overview)

- run npm init after creating a folder for the framework
`mkdir -p ~/.npm-global`
`npm config set prefix ~/.npm-global`
`nano ~/.zshrc`
- Press Ctrl + O
Press Enter
Press Ctrl + X

Install typescript - `npm install -g typescript`
Install ts-node - `npm install -g ts-node`

add the below to VS code JSON using cmd + shift + P and type JSON and save
 ######
 "code-runner.executorMap": {
    "typescript": "/Users/temitopeshodeinde/.npm-global/bin/ts-node"
    },
 ##### 

# Installing playwright 
 use cmd - `npm init playwright@latest`
 follow prompt with return button

# To run report - 
`npx playwright show-report`

# add extension playwright test for VS code
- Playwright Test for VSCode

# go to comand pallete 
type - Test install playwright to install browsers 

## Install cucumber
[Install Cucumber dependency](https://www.npmjs.com/package/@cucumber/cucumber)
`npm i @cucumber/cucumber`

## Install ts-node
[Install ts-node](https://www.npmjs.com/package/ts-node)
`npm i ts-node`

## create a cucumber.json
- add path to features and steps

## configure runner in package.json
"scripts": {
    "test":" cucumber-js  test"
  },

## Other cucumber config
But with the latest version of "@cucumber/cucumber" --> It will give error when executing the test.

The error it will throw is

`import { Given, When, Then } from "@cucumber/cucumber";`
SyntaxError: Cannot use import statement outside a module


To fix this error we need to create tsconfig.json file in the root folder and add following code

{
    "compilerOptions": {
      "module": "commonjs",
      "moduleResolution": "node"
    }
  }
This will fix the error.

## To add HTML report
- add a script value to cucumber.json `"format": ["html:test-result/report/cucumber-report.html"]`
## to add cucumber multiple html report
[cucumber-html-reporter](https://www.npmjs.com/package/multiple-cucumber-html-reporter)
`npm i -D multiple-cucumber-html-reporter`

- add `"json:test-result/report/cucumber-report.json"` under format in cucumber-json.

copy from [multiple-cucumber-html-reporter-thubgi](https://github.com/WasiqB/multiple-cucumber-html-reporter)
create a reportGenerate.ts file for cucumber-html-reporter to tranform json to html file. 
update the following
- jsonDir: "./test-result/report",
- reportPath: "./test-result/report",

# TO remove the folder and create a report folder install
- Install [rimraf]``(https://www.npmjs.com/package/rimraf)
`npm i rimraf`
-Install [mkdirp](https://www.npmjs.com/package/mkdirp)
`npm i mkdirp`
`npm i mkdirp rimraf --save-dev`

add script config to package.json for the reports to be automatically generated.

## to run test in parallel
add the below with number of browsers to be run in parallel to cucumber.json
    `"parallel": 2`

## Re running a failed test
- add  to cucumber.json 
`"rerun:@rerun.txt"`
- add a script to re run the failed test on package.json
- create another profile in cucumber.json and remove the path so it only runs the rerun.txt file

## Running tests
- use `npm run test`
- re run failed tests - `npm run test:failed`



=============================================================








# to run tests in parralle mode 
use - `npx playwright test --worker 3` (3 parrallel mode)

# to run a specific test spec 
use - `npx playwright test ./<filepath>`

* to run - specific spec files use `npx playwright test .tests/firstTest.spec.ts tests/secondTest.spec.ts`
or 
`npx playwright test firstTest secondTest`

## To run the test using the file name - you can use 
`npx playwright test -g 'second test'`

## Browser test run - use 
`npx playwright test --project=chromium -g'second test'`

## headless /headed
`npx playwright test --headed`
`npx playwright test --headless`

# To open and use automatic code gen - opens i browser and playwright inspector on a new window.
`npx playwright codegen`

## Open codegen in firefox or other browsers
`npx playwright codegen --browser firefox`

## automatically copy code form codgen
`npx playwright codegen -o ./tests/codegentest.spec.ts`

## use codegen in viewport
`npx playwright codegen --viewport-size=800, 600`

## use codegen in a specific device 
`npx playwright codegen --device="iPhone 11 Pro"`
`npx playwright codegen --help`

## Trace viewer
uses retries to re attempt the test in config.ts file
you can also add - timeout in the config file e.g. timeouts: 5*1000 (5sec)
default retry - 30 secs

url - trace.url.dev
`npx playwright show-trace <path to playwright zip folder>`

set trace through cmd
`npx playwright test --trace on`

## running tags-
- Update the playwrogjt config.ts file 
`grep: [new RegExp("@smoke")],`
`grep: [new RegExp("@smoke"), new RegExp("@regression")],`
to skip a particular test, use grepInvert
 `grepInvert: [new RegExp("@smoke"), new RegExp("@regression")],`

 ## Screenshot
 In config file - use 
 `screenshot:'off'`
 ![alt text](image.png)

 Video capture
 ![alt text](image-1.png)

 ## to read from csv -
 install - csv-parse package is a parser converting CSV text input into arrays or objects. It is part of the CSV project.
 `npm i csv-parse`

 ## Reporters in playwright
 ![alt text](image-2.png)

## Allure reports
- Prerequisite for Allure
- For Allure to work properly it requires Java to be installed and configured as environmental variable.

- Depends on your OS(Windows or Mac) follow below youtube video and complete the Java installation


* Windows -  [How to Install Java on Windows 10/11 \[ 2024 Update \] setup JAVA_HOME, JDK Installation](https://www.youtube.com/watch?v=jPwrWjEwtrw)

* Mac - How to [Install Java on Mac | Install Java JDK on macOS (2024)](https://www.youtube.com/watch?v=PQk9O03cukQ)

[Install Allure playwright] (https://www.npmjs.com/package/allure-playwright)
`npm i -D allure-playwright`

To retain html reports with allure- change the reporter values to a. list on playwright config.ts

`npx allure generate ./allure-results`
`npx allure open ./allure-report    `

# to generate allure reports automatically 
- Install [rimraf]``(https://www.npmjs.com/package/rimraf)
`npm i rimraf`
-Install [mkdirp](https://www.npmjs.com/package/mkdirp)
`npm i mkdirp`
`npm i mkdirp rimraf --save-dev`