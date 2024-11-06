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
Ko prispete do te točke, ste uspešno namestili in zagnali naš projekt. Kot rezultat bi morali pred seboj videti delujočo spletno aplikacijo za generiranje glasbe (privzeto se Vam bo odprla na localhost:3000 naslovu). Naslednji korak, ki Vas čaka je podrobnejše prebiranje in razumevanje naše kode. Za hitrejše in lažje spoznavanje naše kode sledi kratek opis vseh datotek znotraj projekta. Če pa želite še podrobnejšo obrazložitev posameznih datotek, pa kliknite na sledeči [link](). 

**Vsa pomembna koda se nahaja znotraj mape src (source).**

### Mapa HelperFunctionsForLogic
Znotraj te mape se nahajajo datoteke za delo z Tone.js knjižnico ter datoteke za generiranje novih melodij. Te datoteke so:
1. ToneJsManager.mjs - Osrednja datoteka projekta, ki služi kot vmesnik med logiko naše aplikacije in logike Tone.js knjižnice. Znotraj nje se nahaja Tone.js objekt tipa polySynth (za predvajanje večih tonov hkrati), klic na funkcijo predvajaj ter funkcijo končaj (del Tone.js knjižnice) in spreminjanje vrednosti znotraj Tone.js objekta
2. TrackGeneratorFunctions.mjs - Datoteka, ki vsebuje funckije za generiranje nove prazne melodije. Samodejno inicializira novo melodijo in ji v tabelo tones doda že vnaprej definirane tone pravilnih frekvenc. Število tonov je odvisno od podanega parametra numberOfOctaves (število oktav - vsaka oktava vsebuje 12 tonov)