# OpenTracker - user experience
![UI - tabla](http://shrani.si/f/8/3n/44xO0N20/20170629150724.jpg)### UI  
UI ločen na:  
- supervisor,  
- "user",  
in dve opciji:  
- live,  
- history.

Konbinacije ustvarijo 4 različne UXe.

Vidiki spletne strani:  
    - Public (normalni uporabniki, registracija na strani, ...)  
    - Bussiness (poseben API za ustvarit grupe/userje/hierarhija/...).  

Ločuje ju dropdown meni, v katerem izbereš v kateri vidik se želiš pisat. Na backu so to ločeni uporabniški računi. 

---

### UX1 - supervisor, live
#### Objekti:  
- zemljevid,  
- grupe z userji (kateri userji so prikazani in kdaj, aktivni/neaktivni, kaj to pomeni ...),  
- časovni okvir (za kako dolgo nazaj želim videt tracke),  
- user tail, on/of,  
- 

#### Funkcionalnosti:  
- pregled nad grupami in userji, izbira katerega userja trackat na mapi,  
- nastavit časovni okvir v katerem želimo videti tracke,  
- _dodajanje in editiranje potnih nalogov_,  
- 


Tukaj želimo ustvarit okolje namenjeno aktualnemu spremljanju nadzorovanih uporabnikov v večih grupah. 

#### Želimo:  
- Preprost UI,   
- nič ali malo filtrov,  
- 

#### Ideje:  
- Od vsake grupeti kaže pogled aktivne userje z repi(dolgimi max 30 min) v zadnjih (3-6 urah). Zraven vsakega userja pišejo tudi minute od zadnje "aktivnosti" (minute se začnejo izpisovati le po prvih 15 min neaktivnosti).

---

### UX2 - supervisor, history
#### Objekti:  
- zemljevid,  
- grupe z userji,  
- časovni okvir (časovni interval, od -do, kdaj želim videt tracke),  
- 

#### Funkcionalnosti:  
- pregled nad grupami in userji, izbira katerega userja trackat na mapi,  
- nastavit časovni okvir v katerem želimo videti tracke,  
- _dodajanje in editiranje potnih nalogov_,  
- 

#### Želimo:  
- Preprost UI,   
- nič ali malo filtrov,  
- 

Tukaj želimo ustvarit okolje namenjeno pregledu obstoječih trackov in potnih nalogov za različne userje v različnih skupinah. Težava, ki nastane je: kako učinkovito prikazati userje in tracke, glede na to, da so lahko tracki diskretni in drugače časovno omejeni, kot pa časovni okvir, v katerem iščemo.  
npr.: supervisor želi videti vse tracke v zadnjem tednu, večina userjev je sharala tracke le prejšnji teden. Kaj mi UI pokaže? vse userje, samo tiste ki imajo tracke v obstoječem časovnem okvirju, kako jih sortira, ...

#### Ideje:  

---

### UX3 - user, live
#### Objekti:  
- zemljevid,  
- trenutni(zadnji) track,  
- časovni okvir (časovni interval, za kako dolgo nazaj želim videti tracke),  
- semafor (kvaliteta signala, tracking on/off),  
- seznam grup, kam se trenutni(zadnji) track shara,  
- 

#### Funkcionalnosti:  
- "pregled nad grupami" (seznam) v katere se shara trenutni track (možnost spremembe, prekinitev sharanja, dodajanje grup v katere se shara,...),  
- nastavit časovni okvir v katerem želimo videti tracke,  
- možnost dodajanja dogodkov na trenutni track,  
- _dodajanje in editiranje potnih nalogov_,  
- 


Tukaj želimo ustvarit okolje namenjeno aktualnemu spremljanju večih grup s katerimi se deli trenutna sled. 

#### Želimo:  
- Preprost UI,   
- nič ali malo filtrov,  
- 

#### Ideje:  
- Izris trenutnega potnega naloga (če obstaja) in zadnjih x min tracka (če obstaja potni nalog imamo prikaz celotnega potnega naloga), ter semafor, ki sporoča kvaliteto signala. (seveda tudi switch tracking on/of),  
- Uporabniku nebi dal možnosti za izbiro x(kako dolg rep mu aplikacija prikazuje), ko se trackaš te ne zanima tolko kje si bil, kot te zanima če imaš dober signal in če trackanje deluje (ob pogoju, da sploh gledaš na napravo med sledenjem).  
- gumb (+) za dodajanje dogodkov in UI za ustvarjanje dogodkov (okno za vnos teksta, dropdown(v nastavitvah možnost dodajanja teh prednastavljenih izbir) za izbiro teksta (pavza, malca, dropoff/pickup potnika, ...  

---

### UX4 - user, history
#### Objekti:  
- zemljevid,  
- časovni okvir (časovni interval, od -do, kdaj želim videt tracke),  
- svoji tracki,  
- potni nalogi,  
- 

#### Funkcionalnosti:  
- pregled nad svojimi tracki v nekem časovnem okvirju, 
- možnost dodajanja dogodkov na posamezne tracke,  
- možnost sharanja trackov (s kom, kateri del - časovni interval),  
- nastavit časovni okvir v katerem želimo videti tracke,  
- editiranje/odstranjevanje deljenih trackov (odstranitev shara, sprememba časovnega intervala,...)
- možnost popravkov trackov,  
- _dodajanje in editiranje potnih nalogov_,  
- 

#### Želimo:  
- Preprost UI,   
- nič ali malo filtrov,  
- 

Tukaj želimo ustvarit okolje namenjeno pregledu obstoječih trackov in potnih nalogov. To je lokacija, kjer bodo uporabniki lahko pregledali svoje tracke, jih dopolnili s kakšnimi dogodki, sharali z novimi skupinami (posameznimi uporabniki?), 

#### Ideje:  

### Dobri splošni primeri:  
* [life360](https://www.life360.com/circles/?#/map)  
Večina UI-ja, vključno s pregledom poti. (Časovni interval bi lahko naredili drugače)  
* [sports-tracker](http://www.sports-tracker.com/explore)  
Primer spletnega portala za športno sledenje. Dober pregled nad zemljevidom in posameznimi potmi, ni grup.  

