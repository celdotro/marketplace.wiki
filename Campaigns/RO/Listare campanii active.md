# Despre
* Listeaza datele campaniilor active

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
listActiveCampaigns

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
* count = numarul total de campanii care respecta regulile de filtrare

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php)