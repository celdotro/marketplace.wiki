# Despre
* Adauga un produs intr-o familie de produse

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
addProductToFamily

# Parametri
* familyId = ID-ul familiei
* model = modelul produsului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "familyId": 1,
    "model": "X"
  },
  
  "response": {
    "success": 1
  }
}
```