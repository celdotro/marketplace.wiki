# Despre
* Preia toate codurile MCC
* MCC = Codul de Categorie al Vanzatorului (Merchant Category Code)
* Toate traducerile in romana au fost facute cu Google Translate

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getMccCodes

# API
* metoda: admininfo
* actiune: getMccCodes
 
# Parametri
* filters = array cu filtrele necesare -> array
  * mcc = MCC-ul intreg sau doar o parte a sa
  * descriere = descrierea MCC-ului in format intreg sau doar o parte a sa
  * descriere_romana = descrierea MCC-ului in format intreg sau doar o parte a sa in limba romana
  
# Raspuns
Un obiect cu urmatoarele atribute
* mcc = MCC-uri gasite -> array
  * (element din array) = MCC
    * mcc = MCC
    * tcc = TCC
    * descriere_categorie = descrierea categoriei
    * tip_flux_preaprobare = tip flux preaprobare
    * detalii = detalii
    * descriere_categorie_romana = descrierea categoriei in limba romana
    * detalii_romana = detaliile categoriei in limba romana
* count = numaruld e MCC-uri gasite

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "filters": {
    "mcc": "X",
    "descriere": "X",
    "descriere_romana": "X"
   } 
  },
  
  "response": {
    "mcc": [
      {
        "mcc": "X",
        "tcc": "X",
        "descriere_categorie": "X",
        "tip_flux_preaprobare": "X",
        "detalii": "X",
        "descirere_categorie_romana": "X",
        "detalii_romana": "X"
      }
    ]
  }
}
```