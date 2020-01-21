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

# Files
### App.js
Sets up a brand new Todo list.
new Todo(name: string)


**Parameters**
name (string) The name of your new to do list.

### Store.js
Creates a new client side storage object and will create an empty collection if no collection already exists.

new Store(name: string, callback: function)

#### Prototypes:
* **find(query, callback)**: Finds items based on a query given as a JS object
* **findAll(callback)**: Will retrieve all data from the collection
* **save(updateData, callback, id)**: Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties
* **remove(id, callback)**: Will remove an item from the Store based on its ID
* **drop(callback)**: Will drop all storage and start fresh

### Model.js
Defines what a task is and what a list is. Both of these are the main components of the todo app.

Creates a new Model instance and hooks up the storage.

new Model(storage: object)

#### Prototypes:
* **create(title, callback)**: creates a new item with a title and saves it in the storage object
* **read(query, callback)**: Finds and returns a model in storage. If no query is given it will return everything. You pass in a string or a number.
* **update(id, data, callback)**: Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.
* **remove(id, callback)**: Removes a model from storage
* **removeAll(callback)**: Will remove ALL data from storage.
* **getCount(callback)**: Returns a count of all todos.

### Template.js
Sets up defaults for all the Template methods such as a default template

new Template()

#### Prototypes:
* **show(data)**: Creates an <li> HTML string and returns it for placement in your app.
* **itemCounter(activeTodos)**: Displays a counter of how many to dos are left to complete
* **clearCompletedButton(completedTodos)**: Updates the text within the "Clear completed" button 

### View.js
The View code will define what the todos and lists looks like visually.
It has two simple entry points:
* bind(eventName, handler).Takes a todo application event and registers the handler.
* render(command, parameterObject). Renders the given command with the options

new View(template: any)

### Controller.js
The controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.

new Controller(model: object, view: object)

#### Parameters:
1. Model Object
2. View Object

#### Prototypes:
* **setView(locationHash, null)**: Loads and initialises the view
* **showAll()**: An event to fire on load. Will get all items and display them in the todo-list
* **showActive()**: Renders all active tasks
* **showCompleted()**: Renders all completed tasks
* **addItem(title)**: Adds new item to todo-list
* **editItem(id)**: Triggers the item editing mode.
* **editItemSave(id)**:Finishes the item editing mode successfully.
* **editItemCancel()**: Cancels the item editing mode.
* **removeItem(id)**:Remove item from the DOM and also remove it from storage.
* **removeCompletedItems()**: Will remove all completed items from the DOM and storage.
* **toggleComplete(id, completed, silent, checkbox)**: Will toggle item between completed or active.
* **toggleAll(completed)**: Will toggle all items to completed or active.
* **updateCount**: Updates the pieces of the page which change depending on the remaining number of todos.
* **_filter(force)**: Re-filters the todo items, based on the active route.
* **updateFilterState(currentPage)**: Simply updates the filter nav's selected states


### Helper.js
This file contains helper functions.

#### Functions:
* **qs() / qsa()**: Get element(s) by CSS selector
* **$on()**: addEventListener wrapper
* **$delegate()**: Attach a handler to event for all elements that match the selector, now or in the future, based on a root element
* **$parent()**: Find the element's parent with the given tag name
