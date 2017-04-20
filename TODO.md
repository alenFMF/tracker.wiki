### Posting vseh podatkov v zvezi z vožnjo
* voznik
* vozilo
* potni nalog (če je že začet)

### Sporočanje stanja potnega naloga
Pripraviti podatkovni model za izvedbo potnega naloga
* številka
* dogodki
    * začetek 
    * konec
    * posebni dogodki
 
### Avtentikacijski servisi
* Servis, na katerega pošlješ username in geslo (preko https) in dobiš token.
* Tokenizacija vseh servisov
* Možnost avtentikacije preko GoOpti sistema.

### Poizvedbe 
* sled za potni nalog 
    * procesirani postanki
* sled za vozilo na časovnem intervalu
* sled za uporabnika po vozilih za časovni interval
* spisek vozil (s časom zadnje aktivnosti)
* spisek uporabnikov (s časom zadnje aktivnosti)

### Sistemske poizvedbe
* Klic na OSRM strežnik za projeciranje sledi
* Klic na GoOpti strežnik za pridobitev planov vizil


### Web aplikacija
* Login okno
* Mapa s prikazom trenutne pozicije vozila z oznako (oblačkom)
    * Razni zoomi glede na filtre, vozila (jih sproti definiramo)
    * Na mapi kaže postanke, če greš čez z miško čas postanka
    * Lahko smo v active mode (čas "do" je "zdaj") ali history mode, glede na nastavitev časovnega intervala.
   
* Panel s pregledom vozil glede na razne filtre:
    * vsa vozila, izbrana, aktivna vozila (definirati, kaj pomeni aktivnost)
    * ali prikazujemo sled v časovnem intervalu ali samo zadnjo točko
    * ali prikazujemo GPS sled ali projecirano sled
    * fultext search po vozilih, voznikih
    * časovni interval za prikaz sledi
* Graf hitrostnega profila vožnje

### Procesiranje potnega naloga
* Json format za potni nalog
    * lokacij s trajanjem postankov
    * predvideni kilometri
* Detektiranje deviacij
    * zamude prihodov/odhodov na lokacije
* Deviacije kilometrov 
 
### Service za konfiguracijo tracking naprav

### Vgraditev v GoOpti mobile app (interno)

 