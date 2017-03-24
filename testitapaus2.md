### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Paavo Manninen
  * Testitapauksen hyväksyjä: Paavo manninen
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 - Paavo - testitapaus luotu

### Testitapauksen kuvaus

Testataan ettei palveluun voida ladata liian suuria tiedostoja. Tiedoston maksimikoko on 100Mt.

### Alkutilanne (Pre-state): 

* Palvelu toiminnassa
* Pääsy palveluun (tunnukset)

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Lataa palveluun tiedosto, jonka koko on alle 100Mt - pass?
 2. Lataa palveluun tiedosto, jonka koko on yli 100Mt - error?
 
### Huomioitava testin aikana

* Käytä .pdf muodossa olevia tiedostoja.

### Testin lopputilanne (End-State)

Palvelu hyväksyi alle 100Mt kokoiset tiedostot ja hylkäsi suuremmat.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS
