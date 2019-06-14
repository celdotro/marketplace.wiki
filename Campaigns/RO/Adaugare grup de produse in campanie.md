# Despre
* Adaugarea unui grup de produse intr-o campanie

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
addAllUsingFilters

# API
* metoda: campaign
* actiune: addAllUsingFilters

# Parametri
* name = numele produsului
* manufacturer = numele producatorului
* categories = numele categoriei
* idcampanie = ID-ul campaniei
* numecampanie = numele campaniei

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/16.addAllUsingFilters.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/16.addAllUsingFilters.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "name": "X",
    "manufacturer": "X",
    "categories": "X",
    "idcampanie": 1,
    "numecampanie": "X"
  },
  
  "response": {
    "success": 1
  }
}
```