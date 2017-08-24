# Despre
* Un AWB poate fi creat numai pe baza unei comenzi, asadar este nevoie sa trimiteti ID-ul acesteia metodei de creare a unui nou AWB.
* Un AWB poate fi creat numai pentru un curier, asadar livrarea la sediu este incompatibila cu metoda de creare.

# Clasa
celmarket\AWB\AWBImport

# Metoda
setAwb

# Parametri
* cmd = ID-ul comenzii
* idAdresaRidicare = ID-ul adresei de ridicare a produselor de catre curier (optional - in caz ca nu este specificat, se va folosi cel implicit)

# Raspuns
Un obiect cu urmatoarele atribute
* awb = numarul AWB-ului
* email = datele email-ului -> array
  * subject = subiectul email-ului
  * body = continutul email-ului

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.setAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.setAwb.php)