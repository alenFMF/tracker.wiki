### User
Na portal se registrira user kot oseba. Ima:
- userId: email
- password
- postingId (razloženo spodaj)

User lahko posta iz večih devicov. Vsak device mora imeti ID. Device ni treba registrirati, ampak se device ID pošlje med postanjem trackov.

Osnovna ideja: User je prijavljen in se tracka. Sistem omogoča deljenje (vpogled drugim userjem) časovnih izsekov sledi ter povezanih metainformacij na sledi.

Pomen postingId: če bo user postal na ruto /track/postGPS/postingId bo to indikator, da se ta post šteje pod userja. 

### Organizacijske grupe

Userji so organizirani v (organizacijske grupe). Organizacijska grupa je nabor:
- vključenih userjev, ki so sledeni. 
- vključenih administratorjev, ki lahko gledajo sledi. 
- vključenih vozil 
- vključenih potnih nalogov

Vsak uporabnik ima svojo *matično organizacijsko grupo*, v kateri je vedno admin. V to grupo se lahko včlanijo drugi sledeni uporabniki. S tem ti omogočijo vpogled njihovih sledi matičnemu uporabniku.
Vsak uprabnik lahko generira poljubno število novih organizacijskih grup in vanje začne vključevati userje, vozila in potne naloge.

### Vozila

Vozila imajo eno grupo kot matično. Lahko so vključena v več grup.
Updatajo jih lahko samo admini matične grupe.

### Vključevanje uporabnikov v grupe

Vključevanje uporabnika v grupo. Uporabnik se v grupo vključi s tem, da definira:
- vlogo pri vključitvi: user, admin
- časovni interval vključitve
- sledilne pravice: user (vse uporabnikove sledi), travelOrder (deli sledi na potnih nalogih)

Uporabnik ima lahko več vključitev v neko skupino. V matično uporabnikovo skupino se matičnemu uporabniku ni treba vključevati. Časovni interval vključitve se lahko koregira naknadno. Vključitev v skupino deluje tako po principu prošnje za vključitev s strani uporabnika ali povabila s strani grupe. Druga stran mora vabilo bodisi sprejeti ali zavrniti. Po določenem času vabilo lahko poteče oz. je preklicano.

### Vključevanje vozil v grupe

Podoben princip vključevanja v skupino velja za vozila. Prošnjo za vključitev vozila v neko skupino lahko sproži admin matične skupine vozila. Podobno lahko vabilo za vključitev vozila sprejme le admin matične skupine vozila.

### Potni nalogi

Potni nalogi so povezave voznikov in vozila v nekem omejenem časovnem obdobju, ki so inicirani s strani ene ali večih grup. Potni nalog ima eno matično grupo, katere admin jo lahko incira. Potni nalogi so načeloma definirani s temi parametri:
- časovni interval od začetka do konca
- množica sledenih uporabnikov (voznikov)
- vozilo
- cilji: množica lokacij in zahtevanih intervalov za prihod in odhod iz posamezne lokacije.
- množica dogodkov: dogodek ima nek identifikator, ki določa pomen, ter čas generiranja in čas aktualizacije. 


## Primeri, za boljše razumevanje

1) Uporabnik gre sam na pot. Lahko si ustvari potni nalog, ki se začne "zdaj" in se bo končal, ko bo konec vožnje. Ta potni nalog lahko naknadno "poeditira", tako da popravi začetni in končni čas ter doda kake dogodke (npr. začetek začasne prekinitve, konec začasne prekinitve, ovira na cesti...) Vsak tak dogodek je definiran z:
- tipom (v naprej definiran nabor)
- opisom (neobvezno)
- časom generiranja (lahko je generiran po koncu vožnje)
- časom aktualizacije, ki mora biti znotraj trajanja potnega naloga.

Uporabnikova matična grupa je matična za ta potni nalog. In uporabnik lahko doda kako drugo grupo na ta potni nalog, ki potem dobi pravico, da gleda ta potni nalog, ki pomeni, da lahko v času potnega naloga vidi uporabnikovo sled ter podatke o vozilu. S tem posredno dovoli vpogled v svojo sled za čas potnega naloga.

2) Uporabnik je vključen v neko grupo G s pravico, da se ga sledi samo preko potnih nalogov. Grupa G ni matična grupa uporabnika. Admin grupe G sestavi nek potni nalog in ga pošlje voznikom. Če uporabnik potrdi potni nalog, s tem da pravico do sledenja tekom celega potnega naloga. Če gre za več uporabnikov, se z ustreznimi dogodki definira, kdaj se katerega sledi.