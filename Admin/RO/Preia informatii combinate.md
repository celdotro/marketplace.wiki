# Despre
* Preia o sinteza a informatiilor despre cont

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getInformationCombined

# API
* metoda: admininfo
* actiune: getInformationCombined
 
# Parametri
* filters = filtre -> array
  * mcc = codul MCC
  * descriere = un fragment din descrierea MCC-ului
  * descriere_romana = un fragment din descrierea in romana a MCC-ului
* start = pozitia de start

# Raspuns
Un obiect cu urmatoarele atribute
* counties = judete -> obiect
  * (atribut al obiectului) = judet
* current MCC = coduri MCC curent -> obiect
  * (atribut al obiectului) = cod MCC curent
* mccCodes = codurile MCC -> obiect
  * mcc = lista de coduri MCC -> array
    * (element din array) = codul MCC si detaliile acestuia
      * mcc = cod MCC
      * tcc = specificatie TCC
      * descriere_categorie = descrierea categoriei
      * tip_flux_preaprobare = tipul de flux preaporbare
      * detalii = detaliile aferente codului MCC
      * detalii_romana = detaliile in romana aferente codului MCC
      * descriere_categorie_romana = descrierea categoriei in romana
  * count = numarul de coduri MCC
* accountInformation = detalii aferente contului -> obiect
  * IBAN = codul IBAN
  * CIF = codul CIF
  * telefon = numarul de telefon
  * bankName = numele bancii
  * fullName = numele complet al afiliatului
  * hqAddress = adresa sediului
  * commission_categories = categoriile de comision -> obiect
    * (atribut al obiectului) = categorie
      * (cheia) = ID-ul categoriei
      * name = numele categoriei
      * children = categoriile fiu -> array
      * commission = comision
  * api_link = link-ul API
  * allowCreditCard = permisiunea folosirii cartii de credit
  * judet = judet
  * localitate = localitate
  * person = persoana
  * description = descrierea
  * reg = numarul de inregistrare in registrul comertului -> obiect
    * j1
    * j2
    * j3
    * j4

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "filters": {
      "mcc": "X",
      "descriere": "X".
      "descriere_romana": "X"
    },
    "start": 0
  },
  
  "response": {
    "counties": [],
    "currentMCC": {
      "X": "X"
    },
    "mccCodes": {
      "mcc": [
        {
          "mcc": "X",
          "tcc": "X",
          "descriere_categorie": "X",
          "tip_flux_preaprobare": "X",
          "detalii": "X",
          "detalii_romana": "X",
          "descriere_categorie_romana": "X"
        }
      ],
      "count": 1
    },
    "accountInformation": {
      "IBAN": "X",
      "CIF": "X",
      "telefon": "X",
      "bankName": "X",
      "fullName": "X",
      "hqAddress": "X",
      "commission_categoires": {
        "1": {
          "name": "X",
          "children": [],
          "commission": 1
        }
      },
      "api_link": "X",
      "allowCreditCard": 0,
      "judet": "X",
      "localitate": "X",
      "person": "X",
      "description": "X",
      "reg": {
        "j1": "X",
        "j2": "X",
        "j3": "X",
        "j4": "X"
      }
    }
  }
}
```