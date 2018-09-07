# Despre
* Preia datele unei cereri de service

# Clasa
celmarket\Email\EmailCommunication

# Metoda
getServiceRequest

# Parametri
* id = id-ul cererii

# Raspuns
Un obiect cu urmatoarele atribute
* request = datele cererii -> obiect 
  * id_prod_com = id-ul produsului din comanda
  * nume = denumirea clientului
  * telefon = telefonul clientului
  * nrfactura = numarul facturii
  * data = data cererii
  * obs = observatii cerere retur
  * motiv = motivul selectat al cererii
    * 0 => nu a fost selectat niciun motiv
  * prorducts_model = modelul produslui
  * products_name = numele produsului
  * products_url = link-ul produsului
  * raspuns = raspunsul
  * nrcomanda = numarul comenzii
  * iban = codul IBAN al clientului
  * nume_titular = numele titularului de cont
* nr_fact = numarul facturii
* chat = conversatiile -> array
  * (element din array) = mesaj din conversatie -> obiect
    * raspuns = mesaj
    * datar = data trimiterii
    * tip_discutie = parte a conversatiei
      * 0 => client
      * 1 => afiliat

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/21.getServiceRequest.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/21.getServiceRequest.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "uniqueID": 1
  },
  
  "response": {
   "request": {
    "id_prod_com": 1,
    "nume": "X",
    "telefon": "X",
    "nrfactura": 1,
    "data": "2018-01-01 00:00:00",
    "obs": "X",
    "motiv": "X",
    "products_model": "X",
    "products_name": "X",
    "products_url": "X",
    "raspuns": "X",
    "nrcomanda": 1,
    "iban": "X",
    "nume_titular": "X"
   },
   "nr_fact": 1,
   "chat": [
    {
      "raspuns": "X",
      "datar": "2018-01-01 00:00:00",
      "tip_discutie": 0
    }
   ]
  }
}
```