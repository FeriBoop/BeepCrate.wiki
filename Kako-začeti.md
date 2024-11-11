# Koraki za namestitev in nadaljevanje razvoja

## Kako pridobiti kodo projekta?
Kloniraj odlagališče:
```
git clone https://github.com/FeriBoop/BeepCrate.git
```
## Kako začeti?
Namesti npm pakete:
```
npm install
```
**!Opozorilo**: Morda se bo potrebno prestaviti v mapo beep_crate po kloniranju repozitorija. To je možno narediti z ukazom
```
cd .\beep_crate\
```
## Kako zagnati aplikacijo (privzeto v localhostu)
Normalen zagon:
```
node run start
```
Razvijalski zagon:
```
node run start_dev
```
### Alternativa
Normalen zagon:
```
npm start
```
Razvijalski zagon:
```
npm start dev
```

## Kako nadaljevati?
Ko prispete do te točke, ste uspešno namestili in zagnali naš projekt. Kot rezultat bi morali pred seboj videti delujočo spletno aplikacijo za generiranje glasbe (privzeto se vaš bo odprla na localhost:3000 naslovu). Naslednji korak, ki vaš čaka je podrobnejše prebiranje in razumevanje naše kode. Za hitrejše in lažje spoznavanje naše kode sledi kratek opis vseh datotek znotraj projekta. Če pa želite še podrobnejšo obrazložitev posameznih datotek, pa kliknite na sledeči [link](). 

**Vsa pomembna koda se nahaja znotraj mape src (source).**

### Mapa HelperFunctionsForLogic
Znotraj te mape se nahajajo datoteke za delo z Tone.js knjižnico ter datoteke za generiranje novih melodij. Te datoteke so:
1. ToneJsManager.mjs - Osrednja datoteka projekta, ki služi kot vmesnik med logiko naše aplikacije in logike Tone.js knjižnice. Znotraj nje se nahaja Tone.js objekt tipa polySynth (za predvajanje večih tonov hkrati), klic na funkcijo predvajaj ter funkcijo končaj (del Tone.js knjižnice) in spreminjanje vrednosti znotraj Tone.js objekta
2. TrackGeneratorFunctions.mjs - Datoteka, ki vsebuje funkcije za generiranje nove prazne melodije. Samodejno inicializira novo melodijo in ji v tabelo tones doda že vnaprej definirane tone pravilnih frekvenc. Število tonov je odvisno od podanega parametra numberOfOctaves (število oktav - vsaka oktava vsebuje 12 tonov)

### Mapa structures
Znotraj te mape se nahajajo definicije struktur naše aplikacije ter funkcije za izvažanje in uvažanje podatkov melodij, ki jih zgenerira naša aplikacija. Te datoteke so:
1. Enums.mjs - Datoteka, ki vsebuje lastno definirane lastnosti. Znotraj nje se nahajajo tipi za tip frekvence, tip filtra in šuma
2. GlobalVariables.mjs - Datoteka, ki vsebuje globalne nastavitve (podatki) potrebni za pravilno sinhroniziranje znotraj aplikacije. Ti podatki so hitrost predvajanja ter metrum glasbe in številko točke, od koder se izvaja "predvajaj od"
3. Tone.mjs - Knjižnica, ki definira Tone razred. Znotraj razreda se nahajajo lastnosti, kot so: ime, višina frekvence in map tabela (znotraj njega so ključi številke indeksa predvajanja tona, vrednosti pa njegova dolžina). Prav tako vsebuje metode za spreminjanje njegove map tabele in za delo z JSON formatom
4. Track.mjs - Osrednja datoteka te mape. Definira vse potrebne podatke in klice za uspešno predvajanje melodije na spletni strani, kot so ime in barva melodije (barva samo zaradi preglednejšega uporabniškega vmesnika), glasnost, število oktav (tonov), tabelo tonov in referenco na razred TrackSettings in ToneJsManager. Prav tako vsebuje metode za spreminjanje zgoraj navedenih podatkov, za delo z JSON formatom in klice na funkcije za predvajanje, ustavljanje ter spreminjanje nastavitev melodije
5. TrackSettings.mjs - Datoteka, ki definira različne nastavitvene podatke za posamezne sintetizatorje glasbe, ki jih omogoča Tone.js knjižnica. Omogoča spreminjanje tipa valovanja, deoglaševanja tona, glasnosti, napada, razpada, vzdrževanja in opuščanja tona, ter spreminjanje filtrov, odmeva, zamika ter nemosti zvoka.
6. ImportAndExport.mjs - Datoteka, ki vsebuje funkciji za izvoz podatkov (objektov) v .json datoteko in uvažanje podatkov melodije iz .json datoteke

### [Dokumentacija kode](code-documentation.md)

### Datoteka App.js
Gre za vstopno datoteko naše aplikacije. Je korenska komponenta, ki vključuje vse ostale React komponente.