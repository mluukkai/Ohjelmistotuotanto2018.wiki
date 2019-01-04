## Tehtävä 1 (6p) 

Tehtävän arvioinut Kalle Ilves. Omasta arvioinnista voi tarvittaessa kysyä kalle.ilves@helsinki.fi 

**Eräs Scrumin taustalla olevista periaatteista on transparency, eli läpinäkyvyys. Mitä tällä tarkoitetaan?  Kerro miten Scrum pyrkii edesauttamaan läpinäkyvyyttä. (2p)**

- Kaikki prosessin olennaiset aspektit tulee olla näkyvissä ja määritelty niille, jotka ovat vastuussa sen lopputuloksesta. Asioiden läpinäkyvyys mahdollistaa prosessin eri asioiden tarkkailun (Mitä tällä tarkoitetaan, 1p)

- 0,5p per maininta, max 1p:

  - Scrumin aktiviteetit (daily scrum, sprint planning, retrospective)
  - Scrumin artefaktit (sprint backlog, product backlog, burndown)
  - Yhtenäinen definition of done

**Scrumin taustaperiaatteena on myös adaptation eli mukauttaminen. Mitä tällä tarkoitetaan? Kerro miten Scrum pyrkii edesauttamaan mukauttamista. (2p)**

- Tarkoittaa mahdollisuutta mukautua tarvittavalla tavalla toteutettavan ohjelmiston muuttuviin vaatimuksiin ja työtapoihin tarkkailun perusteella. Esim. pystytään parantamaan työskentelytapoja retrospektiivissä saadun palautteen perusteella, tai pystytään tekemään muutoksia toteutettavaan ohjelmistoon sprint planning tapaamisten perusteella (Mitä tällä tarkoitetaan 1p)

- 0,5p per maininta, max 1p:
  - Scrumin artefaktien tarkkailun pohjalta tehtävä mukautuminen, esim. mukautuva sprint backlog
  - Scrumin aktiviteettien sisällä tapahtuvan tarkkailun pohjalta tehtävä mukautuminen, esim. retrospektiivi
  - Työn jaksottaminen sprinteiksi mahdollistaa mukautumisen sprinttien välissä 

**Kurssilla todetaan että hyvä product backlog on DEEP. Kerro mitä näistä tarkoittavat D eli detailed appropriately ja E eli emergent. (2p)**

- D, eli detailed appropriately: Backlogin prioriteeteiltaan korkeimpien eli pian toteutettavaksi otettavien User Storyjen kannattaa olla suhteellisen pieniä ja näin tarkemmin estimoituja. Alemman prioriteetin User Storyt voivat vielä olla isompia ja karkeammin estimoituja (1p)

- E, eli emergent: Product backlog kehittyy ja sen sisältö vaihtelee tiheästi. Uusia vaatimuksia tulee asiakas- ja käyttäjäpalautteen pohjalta, jotka lisätään product backlogiin. Olemassaolevat vaatimukset muuttuvat, sekä uudelleen priorisoituvat ja määrittyvät jatkuvasti (1p)


## Tehtävä 2 (4p) 

Tehtävän arvioinut Niko Koivumäki. Omasta arvioinnista voi tarvittaessa kysyä niko.koivimaki@helsinki.fi

**(a) Ohjelmiston vaatimusten sanotaan jakautuvan toiminnallisiin ja ei-toiminnallisiin vaatimuksiin. Kerro mistä on kyse ja anna molemmista konkreettisia esimerkkejä.**

+ 0.75p : Toiminnalliset vaatimukset kertovat siitä mitä ohjelman tulee tehdä ja mitä sillä pitää voida tehdä. Toiminnalliset vaatimukset saadaan sidosryhmien edustajia haastattelemalla.
+ 0.75p : Ei toiminnallisilla vaatimukset kertovat siitä, että millä ehdoilla ohjelman tulee toimia. Ei toiminnalliset vaatimukset saadaan analysoimalla mahdollisia keskeisiä ristiriitoja ja toiminnallisten vaatimusten kattavuutta.
+ 0.5p : Käytännön esimerkit (esim. käyttötapaus toiminnallisissa vaatimuksissa, tietoturva tai skaalautuvuus ei toiminnallisissa)

**(b) Mitä tarkoitetaan vaatimusten validoinnilla? Miten vaatimusten validointi tapahtuu ketteriä menetelmiä käytettäessä? Entä vesiputousmallia käytettäessä?**

+ 0.5p : Vaatimusten validointi on sitä, että varmistetaan vaatimusten vastaavan asiakkaan todellisia tarpeita.
+ 0.75p : Vesiputousmallissa asiakas katselmoi (termi hyvä olla!) määrittelydokumentaation ja näin varmistaa vaatimusten sopivuuden.
+ 0.75p : Ketterissä menetelmissä validointi tapahtuu aina iteraation päätteeksi. Aina näytetään toimivaa versiota.
+ ~ Vertailua vesiputouksen ja agilen välillä, esim siitä miten agilessa voidaan iteraatio kerrallaan muokata kehityksen suuntaa.

## Tehtävä 3 (4p) 

Tehtävän arvioinut Topi Laanti. Omasta arvioinnista voi tarvittaessa kysyä topi.m.laanti@helsinki.fi tai telegrammissa.

**Mitä tarkoitetaan testauksen tasoilla? (1p)**

Testauksen tasoilla tarkoitetaan testien jakamista testauksen ensisijaisen kohteen perusteella. Yksikkötestauksessa testataan yksittäisiä luokkia, metodeja ja moduuleja erillisenä kokonaisuudesta. Integraatiotestauksessa testataan yksittäin testattujen komponenttien yhteen liittämistä ja kokonaisuuden testaamista. Järjestelmätestauksessa varmistetaan, että järjestelmä toimii vaatimuksiin kirjatuilla tavalla samassa rajapinnassa missä sitä käytetään. Tapahtuu black box -testaamisena, sekä sisältää mm. tietoturvan ja suorituskyvyn testaamisen. Käyttäjän hyväksymistestaus on loppukäyttäjän tuotteelle suorittama testaus. 

0.25p kun mainitaan yksi neljästä testauksesta ja kerrotaan mitä kohdetta sillä testataan. 

**Mitä tarkoitetaan regressiotestauksella? (1p)** 

Regressiotestaus on käytäntö, jossa valikoitu osa testejä suoritetaan automaattisesti uudestaan, kun ohjelmaan tehdään muutoksia, varmistaen että lisätyt muutokset eivät hajota ohjelman jo toimivia osia. Koostuu yksikkö-, integraatio- ja järjestelmätesteistä. 

0.5p kun mainitaan mikä käytäntö on, ja 0.5p kun kerrotaan mistä eri testeistä se voi koostua/mainitaan että se koostuu valikoidusta osasta. 

**Mitä tarkoitetaan tuotannossa tapahtuvalla testaamisella? Kerro ainakin yhdestä tuotannossa tapahtuvan testauksen menetelmästä. (1p)** 

Tuotannossa tapahtuvalla testaamisella tarkoitetaan tuotannossa olevan ohjelman monitorointia ja tämän avulla etsiä ongelmia laadunhallinnasta. Yksi näistä on Canary release, jossa hyödynnetään kahta tuotantoympäristöä, josta toisessa on uusia ominaisuuksia, ja pieni osa liikenteestä ohjataan tähän uuteen ympäristöön ja hiljalleen nostamalla liikennettä uuteen versioon, mikäli ongelmia ei ilmene. 

0.5p kun kerrotaan mikä käytäntö on, ja 0.5p yhdestä esimerkistä. 

**Mitä tarkoitetaan tutkivalla testaamisella (exploratory testing)? Missä tilanteessa tutkivaa testaamista kannattaa käyttää? (1p)** 
Tutkivalla testaamisella tarkoitetaan manuaalista testaamista, missä testaaja pyrkii ohjaamaan toimintaansa suorittamiensa testien tuloksen perusteella. Testejä ei suunnitella kattavasti etukäteen, vaan asetetaan tavoite, mitä tutkitaan ja suoritettujen testien perusteella pyritään löytämään järjestelmästä virheitä. Tutkivaa testaamista kannattaa käyttää sprintin yhteydessä toteutettujen ominaisuuksien testaamisen, jotta havaituista virheistä voidaan luoda regressiotestit niiden ehkäisemiseksi jatkossa. 

0.5p kun kerrotaan määritelmä, 0.5p kun täsmennetään ero regressiotesteihin/tehdään selväksi, että tämä ei korvaa niitä tai mainitaan että sen avulla voidaan luoda regressiotestejä, jotta samat virheet eivät toistuisi jatkossa.

## Tehtävä 4 (6p) 

Tehtävän arvioinut Matti Luukkainen. Omasta arvioinnista voi tarvittaessa kysyä matti.luukkainen@helsinki.fi tai telegrammissa. 

**(a) Mitä tarkoitetaan inkrementaalisella arkkitehtuurilla (incremental/evolutionary architecture/design)? Mitä etuja- ja haittoja inkrementaalisella arkkitehtuurilla on?**

Arkiitehtuuri mietitään ja dokumentoidaan projektin alussa riittävällä tasolla, yleensä aika kevyesti. Lopullinen arkkitehtuuri valmistuu iteraatio iteraatiolta ohjelmiston valmistuessa. 0.5p

Etuja: tiimi sitoutuu enemmän kuin ennakolta tehtyyn arkkitehtuuriin. Kun arkkitehtuuria ei tehdä liian aikaisin, saadaan todennäköisesti aikaan parempi arkkitehtuuri, sillä arkkitehtooniset päätökset tehdään vasta siinä vaiheessa kun tietoa ja ymmärrystä ongelma-alueeseen on saatu kerättyä. 

1p

Haittoja: vaatii kurinalaisuutta ja jos sitä ei ole, on suuri riski se että saadaan aikaan iso sotku. 

0.5p

**(b) Mitä tarkoitetaan mikropalveluarkkitehtuurilla (microservice)? Mitä etuja ja haittoja inkrementaalisella arkkitehtuurilla on?**

Sovellus koostetaan useista autonomisista "yhden asian" hoitavista, verkon yli kommunikoivista palveluista.

1p

Etuja: sovellus voi olla helpompi skaalata, laajentaa ja ylläpitää. Toteutuksessa voidaan käyttää useita eri tekniikoita.

0.5p

Haasteita: Sovelluksen jakaminen järkeviksi palveluiksi on hankalaa. Sovelluksen operoiminen tuotannossa ja kehitysympäristössä on haastavaa. Debuggaus voi olla vaikeaa.

0.5p

**(c) Erääksi Lean-jätteeksi eli arvoa tuottamattomaksi asiaksi mainitaan välivarastointi. Mitä välivarastoinnilla tarkoitetaan ja miksi Lean luokittelee sen jätteeksi?**

Osittain tehty ja varalta tehty työ. Esim. tuotteen valmistamiseen tehtävien komponenttien tekeminen valmiiksi ennakolta.

Välivarastointi saattaa hidastaa vikojen löytymistä. Jos varastoon tehdyistä komponenteista löydetään vika vasta kun komponentteja tarvitaan oikeasti, voi olla että varastoon on ehditty tekemään suuri määrä viallisia komponentteja.

Jos liiketoimintaympäristö muuttuu, saattaa käydä niin että varastoon tehtyjä komponentteja ei enää tarvita.

Ohjelmistotuotannossa välivarastointia ovat esim. liian aikaisin tehtävät tarkat vaatimukset tai ennen ohjelmointia tehty tarkka arkkitehtuurisuunnittelu.

0.5p

**(d) Millä menetelmillä Lean-tuotanto pyrkii eliminoimaan välivarastoinnin?**

Pull-järjestelmillä ja Just in time -tuotannolla. Eli tuotanto aloitetaan vasta asiakkaan tilatessa tuotteen. Samaa periaatetta noudatetaan myös tuotannon sisällä, eli tuotteen valmistuksen edellyttämiä komponentteja ei tehd ä varalta, vaan ne tilataan vasta kun tuotteen valmistaminen niitä edellyttää. Kanban-järjestelmä toteuttaa pull-periaatteella toimivan tuotannonohjauksen. Ohjelmistotuotannossa WIP-rajoitteet hoitavat samaa asiaa.

0.5 p
