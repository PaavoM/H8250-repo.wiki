### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Paavo Manninen
  * Testitapauksen hyväksyjä: Paavo Manninen
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 - paavo - testitapaus luotu

### Testitapauksen kuvaus
Testataan, että palvelu ei hyväksy väärässä muodossa olevia tiedostoja.

### Alkutilanne (Pre-state): 

* Palvelu on toiminnassa
* Pääsy palvelun sisälle(tunnukset)

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Lataa .txt muotoinen tiedosto palveluun - error?
 2. Lataa .doc muotoinen tiedosto palveluun - error? 
 3. Lataa .pdf muotoinen tiedosto palveluun - pass? 
 4. Lataa .xxx muotoinen tiedosto palveluun - error? 
 5. Lataa .xxx muotoinen tiedosto palveluun - error? 

### Huomioitava testin aikana

* Huomio 1 - Kokeile aina eri tiedostomuotoa

### Testin lopputilanne (End-State)

Palveluun ei voinut ladata kuin .pdf muotoisia tiedostoja.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS
