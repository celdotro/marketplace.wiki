# Despre
* Listeaza toate adresele punctelor de ridicare pentru curieri

# Clasa
celmarket\Admin\AdminAddress

# Metoda
listAddresses

# API
* metoda: admininfo
* actiune: listAddresses
 
# Parametri
(Niciun parametru)

# Raspuns
Un array cu urmatoarele elemente
* (element din  array) = o adresa -> obiect
  * id = ID-ul adresei
  * adresa = valoarea adresei
  * data_adaugarii = data la care adresa a fost adaugata
  * data_modificarii = data la care adresa a fost modificata
  * id_curier = ID-ul curierului
  * fan_clid = ID-ul de client al contului de la FAN Courier
  * fan_pass = parola contului de FAN Courier
  * c_user = numele de utilizator al contului de curier
  * nemo_api_key = cheia de accesare a API-ului de la NemoExpress
  * curierData = datele curierului concatenate intr-un sir de caractere
  * curier = numele curierului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    [
      {
        "id": 1,
        "adresa": "x",
        "data_adaugarii": "01-01-2018",
        "data_modificarii": "01-01-2018",
        "id_curier": 0,
        "fan_clid": "",
        "fan_pass": "",
        "c_user": "",
        "nemo_api_key": "",
        "curierData": "",
        "curier": ""
      }
    ]
  }
}
```