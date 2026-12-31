<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-da-mobile.png"><img src="../assets/nyx/banner-da.png" width="1400" alt="SubNyx — Oversæt undertekster med AI"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <a href="README.id.md" lang="id">Bahasa Indonesia</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.vi.md" lang="vi">Tiếng Việt</a> · <a href="README.pt-BR.md" lang="pt-BR">Português do Brasil</a> · <strong>Dansk</strong> · <a href="README.es.md" lang="es">Español</a> · <a href="README.it.md" lang="it">Italiano</a></p>

**[Hent SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Installation](#install) · [Funktioner](#features) · [Se Direkte gennemgang](#live-review) · [Sådan virker det](#how-a-subtitle-becomes-a-translation) · [Vejledning til AI-agenter](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Oversæt undertekster med AI

**Oversæt undertekster til film, serier og anime på Windows, macOS og Linux.** SubNyx er gratis med åben kildekode. Start med en SRT-, ASS- eller WebVTT-fil, et undertekstspor i en video eller en hel sæson.

Smart kontekst giver oversætteren replikkerne omkring den aktuelle linje. Genbrug [personlisten og godkendte termer](#how-do-i-keep-character-names-consistent-across-a-season) fra afsnit til afsnit. SubNyx bevarer tidskoder, typografi og [skiltenes placering](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). Finder du en fejl under afspilningen? Ret den straks med [direkte gennemgang](#live-review). [Onlinetjenester kan tage betaling for oversættelsen](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Funktioner

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-da-mobile.png"><img src="../assets/nyx/feature-map-da.png" width="1400" alt="SubNyx har 149 funktionsbeskrivelser i 17 grupper, fra kontekst og personer til gennemgang, gendannelse og automatisering."></picture></p>

- **Handling** · [Resumé af serien](#give-the-translator-the-story-behind-the-dialogue) · [Smart kontekst](#how-smart-context-works) · [NFO-metadata](#read-a-synopsis-from-a-local-media-file) · [Løbende resumé](#carry-the-story-across-batches)
- **På tværs af afsnit** · [Personer og aliaser](#cast-lists-and-speaker-labels) · [Seriehukommelse](#how-do-i-keep-character-names-consistent-across-a-season) · [Sæsontjek](#check-a-season-for-inconsistencies)
- **På skærmen** · [Direkte gennemgang](#live-review) · [Tidskoder](#how-a-subtitle-becomes-a-translation) · [Placering af skilte](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [Tekstgenkendelse](#choose-a-track-and-read-picture-subtitles)
- **Kvalitet** · [Fire forudindstillinger](#fast-balanced-refined-and-best-quality) · [Sammenlign oversættere](#compare-translators-and-choose-backups) · [Gendan manglende replikker](#when-a-reply-skips-a-line)

Fold afsnittene ud for at se **149 funktionsbeskrivelser** i **17 grupper**. Følg linkene til vejledningerne.

<details>
<summary><strong>Kontekst, personer og seriehukommelse · 35</strong></summary>

**Kontekst og talere**

- **[Mængden af dialog](#how-smart-context-works)** · Nærkontekst tilføjer op til tre undertekster på hver side. Fuld udvider Smart, hvis der er plads. Ingen tillader stadig noter, termer og oplysninger om talerne.
- **[Plads til kontekst](#how-smart-context-works)** · Afsæt omtrent 100–20.000 tokens pr. anmodning. Matchende termer kommer først. Se, hvor mange tidligere oversættelser der kom med eller blev udeladt.
- **[Talernes navne](#cast-lists-and-speaker-labels)** · SubNyx læser feltet Name eller Actor i ASS og SSA samt stemmemærker i WebVTT.
- **[Kendte talere i SRT](#cast-lists-and-speaker-labels)** · Angiv, hvilke navne i kantede parenteser der skal udskilles først i replikker med én taler. Et tomt felt bevarer dem i teksten.
- **[Talerskift](#who-speaks-and-who-is-listening)** · SubNyx tæller linjer med en indledende streg, så kompatible modeller kender det mulige antal replikker i én undertekst.
- **[Hvem tales der til?](#who-speaks-and-who-is-listening)** · Ved visse svar fra engelsk til arabisk kan et talerskift og en titel brugt i direkte tiltale pege på modtageren.

**Personer og projekter**

- **[Opret en personliste lokalt](#build-a-cast-list-from-subtitles)** · Find gentagne navne med stort begyndelsesbogstav i en undertekstfil. Køn er ukendt, indtil du angiver det.
- **[AI-forslag til personlisten](#build-a-cast-list-from-subtitles)** · Sæt en udgiftsgrænse, og tillad, at SubNyx sender udvalgte linjer til OpenRouter for at foreslå køn. Tjek forslagene før brug.
- **[Se ændringer på forhånd](#cast-lists-and-speaker-labels)** · Tjek tilføjelser, rettelser, fjernelser og aliaser delt af flere personer, før du erstatter projektets liste.
- **[Køn i den enkelte replik](#cast-lists-and-speaker-labels)** · For understøttede målsprog kan et genkendt navn eller alias oplyse modellen om kønnet på den, der taler eller omtales.
- **[Personer i scenen](#cast-lists-and-speaker-labels)** · Medtag kendte personer, der taler eller nævnes i gruppen eller i de to undertekster på hver side.
- **[Flytbare serieprojekter](#keep-a-series-consistent)** · Gem termer, noter og afsnitshistorik i en `.nyx-project`-mappe. Skift sprog, stil eller output for én opgave uden at ændre projektets standarder.
- **[Projektmapper](#manage-and-recover-a-project)** · Kopiér, flyt, arkivér eller gendan et projekt. Markering som slettet lader medier og oversættelser ligge.
- **[Projekttjek og gendannelse](#manage-and-recover-a-project)** · Project Doctor finder manglende filer og skadede databaser. SubNyx kan gendanne ulæselige indstillinger, personlister og ordlister fra gyldige sikkerhedskopier.

**Ordlister og terminologi**

- **[Foretrukne oversættelser](#glossary-series-memory-and-translation-memory)** · Tilknyt en JSON-ordliste, eller godkend projekttermer for at vejlede oversætteren og finde manglende udtryk under gennemgangen.
- **[Lokal søgning](#glossary-series-memory-and-translation-memory)** · Find gentagne navne og ord i én fil med antal forekomster og eksempler på undertekst-id’er.
- **[AI-forslag til ordlisten](#glossary-series-memory-and-translation-memory)** · Bestil en analyse pr. målsprog, eller lad kompatible modeller foreslå termer under oversættelsen. Det sidste kræver ekstra outputtokens uden en ny anmodning. I 0.22.0 venter forslagene på dit tjek efter opgaven og påvirker ikke senere grupper.
- **[Betydning i en scene](#choose-where-a-term-applies)** · Skifter et ord betydning, kan du i JSON-ordlisten begrænse en oversættelse til et undertekstinterval i en bestemt fil og et bestemt målsprog.
- **[Regionale termer](#choose-where-a-term-applies)** · Vælg ordlyd pr. sprogpar. Inden for samme område har en matchende regional post forrang for en generel.
- **[Stavemåder og store bogstaver](#choose-where-a-term-applies)** · Saml aliaser under én godkendt oversættelse, og find modstridende godkendelser. Skriv navne med stort for at undgå match med almindelige ord skrevet med småt.
- **[Projektets termer](#choose-where-a-term-applies)** · Søg i ordliste og hukommelse efter tekst eller status. Ret oversættelser og noter, og godkend, afvis eller slet poster.
- **[Flet poster](#choose-where-a-term-applies)** · Flet kompatible poster uden aliaser. Bevar den først valgte oversættelse, alle noter og den højeste sikkerhedsscore.
- **[Udveksl ordlister og hukommelser](#choose-where-a-term-applies)** · Eksportér projektposter som CSV, JSON eller TMX. Se importen på forhånd, og spring konflikter over eller erstat poster.

**Oversættelseshukommelse og sæsontjek**

- **[Genbrug af godkendt dialog](#reuse-a-line-or-compare-similar-wording)** · SubNyx kan automatisk genbruge en godkendt oversættelse, når normaliseret kildetekst, sprogpar og kontekst stemmer.
- **[Gentagelser i en scene](#reuse-a-line-or-compare-similar-wording)** · SubNyx kan nøjes med at oversætte en gentaget replik én gang, når dialogen omkring den, talerne og andre spor er ens.
- **[Lignende sætninger](#reuse-a-line-or-compare-similar-wording)** · Tjek graden af lighed og forskelle i tal, store bogstaver og engelske nægtelser, før du kopierer en godkendt oversættelse.
- **[Lokal hukommelse](#reuse-a-line-or-compare-similar-wording)** · Vælg en ny eller eksisterende SQLite-fil. Gennemgå de forslag, SubNyx gemmer, før du godkender dem til genbrug.
- **[Ret en gemt oversættelse](#reuse-a-line-or-compare-similar-wording)** · Retter du oversættelsen, bevares konteksten. Ændrer du kilden eller sprogparret, kan posten kun bruges som forslag.
- **[Hurtigere søgning](#reuse-a-line-or-compare-similar-wording)** · Opret eller opdatér et lokalt indeks til store hukommelser uden at ændre godkendte poster.
- **[Sæsonordliste](#check-a-season-for-inconsistencies)** · Vælg, hvor mange afsnit navne og udtryk mindst skal gå igen i. Oversæt udvalgte termer, og gem dem i seriehukommelsen eller eksportér udkastet som JSON.
- **[Særlige valg for ét afsnit](#how-do-i-keep-character-names-consistent-across-a-season)** · Vælg en anden hukommelsesfil, eller giv opgavens ordliste forrang for tilsvarende serietermer.
- **[Opdatér seriens personer](#how-do-i-keep-character-names-consistent-across-a-season)** · Se antal nye og ændrede navne før sammenfletning med projektlisten. Importér eller eksportér som JSON eller CSV.
- **[Seriens ordliste](#how-do-i-keep-character-names-consistent-across-a-season)** · Se antal nye og ændrede termer før import, eller eksportér godkendte termer pr. sprogpar som JSON.
- **[Ældre serietermer](#how-do-i-keep-character-names-consistent-across-a-season)** · Kopiér termer uden sprogangivelse til et sprogpar, og bevar dets godkendelser.
- **[Sæsonadvarsler](#check-a-season-for-inconsistencies)** · Søg på afsnit, undertekst eller ordlyd. Godkend en variant, afvis advarslen eller ret en kopi, når SubNyx har tjekket, at filerne er uændrede.

</details>

<details>
<summary><strong>Filer, formatering og oversættelsestjenester · 40</strong></summary>

**Filer, spor i video og OCR**

- **[Kontrol af input](#start-with-a-file-or-a-season)** · SubNyx markerer ødelagte tegn og uvedkommende tekst og stopper før oversættelsen ved ugyldige tidsintervaller.
- **[Tegnkodning](#choose-a-track-and-read-picture-subtitles)** · Sammenlign op til tre prøver af ulæselig tekst, før du vælger kodning, fx Windows-1256 til arabisk.
- **[Kildesprog](#start-with-a-file-or-a-season)** · Sammenlign sporenes sprogmærker med lokale dialogprøver, og ret et forkert gæt.
- **[Find dialogsporet](#choose-a-track-and-read-picture-subtitles)** · Se, hvorfor SubNyx foretrækker fuld dialog frem for skilte. Tjek sprog og formater, eller vælg spornummer.
- **[Tekst i MP4 og MOV](#protect-existing-subtitles)** · Udtræk en SRT med tidskoder fra et `mov_text`-spor uden at ændre videoen.
- **[OCR af svære billeder](#choose-a-track-and-read-picture-subtitles)** · Vælg mellem 13 sprog og skriftsystemer, bl.a. arabisk og begge kinesiske skrifter. SubNyx kan prøve igen med ændret kontrast og layout.
- **[Tjek OCR mod billedet](#choose-a-track-and-read-picture-subtitles)** · Hop til usikre læsninger under afspilningen. Sammenlign med originalbilledet, og udfyld tomme linjer eller manglende sluttider i SRT.
- **[Genbrug genkendt tekst](#choose-a-track-and-read-picture-subtitles)** · SubNyx gemmer OCR-resultater separat til andre oversættelser.

**Sæsoner, sprog og output**

- **[Én kilde pr. afsnit](#folder-filters-and-multilingual-output)** · Scan undermapper, også TS og M2TS. Tjek hvert afsnits spor eller undertekstfil, og vælg dem, der er klar.
- **[Spring oversatte afsnit over](#folder-filters-and-multilingual-output)** · Spring kun bekræftede SubNyx-filer eller alle gyldige match over, eller oversæt igen.
- **[Flere målsprog](#folder-filters-and-multilingual-output)** · Hvert sprog får sin egen oversættelse og fil, også understøttede sprogkoder uden for menuen.
- **[Tosprogede undertekster](#folder-filters-and-multilingual-output)** · Vis originalen over oversættelsen i samme fil uden en ekstra anmodning.
- **[Undgå overskrivning](#protect-existing-subtitles)** · Er filnavnet for sproget optaget, gemmes en nummereret kopi ved siden af den urørte kilde.

**Formatering, navne og sprog**

- **[Mærker og linjeskift](#how-subnyx-protects-subtitle-formatting)** · SubNyx indsætter midlertidige markører for beskyttede mærker og linjeskift og tjekker rækkefølgen ved gendannelse af hver undertekst.
- **[WebVTT-struktur](#how-subnyx-protects-subtitle-formatting)** · Oversæt synlig tekst, og bevar id’er, tidsindstillinger, stemmemærker, stilblokke og noter.
- **[ASS-tegninger](#how-subnyx-protects-subtitle-formatting)** · SubNyx bevarer vektortegninger. Blander en hændelse tegnekommandoer og dialog, springes den over med en advarsel.
- **[Fremhævelse i teksten](#italics-and-other-inline-styles)** · Som standard fjernes fed, kursiv, understregning og gennemstregning, hvor det er sikkert. Bevar dem, eller lad SubNyx vælge ud fra skriftsystemet.
- **[Placér fremhævelsen](#italics-and-other-inline-styles)** · Kompatible modeller kan oversætte egnede sætninger som en helhed. SubNyx genskaber fremhævelsen, hvis den oversatte vending kan identificeres entydigt.
- **[Personnavne](#names-text-direction-and-credits)** · Sæt godkendte eller AI-genkendte navne i anførselstegn eller parentes, eller lad dem stå frit. Kompatible modeller bruger normalt parenteser, direkte maskinoversættelse ingen tegn.
- **[Tone og tiltale](#tone-formality-and-arabic-agreement)** · Vælg Naturlig, Formel, Anime eller Ordret. Hvor det understøttes, vælg formel eller uformel tiltale, eller lad modellen vurdere scenen.
- **[Sprogprofiler](#tone-formality-and-arabic-agreement)** · Brug automatisk vejledning til arabisk, tysk, fransk, spansk, russisk eller hebraisk, eller vælg Universal.
- **[Køn på arabisk](#tone-formality-and-arabic-agreement)** · Fra engelsk til arabisk kan kompatible modeller bruge konteksten, tjekke tvivlstilfælde igen eller foretrække hankøn ved usikkerhed.
- **[Højre mod venstre](#names-text-direction-and-credits)** · SubNyx fjerner tvungen tekstretning, bevarer tegn til styring af sammenbinding og tilføjer retningsmærker. Kompatible ASS-afspillere kan vælge retning pr. linje.
- **[Tegnsætning på arabisk, persisk og urdu](#names-text-direction-and-credits)** · SubNyx tilpasser tegnsætningen og bevarer talseparatorer og rent engelske linjer.
- **[Kreditering af SubNyx](#names-text-direction-and-credits)** · Tilføj dit navn under den faste SubNyx-tekst for én oversættelse.

**Oversættelsestjenester og modeller**

- **[AI og egne endepunkter](#choose-a-translation-service)** · Brug OpenAI, Gemini, OpenRouter eller en kompatibel server. Se tilgængelige modeller til oversættelse og gennemgang, hvor det understøttes.
- **[Direkte oversættelse](#choose-a-translation-service)** · Tilslut DeepL, Google Cloud Translation, Azure eller LibreTranslate. Sprog og kontekstvalg varierer.
- **[Online uden nøgle](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Brug uofficiel Google Translate med MyMemory som reserve, hvor det er muligt, eller vælg én bestemt tjeneste.
- **[Offline](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Brug et installeret Argos-sprogpar, Ollama eller en lokal server. Tjek, at eventuelle korrekturlæsere og reserver også kører lokalt.
- **[Agentsession](#use-subnyx-with-an-ai-agent)** · En aktiv session i Codex, Hermes eller Claude Code oversætter grupper med sin egen kvote. SubNyx tjekker og genskaber filen.
- **[Tjek før et helt afsnit](#check-a-provider-before-translating)** · Skeln mellem gemte valg, aktuel forbindelse og tidligere oversættelsestest. En valgfri prøve på tre undertekster kan bruge kvote.
- **[Opbevaring af nøgler](#check-a-provider-before-translating)** · Behold nøglen i én session, eller gem den i systemets nøglelager, hvis det findes.
- **[Værter på OpenRouter](#check-a-provider-before-translating)** · Angiv rækkefølge, tillad eller blokér værtsskift, og prioritér pris, svartid eller outputhastighed.
- **[Ræsonnement](#check-a-provider-before-translating)** · Vælg niveau for understøttede OpenRouter-modeller, og regn med ekstra tid og tokens.

**Pris, privatliv og hastighed**

- **[Modtagere](#estimate-costs-and-see-what-leaves-your-computer)** · Se for hvert målsprog, hvem der kan få dialog, noter, personoplysninger om figurerne, metadata og udkast.
- **[Lokalt overslag](#estimate-costs-and-see-what-leaves-your-computer)** · Se grupper, anmodninger og tokens før afsendelse, også for indlejrede tekstspor. Angiv manglende input- og outputpriser.
- **[Anslået og faktisk forbrug](#estimate-costs-and-see-what-leaves-your-computer)** · Sammenlign overslaget med oplyst forbrug, inklusive nye forsøg, reparationer og ekstra gennemgange, når tallene findes.
- **[Opdeling efter scene](#batch-size-scene-boundaries-and-speed)** · Del ved pauser, saml flere replikker pr. anmodning, eller brug faste grupper. Tidskoderne bevares.
- **[Samtidighed og tempo](#batch-size-scene-boundaries-and-speed)** · Indstil samtidige grupper pr. fil og ventetid mellem anmodninger. Kontekst og udbydervalg kan sænke grænsen.
- **[Tokengrænse for hele anmodningen](#limit-the-complete-request)** · Afsæt plads til instruktioner, kontekst, dialog, svar og en sikkerhedsmargin ved hvert kald.

</details>

<details>
<summary><strong>Direkte gennemgang, redigering og kvalitetstjek · 42</strong></summary>

**Direkte gennemgang**

- **[Sammenlign efter tid](#video-playback-and-track-matching)** · Klik på en af siderne i et tidsmatchet par for at sætte scenen på pause. Originalen er skrivebeskyttet. En streg viser usikre match.
- **[Find undertekstspor](#video-playback-and-track-matching)** · Se indlejrede spor og tilhørende filer ved videoen. Vis foretrukne sprog først, eller tilføj en anden fil.
- **[Stil og overlap](#video-playback-and-track-matching)** · Se ASS- og SSA-effekter med libass. Samtidige SRT- og WebVTT-linjer vises over hinanden som ren tekst med den nyeste fremhævet.
- **[Advarsler under afspilning](#follow-playback-or-jump-to-a-line)** · Gå gennem stil- og læsbarhedsadvarsler. Søgning, rulning og redigering sætter automatisk rulning på pause.
- **[Gendan kladder](#recover-a-review-draft)** · Åbn samme video og spor igen, vælg en passende kladde, og sammenlign markerede rettelser med originalen før godkendelse.
- **[Historik pr. spor](#apply-an-edit-and-save-a-copy)** · Gendan en original replik, eller fortryd og gentag ændringer pr. spor. Uden for tekstfelter bruges Ctrl+Z og Ctrl+Y.
- **[Gem gennemgåede kopier](#apply-an-edit-and-save-a-copy)** · Gem ét spor med Ctrl+S eller alle redigerede spor samlet. Originale undertekster og video forbliver uændrede.
- **[Afspilning i browseren](#video-playback-and-track-matching)** · Kan browseren ikke afspille videoen direkte, kan SubNyx lave en midlertidig lokal kopi. Du kan afbryde forberedelsen.

**Tekstredigering og stavning**

- **[Uden video](#review-two-files-without-video)** · Ret oversættelsen ved siden af originalen. Fold en undertekst ud for at se dialogen omkring den, talere og godkendte termer. Gem en kopi.
- **[Genbrug masserettelser](#fix-repeated-wording-and-check-spelling)** · Se erstatninger i rækkefølge på udvalgte linjer, filtrerede resultater eller hele filen. Fortryd samlet, eller gem op til 50 regler i JSON.
- **[Filtrér advarsler](#review-two-files-without-video)** · Søg på begge sider, og filtrér efter alvor eller læsbarhed. Afviste advarsler forbliver skjult ved uændret tekst.
- **[Læsehastighed og længde](#check-the-translation-before-delivery)** · Begge redigeringsværktøjer måler tegn pr. sekund, længste linje og linjetal mod dine grænser.
- **[Lokal stavekontrol](#fix-repeated-wording-and-check-spelling)** · Tjek op til 100 undertekster med den medfølgende amerikansk-engelske ordbog eller egen Hunspell-ordbog. Godkendte ord og fravalgte navne springes over.
- **[Ordformer](#fix-repeated-wording-and-check-spelling)** · For 12 kildesprog foreslår SubNyx mulige former af godkendte termer, som du kan tjekke.
- **[Godkend under redigering](#glossary-series-memory-and-translation-memory)** · Sammenlign foreslåede navne og termer med oversættelsen, og godkend eller afvis hvert forslag.
- **[Redigér mærker](#review-two-files-without-video)** · Brug Kun tekst til ASS-placering eller udtalehjælp med ruby. Direkte gennemgang beskytter skjult formatering under redigering.
- **[Selvstændig gennemgang](#review-two-files-without-video)** · Start det lokale redigeringsværktøj fra kommandolinjen med original, oversættelse og eventuelt en CSV med anmærkninger.

**Kvalitet og læsbarhed**

- **[Kontrollens niveau](#check-the-translation-before-delivery)** · Vælg Lempelig, Normal eller Professionel til lokale tjek uafhængigt af oversættelseskvaliteten.
- **[Tal og talerskift](#check-the-translation-before-delivery)** · Lokale tjek markerer ændrede tal, uparrede parenteser og mulige sammenlægninger af to personers replikker.
- **[Uoversatte passager](#check-the-translation-before-delivery)** · Find mulige rester af kildesproget og uventede skriftsystemer i oversættelsen.
- **[Uventede svar](#check-the-translation-before-delivery)** · SubNyx leder efter assistentkommentarer, fejlbeskeder, løs JSON og påfaldende ens oversættelser af forskellige replikker.
- **[Læsegrænser](#check-the-translation-before-delivery)** · Indstil læsehastighed, varighed og linjegrænser. Markér ujævne linjer og oversættelser, der er for lange i forhold til kilden.
- **[Fordel linjerne](#check-the-translation-before-delivery)** · SubNyx kan omfordele ord på to linjer, hvor det er sikkert, med samme tidskoder og stil.
- **[Forkerte linjeskift](#check-the-translation-before-delivery)** · SubNyx markerer tomme linjer eller linjer med kun tegnsætning og kan rette linjeskift i enkel SRT-dialog over to linjer.
- **[Netflix-tjek for arabisk](#check-arabic-dialogue-in-context)** · Markér overskredne læsegrænser og fejl i tegnsætning eller talerformat. Genkendte skilte, sange og titler udelades.
- **[Forkort arabisk dialog](#check-arabic-dialogue-in-context)** · Med Netflix-tjek for arabisk kan du bede om én kortere version pr. lang undertekst. SubNyx tjekker navne, tal, nægtelser og tiltale før accept.
- **[Arabiske navne og tiltale](#check-arabic-dialogue-in-context)** · Fra engelsk til arabisk finder lokale tjek mulige navneudeladelser og uoverensstemmelser i titler, køn og dualis uden at ændre kladden.
- **[Sidste kontrol](#how-subnyx-protects-subtitle-formatting)** · SubNyx tjekker tekst og struktur igen efter fx formatering af navne eller tilføjelse af kreditering.

**Rettelser og en ekstra vurdering**

- **[Målrettede rettelser](#choose-a-reviewer-or-check-an-existing-draft)** · Forfinet og Bedste kvalitet kan automatisk rette markerede linjer før lagring. Forsvinder beskyttede detaljer, beholdes kladden.
- **[Anden korrekturlæser](#choose-a-reviewer-or-check-an-existing-draft)** · Vælg en anden tjeneste eller model til målrettede rettelser. Afsendelse af original og kladde kræver dit udtrykkelige samtykke.
- **[Grænse for rettelser](#choose-a-reviewer-or-check-an-existing-draft)** · Begræns det samlede antal gennemgange af undertekster, også strengere gentjek. Forbruget huskes ved genoptagelse.
- **[Ekstra vurdering med Bedste kvalitet](#fast-balanced-refined-and-best-quality)** · Efter lagring sender den eksperimentelle funktion risikable undertekster til betalt gennemgang hos OpenRouter. Ved ukendt kildesprog sendes alle egnede undertekster.
- **[Fuld gennemgang](#fast-balanced-refined-and-best-quality)** · Få en betalt OpenRouter-vurdering af alle egnede undertekster med enhver forudindstilling. Bedste kvalitet giver én udvidet gennemgang.
- **[Model til ekstra vurdering](#fast-balanced-refined-and-best-quality)** · Vælg OpenRouter-model til Bedste kvalitet eller Fuld gennemgang. Til Bedste kvalitet kan du også indstille ræsonnement i konfigurationsfilen.
- **[Eksisterende kladde](#choose-a-reviewer-or-check-an-existing-draft)** · Send markerede undertekster, et interval eller alle egnede med omgivende kildedialog til betalt gennemgang hos OpenRouter.
- **[Budget til gennemgang](#choose-a-reviewer-or-check-an-existing-draft)** · Sæt grænser for anmodninger og anslåede tokens pr. filpar. Forbruget følger med mellem sessioner. Stop eventuelt efter det aktuelle kald.
- **[Blokeret gennemgang](#choose-a-reviewer-or-check-an-existing-draft)** · Gentjek et gemt svar lokalt, eller fjern en afvisning efter løsning af problemer med saldo, login eller kaldsgrænser. Teksten sendes ikke igen.
- **[Din egen agent](#decide-which-suggestions-to-keep)** · Kopiér op til ti originale undertekster med oversættelser til agenten, og indsæt dens JSON-svar i SubNyx til kontrol.
- **[Forslag under afspilning](#decide-which-suggestions-to-keep)** · Sæt på pause for at sammenligne med scenen, hop til næste uafklarede linje, eller se den godkendte kopi.
- **[Sammenhængende rettelser](#decide-which-suggestions-to-keep)** · Flyttes ord mellem undertekster, skal ændringerne accepteres eller afvises samlet for at undgå gentagelser eller udeladelser.
- **[Usikre forslag](#decide-which-suggestions-to-keep)** · Undersøg linjer, hvor korrekturlæseren ikke havde klart belæg for en fejl. SubNyx beholder kladden.
- **[Gem beslutninger](#decide-which-suggestions-to-keep)** · Læs hver begrundelse, og acceptér eller afvis rettelsen. Genåbn samme filer for at fortsætte, og gem accepterede ændringer i en separat undertekstfil.

</details>

<details>
<summary><strong>Gendannelse, automatisering og opsætning · 32</strong></summary>

**Svartjek, nye forsøg og reserveoversættere**

- **[Ukendte id’er](#when-a-reply-skips-a-line)** · SubNyx kan opdage et ukendt id før filen genskabes og undgå at fordele svar efter rækkefølge.
- **[Mislykket gruppe](#when-a-reply-skips-a-line)** · SubNyx kan forklare fejlen ved næste forsøg eller dele anmodningen. Uafklarede linjer kan beholde originalen med en advarsel.
- **[Automatisk nedbremsning](#when-a-job-goes-wrong)** · Ved kaldsbegrænsning hos en understøttet tjeneste venter SubNyx, sænker antallet af samtidige kald og hæver det gradvist efter vellykkede kald.
- **[Reserveoversættere](#compare-translators-and-choose-backups)** · Angiv reservernes rækkefølge, og se, hvem der faktisk fik dialogen, hvis den første tjeneste fejlede.

**Opgaver og gendannelse**

- **[Se kladden](#job-history-reports-and-benchmarks)** · Sammenlign de seneste originaler og oversættelser efter hver gruppe før de sidste tjek.
- **[Sikkert eller tvunget stop](#job-history-reports-and-benchmarks)** · Sæt på pause og fortsæt, stop efter det aktuelle kald, eller gennemtving stop, hvis opgaven går i stå.
- **[Antal forsøg](#when-a-reply-skips-a-line)** · Opgavedetaljer kan vise særskilte tal for netværksforsøg, gentagne grupper og opdelinger.
- **[Tidligere resultater](#job-history-reports-and-benchmarks)** · Søg efter filnavn eller status, se outputstien pr. afsnit, og arkivér eller gendan færdige opgaver.
- **[Efter genstart](#resume-a-season-or-retry-selected-files)** · SubNyx søger efter gemte resultater af afbrudte opgaver uden automatisk at sende anmodninger igen.
- **[Fortsæt pr. sprog](#when-a-job-goes-wrong)** · Med kontrolpunkter kan du for hvert målsprog fortsætte fra gemte fremskridt med samme input og indstillinger.
- **[Prøv igen](#resume-a-season-or-retry-selected-files)** · Ved Prøv igen tjekker SubNyx, hvilke færdige oversættelser der trygt kan genbruges, før der sendes mere.
- **[Fortsæt sæson eller enkelte filer](#resume-a-season-or-retry-selected-files)** · Brug forrige kørsels-id til ufærdige afsnit, eller gentag kun valgte filer med fejl eller behov for OCR.
- **[Gentag færdig opgave](#resume-a-season-or-retry-selected-files)** · Start en separat oversættelse med opgavens oprindelige outputindstillinger.
- **[Fejl ved lagring](#when-a-job-goes-wrong)** · Ved én fil kan du tjekke den gendannede kopi mod afsnit og spor og gemme uden ny oversættelse.

**Rapporter, agenter og automatisering**

- **[Rapporter om linjer og opgaver](#job-history-reports-and-benchmarks)** · Eksportér tidskoder, kilde, oversættelse og advarselsgrad pr. undertekst i CSV eller en JSON-oversigt med stier og sprog.
- **[Mapperapporter](#job-history-reports-and-benchmarks)** · Filtrér HTML-rapporten efter status, eller sammenlign filer i den tilhørende opgave-CSV.
- **[Placering](#job-history-reports-and-benchmarks)** · Vælg særskilte mapper til rapporter og statusfiler, og behold oversættelser ved originalerne.
- **[Terminal og scripts](#use-subnyx-with-an-ai-agent)** · Brug nummererede valg til én fil eller ét spor, eller automatisér gentagne mappeoversættelser med CLI.
- **[JSON og MCP](#use-subnyx-with-an-ai-agent)** · Lad en agent undersøge filer, lave overslag, starte og følge opgaver og hente rapporter med strukturerede kommandoer eller 23 MCP-værktøjer.
- **[Følg automatiske opgaver](#reconnect-to-an-automated-job)** · Genbrug indsendelsesnøglen til en identisk startanmodning, og forbind igen med opgave-id efter afbrydelse.
- **[Agentens rettelser](#reconnect-to-an-automated-job)** · Gennemse match, og brug det returnerede forhåndsvisnings-id til at rette en separat fil.
- **[Mål mod gemte rettelser](#job-history-reports-and-benchmarks)** · Sammenlign resultater med egne rettelser via benchmark-CLI, og genbrug cachelagrede vurderinger.

**Brugerflade, installation og hjælp**

- **[Ti sprog](#more-help)** · Skift sprog i brugerfladen uden at ændre oversættelsesvalg. Arabisk og persisk vises fra højre mod venstre.
- **[Tastaturstyring](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Hop til hovedindholdet, skift mellem felter med tastaturet, og læs en samlet fejltekst.
- **[Søg i hjælpen](#more-help)** · Find en funktion i Hjælp, og hop til den, hvis den er tilgængelig.
- **[Windows-installation og reparation](#install)** · Installér Python, medieværktøjer og engelsk OCR samlet. Kør installationen igen for at reparere eller afinstallere. Som standard bevares valg og historik.
- **[Afhængigheder](#settings-tools-and-support)** · Find manglende værktøjer som FFmpeg eller MKVToolNix. Installér dem, hvor det understøttes, eller se systemets kommandoer.
- **[Offline OCR](#settings-tools-and-support)** · Hent verificerede sprogfiler før du går offline. Administrér Windows-installationen af OCR separat.
- **[Overfør standardvalg](#settings-tools-and-support)** · Tilsidesæt valg for én opgave, eller flyt dem som JSON til en anden computer uden at flytte eller erstatte nøgler.
- **[Gendan indstillinger](#settings-tools-and-support)** · SubNyx kan opgradere ældre valg og gendanne en gyldig sikkerhedskopi ved en ulæselig fil.
- **[Oprydning](#settings-tools-and-support)** · Se diskforbrug, ryd egnede cacher, gamle logfiler og midlertidige filer, og forkort historikken uden at slette færdige undertekster.
- **[Fejlsøg uden dialog](#trace-a-failed-job)** · Find hændelser i lokale logfiler med et support-id. Se support-ZIP’en uden undertekstindhold og nøgler på forhånd.

</details>

[Se Direkte gennemgang i brug](#live-review) · [Funktioner og kommandoer](FEATURES.md) · [Vejledning til AI-agenter](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Direkte gennemgang

**Ret replikken, mens du ser scenen.** Slå **Automatisk rulning** til for at følge den aktuelle linje. Klik på en linje for at hoppe dertil og sætte på pause. Sammenlign med originalen, og vælg **Anvend ændring** for straks at se ændringen. **Gem undertekst** gemmer en separat kopi.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Hent videoen om direkte gennemgang (MP4, 14,8 sekunder)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Afspilning, redigering og gendannelse](#video-playback-and-track-matching)

**Prøv selv Beacon-scenen.** Åbn [Beacon.mp4](../examples/beacon/Beacon.mp4), vælg [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) til redigering og [Beacon.en.srt](../examples/beacon/Beacon.en.srt) til sammenligning. Ret undertekst 2, og gem en kopi. Sammenlign skiltets placering ved at afspille med [Beacon.en.ass](../examples/beacon/Beacon.en.ass) og derefter [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Direkte gennemgang.** Dette korte klip viser den engelske tekst ved siden af en dansk oversættelse, som du kan redigere.

![Ran på skærmen med den engelske replik, den danske oversættelse og den valgte række](../assets/nyx/live-review-da.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## Sådan bliver en undertekst oversat

I afsnit 1223 af *Detective Conan* opdager Ran, at hun har glemt sin telefon på værelset. Følg undertekst **312** fra det engelske spor til den gemte danske fil. **»Åh nej! Jeg har glemt min telefon på værelset!«**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-da-mobile.png"><img src="../assets/nyx/cue-timeline-da.png" width="1400" alt="Undertekst 312. Ran siger “Oh, no! I left my phone in the room!” På dansk står der “Åh nej! Jeg har glemt min telefon på værelset!” med samme 3,75 sekunder og DCMain-stil."></picture></p>

Agenten får Rans replik, hendes talermærke og id’et `312`. Med det placerer SubNyx den danske tekst i samme hændelse med de oprindelige tidskoder og stilen `DCMain`. Med **Smart** kan replikker i nærheden også følge med. Nogle undertekster kræver beskyttede formateringsmarkører.

<details>
<summary>Se, hvordan anmodningen gengiver replikken</summary>

SubNyx 0.22.0 har klargjort denne replik lokalt. Den fulde anmodning indeholder også instruktioner. Agenten Codex leverede oversættelsen via SubNyx i dette eksempel. [Læs om indholdet](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Følg hele forløbet, og se ASS-hændelsen</strong></summary>

![SubNyx læser underteksterne, udskiller dialogen, oversætter i grupper, tjekker svarene, genskaber filen og åbner den til gennemgang](../assets/nyx/workflow-da.png)

![Rans “Oh, no! I left my phone in the room!” bliver til “Åh nej! Jeg har glemt min telefon på værelset!” med samme tidskoder og ASS-stil.](../assets/nyx/parse-da.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### Hvordan oversætter jeg ASS-undertekster til anime uden at flytte skiltene?

Åbn ASS-filen, eller vælg videoens ASS-spor. SubNyx oversætter teksten og gemmer en ASS-fil med oprindelige tidskoder, stilarter og placeringer. Ved **00:42.60** i afsnit 1223 af *Detective Conan* står tre tekster på brevet, mens Rans replik vises nederst.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-da-mobile.png"><img src="../assets/nyx/sign-comparison-da.png" width="1400" alt="Samme billede med engelsk og dansk spor. ATTORNEY og ADVOKAT står ved den japanske tekst. Navnet under underskriften har samme hældning."></picture></p>

Se på **ATTORNEY** og **ADVOKAT**. Begge ord slutter samme sted ved den japanske tekst. Navnet under underskriften beholder sin blå farve og hældning. SubNyx bevarer hver teksts placering og stil uafhængigt af dialogen.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Sådan beskytter SubNyx formateringen

Filstrukturen bliver på computeren. Et WebVTT-spor kan fx have id’er, stemmemærker, stil og noter. Oversætteren arbejder med dialogen. Skal et mærke eller linjeskift følge en sætning, kan SubNyx indsætte en markør og kontrollere dens placering i svaret. En manglende markør er en formateringsfejl, selv når teksten lyder godt.

En ASS-tegning kan bestå af koordinater. SubNyx bevarer tegningen og advarer om blandede hændelser, hvor dialog kan være uoversat. Tjek resultatet i en afspiller med de påtænkte skrifttyper.

<a name="italics-and-other-inline-styles"></a>

### Kursiv og anden formatering i teksten

Under **Avancerede indstillinger → Stil og ordvalg** er **Fjern** standard for alle sprog ved ny installation. Det fjerner fed, kursiv, understregning og gennemstregning i dialog, hvor det er sikkert. **Behold** bevarer behandlingen af formatering. **Automatisk** tager højde for målsprogets skrift og risikable brud midt i ord. Valgene er uafhængige af kvalitet og smart kontekst. Grundstilen kan stadig være kursiv, og komplekse effekter beskyttes.

<a name="names-text-direction-and-credits"></a>

### Navne, tekstretning og kreditering

Vælg visning af personnavne under **Stil og ordvalg**. Bed en kompatibel model om parenteser eller anførselstegn, formatér kun godkendte navne lokalt, eller slå tegn omkring navne fra. Tjek automatisk ASS-retning og tegnsætning i en afspiller ved højre mod venstre. Nye oversættelser viser `Translated by SubNyx` i tre sekunder først. Tilføj en bidragyder til opgaven for at vise navnet nedenunder i samme undertekst. Fx tilføjer `--translator-note-text "Alex"` teksten `Contributor — Alex`. Kun direkte CLI-oversættelse med `--translator-note off` skjuler krediteringen for den kørsel.

ASS, SSA og WebVTT har også et SubNyx-id i en kommentar. SRT bruger almindelige tidskodede undertekster. Redigering og konvertering kan fjerne krediteringen. Tidligere egne tekster og gemte valg, der skjulte den, styrer ikke længere nye eksporter.

I ASS/SSA får kun den nye indledende kreditering 70 % af skriftstørrelsen i `Default`. Fælles typografier ændres ikke. I WebVTT vises den i 70 % af normal størrelse i afspillere med understøttelse af formatering. SRT-stilen er uændret.

<a name="how-smart-context-works"></a>

## Sådan virker smart kontekst

Åbn **Avancerede indstillinger → Kontekst og hukommelse → Kontekst, som oversætteren ser**. I afsnit 15 af *Let This Grieving Soul Retire!* siger Krai “Jeg vidste ikke, at sandkaniner kunne blive så store.” To `Top`-hændelser går, før Sitri svarer “De er jo monstre.” For at forstå “de” hjælper det at se tre undertekster tilbage, også når svaret starter en ny gruppe.

| Valg | Hvad kan følge med gruppen? | Maks. samtidige grupper pr. fil |
| --- | --- | ---: |
| **Ingen** | Ingen automatisk nabodialog eller historik. Egne noter, ordliste og taleroplysninger kan stadig bruges. | 4 |
| **Nærkontekst** | Op til tre originale undertekster på hver side med kendte talere. Godt til korte samtaler. | 2 |
| **Smart** | Naboreplikker og nylige originaler med accepterede oversættelser fra første gennemløb i filen. | 1 |
| **Fuld** | Smart kontekst og mere kildetekst, hvis der er plads. Prøv ved svar på noget flere linjer tilbage. | 1 |

Udbyder og opgavevalg kan sænke grænserne. Free sender kun dialog. DeepL har et særskilt Nearby-valg til tilstødende kildedialog. Ingen af dem bruger smart historik eller instruktioner om personer.

**Sådan fyldes en smart anmodning.** Første gruppe har ingen tidligere oversættelser. Når SubNyx accepterer grupper i rækkefølge, gemmes nylige par med forrang til den seneste forekomst af en gentaget kilde. Kladderne kan kræve menneskelig rettelse.

1. SubNyx giver først plads til matchende godkendte termer og tager så højde for stil, titel og noter. Skriv det vigtigste først i **Noter til oversætteren** eller en tekstfil. Lange noter kan afkortes. Fylder termerne alene for meget, så hæv **Context size limit** eller gør grupperne mindre.
2. SubNyx reserverer plads til det nyeste par, der kan være der, og tilføjer derefter nabotekst med nærmeste først. Ved **200 tokens eller færre** prioriteres én nabo, hvis den kan være der.
3. Er resuméer slået til, går op til tre nylige resuméer forud for ældre par. Fuld prøver at udvide kildedialogen ét trin før ældre par og derefter mere med resten af pladsen.

Standard er **ca. 800 tokens pr. anmodning**, justerbart fra 100 til 20.000. En høj grænse kan gentage meget tekst. Tjek **Hvad der sendes → Overførselsoplysninger** før start, især ved titel, genre og handling fra en tilhørende `.nfo`-fil.

Se rapporten over kontekstforbrug, før du hæver grænsen. Den viser mængden af dialog og udeladte nyere par.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Fortæl oversætteren om handlingen

En person siger “Kaptajn” i første scene. Måske er der ingen tidligere replikker, der fortæller hvem det er. Gå til **Oversæt → Avancerede indstillinger → Kontekst og hukommelse**, og skriv **One Piece** under **Serie- eller filmnavn**. I **Noter til oversætteren** kan du fx skrive følgende.

> Luffy leder Stråhatpiraterne. Når besætningen kalder ham “Kaptajn”, henviser det til hans rang om bord. Brug de samme navne på besætningsmedlemmerne hele vejen.

Du leverer oplysningerne. En titel alene henter intet resumé. Skriv noter, indlæs en tekst- eller Markdown-fil, eller gem tilbagevendende baggrund i **Projektkontekst**. Sæt det vigtigste først. En kompatibel model kan bruge det fra første gruppe, selv uden automatisk historik.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Læs et lokalt handlingsresumé

Har Kodi eller Jellyfin gemt en `.nfo`-fil ved videoen, så slå **Read title, genre and plot** til. Valget er normalt slået fra. SubNyx læser filen lokalt. Valgte oplysninger kan derefter sendes som kontekst til oversætteren. Tjek **Hvad der sendes → Overførselsoplysninger** før start.

<a name="carry-the-story-across-batches"></a>

### Følg handlingen fra gruppe til gruppe

Med **Smart** eller **Fuld** kan du aktivere **Løbende resumé af handlingen**, så en kompatibel model giver et kort resumé sammen med oversættelsen. Undervejs i afsnittet kan SubNyx medtage op til tre nyere resuméer, hvis der er plads. Det bruger ekstra tokens, og fejl kan påvirke senere replikker. Skriv sikre oplysninger i noterne.

<a name="keep-a-series-consistent"></a>

## Hold serien ensartet

Opret et projekt i **Projekter**, eller åbn en `.nyx-project`-mappe. Indstil sprog, standardvalg og fælles kontekst, og vælg **Brug i arbejdsområdet**. Du kan tilpasse opgaven uden at ændre projektets standarder.

<a name="manage-and-recover-a-project"></a>

### Administrér og gendan et projekt

Kopiér projektet før nye standardvalg afprøves. Arkivér færdige projekter for at fjerne dem fra aktive opgaver. Kan et projekt ikke åbnes, så tjek filer og databaser med **Project Doctor**. En gyldig sikkerhedskopi kan gendanne beskadigede indstillinger, personlister og ordlister. Tag en separat sikkerhedskopi før flytning.

<a name="cast-lists-and-speaker-labels"></a>

### Personlister og talermærker

Indtast navne og aliaser i **Navne og roller → Projektets rolleliste**, eller indlæs en JSON-liste. Brug `unknown` ved tvivl. **Vis ændringer** viser tilføjelser og fjernelser. **Anvend på dette projekt** erstatter den gemte liste. Til én fil bruges **Kontekst og hukommelse → Rolleliste**, hvor du også kan indlæse JSON eller CSV.

![Smart kontekst, serietitel og tre manuelt indtastede personer til afsnit 15](../assets/nyx/context-da.png)

*Vi indtastede Krai, Tino og Liz manuelt til filen. Lad usikre oplysninger stå som ukendte.*

SubNyx kan læse talere i ASS og WebVTT. Skriv kun bekræftede navne i **Kendte talere i denne SRT-fil** for SRT. SubNyx kan udskille et bekræftet talermærke i starten. I telefonscenen viser `RAN`, hvem der taler. Modtageren kræver andre spor. Et tomt SRT-felt bevarer mærkerne i dialogen.

For [understøttede målsprog](PROJECT_CAST.md) kan et match angive køn på en omtalt person eller taler. Ukendte poster giver ingen kønsoplysning. Den valgfrie sceneliste medtager kendte personer, der taler eller nævnes i gruppen eller op til to undertekster fra den.

<a name="build-a-cast-list-from-subtitles"></a>

### Opret en personliste fra undertekster

Start med et lokalt udkast over gentagne navne med stort begyndelsesbogstav. Tjek hvert navn, og saml samme persons aliaser. Køn er først ukendt. Før AI-forslag skal du sætte en udgiftsgrænse og se, hvilke tekstuddrag der kan forlade computeren. Tjek selv forslagene, og se ændringerne, før projektlisten erstattes.

<a name="who-speaks-and-who-is-listening"></a>

### Hvem taler, og hvem lytter?

To linjer med indledende streg i samme undertekst kan være to talere. SubNyx kan oplyse en kompatibel model om antallet af replikker. Ved nogle samtaler fra engelsk til arabisk kan en tiltale efterfulgt af et talerskift pege på modtageren. Et navn på personlisten er ikke nok til at afgøre, hvem der tales til.

<a name="glossary-series-memory-and-translation-memory"></a>

### Ordliste, seriehukommelse og oversættelseshukommelse

Tjek projekt og sprogpar i forhåndsvisningen ved import af hukommelse. To kolonner bruger projektets kilde og eneste mål. Ved flere målsprog skal hver række udfylde kolonnen `target_language`.

- **Termer → Ordliste → Tilføj post**. Angiv kilde, foretrukken oversættelse og sprogpar. Vælg **Godkendt**, og gem. Match vejleder model og kontrol. Du kan [begrænse en post til et interval](SOURCE_EVIDENCE.md) for en enkelt scene.
- **Ordlisteforslag efter opgaven**. **På denne computer** finder gentagne termer lokalt. **With AI** tilføjer en analyse pr. målsprog. Kompatible modeller kan også foreslå termer i grupperne mod ekstra outputtokens. Tjek forslagene før godkendelse.
- **Tjek stavning i sammenhæng**. Åbn original og oversættelse i **Direkte gennemgang → Kun tekst**. Vælg den rette ordliste, hvis der er flere. Tjek eksempler og sprogkoder, og ret og godkend stavningen eller afvis forslaget. Vælg ordlisten til en senere opgave. Godkendelsen ændrer ikke de nuværende undertekster.
- **Oversættelseshukommelse**. Godkend en hel oversættelse til genbrug ved samme normaliserede kilde, sprogpar og lokale kontekst. Uden kontekst er den kun et forslag. Ved flere opgaver i en sæson kan **Seriehukommelse** og samme serietitel dele personer, godkendte termer og hukommelse lokalt. Ordlistens oversættelser er knyttet til sprogparret.

<a name="choose-where-a-term-applies"></a>

### Vælg, hvor en term gælder

Et navn i én scene kan være et almindeligt navneord i den næste. Afgræns oversættelsen til de relevante undertekster i JSON-ordlisten. Tjek også sprogpar ved regionale varianter. Se aliaser efter før godkendelse af ens stavemåder.

Se import af CSV, JSON eller TMX under projekttermer, og vælg, hvilke konflikter du vil springe over eller erstatte. Kun kompatible ordlisteposter uden aliaser kan flettes. Tjek rækkefølgen, da først valgte oversættelse vinder.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Genbrug en replik eller sammenlign lignende ordlyd

Et kort svar kan betyde noget forskelligt i to scener. Automatisk genbrug kræver en godkendt post med samme normaliserede kilde, sprogpar og kontekst. I samme scene kan SubNyx undgå at oversætte en identisk samtale to gange, hvis sporene stemmer.

Tjek forskelle i tal, store og små bogstaver og nægtelser før kopiering af næsten ens tekst. Et indeks gør søgning i store lokale SQLite-hukommelser hurtigere. Ændres kilde eller sprog, er posten kun et forslag.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### Hvordan holder jeg personnavne ens gennem en sæson?

Brug samme serietitel i alle afsnit, og slå **Seriehukommelse** til. Tilføj personerne til listen. I 0.22.0 venter ordlisteforslag på din gennemgang efter hver opgave. Godkend stavemåderne, og vælg ordlisten til næste afsnit.

Se personændringer på forhånd, og importér eller eksportér godkendte termer pr. sprogpar. Vælg parret før kopiering af ældre termer uden sprog. Tidligere godkendelser bevares. Opgavens hukommelsesfil har forrang for seriens, og dens ordliste for tilsvarende fælles termer.

<a name="check-a-season-for-inconsistencies"></a>

### Find uoverensstemmelser i en sæson

Find gentagne navne med sæsonens lokale termanalyse, og godkend stavemåder. Kør projektets konsistenstjek efter oversættelsen for at finde oversete termer eller uoversatte linjer. Læs naboreplikkerne før rettelse af separate kopier.

Filtrér efter fil eller ordlyd. Er begge stavemåder tilsigtede, så registrér en accepteret variant eller afvis advarslen. Tjek den markerede undertekst ved fejl. SubNyx verificerer de kontrollerede filer før lagring af rettede kopier.

<a name="fast-balanced-refined-and-best-quality"></a>

## Hurtig, afbalanceret, forfinet og bedste kvalitet

Til et afsnit kan du begynde med **Oversæt → Kvalitet → Afbalanceret**. Prøv **Hurtig** til en hurtig kladde for at finde manglende dialog efter OCR. Valget påvirker opdeling, det en kompatibel AI-oversætter ser, og kontrollen af kladden.

| Forudindstilling | Tokens pr. gruppe¹ | Kontekst | Lokale tjek | Anvendelse |
| --- | ---: | --- | --- | --- |
| **Hurtig** | 1.500 | Ingen | Lempelig | Første læsning af en lang fil. Større grupper kan spare kald og gentagne instruktioner. |
| **Afbalanceret** | 900 | Smart | Normal | Almindelig dialog. Et svar først i en gruppe kan tage højde for spørgsmålet lige før. |
| **Forfinet** | 600 | Smart | Professionel | Grundigere arbejde før redigering. SubNyx kan bede om rettelser af markerede linjer og automatisk beholde godkendte rettelser. Små grupper og nye forsøg kan koste mere. |
| **Bedste kvalitet (eksperimentel)** | 600 | Smart | Professionel | Vurdér en ekstra mening. Efter Forfinet gemmer SubNyx teksten og sender udvalgte risikofyldte originaler og kladder til en OpenRouter-korrekturlæser. |

¹ Omtrentligt dialogbudget. Instruktioner, kontekst og svar tæller også. Tabellen viser standarder for modeller, der modtager instruktioner. Tjek de faktiske værdier ved projekter eller gemte indstillinger.

**Hvor meget skal gennemgås?** Bedste kvalitet medtager alle egnede undertekster ved ukendt kildesprog. **Kvalitetskontroller → Fuld gennemgang** vælger også alle egnede. Bedste kvalitet giver én udvidet gennemgang, de andre en almindelig. Begge valg kræver OpenRouter-nøgle og kan koste ekstra selv med lokal oversættelse. Vælg model, eller lad feltet stå tomt for den konfigurerede. Acceptér eller afvis forslag i **Gennemgang**, og gem en kopi. Selv ekstra kontrol kan overse et talerskift eller en vittighed.

![Fra engelsk til dansk · OpenRouter · Afbalanceret](../assets/nyx/quality-da.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Gruppestørrelse, sceneskift og hastighed

Under **Avancerede indstillinger** kan du justere gruppestørrelse, kontekst og kontrolniveau hver for sig. Egne ændringer bevares ved skift af forudindstilling.

- **Oversætter, hastighed og pris** → **Batch**. **Efter scene** deler ved valgte pauser. Til interview med lange pauser mellem korte svar kan **Samlet** samle mere dialog og stadig dele ved lange ophold. **Hurtig størrelse** ignorerer pauser. Alle tre bevarer tidskoder. Sammenlign plan og prisoverslag før start. Nye forsøg, reparationer og ekstra målsprog kan øge prisen.
- **Kvalitetskontroller**. Vælg **Brugerdefinerede grænser** under **Regler for læsehastighed** for at markere overskredne tegn- eller hastighedsgrænser. Lokale tjek bruger ingen udbydertokens. Begræns gennemløb pr. undertekst ved målrettede rettelser, eller tillad en anden korrekturlæser. Grænsen gælder kun målrettede rettelser.

Indstil samtidige grupper og ventetid mellem kald uafhængigt af antal aktive filer. Smart og Fuld behandler grupper i rækkefølge inden for filen for at bruge tidligere oversættelser.

<a name="limit-the-complete-request"></a>

### Begræns hele anmodningen

Indstil `--request-token-limit`, så der er plads til instruktioner, kontekst, dialog, svar og sikkerhedsmargin. Sammenlign planen før oversættelsen. Grænsen pr. kald sætter ikke loft over prisen for afsnittet.

<a name="tone-formality-and-arabic-agreement"></a>

### Tone, høflighed og kongruens på arabisk

**Stil og ordvalg**. Vælg Naturlig, Formel, Anime eller Ordret. Fra engelsk til arabisk med kompatibel AI bruger **Standard** kontekst, **Smart kontrol** kan bede om gentjek af usikre bøjninger, og **Streng** giver vejledning pr. undertekst og vælger hankøn ved fortsat tvivl om en persons køn. Det kan koste mange ekstra inputtokens.

<a name="check-the-translation-before-delivery"></a>

## Tjek oversættelsen før aflevering

Start med manglende tekst og ødelagte mærker. Filtrér derefter efter læsehastighed og lange linjer. Læs til sidst flere undertekster i træk. En replik kan bestå alle strukturtjek og stadig henvende sig til den forkerte.

- **Læsbarhed** måler tegn pr. sekund (CPS), tegn pr. linje (CPL) og antal linjer. Tilpas grænserne til publikum. En lang linje kan kræve et bedre linjeskift eller færre ord.
- **Konsekvens** hjælper med at finde forskellige stavemåder af et navn på tværs af afsnit. Tjek taler, godkendt ordliste og kontekst før masseudskiftning.
- **En ekstra vurdering** kan afsløre en svag kladde eller foreslå en rettelse, der ændrer meningen. Sammenlign begge med kilden, acceptér eller afvis forslag, og gem beslutningerne.
- **Aflevering** kan omfatte oversat fil, tosproget kopi og rapporter. Brug CSV til enkelte advarsler, HTML til læsning og JSON til automatisering. Hold rapporter med undertekstindhold private.

Sæt særskilte grænser for linjelængde, læsehastighed og varighed. Tjek advarsler om ændrede tal, uoversat tekst og tabte replikker. På egnede linjer kan linjeskift flyttes mellem ord uden at ændre tidskoder.

<a name="check-arabic-dialogue-in-context"></a>

### Tjek arabisk dialog i sammenhæng

Ved engelsk til arabisk bør du se på taleren og den foregående samtale, før du bedømmer titel, køn eller dualis. En advarsel om manglende navn beder dig læse linjen og ændrer ikke kladden.

De valgfrie **Netflix Arabic**-tjek bygger på den offentlige Arabic Timed Text Style Guide. De advarer om lange replikker, tegnsætning og talerformat. Med forkortelse slået til kan du få en kortere version. Tjek betydningen, selv når navne, tal, nægtelser og tiltale består kontrollen.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Vælg korrekturlæser eller tjek en eksisterende kladde

Vælg korrekturlæser og grænse for antal undertekster ved målrettede rettelser. En særskilt tjeneste kan få både kilde og kladde. Har du en oversættelse, så sammenlign filerne og vælg markerede linjer, et interval eller hele filen. Tjek modtager, kaldsgrænse og anslåede tokens før onlinegennemgang godkendes. Acceptér eller afvis hvert forslag.

For eksisterende kladder kan forbruget følge med mellem sessioner. Tjek resterende kald og anslået tokenbudget. Se tidligere forbrug, eller gentjek et gemt svar uden et nyt betalt kald.

<a name="decide-which-suggestions-to-keep"></a>

### Vælg de forslag, du vil beholde

Flytter korrekturlæseren ord mellem naboundertekster, kan en halv rettelse gentage eller fjerne en vending. Vurdér sammenhængende ændringer samlet. Sæt på pause for at sammenligne kladde, forslag og begrundelse. Vent med usikre linjer, genåbn de samme filer, og gem accepterede ændringer i en ny fil.

Kopiér op til ti originaler med oversættelser til din egen agent. Tjek, hvor de sendes hen. Indsæt JSON-svaret i SubNyx til kontrol før du beslutter, hvad du vil beholde.

<a name="video-playback-and-track-matching"></a>

### Videoafspilning og sammenkobling af spor

Vælg indlejrede spor eller tilhørende filer ved videoen, eller åbn en separat fil med **Tilføj undertekst**. Deler et spor en sætning over to undertekster, kan numrene forskydes. SubNyx parrer siderne efter tid. En streg betyder, at der ikke er et sikkert match. Tjek spor og tidskoder før redigering.

SubNyx kan lave en lokal midlertidig kopi til browseren efter behov. ASS og SSA vises med libass. Manglende skrifttyper kan ændre udseendet. Overlappende SRT- og WebVTT-linjer stables som ren tekst.

<a name="follow-playback-or-jump-to-a-line"></a>

### Følg afspilningen eller hop til en linje

Med **Automatisk rulning** følger listen videoen og viser den aktuelle undertekst. Klik i en af rækkens sider for at hoppe dertil og sætte på pause. Redigering, søgning eller rulning sætter funktionen på pause, så linjen bliver stående. Slå automatisk rulning til igen for at følge videoen.

<a name="apply-an-edit-and-save-a-copy"></a>

### Anvend en rettelse, og gem en kopi

Ret oversættelsen, og klik på **Anvend ændring**. Afspilleren viser straks ændringen, og SubNyx gemmer en lokal kladde til gendannelse. Afspil replikken igen, eller brug **Fortryd** og **Gentag**. Vælg **Gem undertekst** for en separat `.reviewed`-fil eller **Gem alle redigerede spor** for flere spor. Original og video bevares.

<a name="recover-a-review-draft"></a>

### Gendan en kladde fra gennemgangen

Åbn samme video og spor igen. Matcher flere lokale kladder, så tjek, hvilken version du vil gendanne. Sammenlign markerede linjer fra ældre kladder med den aktuelle original før godkendelse. Ændringerne bliver i kladden, til du gemmer en gennemgået kopi.

<a name="review-two-files-without-video"></a>

### Gennemgå to filer uden video

Åbn **Kun tekst**, indlæs original og oversættelse, og filtrér efter advarsler eller søg i begge. Fold en linje ud for at se nabodialog, talere og godkendte termer. Her kan du også se mærker for ASS-placering eller ruby. Tjek visningen efter ændringer i mærkerne. [Funktioner og genveje til gennemgang](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Ret gentagen ordlyd og tjek stavning

Vælg markerede undertekster, filtrerede resultater eller alle under **Kun tekst**. Angiv en erstatning, eller indlæs en JSON-forudindstilling. Regler køres oppefra og ned. Vælg **Vis ændringer**, tjek match, og vælg **Anvend viste ændringer**. Fortryd hele gruppen efter behov. Gem reglerne til senere afsnit.

Tjek lokalt op til 100 undertekster ad gangen. Amerikansk engelsk følger med. Til andre sprog vælger du en Hunspell-fil med `.aff` ved den tilhørende `.dic` og bekræfter sproget. Indlæs en godkendt ordliste, og angiv et kilde-id for at finde mulige ordformer.

<a name="start-with-a-file-or-a-season"></a>

## Begynd med en fil eller en sæson

1. Vælg **Undertekstfil**, **Undertekst i en video** eller **Mappe med filer** i **Oversæt**. Vælg kilde og **Kontrollér**. Tjek, at afsnittets spor har hele dialogen. Et tvunget spor kan nøjes med skilte.
2. Angiv kilde- og målsprog. Vælg et forkert mærket spor manuelt. Ved billedbaserede undertekster skal du først tjekke lokal OCR og sprogdata. Et fejllæst navn kan følge med hele vejen.
3. Vælg oversætter og kvalitet. Se gruppeplanen, og hvad der kan forlade computeren. Vælg **Beregn kun prisoverslag uden oversættelse** til planlægning. Fjern markeringen for at oversætte, og tjek destination og pris, før du starter.
4. Til en sæson tjekker du valgte filer, eksisterende undertekster og årsager til overspring. Mappeopgaver bevarer altid eksisterende filer. Vælg **Oversæt alt** for nye kopier. Følg afsnit i **Opgaver**. Åbn bagefter den viste sti, især ved nummererede kopier.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Vælg spor, og læs billedbaserede undertekster

Indstil **Fra** før valg af videospor. **Automatisk** leder først efter et matchende sprogmærke og derefter umærkede spor. Vælg selv spornummeret ved forkert mærkning. Sammenlign lokale kodningsprøver før oversættelse af ulæselig tekst.

Ved PGS eller SUP vælger du sproget på billederne. Vælg billedspor og **Kør OCR** i **Direkte gennemgang → Med video**. Tjek tvivlsomme ord med **Næste OCR-problem** og **Se originalt bitmapbillede**. Udfyld tomme undertekster, gem rettet SRT, og brug den som kilde.

Ved svære billeder kan SubNyx prøve igen med ændret kontrast og layout. Vælg sproget på skærmen og korrekt kinesisk skrift, hvis relevant. Genbrug gemt OCR til andre oversættelser, eller brug rettet SRT for at undgå gentagne læsefejl.

<a name="folder-filters-and-multilingual-output"></a>

### Mappefiltre og output på flere sprog

Vælg, om undermapper skal med, og hvornår eksisterende oversættelser springes over. Filtrér efter status efter scanningen for at se hvorfor. Skjulte markerede filer er stadig valgt. Vend tilbage til **Alle statusser** for at tjekke hele udvalget.

Indstil **Filer ad gangen** til 1–4. OCR, delt hukommelse og visse udbydere kræver én ad gangen. Indtast fx `fr, ja` under **Flere målsprog**. Hvert sprog giver et gennemløb og en fil. Vis originalen over oversættelsen under **Stil og ordvalg** uden ekstra kald.

<a name="protect-existing-subtitles"></a>

### Beskyt eksisterende undertekster

SubNyx gemmer normalt UTF-8 ved kilden med målsproget i filnavnet. Tekst beholder formatet. Billeder og udtrukket mov_text bliver til SRT. Se efter en nummereret kopi ved mappeopgaver, hvis navnet er optaget. Tjek den viste sti for hvert sprog, før du åbner filen.

<a name="choose-a-translation-service"></a>

## Vælg oversættelsestjeneste

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### Kan jeg oversætte en SRT-fil til dansk gratis eller offline?

Åbn SRT-filen, vælg **dansk** som målsprog og derefter en tjeneste. Nogle AI-tjenester på nettet tager betaling efter forbrug.

- **Free** sender dialogen til en onlineoversætter uden API-nøgle.
- For at **oversætte offline** kan du installere en Argos-pakke til sprogparret eller bruge en model med begge sprog via Ollama eller en lokal server. Hent alt på forhånd. Brug kun lokale korrekturlæsere og reserver, eller slå dem fra.

<a name="which-service-fits-your-project"></a>

### Hvilken tjeneste passer til projektet?

| Dit behov | Vælg | Tjek først |
| --- | --- | --- |
| Hurtig oversættelse uden nøgle | Free | Dialog sendes til uofficiel Google Translate og muligvis MyMemory. Ingen instruktioner til modellen. |
| Selv vælge model og instruktioner | OpenAI, OpenRouter, Gemini eller kompatibelt endepunkt | Model, pris, værtsvalg og eventuelle reserver. |
| Direkte oversættelses-API | DeepL, Google Cloud, Azure eller LibreTranslate | Sprogpar, abonnement, grænser og aktuel teststatus for forbindelsen. |
| Eksisterende agentsession | Codex, Hermes eller Claude Code | Login, kvote og hvad agenttjenesten kan modtage. |
| Lokal oversættelse | Installeret Argos-par eller lokal modelserver | Tjek adressen, og slå eksterne reserver, AI-analyse og onlinegennemgang fra. Modelinstallation kan kræve internet. |

<a name="check-a-provider-before-translating"></a>

### Tjek udbyderen før oversættelse

Tjek sprog i **Udbydere**, og vælg endepunkt og model. Behold nøglen i sessionen, eller brug systemets nøglelager, hvis muligt. En gemt nøgle, en vellykket forbindelse og en tidligere oversættelsestest viser forskellige ting. Den valgfrie prøve sender tre undertekster til udbyderen og kan bruge kvote.

Tjek værtsrækkefølgen i OpenRouter, og om andre værter må tage over. Mere ræsonnement kan på understøttede modeller øge ventetid og betaling. Tjek priser igen efter modelskift.

<a name="compare-translators-and-choose-backups"></a>

### Sammenlign oversættere og vælg reserver

Åbn et projekt, og vælg **Sammenlign oversættere**. Vælg tekstundertekster, ét målsprog og mindst to konfigurerede udbydere. Tjek overslaget før bekræftelse. Alle får de samme første 3–20 undertekster og kan opkræve betaling. Bedøm resultaterne, og vælg projektets standard.

Angiv **Reserveoversættere** adskilt med komma under **Oversætter, hastighed og pris**. En reserve kan få dialogen ved fejl. **OpenRouter-ruting** styrer værterne for samme model. Angiv en rækkefølge, eller prioritér lav pris eller hurtigt svar.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Anslå prisen og se, hvad der forlader computeren

**Et faktisk overslag for 522 undertekster.** Fra engelsk til arabisk med OpenRouter, afbalanceret kvalitet og smart kontekst anslog SubNyx **35 grupper i første gennemløb** til afsnit 15 af *Let This Grieving Soul Retire!*. Uden takst forblev prisen ukendt. Billedet er taget før afsendelse. En anden model, kontekst, ekstra sprog eller nye forsøg kan ændre totalen.

![Lokalt overslag på 35 grupper til 522 undertekster med ukendt pris og kun overslag valgt](../assets/nyx/estimate-da.png)

Åbn **Hvad der sendes → Overførselsoplysninger** for hvert mål. Dialog, id’er, formateringsmarkører, valgte metadata og relevant kontekst kan sendes til tjenesten. Gennemgang kan sende både kilde og kladde. Videoen bliver lokal. Sammenlign forbrug efter kørslen med udbyderens regnskab. [Udbyderstatus og grænser](PROVIDER_STATUS.md)

Angiv særskilte priser pr. million input- og outputtokens ved egne takster. Sammenlign efter oversættelsen registreret forbrug med overslag og faktura. Manglende forbrugstal kan efterlade ukendte udgifter.

<a name="when-a-job-goes-wrong"></a>

## Når en opgave går galt

| Hændelse | Hvad gør SubNyx? | Hvad skal du tjekke? |
| --- | --- | --- |
| Gemt fil med ufuldstændig gennemgang | Den gyldige oversættelse og accepterede rettelser bevares. Den valgfrie gennemgang stoppede. | Åbn filen. Gik svaret tabt, så tjek forbruget hos udbyderen før ny gennemgang. |
| Færdig fil i mappekøen igen | Korte tekster kan være svære at genkende. Tosproget scanning skal matche originalerne og kan ikke verificere indlejrede spor eller billeder. | Tjek den gemte fil, og fravælg færdige kilder før start for at undgå dobbeltbetaling. |
| En oversættelse mangler | Bevarer om muligt gyldige svar og efterspørger manglende id’er. En fejlet gruppe kan deles. | Tjek uafklarede linjer og antal forsøg. Gentagne kald kan koste. |
| Tjenesten begrænser kald | Understøttede forbindelser følger ventetider og mindsker samtidigheden. | Tjek kvote og aktive reserver før nyt forsøg. En reserve kan være en anden modtager. |
| Forbindelse tabt efter afsendelse | Udbyderen kan have behandlet anmodningen. | Tjek aktivitet før genindsendelse. Manglende kvittering garanterer ikke nul betaling. |
| Stoppet undervejs | Kompatible kontrolpunkter bevarer arbejdet pr. målsprog. | Fortsæt med samme input og valg. Bevar inkompatible statusfiler, og tjek pris før en frisk start. |
| Oversat, men destination utilgængelig | Ved én fil kan der være en verificeret gendannelseskopi. | Brug **Find gendannede kopier** og **Gem gendannet kopi** i **Opgaver** før **Prøv igen**. Behold gendannelsesfiler ved verificeringsfejl. |
| En sætning lyder forkert | Lokale tjek kan markere den eller lade den passere. | Sammenlign kilde, OCR, taler, termer, kladde og gemt tekst. Ret linjen under gennemgang. Ret kun fælles projektfakta med belæg. |

[Gendannelse og tilbagerulning](ADVANCED_USAGE.md) · [Kendte begrænsninger](../KNOWN_LIMITATIONS.md) · [Fejlsøgning og hjælp](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Når et svar springer en linje over

Mangler en replik, har de øvrige svar stadig egne id’er. SubNyx kan beholde gyldige svar, efterspørge manglende id’er og opdele en fejlet anmodning. Det tjekker også ukendte id’er, beskadigede markører og uvedkommende modelkommentarer. Se efter uoversat originaltekst i uafklarede linjer.

Tjek antal forsøg. Et netværksforsøg gentager et kald, et valideringsforsøg beder om et brugbart svar, og opdeling skaber mindre kald. Alle kan påvirke regningen.

<a name="resume-a-season-or-retry-selected-files"></a>

### Genoptag en sæson, eller prøv valgte filer igen

Tjek færdige filer og gendannede kopier først efter genstart. Brug forrige kørsels-id og samme input og valg for en afbrudt mappe. SubNyx tjekker gemte fremskridt før fortsættelse. Fejlede få afsnit, så afhjælp fx manglende OCR-data, og vælg de filer. Gentagelse af en færdig opgave starter en separat oversættelse.

<a name="job-history-reports-and-benchmarks"></a>

### Historik, rapporter og målinger

Åbn opgaven under oversættelsen for at se kladde og fremskridt pr. fil. Du kan sætte på pause, fortsætte eller stoppe. Tjek færdige filer før du kun prøver de mislykkede igen.

Ved én kilde tæller procenten accepterede undertekster på alle målsprog uden at tælle nye forsøg dobbelt. Den er under 100 % under kontrol og lagring og når først 100 %, når alle filer er gemt uden uafklarede linjer. Mapper viser filantal.

Mister browseren kontakt, så vælg **Opret forbindelse igen** for samme opgave. Udebliver svaret på indsendelsen, så find originalen i **Opgaver** før et nyt forsøg. Lukning af advarslen lader en startet serveropgave køre. Ny indsendelse kan koste dobbelt.

Søg efter filnavn i **Opgaver**, eller filtrér efter status. Fold en opgave ud for filer og priser. Vælg tilgængelige CSV-, JSON- eller HTML-rapporter under **Outputfiler** før start. I projekter viser **Sammenlign oversættere → Sammenligningsmatrix for udbydere** registrerede kald, tokens og priser pr. udbyder. Ukendt forbrug kan koste.

Ved en [privat måling](BENCHMARK.md) baseret på rettelser køres `subnyx benchmark verify --data FOLDER` før sammenligning. Som standard bruges gemte vurderinger. Positiv `--max-usd` tillader betalte OpenRouter-kald.

<a name="install"></a>

## Installation

[Nyt i 0.22.0](../CHANGELOG.md) · **Tidligere Nyx AI Translator.** [Se ændringer i 0.21.0](MIGRATION_V0.21.0.md).

Hent `SubNyx-0.22.0-Public-Source.zip` fra [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), sammenlign SHA-256 med `SHA256-DOWNLOADS.txt` på siden, og pak ud i en mappe med skriveadgang. Installation af afhængigheder kræver internet. [Tag en sikkerhedskopi før opgradering.](#upgrade-an-existing-python-installation)

**Windows** · Dobbeltklik på `1 - Install SubNyx.cmd` for at installere afhængigheder og åbne den lokale webgrænseflade. Brug derefter `2 - Open SubNyx Web GUI.cmd` eller `3 - Open SubNyx CLI Menu.cmd`. Se [kom godt i gang på Windows](../WINDOWS_QUICK_START.md).

**macOS og Linux** · Brug CPython 3.11–3.13 med `venv`. På macOS med Homebrew køres `brew install python@3.12`. Brug `python3.12` i stedet for `python3` nedenfor. På Debian med understøttet Python installeres `python3-venv`. Kør fra den udpakkede mappe.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Til video og indlejrede spor tilføjes FFmpeg og FFprobe. MKVToolNix er valgfrit. Lokal OCR fra PGS/SUP til SRT kræver Tesseract og relevante sprogdata. Fuld Windows-installation medtager værktøjerne og engelsk OCR. Se [systemværktøjer](ADVANCED_USAGE.md#native-media-tools) og [platformsbegrænsninger](../KNOWN_LIMITATIONS.md).

Som Python-pakke vælges `nyx_ai_translator-0.22.0-py3-none-any.whl` eller kildepakken `nyx_ai_translator-0.22.0.tar.gz`. Installér [den lokale wheel-fil](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) i et virtuelt miljø. Hent hele ZIP-filen til Windows-startfilerne.

<a name="upgrade-an-existing-python-installation"></a>

### Opgradér en eksisterende Python-installation

De nye kommandoer `subnyx`, `subnyx-gui` og `subnyx-mcp` virker sideløbende med `nyx-translator`, `nyx-translator-gui` og `nyx-translator-mcp`. Startfiler, profiler, projekter og historik bevares. Behold Python-pakkenavnet `nyx-ai-translator` og de nuværende mappenavne.

**Tilbage til 0.20.4?** Den ældre læser kan overse nye SRT-krediteringer, især efter flytning til en anden computer. Hold overskrivning slået fra, udelad færdige filer, og gennemse gruppen før afsendelse. Se [migrering og tilbagerulning](MIGRATION_V0.21.0.md) for at undgå dobbeltbetaling.

Gem kladder, stop SubNyx, og tag en privat sikkerhedskopi af profil, projekter, undertekster og fremskridt. Behold det tidligere installationsprogram. Følg [opgradering, reparation og tilbagerulning](ADVANCED_USAGE.md#upgrade-an-existing-python-installation), og tjek gemte valg før fortsættelse. Se [migrering fra ældre versioner](MIGRATION_V0.3.1.md) og [udgivelsesnoter](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Indstillinger, værktøjer og hjælp

Gem standarder for kommende opgaver i **Indstillinger**. Tilpas én opgave i **Oversæt**. Flyt valg ved eksport til en ny JSON-fil. Den indeholder udbyderadresser og modeller uden nøgler. Se lagerforbrug før rydning af egnede cacher.

Tjek medieværktøjer, og hent OCR-sprog i **Hjælp → Valgfrie værktøjer**, før du går offline. Kør diagnosticering i **Hjælp → Systemkontrol**, og gennemse support-ZIP’ens indhold. Vælg destination og **Eksportér supportpakke**. ZIP-filen udelader undertekstindhold og nøgler.

<a name="trace-a-failed-job"></a>

### Spor en mislykket opgave

Kopiér opgavens support-id for at finde hændelser i lokale logfiler. Tjek supportpakken før deling. Hold oversættelsesrapporter adskilt, da de kan indeholde dialog og filstier.

<a name="use-subnyx-with-an-ai-agent"></a>

## Brug SubNyx med en AI-agent

Vælg, om agenten kun styrer opgaven eller også oversætter dialogen. Ved oversættelse med en indlogget Claude Code-, Codex- eller Hermes-session får agenten små grupper og svarer efter id. SubNyx validerer svarene og genskaber filen. Tjenestens kvote og datapolitik gælder.

Giv agenten **[SubNyx-vejledningen til AI-agenter](AGENT_INTEGRATION.md)**. Den dækker den maskinlæsbare CLI, JSON-valg, alle 23 MCP-værktøjer, pris og privatliv, opgaver, gendannelse og kontrol af resultater. Agenten kan styre SubNyx, selv når en anden tjeneste oversætter dialogen.

> Undersøg undertekstsporene i denne mappe. Anslå prisen for at oversætte den engelske dialog til dansk. Vis, hvilke afsnit der springes over, hvilke tjenester der kan modtage tekst, usikre priser og planlagte outputfiler. Stop før du sender dialog eller starter oversættelsen.

Kør `subnyx` for terminalmenuen. Brug `subnyx agent capabilities` til maskinlæsbar funktionsoversigt. Se [kommandooversigt](../examples/COMMANDS.md), [agentfærdighed](../agent-skills/nyx-translate-subtitles/SKILL.md) og [skemaer](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Genopret forbindelse til en automatisk opgave

Gem indsendelsesnøgle og opgave-id. Spørg til opgaven efter afbrydelse, før noget sendes igen. Genbrug kun nøglen til en identisk startanmodning. Gennemse match ved masserettelser, og brug det modtagne forhåndsvisnings-id til at anvende den aftalte ændring på en kopi. [Agentkommandoer og eksempler](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Mere hjælp

Webgrænsefladen samler alle funktioner til almindelig oversættelse, gennemgang og projektstyring. Åbn **Hjælp → Alle funktioner** for at finde en indstilling, se tilhørende kommandoer og læse om automatiske tjek i baggrunden. Brugerfladen findes på engelsk, arabisk, persisk, indonesisk, fransk, vietnamesisk, brasiliansk portugisisk, dansk, spansk og italiensk. Den valgte oversætter afgør, hvilke undertekstsprog der understøttes.

[Vejledning til webgrænsefladen](WEB_GUI_GUIDE.md) · [Avanceret brug](ADVANCED_USAGE.md) · [Udgivelsesnoter](../CHANGELOG.md) · [Sikkerhed](../SECURITY.md) · [MIT-licens](../LICENSE) · [Tredjepartsmeddelelser](../THIRD_PARTY_NOTICES.md)
