# Author

Ernesto Alamilla <gifted.orphan@gmail.com>

# Disclaimer

Waiting for approval.

# Overview

The goal of this spec is to illustrate the images functionality.

# Constraints

* Create the structure and functionality for the images module which allows the user access to CRUD actions.

# Background

* Users can access CRUD actions to create, read, update or delete records from their patients pregnancy images, patients must have a valid record inside the patients and pregnancy module if images about their pregnancy are to be recorded as well.

* The images of a patient pregnancy are extremely important as it provides a valuable piece of information about their baby health.

# Theory of operation

With rails help we are going to create the images module, just type inside the folder project in the console.

```
rails g imagenes
```

Finally we just need to define the fields that we want to keep record of inside our migration:

```
embarazo_id	uuid
Imagen		text
```