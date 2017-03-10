## Arvostelujen merkitseminen järjestelmään

Arvosteluja merkitsevät opiskelija, ohjaajat, vertainen, tilaaja sekä koulutusvastaava.

## Kuva
![usecase2](http://i.imgur.com/5aFUlDJ.jpg)
###Laatija	Paavo Manninen.

  * 10.30.2017 / 1.0
  * Arvostelujen merkitseminen

	
### Käyttäjäroolit

  * Opiskelija	kirjoitusoikeudet
  * Vertainen	kirjoitusoikeudet
  * Ohjaajat	Luku ja kirjoitusoikeudet
  * Tilaaja     kirjoitusoikeudet
  * Koulutusvastaava  Kaikki oikeudet

### Esitiedot/ehdot	
  * Tietokanta ja palvelu toiminnassa.
  * Käyttäjällä on tunnukset palveluun.
  * Käyttäjä on kirjautunut palveluun.
  * Opinnäytetyö on arvostelua vaille valmis.
  * Tilaajalle ja vertaiselle on lähetetty uniikkilinkki sivulle, jossa arvostelu tehdään. Muut käyttäjät voivat tarkastella omia töitänsä(opiskelija) ja vastuullensa kuuluvia töitä(ohjaajat, koulutusvastaava) vapaammin.

### Käyttötapauksen kuvaus

  * 1	Koulutusvastaava merkitsee opinnäytetyön olevan arvostelua vaille valmis. Merkintä menee tietokantaan ja arvostelukutsut lähtevät aikaisemmin mainituille tahoille.
  * 2	Opiskelijalle ja ohjaajille tulee ilmoitus, että työtä voi arvostella.
  * 3	Opiskelija, ohjaajat, vertainen, tilaaja sekä koulutusvastaava merkitsevät arvostelun järjestelmään. Arvostelut tallennetaan tietokantaan.(P1)
  * 4	Kun kaikki arvostelut on merkattu järjestelmään, koulutusvastaava hoitaa työn arvosteluineen eteenpäin.(P2)

### Poikkeukset
 
   * P1	= Arvostelukutsu kerkee erääntymään ennen arvostelun antamista.
   * P2 = Kaikkia arvosteluja ei ole vielä annettu.

	
### Lopputulos	

Opinnäytetyö on arvosteltu kokonaisuudessaan ja se on valmis jatkotoimenpiteitä varten.

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.
