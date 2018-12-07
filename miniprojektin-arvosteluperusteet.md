Miniprojektista saa maksimissaan 10 kurssipistettä (laskarit 10 pistettä ja koe 20 pistettä)

* [kolmannen sprintin arvosteluperusteet](https://github.com/mluukkai/ohjelmistotuotanto2018/wiki/miniprojektin-arvosteluperusteet#sprintin-3-arvosteluperusteet)
* [neljännen sprintin arvosteluperusteet](https://github.com/mluukkai/ohjelmistotuotanto2018/wiki/miniprojektin-arvosteluperusteet#sprintin-4-arvosteluperusteet)
* [lopputoimet](https://github.com/mluukkai/ohjelmistotuotanto2018/wiki/miniprojektin-arvosteluperusteet#lopputoimenpiteet)

Miniprojektista saatavat kurssipisteet määräytyvät seuraavasti
* jokaisesta sprintistä on jaossa **ryhmälle**  2.5 kurssipistettä
  * ensisijainen arvostelukriteeti on prosessin seuraaminen, tasainen eteneminen ja ohjelmaan toteutettujen ominaisuuksien laatu
  * toteutettujen ominaisuuksien määrän merkitys arvostelussa on pienempi
  * tarkemmat sprinttikohtaiset arvosteluperusteet alla
* jokainen opiskelija saa oletusarvoisesti ryhmälle annetut sprintin pisteet 
* pisteitä voidaan kuitenkin skaalata +-1:llä pisteellä
* skaalaus perustuu seuraaviin seikkoihin
  * projektin lopussa annettava anonyymi vertaispalaute
  * osallistuminen asiakastapaamisiin 
    * ilman ennalta ilmoitettua hyvää perustetta poissaololle, skaalataan automaattisesti -1:llä
  * ryhmän github-repositoriossa näkyvät commitit
    * [varmista, että committisi näkyvät githubissa oikein](https://github.com/mluukkai/ohjelmistotuotanto2018/wiki/miniprojektin-arvosteluperusteet#varmista-että-commitisi-näkyvät-githubissa-oikein)
  * työn tasainen edistäminen
  * loppuraportti
* perusteeton osallistumattomuus sprinttiin johtaa miniprojektisuorituksen hylkäämiseen

## Ensimmäisen sprintin arvosteluperusteet:

Projekti tulee olla rekisteröity osoitteeseen https://studies.cs.helsinki.fi/courses/#ohtu2018
* **yksi ryhmäläinen** kirjautuu järjestelmään, menee välilehdelle miniprojects
  * luo projektin _create project_ -napista avautuvasta lomakkeesta
  * ja jakaa muille ryhmäläisille luodin projektin id:n
* **muut ryhmäläiset** kirjautuvat järjestelmään ja liittyvät id:n avulla ryhmään _join project_ -napista avautuvasta lomakkeesta

**Jokaisen ryhmäläisen on oltava rekisteröitynyt projektiin viimeistään ensimmäisen sprintin asiakaspalaverissa.** 

Linkit projektin backlogeihin ja muihin dokumentteihin (ja niihin tulee olla koko maailmalla lukuoikeus), ja travisiin tulee laittaa projektin githubin README:hen!

### pisteitä kertyy seuraavista asioista

* (0.5p) product backlog 
  * backlog on DEEP (storyjä ei tarvitse estimoida)
* (0.5p) sprintin 1 backlog
  * sprintiin valitut user storyt jaettu teknisen tason taskeiksi
  * päivittäinen jäjellä oleva työmäärä arvioitu taskeittain
  * burndown-käyrä olemassa
  * jokaiseen taskiin on merkitty sen tekijä(t)
* (0.5p) sprintiin 1 valittujen storyjen hyväksymisehdot kirjattu
* (0.5p) testaus
  * toteutettua koodia on yksikkötestattu kohtuullisella tasolla
  * ainakin jossain storyssä hyväksymäehtojen testausta (cucumber)	
* (0.5p) jatkuva integraatio
  * koodi githubissa
  * travis suorttaa ainakin yksikkötestit
* (0.5p) toteutus
  * ainakin _yksi_ sprintin tavoitteeseen sovituista storyistä toteutettu Definition of donen mukaisella tasolla
* (0.25p) työtä tehty tasaisesti
  * kaikki ei saa olla yhtenä päivänä tehty
* (0.25p) github readme:
  * readmesta löytyy linkki backlogeihin
  * definition of done kirjattu eksplisiittisesti 
  * linkki travisiin ja sovellukseen jos kyse web-sovelluksesta
  * jos kyse työpöytäsovelluksesta, ohjelman asennus- ja käyttöohje

Sprintin maksimi on 2.5 pistettä.

## Sprintin 2 arvosteluperusteet

### pisteet jakautuvat seuraavasti

* (0.25p) product backlog 
  * backlog on DEEP (storyjä ei tarvitse estimoida)
* (0.25p) sprintin 2 backlog
  * sprintiin valitut user storyt jaettu teknisen tason taskeiksi
  * päivittäinen jäjellä oleva työmäärä arvioitu taskeittain
  * burndown-käyrä olemassa
  * jokaiseen taskiin on merkitty sen tekijä(t)
* (0.25p) sprintiin 2 valittujen storyjen hyväksymisehdot kirjattu
* (0.5p) kattavahko testaus yksikkö- ja storytasolla
* (0.25p) jatkuva integraatio
  * travis suorittaa testit
* (0.25p) githubin README:stä linkki testikattavuusraporttiin
* (0.5p) suurin osa sprintin user storyistä toteutettu Definition of donen mukaisella tasolla
* (0.25p) toimiva, demossa näytettävä versio on _tagatty_ (tagilla sprintti2) ja siitä on luotu GitHubiin [release](https://help.github.com/articles/creating-releases/). 
  * Jos kyseessä on konsolisovellus, releaseen liitetään projektin ajettava jar-tiedosto

Sprintin maksimi on 2.5 pistettä.

## Sprintin 3 arvosteluperusteet

Samat vaatimukset kuin viime viikolla, mutta muutama lisävaatimus ja huomio:

Jaossa on 2.5 kurssipistettä. Pisteytys jakautuu seuraavasti:
* (1p) Prosessi (backlogit, työ etenee tasaisesti, release) 
  * Kaikki asiakkaan esittämät vaatimukset löytyvät backlogilta (User Stories, Acceptance criterias)
  * Product backlogissa jokaisesta storystä linkki cucumber-hyväksymiskriteereihin
  * Asiakkaalle demottavan sovellusversion mukainen release tehty githubiin
    * Jos sovellus suoritetaan komentoriviltä, tulee käynnistysohjeen kertoa mistä löytyy ohjelman uusimman version _jar_-tiedosto 
    * Jos kyse web-sovelluksesta, riittää sovelluksen osoite
* (1p) Koodi, käytänteet, testaus ja jatkuva integraatio
  * Sovellus on tuotannossa. Master branch = tuotanto. Pushaus masteriin ei saa rikkoa testejä.
  * Testauskattavuus riittävällä tasolla
  * Hyväksymiskriteerit kattavasti testattu - huom. validoinnit!
  * Linkki testikattavuusraporttiin
* (0.25p) Asiakkaan toivoma toiminnallisuus
* (0.25p) Demoon valmistauduttu hyvin
  * Demon pitäjä sovittu etukäteen
  * Demot esittelevät sprinttiin valitut User Storyt hyväksymiskriteereineen
  * Testidatassa _asdfasdf, 1234, matti meikäläinen_ jne. puppudata kielletty

## Sprintin 4 arvosteluperusteet

* Tiimin ilmoittauduttava loppudemoon!
* (0,5p) Prosessi (backlogit, työ etenee tasaisesti, release)
  * _samat vaatimukset kuin viime viikolla_
* (0,75p) Koodi, käytänteet, testaus ja jatkuva integraatio
  * _samat vaatimukset kuin viime viikolla_
* (0.75p) Koodin sisäinen laatu
  * Projektin koodi heijastaa luennolla 8 ja [oliosuunnittelumateriaalissa](https://github.com/mluukkai/ohjelmistotuotanto2018/blob/master/web/oliosuunnittelu.md) läpikäytyjä koodin laatuattribuutteja (kapselointi, koheesio, riippuvuuksien vähäisyys, toisteettomuus, testattavuus, selkeys)
* (0.5p) Demoon valmistauduttu hyvin
  * _samat vaatimukset kuin viime viikolla_

## Lopputoimenpiteet


### vertaispalaute

* Arvosteluperusteiden alussa mainittu henkilökohtainen pisteytys perustuu mm. vertaispalautteeseen
* Jokaisen ryhmäläisen tulee antaa vertaispalaute viimeistään ma 17.12. klo 23:59
  * Vertaispalautteen antamattomuus johtaa automaattisesti jokaisesta sprintistä -1 henkilökohtaiseen pistemenetykseen
* vertaispalautteen antaminen tapahtuu [tehtävänpalautussovelluksen](https://studies.cs.helsinki.fi/courses/#/ohtu2018/miniproject) miniproject-tabissa

### Vertaispalautteen lisäksi ryhmä laatii projektin kulusta pienen raportin (noin 2 sivua)

*  kerrataan jokaisen sprintin aikana kohdatut ongelmat (prosessiin-, projektityöskentelyyn- ja teknisiin asioihin liittyvät)
* mikä sujui projektissa hyvin, mitä pitäisi parantaa seuraavaa kertaa varten
* mitä asioita opitte, mitä asioita olisitte halunneet oppia, mikä tuntui turhalta
* jos raportti puuttuu: -2p
* raportti palautetaan lisäämällä raporttiin linkki projektin Githubin Readme:hen
* raportista tulee ilmetä jokaisen projektiin osallistuneen nimi
* **raportin deadline 22.12. klo 23.59**

## varmista, että commitisi näkyvät githubissa oikein

Koska Githubiin tehtävien commitien määrä (ja laatu) vaikuttaa henkilökohtaisiin pisteisiin, varmista, että olet konfiguroinit email-osoitteesi gitiin ks. [lh1 tehtävä 2](https://github.com/mluukkai/ohjelmistotuotanto2018/blob/master/laskarit/1.md#2-githubiin), ja että commitatessasi ryhmäsi repositorioon tunnuksesi näkyy oikein repositorion commit-listalla, ja että tunnuksesi tulee repositorion [contributors](https://github.com/mluukkai/ohjelmistotuotanto2017/graphs/contributors)-listalle.

On suositeltavaa, että jokainen tekee (omalta koneeltaan) heti alussa yhden testicommitin ja tarkastaa, että Git on konfiguroitu oikein.

## commitit kadoksissa

Jos committisi yhteydessä näkyy (gitin email-osoitteen konfiguroinnista huolimatta) harmaa symbooli kuten seuraavista alempi

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit1.png)

Klikkaa harmaan commitin nimeä katso mikä on email-osoite, joka commitiin liittyy mutta mitä github ei tunnista osoitteeksesi.

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit2.png)

Lisää osoite _settings_-valikosta:

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit3.png)