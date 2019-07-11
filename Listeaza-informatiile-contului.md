# Despre
Preia o lista cu informatii generale ale contului de afiliat

# Clasa
celmarket\Admin\AdminAccount

# Metoda
getAccountInformation

# API
* metoda: admininfo
* actiune: getAccountInformation
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* IBAN = codul IBAN
* CIF = codul CIF / CUI
* telefon = numarul de telefon
* bank = denumirea bancii (daca banca se afla in lista implicita de banci, atunci ea va fi extrasa automat din IBAN)
* fullName = denumirea completa a firmei (includeti SC, SA, SRL etc.)
* hqAddress = adresa sediului
* description = descrierea firmei
* commission_categories = comisionul fiecarei categorii -> array
  * name = numele categoriei
  * commission = comisionul categoriei
  * children = copiii categoriei -> array
* api_link = link-ul catre API
* allowCreditCard = permite cardul de credit
* judet = judet
* localitate = localitate
* person = persoana
* description = descriere
* reg = registrul comertului -> obiect
  * j1
  * j2
  * j3
  * j4
* timpProcesareImplicit = numarul de zile implicit pentru procesarea comenzilor

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "IBAN": "X",
    "CIF": "X",
    "telefon": "X",
    "bank": "X",
    "fullName": "X",
    "hqAddress": "X",
    "description": "x,",
    "commission_categories":[
      {
        "name": "X",
        "commission": 1,
        "children": []
      }
    ],
    "api_link": "X",
    "allowCredtCard": 0,
    "judet": "X",
    "localitate": "X",
    "person": "X",
    "descirption": "X",
    "reg": {
      "j1": "X",
      "j2": "X",
      "j3": "X",
      "j4": "X"
    },
    "timpProcesareImplicit": "X"
  }
}
```