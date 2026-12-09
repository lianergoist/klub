# Funktionsoversigt – klubsystem til windsurfingklub

## Formål og sådan læses dokumentet

Systemet skal samle medlemmer, aktiviteter og økonomi ét sted, så klubbens frivillige bruger tid på at sejle frem for at jonglere med regneark, mails og betalinger. Dokumentet beskriver *hvad* systemet skal kunne, ikke *hvordan* det bygges; databasefelter og teknik kommer senere.

Hver funktion er markeret, så bestyrelsen kan prioritere:

- **Kerne** – skal med fra start, ellers giver systemet ikke mening.

- **Senere** – nyttigt, men kan vente til anden fase.

- **Afklares** – bestyrelsen skal tage stilling, før vi kan beskrive den.

  Alle Afklares-punkter er samlet i oversigten [Klubsystem – beslutninger til bestyrelsen](https://claude.ai/artifact/86rV28YF85roQiNpJvRL8s), hvor bestyrelsen kan skrive sine beslutninger. Når et punkt er besluttet, skrives beslutningen ind her.

Kommentér gerne direkte i teksten, ret og tilføj. Afsnittet om økonomi er skrevet med forklaringer, da det er der, der er flest valg at tage stilling til.

## Roller og rettigheder

Et medlem kan have flere roller samtidigt (fx træner og bestyrelsesmedlem). Roller styrer, hvad man kan se og gøre. Oversigten er et første bud, som bestyrelsen skal justere.

| Rolle | Kan | Kan ikke |
| - | - | - |
| Medlem | Se og redigere egen profil, tilmelde sig aktiviteter, betale, se egen historik | Se andres oplysninger ud over navn på deltagerlister |
| Træner | Oprette og redigere aktiviteter, skifte træner, se deltagerlister, angive utilgængelighed | Se økonomi eller medlemmers betalingsoplysninger |
| Bestyrelsesmedlem | Det træneren kan, plus se og rette medlemskartotek og se tilgængelighed for alle trænere | Rette i regnskabet |
| Kasserer | Indtaste indtægter og udgifter, styre kontingent og betalinger, rette medlemsoplysninger, trække rapporter | Ændre roller (kun admin) |
| Revisor | Kun læseadgang til regnskab, bilag og ændringslog | Rette noget som helst |
| Administrator | Tildele roller, rette medlemsdata, rette systemindstillinger, være træner på aktiviteter | – |

- **Kerne: rollestyring som ovenfor, og at roller kan tildeles og fjernes af administrator med dato (historik).**

- **Kerne:** administrator tildeler og afslutter roller under Medlemmer → medlemmets side → Roller → "Tildel rolle" (knappen vises kun for administratorer).
- **Kerne:** tabellen ovenfor er kun standarden. Under **System → Rettigheder** er alle handlinger, der kræver en rolle, samlet i en liste (aktiviteter, medlemmer, kommunikation, økonomi), og administrator vælger for hver handling, hvilke roller der giver adgang. Ændringer gælder straks og skrives i ændringsloggen. En handling, der er ændret fra standarden, er markeret og kan sættes tilbage.
- **Kerne:** **personlige rettigheder:** administrator kan give et enkelt medlem én rettighed uden hele rollen (fx må Y godkende nye medlemmer uden at sidde i bestyrelsen), med fra-dato, evt. til-dato og en bemærkning. Det sker på medlemmets side under "Personlige rettigheder", hvor man også kan se, hvad medlemmet må i dag.
- **Kerne:** "Tildele roller og rettigheder" er låst til administrator, så ingen kan låse sig selv ude. Nye funktioner (fx udstyr) får deres egne rettigheder i listen.
- **Afklares:** hvilke roller skal have hvilke rettigheder? Proof of concept starter med standarden i tabellen ovenfor; bestyrelsen kan gennemgå listen under System → Rettigheder.
- **Afklares:** hvilke af disse skal være admin-opgaver: spærre/genåbne et login og sende nyt login-link, slette/anonymisere medlemmer (GDPR), klubindstillinger (navn, logo, kontaktoplysninger, sæsondatoer), opsætning af betaling og e-mail, import/eksport af medlemsdata? Forslag: admin er en teknisk rolle, mens priser, pakker og kategorier forbliver bestyrelsens.


## Medlemskartotek

Kartoteket er systemets rygrad: alt (aktiviteter, kontingent, betalinger) hænger på et medlem.

- **Kerne:** profil med navn, e-mail, telefon, adresse og fødselsdato (alder bruges til børne-/voksenkontingent og evt. tilskud).

- **Kerne:** medlemmer kan selv oprette sig, rette egne oplysninger og se egen historik. Indmeldelse kræver ikke godkendelse: man sendes direkte videre til betaling af kontingent, og når betalingen er gennemført, er man aktivt medlem. Indtil da har medlemmet status "afventer betaling". Bestyrelse/kasserer kan aktivere manuelt (fx ved kontant betaling eller æresmedlemskab).

- **Kerne:** **Min profil** samler medlemmets egne sider: oplysninger, familie og medlemskab, regninger, kvitteringer (udlæg), tilkøb, beskeder og notifikationer samt mine data. På computer vises de som faner. På mobil og i appen er profilen en liste med en kort status i hver linje, fx medlemskabets udløb, antal åbne regninger og udlæg, der afventer. Et tryk åbner siden med et tilbage-link. Farvetema og Log ud står nederst i profilen. Bundmenuens femte fane, **Mere**, vises kun for dem, der har adgang til et af værktøjerne (Trænerportal, Udstyr, Medlemmer, Økonomi, Medlemskaber og tilkøb, Hjemmeside eller System). Almindelige medlemmer har fire faner.

- **Kerne:** familier/husstande: ét betalende medlem (forælder) og flere tilknyttede medlemmer (børn, partner). Forælder kan tilmelde børn til aktiviteter.

- **Kerne:** skift til familiekontingent: tilføjer et medlem med individuelt kontingent et barn eller en partner, skiftes husstanden til familiekontingent, og betaleren sendes direkte til betaling af forskellen for resten af året. Personen tilføjes først, når betalingen er gennemført; gennemføres betalingen ikke, sker der intet. Har husstanden allerede familiekontingent, tilføjes personen uden betaling.

- **Kerne:** medlemsstatus (afventer betaling, aktiv, passiv, udmeldt) med datoer for indmeldelse og udmeldelse. Udmeldte slettes ikke med det samme, da økonomien stadig skal kunne spores.

- **Afklares:** hvad sker der med indmeldelser, der aldrig bliver betalt? Fx en påmindelse efter 3 dage og sletning af oplysningerne efter 30 dage.

- **Afklares:** må børn og unge under 18 melde sig ind selv, eller skal det altid ske via en forælder, der også betaler og giver samtykke?

- **Kerne:** roller (medlem, træner, bestyrelse, kasserer, revisor) med start- og slutdato, så man kan se, hvem der sad hvornår.

- **Kerne:** søgning og filtrering, fx alle aktive voksne, alle trænere, alle med ubetalt kontingent.

- **Kerne:** kontaktperson og evt. nødkontakt, især for børn og unge.

- **Senere:** niveau/certifikater pr. medlem (fx duelighedsbevis, kurser, førstehjælp) og hvem der må låne hvilket udstyr.

- **Senere:** egne noter, fx allergier eller svømmefærdigheder, kun synlige for trænere. Kræver særlig opmærksomhed omkring persondata (se afsnittet om persondata).

- **Senere:** import af eksisterende medlemsliste fra regneark ved opstart.


## Træninger og aktiviteter

Trænere og bestyrelse opretter aktiviteter. Medlemmer ser dem og tilmelder sig.

**Oprettelse**

- **Kerne:** titel, beskrivelse, dato og tid, sted, kategori, max antal deltagere og evt. min. antal. 

- **Kerne:** kategorier (windsurf, kite, SUP, wingfoil m.fl.). Bestyrelsen kan selv tilføje og omdøbe kategorier. En aktivitet kan have flere kategorier.
- **Kerne:** en kategori kan markeres **Kan ikke fravælges** (i popup'en, hvor kategorien oprettes eller rettes). Alle aktive medlemmer får så besked om nye aktiviteter i kategorien, også selv om aktiviteten har andre kategorier, de har fravalgt. Medlemmet ser kategorien nedtonet med et låst flueben.
- **Afklares:** hvilke kategorier skal ikke kunne fravælges (fx generalforsamling, arbejdsdage, klubfester)? Og skal en sådan kategori også sende besked til passive medlemmer?

- **Kerne:** svarfrist, som sættes ved oprettelsen. Efter fristen kan man ikke tilmelde sig uden trænerens accept.

- **Kerne:** den, der opretter, kan tilføje sig selv og andre trænere som træner/tovholder.

- **Kerne:** valgfrit pris for deltagelse. Hvis der er en pris, skal betalingen være en del af tilmeldingen (se afsnittet om betaling).

- **Kerne:** oprettelsen sender notifikation til alle medlemmer (se afsnittet om notifikationer).

- **Kerne:** faste aktiviteter: samme ugedag og tidspunkt hver uge (fx hver onsdag kl. 18–20) fra en startdato til og med en slutdato, højst 60 gange. Ugedag og tidspunkt tages fra starttidspunktet. Hver gang bliver sin egen aktivitet med egen tilmelding, deltagerliste og fremmøde. En fast aktivitet har ingen svarfrist og oprettes uden træner – trænerne melder sig selv på de enkelte gange bagefter. Medlemmer, der følger kategorien, får én samlet besked om den faste aktivitet.

- **Kerne:** aktiviteter (også faste) kan oprettes uden træner/tovholder. De vises med mærket "Mangler træner" for trænere og bestyrelse.

  - Dvs også oprette aktiviteter uden at sætte træner/tovholder på. /Thomas

- **Kerne:** aflyses en aktivitet, som ingen er tilmeldt, arkiveres den: den vises ikke som aflyst på aktivitetslisterne, men kan stadig åbnes via et direkte link. Aktiviteter med tilmeldte vises fortsat som aflyst, og deltagerne får besked.

- **Afklares:** hvad sker der, hvis en aktivitet stadig mangler træner kort før start? Fx påmindelse til alle trænere 3 dage før, besked til bestyrelsen dagen før, eller automatisk aflysning med besked til de tilmeldte.

- **Afklares:** skal man kunne ændre alle gange i en fast aktivitet på én gang (fx nyt tidspunkt eller sted fra en bestemt dato)? I proof of concept rettes hver gang for sig, mens trænertilmelding og aflysning kan gælde resten af serien.

- **Senere:** kopi af tidligere aktivitet.

- **Senere:** forudsætninger (kræver fx duelighedsbevis eller eget udstyr), så systemet kan advare ved tilmelding.

- **Kerne:** aflyses en aktivitet, der koster penge, refunderes betalte tilmeldinger automatisk, og ubetalte regninger annulleres, så de ikke kan betales bagefter. Både tilmeldte og dem, der mangler at betale, får besked. Refusionen bogføres som en modpostering. I proof of concept er refusionen kun en bogføring; pengene skal sendes tilbage manuelt, indtil integrationen med betalingsudbyderen er på plads.

- **Afklares:** skal refusionen ved aflysning ske helt automatisk (også hos betalingsudbyderen), eller skal den lægges klar, så kassereren godkender den, før pengene sendes tilbage? Gælder det samme, uanset om det er træneren eller bestyrelsen, der aflyser? I proof of concept sker refusionen automatisk og registreres i den aflysendes navn.

- **Senere:** vejrnote eller "afgøres dagen før", fordi mange aktiviteter afhænger af vind.

**Trænerskift og historik**

- **Kerne:** alle trænere kan ændre, hvem der er træner på en aktivitet.

- **Kerne:** alle trænere kan selv melde sig som træner på en aktivitet ("Jeg tager den") eller sætte en anden træner på ("Sæt anden træner på"). Det sker for én gang ad gangen, også på faste aktiviteter.

- **Kerne:** en træner kan melde fra som træner (én gang eller resten af en fast aktivitet). Står aktiviteten derefter uden træner, får de øvrige trænere besked ("Mangler træner – kan du tage den?").

- **Kerne:** alle trænere kan aflyse en aktivitet med begrundelse; på en fast aktivitet enten kun den ene gang eller denne og alle senere gange. De tilmeldte får besked.

- **Kerne:** Trænerportalen har listen "Mangler træner" med alle kommende aktiviteter uden træner.

- **Afklares:** må alle trænere tage enhver aktivitet, eller kun aktiviteter i de kategorier, de kan undervise i (se Senere-punktet under Trænerportal)? Og skal bestyrelsesmedlemmer, der ikke er trænere, også kunne melde sig som træner/tovholder?

- **Kerne:** hver ændring logges med hvem, hvornår og hvad (fx "Lars blev erstattet af Mette den 3. marts"). Historikken kan ses af trænere og bestyrelse.

- **Senere:** ved trænerskift får de berørte trænere automatisk besked, og tilmeldte får besked, hvis træner/tovholderen skifter.

## Tilmelding og deltagelse

- **Kerne:** medlemmer ser tre lister: kommende aktiviteter, aktiviteter jeg er tilmeldt, og aktiviteter jeg har deltaget i.

- **Kerne:** filter på kategori, så man fx kun ser SUP og wingfoil. Valget kan gemmes som standard.

- **Kerne:** tilmelding og afmelding med et tryk. Afmeldingen kan være spærret efter en frist, fx 24 timer før start.

- **Kerne:** historik pr. tilmelding: hvornår man meldte sig til, evt. meldte fra igen og evt. tilmeldte sig igen. Synlig for medlemmet selv, trænere og bestyrelse.

- **Kerne:** træneren kan efter aktiviteten markere, hvem der faktisk mødte op. Det er grundlaget for "aktiviteter jeg har deltaget i".

- **Kerne:** tilmelding for børn via forældre og for flere familiemedlemmer på én gang.

- **Senere:** venteliste, hvor næste på listen automatisk får pladsen og besked, hvis nogen melder fra.

- **Senere:** mulighed for at tage gæst med?

- **Senere:** mærkning af udeblivelser uden afbud (nyttigt, hvis aktiviteten har begrænsede pladser eller koster klubben penge).

- **Kerne:** trænere på en aktivitet tilmeldes ikke selv som deltagere. De kan dog tilmelde deres familiemedlemmer.

- **Kerne:** trænere kan tilmelde sig aktiviteter som almindelige medlemmer (knappen "Tilmeld mig som deltager"), men ikke aktiviteter, hvor de selv er træner. Melder en træner sig som træner på en aktivitet, hvor vedkommende er tilmeldt, afmeldes deltagelsen.

- **Afklares:** må trænere deltage gratis i andre træneres aktiviteter, eller betaler de som alle andre? I proof of concept betaler de som alle andre.

- **Afklares:** hvad sker der med betalingen, hvis man melder fra? Refunderes ved frameldingen før en bestemt frist, ellers ikke? (se afsnittet om betaling)

## Trænerportal og tilgængelighed

- **Kerne:** alle træneren ser en oversigt over aktiviteter, hun/han står for, både kommende og afholdte, med deltagerliste og fremmøde.

- **Kerne:** træneren kan se historikken for, hvem der har været træner på hver aktivitet, hvis der er sket ændringer siden oprettelsen.

- **Kerne:** træneren kan angive dage eller perioder, hvor hun/han ikke er til rådighed (ferie, arbejde, skade).

- **Kerne:** nye aktiviteter oprettes fra Trænerportalen, som også bestyrelsen har adgang til.

- **Kerne:** trænere og bestyrelse kan se en samlet kalender over, hvem der er til rådighed hvornår, når nye aktiviteter skal planlægges.

  - Dage med en aktivitet uden træner er markeret med rødt i datokolonnen (med antal); tryk viser hvilke.
  - Kalenderen viser én måned ad gangen med trænerne som kolonner og dagene som rækker. Den åbner på aktuel måned ved dags dato; knapper over oversigten skifter til forrige/næste måned. Navnerækken står fast, og mandage viser ugenummer.

- **Kerne:** hvis en træner har markeret sig utilgængelig, advarer systemet ved forsøg på at sætte vedkommende på en aktivitet i perioden.

  - Eller, navnet vises ikke i listen over trænere der kan sættes på en aktivitet. /Thomas

- **Senere:** trænere kan skrive en kort efterrapport pr. aktivitet (vejr, antal, hændelser, udstyr der trænger til reparation).

- **Senere:** trænere kan angive, hvilke kategorier de kan undervise i (fx windsurf og SUP, men ikke kite).


## Notifikationer og kommunikation

- **Kerne:** når en aktivitet oprettes, får alle medlemmer besked med titel, tid, svarfrist og link til tilmelding.

- **Kerne:** medlemmer vælger selv kanal (e-mail, evt. push-besked i telefonen) og kan fravælge kategorier, de ikke er interesseret i. Så får en wingfoil-gruppe ikke beskeder om SUP. Kategorier, som bestyrelsen har markeret *Kan ikke fravælges*, kan dog ikke fravælges.

- **Kerne:** påmindelse før svarfristen udløber til dem, der endnu ikke har svaret.

  - Med *mulighed* for at sætte påmindelse ved oprettelse af aktivitet. /Thomas

- **Kerne:** bekræftelse ved tilmelding, afmelding og betaling.

- **Kerne:** besked til tilmeldte ved aflysning eller ændring af tid/sted.

- **Senere:** besked til kassereren, når en betaling mangler eller fejler, og automatiske rykkere (se betaling).

- **Senere:** månedlige beskeder fra bestyrelsen til alle eller udvalgte grupper (fx alle trænere, alle forældre).

- **Afklares:** skal alle medlemmer have beskeder som standard, eller skal man aktivt vælge det til? Det har betydning for databeskyttelse og for, hvor mange der kommer til at blive irriterede.

## Opslagstavle (medlemsindhold)

Et socialt feed, hvor medlemmerne deler oplevelser, billeder og spørgsmål – i stedet for (eller som supplement til) en lukket Facebook-gruppe.

- **Kerne:** alle aktive medlemmer kan lægge opslag op med tekst, op til 10 billeder og 3 videoer, synes godt om (hjerte) og kommentere. Man kan slette sine egne opslag og kommentarer.

- **Kerne:** ved upload af billeder skal man bekræfte, at de afbildede er okay med at blive vist. Billeder skaleres ned, og metadata (fx GPS-position) fjernes automatisk. Billeder kan kun ses af indloggede medlemmer.

- **Kerne:** alle kan anmelde et opslag med en begrundelse. Trænere og bestyrelse får besked og kan skjule opslaget (forfatteren får besked med begrundelsen), vise det igen eller afvise anmeldelsen. Moderatorer kan også skjule enkelte kommentarer. Alt logges.

- **Kerne:** **Opslag** i menuen viser antallet af nye opslag fra andre, siden man sidst åbnede opslagstavlen (ligesom ulæste beskeder og notifikationer). Tælleren nulstilles, når man åbner tavlen; skjulte opslag og ens egne tæller ikke med.
- **Kerne (afprøves):** når man skriver et opslag, kan man under **Inviter** (foldet sammen som udgangspunkt) vælge en eller flere kategorier (fx SUP eller windsurf). Opslaget ses stadig af alle på opslagstavlen, og kategorierne vises som labels på opslaget. Medlemmer, der følger mindst én af de valgte kategorier, får en **push-besked** (kun push, ikke mail eller indbakke), fx "Mads skrev om SUP: Nogen der vil med ud i morgen kl. 7?". Man følger de samme kategorier som for aktiviteter (Profil → Notifikationer), og der er en knap til at slå push om opslag helt fra. Kategorier, der ikke kan fravælges (fx Klubliv), kan ikke vælges på opslag. Hvert medlem kan højst sende **3 opslag med push-besked pr. døgn**. Derefter bliver opslaget delt uden besked. Vælger man ingen kategori, sender opslaget ingen besked.

- **Afklares:** er 3 opslag med push-besked pr. døgn den rigtige grænse? Og skal man følge de samme kategorier for opslag og aktiviteter (som nu), eller skal de kunne vælges hver for sig?

- **Senere:** opslag knyttet til en aktivitet (fx billeder fra kurset), fastgjorte opslag fra bestyrelsen, push-besked ved nye kommentarer.

- **Kerne (afprøves):** et opslag kan have højst **10 billeder** og **3 videoer** (hver video: MP4, MOV eller WebM, højst 100 MB og 5 minutter). Videoer og billeder vises i samme galleri og i lysbilledvisningen, hvor man kan bladre og afspille videoerne. Videoen uploades med en statuslinje og komprimeres i baggrunden til højst 1280 px, 30 billeder/sek. og H.264 (typisk få MB pr. minut); metadata som GPS-position fjernes, og der laves et stillbillede. Indtil den er klar, står der "Videoen behandles …". Kan den ikke behandles, får forfatteren besked.

- **Afklares:** skal video være tilladt fast, og er 100 MB / 5 minutter de rigtige grænser? Videoer fylder mere på serveren end billeder.

- **Senere (evt.):** billeder og videoer fra opslag gemmes i et **objektlager** (S3-kompatibelt, fx MinIO på en anden server eller en tjeneste som Hetzner Object Storage, Cloudflare R2 eller Backblaze B2) i stedet for på klubserverens egen disk. Medlemmerne henter så filerne direkte fra lageret via tidsbegrænsede, signerede links, så serveren ikke skal sende de store videofiler videre, og lageret kan vokse uafhængigt af serveren. Kræver nogle få dages arbejde (lagring og videobehandling) og en flytning af de eksisterende filer. Lageret skal være privat og ligge i EU, og det skal med i databehandleraftalen og i backup. Kvitteringer og regnskabsbilag kan flyttes med, men skal gemmes i 5 år efter bogføringsloven. Bliver først aktuelt, hvis der kommer mange videoer, eller hvis den endelige server får en lille disk.

- **Afklares:** regler for opslagstavlen (hvad må deles, reklame/salg, billeder af børn) – bør formuleres af bestyrelsen og vises for medlemmerne.

- **Afklares:** skal alle trænere kunne moderere, eller kun udvalgte personer? Hvor længe gemmes opslag og billeder, og skal de slettes, når et medlem melder sig ud?

- **Afklares:** skal klubben bruge det nye danske sociale medie **Theta** (theta.dk)? Theta har et app-API (OAuth/OpenID Connect og webhooks), hvor en app kan læse og skrive i lukkede grupper. Appen skal dog godkendes og installeres af Theta-teamet. Det frarådes at flytte opslagstavlen til Theta eller at synkronisere den med en Theta-gruppe. Alle medlemmer skulle så have en Theta-konto og give samtykke, moderationen skulle ske to steder, og API'et beskriver ikke upload af billeder eller video. Medlemsindhold og billeder (også af børn) ville ligge hos en tredjepart, og push efter kategori og tælleren for nye opslag ville ikke virke. To lettere muligheder kunne give mening:
  - klubsystemet bekræfter over for Theta, hvem der er aktive medlemmer, så kun de kan komme ind i klubbens Theta-gruppe.
  - en klub-bot lægger nye aktiviteter og nyheder i gruppen med et link tilbage til systemet (kun den ene vej).

  Begge dele kræver en aftale med Theta og skal med i databehandleraftalen.

## Beskeder mellem medlemmer

Private beskeder mellem medlemmer – to eller flere i samme samtale, fx forælder og træner, eller en gruppe der vil aftale at tage på vandet.

- **Kerne (i proof of concept):** samtaler mellem voksne medlemmer (18+) med eget login. Under "Ny besked" vælger man én eller flere fra en liste over alle medlemmer, der modtager beskeder (kun navne vises, ingen kontaktoplysninger), eller trykker "Skriv" på et opslag. Vælger man flere, oprettes en gruppe, som kan få et navn.

- **Kerne (i proof of concept):** i grupper kan man se hvem der har skrevet hvad og hvem der har læst, tilføje flere deltagere, omdøbe gruppen og forlade den. Ulæste beskeder vises i Indbakke, og der sendes højst én mail pr. samtale, indtil beskederne er læst.

- **Kerne (i proof of concept) – regler:**
  - Har man slået beskeder fra, kan andre medlemmer ikke skrive til en, og man kan selv kun skrive med trænere og bestyrelse (inkl. svare dem og skrive i grupper, de har startet).
  - Har man blokeret et medlem, kan man hverken skrive til vedkommende eller modtage beskeder fra vedkommende, før blokeringen fjernes.
  - Trænere og bestyrelsesmedlemmer kan ikke blokeres – klubben skal altid kunne nå medlemmerne. Oplever man problemer med en træner eller et bestyrelsesmedlem, kan man anmelde beskeden.
  - Trænere og bestyrelse kan skrive til alle voksne medlemmer – også dem, der har slået beskeder fra.
  - I grupper går beskeder ud til alle deltagere, uanset personlige blokeringer. Blokering gælder kun samtaler mellem to.
  - Man kan anmelde en besked. Bestyrelsen får den anmeldte besked; ellers kan kun deltagerne i samtalen læse beskederne.

- **Senere:** færdige grupper ud fra en aktivitet (alle tilmeldte) eller en rolle (alle trænere), billeder i beskeder, push-besked på telefonen.

- **Afklares:** skal beskeder med i det endelige system (fase 1 eller senere), eller er opslagstavlen og notifikationer nok?

- **Afklares:** må børn og unge under 18 bruge beskeder? I proof of concept kan de hverken skrive eller modtage. Alternativ: trænere skriver til forældrene, ikke til barnet direkte.

- **Afklares:** er det i orden, at alle medlemmer kan se en liste med navnene på alle andre voksne medlemmer (der ikke har fravalgt beskeder)? Skal medlemmer i stedet aktivt vælge at være synlige (fravalg vs. tilvalg)?

- **Afklares:** hvor længe gemmes beskeder, og skal de slettes, når et medlem melder sig ud? Hvem i bestyrelsen modtager anmeldte beskeder?

## Kontingent og medlemstyper

Kontingent er klubbens faste indtægt. Systemet skal kunne beregne, opkræve og følge op på det uden manuel regnearksstyring.

**Træningssæsonen løber 1. maj – 30. april. Regnskabsåret er kalenderåret (1. januar – 31. december).** Kontingent og sæsonprodukter følger sæsonen; regnskab og budget følger kalenderåret.

| Pris (fra 1. maj 2026) | Beløb |
| - | - |
| Støttemedlem, fuld sæson | 400 kr. |
| Enkelt medlem, fuld sæson | 1.000 kr. |
| Enkelt medlem, halv sæson (indmeldelse fra 1. august) | 400 kr. |
| Familiekontingent, 3 personer i samme husstand | 2.500 kr. |
| Familiekontingent, 4 eller flere i samme husstand | 3.000 kr. |

- **Kerne:** alle medlemskaber og tilkøb er **pakker**, som bestyrelse og admin selv opretter under Medlemskaber og tilkøb. En pakke beskriver:
  - **hvem** den dækker: først vælges **Én person** eller **Familie (flere personer)**. Én person: hvilke personkategorier personen kan være (fx kun voksne eller både barn og voksen). Familie: mindst–højst pr. personkategori (tomt højst = ingen grænse, fx "2 voksne og 1–3 børn") og evt. et antal i alt (fx "Familie med 3 personer": voksne og børn frit, i alt 3),
  - **hvor længe** den gælder: faste datoer hvert år (fx 1/5–30/4 eller 1/8–30/4), et antal dage fra køb (1–365) eller engangsbetaling,
  - **pris** med historik ("gælder fra"), hvilken konto indtægten bogføres på, og om medlemmerne selv kan købe den (slås fra for pakker, som kun bestyrelsen tildeler, fx æresmedlem eller trænerkontingent).
  - Medlemskaber kan give adgang til aktiviteter eller ej (støttemedlem). Tilkøb kan kræve gyldigt medlemskab.
  - Pakker slettes aldrig, men arkiveres. Ændringer gælder kun nye køb; eksisterende køb beholder personer og periode.

- **Kerne:** personkategorierne vedligeholdes samme sted (i dag *Barn 0–17* og *Voksen 18+*). Alderen regnes på den dag, pakken begynder at gælde.

- **Kerne:** gyldigt medlemskab = personen er med i et betalt medlemskab, der dækker dags dato. En person kan kun have ét medlemskab ad gangen.

- **Kerne:** de hidtidige medlemstyper og priser er lagt ind som pakker: enkelt medlem (hel/halv sæson), husstand med 2 personer (hel/halv sæson), familie med 3, familie med 4 eller flere, og støttemedlem. Udstyrsleje, opbevaring, dagsleje og depositum er tilkøb. Demodata har desuden eksemplerne "Familie: 2 voksne og 1–3 børn" og "Adgang til motionsrum, 30 dage".

- **Kerne:** bestyrelse, kasserer og admin kan lægge en ny pris ind på en pakke med virkning fra en valgt dato (i dag eller senere – aldrig bagud). Den gamle pris bevares som historik, regninger der allerede er sendt ændres ikke, og en kommende pris kan fortrydes, indtil den træder i kraft. Alle ændringer skrives i ændringsloggen.

- **Kerne:** ved indmeldelse vælger man selv medlemskab blandt de pakker, der er til salg nu. Senere køber husstandens betaler medlemskab til nye personer under Profil → Familie. Kommer der en person til, kan betaleren enten købe en ekstra pakke til vedkommende eller **udvide husstandens medlemskab** (se nedenfor). Nye personer oprettes først, når der er betalt.

- **Kerne:** bestyrelse, kasserer og admin kan oprette et nyt medlem med "Opret medlem" under Medlemmer og under Økonomi → Betalinger (navn, fødselsdato, e-mail, kontaktoplysninger, nødkontakt, medlemskab og bekræftet samtykke). E-mail er påkrævet, fordi medlemmet bliver betaler i sin egen husstand og skal kunne logge ind; børn uden egen e-mail tilføjes i stedet til forælderens husstand. Alle medlemskaber kan vælges – også dem, medlemmerne ikke selv kan vælge. Medlemmet får en regning på den normale pris og bliver aktivt, når den er betalt. Medlemmet logger ind med en midlertidig adgangskode fra administrator eller via "Glemt adgangskode". (Besluttet 17. nov. 2026.)
- **Kerne:** administrator kan give et medlem en e-mail ("Ret oplysninger") og lave en **midlertidig adgangskode** på medlemmets side. Koden vises én gang og gives til medlemmet mundtligt eller på SMS; medlemmet skal vælge sin egen ved første login, og tidligere logins logges ud. Rettigheden "Lave midlertidig adgangskode" kan gives til andre roller; en administrators kode kan kun laves af en, der må tildele roller. Bruges, indtil klubben har en mailudbyder, så "Glemt adgangskode" virker. (Besluttet 17. nov. 2026.)
- **Kerne (18. nov. 2026):** man logger ind med **e-mail eller telefonnummer** og adgangskode. Telefonnumre sammenlignes uden mellemrum og +45, og hvert nummer kan kun bruges af ét medlem. Husstandens betaler skal have e-mail (regninger, glemt adgangskode). Andre i husstanden (fx børn) behøver hverken e-mail eller telefon – betaleren klarer tilmelding og betaling for dem. Skal de selv kunne logge ind i appen og få notifikationer, skal de have deres **egen** e-mail eller deres **eget** telefonnummer (ikke forælderens). Det kan angives, når de tilføjes, og betaleren kan senere under Profil → Familie → Login give dem e-mail/telefon og lave en midlertidig adgangskode, som de skifter ved første login. "Glemt adgangskode" virker kun med e-mail.
- **Afklares:** skal "Glemt adgangskode" også kunne sende en kode på SMS til dem, der kun har telefonnummer? Det kræver en SMS-udbyder (koster pr. besked).
- **Kerne:** på medlemmets side kan de samme med **Rediger medlemskab** ændre medlemskabet til en anden type med virkning fra næste opkrævning: skiftet gemmes på det nuværende medlemskab og bruges, når kassereren opkræver kontingent for næste sæson. Er regningen for næste sæson allerede sendt, men ikke betalt, skiftes den ud; er den betalt, kan den ikke ændres her. Har medlemmet intet medlemskab, oprettes det med det samme. Gælder medlemskabet flere i husstanden, gælder ændringen dem alle. (Besluttet 17. nov. 2026.)
- **Kerne (18. nov. 2026):** medlemskabet rettes altid hos **husstandens betaler**. På siden for et medlem, der ikke selv betaler (fx et barn i et familiemedlemskab), er "Rediger medlemskab" erstattet af et link til betaleren, hvor redigeringen åbner med det samme. Hos betaleren vises husstandens medlemskaber med personer, nu og næste sæson, og bestyrelsen kan
  - **rette næste sæson:** vælge hvem der fortsætter, og som hvilket medlemskab, enten **samlet** eller **hver sit** (fx når Familie med 3 personer bliver til 2, og ingen pakke passer til 2). Ændringen bruges ved fornyelsen. Er næste sæsons regning sendt, men ikke betalt, skiftes den ud; er den betalt, kan den ikke ændres her.
  - **tilføje personer** (fra husstanden eller nye): udvide medlemskabet med det samme (betal forskellen) eller fra næste sæson, eller give et eget medlemskab. Regningen går til betaleren; nye personer oprettes, når der er betalt.
  - En person, der skal stoppe med det samme, meldes ud under "Ret oplysninger". Der betales ikke automatisk penge tilbage.
- **Kerne (18. nov. 2026):** husstandens betaler kan selv under Profil → Familie fjerne personer fra medlemskabet **fra næste sæson** (de er med sæsonen ud, og der flyttes ingen penge) og vælge det medlemskab, resten skal fortsætte på. Bestyrelsen og kassereren får besked. Er næste sæsons kontingent allerede opkrævet, eller skal nogen stoppe med det samme eller have penge tilbage, skriver betaleren til bestyrelsen.
- **Afklares:** skal betaleren selv kunne fjerne personer, eller skal det altid gå gennem bestyrelsen? Og skal man kunne få penge tilbage (helt eller forholdsmæssigt), når en person stopper midt i sæsonen?
- **Afklares:** der er ingen pakke til 2 personer (Husstand med 2 personer er arkiveret). Når en familie på 3 bliver til 2, fortsætter de derfor på hver sit enkeltmedlemskab. Er det meningen?
- **Kerne:** med **Tilkøb** på medlemmets side kan de give tilkøb, medlemmerne ikke selv kan købe. Altid til normal pris; regningen går til husstandens betaler, og kontant betaling registreres bagefter. Pakker, medlemmerne ikke selv kan købe, vises aldrig for medlemmerne. (Besluttet 17. nov. 2026.)

- **Kerne:** kassereren fornyer medlemskaberne for en ny sæson med ét tryk: medlemskaber med faste datoer fornyes med samme personer og samme pakke, eller den pakke, den er sat til at fornyes som (fx halv sæson → hel sæson). Passer personerne ikke længere (fx et barn, der er blevet voksen), eller er pakken arkiveret, vises husstanden på en liste, så kassereren kan tage sig af den.

- **Kerne:** betalingsstatus pr. medlem og sæson: ikke opkrævet, opkrævet, betalt, forfalden.

- **Kerne:** halv sæson er en pakke med faste datoer 1/8–30/4, som kan købes fra 1. august.

- **Kerne:** et medlemskab til flere personer koster aldrig mere end summen af det billigste enkeltmedlemskab, hver person kunne købe samme dag (med samme adgang til aktiviteter). Fx koster "Familie med 3 personer" i november 1.200 kr. (3 × halv sæson 400 kr.) i stedet for 2.500 kr. Reglen gælder også ved fornyelse, men slår sjældent igennem ved sæsonstart, hvor familiepriserne er billigst. Medlemmet ser både den normale og den nedsatte pris, og regningen viser "højst N × enkeltkontingent". (Besluttet 11. nov. 2026.)

- **Kerne:** en pakke kan have en salgsperiode (fx 1. august – 31. oktober), så den kun tilbydes i en del af året. Fornyelse ved ny sæson sker uanset salgsperioden. (Besluttet 11. nov. 2026.)

- **Kerne:** en pakke med faste datoer kan have en **sæsonafslutning**. Fra den dato sælges den til næste periode i stedet for den igangværende. Med sæsonafslutning 1. november gælder for medlemskaberne:
  - maj–juli: hel sæson til 30. april,
  - august–oktober: halv sæson (1/8–30/4),
  - november–april: hel sæson fra næste 1. maj (ingen halv sæson efter sæsonafslutning). Det gælder også familie og støttemedlem.
  - Medlemmet ser "Begynder 1. maj (næste sæson)" ved pakken, og profilen viser "Medlem fra 1. maj". Bestyrelsen kan ændre datoen pr. pakke. (Besluttet 11. nov. 2026; datoen 1. november er et forslag.)

- **Kerne:** den, der melder sig ind efter sæsonafslutning, kan deltage i aktiviteter fra indmeldelsen og frem til sæsonstart (klubbens praksis). Det er en indstilling på hver pakke ("Nye medlemmer kan deltage i aktiviteter fra købsdatoen"), som er slået til. Beslutter bestyrelsen noget andet, slås den fra på pakken, så nye medlemmer først kan deltage fra sæsonstart. (Besluttet 11. nov. 2026.)

- **Senere:** hvis der kommer flere vinteraktiviteter, kan den enkelte aktivitet markeres "kun for medlemmer i den igangværende sæson", så man kan skelne pr. aktivitet i stedet for pr. pakke.

- **Afklares:** hvilken dato er sæsonafslutning? I proof of concept er den 1. november.

- **Kerne:** felterne ved indmeldelse og prøvetræning er markeret, så browseren kan udfylde navn, e-mail, telefon, fødselsdato og adresse automatisk. Felterne til andre personer udfyldes ikke automatisk.

- **Kerne:** ved indmeldelse spørges der først, om andre i husstanden også skal være medlemmer. Svarer man nej, vises kun medlemskaber, der passer til én person. Svarer man ja, tilføjer man personerne og får derefter vist de medlemskaber, der passer, med det billigste først.

- **Kerne (17. nov. 2026):** **udvid medlemskab.** Tilføjer husstandens betaler personer under Profil → Familie, tilbydes de medlemskaber, der dækker både de nuværende og de nye personer (fx Familie med 3 personer → Familie med 4 eller flere), og desuden et eget medlemskab til de nye (fx enkelt eller støttemedlem). Kun pakker, hvis antal personer passer, tilbydes (enkelt + 1 person giver altså ikke familiepakkerne, så længe der ikke er en pakke til 2 personer). Betaleren vælger:
  - **Med det samme:** det nye medlemskab gælder fra i dag til sæsonens slutning, og der betales forskellen mellem dets pris og det, der er betalt for det nuværende. Det gamle medlemskab afsluttes, når der er betalt. Er næste sæsons kontingent allerede oprettet, rettes det også (ubetalt: erstattes; betalt: forskellen opkræves).
  - **Fra næste sæson:** det nuværende medlemskab er uændret; næste sæsons kontingent bliver det nye medlemskab (et oprettet, ubetalt kontingent erstattes, og genoprettes hvis skiftet fortrydes).
- **Afklares:** skal der betales fuld forskel, når man skifter sent i sæsonen, eller en forholdsmæssig del? Indtil videre betales fuld forskel.

- **Kerne:** aktiviteter (og evt. dele af systemet) kan kræve gyldigt medlemskab, dvs. betalt kontingent for den aktuelle sæson.

- **Afklares:** en husstand med 2 personer betaler i proof of concept 2 × enkeltkontingent (2.000 kr.), da familiekontingent først gælder fra 3 personer. Er det rigtigt?

- **Afklares:** børn og trænere har ingen særpris og betaler som enkelt medlem. Er det rigtigt, eller skal der være en børnepris eller gratis/nedsat kontingent for trænere?

- **Afklares:** halv sæson gælder kun enkelt medlem. Skal familier og støttemedlemmer, der melder sig ind fra 1. august, også have en halvsæsonpris? Og skal en familie, der vokser fra 2 til 3 personer sent i sæsonen, betale fuld familiepris minus det betalte (som nu)?

- **Afklares:** kontingent for en sæson dækker to regnskabsår (maj–december og januar–april). I proof of concept bogføres det, når det betales. Skal det fordeles (periodiseres) på de to regnskabsår? Bør afklares med revisor.

- **Senere:** rabatter og særtilbud (fx søskendekontingent).

- **Afklares:** hvad sker der ved manglende betaling? Fx rykker efter 14 dage, spærring for tilmelding efter 30 dage, udmeldelse efter en så lang tid? Det skal bestyrelsen beslutte, systemet kan så udføre det.

## Tilkøb og øvrige betalinger

Udover kontingent betaler medlemmer for ting, der bruger klubbens ressourcer. Systemet har en **produktkatalog**, som kassereren/bestyrelsen vedligeholder, og medlemmet vælger fra den.

| Eksempel på produkt | Betalingsform | Bemærkning |
| - | - | - |
| Udstyrsleje i træningssæsonen (bræt, sejl, våddragt) | Pr. sæson | Enkelt medlem 1.500 kr., familie 4.000 kr. (op til 3 personer) + 1.000 kr. pr. ekstra person |
| Dagsleje af udstyr | Pr. gang | Foreløbig pris – ikke fastsat |
| Prøvetræning | Engangsbetaling | 400 kr. |
| Opbevaring af udstyr (plads, rack, container) | Pr. sæson eller år | Kræver en plads, der kan være optaget |
| Deltagelse i aktivitet/kursus | Pr. aktivitet | Se tilmelding |
| Nøgle/adgangsbrik, depositum | Engangsbetaling | 100 kr. Depositum skal kunne refunderes |
| Klubtøj, merchandise | Pr. stk. | Senere, kun hvis klubben sælger |



- **Kerne:** tilkøb er pakker (se Kontingent og medlemstyper): bestyrelse og admin opretter dem med navn, pris, periode (faste datoer, antal dage eller engang), hvor mange personer de dækker, og om de kræver medlemskab – fx "Adgang til motionsrum, 30 dage".

- **Kerne:** medlemmet kan tilvælge produkter i profilen og se, hvad det koster.

- **Kerne:** hvert tilkøb bliver en regning med betalingsstatus, på samme måde som kontingent.

- **Kerne:** udstyrsleje findes som pakker for 1, 2, 3, 4 og 5 personer i husstanden (samme priser som før). Lejen gælder sæsonen ud (30. april).

- **Senere:** nye tilkøb med pladser (som rack og skab) kræver, at pladserne kan oprettes under Medlemskaber og tilkøb. Indtil videre har kun de eksisterende opbevaringspakker pladser.

- **Senere:** tilkøb med faste datoer (fx opbevaring) fornyes automatisk ved ny sæson ligesom medlemskaber.

- **Afklares:** priserne for opbevaring (rackplads 600 kr., skab 400 kr.) og dagsleje (100 kr.) er foreløbige. Bestyrelsen kan selv rette dem under Medlemskaber og tilkøb.

- **Kerne:** tilbud til ikke-medlemmer er pakker af typen **tilbud** (tilmelding til én aktivitet). Bestyrelsen opretter og retter dem under Medlemskaber og tilkøb → **Ikke-medlemmer** (navn, beskrivelse, pris med "gælder fra", konto, og om beløbet modregnes i kontingentet). Fanebladet viser også klippekort kun for ikke-medlemmer. På aktiviteten vælger træneren under "Åben for ikke-medlemmer", hvilket tilbud den er åben for.

- **Kerne (i proof of concept):** ikke-medlemmer kan på siden "Prøv SurfHorsens" købe klubbens tilbud, i dag en **prøvetræning (400 kr.)** eller et **SUP-kursus (500 kr.)**. De vælger en dato blandt de aktiviteter, trænerne har åbnet for gæster, udfylder navn, kontaktoplysninger og fødselsdato (under 18: forælders navn og telefon) og betaler med MobilePay. De står derefter på deltagerlisten mærket "Gæst", men har ikke adgang til medlemsdelen.

- **Kerne (i proof of concept):** melder gæsten sig ind inden for 12 måneder (med samme e-mail), trækkes det betalte fra kontingentet – for de tilbud, der er sat til at blive modregnet. Dækker beløbet hele kontingentet, er man medlem med det samme uden yderligere betaling.

- **Afklares:** hvis gæstekøbet er større end kontingentet (fx SUP-kursus 500 kr. og halv sæson 400 kr.), bortfalder resten i proof of concept. Skal det overskydende kunne bruges til fx udstyrsleje?

- **Afklares:** skal medlemmer også betale for SUP-kurset (i proof of concept: 500 kr. for alle), og skal en prøvetræning/et kursus kun modregnes inden for 12 måneder?

- **Afklares:** hvor længe gemmes oplysninger om gæster, der ikke melder sig ind?

**Klippekort for ikke-medlemmer** (fx SUP 10-turskort)

- **Kerne:** et klippekort er et tilkøb med et antal klip (fx 10), der gælder 12 måneder fra køb og til aktiviteter i bestemte kategorier (fx SUP). Bestyrelsen opretter det under Medlemskaber og tilkøb (felterne "Klippekort med klip" og "Kun for ikke-medlemmer"). Klippekort er kun for ikke-medlemmer. (Besluttet 11. nov. 2026.)

- **Kerne:** ikke-medlemmer køber kortet og opretter et login på siden /klippekort (linket fra login-siden) og betaler med MobilePay. De logger ind som gæst og ser kun deres klippekort, de aktiviteter, kortet gælder til, og deres egne regninger.

- **Kerne:** **login-siden** viser under "Log ind" altid "Ikke medlem endnu? Meld dig ind". Tilbud og klippekort til ikke-medlemmer kan få deres egen linje, fx "Prøv en træning", "Tag et SUP-kursus" eller "Køb et klippekort til SUP-ture". Teksten sættes på tilbuddet under Medlemskaber og tilkøb → Ikke-medlemmer (feltet "Tekst på login-siden", højst 40 tegn). Linjen vises kun, når der er noget at købe: kommende aktiviteter, man kan tilmelde sig, eller et klippekort til salg. Et tilbud åbner siden "Prøv SurfHorsens" med kun det tilbud. I appen åbnes tilbuddene i browseren.

- **Kerne:** en aktivitet åbnes for klippekort med feltet "Åben for klippekort" (også på faste aktiviteter). Feltet vises kun, når der findes et klippekort til en af aktivitetens kategorier. Tilmelding bruger ét klip; afmelding inden afmeldingsfristen giver klippet tilbage, udeblivelse gør ikke. Trænerne ser gæsterne på deltagerlisten med mærket "Gæst" og kan registrere fremmøde som for alle andre. Klubben kan dermed se, hvor mange der kommer.

- **Afklares:** prisen på SUP 10-turskortet. I proof of concept er den foreløbigt 600 kr. Bestyrelsen kan rette den under Medlemskaber og tilkøb.

- **Afklares:** skal et betalt klippekort trækkes fra kontingentet, hvis gæsten melder sig ind (som prøvetræning og SUP-kursus inden for 12 måneder)? I proof of concept trækkes det ikke fra.

- **Afklares:** må en gæst tage en ven med på sit kort (2 klip til samme træning), eller er kortet personligt? I proof of concept er det personligt.

- **Afklares:** hvor længe gemmes oplysninger om gæster med klippekort, når kortet er brugt op eller udløbet (se også punktet ovenfor om gæster)?

- **Kerne:** opbevaringspladser og lejeudstyr registreres, så samme plads eller samme bræt ikke bliver udlejet to gange.

- **Senere:** kalender for udstyrslejen med booking pr. dag og tid, samt retur-registrering.

  - Forslag: oversigt over udstyr og tilstand. /Thomas

- **Senere:** ventelister på opbevaringspladser.

- **Afklares:** er det kun medlemmer, der kan leje, eller også gæster? Skal der være depositum?

## Udstyr og booking

Oversigten viser, hvad klubben har af udstyr, og i hvilken stand det er. Den kan ikke forventes at være 100 % opdateret i en forening med mange brugere, men en booking angiver altid præcis, hvilket udstyr der bookes.

- **Kerne:** udstyr er ordnet i **underkategorier** under aktivitetskategorierne, fx Windsurf → Boards, Sejl, Master, Bomme og SUP → Boards, Padler. Administrator opretter og retter underkategorier (rettigheden "Oprette og rette underkategorier af udstyr").
- **Kerne:** trænere og bestyrelse vedligeholder listen under **Udstyr**: tilføjer udstyr (også flere ens på én gang, fx SUP 1–10), retter navn og bemærkning og sætter stand: **OK**, **Skal serviceres** (kan stadig bruges og bookes) eller **Defekt** (kan ikke bookes eller bruges). Hver ændring gemmes med hvem, hvornår og en bemærkning. Meldes noget defekt, får dem, der har booket det, besked.
- **Kerne:** kasseret udstyr arkiveres. Det forsvinder fra listen og kan ikke bookes, men historikken bevares.
- **Kerne:** en aktivitet booker som udgangspunkt **alt udstyr i underkategorierne til aktivitetens kategorier** (en windsurf-aktivitet booker alle boards, sejl, master og bomme). Træneren kan i stedet vælge **kun bestemt udstyr** – så kan resten bookes af andre.
- **Kerne:** er noget af udstyret allerede booket, når en aktivitet oprettes eller flyttes, vises hvad og af hvem, med knapper til at skrive til den, der har booket. Træneren kan vælge: opret alligevel, ret tidspunkt/udstyr, eller opret som **Afventer**.
- **Kerne:** en aktivitet, der **afventer**, er ikke rigtig oprettet endnu: medlemmerne kan ikke se den eller tilmelde sig, de får ikke besked, og den optager ikke udstyr. Trænere ser den med mærket "Afventer" og opretter den på aktivitetens side ("Opret aktiviteten nu"), når det er afklaret. Ved faste aktiviteter afventer kun de gange, hvor udstyret er booket.
- **Kerne:** trænere og bestyrelse kan booke (rettigheden "Booke udstyr"). Administrator vælger under System → Rettigheder, om **almindelige medlemmer** kan booke: **ikke** (standard), **kun med betalt udstyrsleje eller dagsleje** (pakker med "Giver ret til at booke udstyr", gælder i pakkens periode, når regningen er betalt) eller **alle med betalt medlemskab**. Kun medlemmer, der må booke, ser Udstyr i menuen. Har man købt leje, der ikke er betalt, ser man Udstyr med en "Betal nu"-knap. Man kan booke bestemte stykker udstyr i et tidsrum (højst 14 dage). Udstyr, som en anden har booket, kan ikke vælges.
- **Kerne:** vil man booke udstyr, som en aktivitet har booket, sendes et **ønske** til træneren/tovholderen (ellers den, der oprettede aktiviteten), som får besked og svarer **Ja** eller **Nej** med én knap – på aktivitetens side eller under Udstyr → Bookinger. Ved ja er udstyret lånt ud og ikke længere booket af aktiviteten. Den, der ønskede, får besked om svaret. Bestyrelsen kan også svare (rettigheden "Svare på ønsker om udstyr på alle aktiviteter").
- **Kerne:** har et medlem booket udstyr, som en aktivitet skal bruge, kan træneren **bede om at få bookingen flyttet** – direkte fra advarslen, når aktiviteten oprettes eller rettes (med en valgfri besked), eller senere på aktivitetens side. Medlemmet får besked med en **svarfrist** (24 timer, dog højst halvdelen af tiden til aktiviteten starter) og kan under Udstyr → Bookinger **flytte bookingen** (nyt tidspunkt eller andet udstyr), **annullere** den eller **sige nej** med en begrundelse. Træneren får besked om svaret, og når udstyret er frigivet.
- **Kerne:** påmindelser (sendes én gang): den, der har booket, får en påmindelse 3 timer før svarfristen, og træneren får besked, når fristen er overskredet uden svar ("Bookingen kan nu annulleres"). Må ingen af dem annullere, går beskeden til bestyrelsen.
- **Kerne:** en aktivitet, der stadig **afventer**, giver træneren besked dagen før start ("Opret eller aflys den") og bestyrelsen besked 3 timer før start. Flyttes aktiviteten, sendes påmindelserne igen.
- **Kerne:** svarer medlemmet ikke inden fristen, kan træneren/tovholderen på aktiviteten (eller den, der bad om det) **annullere bookingen** på aktivitetens side – hvis de har rettigheden "Annullere en booking, når fristen for at flytte den er overskredet". Admin vælger under Rettigheder, om det gælder trænere eller kun bestyrelsen (standard: trænere, bestyrelse og admin). Medlemmet får besked om hvorfor. Har medlemmet sagt nej, kan kun bestyrelsen annullere bookingen (rettigheden "Annullere andres bookinger af udstyr", som også kan annullere når som helst).
- **Kerne:** under Udstyr → Bookinger ser man sine egne bookinger, ønsker og anmodninger om at flytte og kan annullere dem. Trænere og bestyrelse kan se alle kommende bookinger.
- **Senere:** retur-registrering og skadesmelding direkte fra aktiviteten (træneren markerer udstyr, der trænger til reparation).
- **Afklares:** skal en booking kunne vare mere end 14 dage (fx til en lejr)?
- **Afklares:** demo-listen over udstyr er et eksempel. Hvem lægger klubbens rigtige udstyr ind, og skal hvert stykke have et fysisk nummer/mærkat?

## Online betaling

Betaling sker via en ekstern betalingsudbyder. Systemet gemmer ikke kortnumre; det modtager kun besked fra udbyderen om, at en betaling er gennemført, fejlet eller refunderet. Klubben skal have en aftale med udbyderen, og udbyderen tager typisk et gebyr pr. betaling. Valg af udbyder og pris er en bestyrelsesbeslutning (se sidste afsnit).

- **Kerne:** betaling med MobilePay og evt. betalingskort fra regningen, direkte i systemet.

- **Kerne:** når en betaling lykkes, bliver regningen automatisk markeret som betalt, og medlemmet får en kvittering. Kassereren skal ikke afstemme dem én for én.

- **Kerne:** tilmelding til betalingsaktivitet færdiggøres først, når betalingen er gennemført (plads reserveres kort mens man betaler).

- **Kerne:** oversigt for kassereren over åbne, betalte og forfaldne betalinger, pr. medlem og pr. produkt.

- **Kerne (i proof of concept, med simuleret afregningsrapport):** automatisk afstemning af MobilePay-udbetalinger: klubsystemet henter Vipps MobilePays afregningsrapport, kobler hver samlet udbetaling i banken til de enkelte betalinger og bogfører gebyrerne. (Hver betaling kobles allerede til sin regning via betalingens id – det er kun den samlede udbetaling til banken, der skal afstemmes.) Demo: efter nulstilling er den seneste uges udbetalinger ikke hentet endnu, så "Hent afregningsrapport nu" viser afstemningen; i demo-tilstand hentes rapporten ikke automatisk om morgenen.

- **Kerne:** kassereren kan registrere en betaling manuelt (kontant eller bankoverførsel), så de, der ikke bruger MobilePay, også kan betale.

- **Kerne:** refusion (helt eller delvist), fx ved aflyst aktivitet. Refusionen kræver, at kassereren eller en anden med tilladelse godkender, og logges.

- **Senere:** automatiske rykkere for forfaldne betalinger.

- **Senere:** betalingsaftaler (abonnement), så kontingentet trækkes automatisk hvert år eller hver måned.

- **Senere:** betalingsplaner for familier med flere medlemmer.

- **Afklares:** hvilken udbyder? Hvem i klubben opretter aftalen og kan se transaktionerne? Skal klubben dække gebyret eller lægge det oven i prisen? Hvor ofte skal MobilePay udbetale til banken (dagligt, ugentligt)? Proof of concept regner med dagligt og 1 % i gebyr.

## Økonomi og regnskab

En forenings regnskab handler grundlæggende om tre ting: at **alle indtægter og udgifter er bogført med bilag**, at **regnskabet stemmer med banken**, og at **bestyrelsen og revisor kan se, hvad der er sket**.

**Kassererens funktioner**

- **Kerne:** indtaste indtægter og udgifter med dato, beløb, tekst, kategori (se kontoplan nedenfor) og bilag (foto eller PDF af kvittering/faktura).

- **Kerne:** indtægter fra kontingent, aktiviteter og tilkøb bogføres automatisk, når en betaling er gennemført. Kassereren skal kun indtaste det, der ikke kommer af sig selv (sponsorater, tilskud, indkøb).

- **Kerne:** en enkel **kontoplan**: faste kategorier som kontingent, aktivitetsindtægter, udstyrsleje, tilskud, sponsorer, indkøb af udstyr, vedligehold, forsikring, kurser, trænerudgifter, administration og gebyrer. Bestyrelsen kan tilføje flere.

- **Kerne:** tilknytte en postering til en aktivitet eller et projekt, så man kan se, hvad en enkelt aktivitet kostede og indbragte.

- **Kerne:** **udlæg**: alle medlemmer kan under Min profil → fanen "Kvitteringer" sende et billede eller en PDF af en kvittering til kassereren med en beskrivelse og beløbet. Medlemmet vælger, om pengene skal udbetales via MobilePay (telefonnummeret fra profilen foreslås, men kan rettes) eller til en bankkonto (reg. nr. og kontonummer). Store billeder skaleres ned før upload, så teksten stadig kan læses. Medlemmet kan følge status (afventer, udbetalt, afvist).

  - Økonomi findes både på web og i appen (siden 13. nov. 2026). I appen åbnes årsregnskabet i browseren, når det skal udskrives eller gemmes som PDF.

  - Kassereren ser udlæggene under Økonomi → Udlæg, overfører pengene manuelt (MobilePay/netbank) og bogfører derefter udlægget på en udgiftskonto. Kvitteringen bliver bilag på posteringen. Kassereren kan også afvise med en begrundelse. Medlemmet får besked i begge tilfælde, og kassereren får besked, når der kommer et nyt udlæg.

- **Afklares:** skal udlæg være aftalt på forhånd (fx med bestyrelsen eller den ansvarlige for et budget), og er der en frist for at indsende kvitteringer (fx 3 måneder eller inden regnskabsårets afslutning)?

- **Kerne:** kassererens egne udlæg skal godkendes af revisoren, før kassereren kan bogføre og udbetale dem. Revisoren får besked og kan godkende eller afvise under Økonomi → Udlæg. Ingen kan godkende eller afvise sine egne udlæg. (Besluttet 11. nov. 2026.)

- **Senere:** udbetaling af udlæg direkte fra systemet i stedet for manuelt i MobilePay/netbank. MobilePays udbetalingsfunktion kan kun sende penge tilbage til en betaling, medlemmet tidligere har lavet til klubben, og kræver en særskilt aftale, så den egner sig formentlig ikke til udlæg. Mere realistisk er en betalingsfil, som kassereren uploader i bankens netbank. Det skal undersøges med klubbens bank.

- **Afklares:** hvor længe gemmes medlemmers bankoplysninger fra udlæg? Kvitteringen er bilag og skal gemmes i 5 år efter bogføringsloven, men kontonummeret kunne slettes, når udlægget er udbetalt.

- **Kerne:** rettelser sker ved en ny postering, der udligner den gamle, og ikke ved at slette. Alt har dato, og hvem der indtastede det.

- **Kerne:** bankafstemning: kassereren kan uploade kontoudtog (CSV fra banken) og matche det mod posteringerne for at se, om noget mangler eller afviger. Alle CSV-formater kan bruges: tegnsæt (UTF-8 eller Windows) og skilletegn (semikolon, komma, tabulator) genkendes, og efter upload vises de første linjer, så man vælger, hvilke kolonner der er dato, tekst og beløb (systemet gætter ud fra overskrifterne). Ekstra kolonner som saldo og status ignoreres, og linjer uden gyldig dato eller beløb springes over.

**Overblik og kontrol**

- **Kerne:** aktuel saldo og resultat (indtægter minus udgifter) for regnskabsåret, fordelt på kategorier.

- **Kerne:** budget pr. kategori og sammenligning af budget og faktisk resultat, så bestyrelsen kan se, om klubben holder budgettet.

- **Kerne:** årsregnskab til generalforsamlingen: indtægter og udgifter, balance (hvad klubben ejer og skylder), noter.

- **Kerne:** revisor får læseadgang til alle posteringer, bilag og ændringslog, uden at kunne ændre.

- **Senere:** to-trins-godkendelse af større udgifter (fx over et beløb bestyrelsen fastslår kræver to underskrifter).

- **Senere:** gentagne udgifter (forsikring, hjemmeside) oprettes én gang.

- **Senere:** Registrering af kommunale tilskud og tilskud fra forbund samt de medlemsdata, de kræver.


- **Afklares:** skal bogføringen ske i klubsystemet, eller i et eksternt regnskabsprogram (fx Dinero eller e-conomic), som klubsystemet sender betalingerne til? Klubsystemet fører et enkelt indtægts- og udgiftsregnskab og kan ikke moms, løn eller dobbelt bogholderi. Se [Oekonomi.md](Oekonomi.md) for hvad økonomidelen kan og ikke kan, og hvornår et regnskabsprogram er tilrådeligt eller nødvendigt.

- **Afklares:** har klubben (eller forventer den) momspligtigt salg eller lønnede trænere/honorarer? Så er et regnskabsprogram sandsynligvis nødvendigt.

**Emner bestyrelsen bør afklare med en revisor eller fagperson**

- Hvilke dokumentations- og opbevaringskrav der gælder for bilag.


## Rapporter og eksport

| Rapport | Til hvem | Prioritet |
| - | - | - |
| Medlemsliste med type, status og betalingsstatus | Bestyrelse, kasserer | Kerne |
| Deltagerliste pr. aktivitet (til træner på dagen) | Trænere | Kerne |
| Aktivitetsoversigt: antal aktiviteter, deltagere, fremmøde pr. kategori | Bestyrelse | Kerne |
| Regnskab: resultat pr. kategori, budget mod faktisk, årsregnskab | Kasserer, bestyrelse, revisor | Kerne |
| Ubetalt kontingent og forfaldne betalinger | Kasserer | Kerne |
| Medlemsudvikling over tid (tilmeldte, udmeldte, aktive) | Bestyrelse | Senere |
| Trænerbelastning: antal aktiviteter pr. træner | Bestyrelse | Senere |
| Medlemsliste til tilskud/forbund | Kasserer, formand | Afklares |

- **Kerne:** alle lister kan eksporteres til regneark (CSV/Excel), og regnskabet kan udskrives eller gemmes som PDF til generalforsamlingen.

- **Senere:** enkelt overblik ("dashboard") for bestyrelsen med de vigtigste tal.


## Persondata, sikkerhed og drift

Systemet gemmer navne, adresser, fødselsdatoer og børns oplysninger, så foreningen er omfattet af databeskyttelsesreglerne (GDPR). Det bør bestyrelsen have med fra start, ikke bygge på bagefter.

- **Kerne:** login med e-mail og adgangskode, med mulighed for at nulstille selv. For kasserer og bestyrelse anbefales to-trins-login.
- **Kerne:** **Glemt adgangskode?** på login-siden sender et link på mail, hvor man vælger en ny adgangskode (mindst 8 tegn). Linket virker i 60 minutter og kun én gang. Svaret er det samme, uanset om e-mailen findes, så siden ikke afslører, hvem der er medlem. Under **Profil → Oplysninger** kan man skifte adgangskode med den nuværende. I begge tilfælde logges andre enheder ud, og ændringen skrives i ændringsloggen (uden selve adgangskoden). Demokontoernes adgangskode kan ikke ændres.
- **Afklares:** hvilken mailudbyder skal klubsystemet sende mails gennem (fx Simply, Brevo, Mailgun eller klubbens eget domæne), og fra hvilken afsenderadresse? I proof of concept sendes mails ikke ud, men skrives kun i serverens log, så "Glemt adgangskode" og beskeder på mail virker først, når det er sat op. Udbyderen skal med i databehandleraftalen.

- **Kerne:** rettigheder efter rolle (se rolleafsnittet). Medlemmer ser kun egne oplysninger og andres navne på deltagerlister.

- **Kerne:** samtykke ved oprettelse: hvad dataene bruges til, og at forælder giver samtykke for børn.

- **Kerne:** medlemmer kan se, rette og få hentet deres egne data.

- **Kerne:** regler for sletning: udmeldte medlemmers oplysninger fjernes eller anonymiseres efter en fastsat frist, men regnskabsbilag gemmes så længe, som reglerne kræver.

- **Kerne:** medlemmer kan selv melde sig ud og få slettet deres data – både i appen og på weben. Apple kræver, at en konto oprettet i appen kan slettes i appen. Da konto og medlemskab er det samme, betyder det udmeldelse plus sletning/anonymisering af persondata; regninger og betalinger bevares i den lovpligtige periode.

- **Afklares:** én samlet knap ("Meld dig ud og slet mine data") eller to ("Meld dig ud" med data gemt en periode, og "Slet mine data")?

- **Afklares:** hvad sker der med børn og partner, når husstandens betaler melder sig ud? Hvad med refusion af kontingent midt i sæsonen og ubetalte regninger? Skal opslag og beskeder slettes eller stå som "Tidligere medlem"?

- **Kerne:** ændringslog over, hvem der har gjort hvad og hvornår. Under **Økonomi → Ændringslog** vises kun det, der vedrører regnskabet (posteringer, betalinger, regninger og køb, udlæg, budget og priser), så kasserer og revisor kan følge bogføringen. Den fulde log med alle handlinger (medlemmer, roller og rettigheder, aktiviteter, opslag, udstyr m.m.) ligger under **System → Ændringslog** og kan som standard kun ses af administrator (rettigheden "Se den fulde ændringslog"). Hvert medlems egen historik vises stadig på medlemssiden.

- **Kerne:** automatisk sikkerhedskopi og en plan for, hvem der kan genskabe systemet.

- **Kerne:** backup opdelt pr. område med hver sin opbevaringstid: regnskab og bilag (længst), medlemsdata (efter slettereglerne) og opslag, billeder og beskeder (kortest). Data ligger fortsat i én database – opdelingen sker i backuppen.

- **Kerne:** krypteret kopi af backuppen uden for serveren, og en gendannelsestest mindst én gang om året.

- **Kerne:** begrænsede databaserettigheder. Appens databasebruger kan oprette posteringer og logposter, men ikke rette eller slette dem, så regnskab og ændringslog ikke kan manipuleres, selv hvis appen kompromitteres. Ændringer af databasens struktur køres med en separat bruger, som appen ikke kender. (Opdeling i flere databaser frarådes: data hænger sammen – en betaling skal på én gang markere regningen betalt, bogføre og aktivere medlemmet – og appen skulle alligevel kende alle adgangskoder.)

- **Kerne:** billeder på opslagstavlen kun med samtykke fra de afbildede (se Opslagstavle).

- **Senere:** video fra aktiviteter, kun med samtykke fra de afbildede.

- **Afklares:** hvor længe skal backup gemmes for hvert område? Forslag: regnskab og bilag 5 år efter regnskabsårets udløb (bogføringslovens frist – bekræft med revisor), medlemsdata efter slettereglerne, opslag/billeder/beskeder fx 3 måneder.

- **Kerne:** driften varetages af et eksternt firma efter kontrakt med klubben. Klubben er dataansvarlig og firmaet databehandler, så der skal være en databehandleraftale (GDPR art. 28) om bl.a. sikkerhed, backup, underleverandører (VPS-udbyder, GitHub) og data ved ophør.

- **Afklares:** hvem er "dataansvarlig" i foreningen, og hvor længe skal medlemsdata gemmes? Hvor skal systemet køre (egen server eller hosting), og hvem har ansvar for drift og opdateringer?

- **Afklares:** omfatter udbyderens daglige serverbackup hele disken (inkl. databasedumps i `/var/backups/klub`), og hvor længe gemmes backupperne? Hvem i klubben har adgang til serveren og til koden på GitHub, hvis den nuværende udvikler ikke er til rådighed?

- **Afklares:** bestyrelsen bør ikke gemme CPR-numre i systemet; kommuner og forbund kan dog kræve alder eller fødselsdato i forbindelse med tilskud.

**Brugslog (forbedring af systemet).** Systemet logger pseudonymt, hvordan det bruges: sideskift, fejl (valideringsfejl, "ingen adgang", serverfejl) og senere udvalgte forløb (fx tilmelding startet/gennemført). Der gemmes ingen navne, bruger-id'er eller det, brugeren har skrevet – kun ruteskabelon, rolle, platform (web/app), feltnavne og systemets fejltekst. Pseudonymet skifter hver måned, og loggen slettes efter 90 dage. Formålet er at finde steder, hvor medlemmer går i stå, evt. med hjælp fra en AI, der læser en ugentlig sammenfatning. Navne, e-mails, telefonnumre og indtastede værdier fjernes også fra fejlteksterne, før de gemmes. Systemet registrerer, hvor langt man kommer i de vigtigste forløb (indmeldelse, betaling, tilmelding, booking af udstyr, udlæg, køb af medlemskab og tilkøb, klippekort og prøvetræning). Hver mandag laves en sammenfatning med tragte, fejl, opgivne forløb og sider, man straks går tilbage fra (`php artisan usage:summary`). Den gemmes på serveren i 90 dage.
- **Afklares:** skal brugsloggen nævnes i privatlivspolitikken (anbefales), og skal medlemmer kunne fravælge den?
- **Afklares:** er 90 dage passende opbevaringstid?
- **Afklares:** må den sammenfattede (pseudonyme) log sendes til en AI-tjeneste uden for EU, fx Anthropic eller Google?
- **Kerne (afprøves):** **Hjælp** findes i menuen (computer), under Profil (mobil) og som **?** ved overskrifterne. Hjælpen viser hjælpeteksten (`resources/help/hjaelp.md`) til den side, man står på, og kan søges i. Brugsloggen registrerer, hvilke emner der åbnes og læses, og fra hvilke sider der søges uden resultat (søgeordet gemmes ikke), så hjælpeteksten kan forbedres. (AI-funktionen "Spørg" blev afprøvet og fjernet 15. nov. 2026.)
- **Afklares:** hvem skriver og vedligeholder hjælpeteksten?


## Offentlig hjemmeside

Klubbens hjemmeside ligger i klubsystemet og henter kalender og priser derfra, så de kun skal vedligeholdes ét sted. Siderne (Forside, Priser og medlemskab, Kalender, Så meget AlÅha, Kontakt) er bygget af faste blokke, så indholdet kan rettes uden at ødelægge visningen på mobil og pc. Kalender-scriptet kan stadig sættes ind på en anden hjemmeside (fx Squarespace).

- **Kerne:** "Log ind" i menuen (bliver til "Klubsystem", når man er logget ind) og "Meld mig ind!" går til indmeldelsen.
- **Kerne:** kalenderen viser kommende aktiviteter, som er markeret "Vis i kalenderen på hjemmesiden" (fluebenet sættes, når aktiviteten oprettes eller rettes; standard er nej). Åbne tilbud til ikke-medlemmer får knappen "Book plads", aktiviteter med klippekort "Tilmeld med klippekort" og øvrige "Log ind og tilmeld dig".
- **Kerne:** prislisten (kontingenter, udstyrsleje og tilkøb, tilbud til ikke-medlemmer) dannes ud fra pakkerne under Medlemskaber og tilkøb. Kursuspriser i teksten kan følge en pakke.
- **Kerne:** bloktyper: billede i fuld bredde med overskrift (forsiden og Priser fylder hele skærmen, og knappen ruller til næste blok), én eller to kolonner med billeder, tekst og knapper, orange priskort med billedet til venstre, spørgsmål og svar, kalender. Menu og bund ligger fast.
- **Kerne:** knapper peger på sider, indmeldelse, tilbud eller aktiviteter i systemet – ikke på adresser, man skriver selv. Et tilbud eller en aktivitet, der ikke længere findes eller er overstået, giver ingen knap.
- **Kerne:** kortet på Kontakt hentes først fra Google Maps, når man klikker (ingen cookies fra Google før).
- **Kerne:** editor under menupunktet Hjemmeside (kun på weben, ikke i appen) med rettigheden "Redigere hjemmesiden" (som standard kun administratoren; admin giver den til enkelte personer under Rettigheder). Man klikker på en blok i forhåndsvisningen (mobil eller computer) og retter billede, tekst og knappens mål (valgt fra en liste), kan fjerne billedet, så teksten fylder hele bredden, skjule og tilføje blokke, fortryde og selv udgive. Billeder kan uploades og bliver skaleret og renset for metadata; en beskrivelse af billedet er påkrævet. Hver udgivelse gemmes i historikken (de seneste 50).
- **Kerne:** kun administratoren kan ændre layout (en eller to kolonner, bredder, baggrund), slette blokke og rette siden Kalender. Det kontrolleres også på serveren.
- **Senere:** admin kan selv definere nye layouts (fx to kolonner på 20/80 eller andre bredder end de faste valg) og gøre dem til skabeloner under "Tilføj blok", så redaktørerne kan bruge dem. Redaktørerne kan kun vælge mellem de godkendte layouts. Vent til det viser sig, hvilke layouts der bliver brug for.
- **Senere:** kalender som abonnement (iCal/CalDAV, fx via en Radicale-server).
- **Afklares:** Windsurf introkursus (499 kr.) og begynderkursus (1.199 kr.) findes kun som tekst på hjemmesiden. Skal de oprettes som tilbud i systemet, så de kan bookes og betales? SUP-kurset koster 499 kr. på siden, men 500 kr. i systemet.
- **Afklares:** nyhedsbrevsformularen på forsiden virkede ikke og er erstattet af en "Meld dig ind"-knap. Skal tilmeldinger til et nyhedsbrev gemmes i klubsystemet (fx som interesseliste)?
- **Afklares:** kontaktformularerne på Kontakt (windsurf/wingfoil og SUP) virkede ikke uden for Squarespace; nu står kun overskrifterne. Skal der være en kontaktformular i klubsystemet, eller en mail/et telefonnummer i hver boks?

## Klubbens design

Klubben kan lave egne farvetemaer uden teknisk hjælp og uden at ødelægge, hvordan siderne virker på mobil og pc.

- **Kerne:** alle temaer følger SurfHorsens' designguide: kun guidens 12 farver (9 primære, 3 sekundære) og lyse toninger af dem. Skriften er Futura, og hvor den ikke findes, Jost, der er tegnet efter Futura. Der er også en udgave med Arial. Lomon Milk (statements) må kun bruges af designstudiet og bruges ikke. Paletten har ingen hvid eller sort, så teksten er grå eller creme (undtagelse: den næsten sorte baggrund i mørk udgave, se nedenfor). Statusfarverne (fejl, advarsel, OK) er toninger af pink, orange og petrol. Aktivitetskategorier kan også kun få paletfarver.
- **Kerne:** under Farvetema vælger man tre ting hver for sig: farvetemaet (SurfHorsens, Sand, Hav, Mint, Solnedgang eller et af klubbens egne; Sand bruger baggrunden fra surfhorsens.dk, som ikke står i designguiden), Lys, Mørk eller Automatisk (følger telefonen/computeren) og *Brug letlæselig skrifttype* (Arial i brødtekst og Futura/Jost i overskrifter og knapper). Uden valg: SurfHorsens, Automatisk. De indbyggede temaer kan ikke rettes. Under System → Design åbner man en kopi af et af dem eller retter et af klubbens egne temaer.
- **Kerne:** et eget tema har navn, 7 farver i en lys og en mørk udgave (efter valget Lys, Mørk eller Automatisk), runde hjørner (skriften er altid klubbens; medlemmerne kan selv vælge letlæselig skrifttype). Farverne vælges ved at trykke på dem, og man kan kun vælge designguidens farver og lyse toninger af dem. Kanter, dæmpet tekst og tekstfarven på knapper og i menuen beregnes automatisk. Layout og logo kan ikke ændres.
- **Kerne:** **Gem** og **Gem som…** (nyt navn, det gamle tema bevares). Status er *Under udvikling* (kun dem, der må rette design, kan vælge det under Farvetema) eller *Tilgængeligt for medlemmer*. Et tema kan slettes. Medlemmer med det valgt får så Automatisk.
- **Kerne:** forhåndsvisning af de rigtige sider på mobil og computer, hvor intet kan gemmes. Siden advarer, hvis tekst og baggrund giver for lidt kontrast (WCAG AA), og man skal bekræfte, hvis temaet gøres tilgængeligt alligevel. Oprettelse, ændring og sletning står i ændringsloggen. Kræver rettigheden "Lave og rette farvetemaer" (standard: administrator).
- **Senere:** større ændringer (fx en ny forside) tegnes som forslag i Figma eller Penpot og bygges ind af udvikleren.
- **Afklares:** MobilePay-knappen bruger MobilePays egen blå farve, og hjemmesiden (/hjemmeside) bruger stadig de gamle farver og Poppins. Skal de også følge designguiden?
- **Kerne:** mørk udgave af de fem indbyggede temaer har næsten sort baggrund (besluttet 24/11-2026): mørk grå (`#1f1f1e`), i SurfHorsens og Sand mørk lilla (`#262227`). Menuen er guidens grå eller lilla. Mod den mørke baggrund kan paletfarverne bruges rene i overskrifter, links og knapper. Egne temaer har stadig grå mørk udgave med deres egne farver.
- **Afklares:** næsten sort baggrund bryder designguidens regel om ingen sort. Skal designeren spørges? Skal egne temaer også kunne få næsten sort baggrund?
- **Afklares:** hvem i klubben skal have lov til at lave temaer? Skal klubben kunne vælge et af sine egne temaer som standard i stedet for SurfHorsens?

## Forslag til faseopdeling

Et system med alt på én gang er stort at bygge og svagt at teste. Forslaget er at tage det i tre træk, så klubben kan bruge det efter første fase:

1. **Medlemmer og aktiviteter:** kartotek, roller, oprettelse af aktiviteter med kategorier og trænere, tilmelding, historik, notifikationer, trænerportal, tilgængelighed og opslagstavle. Da indmeldelse nu kræver betaling, skal online betaling af kontingent med i fase 1.

2. **Kontingent og betaling:** medlemstyper, kontingentopkrævning, online betaling, produktkatalog (leje og opbevaring), betaling for aktiviteter.

3. **Regnskab og rapporter:** kassererens indtastning, kontoplan, bilag, bankafstemning, budget, årsregnskab, revisoradgang, eksport.

Regnskab kommer sidst, fordi det bygger på de betalinger, der er kommet i fase 2.

Punkterne markeret **Senere** ovenfor lander efter fase 3 eller spædes ind undervejs efter behov.

