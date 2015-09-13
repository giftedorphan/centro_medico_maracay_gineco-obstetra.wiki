# Author

Ernesto Alamilla <gifted.orphan@gmail.com>

# Disclaimer

Waiting for approval.

# Overview

The goal of this spec is to illustrate the laboratory functionality.

# Constraints

* Create the structure and functionality for the laboratory module which allows the user access to CRUD actions.

# Background

* Users can access CRUD actions to create, read, update or delete records from their patients laboratory tests, patients must have a valid record inside the patients module if information about their laboratory tests is to be recorded as well.

* The laboratory tests of a patient is extremely important as it provides a valuable piece of information about their health.

# Theory of operation

With rails help we are going to create the laboratory module, just type inside the folder project in the console.

```
rails g laboratorio
```

Finally we just need to define the fields that we want to keep record of inside our migration:

```
paciente_id	uuid
fecha		datetime
hb		float
htc		float
vdrl		string
glicemia	string
orina		string
heces		string
```