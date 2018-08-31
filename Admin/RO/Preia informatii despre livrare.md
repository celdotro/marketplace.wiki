# Despre
Preia informatiile despre taxele de livrare

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getDeliveryInformation

# API
* metoda: admininfo
* actiune: getDeliveryInformation
 
# Parametri
* (niciun parametru) = un parametru de tip dummy va fi trimis automat catre server

# Raspuns
Un obiect cu urmatoarele atribute
* minim_bucuresti = suma minima de livrare gratuita in Bucuresti
* minim_tara = suma minima de livrare gratuita in tara
* kgincluse = numarul de kg incluse in suma minima
* pretkginplus = pretul fiecarui kg in plus peste cele incluse in suma minima
* deschiderecolet = taxa deschiderii coletului
  * -1 = nu se deschide coletul
  * 0 = deschiderea coletului este gratuita
  * \> 0 = taxa perceputa
* baza = pretul de baza pentru transport

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/17.getDeliveryInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/17.getDeliveryInformation.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "minimTara": 1,
      "minimBucuresti": 1,
      "kgIncluse": 1,
      "pretKgInPlus": 1,
      "deschidere colet": 0,
      "baza": 0  
  }
}
```