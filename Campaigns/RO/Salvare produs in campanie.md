# Despre
* Permite adaugarea unui produs intr-o campanie folosind un pret promotional diferit de discount-ul campaniei

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
saveProduct

# Parametri
* numecampanie = numele campaniei
* model = modelul produslui
* promo = pretul promotional
* start = data de inceput
* end = data de sfarsit

# Raspuns
Un obiect cu urmatoarele atribute
* message = Produsul a fost adaugat -> adaugare cu succes, Produsul nu a fost adaugat -> adaugarea a esuat

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/5.saveProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/5.saveProduct.php)