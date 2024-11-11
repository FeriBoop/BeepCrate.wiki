## Opravila oz. funkcionalnosti, ki so uspešno implementirana v celoti
Vse v celoti implementirane funkcionalnosti, ki smo jih uspeli implementirati tekom teh 5 tednov, so zapisane v [odseku navodila za uporabo](https://github.com/FeriBoop/BeepCrate/wiki/Navodila-za-uporabo-spletne-aplikacije#kaj-omogo%C4%8Da-spletna-aplikacija). Poleg njih se tam nahaja tudi priročnik za uporabo le teh.

## Opravila, ki smo jih začeli implementirati, vendar še ne delujejo v celoti
V teh 5 tednih smo poleg v celoti implementiranih funkcionalnosti, naredili tudi nekaj dodatnih, ki pa v tem trenutku še niso dokončane, ali pa so se po testiranju izkazale za ne oz. delno delujoče. Te so:
* Gumb za spreminjanje "BPM-a" (hitrosti) - **Razlog**: Po testiranju se je izkazalo, da postane predprocesiranje predvajanja z vsako njegovo spremembo počasnejše
* Gumb za spreminjanje "rythm" (metruma) - **Razlog**: Po testiranju se je izkazalo, da se ne spreminjajo pozicije odebeljenih črt znotraj matrike glede na njegovo število. Prav tako pa je postalo jasno po testiranju, da ni razloga, da ga imamo, saj uporabniku nič ne doprinese oz. ga samo dodatno ovira pri delu.

## Opravila, ki jih še nismo začeli implementirati (in jih tudi zaenkrat ne bomo uspeli), vendar pa bi jih morali podpreti v prihodnosti
* Objava spletne aplikacije na oddaljenem strežniku - **Razlog**: Celotna aplikacija trenutno deluje na lokalnem naslovu ("localhost:3000"). V prihodnosti bi jo morali naložiti na spletni strežnik, da bi lahko bila javno dostopna za vse uporabnike. Trenutno je problem v času in v varnosti, saj še nismo utegnili preizkusiti ter dodati varnostne mehanizme.

## Opravila, ki jih še nismo začeli implementirati (in jih tudi zaenkrat ne bomo uspeli), vendar pa bi jih radi v prihodnjih verzijah aplikacije podprli
* Gumb in mehanika za izvažanje melodije v znane glasbene datoteke, kot sta .mp3 in .wav - **Razlog**: Pomanjkanje časa. V zaključku razvoja smo se morali odločati, ali implementiramo shranjevanje/nalaganje ali pa izvažanje v format mehaniko. Po skupnem razmisleku smo se odločili za prvo, saj se nam je zdela pomembnejša kot druga.
* Podpora pisanja za več melodij skupaj - **Razlog**: Zaradi pomanjkanja časa smo se odločili, da zaenkrat opustimo idejo pisanja več melodij za eno skladbo. Rajši smo se osredotočili, da dokončamo pisanje ene melodije (v večini primerov bi to tako ali tako moralo biti zadosti, saj lahko tam predvaja več tonov naenkrat). Prav tako smo ugotovili, da Tone.js ne omogoča, da bi predvajali več kot 20-30 tonov hkrati (če se preseže ta številka, jih knjižnica avtomatsko odreže) ter, da bi bilo zaradi delovanja Tone.js težko hkrati predvajati več ločenih melodij
* Omogočanje uporabniku, da izbira med več melodijami na "index" strani - Razlog: Ker še nismo implementirali hkratnega predvajanja več melodij, ni bilo smiselno, da ustvarimo uporabniški vmesnik za to funkcionalnost.
* Podpora za shranjevanje in uvažanje več melodij skupaj - **Razlog**: Ker še nismo implementirali hkratnega predvajanja več melodij, ni bilo smiselno, da podpremo to funkcionalnost.
* Spreminjanje informacij o melodija (ime, barva, razpon tonov) - **Razlog**: Ker še nismo implementirali uporabniškega vmesnika za hkratno predvajanja več melodij, ni bilo smiselno, da znotraj njega podpremo to možnost uporabniku.
* Omogočanje predvajanje melodije v zanki (neskončno predvajanje melodije) - **Razlog**: Pomanjkanje časa, saj je sam funkcionalnost preveč kompleksna za našo dosedanjo implementacijo mehanizma za predvajanje.

## Opravila, ki jih nismo implementirali, ker so se izkazale za popolnoma nepotrebne
* Omogočanje spreminjanje šuma znotraj melodije - **Razlog**: Preveč moteča funkcionalnost za uporabnika in, ker se v praksi zelo redko uporablja.
* Omogočanje spreminjanja višin tonov - **Razlog**: Tone.js knjižnica ima že v naprej definirane vse možne tone, ki jih lahko predvaja. Sicer se vgrajene frekvence da spreminjati, vendar bi uporabnik s to podporo samo po nepotrebnem otežil delo. Prav tako, bi uporabnik to funkcionalnost zelo redko uporabil.