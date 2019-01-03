## Tehtävä 1 (6p) 

Tehtävän arvioinut Kalle Ilves. Omasta arvioinnista voi tarvittaessa kysyä kalle.ilves@helsinki.fi 

## Tehtävä 2 (4p) 

Tehtävän arvioinut Niko Koivumäki. Omasta arvioinnista voi tarvittaessa kysyä niko.koivimaki@helsinki.fi

***(a) Ohjelmiston vaatimusten sanotaan jakautuvan toiminnallisiin ja ei-toiminnallisiin vaatimuksiin. Kerro mistä on kyse ja anna molemmista konkreettisia esimerkkejä.***

+ 0.75p : Toiminnalliset vaatimukset kertovat siitä mitä ohjelman tulee tehdä ja mitä sillä pitää voida tehdä. Toiminnalliset vaatimukset saadaan sidosryhmien edustajia haastattelemalla.
+ 0.75p : Ei toiminnallisilla vaatimukset kertovat siitä, että millä ehdoilla ohjelman tulee toimia. Ei toiminnalliset vaatimukset saadaan analysoimalla mahdollisia keskeisiä ristiriitoja ja toiminnallisten vaatimusten kattavuutta.
+ 0.5p : Käytännön esimerkit (esim. käyttötapaus toiminnallisissa vaatimuksissa, tietoturva tai skaalautuvuus ei toiminnallisissa)

### (b) Mitä tarkoitetaan vaatimusten validoinnilla? Miten vaatimusten validointi tapahtuu ketteriä menetelmiä käytettäessä? Entä vesiputousmallia käytettäessä?

+ 0.5p : Vaatimusten validointi on sitä, että varmistetaan vaatimusten vastaavan asiakkaan todellisia tarpeita.
+ 0.75p : Vesiputousmallissa asiakas katselmoi (termi hyvä olla!) määrittelydokumentaation ja näin varmistaa vaatimusten sopivuuden.
+ 0.75p : Ketterissä menetelmissä validointi tapahtuu aina iteraation päätteeksi. Aina näytetään toimivaa versiota.
+ ~ Vertailua vesiputouksen ja agilen välillä, esim siitä miten agilessa voidaan iteraatio kerrallaan muokata kehityksen suuntaa.

## Tehtävä 3 (4p) 

Tehtävän arvioinut Topi Laanti. Omasta arvioinnista voi tarvittaessa kysyä topi.laanti@helsinki.fi tai telegrammissa.

### Mitä tarkoitetaan testauksen tasoilla? (1p) 

Testauksen tasoilla tarkoitetaan testien jakamista testauksen ensisijaisen kohteen perusteella. Yksikkötestauksessa testataan yksittäisiä luokkia, metodeja ja moduuleja erillisenä kokonaisuudesta. Integraatiotestauksessa testataan yksittäin testattujen komponenttien yhteen liittämistä ja kokonaisuuden testaamista. Järjestelmätestauksessa varmistetaan, että järjestelmä toimii vaatimuksiin kirjatuilla tavalla samassa rajapinnassa missä sitä käytetään. Tapahtuu black box -testaamisena, sekä sisältää mm. tietoturvan ja suorituskyvyn testaamisen. Käyttäjän hyväksymistestaus on loppukäyttäjän tuotteelle suorittama testaus. 

0.25p kun mainitaan yksi neljästä testauksesta ja kerrotaan mitä kohdetta sillä testataan. 

### Mitä tarkoitetaan regressiotestauksella? (1p) 

Regressiotestaus on käytäntö, jossa valikoitu osa testejä suoritetaan automaattisesti uudestaan, kun ohjelmaan tehdään muutoksia, varmistaen että lisätyt muutokset eivät hajota ohjelman jo toimivia osia. Koostuu yksikkö-, integraatio- ja järjestelmätesteistä. 

0.5p kun mainitaan mikä käytäntö on, ja 0.5p kun kerrotaan mistä eri testeistä se voi koostua/mainitaan että se koostuu valikoidusta osasta. 

### Mitä tarkoitetaan tuotannossa tapahtuvalla testaamisella? Kerro ainakin yhdestä tuotannossa tapahtuvan testauksen menetelmästä. (1p) 

Tuotannossa tapahtuvalla testaamisella tarkoitetaan tuotannossa olevan ohjelman monitorointia ja tämän avulla etsiä ongelmia laadunhallinnasta. Yksi näistä on Canary release, jossa hyödynnetään kahta tuotantoympäristöä, josta toisessa on uusia ominaisuuksia, ja pieni osa liikenteestä ohjataan tähän uuteen ympäristöön ja hiljalleen nostamalla liikennettä uuteen versioon, mikäli ongelmia ei ilmene. 

0.5p kun kerrotaan mikä käytäntö on, ja 0.5p yhdestä esimerkistä. 

### Mitä tarkoitetaan tutkivalla testaamisella (exploratory testing)? Missä tilanteessa tutkivaa testaamista kannattaa käyttää? (1p) 

Tutkivalla testaamisella tarkoitetaan manuaalista testaamista, missä testaaja pyrkii ohjaamaan toimintaansa suorittamiensa testien tuloksen perusteella. Testejä ei suunnitella kattavasti etukäteen, vaan asetetaan tavoite, mitä tutkitaan ja suoritettujen testien perusteella pyritään löytämään järjestelmästä virheitä. Tutkivaa testaamista kannattaa käyttää sprintin yhteydessä toteutettujen ominaisuuksien testaamisen, jotta havaituista virheistä voidaan luoda regressiotestit niiden ehkäisemiseksi jatkossa. 

0.5p kun kerrotaan määritelmä, 0.5p kun täsmennetään ero regressiotesteihin/tehdään selväksi, että tämä ei korvaa niitä tai mainitaan että sen avulla voidaan luoda regressiotestejä, jotta samat virheet eivät toistuisi jatkossa.

## Tehtävä 4 (6p) 

Tehtävän arvioinut Matti Luukkainen. Omasta arvioinnista voi tarvittaessa kysyä matti.luukkainen@helsinki.fi tai telegrammissa. 