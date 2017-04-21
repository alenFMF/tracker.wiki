### Podatkovni model za voznik-vozilo-potni nalog
Imamo entitete voznik, vozilo in potni nalog. Voznik je uporabnik, ki se logira. Za vsakega uporabnika poznamo uporabniško ime (userId) in geslo (password). Vozilo ima svoj identifikator (npr. registrska tablica, vehicleId), ima pa še lahko dodatna polja, npr. opis (description). Potni nalog je opis pričakovane vožnje. Predstavlja zaporedje lokacij s časovnimi intervali, kdaj moramo na lokacijo najprej dospeti in kdaj jo moramo zapustiti. Omejitve so lahko samo enostranske. 
Potni nalog je načrt vožnje glede na katerega se bo kasneje ovrednostilo vožnjo. 

V sistemu bo možno sledenje tako z kot brez potnega naloga. To ali se neka sled šteje na nek potni nalog je dodatna informacija. Potni nalog je lahko brez lokacij (oz. omejitev). Primer take uporabe je: začnem voziti, odprem si potni nalog. Vozim se. Ko končam, si ga zaprem. Vmes lahko rečem, da se nek del potni ne šteje v potni nalog. 

Na potnem nalogu imamo zaporedje dogodkov, ki se sprožijo ob točno določenem času in imajo svoj pomen. Taki dogodki so:
* Začni potni nalog
* Zaključi potni nalog
* Začetek postanka (ne štej sled v potni nalog)
* Konec postanka (spet začni šteti v potni nalog).

Ti dogodki imajo dva timestampa:
* čas sprožitve dogodka
* čas upoštevanja dogodka
Tipično, ko bo dogodek sprožen, bosta časa enaka. Ampak lahko se zgodi, da je nekdo nekaj zašuštral (npr. se je ustavil nekje pa potem pozabili spet vklopiti konec postanka). Zato bo omogočeno urejanje teh dogodkov na način, da se lahko popravlja čas upoštevanja. Lahko da bomo dodali še kak dogodek, kjer pa tega ne bomo omogočili.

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

 