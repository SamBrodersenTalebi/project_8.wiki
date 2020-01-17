# Model view controller
It is a software design pattern that is used to develop user interfaces. It is split up to three elements. The main idea is that each section of the code has a specific purpose. 

**Model**:
* It directly manages the data, logic and rules of the application.
* Receives user input from the controller

**View**:
* Presents the model in a format 

**Controller**:
* Receives input and converts it to commands for the model/view.
* Ties together the model and view

## Model.js
Defines what a task is and what a list is. Both of these are the main components of the todo app.

### Prototypes:
* Create: creates a new item with a title and saves it in the storage object
* Read: Finds and returns a model in storage. If no query is given it will return everything. You pass in a string or a number.


Auto generate software documentation.
This document explains all the functions. 