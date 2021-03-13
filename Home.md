# Asentaminen

# Windows äänilähtöjen ja tulojen oletukset
Soveluksen asentamisen ja koneen uudelleenkäynnistämisen jälkeen määritellään oletusäänilaitteet ja niiden asetukset. Asetukset löytyvät käynnistysvalikosta: `Asetukset` - `Järjestelmä` - `Ääni`. 

Virtuaalimikserin ulostulot ovat tietokoneen sisääntuloja (mikrofoni) ja virtuaalimikserin sisääntuloihin kytketään tietokoneen ulostulot (kaiuttimiet). Tämä saattaa alussa vaikuttaa hämmentävältä, mutta jos virtuaalimikseriä ajattelee tietokoneen ulkopuolella olevana fyysisenä laitteena, tulot ja lähdöt ovat silloin loogisia: mikserin sisääntulo kytketään tietokoneen ulostuloon.

![Windows-ääniasetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/WinAsetukset.png)

Äänilähdöksi (kaiuttimeksi) määritellään `VoiceMeeter`-virtuaalimikserin sisääntulo `VoiceMeeter Input`

![Äänilähtöjen asetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Aani_Lahto.png)

Vastaavasti äänitulojen asetuksiin määritellään `VoiceMeeter Output`.

![Tietokoneen äänitulojen määritys](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Aani_Syote.png)

Asetusten tekemisen jälkeen kannattaa vielä katsoa äänilaitteiden luettelo `Äänilaitteiden hallinta`-linkin avulla:

![Virtuaaliset äänilaitteet](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/VirtuaalisetAanilaitteet4.png)

Kuvassa virtuaalisia tuloja ja lähtöjä on 3. VoiceMeeter Banana pystyy käyttämään niistä kuitenkin vain kahta. `VAIO3` -tulot ja -lähdöt ovat käytettävissä vain Potato-versiossa. Lisäksi voidaan ottaa käyttöön ns. virtuaalikaapeleita (Virtual Cable), joiden avulla voidaan kytkeä virtuaalisia äänilaitteita myös todellisten laitteiden tuloihin. Jos virtuaalikaapeleita on asennettu, ne näkyvät myös laitelistassa.

# Tulojen ja lähtöjen käyttöönotto
Ennen tulojen ja lähtöjen määrittelemistä kannattaa tehdä suunnitelma siitä, mitä fyysisiä laitteita käytetään ja mitkä sovellukset vaativat virtuaalisten tulojen tai lähtöjen käyttämistä. Suunnitelman voi tehdä perinteisesti kynällä ja paperilla. Seuraavassa kuvassa on suunniteltu mikserin käyttämistä Teams-kokousten äänen laadun parantamiseen. Harmaalla värillä on piirretty Teams-sovelluksessa tarvittavat laitteet: mikrofoni ja kuulokkeet. Niiden fyysiset vastineet on piirretty ja kytketty mikserin liitäntöihin. Tarvittavat virtuaaliset kanavat on kytketty Teams-ohjelman äänituloihin ja -lähtöihin. 

![Suunnitelma tulojen ja lähtöjen käytöstä](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Suunnitelma.png)

# Äänen reitittäminen

# Äänen säätäminen
