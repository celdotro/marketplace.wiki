# Despre
* Pentru adaugarea unei noi campanii este nevoie de sepcificarea numelui acesteia, a datei de inceput si a datei de sfarsit
* Data de inceput trebuie sa fie mai mica sau egala cu data de sfarsit
* **Atentie!** Data de inceput poate fi mai mica decat data curenta.

# Clasa
celmarket\Campaigns\CampaignsCreate

# Metoda
newCampaign

# API
* metoda: campaign
* actiune: newCampaign
 
# Parametri
* numecampanie = numele campaniei
* datastart = data de inceput
* dataend = data de sfarsit
* type = tipul campaniei
  * 1 = promo
  * 2 = lichidare

# Raspuns
Un obiect cu urmatoarele atribute
* status
  * ok = adaugarea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "name": "X",
    "dateStart": "2018-01-01",
    "dateEnd": "2018-01-01" 
  },
  
  "response": {
    "success": 1
  }
}
```