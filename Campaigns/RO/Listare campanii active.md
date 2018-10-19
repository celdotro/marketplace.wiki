# Despre
* Listeaza datele campaniilor active

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
listActiveCampaigns

# API
* metoda: campaign
* actiune: listActiveCampaigns
 
# Parametri
* start = pozitia de pornire a listei de campanii returnate
* limit = numarul maxim de campanii returnate
* date_from = data de inceput
* date_to = data de sfarsit
* search = cautare in functie de numele campaniei

# Raspuns
Un obiect cu urmatoarele atribute
* limit = numarul maxim de campanii returnate
* start = pozitia de inceput a listarii
* moreavailable = 1 -> mai sunt campanii nelistate, 0 -> nu mai sunt campanii nelistate
* data = datele campaniilor -> array
  * nume_campanie = numele campaniei
  * discount = valoarea procentuala a reducerii
  * data_creare = data de creare a campaniei
  * data_start = data de inceput a campaniei
  * data_end = data de sfarsit a campaniei
  * id_campanie = ID-ul campaniei
  * tip_campanie = tipul campaniei
    * 1 = promotie
    * 2 = lichidare
* count = numarul total de campanii care respecta regulile de filtrare

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "start": 0,
   "limit": 1,
   "date_from": "01-01-2018",
   "date_to": "01-01-2018",
   "search": "X"
  },
  
  "response": {
    "limit": 1,
    "start": 0,
    "moreavailable": 1,
    "data": [
      {
        "nume_campanie": "X",
        "discount": 1,
        "data_creare": "01-01-2018",
        "data_start": "01-01-2018",
        "data_end": "01-01-2018"
      }
    ],
    "count": 1 
  }
}
```