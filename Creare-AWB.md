# Despre
* Un AWB poate fi creat numai pe baza unei comenzi, asadar este nevoie sa trimiteti ID-ul acesteia metodei de creare a unui nou AWB.
* Un AWB poate fi creat numai pentru un curier, asadar livrarea la sediu este incompatibila cu metoda de creare.

# Parametri
* cmd = ID-ul comenzii

# Raspuns
Un array cu urmatoarele coloane
* success
  * 1 = success

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.setAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.setAwb.php)