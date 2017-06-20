# Despre
* Actualizeaza datele unui produs
* Nu se pot actualiza pretf si pretlei in acelasi timp
* In baza de date trebuie sa apara tuplul (pretspecial, start, end), asa ca daca un camp exista, restul, care nu sunt stocate inca in baza de date, sunt obligatorii

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
saveProducts

# Parametri
*Campurile scrise cu caractere aldine sunt obligatorii*  
  
* array cu produsele sub forma unui sub-array -> array
  * (element din array) = produs -> array
    * *model* = modelul produslui
    * pretf = pretul de furnizor (numai daca nu este specificat pretul in lei)
    * pretlei = pretul in lei (numai daca nu este specificat pretf)
    * moneda = numele monedei
      * USD = Dolar SUA
      * EUR = Euro
      * RON = Leu romanesc
      * lei = Leu romanesc
    * status = statusul produsului
    * pret_vechi = pretul vechi
    * pretspecial = pretul special (trebuie sa fie mai mare ca 0)
    * start = data de inceput a pretului special (mai mica decat end)
    * end = data de sfarsit a pretului special (mai mare ca start)

# Raspuns
Un obiect cu urmatoarele atribute
* updated = produse actualizate -> array
  * (element din array) = modelul produsului
* notUpdated = produse nemodificate -> array
  * (element din array) = modelul produsului
* exceptions = produse care au aruncat exceptii -> array
  * (element din array) = modelul produsului
* error = produse care nu au ajuns pana la interogare -> array
  * (element din array) = modelul produsului

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/7.UpdateData.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/7.UpdateData.php)