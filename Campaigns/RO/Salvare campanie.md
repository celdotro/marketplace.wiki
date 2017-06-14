# Despre
* Modificarea datelor campaniei si salvarea acestora

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
saveCampaign

# Parametri
* numecampanie = numele campaniei
* CampaignData = datele campaniei -> array
  * numecampanie = noul nume al campaniei
  * datastart = data de inceput
  * dataend = data de sfarsit
  * reducere = valoarea reducerii

# Raspuns
Un obiect cu urmatoarele atribute
* status
  * ok = modificarea a fost efectuata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php)