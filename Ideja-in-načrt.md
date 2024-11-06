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

### Uporabljena orodja za izdelavo spletne aplikacije
* React.js - za izdelavo spletne aplikacije na uporabniški strani ([dokumentacija](https://react.dev/learn))
* Node.js - okolje v katerem se ustvarja in poganja react spletna aplikacija ([dokumentacija](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs))
* Tone.js (brez next) - knjižnica za ustvarjanje in predvajanje retro glasbe na spletnih straneh ([github](https://github.com/Tonejs/Tone.js))
