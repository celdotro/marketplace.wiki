# Despre
* Preia toate codurile MCC
* MCC = Codul de Categorie al Vanzatorului (Merchant Category Code)
* Toate traducerile in romana au fost facute cu Google Translate

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getMccCodes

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

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php)