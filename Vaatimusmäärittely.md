
## Dokumentin versio

0.1

## Materiaalinen luokittelu
Materiaali on luokiteltu julkiseksi.

## Oikeudet
Tuotteen oikeudet kuuluvat projektiryhmälle, johon kuuluu: Mikko Huuhka, Victoria Jelijeseva, Valtteri Kause ja Ilkka Sirniö.

## Tilaaja

Sanna Määttä, Turun ammattikorkeakoulu


# Johdatus

Tämä vaatimusmäärittely on kirjoitettu osana Ohjelmistotuotannon käytännöt ja mallintaminen kurssia.

## Esittely
Projektin lähtökohta on tuottaa ns. Imageboard, johon käyttäjä voi postata ja vaihtaa ajatuksia muiden rekisteröityjen käyttäjien välillä.


## Teknologiat

Software:
* Python, ohjelmointikieli ja kirjasto
* Django, Pythonin framework web devaamiseen
* Sqlite3, muistinvarainen tietokanta lokaaliin ajoon
* Git, Versionhallinta ja helpottamaan ryhmätyöskentelyä
* Robot framework, automatisoituun testaamiseen
* 

Hardware:
* sumsem.pythonanywhere.com palvelimena
* Jokaisen oma henkilökohtainen tietokone

## Laitevaatimukset

Varsinaisia vaatimuksia laitteille ei ole.

## Saavutettavuus, Ylläpidettävyys ja Turvallisuus  

Tuotteesta tehdään yksinkertainen, helposti ylläpidettävä ja salasanalla suojattu ympäristö käyttäjille.


## Kuormitus ja Operointi

pythonanywhere.com palvelin kestää pientä kävijämäärää. 

## Toiminnaliset vaatimukset
* Kirjautuminen käyttäjätunnuksella ja salasanalla palveluun.  
* Tekstikentän käyttäminen ja omien postausten tarkastaminen.  
* Vastaaminen muiden käyttäjien aloittamiin lankoihin.   

### User Stories

* Käyttäjänä voin kirjautua palveluun jotta palvelussa tekemäni muutokset tallentuvat tililleni

* Käyttäjänä voin aloittaa aiheen jotta näen muiden mielipiteen aiheesta

* Käyttänänä voin kommentoida toisten käyttäjien aiheita jotka kiinnostavat

* Kirjautuneena käyttäjänä voin tarkistaa omien postausteni määrän

* Käyttäjä ei voi rekisteröityä valmiiksi varatulla käyttäjätunnuksella

* Käyttäjän salasana on tarpeeksi vahva jotta sitä ei voi arvata

## Ei toiminnalliset vaatimukset
 *  siirettävyys(portability), valmis tuote on alustariippumaton.  
 *  Tietoturva, Käyttäjät yksilöidään käyttäjätunnuksella ja salasanalla.  
 * Ohjelmiston testaaminen.  
  

## Esimerkkejä toiminnoista

Tarkoitus on totetuttaa alla olevien linkkien mukainen sivusto, jonne voidaan lankoihin kirjoittaa vaikkapa omia mielipiteitä politiikasta, ilmaista omia mieliruokiaan, tai vaikkapa hakea vertaistukea omiin ongelmiin muilta käyttäjiltä.

ylilauta.org, suomalaisten nuorten nettikeskustelupalsta

* [ylilauta](https://ylilauta.org/ruokajajuoma/)

4chan.org, englanninkielinen, länsimaissa kenties tunnetuin chan-tyyppinen kuvafoorumi.

* [4chan](http://boards.4chan.org/g/)

## Aikataulu

[Trello](https://trello.com/b/gXIJX5I4/sprint1)

# Sidosryhmät ja asiakkaat

Asiakkaaksi voidaan määritellä kurssin vetäjä Sanna Määttä.

## Sidosryhmät

Projekti on monen eri suomen ammattikorkeakoulun opiskelijoiden yhteistyö, joten alla on lueteltu sidosryhmät:

* Jamk, Jyväskylän ammattikorkeakoulu
* TurkuAMK, Turun ammattikorkeakoulu
* Samk, Satakunnan ammattikorkeakoulu
