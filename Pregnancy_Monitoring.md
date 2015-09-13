# Author

Ernesto Alamilla <gifted.orphan@gmail.com>

# Disclaimer

Waiting for approval.

# Overview

The goal of this spec is to illustrate the pregnancy_monitoring functionality.

# Constraints

* Create the structure and functionality for the pregnancy_monitoring module which allows the user access to CRUD actions.

# Background

* Users can access CRUD actions to create, read, update or delete records from their patients pregnancy_monitoring, patients must have a valid record inside the patients and pregnancy module if information about their pregnancy_monitoring is to be recorded as well.

* The pregnancy_monitoring of a patient is extremely important as it provides a valuable piece of information about their baby health.

# Theory of operation

With rails help we are going to create the pregnancy_monitoring module, just type inside the folder project in the console.

```
rails g embarazo_control
```

Finally we just need to define the fields that we want to keep record of inside our migration:

```
embarazo_id	uuid
fecha		datetime
eg		string
au		float
ta		float
peso		float
present		string
ff		string
edemas		string
```