# Lupapiste.fi testausjärjestelyt -selvitys

## Johdanto

Tämän raportin on kirjoittanut Jere-Joonas Valtanen TTOS0900-Jarjestelmatestaus kurssille. Raportin tarkoituksena on tutkia lupapiste.fi sivuston lähdekoodia ja havainnoida millaisia testausjärjestelyitä (testausmenetelmät, työvälineet) sivuston kehityksessä on käytetty. Lupapiste on rakennetun ympäristön sähköinen asiointipalvelu.  

En ole aiemmin perehtynyt kyseisen sivun lähdekoodiin enkä suuremman sivuston testausjärjestelyihin tällä tavalla. Aikaisemmassa harjoitustehtävässä olen suunnitellut omia robot framework -testejä kyseiselle sivulla ja silloin sivu toimi moitteettomasti. On mielenkiintoista nähdä millaisia erilaisia testejä koko sivuston kokonaisuus vaatii.

## Miltä lupapiste.fi sivusto vaikuttaa testauksensa puolesta?

https://www.lupapiste.fi/ on ainakin päältäpäin katsottuna testattu loistavasti. Sivusto ei tunnu hyväksyvän tekstikenttiin vääränlaisia merkkejä, näppäimet tekevät mitä niiden pitääkin ja sivusto on aina responsiivinen ja viimeistellyn oloinen. Sivuston on toteuttanut yritys nimeltään evolta

Epäselväksi yleissilmäykseltä jää backend testauksen laatu. Onko sivustossa riittäviä merkkijonotarkastuksia hyökkäysten estämiseksi? Onko api-rajapintojen toimivuus testattu riittävän hyvin? Suurin osa testitapauksista todellisuudessa keskittyy kuitenkin sellaisiin asioihin joita loppukäyttäjä ei tule ikinä näkemään järjestelmän tekevän. 

Lähdekoodin katselmointi auttaa näiden kysymysten kanssa. Yksi ihminen ei kuitenkaan voi hetkessä tarkistaa kokonaista testaussuunnitelmaa, mutta paremman yleiskuvan saaminen auttaa jo huomattavasti.

Ensivaikutelmalta lähdekoodi github -sivustolla vaikuttaa siistiltä. Vaikuttaisi siltä että projektia ylläpidetään aktiivisesti, sillä lähdekoodi on päivitetty viimeksi kuukausi sitten (raportti kirjoitettu 14.10.2017).

## Dokumentaatio

Dokumentaatio on löydettävissä osoitteessa https://github.com/lupapiste/lupapiste/tree/develop/docs.

Lupapiste.fi sivuston github dokumentaatio vaikuttaa lupaavalta, mutta on testauksen osalta on valitettavan vajavainen.  

developerguide.md -dokumentissa kuvaillaan ympäristön pystytykseen vaadittavat työkalut sekä tarvittavien testien ajamiseen käytettäviä komentoja. Tämän dokumentin lisäksi **ainoa** testaukseen liittyvä dokumentaatio on selaimessa ajettaville robot framework -testeille browser-testing.md. Backend testauksille (Yksikkö, integraatio, hyväksyntä yms.) ei ole lainkaan dokumentaatiota. Tämä on erittäin harmillista oman testausjärjestelyjen katselmoinnin puolesta.  

Myös vikatietokantaa ei ole mainittu missään dokumentaatiossa. On hyvin todennäköistä että vikatietokantana on käytetty Jira -palvelua, sillä eräältä trello boardilta löytyi mainintoja Lupapiste -Jirasta. Kyseinen trello board löytyy tästä osoitteesta https://trello.com/b/JuhdDMcX/n4s-visu. Tästä en voi kuitenkaan olla millään tavalla varma. Suomalaisessa sovelluskehityksessä on kuitenkin erittäin yleistä käyttää Jiraa vikatietokantana.

Vaisu dokumentaatio vaikeuttaa kokonaiskuvan saamista testauksesta ja kaikista siihen kuuluvista osista. Lähdekoodi on kuitenkin täysin avoin, jolloin olettaisi että myös dokumentaatiota olisi enemmän saatavilla avoimesti. Oletettavasti kuitenkin sama ympäristö olisi kenen tahansa mahdollista pystyttää käyttäen tätä avointa lähdekoodia.  

Kaikki testauksen järjestelyyn kuuluvat asiat eivät kuitenkaan välttämättä liity lähdekoodiin. Testitapaukset löytyvät lähdekoodista, mutta miten testejä ajetaan, milloin ja minne viat dokumentoidaan ovat asioita jotka dokumentoidaan erikseen ja ovat kehittäjän päätettävissä lähdekoodin ulkopuolella.

## Testausympäristöt

Lupapiste.fi github -dokumentaatiossa määritetään että testauksen toimivuuden kannalta palvelimen on oltava käynnissä oletusportissä 8000 ja siitä on oltava yhteys MML:n rajapintoihin. Selaintestit suoritetaan palvelinta vasten joka toimii osoitteessa http://localhost:8000/. Testit suoritetaan aina paikallisilla palvelimilla sijaitsevilla toteutuksella.

Testauskokonaisuuksia on mahdollista suorittaa yksittäisillä lein -komennoilla. Lein on työkalu jolla voidaan automatisoida clojure projekteja. Esimerkiksi koko lupapiste palvelu voidaan käynnistää yksinkertaisella _lein run_ komennolla. Näitä komentoja voidaan käyttää siis myös testauksen automatisointiin

### Backend testit
* _lein nitpicker_ lähdekooditiedostojen laittomien merkkien tarkastus
* _lein midje_ ajaa yksikkötestit
* _lein integration_ Ajaa integraatiotestit
* _lein stest_ Ajaa systeemitestit
* _lein verify_ Ajaa kaikki edellä mainitut testikokonaisuudet.

### Frontend testit
* _local.sh / local.bat_ ajaa Robot Frameworkilla paikalliset testit
* _local-integration.sh / local-integration.bat_ ajaa frontent integraatiotestejä, joissa käytetään ulkoisia palveluita

### Clojure ohjelmointikieli

Clojure on Java-virtuaalikoneen päälle toteutettu funktionaalinen ohjelmointikieli joka julkaistiin vuonna 2007.  

Lupapiste sivusto on rakennettu käyttäen clojure ohjelmointikieltä. En ole aiemmin törmännyt tähän kieleen, mutta sivuston testauksen kannalta se on erittäin tärkeä, sillä kaikki yksikkötestaukset on toteutettu clojuren test kirjastolla. Test kirjaston toteutus vaikuttaa ensi silmäyksellä jonkin verran olio-ohjelmoinnin tyyppiseltä try/catch -toteutukselta. Yleisesti ottaen testaus suorittaa määritellyt toiminnot ja lopuksi palauttaa merkkijonon joka ilmoittaa testin tuloksen.

### Tarkemmin lein automaatiotyökalusta

Lein automaatiotyökalua käytetään lupapiste palvelun testien suorittamiseen. Jokaiselle testiryhmälle on määritetty oma nimiavaruus, esim midje ja integration. lein midje komento etsii projektin kaikki midje nimiavaruuteen kuuluvat testit ja suorittaa ne automaattisesti. Lein konfiguroidaan project.clj tiedostolla joka sijoitetaan projektin root -kansioon. project.clj tiedostosto löytyy lupapisteessä osoitteesta https://github.com/lupapiste/lupapiste/blob/develop/project.clj. Tiedostosta löytyy määrittelyt eri testinimiavaruuksille.  

Myös lein työkalulle löytyy omat github sivut osoitteessa https://github.com/technomancy/leiningen  

Dokumentaatio ei kerro kuinka usein testit ajetaan, mutta oletan että testausautomaatio ajetaa aina uusien featureiden lisäyksen sekä muiden päivitysten yhteydessä.

## Automatisoidut selaintestit

Lupapiste.fi sivustoa testataan selaimen kautta automatisoidusti käyttäen Robot Framework -työkalua. Robot Frameworkissä käytetään Selemium 2 -kirjastoa. Selenium 2 -kirjasto mahdollistaa robot frameworkin verkkosivutestauksen. Sen avulla voidaan simuloida käyttäjän tekemiä syötteitä, kuten esimerkiksi tekstin kirjoittamista syöttökenttään ja napin painallista. Testit keskittyvät siis testaamaan mahdollisia vikakohtia loppukäyttäjälle näkyvästä käyttöliittymästä. Esimerkiksi kirjautuminen ja siihen liittyvät mahdolliset vikatilanteet on hyvä testata Robot Frameworkillä. Robot Frameworkin tehtävänä on automatisoida testit, jotka testaaaj joutuisi muuten itse sivustolla käymään läpi useamman kerran kehityksen aikana.

Suoritettavat testit löytyvät lupapisteen github sivuston robot kansiosta osoitteessa https://github.com/lupapiste/lupapiste/tree/develop/robot

**robot/common** kansiosta löytyvät setup -ja teardown tiedostot, jotka määrittelevät mitä ennen testin alkua tehdään sekä mitä testin lopussa tehdään. Tosin havaitsin että useassa testissä Suite Teardowniksi oli määritelty common_resource.robot -resurssitiedoston Logout -avainsana.

Varsinaiset testit löytyvät **robot/tests** kansiosta. Testit ovat jaettu aihealueittain kansioihin jotka sisältävät testitedostot. Testejä yhteensä löytyy arvioilta noin 200 kappaletta.

Testit hyödyntävät resource -tiedostoja joihin on ennakkomääritelty muuttujia sekä avainsanoja testejä varten. Resource tiedoston avulla näitä muuttujia ja avainsanoja ei tarvitse jokeisessa testissä määritellä uudelleen. Resource tiedostot löytyvät testitiedostossa määritellyistä tiedostopoluista.  
Otetaan esimerkiksi testi **02_register/01_register.robot**. Testi hyödyntää kahta resource tiedostoa. Ensimmäinen resource tiedosto on **common_resource.robot**. Tämä on yleinen resurssitiedosto, jota kaikki testit hyödyntävät.
Toinen tiedosto on **ident_helpers.robot**. Tämä on resurssitiedosto jota käytetään vain tietyissä testeissä jotka liittyvät autentikointiin. 

Mielestäni sivuston Robot -framework testit ovat hyvin nimetty ja helposti löydettävissä. Ottaisin tästä projektista mahdollisesti mallia jos tekisin suurta määrää testejä robot frameworkilla.

## Palvelinpään yksikkötestit

Testit löytyvät lupapalvelun github repositorion test -kansiosta osoitteessa https://github.com/lupapiste/lupapiste/tree/develop/test. 

Yksittötestejä sivustolle löytyy suuri määrä ja testin aiheet ovat vaihtelevia. Kaikki testit käsittelevät tapahtumia jotka eivät suoraan ole loppukäyttäjälle näkyvillä. Useampi testi käsittelee erilaisten api -rajapintojen toimivuutta. Myös autentikaatio, tietokannat ja tietoturva esiintyvät useasti testien aiheina.  
Testikoodit oman tutkimukseni perusteella palauttavat vikaviestin riippuen vikatilanteesta.

## Palvelinpään integraatiotestit

Integraatiotestauksen testit löytyvät github repositorion itest -kansiosta osoitteessa
https://github.com/lupapiste/lupapiste/tree/develop/itest

Integraatiotestien tarkoituksena on tarkistaa rajapinnat järjestelmän komponenttien välillä sekä esim. tietokannat. Myös integraatiotestit on toteutettu clojure ohjelmointikielellä. Testejä löytyy suuri määrä ja liittyvät jollakin tavalla erinäisiin rajapintoihin/tietokantoihin yhdistämiseen. Testit vaikuttavat asiallisilta

Esimerkkinä mongo_itest.clj testitiedosto, jossa tavoitteena on yhdistää mongodb tietokantaan ja uploadata sinne tiedosto. Testi palauttaa tuloksesta riippuen viestin testin lopputuloksesta.


## Palvelinpään systeemitestit

systeemtestit löytyvät lupapisteen github sivustolta kansiosta stest osoitteesta https://github.com/lupapiste/lupapiste/tree/develop/stest

Systeemitestit on tässä gitissä hieman hämärä käsite. Wiki kuvailee systeemitestien käyttävän myös muita ulkoisia integraatioita. Testit myös vaikuttavat hyvin paljon intergraatiotesteiltä. Paremmalla koodin ymmärtämisellä todennäköisesti selviäisi että tässä testataan laajempia järjestelmäkokonaisuuksia kuin normaaleissa integraatiotesteissä.  

Systeemitestejä on yhteensä myös vain kolme kappaletta eivätkä ne ole kovin pitkiä. Kunnolliset selitteet dokumentaatiossa auttaisivat huomattavasti ymmärtämään miksi testejä on näin vähän. 

## Hyväksyntätestit

Lupapisteen githubissa ei ole hyväksyntätestejä. Luulen että dokumentaatiosta löytyy vastaus sille miksi niitä ei löydy. Palataan developerguide.md -dokumenttiin.
* _lein verify_ Ajaa kaikki edellä mainitut testikokonaisuudet.  
 
Vaikuttaisi siltä, että kaikkien testien ajaminen on tässä tapauksessa hyväksyntätesti. Tämä tietenkin tarkoittaisi todennäköisesti sitä että kaikkien testien tulisi mennä läpi ennen hyväksyntää. Dokumentaatio ei valitettavasti tätä kommentoi millään tavalla

## Tarkempi syventyminen robot testeihin

Katselmoidaan joitakin robot framework testejä hieman syvällisemmin, jotta saadaan parempi ymmärrys tapahtuvista testeistä.

### tests/01_init/01_open_browser.robot

Kyseessä on yksinkertainen valmisteleva testi, jossa avataan selain kirjautumissivulle ja tarkastataan että sivu on suomeksi.

### tests/02_register/01_register.robot

Testin tarkoituksena on luoda palveluun uusi käyttäjä samalla testaten mahdollisia virhetilanteita.  

Testin aluksi rakennetaa satunnainen sähköpostiosoite jota käytetään rekisteröinnissä. Tämän jälkeen siirrytään rekisteröintisivulle ja syötetään kenttiin dataa. Rekisteröinnin muuttujina toimivat tässä tapauksessa 
* Rambokuja 7  
* 33800  
* sipoo  
* +358554433221  
* ${email}, eli aiemmin luotu satunnainen sähköpostiosoite
* vetuma69

Rekisteröinnin jälkeen tarkistetaan että kirjautuminen ei onnistu ennen aktivointisähköpostin osoitteeseen siirtymistä. Seuraavaksi rekisteröidään toinen käyttäjä joka vaihtaa kieleksensä ruotsin ja tarkistetaan että aktivointisähköposti johtaa ruotsinkieliselle sivulle.  

### tests/10_authority_admin/01_create_users.robot

Kyseisessä testissä testataan adminin kykyä luoda uusia käyttäjiä.

Aluksi admin kirjautuu sisään palveluun ja menee admin sivulle. Tämän jälkeen admin luo kaksi uutta käyttäjää. Ensimmäisen käyttäjän nimi on Heikki  Virtanen ja hänellä on lukuoikeus tietoihin. Toisen käyttäjän nimi on Hessu Kesa ja hänellä on tietoihin muutosoikeus. Tarkistetaan että käyttäjämäärä nousi kahdella alkuperäisestä arvosta. 
Seuraavassa askeleessa admin poistaa Heikki käyttäjän ja tarkistaa että Heikki on poistettu ja että käyttäjämäärä pieneni yhdellä. Tämän jälkeen Hessu käyttäjä aktivoi tunnuksensa sähköpostistaan ja kirjautuu sisään sekä luo itselleen uuden salasanan. Testi on valmis ja Teardown tapahtumassa kirjaudutaan ulos.

## Hyvää ja huonoa lupapisteen testausjärjestelyissä

Nyt kun yleinen katselmointi lupapisteen testausjärjestelyihin on luotu, on hyvä pohtia mikä järjestelyissä toimii ja mikä ei.

### Hyvää

Hyvää lupapisteen testausjärjestelyissä on tiedostorakenteiden selkeys. Tiedostorakenne on seuraavanlainen:

Hakemisto          | Selitys
--------------    |----------
dev-resources     | Kehitys- ja testausaikaiset aputiedostot
test              | Palvelinpään yksikkötestit
itest             | Palvelinpään integraatiotestit
stest             | Palvelinpään systeemitestit
test-utils        | Palvelinpään testien jaettu koodi
robot             | Selainpään end-to-end-testi

Nimet kansioille ovat yksinkertaisia, mutta kuvaavia. Sama tilanne jatkuu myös varsinaisten testitapausten nimeämisessä, esimerkkinä tiedosto api_itest.clj kuvaa selkeästi että kyseessä on api-rajapintaa testaaava integraatiotesti. Useat testitiedostot ovat nimeltään hämäriä, mutta se johtuu osittain myös termistön ja kyseiseen projektiin liittyvän asiantuntemuksen puutteesta.  

Robot framework -testauksien dokumentaatio on toteutettu hienosti ja selittää koko testausympäristön työkalut, niiden asennuksen sekä käytön. Kuvittelisin että kenen tahansa on helppo hypätä robot framework testaajan rooliin, tai ainakin ymmärtää testauksen perusteet ja tarkoituksen tämän dokumentaation perusteella. Mielestäni robot framework on parhaiten dokumentoitu osa tämän järjestelmän testauksesta. 


### Huonoa

Dokumentaatiota tulisi parantaa. Toimenpiteet ja työkalut jäävät suureksi osaksi hämärän peittoon ainakin julkisesti saatavilla olevan tiedon mukaan. Erittäin vakava puute sivuston testausjärjestelyjen katselmoinnin puolesta on se, että vikatietokantaa ei ole lainkaan ilmoitettu, joka voisi ihan yhtä hyvin tarkoittaa myös sitä että kehityksessä ei ole pidetty vioista kirjaa lainkaan.  

Testauksien selitykset ovat myös vajavaiset. Mitä kaikkea esimerkiksi systeemitestit pitävät sisällään ja milloin ne tulisi ajaa? Hyväksyntätesteistä ei ollut kunnollista mainintaa koko github -sivulla joka jättää jälleen kerran hämärän peittoon sen että tehdäänkö sivustolle hyväksyntätestiä laisinkaan.  

Security testing yms. testitapaukset ei ole millään lailla kategorioitu. Jos tahdot löytää testitapauksia jotka liittyvät tietoturvaan tulee sinun käydä läpi kaikki testitapaukset. Olisi hyvä jos testitapaukset olisi vielä tältä tasolta myös jaoteltu erillisiin kansioihin selkeyden lisäämiseksi.  

Performance ja scalability testing puuttuu kokonaan. Olisi hienoa nähdä testitapauksia jolla on määritelty kestääkö palvelu vaaditun kuorman ja skaalautuuko se oikein. Uskon vahvasti että tällaisia testejä on tehty, niitä ei vain jostakin syystä ole lähdekoodissa nähtävillä. Olisiko testaus mahdollisesti jollakin tavalla ulkoistettu josta johtuen testejä ei ole lähdekoodissa olemassa?  

Tietoturvaan liittyviä testitapauksia on hieman hankala löytää. Olisi hienoa jos kaikki security testaukseen liittyvät testitapaukset olisivat omassa kansiosssaan. security_test.clj -tiedostossa tarkistetaan ainoastaa salasanan hashin oikeellisuus. Security hakusanalla ei muita testitapauksia löydy, mutta esimerkiksi authority hakusanalla löytyy admin oikeuksien tarkastukseen liittyviä testitapauksia.   

Yleisesti ottaen olisi hienoa jos testitapauksia jaoteltaisiin vieläkin paremmin kansioihin josta ne löytäisi helpommin. On vaikea päätellä pelkän tiedostonimen perusteella onko testi tarkoitettu skaalauksen, suorituskyvyn vai mahdollisesti jonkin muun testaukseen. Robot testeissä tämä on toteutettu huomattavasti paremmin. Kaikki testit oli jaettu omiin yläkansioihinsa aiheen perusteella.

Uskon että projektin sisäinen dokumentaatio listaa testaustyökalut ja menetelmät huomattavasti paremmin kuin mitä github -sivusto antaa ymmärtää. Testausjärjestelyjen tutkimiseen ulkopuolisena dokumentaatio on kuitenkin hieman heikko. Ymmärrän kuitenkin ettei yritys voi kaikkia toimintatapojaan jakaa julkisesti.

## Yhteenveto

Ensivaikutelma lupapiste.fi sivustosta oli erittäin positiivinen. Myös ensimmäiset silmäykset lähdekoodiin loivat mielikuvan järjestelmällisestä ja selkeästä rakenteesta. Parantamisen varaa on kuitenkin aina, lähdekoodiin syventyessäni havaitsin paljon asioita jotka olivat omasta mielestäni puutteellisia varsinkin projektin kokoon nähden. Eniten itseäni häiritsi dokumentaation puute ja erot testikansioiden yhdenmukaisuudessa.  

Omaa ymmärrystäni testitapauksista olisi helpottanut huomattavasti aiempi tuntemus clojure ohjelmointikielestä ja sen test kirjastosta, jolla kaikki testit oli kirjoitettu. Tämän lisäksi funktionaalinen ohjelmointi ei myöskään ole minulle kovin tuttua johon clojure perustuu. Lein automaatiotyökalu sen sijaan vaikutti loistavalta työkalulta komponenttien automatisointiin. On hienoa että kaikki testit voidaan suorittaa yhdellä napin painalluksella. Jopa koko järjestelmä voidaan ajaa pystyy yhdellä komennolla leinin avulla.  

Jos nyt kloonaisin lupapisteen repositorion ja yrittäisin pystyttää ympäristön omalla palvelimelleni, luulen että pitkällisen tuskailun jälkeen se voisi onnistua. Dokumentaatiossa on kuitenkin selkeät ohjeet tarvittavista työkaluista ja niiden käytöstä. Testauksessa jäisin kuitenkin osittain omilleni. Testitapaukset ovat osittain valmiina, mutta mielestäni niitäkin voisi olla joillakin osa-alueilla lisää. Joutuisin itse päättämään vikatietokantani ja hyväksyntätestit. Backend testauksen dokumentaatio puuttui täysin.  

Robot framework testit taas olivat mielestäni ymmärrettäviä johtuen osittain siitä että aiempaa kokemusta robot frameworkista löytyi. Robot testiympäristöön oli muutenkin huomattavasti helpompi päästä kiinni johtuen siitä että se oli **ainoa** testaustyökalu josta löytyi minkäänlaista dokumentaatiota lähdekoodista. Tässä tilanteessa on helppo huomata että front ja back testaajat ovat eri henkilöitä eri toimintatavoilla. Robot framework testaaja järjestelee ja dokumentoi testinsä kun taas backendin testaaja vaikuttaisi kasaavan kaikki testit saman kansion alle ilman järkevää järjestelyä.

Huomioistani huolimatta vaikuttaisi kuitenkin silti että sivusto on testattu riittävän hyvin, sillä se toimii moitteettomasti. Sivuston ovat toteuttaneet ammattitestaajat joista kaikilla on omat toimintatapansa, ja se näkyy sivustossa.