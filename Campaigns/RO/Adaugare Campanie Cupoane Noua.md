# Despre
* Adaugare campanie cupoane noua

# Clasa
celmarket\Campaigns\CampaignsCreate

# Metoda
saveCouponsCampaign

# API
* metoda: Coupons
* actiune: saveCouponsCampaign

# Parametri
* name = numele campaniei
* description = descrierea campaniei
* discountType = tipul discountului
* value = valoarea
* minOrder = comanda minima
* totalUtilize = numarul total de utilizari
* userUtilize = numarul total de utilizari per utilizator
* dateStart = data inceput
* dateEnd = date de sfarsit
* domainRestriction = restrictii pe domeniu
* productRestrictions = restrictii pe produse -> array

# Raspuns
Un obiect cu urmatoarele atribute
* status = 1 -> operatia a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/11.saveCouponsCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/11.saveCouponsCampaign.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "name": "X,",
    "description": "X",
    "discountType": "X",
    "value": 1,
    "minOrder": 1,
    "totalUtilize": 1,
    "userUtilize": 1,
    "dateStart": "X",
    "dateEnd": "X",
    "domainRestriction": "X",
    "productRestrictions": []
  },
  
  "response": {
    "status": 1
  }
}
```