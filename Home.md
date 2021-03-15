# Virtuaalimikseri
![VoiceMeeter-sovelluksen pääikkuna](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/voicemeeterpro.png)
# Asentaminen
Sovellus ladataan osoitteesta [https://vb-audio.com/Voicemeeter/](https://vb-audio.com/Voicemeeter/). Sivun yläosan välilehdiltä valitaan haluttu versio: perusverio `VoiceMeeter` soveltuu hyvin yksittäisen mikrofonin äänen korjaamiseen, `Banana`-version soveltuu esim. kokoustilan mikrofonin ja yhden tai kahden sovelluksen äänen säätämiseen ja `Potato`-versio on striimaajan tai videoiden tekijän työkalu. Järeämmät versiot sisältävät aina myös pienempien versioiden toiminnot ja käyttöliittymät. Latauksen jälkeen asennusohjelma suoritetaan järjestelmänvalvojan oikeuksin (Run as Administrator). Asennuksen jälkeen tietokone on käynnistettävä uudelleen, jotta ohjelmiston mukana tulevat laiteajurit saadaan käyttöön.
## Sovelluksen asetukset
Sovelluksen avulla hallitaan äänitulojen ja -lähtöjen ominaisuuksia. Asetukset löytyvä käyttöliitymän `Menu`-painikkeesta avutuvasta valikosta. Jotta tehdyt asetukset olisivat jatkuvasti käytettävissä, sovellus kannattaa lisätä `System Tray`:n työkaluvalikoimaan ja käynnistää se koneen käynnistämisen yhteydessä (1). Säätöjä tehtäessä tai striimattaessa käyttöliittymä kannattaa pitää aina näkyvissä. Valikosta voidaan tarvittaessa käynnistää audiomoottori uudelleen (2), jos ääneen tulee häiriöitä, esim. jonkin laajennuksen käyttämisen myötä. Ohjelman voi sulkea (3), jolloin tehdyt säädöt eivät enää vaikuta sovellusten ääniasetuksiin. Laajennusten, kuten `VST plugin`-isännän, vaatimat konfiguraatiot sekä näytteistystaajuuksien ja puskureiden asetukset löytyvät järjestelmäasetuksista (4).

![VoiceMeeter-valikko](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/MenuValikko.png)

# Windows äänilähtöjen ja tulojen oletukset
Sovelluksen asentamisen ja koneen uudelleenkäynnistämisen jälkeen määritellään oletusäänilaitteet ja niiden asetukset. Asetukset löytyvät käynnistysvalikosta: `Asetukset` - `Järjestelmä` - `Ääni`. 

Virtuaalimikserin ulostulot ovat tietokoneen sisääntuloja (mikrofoni) ja virtuaalimikserin sisääntuloihin kytketään tietokoneen ulostulot (kaiuttimiet). Tämä saattaa alussa vaikuttaa hämmentävältä, mutta jos virtuaalimikseriä ajattelee tietokoneen ulkopuolella olevana fyysisenä laitteena, tulot ja lähdöt ovat silloin loogisia: mikserin sisääntulo kytketään tietokoneen ulostuloon.

![Windows-ääniasetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/WinAsetukset.png)

Äänilähdöksi (kaiuttimeksi) määritellään `VoiceMeeter`-virtuaalimikserin sisääntulo `VoiceMeeter Input`

![Äänilähtöjen asetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Aani_Lahto.png)

Vastaavasti äänitulojen asetuksiin määritellään `VoiceMeeter Output`.

![Tietokoneen äänitulojen määritys](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Aani_Syote.png)

Asetusten tekemisen jälkeen kannattaa vielä katsoa äänilaitteiden luettelo `Äänilaitteiden hallinta`-linkin avulla:

![Virtuaaliset äänilaitteet](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/VirtuaalisetAanilaitteet4.png)

Kuvassa virtuaalisia tuloja ja lähtöjä on 3. VoiceMeeter Banana pystyy käyttämään niistä kuitenkin vain kahta. `VAIO3` -tulot ja -lähdöt ovat käytettävissä vain Potato-versiossa. Lisäksi voidaan ottaa käyttöön ns. virtuaalikaapeleita (Virtual Cable), joiden avulla voidaan kytkeä virtuaalisia äänilaitteita myös todellisten laitteiden tuloihin. Jos virtuaalikaapeleita on asennettu, ne näkyvät myös laitelistassa. `Äänen ohjauspaneeli`-linkin avulla pääsee määrittelemään käyttöjärjestelmän oletuslaiteet. Toiminto avaa ohjauspaneelin äänilaiteasetukset:

![Oletuslaitteiden määrittely](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Oletuslaitteet.png)

Kun virtuaalimikserin ensimmäinen ulostulo `VoiceMeeter Output` on asetettu tallennuksen oletukseksi ja ensimmäinen sisääntulo on `VoiceMeeter Input` on määritelty toiston oletukseksi, voidaan määritellä käytössä olevien ohjelmien lähtöjä ja tuloja `Äänten lisäasetuksissa`:

![Eri sovellusten ääniasetuksia](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/SovellustenAaniasetuksetpng.png)

`Tietoliikenneyhteydet`-välilehdeltä kannattaa kytkeä pois käyttöjärjestelmän automaattiset äänenvoimakkuussäädöt valitsemalla vaihtoehto `Älä tee mitään`.

Tausta- ja muiden hälyäänien vuoksi mikrofonilähdön äänitasoa joudutaan yleensä pienentämään voimakkaasti. Ulostulossa äänitasoa kasvatetaan vastaavasti. Jotta järjestelmä-äänet eivät rikkoisi tärykalvoja, niiden tasoa on syytä laskea huomattavasti. Edellisessä kuvassa niitä vaimennettiin 100 %:sta 35%:in. Tämä asetus on syytä testata käytännössä, jotta järjestelmä äänet eivät olisi liian voimakkaita monitorointikuulokkeissa tai itse tallenteessa.

# Tulot ja lähdot
Virtuaalimikserin käyttöliittymä on jaettu ns. nauhoihin (strip). Seuraavassa kuvassa nauhoja on korostettu väreillä niiden käyttötarkoituksen mukaisesti:

![Käyttöliittymän eri alueet](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Alueet.png)

Fyysisten laitteiden tulot (1), virtuaalisten laitteiden tulot (2), fyysisten ulostulojen määritykset (3) ja säädöt (4) sekä virtuaaliset lähdöt säätöineen (5).

## Fyysiset tulot
Fyysisiä laitteita ovat mikrofonit ja ja äänikorttien Line In -tulot sekä kaiuttimet, kuulokkeet ja äänikorttien Line Out -lähdöt. Virtuaalimikserissä voi kuitenkin kytkeä virtuaalisia tuloja käyttämällä virtuaalikaapeleita. Niiden avulla voi esimerkiksi tehdä musiikkisovelluksesta, kuten Spotify-asiakkaasta oman äänilähteen.

![Fyysisen laitteen asetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/FyysinenLaiteAsetukset.png)

Kanavalle (laitteelle) annettu nimi (1) voidaan määritellä hiiren 2-painikeella. Kanavaa käyttävän laitteen valinta (2). Mikrofonin äänen väriä, tehosteita ja stereovaikutelmaa voidaan säätää `IntelliPan`-kkunoista (3) siirtämällä hiirellä mikrofonia kuvaavaa neliötä. Tilaa vaihdetaan hiiren 2-painikkeella ja asetukset nollataan kaksoisklikkauksella. Kompressorin (4) avulla vähennetään voimakkaimpien äänten vahvistusta, mutta lisätään myös hiljaisempien äänten vahvistusta. Tämä tuo yleensä taustamelun ja kohinan esiin, joten säädin kannattaa yleensä jättää 0-asentoon. Gate (5) on eräänlainen automaattinen kohinasalpa, joka sulkee mikrofonin, kun äänenpaine laskee riittävän alas. Koska ohjelmassa ei ole mahdollista säätää sen reagointiaikoja (attack ja release), suurempien arvojen käyttäminen johtaa yleensä puheen alun häviämiseen. Mikrofonin tuottaman äänen tasoa voidaan tarkkailla pylväsnäytöstä ja säätää mikrofonin vahvistusta liukusäätimellä (fader Gain), kuten fyysisessä mikserissäkin (6). Kun pyläväsnäyttöä klikkaa hiiren 2-painikkeella on mahdollista luoda rajoitin, joka estää äänitasoa ylittämästä ennalta määriteltyä tasoa (10). Oletus on +12 dB. Säätimen saa 0 dB tasoon tuplaklikkaamalla. Jos säädintä klikkaa hiiren 2-painikkeella, voi syöttää tarkan arvon (11). Säädintä voi käyttää myös hiiren rullan avulla. Painikkeilla `A1` - `A3` (7) mikrofonin ääni kytketään vastaaviin fyysisiin lähtöihin. `B1` ja `B2` painikkeet (8) kytkevät mikrofonin virtuaalisiin lähtöinin. `B1` on `VoiceMeeter VAIO` ja `B2` on `VoiceMeeter VAIO Aux`. Mikrofonin voi pakottaa yksikanavaiseksi `mono`-painikkeella, mykistää `Mute` tai pakottaa ainoaksi lähettäväksi laitteeksi `solo`-tomininnolla (9). Soolotoiminto edellyttää sitä, ettei muissa tuloissa ole `solo`-painiketta painettuna.

## Virtuaaliset tulot
Virtuaalisia tuloja ovat ohjelmista saatavat äänet, jotka tuodaan sisään kanavien `VoiceMeeter VAIO` ja `VoiceMeeter VAIO Aux` kautta. Virtuaalisten tulojen asetukset poikkeavat fyysisten laitteiden asetuksista. Ohjelma pystyy käsittelemään 6 kanavaista stereoääntä ja tuloissa on 3-portainen tasokorjain (ekvalisaattori).

![Virtuaalikanvan asetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Virtuaalikanava.png)

Tulon virtuaalitulon nimi, näytteistystaajuus ja puskurin koko (1) näkyvät tulolle annetun nimen alapuolella. Ekvalisaattorin korkeita ääniä voidaan korostaa tai vaimentaa `Treble`-säätimellä (2), keskiääniä säätimellä (3) ja bassoja `Bass`-säätimellä (4). Vahvistus näkyy säätimen vieressä punaisella ja vaimennus vihreällä. Yksikkönä on desibelit (dB). Stereon tilavaikutelmaa säädetään siirtämällä punaista pistettä tilanäytössä (5) ja muutoksia voi seurata 6-kanvaisesta pylväsnäytöstä (6). Sisään tulevan äänen pääsäätimellä (7) äänen taso säädetään sopivaksi, jotta se voidaan reitittää sekä monitorointikuulokkeisiin että virtuaalilähtöihin. Sen avulla myös tehdään ääni-inserttien vaatimat vaimennukset ja korostukset. Säätimessä näkyy vahvistus tai vaimennus desibeleinä. `MC`-painikkeella (8) vaimennetaan monikanavaisen stereon keskiäänet esim. Dolby 5.1 tai 7.1 äänivirrasta. Laulunääniä voidaan suodattaa käyttämällä `Karaoke`-painiketta (9), josta saadaan useampia vaihtoehtoja ihmisäänen poistamiseen syötteestä. Tasosäätimeen voidaan myös määritellä rajoitin (limiter), joka estää äänitasoa ylittämästä ennalta määrättyä arvoa. Se luodaan klikkaamalla tasoindikaattoria (6) hiiren 2-painikkeella. Säädintä (7) tuplaklikkaamalla saadaan tasoksi 0 dB.

## Fyysiset lähdöt
Fyysisiin lähtöihin kytketään todellisia laitteita, kuten kaiuttimia tai kuulokkeita. Ensimmäiseen lähtöön `A1` kannattaa kytkeä monitorointikuulokeet, joiden avulla eri äänilähteiden tuottamaa äänivirtaa voidaan tarkkailla. Fyysiset lähdöt määritellään VoiceMeeter-ikkunan oikean yläreunan `A1` - `A3` painikkeilla

![Fyysisen ulostulon säätimet](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/A1Saadin.png)

Lähdön stereovaikutelmaa voidaan säätää moniasentoisella painikkeella (1), jolloin voidaan valita joko kaikki tilaäänen kanavat tai ainoastaan haluttu kanva. `mono`-painikkeella (2) lähtö muutetaan monoksi. `EQ`-painikkeella (3) otetaan taajuuskorjain käyttöön. Sen asetukset avataan hiiren 2-painikkeella. Tasonsäätö toimii kuten tulokanavilla. Lähtökanavalle ei kuitenkaan voi määritellä rajoitusta (limiter).

## Virtuaaliset lähdöt
Virtuaaliset lähdöt vievät äänen eteenpäin halutuille sovelluksille. Wiki-sivujen esimerkeissä sovelluksena on Microsot Teams. Sen tilalla tai rinnalla voisi olla striimaus- tai videonnauhoitussovellus. `B1`-lähtöön kytketään ensisijainen sovellus. Vrituaalisten lähtöjen asetukset ovat samat, kuin fyysisissä lähdöissä.

# Omien äänilaitteiden käyttöönotto
Ennen tulojen ja lähtöjen määrittelemistä kannattaa tehdä suunnitelma siitä, mitä fyysisiä laitteita käytetään ja mitkä sovellukset vaativat virtuaalisten tulojen tai lähtöjen käyttämistä. Suunnitelman voi tehdä perinteisesti kynällä ja paperilla. Seuraavassa kuvassa on suunniteltu mikserin käyttämistä Teams-kokousten äänen laadun parantamiseen. Harmaalla värillä on piirretty Teams-sovelluksessa tarvittavat laitteet: mikrofoni ja kuulokkeet. Niiden fyysiset vastineet on piirretty ja kytketty mikserin liitäntöihin. Tarvittavat virtuaaliset kanavat on kytketty Teams-ohjelman äänituloihin ja -lähtöihin. 

![Suunnitelma tulojen ja lähtöjen käytöstä](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Suunnitelma.png)

## Tulon määritteleminen

![Fyysisen tulon määritteleminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/LaittenJaAjurinValinta.png)

Uusi laite liitetään virtuaalimikseriin klikkaamalla laitteen nimi -riviä (1) ja valitsemalla avautuvasta valikosta laite sekä haluttu ajuri (2). Klikkaamalla otsiokkoa (3) hiiren 2-painikkeella tulolle voidaan antaa kuvaava nimi. Useimmilla laitteilla on käytössä 2 tai 3 eri ajurivaihtoehtoa. Uudehkolla ja tehokkaalla koneella suositeltava versio on yleensä `WDM`. Seuraavassa taulukossa eräitä yleisimpiä ajureita:

| Lyhenne | Ajuri | Huomioitavaa |
|---|---|---|
WDM | Windows Driver Model | Viive yleensä alle 30 ms
MME | Windows Multimedia API | Vanhempi ajuri, viive n. 100 ms
KS | Direct Kernel Streming API | Erittäin alhainen viive, ei kaikissa laitteissa
ASIO | Audio Stream Input/Output | Viive erittäin alhainen, VST-laitteiden käyttämä äänikorttiajuri

Virtuaalisten tulojen osalta ainoa muutettava asetus on näytteistystaajuus (näytteiden määrä). Virtuaalikanavien yhteisen otsikon voi halutessaan muuttaa hiiren 2-painikkeella. Wiki-sivujen esimerkeissä se on Apps.

## Lähtöjen määritteleminen
Fyysiset lähdöt määritellään käyttämällä `Harware Out`-painikkeita `A1` - `A3` (1) ja valitsemalla laite ja ajuri (2). Ajuriksi kannattaa yleensä valita sama ajuri kuin mitä tuloissa on käyetty. Tämä ei kuitenkaan ole koko totuus. Vaativassa tuotantoympäristössä on syytä lukea VoiceMeeterin virallinen dokumentaatio.

Virtuaalisia lähtöjä ei tarvitse määritellä. Riittää, että sovellus johon ääni halutaan lähettää määritellään käyttämään oikea virtuaalilähtöä (`B1` = `VoiceMeeter Output` ja `B2` = `VoiceMeeter Output Aux`).

Ääntä käyttävissä sovelluksissa on yleensä omat asetukset, joiden avulla valitaan oikea äänilaite. Seuraavassa kuvassa on Teams-sovelluksen äänilaitteiden asetukset:

![Teams-ääniasetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/TeamsAsetukset.png)

## Virtuaaliset kaapelit
Virtuaaliset kaapelit mahdollistavat sovellusten kytkemisen suoraan fyysisiin tuloihin. Virtuaaliset kaapelit on ladattava erikseen. Yhden kaapelin voi ladata ilmaiseksi kokeilutarkoituksiin, mutta useammasta kaapelista on tehtävä lahjoitus ohjelmiston tekijöille. Lisäksi ostettavissa on `HIFI-cable`, joka on tarkoitettu esim. Dolby 5.1 audiota käyttävien laitteiden kytkemiseksi äänikortti tai muihin ASIO-liityntöihin virtuaalimikserin kautta. Wikisivujen esimerkeissä näitä kaapeleita tarvita.

# Äänen reitittäminen
Virtuaalimikserissä on käksi väylää (bus) `A`-väylässä ovat fyysisten laitteiden lähdöt. `B`-väylässä ovat puolestaan virtuaaliset äänilähdöt. Banana versiossa fyysisiä lähtöjä on 3 ja virtuaalisia 2. Tulot on varustettu painikkeilla `A1`, `A2` ja `A3`, joiden avulla tulot kytketään fyysiin lähtöihin. Painikkeilla `B1` ja `B2` tulot saadaan kytkettyä vastaaviin virtuaalilähtöihin. Virtuaalimikserin asetuksissa on mahdollista lisäksi kierrättää ääni ulkoisen sovelluksen (VST Host) kautta. Ulkoisessa sovelluksessa ääntä esikäsitellään ennen sen tuloa tasosäätimelle. Tästä tarkmennin äänivirheiden korjaamista koskevalla Wiki-sivulla.

# Virallinen dokumentaatio
Perusasiat selviävät parhaiten [VoiceMeeter-manuaalista](https://vb-audio.com/Voicemeeter/Voicemeeter_UserManual.pdf), muiden versioiden manuaaleissa on pääsääntöisesti versioon liittyviä ohjeita. Versiokohtaiset manuaalit löytyvät lataussivuilta.