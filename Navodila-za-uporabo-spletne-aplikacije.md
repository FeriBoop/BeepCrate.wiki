# Navodila za uporabo spletne aplikacije

## Kaj omogoča spletna aplikacija?
* prikaz index (domače) spletne strani, kjer se lahko generira oz. inicializira nova melodija
  * gumb, ki preusmeri uporabnika na [to](https://github.com/FeriBoop/BeepCrate/wiki/Navodila-za-uporabo-spletne-aplikacije) dokumentacijo
* prikaz matrix strani (stran za urejanje melodije), kjer lahko uporabnik spreminja nastavitve zvoka melodije, definira kateri toni, kdaj ter kako dolgo se bodo predvajali, spreminja globalne nastavitve melodije (hitrost, metrum), predvaja melodije in shranjuje oziroma naloži že obstoječe melodije
  * področje wave (val): omogoča uporabniku izbiro tipa frekvence z možnostmi frekvenc: ('sinus', 'kvadrat', 'žaga', 'trikotnik')
  * področje 1200 - -1200: predstavlja izbiro nastavitve razglasitve tona
  * področje Volume (glasnost): omogoča uporabniku nastaviti glasnost melodije
  * področje envelope (ovojnica): omogoča uporabniku nastaviti napad, razpad, vzdržitev in zaključek melodije oziroma tona
  * področje filter (filter): omogoča uporabniku nastaviti filter. Privzeto je filter izključen. po želji ga lahko kasneje tudi uporabnik izključi, če izbere none iz menija
  * področje effects (effekt): omogoča uporabniku nastaviti efekte, kot sta odmev in zamik. Privzeto sta izključena, vendar ju lahko po želji kasneje uporabnik vključi oz izključi
  * področje playback (predvajanje): omogoča, da uporabnik predvaja melodijo od začetka, od specifičnega indeksa in ustavlja
  * področje note selection (izbira not): omogoča, da uporabnik izbere dolžino tona, ki se predvaja in prikazuje znotraj matrike na dnu strani. Izbira lahko med šestnajstinkami, osminkami, četrtinkami, polovinkami in celinkami
  * področje BPM (hitrost) in Rythm (metrum): omogoča, da uporabnik izbere hitrost predvajanja in število četrtink znotraj takta (takt je predstavljen z odebeljenima črtama v matriki)
  * področje load (naloži) in save (shrani): omogoča, da uporabnik shrani ali naloži zapis melodije v oz. iz datoteke
  * **MATRIKA**: znotraj nje lahko uporabnik določa kateri toni se bodo predvajali. Pobarvani kvadratki pomenijo, da se bo tam slišal ta ton. Za definiranje dolžine, je potrebno predhodno izbrati enega izmed vrst not.

## Kako uporabljati aplikacijo?
Tukaj se predpostavlja, da ima uporabnik oz. Vi pred sabo že delujočo in odprto stran. Naslednji koraki ne služijo kot koraki, ki se jih je potrebno držati, ampak kot oporne točke za vse, ki Vas zanima kako se najlažje spoznati z ključnimi funkcionalnostmi in posledično lažjim spoznavanjem delovanja aplikacije.

### Koraki za hitro spoznavanje aplikacije
1. Ko pridete na našo spletno stran, se Vam prikaže t.i. "index" oziroma "domača" spletna stran. Tukaj lahko vidite pomožen tekst, povezavo do [te](https://github.com/FeriBoop/BeepCrate/wiki/Navodila-za-uporabo-spletne-aplikacije) ter gumb z napisom New Track (nova melodija / skladba).
2. Kliknite na gumb New Track
3. Odpre se Vam t.i. stram "matrix" (matrika) oz. stran za generiranje glasbe oz. melodije. Morda se na začetku zdi, da je ogromno komponent na njej, vendar pa z malo opisa oz. sprehoda po njih Vam zagotavljamo, da je uporaba v bistvu zelo preprosta (tudi za popolnoma glasbeno neuke ljudi).
4. Preden se posvetimo vsem gumbov, ki so Vam na voljo, je najbolje, da začnemo pri matriki, ki se nahaja na dnu strani in zaseda največji del zaslona. 
Nad matriko se nahajata 2 zelena gumba, ki služita za premik levo in desno po matriki. Torej, če želite videti videti kateri toni se nahajajo pred temi, ki jih vidite, kliknite na levi gumb, v nasprotnem primeru pa desni gumb. Prvi stolpec matrike vsebuje imena tonov, ki so Vam na voljo. V večini primerov, boste pred sabo videli 60 tonov (oziroma od C2 do C7). Če slučajno ne poznate imena teh tonov, potem je pomembno samo to, da so na vrhu višji toni in na dnu nižji toni. V prvi vrstici se nahajajo številke, ki predstavljajo indekse pozicij tonov. Ena številka pomeni pozicije šestnajstinske note. Torej 4 številke predstavljajo eno enoto znotraj skladbe. Če kliknete na te številko, lahko sedaj predvajajte melodije od te specifične točke, hkrati pa služi kot neke vrste navigacija po skladbi. Kar se tiče dolžine melodije, tu ni omejitev, omejitev je samo v tem, da je omejeno število različnih višin tonov.
5. Sedaj, ko smo na hitro opisali elemente matrike, je na vrsti, da se spoznate z njeno uporabo. Pomembno, je samo to, da preden kliknete na katero izmed polj matrike, pravilno izberite dolžino note, ki jo želite vnesti v matriko. Dolžine se nahajajo na vrhu znotraj področja **"note selection"** (izbira tonov). Privzeto je izbrana celinka (skupaj traja 16 kvadratkov), na voljo pa so Vam še polovinka (8 kvadratkov), četrtinka (4 kvadratke), osminka (2 kvadratka) in šestnajstinka (1 kvadratek). Torej ko izberete željeno dolžino, samo z levim klikom kliknite na eno izmed polj matrike in se Vam bo samodejno to polje (in še nekaj več - odvisno od dolžine note) pobarvalo določene barve (barve kot takšne niso toliko pomembne, pomembno je samo to, da ima vsaka dolžina tona drugačno barvo). Če se na neki točki odločite, da ne želite imeti na tisti poziciji tona, samo z desnim klikom kliknete na katerikoli pobarvani del, ki se ga želite znebiti.
6. Na tej točki ste se spoznali z delovanjem matrike, Verjetno ste tudi že na tej točki pobarvali kar nekaj kvadratkov. Zato je na vrsti, da Vas seznanimo z predvajanjem glasbe. Na vrhu desno se nahaja področje **"Playback"** (predvajanje), ki vsebuje 3 gumbe. Prvi gumb služi za predvajanje od specifičnega mesta v matriki (torej od indeksa, ki ste ga izbrali), druga dva gumba pa predvajata od začetka matrike (torej od indeksa 0). Med igranjme boste lahko opazili, da se prvi gumb spremeni. Takrat prvi gumb ni več za predvajanje, temveč za ustavljanje predvajanja.


