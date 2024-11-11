# Ideja in načrt projekta

## Ideja

Osrednja ideja tega projekta je izdelava spletne aplikacije za ustvarjanje elektro glasbe (glasba ustvarjena iz električnega valovanja), ki omogoča uporabnikom ustvarjanje tovrstne glasbe z uporabo preprostih orodij in zvokov, značilnih za klasične glasbene sintetizatorje in računalniške igre. Aplikacija je zasnovana z mislijo na uporabnike, ki želijo ustvarjati nostalgične melodije, eksperimentirati z zvokom, ali pa preprosto raziskovati svet retro glasbe brez, da bi potrebovali kakršno predhodno znanje iz tovrstnega področja. Torej s pomočjo klikanja po spletni strani, bi uporabnik lahko ustvaril skladbe, ki jih želi poslušati.

### Obseg ideje
* Spletna aplikacija (samo čelni del - ni potrebe po zalednem delu),
* Ustvarjanje glasbe s pomočjo TUBS (Time Unit Box System) notacije (v obliki matrike so predstavljene višine in dolžine posameznih tonov),
* Generiranje različnih zvokov (spreminjanje nastavitev oziroma lastnosti valovanja zvoka),
* Definiranje hitrosti (tempo) in metruma (število osnovnih enot/dob v enem ciklu) glasbe,
* Predvajanje zapisane glasbe od začetka ali od specificirane točke znotraj nje,
* Ustvarjanje več melodij, ki se lahko hkrati predvajajo,
* Shranjevanje in Uvažanje zapisa glasbe,
* Izvažanje zapisane glasbe v znane glasbene formate (.mp3, .wav).

## Načrt
Izdelava [zgoraj naveden ideje](#ideja) je planirana na obdobje dolžine 5-ih tednov (projekt torej traja od 8.10.2024 do 12.11.2024). Pri čemer si tedni sledijo po naslednjih fazah razvoja:
1. Oblikovanje ideje,
2. Načrtovanje ideje,
3. Razvoj (programiranje) spletne aplikacije,
4. Razvoj (programiranje) spletne aplikacije + testiranje in pisanje dokumentacije,
5. Zaključevanje projekta (zadnji popravki na spletni aplikaciji in dokumentaciji) ter priprava na predajo in predstavitev projekta.

### Uporabljene tehnologije za razvoj projekta
* Github - za verzioniranje in deljenje kode projekta ([dokumentacija](https://docs.github.com/en/get-started/start-your-journey/git-and-github-learning-resources)),
* Jira - za izvajanje agilnega pristopa razvoja projekta, planiranje in beleženje napredka razvoja ([dokumenatacija](https://www.atlassian.com/software/jira/guides/getting-started/introduction)),
* Discord - za izvajanje komunikacije in sestankov med člani projekta ([dokumentacija](https://support.discord.com/hc/en-us/articles/360045138571-Beginner-s-Guide-to-Discord)),
* Github wiki - za pisanje dokumentacije projekta ([dokumentacija](https://docs.github.com/en/communities/documenting-your-project-with-wikis)).

### Uporabljena agilna metoda za razvoj projekta ([link](https://www.atlassian.com/agile/kanban))
Tekom razvoja se uporablja agilna metoda imenovana Kanban, oziroma Kanban tabla. Gre za eno, če ne celo najosnovnejšo metodo agilnega pristopa, ki temelji na t.i. karticah, ki predstavljajo posamezna opravila in se nahajajo na t.i. tabli. Vsako opravilo se lahko na tej tabli nahaja ali znotraj območja "še ne začeto", "v izdelavi" ali "že končano" (oz. različne variance tega). Ta opravila so na začetku razvoja v prvem območju, tekom njega se premikajo iz enega območja v drugega in so na koncu (zaželjeno vsa) v zadnjem območju. Za potrebe našega projekta se omejimo na 3 območja ("še ne začeto", "v izdelavi" ali "že končano") ter znotraj kartic pišemo le opravila vezana na programski (razvojni) del projekta (brez faz načrtovanja, dokumentiranja,...).
Pomembno je izpostaviti tudi, da se vsako opravilo dodeli članu skupine, ko le ta začne z njegovim razvojem. Hkrati pa tudi, da se "commiti" na Githubu sproti povezujejo s posameznimi opravili (torej vsak pomemben "commit" mora pripadati vsaj enemu izmed podanih opravil na tabli).

### Načrti sestankov
Tekom razvoja se pričakujejo sestanki na tedenskem nivoju. Datum in ura sestanka se lahko spreminjajo iz tedna v teden, vendar je planirano imeti sestanke vsak torek dopoldne. Ti sestanki služijo sinhronizaciji dela in opravil med člani skupine. Ti sestanki so lahko različnih dolžin (odvisno od
potrebe in količine narejena dela), vsekakor pa mora biti na njih opisano dosedanjo delo, prilaganje trenutnih opravil ter razdelitev dela za do prihodnjega sestanka. Izmed teh sestankov sta najpomembnejša prvi (začetni) sestanek, ki definira idejo in načrt, ter zaključni (zadnji), ki predstavlja krajši pregled in mnenje nad celotnim razvojem tega projekta (kaj smo naredili, česa nismo uspeli narediti, kje so bile težave ter plani za v prihodnje)

### Uporabljena orodja za izdelavo spletne aplikacije
* React.js - za izdelavo spletne aplikacije na uporabniški strani ([dokumentacija](https://react.dev/learn)),
* Node.js - okolje v katerem se ustvarja in poganja React spletna aplikacija ([dokumentacija](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)),
* Tone.js (brez next) - knjižnica za ustvarjanje in predvajanje retro glasbe na spletnih straneh ([github](https://github.com/Tonejs/Tone.js)).

## Maketa
Maketa je sestavni del faze razvoja, saj omogoča vizualno reprezentacijo ciljnega produkta. Naša maketa prikazuje različne komponente, ki sestavljajo ciljno spletno aplikacijo.
Na maketi je vidno, da ima naša spletna aplikacija 3 strani (index oz. domačo, pomoč in urejanje melodije). Domača spletna stran je sestavljena iz komponent kot so: 
* shrani/uvozi podatke,
* izvozi v glasbeni zapis,
* povezavo na "pomoč" stran,
* Ustvari novo melodijo,
* prikaz podatkov melodije (če je ta ustvarjena), kot so: ime, barva, nastavitve in gumb, ki uporabniku odpre stran za urejanje.

Stran za pomoč vsebuje povezano na ta dokument oziroma dokumentacijo, medtem ko je stran za urejanje melodije sestavljena iz:
* konzole za upravljanje z nastavitvami (uporabnik lahko nastavlja lastnosti frekvenc, izbira katero dolžino note želi zapisati, spreminja globalne podatke vseh melodij - hitrost in metrum, glasnost, predvajanje in ustavljanje glasbe in vnaprej definirane nastavitve frekvenc),
* matrika v katero lahko uporabnik klikne in tako določi katera nota, kdaj in za kako dolgo se bo predvajala
* gumb za nazaj na domačo stran

![20241022_100320](https://github.com/user-attachments/assets/5cee9bf2-bd46-47cb-84e0-01d70bf99864)

## Definiranje struktur
Za potrebe implementacije te ideje je potrebno definirati katere strukture se potrebujejo in kaj se znotraj njih nahaja. Za uspešno implementacijo vseh podanih zahtev potrebujemo ustvariti vsaj 5 struktur. Te so:
* Track oz. Melodija - vsebuje naslov, barvo (za lažje razločevanje), tabelo tonov, referenco na nastavitve in referenco na Tone.js objekt ter glasnost,
* Nastavitve - vsebuje vrsto frekvence, glasnost, napad, razpad, vzdrževanje, izpust, tip filtra, porezane frekvence, q parameter, količino odmeva in zakasnitve ter ali je melodija nema ali ne,
* Ton - vsebuje ime, frekvenco in seznam not, ki so vezane na ta ton (vsebuje strukturo, ki shranjuje pozicijo in dolžino trajanja not)
* Objekt za delo z Tone-js knjižnico (definira sintetizator in kliče metode te knjižnice),
* Globalne nastavitve - hitrost, metrum in pozicijo predvajanja.

## Definiranje opravil
Za potrebe uspešne izvršitve tega projekta je potrebno izvesti naslednja opravila:
* Definiranje struktur,
* Ustvarjanje vmesnika med našimi strukturami in knjižnico Tone.js,
* Implementacija generiranja nove melodije s privzetimi nastavitvami in vsemi toni,
* Implementacija mehanizma za predvajanje od začetka, od specificiranega indeksa in ustavljanje predvajanja,
* Implementacija spreminjanja nastavitev frekvence tonov,
* Implementacija shranjevanja in uvažanja melodij/tonov,
* Implementacija izvažanja melodije v znane glasbene formate (.mp3, .wav),
* Implementacija hkratnega predvajanja več tonov in melodij,
* Implementacija index (home) spletne strani,
* Implementacija "pomoč" spletne strani,
* Implementacija komponente, ki prikazuje osnovne informacije o melodiji in se nahaja na index strani,
* Implementacija komponente za spreminjanje nastavitev frekvenc,
* Implementacija komponente za spreminjanje globalnih vrednosti (hitrost, metrum),
* Implementacija komponente za predvajanje glasbe (predvajaj, predvajaj od, stop),
* Implementacija komponente za izbiro dolžine tona,
* Implementacija komponente za TUBS notacijo (matrika),
* Implementacija samodejnega generiranja prazne matrike v primerih, ko uporabnik zapolni prostore prejšnje,
* Implementacija komponente za shranjevanje in uvažanje podatkov,
* Implementacija komponente za izvažanje glasbe,
* Združevanje logike z React komponentami.
