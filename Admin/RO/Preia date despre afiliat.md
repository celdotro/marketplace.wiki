# Despre
* Preia diverse date despre afiliatul curent

# Clasa
celmarket\Admin\AdminAccount

# Metoda
getAffiliateData

# API
* metoda: admininfo
* actiune: getAffiliateData
 
# Parametri
* (niciunul)

# Raspuns
Un obiect cu urmatoarele atribute
* nume_furnizor = numele afiliatului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/21.GetAffiliateData.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/21.GetAffiliateData.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "nume_furnizor": "X" 
  }
}
```