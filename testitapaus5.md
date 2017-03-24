### Testitapaus ID  : TCID0005

  * Testitapauksen suunnittelija: Paavo
  * Testitapauksen hyväksyjä: Paavo
  * Luontipvm : 24.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Paavo - testitapaus luotu

### Testitapauksen kuvaus

Kun käyttäjä on kirjautunut ulos, takaisin ei pitäisi päästä painamalla "edellinen" nappulaa.

### Lähde testille

Ominaisuus3

### Alkutilanne (Pre-state): 

* Palvelu toiminnassa
* Pääsy palveluun(tunnukset)
* Kirjautunut palvellun

### Testiaskeleet (Test Steps)

 1. Kirjaudu palveluun 
 2. Kirjaudu palvelusta ulos
 3. Paina "edellinen" - Ei pääse sisään?
 4. Vaihda selainta
 5. Toista

### Huomioitava testin aikana

* Huomio 1 - Käytä eri selaimia

### Testin lopputilanne (End-State)

Palvelusta uloskirjautminen on "lopullinen" eli ei pääse takaisin "edellistä" painamalla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS