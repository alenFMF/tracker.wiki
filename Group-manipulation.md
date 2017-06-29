# UX za nadzor znotraj grup:
Kot smo na sestanku dorekli, želimo intuitiven UI-"user interface" za opravljanje akcij znotraj neke grupe.  
Kot Supervisor(admin grupe) želimo imeti 3 različne akcije:  
- dodajanje uporabnika v grupo,  
- pregled nad obstoječimi prošnjami (iz strani uporabnika) za vključitev v grupo,  
- pregled nad obstoječimi povabili uporabnikov v grupo (iz strani administratorjev).  

![UI - tabla](http://shrani.si/f/8/3n/44xO0N20/20170629150724.jpg)

## Implementacija:
V supervisor pogledu imamo v levem oknu seznam vseh grup, v katere imamo vpogled.  
Ko eno izmed njih izberemo, se odpre seznam vseh uporabnikov vključenih v tej grupi in se grupa upošteva kot izbrana. Status "izbrana" pomeni, da na zemljevidu pokažemo le GPS sledi (označenih/določenih) uporabnikov iz the grupe. Naenkrat je lahko izbrana le ena grupa.  
Zraven imena grupe imamo gumb (ikona zobnik "settings"). Klink na gumb odpre novo okno z zgornjimi akcijami za administratorja. Vsaka akcija je implementirana v svojem zavihku:  

### Zavihek 1: "Add a user"
V prvem zavihku imamo implementirano dodajanje novih uporabnikov. Po principu povabil uporabnikov (prijateljev) na FB dogodek. Na tej strani potrebujemo search polje, v katerem iščemo med vsemi obstoječimi uporabniki. Search se izvede po vsakem vpisanem znaku in takrat izpišemo vse najdene uporabnike glede na vnesen niz. Te predstavimo kot seznam vizitk posameznih uporabnikov.  
Vizitke vsebujejo uporabnikovo ime, sliko?, stanje v povezavi z grupo in na podlagi stanja, možne akcije, to so:
- Stanje: Že v grupi. Možne akcije: odstrani iz grupe.  
- Stanje: Že povabljen, a še ni sprejel povabila. Možne akcije: prekliči povabilo.
__ALEN, _tukaj je treba razmisliti, ali želimo posebaj prikazati uporabnike, ki so že bili povabljeni a so povabilo zavrnili!___
- Stanje: Že zaprosil za udeležitev v grupi. Možne akcije: Sprejmi/zavrni prošnjo.
- Stanje: Še ni povabljen in še ni zaprosil za udeležitev v grupi. Možne akcije: Povabi v grupo.

_IDEJA: akcije so tukaj predstavljene z manjšimi ikonami, ki so hkrati gumbi (ob kliku izvršijo akcijo). Katere ikone se uporabijo je še stvar dogovora._

### Zavihek 2: "Extended invitations"
Drugi zavihek je namenjen upravljanju vseh povabljenih uporabnikov.  
Tukaj vidimo zgodovino vseh povabljenih uporabnikov. Spet imamo seznam vizitk posameznih uporabnikov.  
Vizitke vsebujejo uporabnikovo ime, sliko?, stanje povabila in možne akcije:
- Uporabnik se še ni odzval na povabilo. Možne akcije: prekini vabilo.  
- Uporabnik se je odzval na povabilo (Sprejel/zavrnil, primerno označeno). Možne akcije: Odstrani iz tega seznama. __ALEN, _tukaj je za premislit, če je sploh vredno izpisat uporabnike, ki so bili povabljeni in že sprejeli povabilo?___

_IDEJA: Tudi tukaj so akcije gumbi, podobno kot zgoraj._

### Zavihek 3: "Pending requests"
Zadnji zavihek je namenjen upravljanju prošenj za vključitev v grupo iz strani uporabnikov.  
Tukaj vidimo vse obstoječe prošnje za vključitev. Spet imamo seznam vizitk posameznih uporabnikov.  
Te vsebujejo uporabnikovo ime, sliko? in gumb za sprejem/odobritev in zavrnitev prošnje. 
__ALEN, _podobno tukaj, kaj storiti s tistimi, ki so poslali prošnjo in so bili zavrnjeni? (Tukaj pride v poštev tista "Blacklista", ki jo je omenjala Julija).___

# UX za nadzor grup iz strani uporabnika
Zelo podobna funkcionalnost kot zgoraj, le da v tem primeru iz vidika uporabnika (a.k.a. "sledeni") in želimo nadzor nad svojimi grupami (tiste, znotraj katerih delimo svojo GPS sled).  
Principi so zelo podobni kot zgoraj, le da je vloga uporabnikov zamenjana z grupami.  
Torej imamo tri zavihke:
- Zavihek 1: "Add a group", zavihek za iskanje grup in pošiljanje prošnje za sodelovanje v grupi.  
- Zavihek 2: "Pending requests", zavihek za pregled nad poslanimi prošnjami in pri vsaki prošnji možnost prekinitve.  
- Zavihek 3: "Extended invitations", zavihek za pregled nad obstoječimi vabili v grupe in pri vsakem vabilu možnost sprejetja/zavrnitve.