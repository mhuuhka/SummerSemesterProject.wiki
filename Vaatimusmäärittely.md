## Materiaalin luokittelu
Materiaali on luokiteltu julkiseksi.

## Oikeudet
Tuotteen oikeudet kuuluvat projektiryhmälle, johon kuuluu: Mikko Huuhka, Victoria Jelijeseva, Valtteri Kause ja Ilkka Sirniö.

## Tilaaja

Sanna Määttä, Turun ammattikorkeakoulu


# Johdatus

Tämä vaatimusmäärittely on kirjoitettu osana Ohjelmistotuotannon käytännöt ja mallintaminen kurssia.   
 
Projektin tilaaja, eli kurssin opettaja on ohjeistanut ohjelmistoprojektin onnistumiseksi seuraavat vaatimukset:
  
"************************Ohjeet aiheen valintaan************************

`Kukin ryhmä saa keksiä itselleen tehtävänannon  

Ohjelman tulee tehdä (tai ohjelmalla voi tehdä) jotain konkreettista  

Ohjelmassa tulee olla vähintään 4 toimintoa  

Ohjelma toteutetaan jollakin korkean tason ohjelmointikielellä (html ei ole ohjelmointikieli vaan merkkauskieli)  

Valitkaa sellainen harjoitustyöaihe, jonka osaatte myös koodata!  

Ohjelmaa ei ole toteutettu ennen (harjoitustyönä tai muuna projektina) eikä se ole minkään muun kurssin harjoitustyö` 

**Ohjeet harjoitustyön toteuttamiseen**


`Ohjelman tulee toimia oikein  

Ohjelman tulee käsitellä virhetilanteet asiallisesti (esimerkiksi tulostaa käyttäjälle virheilmoituksen)  

Ohjelmassa saa olla graafinen käyttöliittymä, mutta myös tekstipohjainen käy  

Ohjelmakoodin tulee noudattaa tyyliopasta ja hyviä ohjelmointikäytäntöjä  

Koodin saa toteuttaa itse valitsemallanne ohjelmointikielellä ja ohjelmointiympäristöllä"  `


## Esittely
Projektin lähtökohta on tuottaa ns. Imageboard, johon käyttäjä voi postata ja vaihtaa ajatuksia muiden rekisteröityjen käyttäjien välillä.


## Teknologiat

Software:
* Python, ohjelmointikieli ja kirjasto
* Django, Pythonin framework web devaamiseen
* Sqlite3, muistinvarainen tietokanta lokaaliin ajoon
* Git, Versionhallinta ja helpottamaan ryhmätyöskentelyä
* Robot framework, automatisoituun testaamiseen
* Jenkins, testien automatisointiin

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

* Käyttäjänä voin kirjautua palveluun, jotta palvelussa tekemäni muutokset tallentuvat tililleni

* Käyttäjänä voin aloittaa aiheen, jotta näen muiden mielipiteen aiheesta

* Käyttänänä voin kommentoida toisten käyttäjien aiheita, jotka kiinnostavat

* Kirjautuneena käyttäjänä voin tarkistaa omien postausteni määrän

* Käyttäjä ei voi rekisteröityä valmiiksi varatulla käyttäjätunnuksella

* Käyttäjän salasana on tarpeeksi vahva, jotta sitä ei voi arvata

* Käyttäjä pystyy lisäämään langan suosikkeihin myöhempää seuraamista varten

* Käyttäjä voi lisätä kuvia omalta koneeltaan.

## Ei toiminnalliset vaatimukset
 *  Siirettävyys(portability), valmis tuote on alustariippumaton.  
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
