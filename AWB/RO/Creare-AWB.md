# Despre
* Un AWB poate fi creat pentru o singura comanda

# Clasa
celmarket\AWB\AWBImport

# Metoda
importAwb

# Parametri
* cmd = ID-ul comenzii
* awb = codul AWB-ului
* idAdresaRidicare = ID-ul adresei de ridicare a produselor de catre curier (optional - in caz ca nu este specificat, se va folosi cel implicit)

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php)