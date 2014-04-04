# Tester Responsibility
Creates Regression tests and detailed user stories as Selenium Tests.
* Selenium IDE generates test cases by recording your actions on the website
* Export Test Case As..  Python 2 / unittest / WebDriver
* Save to the Github folder / SpreadModel / SeleniumTests
* Use Github for Windows to make a new commit of one or more files
* Syncrhonize with production-testing branch

# Failing Tests
* Create a normal test (as above) that goes through the action that should not pass and records how to replicate this action
* Add "Failing Test: " to your commit message (as above)
* Go to SpreadModel github page and create an Issue on Tracker and reference the commit SHA from Github in your Issue comment


# Developer Responsibility
* Make compatible with Python3
* For any tests with Issues creating, alter the tests so that they fail if the product is behaving incorrectly  (assertFalse)  (assertRaises).
* Run the Selenium test suite regularly before committing to Production branch.

