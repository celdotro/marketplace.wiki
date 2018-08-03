# Despre
* Preia intrebarile despre o comanda

# Clasa
celmarket\Email\EmailCommunication

# Metoda
getOrderContact

# Parametri
* orders_id = ID-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = fir de discutie pentru o intrebare -> array
  * (element din array) = intrebare/raspuns
      * pentru type = 0 - intrebare
          * id = id-ul raspunsului
          * client = numele clientului
          * message = mesajul clientului
          * date = data mesajului
          * type = tipul mesajului
       * pentru type = 1
          * message = mesajul afiliatului
          * data = data mesajului
          * type = tipul mesajului`

# Exemplu