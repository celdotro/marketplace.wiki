# Despre
* Permite eliminarea unui produs dintr-o campanie

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
removeProduct

# API
* metoda: campaign
* actiune: removeProduct
 
# Parametri
* numecampanie = numele campaniei
* model = modelul produslui

# Raspuns
Un obiect cu urmatoarele atribute
* message = Produsul a fost sters -> stergerea a fost efectuata cu succes, Produsul nu a fost sters -> stergerea a esuat

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/6.removeProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/6.removeProduct.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "numecampanie": "X",
   "model": "X" 
  },
  
  "response": {
    "message": "Produsul a fost sters"
  }
}
```