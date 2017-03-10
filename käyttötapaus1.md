## Yleiset käyttötapaukset (General Use Cases)
## Käyttötapaukset opiskelijan näkökulmasta

Opiskelijalla on muutama eri toiminto käytettävissä palvelussa. Tärkein niistä on opinnäytetyön lataaminen palveluun
sekä yhteydenpito opettajiin ja ohjaajiin.

## Kuva
![usecase1](http://i.imgur.com/IU3KToz.jpg)
###Laatija	Paavo Manninen.

  * 10.30.2017 / 1.0
  * Tunnusten luominen

	
### Käyttäjäroolit

  * Opiskelija	Kaikki oikeudet
  * Opettaja	Kaikki oikeudet
  * Ylläpitäjä	Kaikki oikeudet

### Esitiedot/ehdot
  * Tietokanta ja palvelu toiminnassa.	
  * Käyttäjälla ei ole tunnuksia ja on painanut kirjautumissivustolla "luo tunnukset" linkkiä ja siirtynyt tunnusten luomissivulle.
 
### Käyttötapauksen kuvaus

  * Käyttäjä syöttää sähköpostin ja salasanan, jotka tallennetaan tietokantaan(P1)(P2).
  * Tietokanta ohjaa tiedon servereille, jotka lähettävät tilinvarmistusviestin sähköpostiin.
  * Kun tili on varmistettu, siitä jää tietokantaan merkintä.(P3)
  * Tunnukset ovat toiminnassa ja valmiina käyttöä varten.

### Poikkeukset
  * P1 = Samalle sähköpostille ei voi luoda kuin yhdet tunnukset.
  * P2 = Salasanan on oltava vähintään 4 merkkiä
  * P3 = Tili on varmistettava seitsemän (7) päivän kuluessa, tai tili poistuu toiminnasta.
	
### Lopputulos	

Käyttäjän luomat tunnukset on tallennettu tietokantaan ja niitä pystyy käyttämään kirjautumiseen. Asiaka

### Käyttötiheys

Tunnuksia luodaan muutamia päivittäin. Käytön 

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.
