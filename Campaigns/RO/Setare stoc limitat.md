# Despre
* Seteaza stocul limitat al tuturor produselor din campanie

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
setCampaignStoc

# API
* metoda: campaign
* actiune: setCampaignStoc

# Parametri
* id = ID-ul campaniei
* stoc = stocul general

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "id": 1,
    "stoc": 1
  },
  
  "response": {
    "success": 1
  }
}
```