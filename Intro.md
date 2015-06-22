Welcome to the Moodle-module_DSpaceAssignmentsPublisher wiki!

--------------------------------------

This plugin allows teachers to export students' tasks and publish them as new resources in a DSpace digital repository.
The teacher can choose a task created in their course and select tasks delivered by students for publishing in a specific ollection in a digital repository.
The module retrieves it, incorporates metadata (tags describing the object), sends it and publishes it as a new DSpace resource. To do this it is necessary to have a user, a password and a DSpace repository URL. The repository must have the SWORD communication protocol enabled, which will send the data from Moodle. If on line text is used, the plugin will create an HTML with its contents. It retrieves data from version 2.2.
The teacher can add this plugin as an activity in a Moodle course.  

Interfaces
--------------------------------------

* The main interface displays a list with all the tasks created in the course. 

* Select a task. 
If a task is selected, it displays (very much like the Task activity) all the delivered tasks. The teacher can choose more than one and send it to the previously configured repository. The task's sending 
status is also displayed.

* Creation/Edition interface. When a DSpace Assignments Publisher activity is created in a course, a user and a password must be provided together with the address of the repository, and a collection must be chosen for publishing. Some default metadata can also be defined. 

There are two ways to add a collection: automatic or manual. To do this automatically, the user must enter the repository URL and click search. This will show a list with all the collections in the repository, out of which the user must choose one. To do it manyally, the user must indicate the collection URL and handle. For example http://repositorio.info.unlp.edu.ar/handle/123456789/244

Default metadata values can be added thus.
