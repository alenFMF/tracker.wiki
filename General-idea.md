Na tej strani je opisana delovna verzija osnovne ideje sistema. Sistem je nekakšen "facebook" userjev, ki delijo vpogled v svoje sledi. Sharing poteka preko organizacijskih skupin, ki vsebujejo admine (gledalce sledi) in sledence (userje, providerje sledi). Vključevanje v skupine je lahko časovno omejeno. Skupine vsebujejo tudi vozila in potne naloge. 

### Entiteta uporabnik

Na portal se registrira uporabnik kot oseba. Ima:
- userId: email
- password
- postingSecret (razloženo spodaj)

Uporabnik lahko post-a iz večih naprav (device). Vsaka naprava mora imeti deviceId. Naprave ni treba registrirati, ampak se deviceId pošlje med pošiljanjem sledi.

Osnovna ideja: uporabnik je prijavljen in je sleden. Sistem omogoča deljenje (vpogled drugim userjem) časovnih izsekov sledi ter povezanih metainformacij na sledeh.

Pomen postingSecret: če bo uporabnik postal na ruto /track/postGPS/postingSecret, bo to indikator, da se ta post šteje pod userja. 

### Organizacijske grupe

Entitete sistema so organizirane v organizacijske grupe. Organizacijska grupa je nabor:
- vključenih userjev, ki so sledeni. 
- vključenih administratorjev, ki lahko gledajo sledi. 
- vključenih vozil 
- vključenih potnih nalogov

Vsak uporabnik ima svojo matično organizacijsko grupo, v kateri je vedno admin. V to grupo se lahko včlanijo drugi uporabniki, kot vpogledovalci (admin) ali sledenci (user). 

Vsak uprabnik lahko generira poljubno število novih organizacijskih grup in vanje začne vključevati druge uproabnike, vozila in potne naloge.

### Vozila

Vozila imajo eno grupo kot matično. Lahko so vključena v več grup.
Updatajo jih lahko samo admini matične grupe.

### Vključevanje uporabnikov v grupe

Uporabnik se v grupo vključi s tem, da se definira:
- vlogo pri vključitvi: user, admin
- časovni interval vključitve: od-do ali od-do + periodika (vsak dan, vsak teden, vsak mesec)
- sledilne pravice: user (vse uporabnikove sledi), travelOrder (deli sledi na potnih nalogih)

Uporabnik ima lahko več vključitev v neko skupino npr. za različna obdobja, različne vloge (USER, ADMIN), ... V matično uporabnikovo skupino se matičnemu uporabniku ni treba vključevati, saj se skupina in vključitev definirata ob registraciji. Časovni interval vključitve se lahko koregira naknadno. Vključitev v skupino deluje tako po principu prošnje za vključitev s strani uporabnika ali povabila s strani grupe. Druga stran mora vabilo bodisi sprejeti ali zavrniti. Po določenem času vabilo lahko poteče oz. je zavrnjeno. Uporabnik lahko sproži prošnjo za vključitev v skupino v vlogi USER. Če je skupina javna, potem adminom skupine ni potrebno potrjevati (potrjujejo lahko admini). Uporabnik ne more sprožiti zahtevka za vlogo ADMIN. V imenu skupine sproža in potrjuje zahtevke za vključevanje katerikoli ADMIN skupine. Sproža lahko zahteve do uporabnikov za obe vlogi (USER, ADMIN).
Vsako povabilo je lahko sprejeto ali zavrnjeno z druge strani. Povabil se ne popravlja (oz. jih lahko popravlja le sistemski admin). Pravice v povabilu so lahko ALLOW (dovoli) ali DENY (zavrni). Uporabnik lahko kadarkoli sproži vlogo DENY, ki se samopotrdi, a le za čas od trenutka sprožitve dalje (ne more za nazaj - to lahko naredi le sistemski admin).

### Vključevanje vozil v grupe

Podoben princip vključevanja v skupino velja za vozila. Prošnjo za vključitev vozila v neko skupino lahko sproži ADMIN matične skupine vozila. Podobno lahko vabilo za vključitev vozila sprejme le ADMIN matične skupine vozila.

### Dogodki

Dogodki so posebni zaznamki. Vsak tak dogodek je definiran z:
- tipom (v naprej definiran nabor)
- opisom (neobvezno)
- parametri
- časom generiranja (lahko je generiran po koncu vožnje)
- časom aktualizacije, ki mora biti znotraj trajanja potnega naloga.

V abstraktnem smislu bi lahko bil vsak GPS vzorec dogodek posebnega tipa, čeprav GPS vzorce vodimo ločeno.

### Cilji

Cilji so zaznamki, ki določajo časovne in prostorske zahteve (npr. uporabnik mora biti na neki lokaciji med nekima časoma.

### Potni nalogi

Potni nalogi so povezave voznikov, vozila, dogodkov in ciljev v nekem omejenem časovnem obdobju, ki so inicirani s strani ene grupe - matične grupe. V imenu grupe potni nalog inicira admin, tako da postavi cilje (predviden čas in morda lokacija začetka, konca). Ta lahko tudi omogoča sharing tega potnega naloga drugim grupam (t.j. vpogled njihovim adminom). Potni nalogi so načeloma definirani s temi parametri:
- posebni dogodki (začetek, konec)
- množica sledenih uporabnikov (voznikov, vsaj eden)
- vozilo
- cilji: začetek, konce ter množica lokacij in zahtevanih intervalov za prihod in odhod iz posamezne lokacije (opcijsko).
- množica dogodkov: dogodek ima nek identifikator, ki določa pomen, ter čas generiranja in čas aktualizacije. 

## Primeri, za boljše razumevanje

1) Uporabnik gre sam na pot. Lahko si ustvari potni nalog, ki se začne "zdaj" in se bo končal, ko bo konec vožnje. Ta potni nalog lahko naknadno "poeditira", tako da popravi začetni in končni čas ter doda kake dogodke (npr. začetek začasne prekinitve, konec začasne prekinitve, ovira na cesti...) 

Potni nalog lahko poshera eni ali večim skupinam.

Uporabnikova matična grupa je matična za ta potni nalog in vozilo mora biti bodisi definirano v tej skupini ali mora biti vključeno v to skupino. Uporabnik lahko doda kako drugo grupo na ta potni nalog, ki potem dobi pravico, da gleda ta potni nalog (t.j. sharing). To pomeni, da lahko v času potnega naloga vidijo admini te grupe uporabnikovo sled ter podatke o vozilu v nalogu. S tem posredno dovoli vpogled v svojo sled za čas potnega naloga.

2) Uporabnik je vključen v neko grupo G s pravico, da se ga sledi samo preko potnih nalogov (način vključitve). Grupa G ni matična grupa uporabnika. Admin grupe G sestavi nek potni nalog in ga pošlje uporabniku in sovoznikom. Če uporabnik potrdi potni nalog, s tem da pravico do sledenja sebe tekom celega potnega naloga. Če gre za več uporabnikov (sovoznikov), se z ustreznimi dogodki definira, kdaj se katerega sledi.