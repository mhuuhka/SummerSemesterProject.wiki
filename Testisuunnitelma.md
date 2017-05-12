# Testaussuunnitelma





## johdanto

Testattavan tuotteena on imageboard, jonka on valmistanut projektiryhmä johon kuuluu: Mikko Huuhka, Victoria Jelijeseva, Valtteri Kause ja Ilkka Sirniö.

## projektin esittely

Projektina tuotettiin imageboard, joka toimii kaikilla käyttöjärjestelmillä ja mobiililaitteilla. imageboard on toiminnaltaan yksinkertainen, toimiva ja vakaa.

## testaaminen

Projetin testaamiseen käytetään Amd 64 arkkitehtuurin perustuvaa laitteistoa, jossa asennetuna käyttöjärjestelmänä on Linux Ubuntu 16.4 Lts ja testaamiseen soveltuvaa ohjelmistoa Robotframework ja Selenium2library. imageboard testataan regressio testauksella.

## testattavat ominaisuudet
1.0 Käyttäjä voi kirjautua palveluun, jotta palvelun tiedot tallentuvat käyttäjätilille.  

1.1 Kirjautuminen onnistuu palveluun.  

1.2 Tiedot tallentuvat oikealle käyttäjätilille.  

2.0 Käyttäjä voi aloittaa aiheen ja nähdä muiden käyttäjien mielipiteen aiheesta.  

2.1 Kommenttikettä toimii halutusti.  

2.2 Muiden käyttäjien kommentointi toimii.  

3.0 Kirjautuneeena käyttäjä voi tarkastaa omien postausten määrän.  

3.1 Kirjautuminen toimii ja postausten määrä näkyy oikein.  

4.0 Käyttäjä ei voi rekisteröityä varatulla käyttäjätunnuksella.  

4.1 Varattujen tunnusten tunnistaminen toimii.  

4.2 Tulostaa virhe ilmoituksen varatun tunnuksen kohdalla.  

5.0 Käyttäjän salasana on riittävän vahva, jotta sitä ei voi arvata.  

5.1 Tarkistaa salasananan pituuden.  

5.2 tulostaa virheilmoituksen, jos salasana liian lyhyt.   
5.3 tulostaa virheilmoituksen hyväksymättömistä merkeistä.  
 

