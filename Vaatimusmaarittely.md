# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Vaatimusmäärittelydokumentin tarkoitus on kuvata ohjelmistoprojektin tavoitteita ja vaatimuksia.
Tässä dokumentissa määritellään miten lopullisen ohjelmiston tulisi toimia ja millä keinoilla nämä toiminnallisuudet saavutetaan.

### Palvelukuvaus

Palvelun tarkoitus on helpottaa opinnäytetyön arviointiprosessia. 
Vanha arviointiprosessi on ollut erittäin työläs sekä opiskelijalle, että ohjaajille ja siksi tarkoituksena on sulauttaa nämä toiminnot helppokäyttöiseen palveluun.

Palvelun oletetaan olevan käytettävissä esim. verkkopalvelulla. Tämä helpottaa kaikkien osapuolien työtä, kun arviointia ja ohjausta voidaan toteuttaa palvelun kautta.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

JAMK:n Ohjelmistosuunnittelu ja -testauskurssin opiskelijat.

## Opiskelijan asiakastarina

Opiskelija sopii yrityksen edustajan kanssa mahdollisen opinnäytetyön aiheen. Opiskelija toimittaa aiheen koulutusvastaavalle hyväksyttäväksi. Koulutusvastaava hyväksyy aiheen ja opiskelijan työlle valitaan kaksi ohjaajaa. Opiskelija toimittaa opinnäytetyön raportista versioita ohjaajille, kunnes nämä arvioivat työn olevan valmis.
Tämän jälkeen työ menee arviointiryhmälle arvosteluun, mihin opiskelija toimittaa myös työstään itsearvion. Tämän jälkeen opiskelija jää odottamaan arvostelun tuloksia. 
 

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

### Sidosryhmäkuva (Stakeholder map)
 
![](http://i.imgur.com/oSFwGDR.png)  
[Linkki Stakeholder Map-sivulle](https://github.com/JanneJarvine/TTOS0100/wiki/Stakeholder-Map)

### Asiakasprofiilit:

[Martti Marsu](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakasprofiili#Martti-Mursu) <br />  
[Hermanni Hiiri](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakasprofiili#hermanni-hiiri) <br />  
[Karoliina Karhu](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakasprofiili#karoliina-karhu) <br />  
[Tellervo Turska](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakasprofiili#tellervo-turska) <br />  
[Juhani Jullikka](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakasprofiili#juhani-jullikka) <br />  
[Rita Repulsa](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakasprofiili#rita-repulsa)


## Asiakaspolku (Customer Journey)

### Opiskelijan asiakaspolku 
![](http://i.imgur.com/VmriYtl.png)
[Muut asiakaspolut](https://github.com/JanneJarvine/TTOS0100/wiki/Asiakaspolku)

<!-- ### Työn tilaajan asiakaspolku
![](http://i.imgur.com/iyNFBFq.png)
### Koulutusvastaavan asiakaspolku
![](http://i.imgur.com/DepIWfg.png)
### Ohjaajien 1 ja 2 asiakaspolku
![](http://i.imgur.com/lHXyW59.png)
### Vertaisopiskelijan asiakaspolku
![](http://i.imgur.com/CKs2XUX.png) -->

## Yleiset käyttötapaukset (General Use Cases)

![](http://i.imgur.com/KYPq9vr.png)
[Käyttötapaus 1: Palveluun kirjatuminen](https://github.com/JanneJarvine/TTOS0100/wiki/KT1-kirjautuminen) <br />
[Käyttötapaus 2: Opinnäytetyön ohjaus](https://github.com/JanneJarvine/TTOS0100/wiki/KT2-ohjaus) <br />
[Käyttötapaus 3: Opinnäytetyön arviointi](https://github.com/JanneJarvine/TTOS0100/wiki/KT3-arviointi) <br />

## Touchpoint-kuvaaja
![](http://i.imgur.com/fSoUi5U.png)

## Palvelun yleiset toiminnalliset vaatimukset

| Vaatimus-ID | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| VA001 | Palveluun pystyy kirjautumaan JAMK:n tunnuksilla | Toiminnallisuus |
| VA002 | Käyttäjät näkevät vain heille tarkoitettua sisältöä | Tiedonhallinta |
| VA003 | Opiskelija voi seurata arviointeja | Toiminnallisuus |
| VA004 | Ohjaaja voi seurata työn edistymistä | Toiminnallisuus|
| VA005 | Palvelu lähettää kutsun työn arviointiin | Ilmoitukset |
| VA006 | Arviointiin osallistuvien tietoja täytyy pystyä muokkaamaan | Tiedonhallinta |
| VA007 | Palvelussa täytyy olla käyttöohjeet | Toiminnallisuus |
| VA008 | Oppilas antaa työntilaajan sekä vertaisopiskelijan tiedot | Tiedonhallinta |
| VA009 | Dokumentit täytyy olla luettavissa palvelussa | Toiminnallisuus |
| VA010 | Opinnäytetyö täytyy pystyä poistamaan | Toiminnallisuus |

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Vaatimus-ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | "ASAP"-tuotantotiimi | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa, koska johtajalla on moinen koneessaan! | totetuts |  "ASAP"-tuotantotiimi | P5 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi
[Mock up -prototyyppi ]()

## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


## Testaus

| Id | Testitapaus | kategoria | 
|:-:|:-:|:-:|:-:|
| []() | Vaatimus? | Käytettävyys | 
| []() | Vaatimus? | Käytettävyys | 
| []() | Vaatimus? | Käytettävyys | 




