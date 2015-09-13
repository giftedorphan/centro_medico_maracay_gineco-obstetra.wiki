# Author

Ernesto Alamilla <gifted.orphan@gmail.com>

# Disclaimer

Waiting for approval.

# Overview

The goal of this spec is to illustrate the background functionality.

# Constraints

* Create the structure and functionality for the background module which allows the user access to CRUD actions.

# Background

* Users can access CRUD actions to create, read, update or delete records from their patients background, patients must have a valid record inside the patients module if information about their background is to be recorded as well.

* The background of a patient is extremely important as it provides a valuable piece of information about their health.

# Theory of operation

With rails help we are going to create the background module, just type inside the folder project in the console.

```
rails g antecedentes
```

Finally we just need to define the fields that we want to keep record of inside our migration:

```
paciente_id			uuid
menarquia			int
reglas				string
gesta				string
paridad				string
vivos				string
muertos				string
abortos				string
mola				string
forceps				string
cesareas			string
gemelares			string
podalicos			string
prematuros			string
pmf				string
toxoplasmosis			text
sensibilidad			boolean
grupo_sangre_embarazada		string
rh_embarazada			string
grupo_sangre_esposo		string
rh_esposo			string
otros				text
```