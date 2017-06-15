# Testaussuunnitelma  

## Projektin esittely

Projektina tuotettiin imageboard, joka toimii kaikilla käyttöjärjestelmillä ja mobiililaitteilla. Imageboard on toiminnaltaan yksinkertainen, toimiva ja vakaa.

## Testaaminen

Projektin testaamiseen käytetään Amd 64 arkkitehtuurin perustuvaa laitteistoa, jossa asennetuna käyttöjärjestelmänä on Linux Ubuntu 16.4 Lts ja testaamiseen soveltuvaa ohjelmistoa Robotframework ja Selenium2library. Imageboard testataan regressio testauksella.

## Testattavat ominaisuudet

### Feature 1. Kirjautuminen palveluun
  
**Case:** Käyttäjä kirjautuu palveluun omalla käyttäjätunnuksella.

**Automatisoitu:** Kyllä

**Tarvittavat testityökalut:** Robotframework, Selenium2Library

**Esivaatimukset:** Palvelin tulee olla päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Test stepit:**

1. Robotframework menee sivulle. 
2. Robotframework luo palveluun  käyttäjätunnuksen.
3. Robotframework syöttää luodun tunnuksen.
4. Kirjautuminen palveluun onnistuu.

**Testaus:** Robotframework luo tunnukset ja testaa pystyykö käyttäjä kirjautumaan sivulle

**Haluttu lopputulos:** Tunnusten luominen onnistuu  

**Testi: Hyväksytty.**



  

### Feature 2. Kirjautunut käyttäjä voi tarkistaa postausten määrän
    
**Case:** Käyttäjä kirjautuu palveluun ja tarkistaa postaukset.  

**Automatisoitu:** Kyllä

**Tarvittavat testityökalut:** Palvelin tulee olla päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Esivaatimukset:** Palvelin tulee olla päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Test stepit:**
1. Robotframework menee palvelun verkkosivulle.
2. Robotframework kirjautuu palveluun toimivalla käyttäjätunnuksella.
3. Robotframework kokeilee tarkistaa postaukset. 


**Testaus:** Robotframework kirjautuu palveluun ja tarkistaa postaukset.  

**Odotettu lopputulos:** hyväksytty, jos kirjautuminen onnistuu ja postaukset näkyvät. 

**Testi:Hyväksytty.**


  
### Feature 3. Salasanan vahvuus  
   
**Case:** Salasanan oltava riittävän vahva, ettei sitä voi arvata  

**Automatisoitu:** Kyllä

**Tarvittavat testityökalut:** Robotframework, Selenium2Library

**Esivaatimukset:** Palvelin päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Test stepit:**
1. Robotframework menee sivulle.
2. Robotframework syöttää käyttäjätunnuksen.
3. Robotframework syöttää salasanoja satunnaisesti.

**Testaus:** Robotframework yrittää arvata salasanaa.   

**Odotettu lopputulos:** Hyväksytty, jos salasana on pitävä.

**Testi: Hyväksytty.**  



### Feature 4. Käyttäjä ei voi rekisteröityä olemassa olevalla käyttäjätunnuksella

**Case:** Käyttäjä luo henkilöhtaiset tunnukset

**Automatisoitu:** Kyllä

**Tarvittavat testityökalut:** Robotframework, Selenium2Library

**Esivaatimukset:** Palvelin tulee olla päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Test stepit:**
1. Robotframework menee sivustolle.
2. Robotframework yrittää luoda jo olemassa olevaa käyttäjätunnusta.



**Testaus:** Robotframework yrittää luoda jo olemassa olevat käyttäjätunnukset

**Odotettu lopputulos:** Hyväksytty, jos jo olemassaolevien tunnusten rekisteröinti ei onnistu. 

**Testi: Hyväksytty.**


 
### feature 5. Käyttäjä voi aloittaa aiheen ja nähdä muiden mielipiteet aiheesta

**Case:** käyttäjä aloittaa aiheen

**Automatisoitu:** Kyllä

**Tarvittavat testityökalut:** Robot framework, Selenium2Library¨

**Esivaatimukset:** Palvelin päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa

**Test stepit:**
1. Robotframework menee sivustolle
2. Robotframework kirjautuu sivustolle toimivalla tunnuksella.
3. Robotframework aloittaa uuden aiheen.  
4. Robotframework testaa muiden kommenttikentän.  


**Testaus:** robotframework käyttää tekstikenttää

**Odotettu lopputulos:** Hyväksytty, jos Robotframework pystyy käyttämään tekstikenttää. 

**Testi: Hyväksytty.**


  
### Feature 6. käyttäjä voi kommentoida muiden postauksia

**Case:** käyttäjä kommentoi muiden postauksia

**Automatisoitu:** Kyllä

**Tarvittavat testityökalut:** Robot framework, Selenium2Library

**Esivaatimukset:** Palvelin päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Test stepit:**
1. Robotframework menee sivustolle.
2. Robotframework kirjautuu sisälle toimivalla käyttäjätunnuksella.
3. Robotframework yrittää kommentoida muiden postauksia.

**Testaus:** Robotframework käyttää tekstikenttää

**Odotettu lopputulos:** Hyväksytty, jos tekstikentän käyttäminen onnistuu.

**Testi: Hyväksytty.**


  
### Feature 7. Kuvien upottaminen tekstiin.

**Case:** Käyttäjä voi upottaa kuvia tekstin joukkoon.

**Automatisoitu:** Kyllä.

**Tarvittavat testityökalut:** Robotframework, Selenium2Library

**Esivaatimukset:** Palvelin päällä, ohjelmistot ja laitteet päivitetyt ja toiminnassa.

**Test stepit:**
1. Robotframework menee sivustolle.
2. Robotframework kirjautuu sisälle toimivalla käyttäjätunnuksella ja salasanalla.
3. Robotframework upottaa kuvan tekstin sekaan.

**Testaus:** Robotframework upottaa kuvan tekstin sekaan.

**Odotettu lopputulos:** Hyväksytty, jos kuvan upotus onnistuu.

**Testi: Hyväksytty.**



### Feature 8. Lankojen suosikkeihin lisäämisen mahdollisuus.

**Case:** Käyttäjä voi merkitä lankoja suosikeiksi.

**Automatisoitu:**

**Tarvittavat testityökalut:** Robotframework, Selenium2Library.

**Esivaatimukset:** Palvelin päällä, ohjelmistot ja laitteet päivitetyt ja tominnassa.

**Test stepit:**
1.Robotframework navigoi sivustolle.
2. Robotframework kirjautuu sivustolle käyttäjätunuksella ja salasanalla.
3. Robotframework merkkaa langan suosikiksi.

**Testaus:** Robotframework merkkaa langan suosikiksi.

**Odotettu loputulos:** Hyväksytty, jos langan merkkaaminen suosikiksi onnistuu. 

**Testi: Hyväksytty.**



