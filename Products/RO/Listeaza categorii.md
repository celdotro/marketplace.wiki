# Despre
* Returneaza categoriile de produse

# Clasa
celmarket\Products\ProductsList

# Metoda
getCategories

# API
* metoda: import
* actiune: getSupplierCategories
 
# Parametri
(lipsa)  
*Desi nu se trimite niciun parametru metodei din API wrapper, aceasta va adauga un parametru fara semnificatie la apelul metodei din API. Asadar atentie daca doriti sa folositi direct API-ul!* 

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = categorie parinte -> obiect
  * (atribut) = subcategorie -> obiect
    * (nume obiect) = id categorie
    * (valoare obiect) = denumire categorie

*Prima categorie va avea implicit numele "parent"*

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/1.getCategories.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/1.getCategories.php)

# Exmemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "categories": {
    "X" : {
      "X": 1
    }
   } 
  }
}
```