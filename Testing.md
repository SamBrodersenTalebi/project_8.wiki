# Jasmine

## Setup 
This project uses Jasmine as the testing framework. 
You run Jasmine by downloading it from github (https://github.com/jasmine/jasmine)

After downloading jasmine run npm install in order to install the requisite Jasmine materials.

## Running the tests
All of the test are within the ControllerSpec.js file. 

If you want to run the tests then open SpecRunner.html file in a browser.

## Added tests 
There have been written nine tests to the existing tests within the ControllerSpec.js file.

Before each of the describe blocks this code will run:
![image](https://user-images.githubusercontent.com/44803892/72716052-dd65c900-3b71-11ea-8d99-3ca0d4f2908e.png)
This will setup the view and model that will be passed into the controller. 
**Specs:**
1. _"should show entries on start-up"_: In this case we expect the todo to be defined and that view.render have been called with showEntries with the passed in todo. 
2. _"should show active entries"_: Expect todo to be defined with a title and a completed property set to false(as it is active). Lastly I expect view.render to have been called with setFilter(active).
3._"should show completed entries"_: This test is identical to test spec 2 however pass in completed to setFilter and set the completed property to true.
4.

## Work pattern
In this project I used the Test-driven development (TDD) approach. Main idea is that you write code then test it and check what error popped up. Lastly you fix that error. Repeat this cycle until all tests have passed. One other thing I did was to check if all tests failed when they should. This is done by passing the wrong arguments to the functions.



Jasmine as testing framework.
START: how to run the tests
Describe the testing framework
What are covered (what things have been tested for).
Make note of process (explain the test) for example why I use that function how was it called why I pass that parameter etc.
