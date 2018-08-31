# Despre
* Preia statusul abonarii la newsletter-ul pentru API

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getApiNewsletterSubscriptionStatus

# API
* metoda: admininfo
* actiune: getApiNewsletterSubscriptionStatus
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* stauts = statusul abonarii
  * 1 = abonat
  * 0 = dezabonat

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/36.getApiNewsletterSubscriptionStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/36.getApiNewsletterSubscriptionStatus.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "status": 0
  }
}
```