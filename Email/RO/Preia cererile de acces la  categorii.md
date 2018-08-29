# Despre
* Preia lista ceririlor de acces la categorii

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getRequests

# Parametri
* availability = valabilitate
  * -1 = refuzata
  * 0 = fara raspuns
  * 1 = aprobata
  * 2 = orice status

# Raspuns
Un obiect cu urmatoarele atribute
* requests = lista de cereri
  * category_id = ID-ul categoriei
  * data = data cererii
  * rezolvat = status

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "availability": 1 
  },
  
  "response": {
    "requests":[
      {
        "category_id": 1,
        "data": "01-01-2018",
        "rezolvat": 1
      }
    ]
  }
}
```