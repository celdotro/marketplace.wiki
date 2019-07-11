# Despre
Actualizeaza urmatoarele date aferente afiliatului: CIF, IBAN, numar de telefon, parola, denumirea bancii, denumire completa, adresa sediu si scurta descriere

# Clasa
celmarket\Admin\AdminAccount

# Metoda
updateAccountInformation

# API
* metoda: admininfo
* actiune: updateAccountInformation
 
# Parametri
(este obligatoriu sa introduceti cel putin 1 parametru)
* cif = codul de identificare fiscala / codul unuic de inregistrare
* iban = Numarul de Cont Bancar International (IBAN)
* telephone = numarul de telefon
* parola = parola afiliatului
* bank = denumirea bancii (daca banca se afla in lista implicita de banci, atunci ea va fi extrasa automat din IBAN)
* (LEGACY - NU FOLOSITI) ~~fullName~~ = denumirea completa a firmei (includeti SC, SA, SRL etc.)
* hqAddress = adresa sediului
* description = descrierea firmei
* api_link = api callback
  * link-ul **trebuie** sa aiba 3 parametri:
      1. tip_alerta
      2. valoare_alerta
      3. alti_parametri
    * placeholder-ul de valoare va fi scris sub forma $1$ pentru primul parametru, $2$ pentru al doilea si $3$ pentru al treilea
    * exemplu: **http://exemplu.com/api.php?tip_alerta=$1$&valoare_alerta=$2$&alti_parametri=$3$**
* contactPerson = persoana de contact
* county = judetul
* city = localitatea
* reg = numarul din registrul comertului -> document json
  * j1 = prima parte (J/F/C)
  * j2 = a doua parte (01-12)
  * j3 = a treia parte
  * j4 = a patra parte (anul)
* timpProcesareImplicit = numarul de zile implicit pentru procesarea comenzilor

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php)
# Exemplu - JSON
```JSON
{
  "request": {
    "cif": "X",
    "iban": "X",
    "telephone": "X",
    "parola": "X",
    "bank": "X",
    "hqAddress": "X",
    "description": "x",
    "api_link": "X",
    "contactPerson": "X",
    "county": "X",
    "city": "X",
    "reg": {
      "j1": "X",
      "j2": "X",
      "j3": "X",
      "j4": "X"
    },
    "timpProcesareImplicit": "X"
  },
  
  "response": {
    "success": 1
  }
}
```

# Lista valori furnizate prin api_link
 * (1) = 0 = test link (prima apelare dupa introducere) (2) = 0 (3) = []
 * (1) = 1 = comenzi noi asociate (2) = numar comenzi (3) = []
 * (1) = 2 = import facturi (2) = parametrii trimisi (3) = []
 * (1) = 3 = seteaza ca gata de livrare (2) = parametrii trimisi (3) = []
 * (1) = 4 = finalizeaza comanda (2) = parametrii trimisi (3) = []
 * (1) = 5 = schimba pretul produsului dintr-o comanda (2) = parametrii trimisi (3) = []
 * (1) = 6 = adauga produse intr-o comanda (2) = parametrii trimisi (3) = []
 * (1) = 7 = elimina produse dintr-o comanda (2) = parametrii trimisi (3) = []
 * (1) = 8 = actualizeaza un produs dintr-o comanda (2) = parametrii trimisi (3) = []
 * (1) = 9 = anuleaza comanda (2) = parametrii trimisi (3) = []
 * (1) = 10 = import AWB (2) = parametrii trimisi (3) = []
 * (1) = 11 = sterge AWB (2) = parametrii trimisi (3) = []
 * (1) = 12 = confirma comanda (2) = parametrii trimisi (3) = []
 * (1) = 13 = reactiveaza comanda (2) = parametrii trimisi (3) = []
 * (1) = 14 = import produse (2) = bad list si numar de produse actualizate (3) = []
 * (1) = 15 = adauga adresa (2) = datele adresei (3) = []
 * (1) = 16 = sterge adresa (2) = datele adresei (3) = []
 * (1) = 17 = modifica adresa (2) = datele adresei (3) = []