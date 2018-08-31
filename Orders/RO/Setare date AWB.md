# Despre
* Seteaza datele comenzii necesare AWB-ului
* Este necesara specificarea numarului de pachete si kg sau de trimiterea prin plic

# Clasa
celmarket\Orders\OrdersAWBInfo

# Metoda
setAwbInfo

# API
* metoda: orders
* actiune: setAwbInfo
 
# Parametri
* cmd = id-ul comenzii
* courier = curierul
* idAdresaRidicare = ID-ul adresei de ridicare
* plic = daca este sau nu trimisa prin plic
  * 0 / null / lipsa = nu este trimisa prin plic
  * 1 = este trimisa prin plic
* packages = numar colete
* kg = greutate in kilograme
* sambata = daca poate fi trimis sambata

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> daca modificarile au fost executate cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/6.setAwbInfo.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/6.setAwbInfo.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "cmd": 1,
   "courier": "X",
   "idAdresaRidicare": 1,
   "plic": 0,
   "packages": 1,
   "kg": 1,
   "sambata": 0 
  },
  
  "response": {
    "success": 1
  }
}
```