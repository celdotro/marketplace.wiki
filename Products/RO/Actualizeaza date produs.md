# Despre
* Actualizeaza datele unui produs

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
saveProducts

# Parametri
* array cu produsele sub forma unui sub-array -> array
  * (element din array) = produs -> array
    * model = modelul produslui
    * pretf = pretul de furnizor
    * pretlei = pretulin lei
    * moneda = id-ul monedei
    * status = statusul produsului
    * pretspecial = pretul special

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