# UX za nadzor znotraj grup:
Kot smo danes na sestanku govorili želimo intuitiven UI za opravljanje akcij znotraj neke grupe.  
Kot Supervisor(admin grupe) želimo imeti 3 različne akcije:  
- dodajanje uporabnika v grupo,  
- pregled nad obstoječimi prošnjami (iz strani uporabnika) za vključitev v grupo,  
- pregled nad obstoječimi povabili (iz strani administratorjev) uporabnikov v grupo.  

## Implementacija:
V supervisor pogledu imamo v levem oknu seznam vseh grup, v katere imamo vpogled.  
Ko eno izmed njih izberemo, se odpre seznam vseh uporabnikov vključenih v tej grupi in se grupa upošteva kot izbrana. Status "izbrana" pomeni, da na zemljevidu pokažemo le GPS sledi (označenih/določenih) uporabnikov iz the grupe.  
Zraven imena grupe imamo gumb (ikona zobnik "settings"). Klink na gumb odpre novo okno z zgornjimi akcijami za administratorja. Vsaka akcija je implementirana v svojem zavihku:  
### Zavihek 1: "Add a user"
V prvem zavihku imamo implementirano dodajanje novih uporabnikov. Po principu povabil uporabnikov (prijateljev) na FB dogodek. Na tej strani potrebujemo search polje, v katerem iščemo med vsemi obstoječimi uporabniki. Search se izvede po vsakem vpisanem znaku in izpišemo vse najdene uporabnike glede na vnesen niz. Te predstavimo kot seznam vizitk posameznih uporabnikov.  
Vizitke vsebujejo uporabnikovo ime, sliko?, stanje v povezavi z grupo in na podlagi stanja možne akcije, to so:
- Že v grupi. Možne akcije: odstrani iz grupe.  
- Že povabljen a še ni sprejel povabila. Možne akcije: prekliči povabilo.
- Že zaprosil za udeležitev v grupi. Možne akcije: Sprejmi/zavrni prošnjo.
- Še ni povabljen in še ni zaprosil za udeležitev v grupi. Možne akcije: Povabi v grupo.

### Zavihek 2: "Extended invitations"
Drugi zavihek je namenjen upravljanju vseh povabljenih uporabnikov.  
Tukaj vidimo zgodovino vseh povabljenih uporabnikov. Spet imamo seznam vizitk posameznih uporabnikov.  
Vizitke vsebujejo uporabnikovo ime, sliko?, stanje povabila in možne akcije:
- Uporabnik se še ni odzval na povabilo. Možne akcije: prekini vabilo.  
- Uporabnik se je odzval na povabilo (Sprejel/zavrnil, primerno označeno). Možne akcije: Odstrani iz tega seznama.

### Zavihek 3: "Requests to join"
Zadnji zavihek je namenjen upravljanju prošenj za vključitev v grupo iz strani uporabnikov.  
Tukaj vidimo vse obstoječe prošnje za vključitev. Spet imamo seznam vizitk posameznih uporabnikov.  
Te vsebujejo uporabnikovo ime, sliko? in gumb za sprejem/odobritev in zavrnitev prošnje.