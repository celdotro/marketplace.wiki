# About
* List all cities from a specific county

# Class
celmarket\Admin\AdminAddresses

# Method
getCitiesList

# API
* method: admininfo
* action: getCitiesList
 
# Parameters
* county = county name

# Response
An array with the following elements
* (element from array) = one city

# Example - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php) -->

# Example - JSON
```JSON
{
    "request": {
        "county": "Arad"
    },

    "response": [
        "Aciuta",
        "Adea",
        "Agrisu Mare",
        "Agrisu Mic",
        "Aldesti",
        "Almas",
        "Alunis",
        "Andrei Saguna",
        "Apateu",
        "Arad",
        "Araneag",
        "Archis",
        "Avram Iancu",
        "Avram Iancu (Cermei)",
        "Avram Iancu (Varfurile)",
        "Bacau de Mijloc",
        "Baia",
        "Banesti",
        "Baratca",
        "Barsa",
        "Barzava",
        "Barzesti",
        "Bata"
    ]
}
```