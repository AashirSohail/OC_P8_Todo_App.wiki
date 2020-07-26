# File Structure
We are going to discuss the JS files in this section since the rest are self-explanatory. We'll talk in detail what functionality each file has and how communication happens using call backs.
In the **js folder** you will find:
* template.js
* view.js
* controller.js
* model.js
* store.js
* app.js
* helpers.js

### app.js
This file has the initialization logic which includes:
* Setting up **template** object and passing that to **view** object.
* Setting up **store** object and passing that to **model** object.
* Setting up **controller** object and pass both **view** & **model** objects.

### template.js
This file holds the templates for what to be displayed when user tries to enter a new To-do. Which includes
* Show all the to-dos
* Show remove completed to-dos when at least 1 to-do has been toggled to complete.
* Show counter of all the active to-dos.

### view.js
This file has all the functionalities when we interact with the frontend of the application, 
* It also takes the interactions and delegate them to **template.js**. 
* It binds functions so that can be called from **controller.js**.

### controller.js
This file is responsible for acting as a middle man as well as the file responsible for delegating tasks to **view** and **model** which then further delegate those tasks to **template** and **store**. Similarly, the call backs are then used to implement 2 way communication that resembles a tree structure.
![Structure](https://gdurl.com/vXA2)


*
*
*
