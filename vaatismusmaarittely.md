# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#k%C3%A4ytt%C3%B6tapaukset)
* [Yleiset toiminnalliset vaatimukset](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/PaavoM/H8250-repo/wiki/vaatismusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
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
### Tarttumapinta
![](http://i.imgur.com/1aSgc2W.jpg)
##Käyttötapaukset
* Palvelun kannalta tärkeät käyttötapaukset yhteiskuvassa (Use Case Diagram)
![Use Case 1](http://i.imgur.com/AwKi6RD.jpg)
![Use Case 2](http://i.imgur.com/8KFJ5ch.jpg)

| Käyttötapaus | Nimi | 
|:-:|:-:|
| Käyttötapaus1 | [Tunnusten luominen](käyttötapaus1) | 
| Käyttötapaus2 | [Arvostelun merkitseminen](käyttötapaus2) |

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
(Ominaisuus1)[ominaisuus1]

(Ominaisuus2)[ominaisuus2]

(Ominaisuus3)[ominaisuus3]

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