# Virtuaalinen Studio
Kun virtuaalimikseriin lisätään sopiva `VST-host`-ohjelmisto, kuten `Cantabile Lite`, voidaan käyttää satoja ilmaisia äänenkäsittelytyökaluja, joita studiolaitteita valmistavat yritykset jakavat omilla internet-sivuillaan. VST on lyhenne käsitteestä Virtual Studio Technology. Seuraavassa kuvassa on luonnos häiriönpoistamiseen sekä paukkeen (pop) ja sihinän (hiss) poistamiseksi. Tarkoituksena on poistaa taustahälyä sekä rakentaa ns. pop filter ja de-esser. Tähän tarkoitukseen käytetään VST-laajennuksia (plugin).

![Suunnielma VST liitännäisten käyttöönottoa varten](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/VSTSuunnitelma.png)

Luonnos toteutettuna näyttää seuraavalta.

![Taustahälysuodin ja puhevirheiden poistoon suunniteltu tasokorjain Cantabile-ohjelmassa](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/VlmisFiltteri.png)

Mikserin ulkopuolella tehdyn työn jälkeen äänitasot on saatu lähelle 0 dB tasoa. Myös kaikua on pienennetty äänenlaadun paranemisen jälkeen.

![Lopulliset tasosäädöt mikserissä](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/LopullisetTasos%C3%A4%C3%A4d%C3%B6t.png)

## Valmistelevat työt virtuaalimikserissä
Jotta mikseriin syötettyä signaalia voitaisiin muokata ulkoisessa sovelluksessa, yhteys tulon ja siihen liittyvien säätöjen välillä on katkaistava. Katkaisu mahdollistaa ulkoisen ohjelmiston kytkemisen tähän väliin. Toiminto tehdään virtuaalimikserin `Menu`-painikkeella. Avautuvasta valikosta siirrytään asetuksiin `System settings / Options`. Tämän jälkeen aktivoidaan `PRE-Fader inputs` klikkaamalla halutun tulon molempia stereokanavia.

![Yhteyden katkaiseminen tulon ja säätimien väliltä](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Katkaisu.png)

## Cantabile Lite
Eräs suosituimmista ilmaisista VST-alustoista on Cantabile Lite. Sen voi ladata osoitteesta [https://www.cantabilesoftware.com/free-vst-host](https://www.cantabilesoftware.com/free-vst-host). Sovelluksen käyttö vaatii rekisteröitymisen, jonka voi tehdä ohjelman lautauksen yhteydessä. Sovelluksen valmistaja lähettää sähköpostiin avainkoodin, jolla ohjelma aktivoidaan asennuksen yheydessä. Itse asennus on varsin suoraviivainen, mutta käyttöönottovaiheessa on tehtävä joitakin asetuksia: 

![Asennusvaihtoehdot](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Cantabile1.png)

Ikkunassa olevan painikkeen avulla pääsee katsomaan YouTube-videon, jonka katsomalla pääsee sisälle ohjelman tärkeimpiin toimintoihin ja käsitteisiin. Seuraavassa vaiheessa tehdään ehkä tärkein `VoiceMeeter`-sovellukseen liittyvä asetus: määritellään käytettävä ääniajuri.

![Ääniajurin määritys](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Cantabile3.png)

Ääniajuriksi valitaan `Banana`-versiota käytettäessä `VoiceMeeter insert virtual ASIO`(1). Tämä ajuri mahdollistaa kytkeytymisen VoiceMeeter:n fyysisiin tuloihin. Näytteistystaajuuteen ja sen käyttämien puskureiden kokoon voi jättää oletusasetukset.

![Tulojen ja lähtöjen asetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Cantabile4.png)

Sovelluksen oletusasetuksissa on valmiiksi määriteltynä päämikrofoni `in: MainMicrophone` ja oletuskaiuttimet `out: Main Speakers (Default)` sekä metronomi (1). Ne on liitetty VoiceMeeter-laitetuloon 1. Jos mikrofoni on kytektty tähän tuloon, muutoksia ei tarvita. `IN#1` viittaa VoiceMeeterin `Harware Input 1`:en. Jos muita laitteita halutaan ottaa käyttöönn voi luoda uusia audioportteja `Add`-painikkeella (2). Niiden nimet voi keksiä vapaasti. Niiden tuloina (in) ja lähtöinä (out) on aina sama VoiceMeeter-laite, esim. `IN#2`, kun haluat tuoda ohjelmaan toisen laitetulon VoiceMeeteristä.

Midi-koskettimistoa koskevat kysymykset voi ohittaa, jolloin käytössä on tietokoneen kuvaruudulta käytettävä koskettimisto.

![VST-laajennusten hakemistojen määritteleminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Cantabile6.png)

Ohjelmalle ilmoitetaan niiden hakemistojen polut, joista sen halutaan etsivän VST-laajennuksia. Kun asennat laajennuksia, niille luodaan yleensä oma kansio `Program Files`- (64 b) tai `Program Files (x86)`-hakemistoon (32b). Lisää kaikkien valmistajien kansiot `Add`-painikkeella (1).

![VST-Liitännäisten lisäys ja kytkentä](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/Cantabile7.png)

Asetusten määrittelyn jälkeen päästään luomaan uutta virtuaalista studiolaitteistoa. Cantabile kutsuu laitteistoa nimellä NewSong. Kuvaruudun vasemmassa reunassa näkyvät käytössä olevat laitteet (1), koneen ja ohjelman kuorimitustiedot (2). VST-liitännäisiä voidaan lisätä joko langoituspiiroksesta tai luettlonäkymästä (3). Ensimmäinen laite voidaan lisätä klikkaamalla +-merkkiä (4).

![VST-liitänäiset langoituspiirroksessa](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/H%C3%A4iri%C3%B6npoistonLis%C3%A4ys.png)

Piirrokseen voidaan lisätä uusia liitännäisiä hiiren 2-painikkeella. Laitteet ja komponentit kytektään toisiinsa vetämällä viivoja hiirellä. Kuvassa Mikrofoni on kytketty ensin `reafir_standalone`-suodattimen sisääntuloon `Stereo In`. Suodattimen ulostulo `Stereo Out` on puolestaan kytketty `TDR Nova`-taajuuskorjaimen sisääntuloon. Taajuuskorjaimen ulostulo puolestaan on kytetty kaiutinliitäntään, josta se menee takaisin VoiceMeeter-sovellukseen. Klikkaamalla liitännäisen nimeä saadaan avattua sen käyttöliittymä:

![Liitännäisen käyttöliittymä](https://github.com/Raision-seudun-koulutuskuntayhtyma/VirtuaaliMikseri/blob/main/Docs/Pictures/LeikattuTaustamelu.png)




