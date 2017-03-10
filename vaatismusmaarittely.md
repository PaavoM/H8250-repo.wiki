# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

### Palvelukuvaus

### Vaatimusmäärittelytyön tilaaja

Karo Sahanen / narsuman & pave

### Vaatimusmäärittelyn toimittaja

Paavo Manninen

## Asiakastarina

Opiskelija aka asiakas on kovalla työllä yhdessä ohjaajien ja opinnäytetyön tilaajan kanssa saanut työnsä päätökseen ja homma alkaa olla arvostelua vaille valmis. Opiskelija palauttaa työnsä palveluun, jossa kukin taho antaa oman arvostelunsa. Arvioita antavat ohjaajat 1 ja 2, koulutustavaava, vertainen ja tottakai myös työn tilaaja. Opiskelijalle prosessi on vaivatonta eli lisätoimia ei vaadita. Järjestelmä pyrkii pitämään asiakkaan ajantasalla ja kun prosessi on valmis työ viedään vielä lautakunnalle arvosteltavaksi. 

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

![](https://i.imgur.com/AMCkmG5.png)

###Profiilikuvaukset
Järjestelmää tulee käyttämään erilaisia ihmisiä. Sovelluksen monenlaiseen käyttöön on hyvä varautua
määrittelemällä muutama [profiilikuvaus.](profiilit)
## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/GKeioVb.png)

## Yleiset käyttötapaukset (General Use Cases)
## KÄYTTÖTAPAUKSEN NIMI esim. *Käyttäjätietojen muutos*

Yleiskuvaus	Kuvataan lyhyesti mikä on käyttötapauksen tarkoitus/ tehtävä. 
Esim. Käyttäjä lisää, muuttaa tai poistaa tietoja

## Kuva

![Use Case 1](http://i.imgur.com/AwKi6RD.jpg)
![Use Case 1](http://i.imgur.com/8KFJ5ch.jpg)
###Laatija	Kirjataan laatijan nimi.

  * Päiväys / Versio	Kirjataan laatimispäivä ja versio.
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	esim. käsittelijä	Luku- ja kirjoitusoikeudet
  * rooli 2	esim. toinen järjestelmä	Luku- ja kirjoitusoikeudet
  * rooli 3	esim. pääkäyttäjä	Kaikki oikeudet

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

  * 1	Esim. Käsittelijä syöttää ja tallentaa asiakkaan uudet osoitetiedot järjestelmään.
  * 2	Esim. Järjestelmä tarkistaa osoitetietojen oikeellisuuden (muodollinen tarkistus).
  * 3	Esim.Järjestelmä hakee yleisrekisterijärjestelmästä (esim VTJ) asiakkaan osoitetiedot. Järjestelmä vertailee osoitetietoja.
(P1)
  * 4	Esim. Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * 5	

### Poikkeukset
 
   * P1	

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.



# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
| ID | Vaatimuksen kuvaus | Osa-alue | Kuka vastaa? |
| :-:|:-:|:-:|:-:|  
| REQ001 | Opiskelijatunnuksilla kirjautuminen | Käytettävyys | Ohjelmoija | 
| REQ002 | Oppilas/asiakas ei voi käyttää palvelua ilman tunnuksia | Tietoturva | Ohjelmoija  | 
| REQ003 | Opettaja ei voi käyttää palvelua ilman tunnuksia | Käytettävyys | Ohjelmoija  | 
| REQ004 | Opiskelija pystyy seuraamaan arvostelun etenemistä | Käytettävyys | Ohjelmoija  |
| REQ005 | Opettaja pystyy seuraamaan arvostelun etenemistä | Käytettävyys | Ohjelmoija  | 
| REQ006 | Palvelu lähettää uniikit "kutsulinkit" opettajille | Käytettävyys | Ohjelmoija | 
| REQ007 | Palvelu lähettää uniikit "kutsulinkit" työn tilaajalle| Käytettävyys | Ohjelmoija | 
| REQ008 | Palvelu lähettää uniikit "kutsulinkit" vertaiselle | Käytett | Ohjelmoija | 
| REQ009 | Linkit poistuvat käytöstä kun arvostelu on valmis | Käytett | Ohjelmoija |
| REQ010 | Arviointiprosessin valmistuttua ilmoitukset lähetetään kaikille osapuolille | Käytett | Ohjelmoija | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
### Suorituskyky? (Performance)
| ID | Vaatimuksen kuvaus | Osa-alue | Kuka vastaa? |
| :-:|:-:|:-:|:-:|  
| REQ001 | Sivu on kevyt | Käytettävyys | Ohjelmoija | 
| REQ002 | Vaste-aika | Käytettävyys | Ohjelmoija |

### Luotettavuus?
| ID | Vaatimuksen kuvaus | Osa-alue | Kuka vastaa? |
| :-:|:-:|:-:|:-:|  
| REQ001 | Tietokanta on varmuuskopioitu| Luetettavuus | Ylläpitäjä | 
| REQ002 | Ei mainoksia | Luetettavuus | Ohjelmoija | 
### Tietoturva?
| ID | Vaatimuksen kuvaus | Osa-alue | Kuka vastaa? |
| :-:|:-:|:-:|:-:|  
| REQ001 | HTTPS salaus | Tietoturva | Ohjelmoija  | 
| REQ002 | "jako-linkit" uniikkeja ja tarpeeksi bittejä arvailun välttämiseksi | Tietoturva | Ohjelmoija | 
### Käytettävyys
| ID | Vaatimuksen kuvaus | Osa-alue | Kuka vastaa? |
| :-:|:-:|:-:|:-:|  
| REQ001 | Moni-alustatuki | Käytettävyys | Ohjelmoija |
| REQ002 | Dynaaminen rakenne | Käytettävyys | Ohjelmoija | 

## Palvelu MockUp-prototyyppi
[Protyyppi löytyy tästä FluidUi linkistä](https://www.fluidui.com/editor/live/preview/p_zlPwLB8QTBFn8QmUKDEK7OuSxVKzJl7p.1487929414716)
## Tarttumapinta

## Tärkeimmät tunnistetut ominaisuudet (Features)
## Julkaisun suunnitelma
# Palvelun/ohjelmiston arkkitehtuuri 
## Yleinen sijoittelunäkymä (Deployment diagram )
# Arkkitehtuuriin/teknologiaan liityvät vaatimukset
## Ylläpito (Maintenance)
## Yleinen tietokantakuvaus (Database ER-diagram)
# Testauksen vaatimukset (Testing requirements)
## Testattavuus
# Tunnistetut riskit ja testikohteet
## Dokumentit, standardit ja lähteet