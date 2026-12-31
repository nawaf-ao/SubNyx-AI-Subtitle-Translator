<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-it-mobile.png"><img src="../assets/nyx/banner-it.png" width="1400" alt="SubNyx — Traduttore di sottotitoli con IA"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <a href="README.id.md" lang="id">Bahasa Indonesia</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.vi.md" lang="vi">Tiếng Việt</a> · <a href="README.pt-BR.md" lang="pt-BR">Português do Brasil</a> · <a href="README.da.md" lang="da">Dansk</a> · <a href="README.es.md" lang="es">Español</a> · <strong>Italiano</strong></p>

**[Scarica SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Installazione](#install) · [Funzioni](#features) · [Demo della revisione in tempo reale](#live-review) · [Come funziona](#how-a-subtitle-becomes-a-translation) · [Guida per agenti IA](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Traduttore di sottotitoli con IA

**Traduci i sottotitoli di film, serie e anime su Windows, macOS e Linux.** SubNyx è gratuito e open source. Parti da un file SRT, ASS o WebVTT, da una traccia di sottotitoli incorporata in un video o da un’intera stagione.

Il contesto intelligente fornisce al traduttore le battute vicine. Riutilizza [l’elenco del cast e i termini approvati](#how-do-i-keep-character-names-consistent-across-a-season) da un episodio all’altro. SubNyx conserva tempi, stili e [posizione dei cartelli](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). Hai notato un errore mentre guardavi il video? Correggilo subito con la [Revisione in tempo reale](#live-review). [I servizi online possono addebitare costi di traduzione](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Funzioni

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-it-mobile.png"><img src="../assets/nyx/feature-map-it.png" width="1400" alt="Strumenti di SubNyx. Scopri 149 funzioni in 17 gruppi, dal contesto e dal cast alla revisione, al recupero e all’automazione."></picture></p>

- **Trama** · [Sinossi della serie](#give-the-translator-the-story-behind-the-dialogue) · [Contesto intelligente](#how-smart-context-works) · [Metadati NFO](#read-a-synopsis-from-a-local-media-file) · [Riassunto progressivo](#carry-the-story-across-batches)
- **Tra episodi** · [Cast e alias](#cast-lists-and-speaker-labels) · [Memoria della serie](#how-do-i-keep-character-names-consistent-across-a-season) · [Controlli sulla stagione](#check-a-season-for-inconsistencies)
- **Sullo schermo** · [Revisione in tempo reale](#live-review) · [Sincronizzazione](#how-a-subtitle-becomes-a-translation) · [Posizione dei cartelli](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [OCR dei sottotitoli](#choose-a-track-and-read-picture-subtitles)
- **Qualità** · [Quattro profili](#fast-balanced-refined-and-best-quality) · [Confronta traduttori](#compare-translators-and-choose-backups) · [Recupera battute mancanti](#when-a-reply-skips-a-line)

Apri una sezione per esplorare **17 gruppi** con **149 descrizioni delle funzioni**. Ogni link porta alla guida corrispondente.

<details>
<summary><strong>Contesto, cast e memoria della serie · 35</strong></summary>

**Contesto e interlocutori**

- **[Quanto dialogo condividere](#how-smart-context-works)** · Righe vicine aggiunge fino a tre sottotitoli per lato. Completo estende Intelligente se c’è spazio. Nessuno consente comunque note, termini e indicazioni su chi parla.
- **[Limite e uso del contesto](#how-smart-context-works)** · Riserva da 100 a 20.000 token stimati per richiesta. I termini corrispondenti hanno la precedenza. Controlla quante traduzioni precedenti sono state incluse o escluse.
- **[Nomi di chi parla](#cast-lists-and-speaker-labels)** · SubNyx legge i nomi dal campo Name o Actor di ASS e SSA e dai tag vocali di WebVTT.
- **[Interlocutori noti nei file SRT](#cast-lists-and-speaker-labels)** · Conferma quali nomi tra parentesi quadre separare dall’inizio delle battute di una sola persona o lascia vuoto il campo per conservarli.
- **[Turni di parola in un sottotitolo](#who-speaks-and-who-is-listening)** · SubNyx conta le righe che iniziano con un trattino per indicare ai modelli compatibili quante battute potrebbe contenere il sottotitolo.
- **[Indizi su chi ascolta](#who-speaks-and-who-is-listening)** · In alcune risposte tradotte dall’inglese all’arabo, un cambio di interlocutore e un titolo usato come vocativo aiutano a identificare il destinatario.

**Cast e progetti**

- **[Crea il cast in locale](#build-a-cast-list-from-subtitles)** · Raccogli sul computer i nomi ricorrenti con iniziale maiuscola da un file di sottotitoli. Il genere resta sconosciuto finché non lo specifichi.
- **[Suggerimenti IA per il cast](#build-a-cast-list-from-subtitles)** · Imposta un limite di spesa e autorizza l’invio di battute scelte a OpenRouter per suggerire il genere dei personaggi. Verifica le proposte prima di usarle.
- **[Anteprima delle modifiche](#cast-lists-and-speaker-labels)** · Verifica aggiunte, modifiche, rimozioni e alias condivisi da più personaggi prima di sostituire il cast del progetto.
- **[Genere per battuta](#cast-lists-and-speaker-labels)** · Nelle lingue di arrivo supportate, un nome o alias corrispondente può indicare al modello il genere di chi parla o di una persona citata.
- **[Cast della scena](#cast-lists-and-speaker-labels)** · Includi i personaggi conosciuti che parlano o vengono citati nel blocco o nei due sottotitoli precedenti o successivi.
- **[Progetti di serie portatili](#keep-a-series-consistent)** · Conserva termini, note e cronologia degli episodi in una cartella `.nyx-project`. Cambia lingue, stile o destinazione di un lavoro senza modificare i valori predefiniti del progetto.
- **[Cartelle di progetto](#manage-and-recover-a-project)** · Duplica, sposta, archivia o ripristina un progetto. Contrassegnarlo come eliminato lascia al loro posto i file multimediali e le traduzioni.
- **[Diagnosi e recupero](#manage-and-recover-a-project)** · Project Doctor rileva file mancanti e database danneggiati. SubNyx può ripristinare impostazioni, cast o glossari illeggibili da backup validi.

**Glossari e terminologia**

- **[Traduzioni preferite](#glossary-series-memory-and-translation-memory)** · Allega un glossario JSON o approva termini del progetto per guidare il traduttore e segnalare omissioni in revisione.
- **[Ricerca locale dei termini](#glossary-series-memory-and-translation-memory)** · Trova nomi e parole ricorrenti in un file con frequenze e ID dei sottotitoli di esempio.
- **[Glossario con IA](#glossary-series-memory-and-translation-memory)** · Richiedi un’analisi per lingua di arrivo o lascia che i modelli compatibili propongano termini durante la traduzione, con token di uscita extra senza ulteriori richieste. Nella versione 0.22.0 le proposte attendono la tua revisione a fine lavoro e non guidano i blocchi successivi.
- **[Significato per scena](#choose-where-a-term-applies)** · Se una parola cambia senso, limita la traduzione nel glossario JSON a un intervallo di sottotitoli di un dato file e a una lingua di arrivo.
- **[Termini regionali](#choose-where-a-term-applies)** · Imposta preferenze per coppia linguistica. A parità di ambito, la voce regionale pertinente prevale su quella generale.
- **[Varianti e maiuscole](#choose-where-a-term-applies)** · Raggruppa gli alias sotto una traduzione approvata e individua approvazioni contrastanti. Usa la maiuscola nei nomi per evitare corrispondenze con parole comuni minuscole.
- **[Terminologia del progetto](#choose-where-a-term-applies)** · Cerca nel glossario e nella memoria per testo o stato, modifica traduzioni e note, approva, rifiuta o elimina le voci.
- **[Unisci voci del glossario](#choose-where-a-term-applies)** · Combina voci compatibili senza alias conservando la prima traduzione selezionata, tutte le note e il grado di affidabilità più alto.
- **[Scambia glossari e memorie](#choose-where-a-term-applies)** · Esporta le voci del progetto in CSV, JSON o TMX o visualizza l’anteprima dell’importazione e scegli se ignorare o sostituire le voci in conflitto.

**Memoria di traduzione e controlli sulla stagione**

- **[Riutilizza dialoghi approvati](#reuse-a-line-or-compare-similar-wording)** · SubNyx può riutilizzare automaticamente una traduzione approvata se coincidono l’originale normalizzato, la coppia linguistica e il contesto circostante.
- **[Battute ripetute nella scena](#reuse-a-line-or-compare-similar-wording)** · SubNyx può tradurre una battuta ripetuta una sola volta se coincidono dialoghi vicini, interlocutori e altri indizi.
- **[Confronta frasi simili](#reuse-a-line-or-compare-similar-wording)** · Controlla il punteggio di somiglianza e le differenze in numeri, maiuscole o negazione inglese prima di copiare una traduzione approvata.
- **[Memoria locale](#reuse-a-line-or-compare-similar-wording)** · Scegli un file SQLite nuovo o esistente e verifica le traduzioni che SubNyx salva come proposte prima di approvarne il riutilizzo.
- **[Correggi una traduzione salvata](#reuse-a-line-or-compare-similar-wording)** · Modificare la traduzione ne conserva il contesto. Se cambi l’originale o la coppia linguistica, la voce resta solo come suggerimento.
- **[Ricerche più veloci](#reuse-a-line-or-compare-similar-wording)** · Crea o aggiorna un indice locale per accelerare le ricerche nelle memorie estese senza alterare le voci approvate.
- **[Glossario della stagione](#check-a-season-for-inconsistencies)** · Imposta un minimo di episodi per nomi e frasi ricorrenti. Traduci i termini scelti e salvali nella memoria della serie o esporta la bozza in JSON.
- **[Preferenze per episodio](#how-do-i-keep-character-names-consistent-across-a-season)** · Scegli un’altra memoria o dai precedenza al glossario del lavoro sui termini corrispondenti della serie.
- **[Aggiorna il cast](#how-do-i-keep-character-names-consistent-across-a-season)** · Verifica quanti nomi aggiungerà o aggiornerà il cast del progetto prima di integrarlo. Importa o esporta elenchi in JSON o CSV.
- **[Glossario della serie](#how-do-i-keep-character-names-consistent-across-a-season)** · Controlla quanti termini sono nuovi o modificati prima dell’importazione o esporta in JSON i termini approvati per coppia linguistica.
- **[Termini precedenti](#how-do-i-keep-character-names-consistent-across-a-season)** · Copia i termini senza indicazione della lingua in una coppia linguistica mantenendo le approvazioni esistenti.
- **[Avvisi della stagione](#check-a-season-for-inconsistencies)** · Cerca per episodio, sottotitolo o testo. Accetta una variante, ignora un avviso o correggi una copia dopo che SubNyx ha verificato che i file sono invariati.

</details>

<details>
<summary><strong>File, formattazione e servizi di traduzione · 40</strong></summary>

**File, tracce video e OCR**

- **[Controlli iniziali](#start-with-a-file-or-a-season)** · SubNyx segnala caratteri corrotti e testo estraneo e si ferma prima di tradurre se trova intervalli temporali non validi.
- **[Anteprima della codifica](#choose-a-track-and-read-picture-subtitles)** · Confronta fino a tre esempi di testo illeggibile prima di scegliere una codifica come Windows-1256 per l’arabo.
- **[Lingua di partenza](#start-with-a-file-or-a-season)** · Confronta le etichette delle tracce con campioni locali di dialogo e correggi eventuali errori di riconoscimento.
- **[Trova la traccia dei dialoghi](#choose-a-track-and-read-picture-subtitles)** · Scopri perché SubNyx preferisce i dialoghi completi ai cartelli, controlla lingue e formati o scegli la traccia per numero.
- **[Tracce di testo MP4 e MOV](#protect-existing-subtitles)** · Estrai un SRT sincronizzato da una traccia `mov_text` senza modificare il video.
- **[OCR di immagini difficili](#choose-a-track-and-read-picture-subtitles)** · Scegli tra 13 lingue e sistemi di scrittura, tra cui l’arabo e le due grafie cinesi. SubNyx può riprovare con contrasto e impaginazione diversi.
- **[Verifica l’OCR sull’immagine](#choose-a-track-and-read-picture-subtitles)** · Vai alle letture dubbie durante la riproduzione. Confronta l’immagine originale e correggi righe vuote o tempi di fine mancanti nell’SRT.
- **[Riutilizza il testo riconosciuto](#choose-a-track-and-read-picture-subtitles)** · SubNyx salva i risultati OCR a parte per altre traduzioni.

**Stagioni, lingue e file di uscita**

- **[Una sorgente per episodio](#folder-filters-and-multilingual-output)** · Esamina le sottocartelle, inclusi i file TS e M2TS. Verifica la traccia o il file di sottotitoli di ogni episodio e seleziona quelli pronti.
- **[Salta episodi tradotti](#folder-filters-and-multilingual-output)** · Salta solo i risultati verificati di SubNyx, qualsiasi sottotitolo valido corrispondente o traduci di nuovo.
- **[Più lingue di arrivo](#folder-filters-and-multilingual-output)** · Esegui una traduzione e salva un file per lingua, anche per codici supportati assenti dal menu.
- **[Sottotitoli bilingui](#folder-filters-and-multilingual-output)** · Mostra l’originale sopra la traduzione nello stesso file senza altre richieste.
- **[Nessuna sovrascrittura](#protect-existing-subtitles)** · Conserva l’originale e salva accanto una copia numerata se il nome del file per quella lingua è già in uso.

**Formattazione, nomi e lingua**

- **[Tag e interruzioni di riga](#how-subnyx-protects-subtitle-formatting)** · SubNyx sostituisce gli elementi protetti con segnaposto temporanei e ne controlla l’ordine quando ricostruisce ogni sottotitolo.
- **[Struttura WebVTT](#how-subnyx-protects-subtitle-formatting)** · Traduci il testo visibile conservando identificativi, impostazioni temporali, tag vocali, blocchi di stile e note.
- **[Disegni ASS](#how-subnyx-protects-subtitle-formatting)** · SubNyx conserva i disegni vettoriali. Se un evento contiene comandi di disegno e dialoghi, non lo traduce e ti avvisa.
- **[Enfasi nel testo](#italics-and-other-inline-styles)** · Di norma SubNyx rimuove grassetto, corsivo, sottolineato e barrato quando è sicuro. Puoi mantenerli o lasciare che decida in base alla scrittura.
- **[Adatta l’enfasi](#italics-and-other-inline-styles)** · I modelli compatibili possono tradurre per intero le frasi idonee. SubNyx ripristina l’enfasi se identifica senza ambiguità il passaggio tradotto.
- **[Formato dei nomi](#names-text-direction-and-credits)** · Usa virgolette, parentesi o nessun segno per i nomi approvati o rilevati dall’IA. Di norma i modelli compatibili usano le parentesi e la traduzione automatica diretta lascia i nomi senza formattazione.
- **[Tono e registro](#tone-formality-and-arabic-agreement)** · Scegli Naturale, Formale, Anime o Letterale. Se disponibile, chiedi un registro formale o familiare o lascia decidere al modello scena per scena.
- **[Profili linguistici](#tone-formality-and-arabic-agreement)** · Usa indicazioni automatiche per arabo, tedesco, francese, spagnolo, russo o ebraico o scegli il profilo universale.
- **[Concordanza di genere in arabo](#tone-formality-and-arabic-agreement)** · Dall’inglese all’arabo con modelli compatibili, usa il contesto, richiedi un controllo delle battute dubbie o preferisci il maschile se mancano indizi.
- **[Scrittura da destra a sinistra](#names-text-direction-and-credits)** · SubNyx elimina le forzature di direzione, conserva i controlli di unione e aggiunge marcatori direzionali al testo da destra a sinistra. I lettori ASS compatibili possono scegliere la direzione per riga.
- **[Punteggiatura in arabo, persiano e urdu](#names-text-direction-and-credits)** · SubNyx regola la punteggiatura conservando i separatori numerici e le righe interamente in inglese.
- **[Crediti di SubNyx](#names-text-direction-and-credits)** · Aggiungi il tuo nome sotto il credito fisso di SubNyx per una traduzione.

**Servizi e modelli di traduzione**

- **[IA e server personalizzati](#choose-a-translation-service)** · Usa OpenAI, Gemini, OpenRouter o un server compatibile. Dove possibile, consulta i modelli disponibili per traduzione e revisione.
- **[Traduzione diretta](#choose-a-translation-service)** · Collega DeepL, Google Cloud Translation, Azure o LibreTranslate. Lingue e opzioni di contesto variano in base al servizio.
- **[Traduzione online senza chiave](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Usa l’accesso non ufficiale a Google Traduttore con MyMemory come alternativa se disponibile o scegli un servizio specifico.
- **[Traduzione offline](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Usa una coppia linguistica installata in Argos, Ollama o un server locale. Verifica che anche i revisori facoltativi e i traduttori di riserva siano locali.
- **[Traduci con un agente](#use-subnyx-with-an-ai-agent)** · Una sessione autenticata di Codex, Hermes o Claude Code traduce i blocchi con la propria quota. SubNyx verifica e ricostruisce il file.
- **[Prova il fornitore](#check-a-provider-before-translating)** · Distingui tra impostazioni salvate, connessione attuale e prova di traduzione precedente prima di tradurre un episodio. La prova facoltativa di tre sottotitoli può consumare quota.
- **[Credenziali](#check-a-provider-before-translating)** · Conserva la chiave per una sessione di SubNyx o salvala nell’archivio credenziali del sistema se disponibile.
- **[Server di OpenRouter](#check-a-provider-before-translating)** · Ordina i server, consenti o blocca il passaggio tra server e dai priorità a prezzo, tempo di risposta o velocità di generazione.
- **[Impegno di ragionamento](#check-a-provider-before-translating)** · Scegli il livello per i modelli OpenRouter compatibili e considera il tempo e i token aggiuntivi.

**Costi, privacy e velocità**

- **[Chi riceve cosa](#estimate-costs-and-see-what-leaves-your-computer)** · Verifica quali servizi possono ricevere dialoghi, note, dati del cast, metadati e bozze per lingua di arrivo.
- **[Stima prima dell’invio](#estimate-costs-and-see-what-leaves-your-computer)** · Consulta in locale blocchi, richieste e token, anche per le tracce di testo incorporate. Inserisci i prezzi di ingresso e uscita se i costi sono ignoti.
- **[Uso stimato ed effettivo](#estimate-costs-and-see-what-leaves-your-computer)** · Confronta la stima del lavoro con i consumi comunicati, inclusi nuovi tentativi, riparazioni e revisioni extra se disponibili.
- **[Blocchi per scena](#batch-size-scene-boundaries-and-speed)** · Dividi alle pause, raggruppa più battute per richiesta o usa blocchi fissi mantenendo i tempi originali.
- **[Parallelismo e ritmo](#batch-size-scene-boundaries-and-speed)** · Imposta i blocchi simultanei per file e l’attesa tra richieste. Contesto e fornitore possono ridurre il limite.
- **[Limite di token per richiesta](#limit-the-complete-request)** · Prevedi spazio per istruzioni, contesto, dialogo, risposta e un margine di sicurezza a ogni chiamata al modello.

</details>

<details>
<summary><strong>Revisione in tempo reale, modifica e controlli di qualità · 42</strong></summary>

**Revisione in tempo reale**

- **[Confronta tracce per tempo](#video-playback-and-track-matching)** · Fai clic su un lato della coppia sincronizzata per mettere in pausa la scena. L’originale è di sola lettura e un trattino indica un abbinamento incerto.
- **[Cerca tracce](#video-playback-and-track-matching)** · Elenca le tracce incorporate e i file corrispondenti accanto al video, dai precedenza alle lingue preferite o aggiungi un altro file.
- **[Stili e sovrapposizioni](#video-playback-and-track-matching)** · Visualizza gli effetti ASS e SSA con libass. Le righe simultanee SRT o WebVTT si dispongono una sopra l’altra come testo semplice con l’ultimo sottotitolo evidenziato.
- **[Avvisi durante la riproduzione](#follow-playback-or-jump-to-a-line)** · Scorri gli avvisi di stile o leggibilità. Ricerca, scorrimento manuale e modifica sospendono lo scorrimento automatico per tenere la riga in vista.
- **[Recupera bozze](#recover-a-review-draft)** · Riapri lo stesso video e la stessa traccia, scegli una bozza corrispondente e confronta le modifiche segnalate con l’originale prima di confermarle.
- **[Cronologia per traccia](#apply-an-edit-and-save-a-copy)** · Ripristina una riga originale o annulla e ripeti modifiche per traccia. Fuori dai campi di testo usa Ctrl+Z e Ctrl+Y.
- **[Salva copie riviste](#apply-an-edit-and-save-a-copy)** · Salva una traccia con Ctrl+S o tutte quelle modificate insieme. SubNyx lascia intatti sottotitoli originali e video.
- **[Riproduzione nel browser](#video-playback-and-track-matching)** · Se il browser non riproduce direttamente il video, SubNyx può preparare una copia locale temporanea. Puoi annullare la preparazione.

**Modifica del testo e ortografia**

- **[Revisione senza video](#review-two-files-without-video)** · Modifica accanto all’originale, espandi un sottotitolo per vedere battute vicine, interlocutori e termini approvati e salva una copia separata.
- **[Correzioni collettive riutilizzabili](#fix-repeated-wording-and-check-spelling)** · Visualizza le sostituzioni in ordine sulla selezione, sui risultati filtrati o sull’intero file. Annullale insieme o salva fino a 50 regole in JSON.
- **[Filtra e ignora avvisi](#review-two-files-without-video)** · Cerca in entrambi i testi e filtra per gravità o leggibilità. Gli avvisi ignorati restano nascosti nelle esecuzioni successive a testo invariato.
- **[Velocità di lettura e lunghezza](#check-the-translation-before-delivery)** · Entrambi gli editor confrontano caratteri al secondo, riga più lunga e numero di righe con i tuoi limiti.
- **[Ortografia locale](#fix-repeated-wording-and-check-spelling)** · Verifica fino a 100 sottotitoli con il dizionario inglese americano incluso o un tuo dizionario Hunspell. SubNyx ignora i termini approvati e i nomi esclusi.
- **[Forme delle parole](#fix-repeated-wording-and-check-spelling)** · Per 12 lingue di partenza SubNyx suggerisce possibili forme dei termini approvati nel glossario da verificare.
- **[Approva termini durante la modifica](#glossary-series-memory-and-translation-memory)** · Confronta nomi e termini proposti con la traduzione e approva o rifiuta ogni suggerimento nell’editor.
- **[Modifica tag](#review-two-files-without-video)** · Usa Solo testo per regolare posizioni ASS o indicazioni di pronuncia ruby. La revisione in tempo reale protegge la formattazione nascosta durante la modifica.
- **[Pagina di revisione autonoma](#review-two-files-without-video)** · Avvia l’editor locale dalla riga di comando con originale, traduzione e un CSV di revisione facoltativo.

**Qualità e leggibilità**

- **[Severità dei controlli](#check-the-translation-before-delivery)** · Scegli Tollerante, Normale o Professionale per i controlli locali indipendentemente dal profilo di qualità della traduzione.
- **[Numeri e battute](#check-the-translation-before-delivery)** · I controlli locali segnalano numeri cambiati, parentesi spaiate e possibili fusioni di battute di due persone.
- **[Passaggi non tradotti](#check-the-translation-before-delivery)** · Individua parole forse rimaste nella lingua di partenza e sistemi di scrittura inattesi.
- **[Risposte inattese](#check-the-translation-before-delivery)** · SubNyx cerca commenti dell’assistente, messaggi di errore, JSON estraneo e traduzioni sospettosamente identiche di battute diverse.
- **[Limiti ed equilibrio](#check-the-translation-before-delivery)** · Imposta limiti di velocità, durata e righe. Segnala righe sbilanciate o traduzioni troppo lunghe rispetto all’originale.
- **[Bilancia le righe](#check-the-translation-before-delivery)** · Quando è sicuro, SubNyx può ridistribuire le parole su due righe conservando tempi e stile.
- **[Interruzioni fuori posto](#check-the-translation-before-delivery)** · SubNyx segnala righe vuote o con sola punteggiatura e può correggere gli a capo nei dialoghi SRT semplici di due righe.
- **[Controlli Netflix per l’arabo](#check-arabic-dialogue-in-context)** · Segnala dialoghi che superano i limiti di lettura o violano le regole di punteggiatura e formato degli interlocutori. SubNyx ignora cartelli, canzoni e titoli riconosciuti.
- **[Abbrevia i dialoghi arabi](#check-arabic-dialogue-in-context)** · Con questi controlli attivi, chiedi una versione più breve per sottotitolo lungo. SubNyx verifica nomi, numeri, negazione e forme di cortesia prima di accettarla.
- **[Nomi e appellativi in arabo](#check-arabic-dialogue-in-context)** · Dall’inglese all’arabo i controlli locali segnalano possibili nomi mancanti e incongruenze di titoli, genere o duale senza riscrivere la bozza.
- **[Controllo finale](#how-subnyx-protects-subtitle-formatting)** · SubNyx ricontrolla testo e struttura dopo modifiche come la formattazione dei nomi o l’aggiunta di un credito.

**Revisioni e secondi pareri**

- **[Revisioni selettive](#choose-a-reviewer-or-check-an-existing-draft)** · Accurata e Qualità ottimale possono rivedere automaticamente le righe segnalate prima del salvataggio. SubNyx conserva la bozza se si perdono dettagli protetti.
- **[Revisore separato](#choose-a-reviewer-or-check-an-existing-draft)** · Scegli un altro servizio o modello per le revisioni selettive. SubNyx richiede il consenso esplicito per inviargli originale e bozza.
- **[Limite delle revisioni selettive](#choose-a-reviewer-or-check-an-existing-draft)** · Limita il totale delle revisioni dei sottotitoli, inclusi i ricontrolli più severi. SubNyx ricorda i consumi alla ripresa.
- **[Secondo parere con Qualità ottimale](#fast-balanced-refined-and-best-quality)** · Dopo il salvataggio questo profilo sperimentale invia a OpenRouter i sottotitoli più a rischio per una revisione a pagamento. Se la lingua di partenza è ignota, invia tutti quelli idonei.
- **[Revisione completa](#fast-balanced-refined-and-best-quality)** · Richiedi a OpenRouter un parere a pagamento per ogni sottotitolo idoneo con qualsiasi profilo. Con Qualità ottimale ottieni un’unica revisione approfondita.
- **[Modello per il secondo parere](#fast-balanced-refined-and-best-quality)** · Scegli un revisore OpenRouter per Qualità ottimale o Revisione completa. Per Qualità ottimale puoi anche regolare il ragionamento nel file di configurazione.
- **[Rivedi una bozza esistente](#choose-a-reviewer-or-check-an-existing-draft)** · Invia a OpenRouter i sottotitoli segnalati, un intervallo o tutti quelli idonei con il dialogo originale vicino per una revisione a pagamento.
- **[Budget di revisione](#choose-a-reviewer-or-check-an-existing-draft)** · Imposta limiti di richieste e token stimati per coppia di file. I consumi si accumulano tra sessioni. Puoi fermarti dopo la richiesta in corso.
- **[Riprendi una revisione bloccata](#choose-a-reviewer-or-check-an-existing-draft)** · Ricontrolla in locale una risposta salvata o rimuovi il rifiuto dopo aver risolto problemi di credito, accesso o frequenza. Nessuna azione reinvia il testo.
- **[Revisione con il tuo agente](#decide-which-suggestions-to-keep)** · Copia fino a dieci sottotitoli originali con le traduzioni nell’agente e incolla la risposta JSON in SubNyx per la convalida.
- **[Suggerimenti durante la riproduzione](#decide-which-suggestions-to-keep)** · Metti in pausa per confrontare una proposta con la scena, passa al prossimo sottotitolo irrisolto o visualizza l’anteprima della copia approvata.
- **[Correzioni collegate](#decide-which-suggestions-to-keep)** · Se alcune parole cambiano sottotitolo, accetta o rifiuta insieme le modifiche collegate per evitare omissioni o ripetizioni.
- **[Suggerimenti incerti](#decide-which-suggestions-to-keep)** · Esamina i sottotitoli per cui il revisore non ha trovato prove chiare di errore. SubNyx conserva la bozza.
- **[Salva le decisioni](#decide-which-suggestions-to-keep)** · Leggi ogni spiegazione e accetta o rifiuta la modifica. Riapri gli stessi file per continuare e salva le modifiche accettate in un altro file di sottotitoli.

</details>

<details>
<summary><strong>Recupero, automazione e configurazione · 32</strong></summary>

**Risposte, nuovi tentativi e traduttori di riserva**

- **[Rifiuta ID inattesi](#when-a-reply-skips-a-line)** · SubNyx può rilevare un ID sconosciuto nella risposta prima di ricostruire il file ed evitare di assegnare il testo per posizione.
- **[Recupera un blocco fallito](#when-a-reply-skips-a-line)** · SubNyx può spiegare l’errore al nuovo tentativo o dividere la richiesta. Le righe irrisolte possono conservare l’originale con un avviso.
- **[Attesa automatica](#when-a-job-goes-wrong)** · Se un servizio compatibile limita le richieste, SubNyx attende, riduce il parallelismo e lo aumenta gradualmente dopo le richieste riuscite.
- **[Traduttori di riserva](#compare-translators-and-choose-backups)** · Ordina i servizi alternativi e verifica chi ha ricevuto il dialogo se il primo ha fallito.

**Lavori e recupero**

- **[Anteprima della bozza](#job-history-reports-and-benchmarks)** · Alla fine di ogni blocco confronta le ultime battute originali con le traduzioni provvisorie prima dei controlli finali.
- **[Arresto sicuro o forzato](#job-history-reports-and-benchmarks)** · Sospendi e riprendi il lavoro, attendi la fine della richiesta in corso prima di fermarti o forza l’arresto in caso di blocco.
- **[Nuovi tentativi](#when-a-reply-skips-a-line)** · Consulta i conteggi separati dei tentativi di rete, dei blocchi ripetuti e delle suddivisioni nei dettagli del lavoro se disponibili.
- **[Risultati precedenti](#job-history-reports-and-benchmarks)** · Cerca lavori per file o stato, verifica il percorso di uscita di ogni episodio e archivia o ripristina i lavori conclusi.
- **[Lavori interrotti](#resume-a-season-or-retry-selected-files)** · Al riavvio SubNyx cerca i risultati salvati senza reinviare automaticamente richieste di traduzione.
- **[Ripresa per lingua](#when-a-job-goes-wrong)** · Con i punti di controllo attivi, riprendi ogni lingua di arrivo dai progressi compatibili salvati per gli stessi dati e impostazioni.
- **[Riprova un lavoro](#resume-a-season-or-retry-selected-files)** · Se scegli Riprova dopo un’interruzione, SubNyx verifica quali traduzioni concluse può riutilizzare in sicurezza prima di inviare altro lavoro.
- **[Riprendi una stagione](#resume-a-season-or-retry-selected-files)** · Usa l’ID dell’esecuzione precedente per gli episodi incompleti o riprova solo i file selezionati con errori o che richiedevano OCR.
- **[Ripeti un lavoro concluso](#resume-a-season-or-retry-selected-files)** · Avvia una traduzione separata con le impostazioni di uscita originali del lavoro.
- **[Recupero dopo un errore di salvataggio](#when-a-job-goes-wrong)** · Se il salvataggio di un singolo file fallisce, verifica episodio e traccia della copia recuperata prima di salvarla senza ritradurre.

**Rapporti, agenti e automazione**

- **[Rapporti per sottotitolo e lavoro](#job-history-reports-and-benchmarks)** · Esporta tempi, originale, traduzione e gravità degli avvisi per sottotitolo in CSV o salva un riepilogo JSON con percorsi e lingue.
- **[Rapporti per cartella](#job-history-reports-and-benchmarks)** · Filtra il rapporto HTML per stato o apri il CSV dei lavori allegato per confrontare i file.
- **[Cartelle per rapporti e progressi](#job-history-reports-and-benchmarks)** · Scegli percorsi diversi per rapporti e file di avanzamento mantenendo le traduzioni accanto agli originali.
- **[Terminale e script](#use-subnyx-with-an-ai-agent)** · Usa opzioni numerate per un file o una traccia video o automatizza traduzioni ripetibili su più cartelle con la CLI.
- **[Automazione JSON e MCP](#use-subnyx-with-an-ai-agent)** · Un agente può esaminare file, stimare costi, avviare lavori, seguire i progressi e recuperare rapporti con comandi strutturati o 23 strumenti MCP.
- **[Monitoraggio automatico](#reconnect-to-an-automated-job)** · Riutilizza la chiave di invio per una richiesta di avvio identica e riconnettiti con l’ID del lavoro dopo una disconnessione.
- **[Anteprima delle modifiche dell’agente](#reconnect-to-an-automated-job)** · Controlla le corrispondenze e usa l’ID di anteprima ricevuto per applicare la modifica a un altro file.
- **[Valuta le correzioni](#job-history-reports-and-benchmarks)** · Confronta i risultati con i tuoi registri di correzione tramite la CLI di benchmark e riutilizza i giudizi in cache.

**Interfaccia, installazione e assistenza**

- **[Interfaccia in dieci lingue](#more-help)** · Cambia lingua senza modificare le impostazioni di traduzione. Arabo e persiano hanno un’interfaccia da destra a sinistra.
- **[Navigazione da tastiera](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Passa al contenuto principale, spostati tra i comandi da tastiera e leggi un riepilogo testuale degli errori.
- **[Ricerca nella guida](#more-help)** · Trova una funzione nella Guida e vai al comando se disponibile.
- **[Installazione e riparazione su Windows](#install)** · Installa insieme Python, strumenti multimediali e OCR inglese. Riapri il programma di installazione per riparare o disinstallare SubNyx conservando di norma preferenze e cronologia.
- **[Dipendenze](#settings-tools-and-support)** · Individua strumenti mancanti come FFmpeg o MKVToolNix, installali dove possibile o consulta i comandi per il tuo sistema.
- **[Prepara l’OCR offline](#settings-tools-and-support)** · Scarica i file di lingua verificati prima di disconnetterti. Gestisci separatamente l’installazione OCR di Windows.
- **[Trasferisci preferenze](#settings-tools-and-support)** · Personalizza un solo lavoro o sposta le preferenze su un altro computer in JSON senza trasferire né sostituire le chiavi salvate.
- **[Recupera impostazioni](#settings-tools-and-support)** · SubNyx può aggiornare impostazioni precedenti e ripristinare un backup valido se il file attuale diventa illeggibile.
- **[Spazio e cronologia](#settings-tools-and-support)** · Controlla l’uso del disco, svuota le cache eliminabili, rimuovi vecchi registri e file temporanei e riduci la cronologia senza eliminare i sottotitoli completati.
- **[Diagnosi senza inviare dialoghi](#trace-a-failed-job)** · Trova gli eventi nei registri locali con l’ID di assistenza. Visualizza l’anteprima dello ZIP di assistenza che esclude testo dei sottotitoli e chiavi.

</details>

[Guarda la revisione in tempo reale](#live-review) · [Riferimento per funzioni e comandi](FEATURES.md) · [Guida per agenti IA](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Revisione in tempo reale

**Guarda la scena e correggi subito una battuta.** Attiva **Scorrimento automatico** per seguire la battuta corrente durante la riproduzione. Fai clic su una riga per andare a quel punto e mettere in pausa. Confronta l’originale con la traduzione e scegli **Applica modifica** per vedere subito il risultato. **Salva sottotitoli** crea una copia separata.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Scarica il video della revisione in tempo reale (MP4, 14,8 secondi)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Riproduzione, modifica e recupero](#video-playback-and-track-matching)

**Prova la scena di Beacon.** Apri [Beacon.mp4](../examples/beacon/Beacon.mp4), scegli [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) da modificare e [Beacon.en.srt](../examples/beacon/Beacon.en.srt) per il confronto. Modifica il sottotitolo 2 e salva una copia. Per confrontare la posizione del cartello, riproduci la scena con [Beacon.en.ass](../examples/beacon/Beacon.en.ass) e poi con [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Revisione in tempo reale.** Questo breve estratto affianca la traccia inglese a una traduzione italiana modificabile.

![Ran sullo schermo con la battuta inglese, la traduzione italiana e la riga selezionata](../assets/nyx/live-review-it.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## Come si traduce un sottotitolo

Nell’episodio 1223 di *Detective Conan*, Ran si accorge di aver lasciato il telefono in camera. Segui il sottotitolo **312** dalla traccia inglese al file salvato in italiano. **“Oh, no! Ho lasciato il telefono in camera!”**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-it-mobile.png"><img src="../assets/nyx/cue-timeline-it.png" width="1400" alt="Sottotitolo 312. Ran dice «Oh, no! I left my phone in the room!». La traduzione «Oh, no! Ho lasciato il telefono in camera!» conserva i 3,75 secondi originali e lo stile DCMain."></picture></p>

L’agente riceve la battuta di Ran, l’etichetta di chi parla e l’ID `312`. SubNyx usa l’ID per reinserire la traduzione italiana nello stesso evento con i tempi e lo stile `DCMain` originali. Con **Intelligente**, la richiesta può includere battute vicine. Alcuni sottotitoli richiedono marcatori di formattazione protetti.

<details>
<summary>Vedi come la richiesta rappresenta questa battuta</summary>

SubNyx 0.22.0 ha preparato questa parte della richiesta in locale. La richiesta completa include anche le istruzioni. Per questo esempio l’agente Codex ha fornito la traduzione tramite SubNyx. [Contenuto della richiesta](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Segui l’intera procedura ed esamina l’evento ASS</strong></summary>

![SubNyx legge i sottotitoli, separa i dialoghi, traduce a blocchi, controlla le risposte, ricostruisce il file e lo apre per la revisione](../assets/nyx/workflow-it.png)

![La battuta di Ran «Oh, no! I left my phone in the room!» diventa «Oh, no! Ho lasciato il telefono in camera!» con gli stessi tempi e lo stesso stile ASS.](../assets/nyx/parse-it.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### Come tradurre i sottotitoli ASS degli anime mantenendo i cartelli al loro posto?

Apri il file ASS o seleziona la traccia ASS del video. SubNyx traduce il testo e salva un ASS con tempi, stili e posizioni originali. A **00:42.60** dell’episodio 1223 di *Detective Conan*, tre scritte restano sulla lettera mentre la battuta di Ran appare in basso.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-it-mobile.png"><img src="../assets/nyx/sign-comparison-it.png" width="1400" alt="Tracce inglese e italiana nello stesso fotogramma. ATTORNEY e AVVOCATO appaiono accanto al testo giapponese. Il nome tradotto conserva l’inclinazione sotto la firma."></picture></p>

Confronta **ATTORNEY** e **AVVOCATO**. Le due parole terminano nello stesso punto accanto al testo giapponese. Il nome sotto la firma mantiene il colore blu e l’inclinazione. SubNyx conserva la posizione e lo stile di ogni scritta indipendentemente dal dialogo.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Come SubNyx protegge la formattazione dei sottotitoli

SubNyx conserva in locale la struttura del file. Una traccia WebVTT, per esempio, può contenere ID dei sottotitoli, tag vocali, stili e note. Il traduttore lavora sui dialoghi. Se un tag o un a capo deve accompagnare una frase, SubNyx può sostituirlo con un segnaposto e controllare dove ricompare nella risposta. Un segnaposto mancante indica un problema di formattazione anche se il testo è scorrevole.

Un disegno ASS può contenere coordinate al posto delle parole. SubNyx conserva il disegno e segnala gli eventi misti che potrebbero contenere dialoghi non tradotti. Verifica il risultato in un lettore con i caratteri previsti.

<a name="italics-and-other-inline-styles"></a>

### Corsivo e altri stili nel testo

In **Impostazioni avanzate → Stile e lessico**, **Rimuovi** è l’opzione predefinita per tutte le lingue nelle nuove installazioni. Elimina grassetto, corsivo, sottolineato e barrato nei dialoghi quando è sicuro. **Mantieni** conserva la gestione della formattazione. **Automatico** considera la scrittura di arrivo e le interruzioni rischiose all’interno delle parole. Le opzioni sono indipendenti dalla qualità e dal contesto intelligente. Lo stile di base può restare in corsivo e gli effetti complessi rimangono protetti.

<a name="names-text-direction-and-credits"></a>

### Nomi, direzione del testo e crediti

In **Stile e lessico** scegli come mostrare i nomi dei personaggi. Chiedi a un modello compatibile di usare parentesi o virgolette, formatta in locale solo i nomi approvati o disattiva i delimitatori. Per i sottotitoli da destra a sinistra verifica direzione automatica ASS e punteggiatura in un lettore. Le nuove traduzioni iniziano con `Translated by SubNyx` per tre secondi. Aggiungi un collaboratore al lavoro per mostrare il nome sotto, nello stesso sottotitolo. Per esempio, `--translator-note-text "Alex"` aggiunge `Contributor — Alex`. Solo una traduzione diretta da CLI con `--translator-note off` nasconde il credito visibile per quella esecuzione.

ASS, SSA e WebVTT contengono anche un identificativo SubNyx in un commento. SRT usa normali sottotitoli temporizzati. Un editor o una conversione di formato può eliminare l’attribuzione. Le vecchie etichette personalizzate e le impostazioni salvate che nascondevano il credito non influiscono più sulle nuove esportazioni.

In ASS/SSA solo il nuovo credito iniziale usa il 70% della dimensione del carattere dello stile `Default`. Gli stili condivisi restano invariati. In WebVTT il credito appare al 70% delle dimensioni abituali nei lettori che supportano gli stili per sottotitolo. Lo stile del credito SRT non cambia.

<a name="how-smart-context-works"></a>

## Come funziona il contesto intelligente

Apri **Impostazioni avanzate → Contesto e memoria → Contesto visibile al traduttore**. Nell’episodio 15 di *Let This Grieving Soul Retire!*, Krai dice «Non sapevo che i conigli delle sabbie potessero diventare così grandi». Appaiono due eventi `Top` prima che Sitri risponda «Beh, sono mostri». Per capire a chi si riferisce il «they» originale, aiuta vedere la battuta di tre sottotitoli prima, anche se la risposta apre un altro blocco.

| Impostazione | Cosa può accompagnare il blocco | Massimo di blocchi simultanei per file |
| --- | --- | ---: |
| **Nessuno** | Nessun dialogo vicino o cronologia in automatico. Restano possibili note esplicite, voci del glossario e indicazioni su chi parla. | 4 |
| **Righe vicine** | Dialogo originale fino a tre sottotitoli prima e dopo con le etichette disponibili di chi parla. Utile per brevi scambi. | 2 |
| **Intelligente** | Righe vicine e coppie recenti di originali e traduzioni accettate al primo passaggio di questo file. | 1 |
| **Completo** | Intelligente con più dialogo originale se c’è spazio. Provalo quando la risposta richiama diverse battute prima. | 1 |

Le impostazioni del fornitore e del lavoro possono ridurre questi limiti. Free invia solo i dialoghi. DeepL offre un’opzione separata per le battute originali adiacenti. Nessuno dei due usa la cronologia intelligente o le istruzioni sul cast.

**Come la modalità Intelligente prepara la richiesta.** Il primo blocco non ha traduzioni precedenti. Accettando i blocchi in ordine, SubNyx conserva le coppie recenti e privilegia l’ultima occorrenza di una battuta ripetuta. Sono bozze che possono richiedere correzioni umane.

1. SubNyx inserisce prima i termini approvati corrispondenti e poi considera stile, titolo e note. Metti i fatti essenziali all’inizio di **Note per il traduttore** o di un file di testo. Le note lunghe possono essere abbreviate. Se i termini da soli superano il limite, aumenta **Limite di dimensione del contesto** o riduci il blocco.
2. SubNyx riserva spazio alla coppia più recente che entra e aggiunge i sottotitoli originali vicini, dal più vicino. Con **200 token o meno**, un sottotitolo vicino ha la precedenza se c’è spazio.
3. Se hai attivato i riassunti, fino a tre recenti hanno la precedenza sulle coppie più vecchie. Completo prova ad aggiungere altro dialogo originale prima delle coppie meno recenti e amplia il contesto con lo spazio rimasto.

Il contesto parte da **800 token stimati per richiesta** ed è regolabile da 100 a 20.000. Un limite alto può ripetere molto testo a ogni richiesta. Verifica **Dati inviati → Dettagli del trasferimento** prima di iniziare, soprattutto se hai attivato titolo, genere e trama da un file `.nfo` accanto al video.

Il rapporto sull’uso del contesto mostra quanto dialogo è stato incluso e quali coppie recenti sono rimaste fuori. Consultalo prima di alzare il limite.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Spiega al traduttore la storia dietro i dialoghi

Nella prima scena qualcuno chiama un altro personaggio «Capitano». Potrebbero mancare battute precedenti che spieghino chi è. In **Traduci → Impostazioni avanzate → Contesto e memoria**, inserisci **One Piece** in **Nome della serie o del film**. In **Note per il traduttore** potresti scrivere quanto segue.

> Luffy guida i Pirati di Cappello di Paglia. Quando l’equipaggio lo chiama «Capitano», si riferisce al suo grado a bordo. Usa sempre gli stessi nomi per i membri dell’equipaggio.

Sei tu a fornire questi dati. Inserire solo il titolo non scarica una sinossi. Scrivi le note, carica un file di testo o Markdown o salva il contesto ricorrente in **Contesto del progetto**. Inserisci prima i dettagli essenziali. Un modello compatibile può usarli dal primo blocco anche con la cronologia automatica dei dialoghi disattivata.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Leggi la sinossi da un file multimediale locale

Se Kodi o Jellyfin ha già salvato un file `.nfo` accanto al video, attiva **Leggi titolo, genere e trama** per usarlo. L’opzione è disattivata inizialmente. SubNyx legge il file in locale e può inviare i dati scelti al servizio di traduzione come contesto. Controlla **Dati inviati → Dettagli del trasferimento** prima di iniziare.

<a name="carry-the-story-across-batches"></a>

### Mantieni il filo della storia tra i blocchi

Con **Intelligente** o **Completo**, attiva **Riassunto progressivo della storia** per far restituire a un modello compatibile un breve riepilogo insieme al blocco tradotto. Durante l’episodio SubNyx può includere fino a tre riassunti recenti se c’è spazio. Vengono generati durante la traduzione e consumano token extra. Un errore nel riassunto può influire sulle battute successive. Annota i fatti confermati.

<a name="keep-a-series-consistent"></a>

## Mantieni la coerenza di una serie

In **Progetti** crea un progetto o apri una cartella `.nyx-project`. Imposta lingue, valori predefiniti e contesto condiviso e scegli **Usa nell'area di lavoro**. Puoi regolare il lavoro corrente senza cambiare le impostazioni predefinite del progetto.

<a name="manage-and-recover-a-project"></a>

### Gestisci e recupera un progetto

Duplica il progetto prima di provare altre impostazioni. Archivia quelli finiti per toglierli dai lavori attivi. Se un progetto non si apre, usa **Project Doctor** per controllare file e database. Un backup valido può ripristinare impostazioni, cast o glossari danneggiati. Conserva un backup separato prima di spostare il progetto.

<a name="cast-lists-and-speaker-labels"></a>

### Elenchi del cast ed etichette di chi parla

In **Nomi e cast → Elenco del cast del progetto** inserisci nomi e alias o carica un JSON del cast. Usa `unknown` nel dubbio. **Anteprima modifiche** mostra aggiunte e rimozioni. **Applica a questo progetto** sostituisce l’elenco salvato. Per un solo file usa **Contesto e memoria → Elenco del cast** o carica lì un JSON o CSV.

![Contesto intelligente, titolo della serie e tre personaggi inseriti a mano per l’episodio 15](../assets/nyx/context-it.png)

*Abbiamo inserito a mano Krai, Tino e Liz per questo file. Lascia come sconosciuti i dati incerti.*

SubNyx legge i nomi di chi parla in ASS e WebVTT. Per SRT inserisci solo nomi confermati in **Parlanti noti in questo SRT**. SubNyx può separare dal dialogo un’etichetta iniziale confermata. Nella scena del telefono `RAN` indica chi ha parlato. Per identificare il destinatario servono altri indizi. Lascia vuoto il campo SRT per mantenere le etichette nel dialogo.

Nelle [lingue di arrivo supportate](PROJECT_CAST.md) una corrispondenza nel cast può indicare il genere di chi parla o di una persona citata. Le voci sconosciute non danno indicazioni di genere. L’elenco facoltativo della scena include i personaggi riconosciuti che parlano o sono citati nel blocco o fino a due sottotitoli prima o dopo.

<a name="build-a-cast-list-from-subtitles"></a>

### Crea il cast dai sottotitoli

Parti da una bozza locale dei nomi ricorrenti con iniziale maiuscola. Controlla ogni candidato e raggruppa gli alias della stessa persona. Il genere è inizialmente sconosciuto. Se chiedi suggerimenti all’IA, fissa prima un limite di spesa e verifica quali estratti dei sottotitoli possono lasciare il computer. Controlla le proposte e visualizza l’anteprima prima di sostituire l’elenco del progetto.

<a name="who-speaks-and-who-is-listening"></a>

### Chi parla e chi ascolta

Due righe con trattino iniziale nello stesso sottotitolo possono rappresentare due interlocutori. SubNyx può indicare a un modello compatibile quanti turni ha rilevato. In alcuni dialoghi dall’inglese all’arabo, un appellativo seguito da un cambio di interlocutore dà anche indizi su chi ascolta. La sola corrispondenza nel cast non identifica il destinatario.

<a name="glossary-series-memory-and-translation-memory"></a>

### Glossario, memoria della serie e memoria di traduzione

Quando importi una memoria di traduzione, verifica progetto e coppie linguistiche nell’anteprima. Un file a due colonne usa la lingua di partenza e l’unica lingua di arrivo del progetto. Per più lingue di arrivo compila la colonna `target_language` per ogni riga.

- **Termini → Glossario → Aggiungi voce**. Inserisci originale, traduzione preferita e coppia linguistica. Seleziona **Approvato** e salva. Le corrispondenze guidano il modello e i controlli. Puoi [limitare una voce a un intervallo di sottotitoli](SOURCE_EVIDENCE.md) se vale per una sola scena.
- **Suggerimenti per il glossario a fine lavoro**. **Su questo computer** cerca termini ricorrenti in locale. **Con IA** aggiunge una richiesta di analisi per lingua di arrivo. I modelli compatibili possono anche proporre termini nei blocchi usando token di uscita aggiuntivi. Verifica le proposte prima di approvarle.
- **Verifica la grafia nel contesto**. Apri originale e traduzione in **Revisione in tempo reale → Solo testo**. Se ci sono più glossari, scegli quello pertinente. Controlla esempi e codici lingua, modifica e approva la grafia o rifiuta la proposta. Seleziona quel glossario per un lavoro successivo. L’approvazione lascia invariati i sottotitoli attuali.
- **Memoria di traduzione**. Approva una traduzione completa per riutilizzarla quando coincidono originale normalizzato, coppia linguistica e contesto vicino. Una voce senza contesto resta un suggerimento. Per lavori separati in una stagione attiva **Memoria della serie** e usa lo stesso titolo per condividere in locale cast, termini approvati e memoria. Le traduzioni del glossario sono specifiche per ogni coppia linguistica.

<a name="choose-where-a-term-applies"></a>

### Scegli dove applicare un termine

Una parola può essere un nome proprio in una scena e un nome comune nella successiva. Limita la traduzione all’intervallo pertinente nel JSON del glossario. Per varianti regionali verifica anche la coppia linguistica. Controlla gli alias prima di approvare voci con la stessa grafia.

Nella terminologia del progetto visualizza l’anteprima delle importazioni CSV, JSON o TMX e decidi quali conflitti ignorare o sostituire. Si possono unire solo voci compatibili del glossario senza alias. Prevale la prima traduzione selezionata, quindi verifica l’ordine.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Riutilizza una battuta o confronta frasi simili

Una risposta breve può avere significati diversi in due scene. Il riutilizzo automatico richiede una voce approvata e la corrispondenza di originale normalizzato, coppia linguistica e contesto vicino. Nella stessa scena SubNyx può anche evitare di tradurre due volte uno scambio identico se gli indizi rilevanti coincidono.

Per una corrispondenza parziale controlla numeri, maiuscole e negazione prima di copiare. Un indice accelera le ricerche nelle grandi memorie SQLite locali. Se cambi l’originale o le lingue di una voce salvata, resterà solo un suggerimento.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### Come mantenere coerenti i nomi dei personaggi per tutta la stagione?

Usa lo stesso titolo della serie per tutti gli episodi e attiva **Memoria della serie**. Aggiungi i personaggi al cast. Nella versione 0.22.0 le proposte del glossario attendono la tua revisione alla fine di ogni lavoro. Approva le grafie che preferisci e scegli quel glossario per l’episodio successivo.

Visualizza l’anteprima delle modifiche al cast e importa o esporta termini approvati per coppia linguistica. Per i vecchi termini senza indicazioni di lingua scegli la coppia prima di copiarli. Le approvazioni esistenti restano valide. La memoria scelta per un lavoro prevale su quella della serie e le voci corrispondenti del suo glossario hanno priorità sui termini condivisi.

<a name="check-a-season-for-inconsistencies"></a>

### Individua incoerenze nella stagione

Usa l’analisi locale dei termini della stagione per raccogliere nomi ricorrenti e approvare le grafie. Dopo la traduzione esegui il controllo di coerenza del progetto per trovare termini omessi o battute non tradotte. Leggi il dialogo vicino prima di applicare correzioni a copie separate.

Filtra per file o testo. Se due grafie sono intenzionali, registra una variante accettata o ignora l’avviso. Se c’è un errore, controlla il sottotitolo segnalato. SubNyx verifica i file esaminati prima di salvare una copia corretta.

<a name="fast-balanced-refined-and-best-quality"></a>

## Veloce, Bilanciata, Accurata e Qualità ottimale

Per un episodio inizia con **Traduci → Qualità → Bilanciata**. Se ti serve una bozza per individuare battute omesse dopo l’OCR, prova **Veloce**. I profili cambiano il modo in cui SubNyx raggruppa i dialoghi, cosa vede un traduttore IA compatibile e come viene controllata la bozza.

| Profilo | Token per blocco¹ | Contesto | Controlli locali | Quando usarlo |
| --- | ---: | --- | --- | --- |
| **Veloce** | 1.500 | Nessuno | Tollerante | Prima lettura di un file lungo. Blocchi grandi possono ridurre richieste e istruzioni ripetute. |
| **Bilanciata** | 900 | Intelligente | Normale | Dialogo quotidiano. Una risposta a inizio blocco può tenere conto della domanda precedente. |
| **Accurata** | 600 | Intelligente | Professionale | Controllo più accurato prima della modifica. SubNyx può chiedere revisioni dei sottotitoli segnalati e tenere automaticamente quelle che superano i controlli. Blocchi piccoli e nuovi tentativi possono costare di più. |
| **Qualità ottimale (sperimentale)** | 600 | Intelligente | Professionale | Per valutare un secondo parere. Dopo Accurata, SubNyx salva i sottotitoli e invia originali e bozze selezionati a maggior rischio a un revisore OpenRouter. |

¹ Budget indicativo per il dialogo. Contano anche istruzioni, contesto e risposte. La tabella mostra i valori predefiniti per modelli che accettano istruzioni. Verifica i valori effettivi se usi un progetto o impostazioni salvate.

**Quanto deve leggere il revisore?** Qualità ottimale include tutti i sottotitoli idonei se SubNyx non identifica la lingua di partenza. Anche **Controlli di qualità → Revisione completa** li seleziona tutti. Con Qualità ottimale ottieni un’unica revisione approfondita dell’insieme. Con gli altri profili, una revisione standard. Entrambe le opzioni richiedono una chiave OpenRouter e possono comportare costi anche con un traduttore locale. Scegli il modello di revisione o lascia il campo vuoto per usare quello configurato. Apri **Revisione** per accettare o rifiutare i suggerimenti e salvare una copia separata. Anche una revisione in più può lasciarsi sfuggire un cambio di interlocutore o una battuta spiritosa.

![Dall’inglese all’italiano · OpenRouter · Bilanciata](../assets/nyx/quality-it.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Dimensione dei blocchi, confini delle scene e velocità

In **Impostazioni avanzate** modifica separatamente dimensione dei blocchi, contesto e severità dei controlli. Cambiare profilo conserva le impostazioni modificate.

- **Traduttore, velocità e costo** → **Blocchi**. **Per scena** divide alle pause che scegli. Per interviste con lunghe pause tra risposte brevi prova **Compatto** per raggruppare più dialogo mantenendo le divisioni nei silenzi prolungati. **Dimensione fissa** ignora le pause. Tutti e tre conservano i tempi originali. Confronta il piano dei blocchi e la stima dei costi prima di iniziare. Nuovi tentativi, riparazioni e lingue aggiuntive possono aumentare il totale.
- **Controlli di qualità**. Scegli **Limiti personalizzati** in **Regole di velocità di lettura** per segnalare righe che superano i limiti di caratteri o velocità. I controlli locali non consumano token del fornitore. Per le revisioni selettive puoi anche limitare i passaggi sui sottotitoli o autorizzare un altro revisore. Il limite vale solo per le revisioni selettive.

Regola i blocchi simultanei e l’attesa tra richieste separatamente dal numero di file in corso. Intelligente e Completo elaborano i blocchi in ordine in ogni file per sfruttare le traduzioni precedenti.

<a name="limit-the-complete-request"></a>

### Limita l’intera richiesta

Imposta `--request-token-limit` per includere istruzioni, contesto, dialogo, spazio per la risposta e margine di sicurezza. Confronta il piano dei blocchi risultante prima di tradurre. Il limite di token per richiesta non limita la spesa per l’episodio.

<a name="tone-formality-and-arabic-agreement"></a>

### Tono, formalità e concordanza in arabo

**Stile e lessico**. Scegli Naturale, Formale, Anime o Letterale per orientare la formulazione. Dall’inglese all’arabo con traduttori IA compatibili, **Standard** usa il contesto, **Controllo intelligente** può chiedere al modello di ricontrollare concordanze dubbie e **Rigoroso** aggiunge indicazioni per sottotitolo e usa il maschile se il genere di una persona resta incerto. Rigoroso può aggiungere molti token di ingresso.

<a name="check-the-translation-before-delivery"></a>

## Verifica la traduzione prima della consegna

Inizia dal testo mancante e dai tag danneggiati. Poi filtra per velocità di lettura e righe lunghe. Infine leggi i sottotitoli consecutivi. Una battuta può superare tutti i controlli strutturali e rivolgersi comunque alla persona sbagliata.

- **Leggibilità** misura caratteri al secondo (CPS), caratteri per riga (CPL) e numero di righe. Adatta i limiti al pubblico. Una riga lunga può richiedere un a capo migliore o meno parole.
- **Coerenza** aiuta a trovare nomi scritti in più modi tra gli episodi. Verifica chi parla, il glossario approvato e il contesto prima di sostituire testo su più righe.
- **Secondi pareri** possono segnalare una bozza debole o proporre una correzione che cambia il significato. Confronta entrambe con l’originale, accetta o rifiuta i suggerimenti e salva le decisioni.
- **Consegna** può includere sottotitoli tradotti, una copia bilingue e rapporti di revisione. Usa il CSV per sottotitolo per localizzare gli avvisi, HTML per la lettura e JSON per l’automazione. Tratta come riservati i rapporti che contengono sottotitoli.

Imposta limiti separati per lunghezza, velocità di lettura e durata. Controlla gli avvisi su numeri cambiati, passaggi non tradotti e battute perse. Quando possibile, la ridistribuzione può spostare l’a capo tra parole senza modificare i tempi.

<a name="check-arabic-dialogue-in-context"></a>

### Verifica i dialoghi arabi nel contesto

Traducendo dall’inglese all’arabo verifica chi parla e lo scambio precedente prima di giudicare un titolo, un genere o un duale. Un avviso di nome mancante invita a leggere la battuta. La bozza resta intatta.

I controlli facoltativi **Netflix Arabic** si basano sulla guida pubblica Arabic Timed Text Style Guide. Generano avvisi su righe lunghe, punteggiatura e formato degli interlocutori nei dialoghi. Se attivi l’abbreviazione, può richiedere una versione più concisa di una riga lunga. Verifica il senso anche se supera i controlli su nomi, numeri, negazione e appellativi.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Scegli un revisore o controlla una bozza esistente

Per le revisioni selettive scegli un revisore e limita quanti sottotitoli può controllare. Un revisore separato può ricevere originale e bozza. Per una traduzione esistente confronta i due file in revisione e seleziona righe segnalate, un intervallo o l’intero file. Verifica destinazione, limite di richieste e token stimati prima di autorizzare la revisione online. Accetta o rifiuta ogni suggerimento.

Per le bozze esistenti i consumi di revisione possono accumularsi tra sessioni. Controlla le richieste rimanenti e il budget stimato di token. Consulta i consumi precedenti o ricontrolla una risposta salvata senza un’altra richiesta a pagamento.

<a name="decide-which-suggestions-to-keep"></a>

### Decidi quali suggerimenti tenere

Se il revisore sposta parole tra sottotitoli vicini, accettare metà correzione può ripetere o perdere una frase. Esamina insieme le modifiche collegate. Metti in pausa la scena per confrontare bozza, proposta e motivazione. Puoi rimandare le righe dubbie, riaprire gli stessi file e salvare le modifiche accettate in un nuovo file di sottotitoli.

Per consultare il tuo agente copia fino a dieci battute originali con le traduzioni. Verifica dove le invii. Incolla la risposta JSON in SubNyx per la convalida prima di decidere cosa tenere.

<a name="video-playback-and-track-matching"></a>

### Riproduzione video e abbinamento delle tracce

Scegli tracce incorporate o sottotitoli corrispondenti accanto al video oppure usa **Aggiungi sottotitoli** per aprire un altro file. Se una traccia divide una frase in due, la numerazione può divergere dall’altra. SubNyx abbina in base ai tempi. Un trattino indica che manca una corrispondenza affidabile. Verifica traccia e tempi prima di modificare.

Se il browser lo richiede, SubNyx può preparare in locale una copia temporanea per la riproduzione. ASS e SSA usano libass per il testo formattato. I caratteri mancanti possono cambiarne l’aspetto. Le righe SRT e WebVTT sovrapposte si impilano come testo semplice.

<a name="follow-playback-or-jump-to-a-line"></a>

### Segui la riproduzione o vai a una battuta

Con **Scorrimento automatico** l’elenco segue il video e mantiene visibile il sottotitolo corrente. Fai clic su un lato della riga per andare a quel punto e mettere in pausa. Modifica, ricerca e scorrimento sospendono il movimento per tenere ferma la riga. Riattiva l’opzione per seguire il video.

<a name="apply-an-edit-and-save-a-copy"></a>

### Applica una modifica e salva una copia

Correggi la traduzione e fai clic su **Applica modifica**. Il lettore mostra subito la modifica e SubNyx salva una bozza locale di recupero. Riproduci la battuta o usa **Annulla** e **Ripeti**. Scegli **Salva sottotitoli** per creare un file `.reviewed` separato o **Salva tutte le tracce modificate** per più tracce. Sottotitoli originali e video restano intatti.

<a name="recover-a-review-draft"></a>

### Recupera una bozza di revisione

Riapri lo stesso video e la stessa traccia. Se corrispondono più bozze locali, verifica quale versione ripristinare. Confronta le righe segnalate di una vecchia bozza con l’originale attuale prima di confermarle. Le modifiche restano in bozza finché non salvi una copia rivista.

<a name="review-two-files-without-video"></a>

### Rivedi due file senza video

Apri **Solo testo**, carica originale e traduzione e filtra per avviso o cerca in entrambe le colonne. Espandi una riga per vedere dialoghi vicini, interlocutori e termini approvati. Puoi anche esaminare i tag di posizione ASS o le annotazioni ruby. Dopo aver modificato i tag, controlla la resa della riga. [Comandi e scorciatoie di revisione](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Correggi testo ripetuto e controlla l’ortografia

In **Solo testo** scegli sottotitoli selezionati, risultati filtrati o tutti. Inserisci una sostituzione o carica un profilo JSON. Le regole si applicano dall’alto in basso. Scegli **Anteprima modifiche**, controlla le corrispondenze e premi **Applica anteprima**. Se serve annulla tutto il gruppo. Salva le regole come profilo per altri episodi.

Controlla l’ortografia in locale su un massimo di 100 sottotitoli alla volta. L’inglese americano è incluso. Per altre lingue seleziona un file Hunspell `.aff` accanto al relativo `.dic` e conferma la lingua. Carica un glossario approvato e inserisci l’ID di un sottotitolo originale per cercare possibili forme delle parole.

<a name="start-with-a-file-or-a-season"></a>

## Inizia con un file o una stagione

1. In **Traduci** scegli **File di sottotitoli**, **Sottotitoli in un video** o **Cartella di file**. Seleziona la sorgente e premi **Controlla**. Per un episodio verifica che la traccia contenga il dialogo completo. Una traccia forzata può contenere solo cartelli.
2. Imposta le lingue di partenza e arrivo. Se una traccia ha l’etichetta sbagliata, selezionala esplicitamente. Per sottotitoli in formato immagine verifica prima l’OCR locale e i dati linguistici. Un nome letto male può propagarsi a tutte le fasi successive.
3. Scegli traduttore e profilo di qualità. Verifica il piano dei blocchi e i dati che possono lasciare il computer. Per pianificare seleziona **Stima solo il costo, senza tradurre**. Per tradurre deseleziona l’opzione e avvia dopo aver controllato destinazione e costo.
4. Per una stagione verifica file selezionati, sottotitoli esistenti e motivi delle esclusioni. I lavori su cartelle conservano sempre i file esistenti. Scegli **Traduci tutto** per creare nuove copie. Segui ogni episodio in **Lavori**. Poi apri il percorso indicato da SubNyx, soprattutto se è servita una copia numerata.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Scegli una traccia e leggi sottotitoli in formato immagine

Imposta **Da** prima di scegliere la traccia del video. **Auto** cerca prima un’etichetta di lingua corrispondente e poi considera le tracce senza etichetta. Scegli il numero della traccia se l’etichetta è errata. Per testo illeggibile confronta i campioni locali di codifica prima di tradurre.

Per PGS o SUP scegli la lingua visibile nelle immagini. In **Revisione in tempo reale → Con video** seleziona la traccia di immagini e premi **Esegui OCR**. Usa **Prossimo problema OCR** ed **Esamina bitmap originale** per verificare parole dubbie. Completa i sottotitoli vuoti, salva l’SRT corretto e usalo come sorgente della traduzione.

Per immagini difficili SubNyx può riprovare con contrasto e impaginazione diversi. Scegli la lingua sullo schermo e, per il cinese, la grafia corretta. Riutilizza i risultati OCR per un’altra traduzione o usa l’SRT corretto per evitare di ripetere un errore di riconoscimento.

<a name="folder-filters-and-multilingual-output"></a>

### Filtri delle cartelle e risultati multilingue

Scegli se includere le sottocartelle e quando saltare le traduzioni esistenti. Dopo l’analisi filtra per stato per capire perché SubNyx ha saltato un episodio. Nascondere un file selezionato lo mantiene selezionato. Torna a **Tutti gli stati** per controllare l’intera selezione.

Imposta **File alla volta** da 1 a 4. OCR, memoria condivisa e alcuni fornitori richiedono l’elaborazione sequenziale. Inserisci codici come `fr, ja` in **Altre lingue di destinazione**. Ogni lingua aggiunge un passaggio di traduzione e un file separato. In **Stile e lessico** mostra l’originale sopra ogni traduzione senza richieste extra.

<a name="protect-existing-subtitles"></a>

### Proteggi i sottotitoli esistenti

Di norma SubNyx salva i sottotitoli in UTF-8 accanto all’originale con la lingua di arrivo nel nome del file. I sottotitoli di testo conservano il formato. Quelli in formato immagine e le tracce mov_text estratte usano SRT. Nei lavori su cartelle cerca una copia numerata se il nome previsto esiste già. Verifica il percorso di ogni destinazione prima di aprirla.

<a name="choose-a-translation-service"></a>

## Scegli un servizio di traduzione

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### Posso tradurre un file SRT in italiano gratis o offline?

Apri l’SRT, scegli **Italiano** come lingua di arrivo e seleziona un servizio. Alcuni servizi di IA online addebitano i consumi.

- **Free** invia i dialoghi a un traduttore online senza chiave API.
- Per **tradurre offline**, installa un pacchetto Argos per la tua coppia linguistica o usa un modello che supporti entrambe le lingue tramite Ollama o un server locale. Scarica prima il necessario. Usa revisori e traduttori di riserva locali o disattivali.

<a name="which-service-fits-your-project"></a>

### Quale servizio fa per il tuo progetto?

| Se vuoi… | Scegli | Verifica prima |
| --- | --- | --- |
| Tradurre rapidamente senza chiave | Free | I dialoghi vanno online a Google Traduttore tramite accesso non ufficiale e forse a MyMemory. Non accetta istruzioni. |
| Controllare modello e istruzioni | OpenAI, OpenRouter, Gemini o un endpoint compatibile | Modello, prezzo, instradamento verso il server e servizi di riserva facoltativi. |
| Un’API di traduzione diretta | DeepL, Google Cloud, Azure o LibreTranslate | Coppia linguistica supportata, piano dell’account, limiti e stato attuale dei test del servizio. |
| Usare una sessione di agente esistente | Codex, Hermes o Claude Code | Accesso, quota e dati che il servizio dell’agente può ricevere. |
| Tradurre sul computer | Coppia Argos installata o server di modelli locale | Verifica l’endpoint e disattiva servizi di riserva esterni, analisi IA e revisione online. Installare il modello può richiedere internet. |

<a name="check-a-provider-before-translating"></a>

### Verifica il fornitore prima di tradurre

In **Fornitori** verifica le lingue supportate e scegli endpoint e modello. Conserva la chiave per questa sessione o usa l’archivio credenziali del sistema se disponibile. Una chiave salvata, una connessione riuscita e una prova di traduzione precedente indicano cose diverse. La prova facoltativa con tre sottotitoli invia un campione al fornitore e può consumare quota.

Per OpenRouter controlla l’ordine dei server e se altri possono subentrare. Nei modelli compatibili aumentare l’impegno di ragionamento può allungare l’attesa e aumentare i consumi fatturabili. Ricontrolla i prezzi quando cambi modello.

<a name="compare-translators-and-choose-backups"></a>

### Confronta traduttori e scegli alternative

Apri un progetto e scegli **Confronta traduttori**. Seleziona sottotitoli di testo, una lingua di arrivo e almeno due fornitori configurati. Verifica la stima prima di confermare. Ogni fornitore riceve gli stessi 3–20 sottotitoli iniziali e può addebitare il campione. Valuta i risultati e scegli il fornitore predefinito del progetto.

In **Traduttore, velocità e costo** elenca i **Traduttori di riserva** separati da virgole. Un’alternativa può ricevere i dialoghi se il servizio principale fallisce. **Instradamento OpenRouter** controlla quali server offrono lo stesso modello. Imposta un ordine o privilegia prezzi bassi o risposte rapide.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Stima i costi e verifica quali dati lasciano il computer

**Una stima reale per 522 sottotitoli.** Con inglese → arabo, OpenRouter, Bilanciata e Intelligente, SubNyx ha stimato **35 blocchi al primo passaggio** per l’episodio 15 di *Let This Grieving Soul Retire!*. Senza un prezzo indicato, il costo è rimasto sconosciuto. La schermata è stata acquisita prima dell’invio. Cambiare modello o contesto, aggiungere una lingua o riprovare può modificare il totale.

![Stima locale di 35 blocchi per 522 sottotitoli. Prezzo sconosciuto e opzione di sola stima attiva.](../assets/nyx/estimate-it.png)

Apri **Dati inviati → Dettagli del trasferimento** per ogni lingua di arrivo. Il servizio configurato può ricevere dialoghi, ID, marcatori di formattazione, metadati selezionati e contesto pertinente. La revisione può inviare originale e bozza. Il video resta sul computer. Dopo l’esecuzione confronta i consumi registrati con gli addebiti del fornitore. [Disponibilità e limiti dei fornitori](PROVIDER_STATUS.md)

Per prezzi personalizzati inserisci tariffe separate per milione di token di ingresso e uscita. Dopo la traduzione confronta i consumi registrati con la stima e la fattura del fornitore. Se mancano dati sui consumi, alcuni costi possono restare ignoti.

<a name="when-a-job-goes-wrong"></a>

## Se un lavoro non va come previsto

| Cosa è successo | Cosa fa SubNyx | Cosa controllare dopo |
| --- | --- | --- |
| Sottotitoli salvati con revisione incompleta | Ha conservato traduzione valida e modifiche accettate. La revisione facoltativa si è fermata. | Apri il file salvato. Se la risposta è andata persa, controlla i consumi presso il fornitore prima di chiedere un’altra revisione. |
| Un file completato riappare nella coda della cartella | Il testo breve può essere difficile da identificare. L’analisi bilingue richiede anche la corrispondenza delle righe originali e non verifica tracce incorporate o sottotitoli in formato immagine. | Controlla il file salvato e deseleziona gli elementi completati prima di iniziare per evitare di pagare due volte. |
| Manca una traduzione | Conserva le risposte valide quando possibile e richiede gli ID mancanti. Può dividere un blocco fallito. | Verifica sottotitoli irrisolti e numero di tentativi. Ripetere le richieste può costare. |
| Un servizio ha limitato le richieste | Le connessioni compatibili rispettano le attese e riducono il parallelismo. | Verifica quota e servizi di riserva prima di riprovare. Un’alternativa può essere un altro destinatario. |
| La connessione è caduta dopo l’invio | Il fornitore potrebbe aver elaborato la richiesta. | Verifica la sua attività prima di reinviare. L’assenza di conferma non garantisce che il costo sia zero. |
| Hai interrotto il lavoro a metà | I punti di controllo compatibili conservano il lavoro concluso per lingua. | Riprendi con gli stessi dati e impostazioni. Conserva i progressi incompatibili e controlla i costi prima di ricominciare. |
| Traduzione completata ma destinazione non disponibile | Un lavoro fallito su un solo file può avere una copia di recupero verificata. | In **Lavori** usa **Trova copie recuperate** e **Salva copia recuperata** prima di **Riprova**. Conserva i file di recupero se la verifica fallisce. |
| Una frase suona male | I controlli locali possono segnalarla o lasciarla invariata. | Confronta originale, OCR, interlocutore, termini, bozza e testo salvato. Correggi in revisione. Modifica i dati riutilizzabili del progetto solo se ci sono riscontri. |

[Recupero e ripristino della versione precedente](ADVANCED_USAGE.md) · [Limiti noti](../KNOWN_LIMITATIONS.md) · [Diagnostica e assistenza](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Quando una risposta salta una riga

Se manca una riga in un blocco, le altre risposte conservano i propri ID. SubNyx può mantenere le risposte valide, chiedere gli ID mancanti e dividere una richiesta fallita in gruppi più piccoli. Controlla anche ID inattesi, marcatori danneggiati e commenti estranei del modello. Cerca testo originale ancora da tradurre nelle righe irrisolte.

Verifica il numero di tentativi. Un nuovo tentativo di rete ripete la richiesta, uno di convalida chiede una risposta utilizzabile e una suddivisione crea richieste più piccole. Tutti possono incidere sulla fattura.

<a name="resume-a-season-or-retry-selected-files"></a>

### Riprendi una stagione o riprova i file selezionati

Dopo il riavvio controlla prima i file completati e le copie recuperate. Per una cartella interrotta usa l’ID dell’esecuzione precedente e mantieni gli stessi dati e impostazioni. SubNyx verifica i progressi salvati prima di continuare. Se solo pochi episodi hanno avuto problemi, seleziona quei file dopo aver risolto errori come dati OCR mancanti. Ripetere un lavoro concluso avvia una nuova traduzione.

<a name="job-history-reports-and-benchmarks"></a>

### Cronologia dei lavori, rapporti e benchmark

Durante la traduzione apri il lavoro per vedere la bozza e seguire i progressi di ogni file. Puoi sospendere, continuare o fermare il lavoro. Verifica quali file sono finiti prima di riprovare solo quelli falliti.

Con un solo ingresso la percentuale conta i sottotitoli accettati in tutte le lingue di arrivo. I nuovi tentativi non contano due volte. Resta sotto il 100% durante controlli di qualità e salvataggio. Raggiunge il 100% solo quando tutti i risultati sono salvati senza sottotitoli irrisolti. I lavori su cartelle mostrano il conteggio dei file.

Se il browser perde la connessione scegli **Riconnetti** per controllare lo stesso lavoro. Se non arriva conferma dell’invio, apri **Lavori** e cerca l’originale prima di riprovare. Chiudere l’avviso lascia il lavoro in esecuzione sul server se è già partito. Reinviare il file potrebbe costare il doppio.

Cerca in **Lavori** per nome file o filtra per stato. Espandi un lavoro per vedere file e costi. Prima di tradurre scegli i rapporti CSV, JSON o HTML disponibili in **File di output**. In un progetto **Confronta traduttori → Matrice delle prestazioni dei fornitori** mostra richieste, token e costi registrati per fornitore. Anche consumi ignoti possono essere addebitati.

Per un [benchmark privato](BENCHMARK.md) basato sui registri delle correzioni esegui `subnyx benchmark verify --data FOLDER` prima di confrontare i punteggi. La valutazione usa di norma giudizi in cache. Un valore positivo di `--max-usd` consente richieste a pagamento a OpenRouter.

<a name="install"></a>

## Installazione

[Novità della versione 0.22.0](../CHANGELOG.md) · **Prima si chiamava Nyx AI Translator.** [Modifiche della versione 0.21.0](MIGRATION_V0.21.0.md).

Scegli `SubNyx-0.22.0-Public-Source.zip` da [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), confronta il suo SHA-256 con `SHA256-DOWNLOADS.txt` su quella pagina ed estrailo in una cartella con permessi di scrittura. L’installazione richiede internet per le dipendenze. [Vuoi aggiornare? Fai prima un backup.](#upgrade-an-existing-python-installation)

**Windows** · Fai doppio clic su `1 - Install SubNyx.cmd`. Installa le dipendenze e apre l’interfaccia web locale. In seguito usa `2 - Open SubNyx Web GUI.cmd` o `3 - Open SubNyx CLI Menu.cmd`. Consulta la [guida rapida per Windows](../WINDOWS_QUICK_START.md).

**macOS e Linux** · Usa CPython 3.11–3.13 con `venv`. Su macOS con Homebrew esegui `brew install python@3.12` e usa `python3.12` al posto di `python3` nei comandi seguenti. Su Debian con una versione di Python supportata installa `python3-venv`. Esegui dalla cartella estratta.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Per video e tracce incorporate aggiungi FFmpeg e FFprobe. MKVToolNix è facoltativo. I sottotitoli in formato immagine PGS/SUP richiedono Tesseract e i dati linguistici corrispondenti per la conversione in SRT tramite OCR locale. L’installazione completa di Windows include questi strumenti e l’OCR inglese. Consulta gli [strumenti nativi](ADVANCED_USAGE.md#native-media-tools) e i [limiti per piattaforma](../KNOWN_LIMITATIONS.md).

Per installare come pacchetto Python scegli `nyx_ai_translator-0.22.0-py3-none-any.whl` o la distribuzione sorgente `nyx_ai_translator-0.22.0.tar.gz`. Installa [il wheel locale](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) in un ambiente virtuale. Scarica lo ZIP completo per gli script di avvio di Windows.

<a name="upgrade-an-existing-python-installation"></a>

### Aggiorna un’installazione Python esistente

I nuovi comandi `subnyx`, `subnyx-gui` e `subnyx-mcp` funzionano insieme a `nyx-translator`, `nyx-translator-gui` e `nyx-translator-mcp`. Script di avvio, profili, progetti e cronologia restano al loro posto. Mantieni il nome del pacchetto Python `nyx-ai-translator` e i nomi attuali delle cartelle.

**Torni alla versione 0.20.4?** Il vecchio lettore potrebbe non riconoscere i nuovi crediti SRT, soprattutto dopo il passaggio a un altro computer. Mantieni disattivata la sovrascrittura, escludi i file completati e verifica l’anteprima del blocco prima di qualsiasi invio. Consulta [migrazione e ripristino](MIGRATION_V0.21.0.md) per evitare doppi addebiti.

Salva le bozze, chiudi SubNyx e fai un backup privato di profilo, progetti, sottotitoli e progressi. Conserva il programma di installazione precedente. Segui la guida ad [aggiornamento, riparazione e ripristino](ADVANCED_USAGE.md#upgrade-an-existing-python-installation) e verifica le preferenze salvate prima di riprendere. Consulta [migrazione dalle versioni precedenti](MIGRATION_V0.3.1.md) e [note di rilascio](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Impostazioni, strumenti e assistenza

In **Impostazioni** salva i valori predefiniti per i lavori futuri. Regola un solo lavoro in **Traduci**. Per trasferire le preferenze esportale in un nuovo JSON. Include indirizzi dei fornitori e modelli ma esclude le chiavi. Verifica lo spazio occupato prima di svuotare le cache disponibili.

Apri **Guida → Strumenti facoltativi** per verificare gli strumenti multimediali e scaricare le lingue OCR prima di disconnetterti. In **Guida → Controllo del sistema** esegui la diagnostica e controlla il contenuto previsto dello ZIP di assistenza. Scegli una destinazione e seleziona **Esporta pacchetto di assistenza**. Lo ZIP esclude il testo dei sottotitoli e le chiavi.

<a name="trace-a-failed-job"></a>

### Analizza un lavoro fallito

Copia l’ID di assistenza del lavoro fallito per individuarne gli eventi nei registri locali. Controlla il pacchetto di assistenza prima di condividerlo. Tieni separati i rapporti di traduzione perché possono contenere dialoghi e percorsi di file.

<a name="use-subnyx-with-an-ai-agent"></a>

## Usa SubNyx con un agente IA

Scegli se l’agente gestisce il lavoro o traduce anche i dialoghi. Con una sessione autenticata di Claude Code, Codex o Hermes come traduttore, l’agente riceve piccoli blocchi e restituisce risposte per ID. SubNyx le convalida e ricostruisce i sottotitoli. Si applicano la quota e le regole sui dati del servizio.

Fornisci all’agente la **[guida operativa di SubNyx per agenti IA](AGENT_INTEGRATION.md)**. Descrive la CLI per l’automazione, le opzioni JSON, tutti i 23 strumenti MCP, i controlli di costi e privacy, i lavori, il recupero e la verifica dei risultati. Un agente può gestire SubNyx anche se un altro servizio traduce i dialoghi.

> Esamina le tracce dei sottotitoli in questa cartella. Stima il costo della traduzione dei dialoghi dall’inglese all’italiano. Indica quali episodi verrebbero saltati, quali servizi potrebbero ricevere testo, gli addebiti incerti e i file di uscita previsti. Fermati prima di inviare dialoghi o avviare la traduzione.

Per il menu del terminale esegui `subnyx`. Per consultare le funzionalità in formato leggibile dalla macchina usa `subnyx agent capabilities`. Consulta il [riferimento dei comandi](../examples/COMMANDS.md), la [skill per agenti](../agent-skills/nyx-translate-subtitles/SKILL.md) e gli [schemi](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Riconnettiti a un lavoro automatizzato

Salva la chiave di invio e l’ID del lavoro. Se cade la connessione, consulta il lavoro prima di reinviare qualsiasi cosa. Riutilizza la chiave solo per una richiesta di avvio identica. Per modifiche collettive visualizza le corrispondenze e usa l’ID di anteprima ricevuto per applicare la modifica concordata a una copia separata. [Comandi ed esempi per agenti](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Altre informazioni

L’interfaccia web riunisce tutti gli strumenti di uso quotidiano per tradurre, rivedere e gestire progetti. Apri **Guida → Tutte le funzioni** per trovare un comando, vedere quali istruzioni lo offrono e conoscere i controlli automatici eseguiti in background. L’interfaccia è disponibile in inglese, arabo, persiano, indonesiano, francese, vietnamita, portoghese brasiliano, danese, spagnolo e italiano. Le lingue dei sottotitoli dipendono dal traduttore scelto.

[Guida all’interfaccia web](WEB_GUI_GUIDE.md) · [Uso avanzato](ADVANCED_USAGE.md) · [Note di rilascio](../CHANGELOG.md) · [Sicurezza](../SECURITY.md) · [Licenza MIT](../LICENSE) · [Avvisi di terze parti](../THIRD_PARTY_NOTICES.md)
