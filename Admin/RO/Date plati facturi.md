# Despre
* Returneaza date despre platile efectuate de Corsar Online catre afiliat pentru fiecare factura
* Datele sunt grupate pe pagini

# Clasa
celmarket\Admin\AdminPayments

# Metoda
getInvoicesData

# API
* metoda: admininfo
* actiune: getInvociesData
 
# Parametri
(campurile scrise cu caractere aldine sunt obligatorii)
* **paymentStatus** = statusul platii
  * 1 = toate facturile, indiferent de statusul platii
  * 2 = facturile neplatite
  * 3 = facturile platite
* numInvoice = numarul facturii sau cel putin prima parte din el
* startDate_inv = data de start a facturilor
* endDate_inv = data de sfarsit a facturilor
* numOrder = numarul comenzii sau cel putin prima parte din el
* startDate_order = data de start a comenzilor
* endDate_order = data de sfarsit a comenzilor
* page = numarul paginii (implicit 1)

# Raspuns
Un obiect cu urmatoarele atribute
* numPages = numarul total de pagini
* currPage = numarul paginii curente
* invoices = array cu facturi (exista numai daca numPages > 0) -> array
  * (element din array) = date despre o factura al carei numar este specificat in cheie -> array
    * nr_factura = numarul facturii
    * valoare_factura = valoarea facturii
    * numar_comanda = numarul comenzii
    * data_facturii = data facturii
    * data_comenzii = data comenzii
    * ramas = suma ramasa de plata
    * suma = suma platita
    * affiliate = denumirea afiliatului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/1.getInvoicesData.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/1.getInvoicesData.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "paymentStatus": 1,
    "numInvoice": 7,
    "startDate_inv": "2018-01-01",
    "endDate_inv": "2018-12-31",
    "numOrder": 1,
    "startDate_order": "2018-01-01",
    "endDate_order": "2018-12-31",
    "page": 1
  },

  "response": {
    "numPages": 1,
    "currPage": 0,
    "invoices": [
      {
        "nr_factura": 1,
        "valoare_factura": 1,
        "data_facturii": "2018-06-06",
        "data_comenzii": "2018-06-06",
        "ramas": 1,
        "suma": 1,
        "affiliate": 1
      }
    ]
  }
}
```

