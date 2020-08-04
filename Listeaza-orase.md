# Despre
* Listeaza toate orasele dintr-un judet

# Clasa
celmarket\Admin\AdminAddresses

# Metoda
getCitiesList

# API
* metoda: admininfo
* actiune: getCitiesList
 
# Parametri
* county = judetul

# Raspuns
Un array cu urmatoarele elemente
* (element din  array) = un oras

# Exemplu - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php) -->

# Exemplu - JSON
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