Na tej strani je opisana delovna verzija osnovne ideje sistema. Sistem je nekakšen "facebook" userjev, ki delijo vpogled v svoje sledi. Sharing poteka preko organizacijskih skupin, ki vsebujejo admine (gledalce sledi) in sledence (providerje sledi). Vključevanje v skupine je lahko časovno omejeno. Skupine vsebujejo tudi vozila in potne naloge. 

### Entiteta uporabnik

Na portal se registrira uporabnik kot oseba. Ima:
- userId: email
- password
- postingId (razloženo spodaj)

Uporabnik lahko posta iz večih naprav (device). Vsaka naprava mora imeti deviceId. Naprave ni treba registrirati, ampak se deviceId pošlje med pošiljanjem sledi.

Osnovna ideja: uporabnik je prijavljen in je sleden. Sistem omogoča deljenje (vpogled drugim userjem) časovnih izsekov sledi ter povezanih metainformacij na sledeh.

Pomen postingId: če bo uporabnik postal na ruto /track/postGPS/postingId bo to indikator, da se ta post šteje pod userja. 

### Organizacijske grupe

Entitete sistma so organizirane v organizacijske grupe. Organizacijska grupa je nabor:
- vključenih userjev, ki so sledeni. 
- vključenih administratorjev, ki lahko gledajo sledi. 
- vključenih vozil 
- vključenih potnih nalogov

Vsak uporabnik ima svojo matično organizacijsko grupo*, v kateri je vedno admin. V to grupo se lahko včlanijo drugi uporabniki, kot vpogledovalci (admin) ali sledenci (user). 

Vsak uprabnik lahko generira poljubno število novih organizacijskih grup in vanje začne vključevati druge uproabnike, vozila in potne naloge.

### Vozila

Vozila imajo eno grupo kot matično. Lahko so vključena v več grup.
Updatajo jih lahko samo admini matične grupe.

### Vključevanje uporabnikov v grupe

Uporabnik se v grupo vključi s tem, da definira:
- vlogo pri vključitvi: user, admin
- časovni interval vključitve: od-do ali od-do + periodika (vsak dan, vsak teden, vsak mesec)
- sledilne pravice: user (vse uporabnikove sledi), travelOrder (deli sledi na potnih nalogih)

Uporabnik ima lahko več vključitev v neko skupino npr. za različna obdobja, različne vloge, ... V matično uporabnikovo skupino se matičnemu uporabniku ni treba vključevati. Časovni interval vključitve se lahko koregira naknadno. Vključitev v skupino deluje tako po principu prošnje za vključitev s strani uporabnika ali povabila s strani grupe. Druga stran mora vabilo bodisi sprejeti ali zavrniti. Po določenem času vabilo lahko poteče oz. je preklicano.

### Vključevanje vozil v grupe

Podoben princip vključevanja v skupino velja za vozila. Prošnjo za vključitev vozila v neko skupino lahko sproži admin matične skupine vozila. Podobno lahko vabilo za vključitev vozila sprejme le admin matične skupine vozila.

### Potni nalogi

Potni nalogi so povezave voznikov in vozila v nekem omejenem časovnem obdobju, ki so inicirani s strani ene grupe - matične grupe. V imenu grupe potni nalog inicira admin. Ta lahko tudi omogoča sharing tega potnega naloga drugim grupam (t.j. vpogled njihovim adminom). Potni nalogi so načeloma definirani s temi parametri:
- časovni interval od začetka do konca
- množica sledenih uporabnikov (voznikov, vsaj eden)
- vozilo
- cilji: množica lokacij in zahtevanih intervalov za prihod in odhod iz posamezne lokacije (opcijsko).
- množica dogodkov: dogodek ima nek identifikator, ki določa pomen, ter čas generiranja in čas aktualizacije. 

## Primeri, za boljše razumevanje

1) Uporabnik gre sam na pot. Lahko si ustvari potni nalog, ki se začne "zdaj" in se bo končal, ko bo konec vožnje. Ta potni nalog lahko naknadno "poeditira", tako da popravi začetni in končni čas ter doda kake dogodke (npr. začetek začasne prekinitve, konec začasne prekinitve, ovira na cesti...) Vsak tak dogodek je definiran z:
- tipom (v naprej definiran nabor)
- opisom (neobvezno)
- časom generiranja (lahko je generiran po koncu vožnje)
- časom aktualizacije, ki mora biti znotraj trajanja potnega naloga.

Potni nalog lahko poshera eni ali večim skupinam.

Uporabnikova matična grupa je matična za ta potni nalog in vozilo mora biti bodisi definirano v tej skupini ali mora biti vključeno v to skupino. Uporabnik lahko doda kako drugo grupo na ta potni nalog, ki potem dobi pravico, da gleda ta potni nalog (t.j. sharing). To pomeni, da lahko v času potnega naloga vidijo admini te grupe uporabnikovo sled ter podatke o vozilu v nalogu. S tem posredno dovoli vpogled v svojo sled za čas potnega naloga.

2) Uporabnik je vključen v neko grupo G s pravico, da se ga sledi samo preko potnih nalogov (način vključitve). Grupa G ni matična grupa uporabnika. Admin grupe G sestavi nek potni nalog in ga pošlje uporabniku in sovoznikom. Če uporabnik potrdi potni nalog, s tem da pravico do sledenja sebe tekom celega potnega naloga. Če gre za več uporabnikov (sovoznikov), se z ustreznimi dogodki definira, kdaj se katerega sledi.