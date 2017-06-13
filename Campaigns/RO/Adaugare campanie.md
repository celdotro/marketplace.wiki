# Despre
* Pentru adaugarea unei noi campanii este nevoie de sepcificarea numelui acesteia, a datei de inceput si a datei de sfarsit
* Data de inceput trebuie sa fie mai mica sau egala cu data de sfarsit
* **Atentie!** Data de inceput poate fi mai mica decat data curenta.

# Clasa
celmarket\Campaigns\CampaignsCreate

# Metoda
newCampaign

# Parametri
* numecampanie = numele campaniei
* datastart = data de inceput
* dataend = data de sfarsit

# Raspuns
Un obiect cu urmatoarele atribute
* status
  * ok = adaugarea a fost efectuata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php)