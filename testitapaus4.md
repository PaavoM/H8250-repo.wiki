### Testitapaus ID  : TCID0004

  * Testitapauksen suunnittelija: Paavo
  * Testitapauksen hyväksyjä: paavo
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 24.03.2017 - Paavo - testitapaus luotu

### Testitapauksen kuvaus

Testataan ettei voi syöttää liian lyhyttä salasanaa

### Alkutilanne (Pre-state): 

* Palvelu toiminnassa
* Pääsy palveluun(tunnuket)

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Syötä 4 merkkiä pitkä uusi salasana - pass?
 2. syötä 3 merkkiä pitkä uusi salasana - error?
 3. syötä 2 merkkiä pitkä uusi salasana - error? 
 4. syötä 1 merkkiä pitkä uusi salasana - error? 
 5. syötä 0 merkkiä pitkä uusi salasana - error?
 6. syötä 17 merkkiä pitkä uusi salasana - error?

### Huomioitava testin aikana

* Huomio 1 - Salasanan maksimipituus on 16
* Huomio 2 - Salasanan minipituus on 4

### Testin lopputilanne (End-State)

Palveluun ei voi syöttää liian lyhyttä tai pitkää salasanaa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS