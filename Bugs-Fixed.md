# 1.Bug Witch Did Not Alow a New To-Do to Be Added

LOCATION: **controller.js** line 95

Controller.prototype.adddItem = function (title) {}

has been changed into

Controller.prototype.addItem = function (title) {}


***
2.


***
# 3.Message was being displayed in the console when the user deleted an item.
**(Unnecessary code )**
LOCATION: **controller.js** starting from line 165

items.forEach(function(item) {

  if (item.id === id) {

    console.log("Element with ID: " + id + " has been removed.");
  }
);
 The code above has been removed


***

# 4. Missing ID on the Input tag which prevented toggle all to-dos to completed.
LOCATION: **index.html** line 16

<input class="toggle-all" type="checkbox">
has been changed into

<input id="toggle-all" class="toggle-all" type="checkbox">