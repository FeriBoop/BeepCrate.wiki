# Testiranje

## Urejanje in predvajanje skladbe
### Postopek
Sistematično postavljanje tonov posameznih dolžin na matriko, predvajanje, sistematično brisanje tonov, predvajanje, naključno postavljanje in brisanje tonov, predvajanje. Iskanje napak v delovanju in neskladnosti z načrtom izdelka.
## Rezultati:
- Napačen prikaz not: Vsaka nota je zasedla le eno mesto na matriki, kar ni dalo predstave o njeni dolžini in ni preprečilo, da bi se prekrivala z drugo noto.
  - Popravek: izboljšava izrisa, tako da nota pobarva vse kvadratke na svoji dolžini.
- Napačno brisanje not: pri brisu note se je izbrisalo največ za dolžino note kvadratkov od tistega, ki je bil kliknjen. Izbris vseh kvadratkov note ni bil zagotovljen in če je brisani noti brez premora sledila še ena iste dolžine, je bil izbrisan tudi del te.
  - Popravek: Izboljšava delovanja matrike, tako da izbris note v celoti izbriše izbrano noto in ničesar več.
- Napačen vrstni red tonov: Toni so bili razvrščeni v nasprotnem vrstnem redu od njihove višine.
  - Popravek: obrnjen vrstni red pri generaciji tonov.
- Predvajanje od indeksa je izpustilo tone: Če se je ton začel pred indeksom predvajanja, je bil v celoti izpuščen, tudi če je njegovo predvajanje segalo čez točko predvajanja.
    - Popravek: omogočeno predvajanje dela tona.
- Konec predvajanja glasbe ni bil zaznan: Stanja v zvezi s predvajanjem glasbe (ikona na gumbu itd.) se niso posodobila po koncu predvajanja glasbe, ker le-ta ni bil javljen.
  - Popravek: implementirano javljanje konca predvajanja.
## Urejanje nastavitev
### Postopek
Sistematično spreminjanje nastavitev in predvajanje vzorčne skladbe. Iskanje napak v delovanju in neskladnosti z načrtom izdelka.
### Rezultati
- Sesutje aplikacije ob uporabi filtra: Ob začetku drugega predvajanja po nastavitvi filtra na katerokoli vrednost razen ‘none’ je aplikacija javila kritično napako.
  - Popravek: odstranitev odklopa filtra.
- Sesutje aplikacije po izklopu filtra: Zaradi napake v logiki nastavitev je bil v zaledju filter po izklopu nastavljen na neveljavno vrednost.
  - Popravek: odprava napake.
- Nastavitev BPM’ je povzročila zakasnitve predvajanja: Vsakič ko je bil skladba predvajana z drugačno vrednostjo ‘BPM’, je bilo predvajanje vedno bolj zakasnjeno.
  - Popravek: problema nam ni uspelo rešiti, zato je nastavitev ‘BPM’ trenutno onemogočena.
## Prilagodljivost aplikacije na okno
### Postopek
Spreminjanje širine in višine okna; spremljanje sprememb v postavitvi in razporeditvi komponent ter iskanje neskladnosti z načrtom izdelka. 
### Rezultati
- Uporabniški vmesnik za nastavitve je zavzel preveč prostora: Na manjših zaslonih so nastavitve zavzele toliko prostora na vrhu zaslona, da je bilo komaj kaj matrike vidne.
  - Popravek: Nastavitve so bile premaknjene na levo stran poleg matrike.
- Razpad poravnanosti stolpcev matrike pri oženju okna.
    - Popravek: / (ni kritično)
- Preliv gumbov za izbiro not/tipa vala v novo vrsto na ožjih oknih.
    - Popravek: / (ni kritično, vsi gumbi ostanejo dostopni)
