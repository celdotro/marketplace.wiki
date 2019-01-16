# Despre
* Diferente de pret fata de site-uri externe

# Clasa
celmarket\Reports\FinancialReports

# Metoda
priceDiff

# API
* metoda: reports
* actiune: priceDiff

# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* products = produsele -> array
  * (element din array) = produs
    * products_model = model produs
    * pretf = pret CEL
    * eprice_min = pret extern minim
    * celurl = link CEL
    * products_id = ID-ul produsului
    * categories_name = numele categoriei
* categories = categorii -> array
  * (element din array) = categorie
    * id = ID-ul categoriei
    * name = numele categoriei

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Reports/2.priceDifference.php](https://github.com/celdotro/marketplace_examples/blob/master/Reports/2.priceDifference.php)

# Exemplu - JSON
```JSON
{
  "request": {
  },
  
  "response": {
    "products": [
      {
        "products_model": "X",
        "pretf": 1,
        "eprice_min": 1,
        "celurl": "X",
        "products_id": "X",
        "categories_name": "X"
      }
    ] 
  }
}
```