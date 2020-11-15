# The ToDo Application is using MVC Architecture.
1. **Model:** Model code typically reflects real-world things. This code can hold raw data, or it will define the essential components of your app. For instance, if you were building a To-do app, the model code would define what a “task” is and what a “list” is – since those are the main components of a todo app.
1.  **View:** View code is made up of all the functions that directly interact with the user. This is the code that makes your app look nice, and otherwise defines how your user sees and interacts with it.
1.  **Controller:** Controller code acts as a liaison between the Model and the View, receiving user input and deciding what to do with it. It’s the brains of the application, and ties together the model and the view.

# Files and Methods Used
## HTML Files
**index.html** - Our application starting file (in other words - It is the application entry point.)
# CSS Files
**index.css** - Defines our application CSS styles
# JS Files
**app.js**- Sets up a brand new Todo list.
**model.js** - Creates a new Model instance and hooks up the storage.

**Methods:**

* create - Creates a new Todo model
* read - Finds and returns a model in storage
* update - Updates a model
* remove - Removes a model from storage
* removeAll - Removes all data from storage
* getCount - Returns a count of all todos

 **controller.js** - Takes a model and view and acts as the controller between them.

**Methods:**

* setView - Loads and initializes the view.
* showAll - Will get all items and display them in the todo-list.
* showactive - Renders all active tasks.
* showcomplete - Renders all completed tasks.
* addItem - Adding a new item to our todos list.
* editItem - Triggers the item editing mode.
* editItemSave - Finishes the item editing mode.
* editItemCancel - Cancels the item editing mode.
* removeItem - Remove item from the DOM and also remove it from storage.
* removeCompletedItems - Will remove all completed items from the DOM and storage.
* toggleComplete - Toggles item between completed and not completed (active).
* toggleAll - Will take all todos and make them complete or incomplete.
* _updateCount - Update number of todos remaining as incomplete (active).
* _filter - Re-filters the todo items, based on the active route.
* _updateFilterState - Simply updates the filter nav's selected states.

** helpers.js - It functions are:**

* Getting element by CSS selector and attaching an event listener to it.
* Attaching a handler to the event for all elements that match the selector.
* Finding the element's parent with the given tag name.
* Allowing for looping on nodes by chaining forEach method.

**store.js** - Creates a new client-side storage object.

**Methods:**

* find - Finds items based on a query given as a JS object.
* findAll - Will retrieve all data from the collection.
* save - Will save the given data to the DB.
* remove - Will remove an item from the Store based on its ID.
* drop - Will drop all storage and start fresh.

**template.js** - Sets up defaults for all Template methods such as a default template.

Methods:

* show - Creates an <li> HTML string and returns it for placement in our app.
* itemCounter - Displays a counter of how many to-dos are left to complete.
* clearCompletedButton - Updates the text within the "Clear completed" button.

**view.js** - View that abstracts away the browser's DOM completely. It has two simple entry points:

* bind(eventName, handler) - Takes a todo application event and registers the handler.
* render(command, parameterObject) - Renders the given command with the options.