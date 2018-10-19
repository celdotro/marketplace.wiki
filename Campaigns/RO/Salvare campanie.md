# Despre
* Modificarea datelor campaniei si salvarea acestora

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
saveCampaign

# API
* metoda: campaign
* actiune: saveCampaign
 
# Parametri
* numecampanie = numele campaniei
* CampaignData = datele campaniei -> array
  * numecampanie = noul nume al campaniei
  * datastart = data de inceput
  * dataend = data de sfarsit
  * reducere = valoarea reducerii
  * tip_campanie = tip campanie
    * 1 = promotie
    * 2 = lichidare

# Raspuns
Un obiect cu urmatoarele atribute
* status
  * ok = modificarea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "name": "X",
   "datastart": "2018-01-01",
   "dataend": "2018-01-01",
   "reducere": 1
   
  },
  
  "response": {
    "status": "ok"
  }
}
```