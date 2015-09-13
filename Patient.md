# Author

Ernesto Alamilla <gifted.orphan@gmail.com>

# Disclaimer

Waiting for approval.

# Overview

The goal of this spec is to illustrate the patient functionality.

# Constraints

* Create the structure and functionality for the patient module which allows the user access to CRUD actions.

# Background

* Users can access CRUD actions to create, read, update or delete records from their patients list, patients must have a valid record inside this module if information about their pregnancy is to be recorded as well.

# Theory of operation

With rails help we are going to create the patients module, just type inside the folder project in the console.

```
rails g pacientes
```

Finally we just need to define the fields that we want to keep record of inside our migration:

```
nombre               string
apellido             string
edad		     int
direccion            text
numero_historia	     string
```