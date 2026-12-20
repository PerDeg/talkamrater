# Talkamrater

Ett mattespel för att öva talkamrater (6 + 2 = 8, 4 + 4 = 8 …) för talen 1–20. Gjort för Edwin, 8 år, och hans klasskompisar.

Spelet fungerar på två sätt:

- **Bara spelet** (`public/` som statiska filer): allt sparas i webbläsaren.
- **Med servern**: eleverna går med i sin klass, framstegen sparas i en databas och syns på alla enheter, och klassen får en gemensam sida.

## Innehåll

| Del | Var |
|---|---|
| Spelet | `public/index.html`, `public/game.js`, `public/style.css` |
| Lärarsidan | `public/admin.html` (+ `admin.js`, `admin.css`) |
| Server och API | `server/src/` (Node + Express) |
| Databaskopplingen | `server/src/db.js` |
| Tester | `server/test/` |
| Driftfiler | `Dockerfile`, `deploy/` |

## Spelet

Startsidan har en meny längst ner med fyra flikar. Överst hälsar alltid **talkamraterna** (de två figurerna som hjälper en genom spelet tillsammans med Plutt). I sidhuvudet syns jordgubbarna i Plutts korg (tryck för att gå till Plutt) och ⚙️ **Inställningar**. Har man ett konto är knappen i stället ens egen figur med ett litet kugghjul, som en profilbild. Där finns ljud, röst, vem som hejar, testa ljudet, namn eller konto och nollställ.


| Flik | Innehåll |
|---|---|
| 🏠 **Hem** | Titeln, nyheter, listan **Idag** (lärarens fokus alltid överst, nästa steg på vägen, Plutts önskan, kompisutmaning och obesvarade inbjudningar, Kom ihåg-prov, kluriga, klassens uppdrag, klasskampen, dubbletter, och ett tips om dagen om något man inte provat, t.ex. att utmana en kompis eller tallinjen), Plutts önskan som ett eget kort (Plutt med en pratbubbla och godsaken), dagens utmaning och Plutt i litet format. |
| ✏️ **Träna** | Plus, minus, dubblor och gånger: vägen till expert (kortet visar tydligt vilket räknesätt den gäller), kluriga, fri träning med alla tal och hur många stjärnor av max man har, fler utmaningar och spela två. |
| Plutt (mini-Plutt som ikon) | Husdjuret och dess önskan, korgen med jordgubbar, garderoben med alla plagg (pris, låst eller ägt) och klistermärken per nivå. |
| 👥 **Klassen** | Hela klassidan: veckans uppdrag med ditt bidrag, kompisutmaning, klasskamp, händer i klassen (heja), alla i klassen, Klassplutten och stjärnburken. Kunskapsväggen och Byt figur fälls ut. Utan klass: gå med i en klass. |

**Tre världar**, var och en med fri träning, en egen väg till expert, egna medaljer och ett eget diplom:

| Värld | Vad | Väg till expert |
|---|---|---|
| **Plus** (talkamrater) | `6 + ? = 8` | Kompisbyn, Tiokamratskogen, Bubbelsjön, Tjugotoppen → Expertprovet 🎓 |
| **Minus** | `8 − 6 = ?`, `8 − ? = 2` | Svampbyn, Igelkottsskogen, Grottsjön, Isberget → Minusprovet 🧙 |
| **Dubblor** | `6 + 6 = ?`, `? + ? = 12`, hälften av 12 | Dubbeldalen, Spegelslottet → Dubbelprovet 👯 |
| **Gånger** (tabellerna 1–10) | `4 · 7 = ?`, `7 · 4 = ?`, `? · 7 = 28`, hoppa `7, 14, ?, 28` | Hoppängen, Klöverskogen, Spindelberget → Tabellprovet 🧮 |

- **Fri träning** går igenom **alla** kamrater på nivån, t.ex. talet 8 ger 0 + 8 … 8 + 0. Pärlorna hjälper till.
  - Minus visar borttagna pärlor med kryss, och fel svar förklaras med plus ("Kolla med plus: 5 + 2 = 7, inte 8").
  - Gånger visar pärlorna som grupper, en rad per grupp i varannan färg. `7 · 4` blir sju grupper med fyra, alltså samma pärlor åt andra hållet som `4 · 7`. Behövs mer hjälp står det efter varje grupp hur många det blir hittills (7, 14, 21 …). Varje tabell har ett eget **knep** som förklarar fel svar med talen i uppgiften, t.ex. 9:an som "10:an minus en" och 4:an som "dubbla två gånger". Felsvaren är grannarna i tabellen, en grupp för mycket eller för lite.
  - **Tabellrutan** 🧮 (överst på gångervägen): hela tabellen 10 · 10. När Kunna är klart i en tabell tänds både dess rad och dess kolumn, för 3 · 7 är samma som 7 · 3. På varje tabells sida står **vändknepet**, t.ex. "Du kan redan 6 av 10 i 7:ans tabell … Nya för dig: 7 · 7, 8 · 7, 9 · 7, 10 · 7".
  - *Bubbelpoppen* (plus) har alla par, och stora tal kommer i flera vågor.
- **Pärlorna anpassar sig**: den som svarar rätt många gånger i rad får svagare pärlor och sedan inga alls. Det gäller för hela spelet, inte bara ett tal, så hjälpen nollställs inte när man byter uppgift. Vid fel kommer pärlorna tillbaka.
- **Vägen till expert**:
  - Varje tal har tre moment: **Lära** (hitta kamraten med pärlor, minst ★★), **Öva** (bubbelpoppen i plus, minus åt båda hållen, halvor i dubblor, hoppa i tabellen och "hur många grupper?" i gånger) och **Kunna** (ett kort talprov utan pärlor). Kan eleven redan talet hoppas Lära över.
  - Efter vartannat tal kommer en **repetition** med blandade frågor från talen man lärt sig.
  - Varje område avslutas med ett **prov** utan pärlor, med ett svar per fråga och en medalj för den som klarar det. Provet öppnas först när allt i området är klart.
  - En vecka efter ett prov dyker ett frivilligt **Kom ihåg-prov** upp. Klarar man det börjar medaljen glänsa ✨. Det stoppar aldrig vägen.
  - Längs vägen finns **utmaningar på tid** (60 s).
  - **På tid!** låses upp för varje tal när Lära och Öva har ★★★, talprovet är klart och inga kluriga uppgifter finns kvar för talet: så många rätt som möjligt på 45 sekunder, med eget rekord.
  - Sist kommer slutprovet med **diplom**. Det öppnas först när allt är klart **och** man har ★★★ på alla Lära- och Öva-moment.
- **Dagens utmaning**: 8 frågor med ett tema per veckodag (Tiokamratmåndag, Minustisdag, Dubbelonsdag …).
  - Frågorna är samma för alla i klassen samma dag.
  - Den ger en svit 🔥 och ett extra klistermärke.
- **Husdjuret**: ett ägg som kläcks och sakta växer i tio steg: ägg 🥚, bebis 🐣 (20 🍓), knatte 🧸 (80), liten 🐾 (180), skolplutt 🎒 (350), stor 💜 (600), superplutt 🦸 (1000), jätte ✨ (1600), kung 👑 (2500) och legend 🌟 (4000).
  - Varje runda ger **jordgubbar till korgen** 🍓: en per stjärna, en per fem rätt svar och en extra för ★★★. Eleven väljer själv om de blir mat (**Mata**, en i taget) eller saker i garderoben. Ägget kläcks av stjärnorna. Det tar många hundra rundor att nå kung.
  - Varje steg har egen personlighet: bebisen gråter lite när den är hungrig, skolplutten har glasögon, superplutten mantel, kungen krona och solglasögon och säger "Jag, Kung Plutt, befaller: mer matte!", legenden glänser.
  - **Garderoben** 👕: köp keps (20 🍓), rosett, glasögon, hattar, supermantel (250 🍓), guldkrona och regnbågsmantel (600 🍓), men också roliga saker som inte är kläder: ballong, glasstrut, kycklingkompis, trollstav, skateboard, gitarr, eget moln, guldkedja (300 🍓) och raketryggsäck (500 🍓). Finare saker kräver också ett större husdjur.
  - Husdjuret har **önskningar**, till exempel *"Lös det här så får jag en glass! Poppa alla bubbelpar som blir 9."* Varje uppfylld önskan ger en godsak och extra tillväxt. Det blir högst en önskan om dagen, och inte alla dagar.
  - Har eleven inte spelat på några dagar blir husdjuret hungrigt, men det blir aldrig ledset på riktigt.
- **Spela två**: två spelare på samma skärm, i två lägen.
  - **Duell**: den som först svarar rätt får poängen, och den som svarar fel låses en kort stund. Först till 5/7/10.
  - **Tillsammans** (lagkamp): spelarna turas om och hjälps åt mot klockan, t.ex. 12 rätt på 90 sekunder. Den som väntar ser frågan och hejar. Ett fel visar rätt svar och turen går vidare.
  - Spelare 2 kan vändas upp och ner för att sitta mittemot.
  - Man väljer talkamrater, tiokamrater, minus eller dubblor.
- **Fler utmaningar** (nästa steg efter plus, minus och dubblor), var och en med nivåer som låses upp med minst ★★:
  - 📏 **Tallinjen:** Plutt-pilen pekar på ett streck. Vilket tal är det? Eller tryck på strecket där talet bor, t.ex. 46 mellan 40 och 60. Sex nivåer från 0–10 till tallinjer där bara några tal står ut.
  - **Plutts hopp:** hur stora är hoppen mellan strecken? De två första nivåerna har ett tal i mitten som hjälp. Egna nivåer: blandade hopp om 1, 2 och 5, hopp om 3 och 4, stora hopp om 20, 25 och 50, och linjer där Plutt börjar mitt i. Rätt svar och Plutt studsar hela vägen till flaggan. Fel svar och han räknar fel, märker att det inte stämmer med talet som står där och ramlar ner.
  - 🔤 **Hemliga ordet:** räkna ut talet, leta upp det i kodnyckeln och tryck på bokstaven. Bokstäverna blir ett ord, t.ex. KATT 🐱. Nivåer från plus upp till 10 till tiotal utan minnessiffra.
  - 📖 **Räknesagor**: korta berättelser med bilder som läses upp, t.ex. *"Alva har 7 kulor men vill ha 10. Hur många till behöver hon?"*. Nivåer: får fler, hur många till, ger bort, blandat till 20, dubbelt och hälften.
  - 🔍 **Saknas-talet**: *3 + ? = 10*, *? − 4 = 8* och *4 + ? = 3 + 5*. Nivåer: plus till 10 och 20, minus, blandat och lika på båda sidor.
  - 🪙 **Pengar**: mynt och tjugolapp. Räkna mynten, hur mycket fattas till 10 och 20, och handla: hur mycket får du tillbaka?
- **Spela med Plutt** (i Träna): tre spel som låses upp av nivåerna på resan. Frågorna kommer från tal eleven redan kan (★★ eller mer). Låsta spel visar vilken nivå som behövs och hur många stjärnor som är kvar. I testläget är alla upplåsta.
  - Man väljer räknesätt på kortet: plus, minus, dubblor, gånger eller blandat. Frågorna kommer från talen man har klarat med minst ★★ i det räknesättet, och har man inga än blir det lätta tal (t.ex. 2:an, 5:an och 10:an i gånger).
  - Spelvärlden ritas i canvas (skarp på mobil) med partiklar, skakningar och kort slow motion vid träffar. Plutt ligger ovanpå som en egen fjädrande figur, så kläderna syns.
  - ☁️ **Plutt flyger** (nivå 3): en slangbella med gummiband. Håll in mellanslag eller fingret, styrkan går upp och ner, och en prickad bana visar var Plutt landar. Banan räknas med samma fysik som flygningen (tyngdkraft och vind, och den vet var molnen kommer att vara), så den stämmer exakt. Från fråga 4 gungar molnen, från fråga 6 kan det blåsa. Bonusstjärnor i luften kan plockas. Fel moln blir grått och regnar.
  - 🧺 **Fånga talet** (nivå 4): talen hänger i fallskärmar en stund och singlar sedan ner som pendlar. Flytta Plutt med piltangenterna eller fingret och fånga rätt tal i korgen. Plutt kan hoppa (mellanslag, pil upp eller tryck ovanför honom) efter gyllene stjärnor. Fel tal studsar av huvudet och han blir yr. Senare i rundan faller talen fortare och ett extra fel tal kommer.
  - 🎯 **Kasta prick** (nivå 5): ett tivolistånd med en pyramid av sex burkar och en skylt för varje tal. Dra bollen bakåt i slangbellan, sikta (banan visas) och släpp. Bollen blir mindre ju längre bort den kommer. Rätt pyramid rasar och burkarna studsar på hyllan och disken, fel pyramid gungar. Från fråga 4 åker burkarna på ett rullband in bakom draperierna. Ballonger som svävar upp ger bonus. Med tangentbord: pilarna siktar och mellanslag ger kraft.
  - Bonusstjärnor (och ballonger) ger en extra jordgubbe för varannan stjärna när rundan är slut.
  - Plutt är animerad i alla spelen: han blinkar, tittar åt rätt håll, trycks ihop och sträcks ut som en fjäder, har en skugga och blir glad eller ledsen.
- **Kluriga kamrater**: spelet minns svåra uppgifter i alla världar och låter eleven öva extra på dem.
- **Belöningar**:
  - Svenska hejarop, konfetti, ljud och röst.
  - Bonus vid flera rätt i rad.
  - Stjärnor, titlar i nio nivåer (badgen på Hem har nivåns nummer i stjärnan och visar "Nivå 4 av 9", titeln, en mätare och "211 ★ · 89 kvar", och ett tryck visar hela resan som en slingrande stig med ett eget märke för varje nivå), 60 klistermärken och 13 medaljer. Tryck på en medalj i boken så står det vad som krävs, med en knapp dit.
- **Glänsande klistermärken** ✨: ungefär vart trettionde klistermärke kommer i en glänsande variant som samlas för sig och är värd tre gånger så många jordgubbar.
- **Dela med klassen** 🎁: en dubblett kan delas. Den går anonymt till någon i klassen som saknar just det klistermärket (helst någon med få), aldrig till en utvald kompis. Högst fem om dagen.
- **Klistermärken** ges inte varje runda: 15 % chans med en stjärna, 30 % med två och 50 % med tre. Medaljer, utmaningar och dagens utmaning ger alltid ett. De har fyra nivåer: vanliga (72 %), ovanliga (21 %), sällsynta (6 %) och legendariska (1 %, t.ex. 👑 Krona och 💎 Diamant). Boken är uppdelad per nivå, och ett tryck på ett klistermärke visar stora knappar för att byta eller dela. **Dubbletter byts mot jordgubbar** 🍓 till **Plutts korg**: 1 för en vanlig, 2 ovanlig, 5 sällsynt och 12 legendarisk. Korgens jordgubbar används till **kläder i garderoben** eller som **mat** så att Plutt växer. Det sista exemplaret av ett klistermärke går aldrig att byta bort. Byten sparas i framstegen (`swapped`) och räknas bara uppåt, så att de inte kommer tillbaka när framstegen slås ihop mellan enheter.

- **Första gången** väljer man mellan att gå med i sin klass, skapa ett eget konto eller bara skriva sitt namn och spela på enheten. Inget namn är förvalt.

### Nyheter

När något nytt kommer till spelet visas en ruta högst upp på startsidan, t.ex. *"Nytt! Nu kan du träna på tallinjen"*, och när klassen får ett nytt veckouppdrag. Rutan försvinner när eleven har sett den, och det sparas med elevens framsteg. Nya nyheter läggs i listan `NEWS` i `public/game.js`.

### Klappa Plutt

Husdjuret går att klappa både på Hem och i Plutt-fliken, och säger då något som passar dess nivå. Petar man mer än fem gånger på sex sekunder blir det trött på det: *"Aj aj!"*, *"Nu räcker det faktiskt!"*, *"Jag säger till fröken!"* … och till slut *"Okej, nu tar jag en tupplur. Zzz …"*. Då sover det i 15 sekunder innan det vill prata igen.

### Ändringslogg

Under ⚙️ Inställningar står versionsnumret och **Vad är nytt?**, med alla versioner och vad som ändrats. Listan finns i `CHANGELOG` i `public/game.js`. Lägg till en ny version överst när något ändras i spelet.

### Testläge för vuxna

På `/test/` (länk under ⚙️ Inställningar) finns ett **testläge** med en randig gul rad överst. Det kör samma spel och samma serverkod, men mot en **egen databas i minnet**, så riktiga elever och klasser påverkas aldrig. Varje testare får en påhittad klass med Alva och Sam, en grannklass och en klasskamp. Knappen **Testa…** skapar en viss situation:

- **Kompisutmaning:** Alva bjuder in dig, du väntar på svar från Sam, en pågående utmaning, en som nästan är klar (spela en runda så firar ni) och Alva spelar en runda.
- **Läraren:** fokus på talkamraterna till 7, på minus från 10, tre fokus på en gång, eller inget fokus.
- **Spelen:** alla spel med Plutt är upplåsta i testläget, och knappen tar dig direkt till dem.
- **Klassen:** klassens berg strax under 75 %, en hemlig present till Plutt och kompisar som hejar.

Testläget sparar sina uppgifter i egna nycklar i webbläsaren och allt försvinner när servern startar om. Databasen är helst en SQLite i minnet. Finns inte SQLite i avbildningen används den vanliga databasen men med egna tabeller (`tk_demo_…`), som töms vid varje start. Kan testläget inte starta körs spelet ändå, utan det. Stäng av det med `DEMO=off` i env-filen.

### Rösten

Spelet läser upp hejarop och frågor på svenska.

- **Serverns röst (standard):** servern har talsyntesen [Piper](https://github.com/rhasspy/piper) med en svensk röst. Spelet hämtar färdiga ljudfiler (`GET /api/tts?t=…`) och spelar dem som vanligt ljud. Det fungerar på iPhone, i hemskärmsappen och även när telefonen står på ljudlöst. Varje mening räknas bara fram en gång, sedan sparas den på servern och i telefonen.
- **Telefonens röst (reserv):** saknas Piper, eller går servern inte att nå, används webbläsarens egen talsyntes. Den är opålitlig på mobiler.
- **Testa ljudet** längst ner på startsidan spelar en ton och säger en mening, och visar vad som fungerar. Bra att trycka på om det är tyst.
- **Röstfigurer:** under *Vem ska heja på dig?* på startsidan väljer eleven 💜 **Plutt** (standard, en ljus och glad röst), 👩 **Lisa**, 👨 **Nils** eller 🤖 **Robot**. Servern har två riktiga röster, `lisa` och `nst`. Plutt är Lisa uppspelad lite fortare och ljusare, och Robot får sin metalliska ton i telefonen.
- Piper och rösterna (ca 60 MB styck) laddas ner när Docker-avbildningen byggs. Bygg utan med `--build-arg PIPER=0`, välj röster med `--build-arg PIPER_VOICES="lisa"`, byt standardröst med `TTS_VOICE=nst` eller stäng av med `TTS=off` i env-filen.

## Eget konto utan klass

Den som spelar hemma kan skapa ett **eget konto**: namn, figur och en hemlig bildkod. Eleven får en **egen kod**, t.ex. `BUBBLA-3155`, som visas på startsidan. Med koden och bildkoden kommer eleven åt sina stjärnor, sitt husdjur och sin väg på alla enheter.

- Inloggningen sker på samma ställe som för klassen: skriv koden, tryck bildkoden.
- Ett eget konto kan senare **gå med i en klass** med klasskoden. Allt följer med, och den egna koden slutar gälla.
- Läraren ser egna konton i en egen lista på lärarsidan och kan ge en ny bildkod eller radera.

## Skolor och klasskamp

- **Lärare:** huvudadmin skapar lärare under **Lärare** på lärarsidan: namn, skola (valfritt) och vilka klasser läraren har. Varje lärare får en **egen nyckel** som visas en gång, och loggar in med den på `/admin.html`. En lärare kan göra det mesta som admin i sina klasser (följa eleverna, fokus, mål, nya klasser, klasskamp på sin skola). En ny klass som läraren skapar blir lärarens. Läraren ser inte andra klasser och kan inte radera klasser eller hantera skolor och andra lärare. Huvudadmin kan ändra lärarens klasser, ge en ny nyckel (den gamla slutar gälla) och ta bort läraren.
- **Skolor:** huvudadmin (den med `ADMIN_KEY`) skapar skolor på lärarsidan. Varje skola får en **lärarnyckel** som visas en gång. Med den loggar skolans lärare in på `/admin.html` och ser bara sin skolas klasser. En ny nyckel kan skapas när som helst, och då slutar den gamla gälla.
- **Klasskamp:** skolans lärare startar en kamp, t.ex. *Skolans bubbelberg*, väljer vilka klasser som är med och kan pausa, avsluta eller ta bort den. Kampen kan byggas av bubbelpar, rätta svar, rundor eller stjärnor.
  - Varje klass bygger sitt **eget berg mot ett eget mål** efter hur många elever klassen har, så att små och stora klasser har samma chans.
  - Bergen visas i bokstavsordning, aldrig som en placering. Hejaropen handlar om de andra klasserna: *"2B har byggt 70 % av sitt bubbelberg. Nu kör vi!"*
  - När en klass når 25, 50, 75 och 100 % syns det i alla klassers flöde, och klassen firar.
  - Hela skolans berg tillsammans visas också.

## Klassen: inloggning utan lösenord

1. Läraren eller föräldern skapar en klass på `/admin.html` och får en **klasskod**, t.ex. `SOL-4821`.
2. Eleven trycker **Gå med i klassen**, skriver koden, väljer sitt namn (eller *Jag är ny*) och en **hemlig bildkod** med tre bilder av tolv.
3. Enheten kommer ihåg eleven. Om eleven glömmer bildkoden trycker läraren *Ny bildkod*, så väljer eleven en ny nästa gång.

Det här skyddar mot fusk:

- Klassnamnen syns bara för den som har klasskoden.
- Efter fem fel på bildkoden låses eleven i fem minuter.
- Anrop begränsas per IP-adress.
- Bildkoder och inloggningar sparas bara som hash.

Klassidan visar:

- **Veckans uppdrag**: ett gemensamt mål som byts varje måndag, t.ex. "Poppa 130 bubbelpar tillsammans". Målet anpassas efter klassens storlek.
- **Händer i klassen**: ett flöde med medaljer, nya experter, titlar, sviter, husdjur som växer och rekord. Kompisarna kan **heja** 👏, och den som får hejarop ser det nästa gång spelet öppnas. Bara fasta händelsetyper finns, inga fritexter.
- **Kompisutmaning**: bjud in en kompis på skolan (eller i klassen om den inte hör till en skola) till ett mål, t.ex. *Svara rätt på 40 frågor tillsammans* på tre dagar. En utmaning åt gången. En obesvarad inbjudan kan tas tillbaka och gäller i två dagar. Klarar de målet får båda en **kompisbricka** 🤝 (syns i klistermärkesboken), extra mat till husdjuret och en rad i klassflödet.
- **Alla med**: hur många i klassen som spelat den här veckan ("17 av 24"). När alla har varit med får alla ett extra klistermärke.
- **Klassplutten**: klassens gemensamma husdjur. Den växer av allas rundor och är gladast när många har spelat de senaste dagarna.
- **Kunskapsväggen**: för varje tal, hur många i klassen som kan det. Inga namn, bara en bild av vad klassen kan och var man kan hjälpa varandra.
- **Hemliga presenter**: den som klarar dagens utmaning skickar en godsak till en slumpad klasskompis husdjur. Mottagaren får aldrig veta vem den kom från.
- **Klassens stjärnburk**, ett gemensamt mål som alla fyller tillsammans, och varje elevs stjärnor, klistermärken och medaljer. Listan är sorterad på namn, inte som en topplista.

Lärarsidan visar **en klass i taget** (menyn överst). Överst finns en översikt (hur många som spelat i veckan, stjärnburken, veckans uppdrag, klassens husdjur) och rutan **Håll koll på** med elever som inte spelat på en vecka, inte tränat på sitt fokus eller har flera saker att träna på. Sedan kommer ett **kort per elev** med aktivitet (🟢 idag, 🟡 i veckan, ⚪ längre sedan), rundor och rätt i veckan, fokus, kan bra och träna på. Under **Mer** finns detaljerna, elevens eget fokus, ny bildkod och ta bort. Dela med eleverna, klassens webbsida (widgetkoden) och inställningarna öppnas i egna rutor. Läraren kan sätta **fokus**: ett eller flera tal (högst sex) för hela klassen eller en elev. Fokus står alltid överst i elevens lista Idag, en rad per tal, och kommer oftare i blandade rundor. På elevkortet ser läraren för varje tal om eleven tränat på det sedan fokuset sattes (✅ 3 rundor, 27 rätt, eller ⏳ inte än), och för klassen hur många som tränat. Kunskapsväggen fälls ut längst ner.

**Personuppgifter:** bara förnamn (eller smeknamn), figur och spelresultat sparas. Inga e-postadresser och inga lösenord.

## Klassens status på en annan webbsida

Klassens status kan visas på t.ex. klassens schema: veckans uppdrag, elevens stjärnor och bidrag, husdjurets önskan och en länk till spelet. Det finns två sätt:

- **Eget utseende:** hämta JSON från `GET /api/public/classes/<kod>?name=<namn>`. Alla texter kommer färdiga.
- **Färdig widget:** en iframe mot `widget.html?klass=<kod>&namn=<namn>`. Plutt säger en mening i en liten pratbubbla och syns bara när eleven finns. Med `stil=kort` blir det ett kompakt kort. Färger och tema styrs med parametrar.

Båda kräver två saker: att läraren slagit på *Visa klassens status på en annan webbsida* för klassen, och att sajten står i `ALLOWED_ORIGINS`.

**Fullständig beskrivning med fält, exempel och parametrar finns i [docs/API.md](docs/API.md).**

## Installera som app (PWA)

Spelet kan installeras på hemskärmen och startar då som en egen app, även utan internet.

- **iPhone/iPad:** öppna spelet i Safari, tryck *Dela* → *Lägg till på hemskärmen*.
- **Android och dator (Chrome/Edge):** spelet visar en knapp *Installera*. Den finns också i webbläsarens meny.

På iPhone har den installerade appen egen lagring. Den som spelar med klassen loggar därför in en gång till med klasskoden och bildkoden.

## Driftsätta på Unraid med nginx

Spelet körs i stacken **mina-appar**, där alla egna appar samlas, skilda från containrar som installerats via Community Apps. I stacken finns också en **gemensam Postgres** för alla egna appar, med en egen databas och en egen användare per app. Mallen finns i `deploy/mina-appar/`.

Så här ser det ut på Unraid:

```
/mnt/user/appdata/mina-appar/
  docker-compose.yml        ← databasen + alla egna appar
  uppdatera.sh              ← backup, hämta kod, bygg om, starta om
  ny-databas.sh             ← skapar databas + användare för en app
  backup.sh                 ← tar en backup direkt av alla databaser
  aterstall.sh              ← återställer en app från en backup
  backup-tjanst.sh          ← backup-containerns skript (varje natt)
  docker-compose.backup.yml ← backup-containern (läggs till via .env)
  env/backup.env            ← när backupen körs och hur länge den sparas
  env/db.env                ← databasens adminlösenord
  env/talkamrater.env       ← appens inställningar
  src/talkamrater/          ← git clone av det här repot
  data/postgres/            ← databasfilerna
  backup/                   ← backuper, en mapp per tillfälle (sparas i 14 dagar)
```

### Första installationen

```bash
mkdir -p /mnt/user/appdata/mina-appar/src
cd /mnt/user/appdata/mina-appar
git clone https://github.com/PerDeg/talkamrater.git src/talkamrater
cp -r src/talkamrater/deploy/mina-appar/. .

# 1. Lösenord och nycklar (slumpas fram)
cp env/db.env.example env/db.env
cp env/talkamrater.env.example env/talkamrater.env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 24)/" env/db.env
sed -i "s/^ADMIN_KEY=.*/ADMIN_KEY=$(openssl rand -hex 24)/" env/talkamrater.env
grep ADMIN_KEY env/talkamrater.env   # spara nyckeln, den behövs för lärarsidan

# 2. Databasen för spelet (startar Postgres och fyller i env/talkamrater.env)
./ny-databas.sh talkamrater
```

Byt sedan `192.168.1.10` i ikon-adressen till din Unraid-IP med `nano docker-compose.yml`. Gör det som ett eget steg, inte i samma inklistring som kommandona ovan och nedan.

```bash
# 3. Bygg och starta
./uppdatera.sh
curl http://localhost:3080/api/health
```

Databasen har ingen port mot nätverket. Apparna når den som `db:5432` inne i stacken.

### nginx

Peka en proxy-host mot `http://<unraid-ip>:3080`. Konfigurationsexempel finns i `deploy/nginx-talkamrater.conf`.

### Kom igång

1. Gå till `https://din-adress/admin.html` och logga in med `ADMIN_KEY`.
2. Skapa klassen.
3. Tryck *Kopiera* och skicka texten till föräldrarna.

### Uppdatera

```bash
/mnt/user/appdata/mina-appar/uppdatera.sh
```

Skriptet tar en backup först. Nya tabeller läggs till automatiskt.

### Backup och återställning

**Varje natt kl 03:30** tar containern `mina-appar-backup` en backup av alla databaser i stacken. Dessutom tas en backup varje gång du kör `./uppdatera.sh`. Backuperna sparas i 14 dagar i `backup/`, en mapp per tillfälle:

```
backup/2026-10-05-0330/                    talkamrater.dump, roller.sql.gz, …
backup/2026-10-05-2130-fore-uppdatering/
```

Varje app ligger i en egen fil, så att en app kan återställas utan att röra de andra. Tid och antal dagar ändrar du i `env/backup.env` (`BACKUP_AT=03:30`, `KEEP_DAYS=14`), följt av `docker compose up -d backup`. En backup direkt tar du med `./backup.sh`.

**Om något har gått riktigt fel:**

```bash
cd /mnt/user/appdata/mina-appar
./aterstall.sh                   # visar backuperna och frågar vilken
./aterstall.sh senaste           # eller direkt den senaste
```

Skriptet frågar en gång till (skriv `ja`), och gör sedan detta:
1. Tar en extra backup av läget just nu (`…-fore-aterstallning`), så att det går att ångra.
2. Stoppar spelet och återställer databasen `talkamrater` från den backup du valt.
3. Startar spelet igen.

En annan app återställer du med `./aterstall.sh senaste minapp`.

**Första gången** (en gång, sedan sköter `./uppdatera.sh` det själv):

```bash
cd /mnt/user/appdata/mina-appar
git -C src/talkamrater pull && cp src/talkamrater/deploy/mina-appar/uppdatera.sh . && ./uppdatera.sh
```

Backup-containern loggar in i databasen med lösenordet i `env/db.env`. Stämmer det inte med databasen (Postgres sparar det bara när databasen skapas första gången) sätter `backup.sh` databasens lösenord till det som står i `env/db.env` och försöker igen.

`uppdatera.sh` lägger då till backup-containern (via `COMPOSE_FILE` i `.env`, så att din `docker-compose.yml` inte ändras), skapar `env/backup.env` och håller `backup.sh`, `aterstall.sh` och `backup-tjanst.sh` uppdaterade. Har du lagt in en backup i User Scripts kan du ta bort den.

Äldre backuper från före den här ändringen heter `backup/postgres-ÅÅÅÅ-MM-DD-TTMM.sql.gz` och innehåller allt i en fil. En sådan återställs för hand:

```bash
docker compose stop talkamrater
docker compose exec -T db psql -U postgres -c 'DROP DATABASE talkamrater WITH (FORCE)'
zcat backup/postgres-ÅÅÅÅ-MM-DD-TTMM.sql.gz | docker compose exec -T db psql -U postgres
docker compose up -d talkamrater
```

### Ny egen app i samma stack

1. `git clone <repo> src/<namn>`
2. `./ny-databas.sh <namn>` om appen behöver en databas.
3. Kopiera det bortkommenterade blocket `nasta-app` i `docker-compose.yml` och byt namn och port.
4. `./uppdatera.sh`

### Uppgradera Postgres till ny huvudversion

Huvudversionen är låst (`postgres:17-alpine`). Så här byter du till en ny:

1. Kör `./backup.sh fore-uppgradering`.
2. `docker compose down`.
3. Flytta `data/postgres` åt sidan.
4. Ändra versionen i `docker-compose.yml` och `docker-compose.backup.yml`.
5. `docker compose up -d db`.
6. Lägg tillbaka användarna och återställ varje app:
   ```bash
   zcat backup/<mappen>/roller.sql.gz | docker compose exec -T db psql -U postgres
   ./aterstall.sh <mappen>              # talkamrater
   ./aterstall.sh <mappen> minapp       # och övriga appar
   ```
7. `./uppdatera.sh`.

## API

| Anrop | Vad |
|---|---|
| `GET /api/health` | Lever servern och databasen? |
| `GET /api/classes/:kod` | Klassens namn och elever (för inloggningen) |
| `POST /api/classes/:kod/players` | Ny elev `{name, avatar, pin:[a,b,c]}` |
| `POST /api/accounts` | Eget konto utan klass `{name, avatar, pin}` → token och egen kod |
| `POST /api/me/join` | Eget konto går med i en klass `{code, name?}` |
| `GET /api/tts?t=` | Talsyntes: en WAV-fil med texten uppläst (om Piper finns) |
| `POST /api/login` | `{code, playerId, pin}` → token |
| `GET /api/me` · `PATCH /api/me` | Eleven och framstegen · byt figur |
| `PUT /api/me/progress` | Spara framsteg (slås ihop med det som finns: det bästa från båda) |
| `POST /api/me/rounds` | Logga en spelad runda |
| `GET /api/public/classes/:kod?name=` | Publik klassstatus för widgeten (bara om läraren slagit på det) |
| `GET /api/me/class` | Klassidan: elever, stjärnburk, veckans uppdrag, händelser |
| `POST /api/me/events` | Ny händelse i flödet `{type, detail}` |
| `POST /api/events/:id/cheer` | Heja på en klasskompis |
| `GET /api/me/buddies` · `POST /api/me/challenge` · `POST /api/me/challenge/:id/{accept,decline,cancel,seen,claim}` | Kompisutmaning: kompisar och aktuell utmaning, bjud in, svara, avbryt, hämta bricka |
| `POST /api/me/gift` · `POST /api/me/gifts/seen` | Hemlig present till en klasskompis · markera fått presenter som sedda |
| `POST /api/logout` | Logga ut |
| `/api/admin/...` | Klasser, elever, skolor, lärare, klasskamper, ny bildkod, radera. Kräver headern `X-Admin-Key` med adminnyckeln, en skolas lärarnyckel eller en lärares egen nyckel. |
| `GET/POST /api/admin/teachers` · `PATCH/DELETE /api/admin/teachers/:id` · `POST /api/admin/teachers/:id/key` | Lärare (bara huvudadmin): `{name, schoolId?, classIds[]}`, nyckeln visas bara när den skapas |

## Utveckling

```bash
cd server
npm install
ADMIN_KEY=test npm start           # SQLite i ./data, spelet på http://localhost:3000
npm test                           # tester mot SQLite
TEST_PG_URL=postgres://… npm test  # även mot PostgreSQL
TEST_MYSQL_URL=mysql://… npm test  # även mot MySQL/MariaDB
```
