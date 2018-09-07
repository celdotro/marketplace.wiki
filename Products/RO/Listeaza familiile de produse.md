# Despre
* Listeaza familiile de produse

# Clasa
celmarket\Products\ProductsList

# Metoda
getProductsFamilies

# Parametri
* start = pozitia de start
* limit = limita de inregistrari afisate
* search = cautare in functie de nume

# Raspuns
Un obiect cu urmatoarele atribute
* data = datele referitoare la familii -> array
  * family_id = ID-ul familiei
  * family_name = numele familiei
  * characteristics = caracteristicile familiei -> array
    * charact = ID-ul caracteristicii
    * mode = tipul caracteristicii
      * 1 => text
      * 2 => imagine
    * charactName = denumirea caracteristicii
    * productsNr = numarul de produse din familie
* count = numarul de familii returnate
* start = pozitia de start
* limit = limita de inregistrari afisate

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "start": 0,
    "limit": 1,
    "search": "X"
  },
  
  "response": {
    "data": [
      {
        "family_id": 1,
        "family_name": "X",
        "characteristics": [
          {
            "charact": 1,
            "mode": 1,
            "charactName": "X",
            "productsNr": "X"
          }
        ]
      }
    ],
    "count": 1,
    "start": 1,
    "limit": 1
  }
}
```