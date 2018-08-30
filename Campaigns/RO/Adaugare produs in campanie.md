# Despre
* Permite adaugarea unui produs intr-o campanie

# Clasa
celmarket\Campaigns\CampaignsEdit

# Method
addProduct

# Metoda
* numecampanie = numele campaniei
* model = modelul produslui

# Raspuns
Un obiect cu urmatoarele atribute
* message = Produsul a fost adaugat -> adaugare cu succes, Produsul nu a fost adaugat -> adaugarea a esuat

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/4.addProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/4.addProduct.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "numecampanie": "X",
   "model": "X" 
  },
  
  "response": {
    "message": "Produsul a fost adaugat"
  }
}
```