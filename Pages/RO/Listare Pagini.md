# Despre
* Returneaza datele aferente paginilor disponibile
* Sunt 2 tipuri de pagini
  * Implicite
    1. default = pagina implicita cu informatii generale
    2. livrare-produse = pagina livrarii produselor
    3. retur-produse = pagina de retur al produselor
    4. garantie-produse = pagina de garantie a produselor
    5. confidentialitate = pagina cu detalii de confidentialitate
  * Pagini adaugte de utilizatorul API-ului

# Clasa
celmarket\Pages\PagesData

# Metoda
getPages

# API
* metoda: settings
* actiune: getPages
 
# Parametri
(lipsa)  
*Desi nu se trimite niciun parametru metodei din API wrapper, aceasta va adauga un parametru fara semnificatie la apelul metodei din API. Asadar atentie daca doriti sa folositi direct API-ul!* 

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = cheia paginii -> obiect
  * id = id-ul paginii
  * pkey = cheia paginii
  * nume_pagina = numele paginii
  * continut_pagina = continutul paginii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Pages/1.getPages.php](https://github.com/celdotro/marketplace_examples/blob/master/Pages/1.getPages.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "pages": [
    {
      "id": 1,
      "pkey": "X",
      "nume_pagina": "X",
      "continut_pagina": "X"
    }
   ] 
  }
}
```