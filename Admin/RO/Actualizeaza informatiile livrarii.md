# Despre
Actualizeaza informatiile referitoare la taxele percepute pentru livrare

# Clasa
celmarket\Admin\AdminInformation

# Metoda
updateDeliveryInformation

# API
* metoda: admininfo
* actiune: updateDeliveryInformation
 
# Parametri
* minimTara = suma minima pentru livrare gratuita in tara
* minimBucuresti = suma  minima pentru livrare gratuita in Bucuresti
* kgIncluse = numarul de kg incluse in taxa de transport
* pretKgInPlus = pretul fiecarui kg in plus peste kgIncluse
* deschidereColet = taxa pentru deschidere colet
  * -1 = coletul nu se deschide
  * 0 = deschiderea coletului este gratuita
  * \> 0 = taxa perceputa
* baza = pretul de baza pentru transport

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/16.updateDeliveryInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/16.updateDeliveryInformation.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "minimTara": 1,
   "minimBucuresti": 1,
   "kgIncluse": 1,
   "pretKgInPlus": 1,
   "deschidere colet": 0,
   "baza": 0 
  },
  
  "response": {
    "success": 1
  }
}
```