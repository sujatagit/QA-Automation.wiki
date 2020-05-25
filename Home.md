Welcome to the QA-Automation wiki!

Basic Structure and Framework Information
Protractor - Selenium - Chai - Cucumber framework
Repo for all core and non GTE specific testing artifacts is gte-e2e (https://github.build.ge.com/FSMP/gte-e2e)
    Setup of the e2e Framework
$ git clone (repos)
$ cd e2e
$ npm install
If the final step to download ChromeDriver, Selenium, and GeckoDriver fails, try running $ npm run postinstall
You're ready to run the tests!


Setup & Running GTE web application locally
In order to get started, you will need to make sure that you have some development tools installed

Node, v6.0.0 or higher
npm, to update npm to the latest, run this command:
$ npm install -g npm@latest
Bower, to install bower globally, run this command:
$ npm install -g bower
PowerSword, to install powersword globally, follow one of these options:
Option 1
$ npm install -g git://github.build.ge.com/nola-guilds/powersword.git
Option 2
$ git clone git@github.build.ge.com:dte/powersword.git
$ cd powersword
$ npm link


With all of the necessary pieces installed, you can go ahead and install global-time-entry on you machine. From a place where you like to run projects on your machine, run the following command:

$ power setup git@github.build.ge.com:FSMP/gte-config.git --dir gte
$ npm install
$ power dependencies
$ npm start
Run Tests
Navigate to the gte directory: $ cd ..
$ npm run e2e-update (Should only have to run this step the very first time you run the test)
Run: $
username: pw= url=dev tags="@" npm run e2e 



Watch the tests run!

