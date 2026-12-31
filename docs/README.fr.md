<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-fr-mobile.png"><img src="../assets/nyx/banner-fr.png" width="1400" alt="SubNyx — Traduction de sous-titres par IA"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <a href="README.id.md" lang="id">Bahasa Indonesia</a> · <strong>Français</strong> · <a href="README.vi.md" lang="vi">Tiếng Việt</a> · <a href="README.pt-BR.md" lang="pt-BR">Português do Brasil</a> · <a href="README.da.md" lang="da">Dansk</a> · <a href="README.es.md" lang="es">Español</a> · <a href="README.it.md" lang="it">Italiano</a></p>

**[Télécharger SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Installation](#install) · [Fonctionnalités](#features) · [Démo de révision en direct](#live-review) · [Fonctionnement](#how-a-subtitle-becomes-a-translation) · [Guide des agents IA](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Traduction de sous-titres par IA

**Traduisez les sous-titres de films, séries et animés sous Windows, macOS et Linux.** SubNyx est libre et gratuit. Ouvrez un fichier SRT, ASS ou WebVTT, une piste intégrée à la vidéo ou une saison entière.

Le contexte intelligent transmet les répliques voisines au traducteur. Réutilisez votre [liste de personnages et vos termes approuvés](#how-do-i-keep-character-names-consistent-across-a-season) au fil des épisodes. SubNyx conserve la synchronisation, les styles et [la position des inscriptions](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). Une erreur à l’écran ? Corrigez-la immédiatement avec la [révision en direct](#live-review). [Les services en ligne peuvent facturer la traduction](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Fonctionnalités

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-fr-mobile.png"><img src="../assets/nyx/feature-map-fr.png" width="1400" alt="Les outils de SubNyx en 149 fiches et 17 groupes, du contexte et des personnages à la révision, la récupération et l’automatisation."></picture></p>

- **Intrigue** · [Synopsis](#give-the-translator-the-story-behind-the-dialogue) · [Contexte intelligent](#how-smart-context-works) · [Métadonnées NFO](#read-a-synopsis-from-a-local-media-file) · [Résumé au fil du récit](#carry-the-story-across-batches)
- **D’un épisode à l’autre** · [Personnages et alias](#cast-lists-and-speaker-labels) · [Mémoire de série](#how-do-i-keep-character-names-consistent-across-a-season) · [Contrôle de la saison](#check-a-season-for-inconsistencies)
- **À l’écran** · [Révision en direct](#live-review) · [Synchronisation](#how-a-subtitle-becomes-a-translation) · [Placement des inscriptions](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [OCR des sous-titres](#choose-a-track-and-read-picture-subtitles)
- **Qualité** · [Quatre préréglages](#fast-balanced-refined-and-best-quality) · [Comparer les traducteurs](#compare-translators-and-choose-backups) · [Récupérer les répliques manquantes](#when-a-reply-skips-a-line)

Dépliez les sections pour parcourir les **149 fiches** réparties en **17 groupes**. Les liens mènent aux guides correspondants.

<details>
<summary><strong>Contexte, personnages et mémoire de série · 35</strong></summary>

**Contexte et locuteurs**

- **[Volume de dialogue transmis](#how-smart-context-works)** · Proximité ajoute jusqu’à trois sous-titres de chaque côté. Complet étend Intelligent selon la place disponible. Aucun autorise encore notes, termes et indices sur les locuteurs.
- **[Limite et utilisation du contexte](#how-smart-context-works)** · Prévoyez de 100 à 20 000 jetons estimés par requête. Les termes pertinents sont prioritaires. Vérifiez combien de traductions antérieures ont été retenues ou écartées.
- **[Noms des locuteurs](#cast-lists-and-speaker-labels)** · SubNyx lit les champs Name ou Actor des fichiers ASS et SSA et les balises de voix WebVTT.
- **[Locuteurs connus en SRT](#cast-lists-and-speaker-labels)** · Confirmez les noms entre crochets à isoler en début de réplique d’un seul locuteur. Laissez le champ vide pour les conserver dans le texte.
- **[Tours de parole](#who-speaks-and-who-is-listening)** · Le nombre de lignes commençant par un tiret indique aux modèles compatibles combien de répliques peut contenir un sous-titre.
- **[Indices sur le destinataire](#who-speaks-and-who-is-listening)** · Pour certaines réponses traduites de l’anglais vers l’arabe, un changement de locuteur et un titre employé pour interpeller quelqu’un aident à identifier l’interlocuteur.

**Personnages et projets**

- **[Liste locale de personnages](#build-a-cast-list-from-subtitles)** · Relevez dans un fichier les noms récurrents commençant par une majuscule. Le genre reste inconnu tant que vous ne le précisez pas.
- **[Suggestions de genre par l’IA](#build-a-cast-list-from-subtitles)** · Fixez un plafond de dépenses et autorisez l’envoi de répliques choisies à OpenRouter pour estimer le genre des personnages. Vérifiez les propositions avant utilisation.
- **[Aperçu des changements](#cast-lists-and-speaker-labels)** · Vérifiez ajouts, modifications, suppressions et alias communs à plusieurs personnages avant de remplacer la liste du projet.
- **[Indices de genre par réplique](#cast-lists-and-speaker-labels)** · Pour les langues cibles compatibles, un nom ou alias reconnu peut préciser au modèle le genre d’une personne qui parle ou dont on parle.
- **[Personnages de la scène](#cast-lists-and-speaker-labels)** · Incluez les personnages connus qui parlent ou sont cités dans le lot ou dans les deux sous-titres qui précèdent ou suivent.
- **[Projets de série portables](#keep-a-series-consistent)** · Regroupez termes, notes et historique dans un dossier `.nyx-project`. Changez langues, style ou sortie d’une tâche sans modifier les réglages du projet.
- **[Dossiers de projet](#manage-and-recover-a-project)** · Dupliquez, déplacez, archivez ou restaurez un projet. Le marquer comme supprimé laisse les médias et traductions en place.
- **[Diagnostic et récupération](#manage-and-recover-a-project)** · Project Doctor repère fichiers absents et bases endommagées. SubNyx peut restaurer réglages, personnages ou glossaires illisibles depuis des sauvegardes valides.

**Glossaires et terminologie**

- **[Traductions à privilégier](#glossary-series-memory-and-translation-memory)** · Joignez un glossaire JSON ou approuvez des termes dans le projet pour guider la traduction et signaler les omissions à la révision.
- **[Recherche locale](#glossary-series-memory-and-translation-memory)** · Repérez les noms et mots récurrents d’un fichier avec leur fréquence et quelques identifiants de sous-titres.
- **[Suggestions de l’IA](#glossary-series-memory-and-translation-memory)** · Demandez une analyse par langue cible ou laissez un modèle compatible proposer des termes pendant la traduction. Cette seconde option consomme des jetons de sortie supplémentaires sans requête distincte. En 0.22.0, les propositions attendent votre validation après la tâche et ne guident pas les lots suivants.
- **[Sens propre à une scène](#choose-where-a-term-applies)** · Pour un mot polysémique, limitez une traduction dans le glossaire JSON à une plage de sous-titres, un fichier et une langue cible.
- **[Variantes régionales](#choose-where-a-term-applies)** · Définissez les préférences par paire de langues. À portée égale, l’entrée régionale correspondante prime sur l’entrée générale.
- **[Variantes et casse](#choose-where-a-term-applies)** · Regroupez les alias sous une traduction et repérez les validations contradictoires. Mettez une majuscule aux noms pour éviter les confusions avec les noms communs en minuscules.
- **[Terminologie du projet](#choose-where-a-term-applies)** · Recherchez par texte ou statut dans le glossaire et la mémoire. Modifiez traductions et notes, puis approuvez, rejetez ou supprimez les entrées.
- **[Fusion](#choose-where-a-term-applies)** · Fusionnez les entrées compatibles sans alias en gardant la première traduction choisie, toutes les notes et le meilleur indice de confiance.
- **[Échange de glossaires et mémoires](#choose-where-a-term-applies)** · Exportez en CSV, JSON ou TMX. Prévisualisez un import et choisissez les conflits à ignorer ou les entrées à remplacer.

**Mémoire de traduction et contrôle de saison**

- **[Réutilisation automatique](#reuse-a-line-or-compare-similar-wording)** · SubNyx peut reprendre une traduction approuvée si source normalisée, paire de langues et contexte concordent.
- **[Répétitions dans une scène](#reuse-a-line-or-compare-similar-wording)** · SubNyx peut traduire une réplique une seule fois si le dialogue voisin, les locuteurs et les autres indices concordent.
- **[Phrases similaires](#reuse-a-line-or-compare-similar-wording)** · Comparez les scores de similarité, les nombres, la casse et les négations anglaises avant de copier une traduction approuvée.
- **[Mémoire locale](#reuse-a-line-or-compare-similar-wording)** · Choisissez un fichier SQLite nouveau ou existant. Vérifiez les propositions enregistrées par SubNyx avant d’en autoriser la réutilisation.
- **[Correction en mémoire](#reuse-a-line-or-compare-similar-wording)** · Modifier la traduction préserve son contexte. Modifier la source ou les langues réduit l’entrée au statut de suggestion.
- **[Recherche rapide](#reuse-a-line-or-compare-similar-wording)** · Créez ou actualisez un index local pour accélérer les recherches dans les grandes mémoires sans toucher aux entrées approuvées.
- **[Glossaire de saison](#check-a-season-for-inconsistencies)** · Fixez un seuil en nombre d’épisodes pour les noms et expressions récurrents. Traduisez votre sélection et enregistrez-la en mémoire de série ou exportez le brouillon en JSON.
- **[Réglages par épisode](#how-do-i-keep-character-names-consistent-across-a-season)** · Choisissez une mémoire distincte ou faites primer le glossaire de la tâche sur les termes de la série.
- **[Personnages de la série](#how-do-i-keep-character-names-consistent-across-a-season)** · Vérifiez le nombre de noms ajoutés ou modifiés avant fusion avec la liste du projet. Importez ou exportez en JSON ou CSV.
- **[Glossaire de série](#how-do-i-keep-character-names-consistent-across-a-season)** · Vérifiez le nombre de nouveautés et de changements avant import ou exportez les termes approuvés en JSON par paire de langues.
- **[Anciens termes](#how-do-i-keep-character-names-consistent-across-a-season)** · Copiez les termes sans langue précisée vers une paire de langues sans perdre ses validations.
- **[Alertes de saison](#check-a-season-for-inconsistencies)** · Recherchez par épisode, sous-titre ou texte. Acceptez une variante, ignorez l’alerte ou corrigez une copie après vérification des fichiers inchangés par SubNyx.

</details>

<details>
<summary><strong>Fichiers, mise en forme et services de traduction · 40</strong></summary>

**Fichiers, pistes vidéo et OCR**

- **[Contrôle des entrées](#start-with-a-file-or-a-season)** · SubNyx signale les caractères altérés et textes parasites et bloque la traduction si les intervalles sont invalides.
- **[Aperçu de l’encodage](#choose-a-track-and-read-picture-subtitles)** · Comparez jusqu’à trois échantillons de texte illisible avant de choisir un encodage comme Windows-1256 pour l’arabe.
- **[Langue source](#start-with-a-file-or-a-season)** · Comparez les étiquettes des pistes aux extraits locaux et rectifiez une détection erronée.
- **[Piste de dialogue](#choose-a-track-and-read-picture-subtitles)** · Voyez pourquoi SubNyx préfère le dialogue intégral aux inscriptions, vérifiez langues et formats ou choisissez un numéro de piste.
- **[Texte MP4 et MOV](#protect-existing-subtitles)** · Extrayez un SRT synchronisé d’une piste `mov_text` sans modifier la vidéo.
- **[OCR des images difficiles](#choose-a-track-and-read-picture-subtitles)** · Choisissez parmi 13 langues et écritures dont l’arabe et les deux écritures chinoises. SubNyx peut réessayer avec d’autres réglages de contraste et de disposition.
- **[Vérification visuelle de l’OCR](#choose-a-track-and-read-picture-subtitles)** · Pendant la lecture, passez aux passages douteux. Comparez avec l’image et complétez les blancs ou les heures de fin manquantes du SRT.
- **[Réutilisation du texte reconnu](#choose-a-track-and-read-picture-subtitles)** · SubNyx conserve les résultats OCR séparément pour d’autres traductions.

**Saisons, langues et sortie**

- **[Une source par épisode](#folder-filters-and-multilingual-output)** · Analysez les sous-dossiers, fichiers TS et M2TS inclus. Vérifiez la piste ou le fichier de chaque épisode et sélectionnez les sources prêtes.
- **[Épisodes déjà traduits](#folder-filters-and-multilingual-output)** · Ignorez seulement les sorties SubNyx vérifiées, tout sous-titre correspondant valide ou retraduisez tout.
- **[Langues cibles multiples](#folder-filters-and-multilingual-output)** · Chaque langue a sa propre traduction et son fichier, même pour les codes pris en charge absents du menu.
- **[Sous-titres bilingues](#folder-filters-and-multilingual-output)** · Affichez l’original au-dessus de la traduction dans le même fichier sans requête supplémentaire.
- **[Aucun écrasement](#protect-existing-subtitles)** · Si le nom prévu pour la langue est pris, enregistrez une copie numérotée à côté de la source intacte.

**Mise en forme, noms et langue**

- **[Balises et sauts de ligne](#how-subnyx-protects-subtitle-formatting)** · SubNyx remplace temporairement les éléments protégés par des repères et en vérifie l’ordre à la reconstruction.
- **[Structure WebVTT](#how-subnyx-protects-subtitle-formatting)** · Traduisez le texte visible en conservant identifiants, paramètres temporels, balises de voix, styles et notes.
- **[Dessins ASS](#how-subnyx-protects-subtitle-formatting)** · SubNyx préserve les dessins vectoriels. Si un événement mêle commandes de dessin et dialogue, il reste sans traduction et une alerte apparaît.
- **[Styles dans le texte](#italics-and-other-inline-styles)** · Par défaut, SubNyx retire gras, italique, soulignement et barré quand c’est sans risque. Gardez-les ou laissez SubNyx décider selon l’écriture.
- **[Replacer l’emphase](#italics-and-other-inline-styles)** · Les modèles compatibles peuvent traduire certaines phrases en entier. SubNyx rétablit l’emphase si le passage traduit est identifiable sans ambiguïté.
- **[Noms des personnages](#names-text-direction-and-credits)** · Entourez les noms approuvés ou détectés par IA de guillemets ou de parenthèses, ou laissez-les tels quels. Par défaut, les modèles compatibles emploient des parenthèses et les services directs aucun signe.
- **[Ton et adresse](#tone-formality-and-arabic-agreement)** · Choisissez Naturel, Formel, Animé ou Littéral. Selon le modèle, demandez le vouvoiement ou le tutoiement ou laissez-le décider selon la scène.
- **[Profils linguistiques](#tone-formality-and-arabic-agreement)** · Utilisez les consignes automatiques pour l’arabe, l’allemand, le français, l’espagnol, le russe ou l’hébreu, ou le profil Universal.
- **[Accords en arabe](#tone-formality-and-arabic-agreement)** · De l’anglais vers l’arabe, les modèles compatibles peuvent suivre le contexte, revérifier les cas douteux ou privilégier le masculin faute d’indices.
- **[Écriture de droite à gauche](#names-text-direction-and-credits)** · SubNyx supprime les forçages de direction, garde les contrôles de liaison et ajoute des marques directionnelles. Les lecteurs ASS compatibles peuvent choisir le sens par ligne.
- **[Ponctuation arabe, persane et ourdoue](#names-text-direction-and-credits)** · SubNyx l’adapte sans toucher aux séparateurs numériques ni aux lignes entièrement en anglais.
- **[Mention SubNyx](#names-text-direction-and-credits)** · Pour une traduction, ajoutez votre nom sous la mention fixe de SubNyx.

**Services et modèles de traduction**

- **[IA et serveurs personnalisés](#choose-a-translation-service)** · Utilisez OpenAI, Gemini, OpenRouter ou un serveur compatible. Si possible, consultez les modèles disponibles pour traduire et réviser.
- **[Services directs](#choose-a-translation-service)** · Connectez DeepL, Google Cloud Translation, Azure ou LibreTranslate. Langues et options de contexte dépendent du service.
- **[En ligne sans clé](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Utilisez la version non officielle de Google Traduction avec MyMemory en secours si disponible, ou imposez un service.
- **[Hors ligne](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Utilisez une paire Argos installée, Ollama ou un serveur local. Vérifiez aussi les réviseurs et services de secours facultatifs pour que tout reste local.
- **[Session d’agent](#use-subnyx-with-an-ai-agent)** · Une session connectée Codex, Hermes ou Claude Code traduit les lots sur son quota. SubNyx vérifie et reconstitue le fichier.
- **[Vérification avant un épisode](#check-a-provider-before-translating)** · Distinguez réglages enregistrés, connexion actuelle et ancien test de traduction. Le test facultatif sur trois sous-titres peut consommer du quota.
- **[Stockage des clés](#check-a-provider-before-translating)** · Gardez la clé pour la session ou enregistrez-la dans le coffre du système si disponible.
- **[Hébergeurs OpenRouter](#check-a-provider-before-translating)** · Classez les hébergeurs, autorisez ou bloquez le basculement et privilégiez prix, délai ou débit de sortie.
- **[Effort de raisonnement](#check-a-provider-before-translating)** · Réglez le niveau des modèles OpenRouter compatibles en prévoyant du temps et des jetons supplémentaires.

**Coût, confidentialité et rapidité**

- **[Destinataires](#estimate-costs-and-see-what-leaves-your-computer)** · Vérifiez par langue quels services peuvent recevoir dialogues, notes, informations sur les personnages, métadonnées et brouillons.
- **[Estimation locale](#estimate-costs-and-see-what-leaves-your-computer)** · Consultez lots, requêtes et jetons avant envoi, même pour les pistes de texte intégrées. Saisissez les tarifs d’entrée et de sortie inconnus.
- **[Consommation estimée et réelle](#estimate-costs-and-see-what-leaves-your-computer)** · Comparez l’estimation aux chiffres communiqués, y compris nouvelles tentatives, réparations et révisions supplémentaires si disponibles.
- **[Découpage par scène](#batch-size-scene-boundaries-and-speed)** · Séparez les lots aux pauses, regroupez plus de répliques ou fixez leur taille sans changer les temps.
- **[Parallélisme et cadence](#batch-size-scene-boundaries-and-speed)** · Réglez les lots simultanés par fichier et le délai entre requêtes. Le contexte et le service peuvent réduire le plafond.
- **[Limite globale par requête](#limit-the-complete-request)** · Prévoyez les jetons des instructions, du contexte, du dialogue et de la réponse, avec une marge de sécurité.

</details>

<details>
<summary><strong>Révision en direct, édition et contrôles qualité · 42</strong></summary>

**Révision en direct**

- **[Comparaison par horaire](#video-playback-and-track-matching)** · Cliquez d’un côté ou de l’autre d’une paire synchronisée pour suspendre la scène. L’original reste en lecture seule. Un tiret indique une correspondance incertaine.
- **[Recherche de pistes](#video-playback-and-track-matching)** · Listez les pistes intégrées et fichiers associés près de la vidéo. Placez vos langues en tête ou ajoutez un autre fichier.
- **[Styles et superpositions](#video-playback-and-track-matching)** · Affichez les effets ASS et SSA avec libass. Les sous-titres SRT et WebVTT simultanés s’empilent en texte brut, le plus récent en surbrillance.
- **[Alertes en lecture](#follow-playback-or-jump-to-a-line)** · Parcourez les alertes de style ou de lisibilité. Recherche, défilement manuel et édition suspendent le défilement automatique.
- **[Récupération des brouillons](#recover-a-review-draft)** · Rouvrez la vidéo et la piste, choisissez un brouillon correspondant et comparez les modifications signalées à l’original avant validation.
- **[Historique par piste](#apply-an-edit-and-save-a-copy)** · Rétablissez une réplique ou annulez et refaites vos modifications séparément par piste. Hors des champs de texte, utilisez Ctrl+Z et Ctrl+Y.
- **[Copies révisées](#apply-an-edit-and-save-a-copy)** · Enregistrez une piste avec Ctrl+S ou toutes les pistes modifiées ensemble. Les sous-titres d’origine et la vidéo restent intacts.
- **[Lecture dans le navigateur](#video-playback-and-track-matching)** · Si la lecture directe est impossible, SubNyx peut préparer une copie locale temporaire. Vous pouvez annuler l’opération.

**Édition et orthographe**

- **[Sans vidéo](#review-two-files-without-video)** · Corrigez la traduction à côté de l’original. Dépliez un sous-titre pour voir le dialogue voisin, les locuteurs et les termes approuvés. Enregistrez une copie.
- **[Corrections groupées réutilisables](#fix-repeated-wording-and-check-spelling)** · Prévisualisez les remplacements successifs sur une sélection, les résultats filtrés ou tout le fichier. Annulez-les ensemble ou gardez jusqu’à 50 règles en JSON.
- **[Filtrer les alertes](#review-two-files-without-video)** · Cherchez des deux côtés et filtrez par gravité ou lisibilité. Les alertes ignorées restent masquées tant que le texte ne change pas.
- **[Vitesse et longueur](#check-the-translation-before-delivery)** · Les deux éditeurs comparent caractères par seconde, longueur maximale et nombre de lignes à vos limites.
- **[Orthographe locale](#fix-repeated-wording-and-check-spelling)** · Vérifiez jusqu’à 100 sous-titres avec le dictionnaire anglais américain fourni ou votre dictionnaire Hunspell. Les termes approuvés et noms exclus sont ignorés.
- **[Formes des mots](#fix-repeated-wording-and-check-spelling)** · Pour 12 langues sources, SubNyx propose des formes possibles des termes approuvés à vérifier.
- **[Validation dans l’éditeur](#glossary-series-memory-and-translation-memory)** · Comparez noms et termes proposés à la traduction, puis acceptez ou refusez chaque proposition.
- **[Balises](#review-two-files-without-video)** · Utilisez Texte uniquement pour régler les positions ASS ou les indications de prononciation ruby. La révision en direct protège le formatage masqué.
- **[Page de révision autonome](#review-two-files-without-video)** · Lancez l’éditeur local en ligne de commande avec l’original, la traduction et éventuellement un CSV de révision.

**Qualité et lisibilité**

- **[Rigueur des contrôles](#check-the-translation-before-delivery)** · Choisissez Souple, Normal ou Professionnel pour les contrôles locaux indépendamment de la qualité de traduction.
- **[Nombres et tours de parole](#check-the-translation-before-delivery)** · Les contrôles locaux signalent les nombres modifiés, les délimiteurs non appariés et les répliques de deux personnes potentiellement fusionnées.
- **[Passages non traduits](#check-the-translation-before-delivery)** · Repérez les mots restés dans la langue source et les écritures inattendues.
- **[Réponses anormales](#check-the-translation-before-delivery)** · SubNyx cherche commentaires d’assistant, erreurs, JSON parasite et traductions étonnamment identiques de répliques différentes.
- **[Limites de lecture](#check-the-translation-before-delivery)** · Réglez vitesse, durée et limites de ligne. Repérez les lignes déséquilibrées ou traductions trop longues par rapport à la source.
- **[Équilibrage](#check-the-translation-before-delivery)** · SubNyx peut répartir les mots sur deux lignes quand c’est sans risque pour le style et les temps.
- **[Coupures mal placées](#check-the-translation-before-delivery)** · SubNyx signale les lignes vides ou réduites à la ponctuation et peut corriger les coupures des dialogues SRT simples sur deux lignes.
- **[Contrôles Netflix pour l’arabe](#check-arabic-dialogue-in-context)** · Signalez les dépassements de lecture, la ponctuation et la présentation incorrecte des locuteurs. Les inscriptions, chansons et titres reconnus sont exclus.
- **[Raccourcir l’arabe](#check-arabic-dialogue-in-context)** · Ces contrôles activés, demandez une variante plus courte par sous-titre long. SubNyx vérifie noms, nombres, négation et formes d’adresse avant acceptation.
- **[Noms et adresse en arabe](#check-arabic-dialogue-in-context)** · De l’anglais vers l’arabe, les contrôles locaux signalent noms potentiellement omis, titres, genres ou duels incohérents sans modifier le brouillon.
- **[Dernier contrôle](#how-subnyx-protects-subtitle-formatting)** · SubNyx revérifie texte et structure après des changements comme la présentation des noms ou l’ajout d’une mention.

**Révisions et second avis**

- **[Révisions ciblées](#choose-a-reviewer-or-check-an-existing-draft)** · Soignée et Qualité optimale peuvent corriger les passages signalés avant enregistrement. Si un détail protégé disparaît, SubNyx garde le brouillon.
- **[Réviseur distinct](#choose-a-reviewer-or-check-an-existing-draft)** · Choisissez un autre service ou modèle. L’envoi de l’original et du brouillon nécessite votre consentement explicite.
- **[Plafond des révisions](#choose-a-reviewer-or-check-an-existing-draft)** · Limitez le nombre total de contrôles de sous-titres, revérifications renforcées incluses. Le décompte persiste à la reprise.
- **[Second avis Qualité optimale](#fast-balanced-refined-and-best-quality)** · Après sauvegarde, ce mode expérimental envoie les sous-titres à risque à OpenRouter pour avis payant. Si la langue source reste inconnue, il envoie tous les sous-titres admissibles.
- **[Révision complète](#fast-balanced-refined-and-best-quality)** · Demandez un avis payant à OpenRouter sur tous les sous-titres admissibles avec tout préréglage. Qualité optimale donne une seule révision approfondie.
- **[Modèle de révision](#fast-balanced-refined-and-best-quality)** · Choisissez un réviseur OpenRouter pour Qualité optimale ou Révision complète. Pour Qualité optimale, réglez aussi l’effort de raisonnement dans la configuration.
- **[Brouillon existant](#choose-a-reviewer-or-check-an-existing-draft)** · Envoyez à OpenRouter les passages signalés, une plage ou tous les sous-titres admissibles avec le dialogue source voisin pour révision payante.
- **[Budget de révision](#choose-a-reviewer-or-check-an-existing-draft)** · Limitez requêtes et jetons estimés par paire de fichiers. Le décompte persiste entre sessions. Arrêtez après la requête en cours si besoin.
- **[Révision bloquée](#choose-a-reviewer-or-check-an-existing-draft)** · Revérifiez une réponse enregistrée localement ou levez un rejet après résolution d’un problème de crédit, de connexion au compte ou de débit. Aucun renvoi du texte.
- **[Votre agent](#decide-which-suggestions-to-keep)** · Copiez jusqu’à dix sous-titres et leurs traductions vers votre agent. Collez sa réponse JSON dans SubNyx pour validation.
- **[Suggestions en lecture](#decide-which-suggestions-to-keep)** · Suspendez la scène pour comparer, passez au prochain cas en attente ou prévisualisez la copie approuvée.
- **[Corrections liées](#decide-which-suggestions-to-keep)** · Si des mots passent d’un sous-titre à l’autre, acceptez ou refusez les modifications ensemble pour éviter omissions et répétitions.
- **[Suggestions incertaines](#decide-which-suggestions-to-keep)** · Examinez les cas où le réviseur manque de preuves. SubNyx y conserve le brouillon.
- **[Décisions de révision](#decide-which-suggestions-to-keep)** · Lisez les motifs et acceptez ou rejetez chaque correction. Rouvrez les mêmes fichiers pour continuer et enregistrez les changements acceptés dans un fichier distinct.

</details>

<details>
<summary><strong>Récupération, automatisation et configuration · 32</strong></summary>

**Réponses, nouvelles tentatives et traducteurs de secours**

- **[Identifiants inattendus](#when-a-reply-skips-a-line)** · SubNyx peut détecter un identifiant inconnu avant reconstruction et éviter d’attribuer le texte selon sa position.
- **[Échec d’un lot](#when-a-reply-skips-a-line)** · SubNyx peut expliquer l’erreur au prochain essai ou scinder la requête. Les lignes non résolues peuvent conserver le texte original avec une alerte.
- **[Ralentissement automatique](#when-a-job-goes-wrong)** · Si un service compatible limite les requêtes, SubNyx attend, réduit le parallélisme puis l’augmente progressivement au fil des réussites.
- **[Traducteurs de secours](#compare-translators-and-choose-backups)** · Classez les services de secours et vérifiez qui a reçu le dialogue en cas d’échec du premier.

**Tâches et récupération**

- **[Aperçu](#job-history-reports-and-benchmarks)** · À la fin de chaque lot, comparez les dernières répliques à leur traduction provisoire avant les derniers contrôles.
- **[Arrêt normal ou forcé](#job-history-reports-and-benchmarks)** · Suspendez et reprenez la tâche, attendez la fin de la requête avant l’arrêt ou forcez l’arrêt en cas de blocage.
- **[Décompte des tentatives](#when-a-reply-skips-a-line)** · Les détails de la tâche peuvent distinguer tentatives réseau, lots répétés et divisions de lots.
- **[Résultats antérieurs](#job-history-reports-and-benchmarks)** · Cherchez par fichier ou statut, consultez le chemin de sortie par épisode et archivez ou restaurez les tâches terminées.
- **[Après redémarrage](#resume-a-season-or-retry-selected-files)** · SubNyx recherche les résultats enregistrés des tâches interrompues sans renvoyer automatiquement les requêtes.
- **[Reprise par langue](#when-a-job-goes-wrong)** · Activez les points de reprise pour retrouver par langue la progression compatible avec les mêmes données et réglages.
- **[Relancer une tâche interrompue](#resume-a-season-or-retry-selected-files)** · Avec Réessayer, SubNyx vérifie quelles traductions terminées sont réutilisables sans risque avant tout nouvel envoi.
- **[Reprise de saison ou de fichiers](#resume-a-season-or-retry-selected-files)** · Employez l’identifiant précédent pour les épisodes inachevés ou relancez seulement les fichiers choisis en échec ou nécessitant l’OCR.
- **[Répéter une tâche terminée](#resume-a-season-or-retry-selected-files)** · Lancez une traduction distincte avec les réglages de sortie initiaux.
- **[Échec d’enregistrement](#when-a-job-goes-wrong)** · Pour un seul fichier, vérifiez la copie récupérée selon l’épisode et la piste avant de la sauvegarder sans retraduire.

**Rapports, agents et automatisation**

- **[Rapports détaillés](#job-history-reports-and-benchmarks)** · Exportez les temps, l’original, la traduction et la gravité des alertes par sous-titre en CSV ou un bilan JSON avec chemins et langues.
- **[Dossiers](#job-history-reports-and-benchmarks)** · Filtrez le rapport HTML par statut ou comparez les résultats des fichiers dans le CSV joint.
- **[Emplacements](#job-history-reports-and-benchmarks)** · Séparez rapports et progression dans des dossiers distincts en gardant les traductions près des originaux.
- **[Terminal et scripts](#use-subnyx-with-an-ai-agent)** · Suivez le menu numéroté pour un fichier ou une piste ou automatisez les traductions de dossiers avec la CLI.
- **[Automatisation JSON et MCP](#use-subnyx-with-an-ai-agent)** · Via des commandes structurées ou 23 outils MCP, un agent peut vérifier les fichiers, estimer, lancer et suivre les tâches et récupérer les rapports.
- **[Suivi automatisé](#reconnect-to-an-automated-job)** · Réutilisez la clé de soumission pour une demande de lancement identique et reconnectez-vous par identifiant de tâche après coupure.
- **[Modifications d’agent](#reconnect-to-an-automated-job)** · Vérifiez les correspondances, puis utilisez l’identifiant d’aperçu reçu pour appliquer la correction à un fichier distinct.
- **[Évaluation sur corrections](#job-history-reports-and-benchmarks)** · Comparez les résultats à vos corrections via la CLI de benchmark et réutilisez les évaluations en cache.

**Interface, installation et assistance**

- **[Dix langues](#more-help)** · Changez de langue d’interface sans modifier la traduction. Affichage de droite à gauche en arabe et en persan.
- **[Navigation au clavier](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Allez au contenu principal, passez entre commandes au clavier et consultez le résumé textuel des erreurs.
- **[Recherche dans l’aide](#more-help)** · Trouvez une fonction dans Aide et ouvrez sa commande si disponible.
- **[Installation et réparation Windows](#install)** · Installez ensemble Python, outils multimédias et OCR anglais. Relancez l’installation pour réparer ou désinstaller. Préférences et historique sont conservés par défaut.
- **[Dépendances](#settings-tools-and-support)** · Repérez les outils manquants comme FFmpeg ou MKVToolNix. Installez-les si possible ou consultez les commandes adaptées.
- **[OCR hors ligne](#settings-tools-and-support)** · Téléchargez les fichiers de langue vérifiés avant déconnexion. Gérez séparément l’installation OCR de Windows.
- **[Transfert des préférences](#settings-tools-and-support)** · Modifiez-les pour une tâche ou transférez-les en JSON sur un autre ordinateur sans déplacer ni remplacer les clés.
- **[Récupération des réglages](#settings-tools-and-support)** · SubNyx peut actualiser d’anciens réglages et rétablir une sauvegarde valide si le fichier devient illisible.
- **[Nettoyage](#settings-tools-and-support)** · Examinez l’espace occupé, videz les caches autorisés, supprimez anciens journaux et fichiers temporaires et réduisez l’historique sans effacer les sous-titres terminés.
- **[Diagnostic sans dialogue](#trace-a-failed-job)** · Localisez les événements dans les journaux avec l’identifiant d’assistance. Vérifiez le ZIP d’assistance sans texte de sous-titres ni clés.

</details>

[Voir la révision en direct](#live-review) · [Fonctionnalités et commandes](FEATURES.md) · [Guide des agents IA](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Révision en direct

**Corrigez une réplique en regardant la scène.** Activez **Défilement automatique** pour suivre le dialogue. Cliquez sur une ligne pour aller à cet instant et mettre en pause. Comparez original et traduction, puis cliquez sur **Appliquer la modification** pour voir aussitôt le résultat. **Enregistrer les sous-titres** crée une copie.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Télécharger la vidéo de révision en direct (MP4, 14,8 secondes)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Lecture, édition et récupération](#video-playback-and-track-matching)

**Essayez la scène de Beacon.** Ouvrez [Beacon.mp4](../examples/beacon/Beacon.mp4), choisissez [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) à modifier et [Beacon.en.srt](../examples/beacon/Beacon.en.srt) comme référence. Modifiez le sous-titre 2 et enregistrez une copie. Comparez la position de l’inscription avec [Beacon.en.ass](../examples/beacon/Beacon.en.ass) puis [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Révision en direct.** Ce court extrait présente la piste anglaise et sa traduction française modifiable.

![Ran à l’écran, réplique anglaise, traduction française et ligne sélectionnée](../assets/nyx/live-review-fr.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## Comment SubNyx traduit un sous-titre

Dans l’épisode 1223 de *Détective Conan*, Ran s’aperçoit qu’elle a oublié son téléphone dans la chambre. Suivons le sous-titre **312** de la piste anglaise au fichier français. **« Oh non ! J’ai laissé mon téléphone dans la chambre ! »**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-fr-mobile.png"><img src="../assets/nyx/cue-timeline-fr.png" width="1400" alt="Sous-titre 312. Ran dit « Oh, no! I left my phone in the room! » La traduction « Oh non ! J’ai laissé mon téléphone dans la chambre ! » conserve les 3,75 secondes et le style DCMain."></picture></p>

L’agent reçoit la réplique, le nom de Ran comme locutrice et l’identifiant `312`. Grâce à lui, SubNyx replace la traduction française dans l’événement d’origine, aux mêmes instants et avec le style `DCMain`. **Intelligent** permet d’inclure le dialogue voisin. Certains sous-titres nécessitent des repères de mise en forme protégés.

<details>
<summary>Voir comment la requête représente cette réplique</summary>

SubNyx 0.22.0 a préparé cette réplique localement. La requête complète contient aussi des instructions. Pour cet exemple, l’agent Codex a fourni la traduction via SubNyx. [Contenu de la requête](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Suivre toutes les étapes et examiner l’événement ASS</strong></summary>

![SubNyx lit les sous-titres, isole le dialogue, traduit par lots, vérifie les réponses, reconstitue le fichier et l’ouvre pour révision](../assets/nyx/workflow-fr.png)

![La réplique de Ran « Oh, no! I left my phone in the room! » devient « Oh non ! J’ai laissé mon téléphone dans la chambre ! » aux mêmes instants avec le même style ASS.](../assets/nyx/parse-fr.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### Comment traduire des sous-titres ASS d’animé sans déplacer les inscriptions ?

Ouvrez le fichier ASS ou sélectionnez la piste ASS de la vidéo. SubNyx traduit le texte et enregistre un ASS en conservant temps, styles et positions. À **00:42.60** dans l’épisode 1223 de *Détective Conan*, trois inscriptions restent sur la lettre tandis que la réplique de Ran apparaît en bas de l’écran.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-fr-mobile.png"><img src="../assets/nyx/sign-comparison-fr.png" width="1400" alt="Même image avec les pistes anglaise et française. ATTORNEY et AVOCAT sont à côté du texte japonais. Le nom traduit reste incliné sous la signature."></picture></p>

Comparez **ATTORNEY** et **AVOCAT**. Les deux mots se terminent au même endroit à côté du texte japonais. Sous la signature, le nom garde sa couleur bleue et son inclinaison. SubNyx conserve le placement et le style de chaque inscription indépendamment du dialogue.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Comment SubNyx préserve la mise en forme

La structure reste sur votre ordinateur. Une piste WebVTT peut contenir identifiants, balises de voix, styles et notes. Le traducteur travaille sur le dialogue. Si une balise ou une coupure doit suivre la phrase, SubNyx peut lui substituer un repère et vérifier son emplacement au retour. Un repère manquant signale un défaut de mise en forme même si le texte est fluide.

Un dessin ASS peut contenir des coordonnées à la place des mots. SubNyx le préserve et signale les événements mixtes où un dialogue peut rester non traduit. Vérifiez le résultat dans un lecteur avec les polices prévues.

<a name="italics-and-other-inline-styles"></a>

### Italique et autres styles dans le texte

Dans **Paramètres avancés → Style et formulation**, **Supprimer** est le choix initial pour toutes les langues. Il retire les marques de gras, d’italique, de soulignement et de texte barré lorsque leur suppression est jugée sûre. **Conserver** maintient le traitement des styles. **Automatique** tient compte de l’écriture cible et des coupures risquées dans les mots. Ce choix est indépendant de la qualité et du contexte intelligent. Le style de base peut rester italique et les effets complexes sont protégés.

<a name="names-text-direction-and-credits"></a>

### Noms, sens de lecture et mentions

Dans **Style et formulation**, choisissez la présentation des noms. Demandez des parenthèses ou des guillemets au modèle compatible, traitez uniquement les noms approuvés en local ou désactivez l’encadrement. Pour l’écriture de droite à gauche, contrôlez direction ASS automatique et ponctuation dans un lecteur. Les nouvelles traductions commencent par `Translated by SubNyx` pendant trois secondes. Ajoutez un contributeur à la tâche pour afficher son nom dessous dans le même sous-titre. Par exemple, `--translator-note-text "Alex"` ajoute `Contributor — Alex`. Seule une traduction directe en CLI avec `--translator-note off` masque la mention pour cette exécution.

ASS, SSA et WebVTT comportent aussi un identifiant SubNyx en commentaire. SRT utilise des sous-titres synchronisés ordinaires. Une édition ou conversion peut retirer l’attribution. Les anciens libellés personnalisés et réglages qui la masquaient ne régissent plus les nouveaux exports.

En ASS/SSA, seule la nouvelle mention initiale passe à 70 % de la taille de police du style `Default`. Les styles partagés restent intacts. En WebVTT, les lecteurs compatibles l’affichent à 70 % de la taille habituelle. Le style SRT ne change pas.

<a name="how-smart-context-works"></a>

## Fonctionnement du contexte intelligent

Ouvrez **Paramètres avancés → Contexte et mémoire → Contexte visible par le traducteur**. Dans l’épisode 15 de *Let This Grieving Soul Retire!*, Krai dit « Je ne savais pas que les lapins des sables pouvaient devenir aussi gros. » Deux événements `Top` passent avant que Sitri réponde « Ce sont des monstres, après tout. » Pour comprendre ce que « Ce » désigne, il est utile de remonter trois sous-titres, même si sa réponse ouvre un lot.

| Réglage | Éléments pouvant accompagner le lot | Lots simultanés maximum par fichier |
| --- | --- | ---: |
| **Aucun** | Aucun voisin ni historique automatique. Notes explicites, glossaire et indices sur les locuteurs restent possibles. | 4 |
| **Proximité** | Jusqu’à trois sous-titres originaux de chaque côté avec les locuteurs connus. Utile pour les échanges brefs. | 2 |
| **Intelligent** | Dialogue voisin et répliques originales récentes avec leurs traductions acceptées au premier passage dans ce fichier. | 1 |
| **Complet** | Contexte intelligent et extrait source élargi selon la place. À essayer si la réponse renvoie plusieurs lignes en arrière. | 1 |

Les réglages du service et de la tâche peuvent abaisser ces limites. Free envoie seulement le dialogue. DeepL propose sa propre option Proximité pour les répliques originales adjacentes. Aucun des deux n’utilise l’historique intelligent ni les consignes sur les personnages.

**Composition d’une requête intelligente.** Le premier lot n’a aucun antécédent. À mesure qu’il accepte les lots dans l’ordre, SubNyx garde les paires récentes, en privilégiant la dernière occurrence des répétitions. Ces brouillons peuvent nécessiter une correction humaine.

1. SubNyx place d’abord les termes approuvés pertinents puis tient compte du style, du titre et des notes. Commencez par l’essentiel dans **Notes pour le traducteur** ou un fichier texte. Les notes longues peuvent être écourtées. Si les seuls termes débordent, augmentez **Context size limit** ou réduisez le lot.
2. SubNyx réserve la place de la paire la plus récente qui tient, puis ajoute les voisins du plus proche au plus éloigné. À **200 jetons ou moins**, un voisin passe en priorité s’il tient.
3. Si les résumés sont activés, jusqu’aux trois derniers priment sur les paires anciennes. Complet essaie d’élargir d’un cran le dialogue source avant ces paires, puis utilise l’espace restant pour l’étendre encore.

La limite initiale est de **800 jetons estimés par requête**, réglable de 100 à 20 000. Une limite élevée peut répéter beaucoup de texte. Vérifiez **Données envoyées → Détails du transfert** avant de commencer, surtout si vous utilisez titre, genre et intrigue d’un fichier `.nfo` voisin.

Avant d’augmenter la limite, consultez le rapport d’utilisation du contexte. Il montre le dialogue retenu et les paires récentes écartées.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Donner au traducteur les clés de l’histoire

Dès la première scène, quelqu’un dit « Capitaine » sans dialogue antérieur pour l’identifier. Dans **Traduire → Paramètres avancés → Contexte et mémoire**, saisissez **One Piece** sous **Nom de la série ou du film**. Dans **Notes pour le traducteur**, vous pourriez écrire ce qui suit.

> Luffy dirige les pirates au chapeau de paille. Quand l’équipage l’appelle « Capitaine », il s’agit de son rang à bord. Garde les mêmes noms pour les membres de l’équipage.

C’est vous qui fournissez ces précisions. Le titre seul ne télécharge aucun synopsis. Saisissez les notes, chargez un fichier texte ou Markdown ou enregistrez les éléments récurrents dans **Contexte du projet**. Commencez par l’essentiel. Un modèle compatible peut s’en servir dès le premier lot, même sans historique automatique.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Lire un synopsis local

Si Kodi ou Jellyfin a enregistré un fichier `.nfo` près de la vidéo, activez **Read title, genre and plot**, désactivé par défaut. SubNyx le lit localement. Les données choisies peuvent ensuite servir de contexte au service de traduction. Vérifiez **Données envoyées → Détails du transfert** avant l’envoi.

<a name="carry-the-story-across-batches"></a>

### Suivre l’intrigue d’un lot à l’autre

Avec **Intelligent** ou **Complet**, activez **Résumé progressif du récit** pour obtenir d’un modèle compatible un bref résumé avec chaque lot. SubNyx peut joindre jusqu’à trois résumés récents selon la place au fil de l’épisode. Cela consomme des jetons et une erreur peut influencer la suite. Notez les faits confirmés.

<a name="keep-a-series-consistent"></a>

## Préserver la cohérence d’une série

Dans **Projets**, créez un projet ou ouvrez un dossier `.nyx-project`. Définissez langues, réglages par défaut et contexte commun, puis choisissez **Utiliser dans l’espace de travail**. Vous pourrez adapter la tâche sans toucher aux valeurs du projet.

<a name="manage-and-recover-a-project"></a>

### Gestion et récupération d’un projet

Dupliquez le projet avant de tester d’autres réglages. Archivez un projet terminé pour le retirer des projets actifs. S’il ne s’ouvre plus, **Project Doctor** vérifie fichiers et bases. Une sauvegarde valide peut restaurer réglages, personnages ou glossaire endommagés. Faites une sauvegarde indépendante avant tout déplacement.

<a name="cast-lists-and-speaker-labels"></a>

### Personnages et noms des locuteurs

Dans **Noms et personnages → Liste des personnages du projet**, saisissez noms et alias ou chargez une liste JSON. En cas de doute, gardez `unknown`. **Prévisualiser les modifications** affiche ajouts et retraits. **Appliquer à ce projet** remplace la liste enregistrée. Pour un fichier, utilisez **Contexte et mémoire → Liste des personnages**, qui accepte aussi JSON et CSV.

![Contexte intelligent, titre et trois personnages saisis à la main pour l’épisode 15](../assets/nyx/context-fr.png)

*Nous avons saisi Krai, Tino et Liz à la main pour ce fichier. Laissez les informations incertaines indéterminées.*

SubNyx lit les locuteurs en ASS et WebVTT. En SRT, entrez seulement les noms confirmés dans **Locuteurs connus de ce SRT**. SubNyx peut isoler un nom confirmé en début de réplique. Dans la scène du téléphone, `RAN` indique qui parle. D’autres indices sont nécessaires pour identifier le destinataire. Laissez le champ vide pour conserver les noms dans le dialogue.

Pour les [langues cibles compatibles](PROJECT_CAST.md), la liste peut préciser le genre d’une personne nommée ou du locuteur. Une entrée inconnue ne fournit aucun indice. La liste de scène facultative retient les personnages reconnus qui parlent ou sont cités dans le lot ou à deux sous-titres près.

<a name="build-a-cast-list-from-subtitles"></a>

### Créer une liste à partir des sous-titres

Commencez par un brouillon local des noms récurrents à majuscule. Vérifiez chaque proposition et regroupez les alias d’une même personne. Le genre est initialement inconnu. Avant toute suggestion par IA, fixez un plafond de dépenses et vérifiez quels extraits peuvent quitter l’ordinateur. Relisez les propositions et prévisualisez les modifications avant de remplacer la liste.

<a name="who-speaks-and-who-is-listening"></a>

### Qui parle et à qui ?

Deux lignes commençant par un tiret dans un sous-titre peuvent représenter deux personnes. SubNyx peut préciser à un modèle compatible le nombre de répliques détectées. Pour certains échanges de l’anglais vers l’arabe, une interpellation suivie d’un changement de locuteur renseigne sur le destinataire. Reconnaître un nom ne suffit pas à l’identifier.

<a name="glossary-series-memory-and-translation-memory"></a>

### Glossaire, mémoire de série et mémoire de traduction

À l’import d’une mémoire, vérifiez le projet et les paires de langues dans l’aperçu. Un fichier à deux colonnes utilise la source et l’unique cible du projet. Pour plusieurs cibles, renseignez la colonne `target_language` à chaque ligne.

- **Termes → Glossaire → Ajouter une entrée**. Indiquez la source, la traduction voulue et les langues. Choisissez **Approuvé** et enregistrez. L’entrée guide le modèle et les contrôles. Vous pouvez [limiter l’entrée à une plage de sous-titres](SOURCE_EVIDENCE.md) pour une seule scène.
- **Suggestions de glossaire après la tâche**. **Sur cet ordinateur** trouve les termes récurrents localement. **With AI** ajoute une analyse par cible. Les modèles compatibles peuvent aussi proposer des termes dans les lots contre des jetons de sortie supplémentaires. Vérifiez avant approbation.
- **Vérifier l’orthographe en contexte**. Ouvrez l’original et la traduction sous **Révision en direct → Texte uniquement**. Choisissez le bon glossaire parmi ceux proposés. Vérifiez exemples et codes de langue, puis corrigez et approuvez la graphie ou rejetez-la. Sélectionnez ce glossaire pour une prochaine tâche. La validation ne modifie pas les sous-titres actuels.
- **Mémoire de traduction**. Approuvez une traduction entière pour réutilisation si source normalisée, langues et contexte local concordent. Sans contexte, elle reste une suggestion. Pour des tâches distinctes, activez **Mémoire de série** et gardez le même titre pour partager localement personnages, termes approuvés et mémoire. Chaque traduction du glossaire reste liée à sa paire de langues.

<a name="choose-where-a-term-applies"></a>

### Définir la portée d’un terme

Un mot peut désigner une personne dans une scène et être un nom commun dans la suivante. Limitez la traduction aux sous-titres concernés dans le glossaire JSON. Pour une variante régionale, vérifiez aussi les langues. Examinez les alias avant d’approuver des entrées de même graphie.

Dans la terminologie du projet, prévisualisez les imports CSV, JSON ou TMX et choisissez les conflits à ignorer ou remplacer. Seules les entrées compatibles sans alias se fusionnent. Vérifiez l’ordre, la première traduction choisie l’emporte.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Réutiliser une traduction ou comparer des formulations

Une réponse brève peut changer de sens selon la scène. La réutilisation automatique exige une entrée approuvée et une concordance de source normalisée, de langues et de contexte. Dans une scène, SubNyx peut aussi éviter de retraduire un échange identique si les indices concordent.

Pour une correspondance partielle, vérifiez nombres, casse et négation avant de copier. Un index accélère la recherche dans une grande mémoire SQLite locale. Modifier la source ou les langues d’une entrée la réduit au rang de suggestion.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### Comment garder les mêmes noms de personnages sur toute une saison ?

Conservez le même titre pour chaque épisode et activez **Mémoire de série**. Ajoutez les personnages à la liste. En 0.22.0, les propositions de glossaire attendent votre révision après chaque tâche. Approuvez les graphies voulues puis choisissez ce glossaire pour l’épisode suivant.

Prévisualisez les modifications de personnages et importez ou exportez les termes approuvés par paire de langues. Pour les anciens termes sans langue, précisez la paire avant copie. Les validations restent acquises. La mémoire choisie pour la tâche prime sur celle de la série et son glossaire sur les termes communs correspondants.

<a name="check-a-season-for-inconsistencies"></a>

### Repérer les incohérences d’une saison

Lancez l’analyse terminologique locale de la saison pour recueillir les noms récurrents et valider leur orthographe. Après traduction, contrôlez la cohérence du projet pour repérer termes oubliés ou répliques non traduites. Relisez le dialogue voisin avant de corriger des copies distinctes.

Filtrez par fichier ou texte. Si deux variantes sont voulues, consignez la variante admise ou ignorez l’alerte. En cas d’erreur, vérifiez le sous-titre signalé. SubNyx vérifie les fichiers analysés avant d’écrire la copie corrigée.

<a name="fast-balanced-refined-and-best-quality"></a>

## Rapide, Équilibrée, Soignée et Qualité optimale

Pour un épisode, commencez par **Traduire → Qualité → Équilibrée**. Pour un brouillon rapide afin de repérer les omissions après OCR, essayez **Rapide**. Le préréglage détermine la composition des lots, les informations transmises au modèle compatible et les contrôles du brouillon.

| Préréglage | Jetons par lot¹ | Contexte | Contrôles locaux | Utilisation |
| --- | ---: | --- | --- | --- |
| **Rapide** | 1 500 | Aucun | Souple | Première lecture d’un long fichier. De grands lots peuvent réduire les requêtes et les consignes répétées. |
| **Équilibrée** | 900 | Intelligent | Normal | Dialogue courant. Une réponse en début de lot peut tenir compte de la question précédente. |
| **Soignée** | 600 | Intelligent | Professionnel | Relecture avant édition. SubNyx peut demander des corrections ciblées et garder automatiquement celles qui passent les contrôles. Petits lots et nouvelles tentatives peuvent coûter davantage. |
| **Qualité optimale (expérimental)** | 600 | Intelligent | Professionnel | Pour juger un second avis. Après le passage soigné, SubNyx enregistre les sous-titres puis envoie une sélection d’originaux et brouillons à risque à un réviseur OpenRouter. |

¹ Budget approximatif de dialogue. Instructions, contexte et réponses comptent aussi. Valeurs par défaut pour les modèles acceptant des consignes. Vérifiez les valeurs effectives avec un projet ou des réglages enregistrés.

**Quelle part faire relire ?** Le mode optimal inclut tous les sous-titres admissibles si la langue source reste inconnue. **Contrôles qualité → Révision complète** sélectionne aussi leur totalité. Le mode optimal fournit alors une seule révision renforcée, les autres une révision standard. Les deux options nécessitent une clé OpenRouter et peuvent coûter même si la traduction est locale. Choisissez un modèle ou laissez le champ vide pour le modèle configuré. Sous **Révision**, acceptez ou rejetez les propositions puis enregistrez une copie. Un changement de locuteur ou une plaisanterie peut encore passer inaperçu.

![De l’anglais au français · OpenRouter · Équilibrée](../assets/nyx/quality-fr.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Taille des lots, scènes et vitesse

Sous **Paramètres avancés**, ajustez séparément taille, contexte et rigueur. Changer de préréglage conserve les options modifiées à la main.

- **Traducteur, vitesse et coût** → **Lots**. **Par scène** découpe selon les pauses choisies. Pour une interview aux réponses brèves et espacées, essayez **Regroupé** pour regrouper davantage de dialogue tout en séparant les grands silences. **Taille fixe** ignore les pauses. Les trois préservent les temps. Comparez plan et estimation avant de démarrer. Nouvelles tentatives, réparations et langues supplémentaires peuvent augmenter le total.
- **Contrôles qualité**. Dans **Règles de vitesse de lecture**, choisissez **Limites personnalisées** pour signaler les dépassements de longueur ou vitesse. Les contrôles locaux ne consomment aucun jeton du fournisseur. Vous pouvez limiter les passages de révision ciblée ou autoriser un autre réviseur. Ce plafond vise uniquement ces révisions.

Réglez indépendamment les lots simultanés, l’intervalle entre requêtes et le nombre de fichiers en cours. Intelligent et Complet traitent les lots de chaque fichier dans l’ordre pour exploiter les traductions précédentes.

<a name="limit-the-complete-request"></a>

### Limiter la requête entière

Réglez `--request-token-limit` pour inclure consignes, contexte, dialogue, réponse et marge de sécurité. Comparez le plan obtenu avant traduction. Cette limite par requête ne plafonne pas le prix de l’épisode.

<a name="tone-formality-and-arabic-agreement"></a>

### Ton, registre et accords en arabe

**Style et formulation**. Choisissez Naturel, Formel, Animé ou Littéral. De l’anglais vers l’arabe avec une IA compatible, **Standard** suit le contexte, **Contrôle intelligent** peut demander de revérifier les accords douteux et **Strict** ajoute des indications par sous-titre et privilégie le masculin quand le genre d’une personne reste indéterminé. Ce dernier peut consommer beaucoup de jetons d’entrée.

<a name="check-the-translation-before-delivery"></a>

## Vérifier avant livraison

Cherchez d’abord les omissions et balises endommagées. Filtrez ensuite par vitesse et longueur. Enfin, lisez plusieurs sous-titres consécutifs. Une réplique peut respecter toute la structure et s’adresser à la mauvaise personne.

- **Lisibilité**. Vérifiez les caractères par seconde (CPS), par ligne (CPL) et le nombre de lignes. Adaptez les limites au public. Une ligne longue peut nécessiter une coupure mieux choisie ou moins de mots.
- **Cohérence** repère les graphies différentes d’un nom au fil des épisodes. Avant un remplacement groupé, vérifiez locuteur, glossaire approuvé et contexte.
- **Second avis**. Un réviseur peut repérer une faiblesse ou proposer un changement de sens. Comparez les deux versions à la source, acceptez ou rejetez les conseils et enregistrez vos décisions.
- **Livraison**. Vous pouvez inclure le fichier traduit, une copie bilingue et des rapports. Utilisez le CSV pour localiser les alertes, le HTML pour lire et le JSON pour automatiser. Gardez confidentiels les rapports contenant des sous-titres.

Fixez séparément longueur, vitesse de lecture et durée. Vérifiez les alertes de nombres modifiés, passages non traduits et répliques perdues. Si possible, la redistribution déplace la coupure entre mots sans toucher aux temps.

<a name="check-arabic-dialogue-in-context"></a>

### Contrôler le dialogue arabe en contexte

De l’anglais vers l’arabe, vérifiez le locuteur et l’échange précédent avant de juger un titre, un genre ou un duel incorrect. Une alerte de nom manquant invite à relire la ligne et laisse le brouillon intact.

Les contrôles facultatifs **Netflix Arabic** suivent le guide public Arabic Timed Text Style Guide. Ils émettent des alertes sur les lignes longues, la ponctuation et la présentation des locuteurs. L’option de raccourcissement peut demander une formulation plus concise. Vérifiez le sens même si les contrôles de noms, nombres, négation et formes d’adresse passent.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Choisir un réviseur ou vérifier un brouillon

Pour les corrections ciblées, choisissez le réviseur et limitez le nombre de sous-titres à vérifier. Un autre réviseur peut recevoir original et brouillon. Pour une traduction existante, comparez les fichiers et sélectionnez les lignes signalées, une plage ou tout le fichier. Avant d’autoriser la révision en ligne, vérifiez destinataire, plafond de requêtes et jetons estimés. Acceptez ou refusez chaque suggestion.

Pour les brouillons existants, le décompte peut persister entre sessions. Vérifiez les requêtes restantes et le budget estimé en jetons. Consultez la consommation passée ou revérifiez une réponse enregistrée sans nouvelle requête payante.

<a name="decide-which-suggestions-to-keep"></a>

### Choisir les suggestions à retenir

Si le réviseur déplace des mots entre deux sous-titres, accepter la moitié de la correction risque de répéter ou perdre une expression. Examinez les changements liés ensemble. Mettez en pause pour comparer brouillon, suggestion et motif. Revenez aux cas incertains en rouvrant les mêmes fichiers et enregistrez les corrections acceptées dans un nouveau fichier.

Pour demander conseil à votre agent, copiez jusqu’à dix répliques avec leur traduction. Vérifiez la destination. Collez sa réponse JSON dans SubNyx pour validation avant de choisir les corrections.

<a name="video-playback-and-track-matching"></a>

### Lecture vidéo et correspondance des pistes

Choisissez une piste intégrée, un fichier associé à la vidéo ou **Ajouter des sous-titres** pour ouvrir un autre fichier. Quand une piste répartit une phrase sur deux sous-titres, les numéros peuvent se décaler. SubNyx associe les textes selon les temps. Un tiret indique qu’aucune correspondance n’est fiable. Vérifiez piste et synchronisation avant toute modification.

Au besoin, SubNyx prépare localement une copie temporaire pour le navigateur. ASS et SSA utilisent libass pour les styles. Des polices absentes peuvent changer l’aspect. Les lignes SRT et WebVTT superposées s’empilent en texte brut.

<a name="follow-playback-or-jump-to-a-line"></a>

### Suivre la lecture ou aller à une réplique

Avec **Défilement automatique**, la liste suit la vidéo et garde le sous-titre actuel visible. Cliquez de chaque côté d’une ligne pour rejoindre l’instant et mettre en pause. Modifier, chercher ou faire défiler suspend le suivi pour garder la ligne en place. Réactivez le défilement automatique pour suivre la vidéo.

<a name="apply-an-edit-and-save-a-copy"></a>

### Appliquer une correction et enregistrer une copie

Corrigez le texte et cliquez sur **Appliquer la modification**. Le lecteur affiche aussitôt la modification et SubNyx garde un brouillon local de récupération. Rejouez la réplique ou utilisez **Annuler** et **Rétablir**. **Enregistrer les sous-titres** crée un fichier `.reviewed` distinct. Pour plusieurs pistes, choisissez **Enregistrer toutes les pistes modifiées**. La vidéo et le sous-titre d’origine restent intacts.

<a name="recover-a-review-draft"></a>

### Restaurer un brouillon de révision

Rouvrez la vidéo et la piste. Si plusieurs brouillons locaux correspondent, vérifiez la version à restaurer. Comparez les lignes signalées d’un ancien brouillon à l’original actuel avant validation. Les corrections restent provisoires jusqu’à l’enregistrement d’une copie révisée.

<a name="review-two-files-without-video"></a>

### Comparer deux fichiers sans vidéo

Ouvrez **Texte uniquement**, chargez original et traduction, puis filtrez les alertes ou cherchez des deux côtés. Dépliez une ligne pour voir le dialogue voisin, les locuteurs et les termes approuvés. Inspectez aussi les balises de position ASS ou d’annotation ruby. Vérifiez le rendu après modification. [Commandes et raccourcis de révision](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Corriger les répétitions et l’orthographe

Sous **Texte uniquement**, choisissez une sélection, les résultats filtrés ou tous les sous-titres. Saisissez un remplacement ou chargez un préréglage JSON. Les règles s’exécutent de haut en bas. Cliquez sur **Prévisualiser les modifications**, vérifiez les correspondances puis choisissez **Appliquer l’aperçu**. Annulez l’ensemble si nécessaire. Enregistrez les règles pour les épisodes suivants.

Vérifiez localement jusqu’à 100 sous-titres à la fois. L’anglais américain est fourni. Pour les autres langues, choisissez le fichier Hunspell `.aff` voisin de son `.dic` et confirmez la langue. Chargez un glossaire approuvé et donnez l’identifiant d’un sous-titre source pour chercher les formes possibles.

<a name="start-with-a-file-or-a-season"></a>

## Commencer avec un fichier ou une saison

1. Sous **Traduire**, choisissez **Fichier de sous-titres**, **Sous-titres intégrés à une vidéo** ou **Dossier de fichiers**. Choisissez la source puis **Vérifier**. Vérifiez que la piste de l’épisode contient tout le dialogue. Une piste forcée peut ne contenir que les inscriptions.
2. Réglez les langues source et cible. Sélectionnez manuellement une piste mal étiquetée. Pour les sous-titres en images, vérifiez d’abord l’OCR local et les données linguistiques. Une erreur sur un nom peut se propager à toutes les étapes.
3. Choisissez traducteur et qualité. Vérifiez les lots prévus et les données qui peuvent sortir de l’ordinateur. Cochez **Estimer uniquement le coût, sans traduire** pour planifier. Pour traduire, décochez cette case et vérifiez la destination et le prix avant de commencer.
4. Pour une saison, vérifiez la sélection, les sous-titres existants et les motifs d’exclusion. En mode dossier, les fichiers existants sont toujours préservés. **Tout traduire** crée de nouvelles copies. Suivez chaque épisode dans **Tâches**. Ouvrez ensuite le chemin indiqué, surtout si une copie numérotée était nécessaire.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Choisir une piste et lire les sous-titres en images

Réglez **De** avant de choisir la piste. **Auto** cherche d’abord une langue correspondante puis examine les pistes sans étiquette. Si l’étiquette est fausse, choisissez le numéro de piste. Pour du texte illisible, comparez les aperçus locaux d’encodage avant traduction.

Pour PGS ou SUP, indiquez la langue à l’écran. Dans **Révision en direct → Avec vidéo**, choisissez la piste en images puis **Lancer l’OCR**. Utilisez **Prochain problème OCR** et **Examiner l’image originale** pour vérifier les mots incertains. Remplissez les blancs, enregistrez le SRT corrigé et traduisez ce fichier.

Pour les images difficiles, SubNyx peut varier contraste et disposition lors d’un nouvel essai. Choisissez la langue affichée et, pour le chinois, la bonne écriture. Réutilisez les résultats OCR pour une autre traduction ou partez du SRT corrigé pour éviter de répéter une erreur.

<a name="folder-filters-and-multilingual-output"></a>

### Filtres de dossier et sortie multilingue

Choisissez les sous-dossiers à inclure ou non et quand ignorer les traductions existantes. Filtrez par statut après analyse pour comprendre les exclusions. Masquer un fichier coché ne le désélectionne pas. Revenez à **Tous les statuts** pour vérifier la sélection entière.

Réglez **Fichiers simultanés** de 1 à 4. OCR, mémoire partagée et certains services imposent un traitement séquentiel. Saisissez des codes comme `fr, ja` dans **Autres langues cibles**. Chaque langue ajoute un passage et un fichier. Sous **Style et formulation**, affichez l’original au-dessus de la traduction sans requête supplémentaire.

<a name="protect-existing-subtitles"></a>

### Protéger les sous-titres existants

SubNyx écrit normalement en UTF-8 à côté de la source avec la langue cible dans le nom. Les sous-titres texte gardent leur format. Les images et pistes mov_text extraites donnent du SRT. Pour un dossier, cherchez une copie numérotée si le nom est pris. Vérifiez le chemin indiqué par langue avant ouverture.

<a name="choose-a-translation-service"></a>

## Choisir un service de traduction

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### Peut-on traduire un fichier SRT en français gratuitement ou hors ligne ?

Ouvrez le SRT, choisissez le **français** comme langue cible puis un service. Certains services d’IA en ligne facturent à l’usage.

- **Free** envoie le dialogue à un traducteur en ligne sans clé API.
- Pour **traduire hors ligne**, installez un paquet Argos pour vos langues ou utilisez via Ollama ou un serveur local un modèle prenant en charge les deux langues. Téléchargez les ressources à l’avance. Gardez réviseurs et secours en local ou désactivez-les.

<a name="which-service-fits-your-project"></a>

### Quel service convient au projet ?

| Objectif | Choix | À vérifier |
| --- | --- | --- |
| Traduction rapide sans clé | Free | Dialogue envoyé en ligne à Google Traduction non officiel et éventuellement MyMemory. Pas de consignes personnalisées. |
| Maîtriser modèle et consignes | OpenAI, OpenRouter, Gemini ou serveur compatible | Modèle, prix, hébergement et services de secours. |
| API de traduction directe | DeepL, Google Cloud, Azure ou LibreTranslate | Langues prises en charge, abonnement, limites et état du test de connexion choisi. |
| Session d’agent existante | Codex, Hermes ou Claude Code | Connexion, quota et données accessibles au service de l’agent. |
| Traduction sur l’ordinateur | Paire Argos installée ou serveur de modèle local | Vérifiez l’adresse et désactivez secours externes, analyse IA et révision en ligne. L’installation du modèle peut nécessiter Internet. |

<a name="check-a-provider-before-translating"></a>

### Vérifier le fournisseur avant traduction

Dans **Fournisseurs**, vérifiez les langues et choisissez le serveur et le modèle. Gardez la clé pour la session ou utilisez le coffre système si possible. Clé enregistrée, connexion réussie et ancien test de traduction sont trois indications distinctes. Le test facultatif de trois sous-titres envoie un extrait au fournisseur et peut consommer du quota.

Sur OpenRouter, vérifiez l’ordre des hébergeurs et les basculements permis. Un effort de raisonnement accru sur les modèles compatibles peut allonger le délai et augmenter la facture. Revérifiez les tarifs après changement de modèle.

<a name="compare-translators-and-choose-backups"></a>

### Comparer les traducteurs et prévoir des secours

Ouvrez un projet et choisissez **Comparer les traducteurs**. Sélectionnez un fichier texte de sous-titres, une cible et au moins deux fournisseurs configurés. Vérifiez l’estimation avant confirmation. Chacun reçoit les mêmes 3 à 20 premiers sous-titres et peut facturer l’essai. Notez les résultats et choisissez le traducteur du projet.

Sous **Traducteur, vitesse et coût**, séparez les **Traducteurs de secours** par des virgules. Si le premier service échoue, un autre peut recevoir le dialogue. **Routage OpenRouter** détermine les hébergeurs d’un même modèle. Fixez leur ordre ou privilégiez prix bas ou réponses rapides.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Estimer le coût et vérifier les données envoyées

**Exemple réel sur 522 sous-titres.** De l’anglais vers l’arabe avec OpenRouter, qualité équilibrée et contexte intelligent, SubNyx a estimé **35 lots au premier passage** pour l’épisode 15 de *Let This Grieving Soul Retire!*. Faute de tarif, le coût reste inconnu. La capture précède l’envoi. Modèle, contexte, cible supplémentaire ou nouvelle tentative peuvent changer le total.

![Estimation locale de 35 lots pour 522 sous-titres, prix inconnu et estimation seule cochée](../assets/nyx/estimate-fr.png)

Ouvrez **Données envoyées → Détails du transfert** pour chaque langue. Dialogue, identifiants, repères de mise en forme, métadonnées choisies et contexte pertinent peuvent être transmis. La révision peut envoyer source et brouillon. La vidéo reste locale. Comparez la consommation indiquée à la facturation du fournisseur. [Disponibilité et limites des fournisseurs](PROVIDER_STATUS.md)

Pour un tarif personnalisé, indiquez séparément les prix par million de jetons d’entrée et de sortie. Après traduction, comparez la consommation enregistrée à l’estimation et à la facture. Des données manquantes peuvent laisser des coûts inconnus.

<a name="when-a-job-goes-wrong"></a>

## En cas de problème

| Problème | Comportement de SubNyx | Vérifications à faire |
| --- | --- | --- |
| Fichier enregistré, révision inachevée | La traduction valide et les corrections acceptées sont conservées. La révision facultative s’arrête. | Ouvrez le fichier. Si la réponse s’est perdue, vérifiez la consommation du service avant une autre révision. |
| Un fichier terminé réapparaît dans la file du dossier | Les textes courts sont difficiles à reconnaître. L’analyse bilingue doit retrouver les originaux et ne peut vérifier les pistes intégrées ni les images. | Vérifiez la sortie et décochez les éléments terminés avant le lancement pour éviter de payer deux fois. |
| Une traduction manque | Garde si possible les réponses valides et cible les identifiants manquants. Peut diviser un lot en échec. | Examinez les lignes en attente et le nombre de tentatives. Répéter les appels peut coûter. |
| Service limité en débit | Les services compatibles respectent les délais de reprise et réduisent les requêtes simultanées. | Vérifiez quota et secours actifs avant de réessayer. Le secours peut être un autre destinataire. |
| Connexion perdue après envoi | Le fournisseur a pu traiter la requête. | Consultez son activité avant de renvoyer. L’absence d’accusé ne garantit pas la gratuité. |
| Arrêt en cours de route | Les points de reprise compatibles gardent le travail par langue. | Reprenez avec la même entrée et les mêmes réglages. Gardez la progression incompatible et vérifiez le coût avant de recommencer. |
| Traduction terminée, destination inaccessible | Pour un seul fichier, une copie de récupération vérifiée peut exister. | Dans **Tâches**, utilisez **Rechercher les copies récupérées** et **Enregistrer la copie récupérée** avant **Réessayer**. Gardez les fichiers de récupération si la vérification échoue. |
| Une phrase sonne faux | Les contrôles locaux peuvent la signaler ou la laisser passer. | Comparez source, OCR, locuteur, termes, brouillon et fichier enregistré. Corrigez la ligne en révision. Ne modifiez les données communes que sur preuve. |

[Récupération et retour en arrière](ADVANCED_USAGE.md) · [Limites connues](../KNOWN_LIMITATIONS.md) · [Diagnostic et assistance](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Si la réponse oublie une réplique

Si un lot revient incomplet, chaque réponse conserve son identifiant. SubNyx peut garder les réponses valides, réclamer les identifiants absents et diviser une requête en échec. Il recherche aussi les identifiants inattendus, les repères altérés et les commentaires parasites. Vérifiez si du texte original reste à traduire dans les passages non résolus.

Vérifiez le décompte des tentatives. Une reprise réseau répète l’envoi, une reprise de validation demande une réponse exploitable et une division crée plusieurs petites requêtes. Toutes peuvent peser sur la facture.

<a name="resume-a-season-or-retry-selected-files"></a>

### Reprendre une saison ou relancer certains fichiers

Après redémarrage, examinez d’abord fichiers terminés et copies récupérées. Pour un dossier interrompu, reprenez l’identifiant précédent avec les mêmes entrées et réglages. SubNyx vérifie la progression avant de continuer. Pour quelques échecs, corrigez les problèmes comme les données OCR manquantes puis sélectionnez ces épisodes. Relancer une tâche terminée crée une traduction indépendante.

<a name="job-history-reports-and-benchmarks"></a>

### Historique, rapports et évaluations

Ouvrez la tâche en cours pour prévisualiser le brouillon et suivre chaque fichier. Vous pouvez suspendre, reprendre ou arrêter. Vérifiez les fichiers terminés avant de ne relancer que les échecs.

Pour une entrée, le pourcentage compte les sous-titres acceptés toutes langues confondues, sans compter deux fois les reprises. Il reste sous 100 % pendant les contrôles et la sauvegarde. Il atteint 100 % quand tout est enregistré et résolu. Pour un dossier, le suivi compte les fichiers.

Si le navigateur se déconnecte, choisissez **Se reconnecter** pour vérifier la même tâche. Sans confirmation d’envoi, cherchez d’abord la tâche dans **Tâches**. Fermer l’alerte ne stoppe pas une tâche déjà lancée sur le serveur. Renvoyer le fichier pourrait doubler la facture.

Dans **Tâches**, cherchez par nom ou filtrez par statut. Dépliez la tâche pour voir fichiers et coûts. Avant traduction, choisissez les rapports CSV, JSON ou HTML disponibles dans **Fichiers de sortie**. Dans un projet, **Comparer les traducteurs → Tableau comparatif des fournisseurs** présente requêtes, jetons et coûts enregistrés par service. Une consommation inconnue peut être facturée.

Pour une [évaluation privée](BENCHMARK.md) à partir de corrections, lancez `subnyx benchmark verify --data FOLDER` avant de comparer les scores. Par défaut, les jugements en cache servent au calcul. Une valeur positive de `--max-usd` autorise les requêtes payantes à OpenRouter.

<a name="install"></a>

## Installation

[Nouveautés de la version 0.22.0](../CHANGELOG.md) · **Anciennement Nyx AI Translator.** [Changements de la version 0.21.0](MIGRATION_V0.21.0.md).

Téléchargez `SubNyx-0.22.0-Public-Source.zip` sur [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), comparez son empreinte SHA-256 à celle de `SHA256-DOWNLOADS.txt` sur la même page et décompressez-le dans un dossier accessible en écriture. Internet est nécessaire pour installer les dépendances. [Avant une mise à niveau, faites une sauvegarde.](#upgrade-an-existing-python-installation)

**Windows** · Double-cliquez sur `1 - Install SubNyx.cmd` pour installer les dépendances et ouvrir l’interface web locale. Ensuite, utilisez `2 - Open SubNyx Web GUI.cmd` ou `3 - Open SubNyx CLI Menu.cmd`. Voir le [démarrage rapide sous Windows](../WINDOWS_QUICK_START.md).

**macOS et Linux** · Utilisez CPython 3.11 à 3.13 avec `venv`. Sous macOS avec Homebrew, lancez `brew install python@3.12` et utilisez `python3.12` à la place de `python3` ci-dessous. Sous Debian avec un Python compatible, installez `python3-venv`. Exécutez les commandes depuis le dossier décompressé.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Pour la vidéo et les pistes intégrées, ajoutez FFmpeg et FFprobe. MKVToolNix est facultatif. L’OCR local des images PGS/SUP vers SRT nécessite Tesseract et les données de langue correspondantes. L’installation complète Windows inclut ces outils et l’OCR anglais. Voir [outils natifs](ADVANCED_USAGE.md#native-media-tools) et [limites par plateforme](../KNOWN_LIMITATIONS.md).

Pour Python, choisissez `nyx_ai_translator-0.22.0-py3-none-any.whl` ou les sources `nyx_ai_translator-0.22.0.tar.gz`. Installez [le paquet wheel local](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) dans un environnement virtuel. Prenez le ZIP complet pour les lanceurs Windows.

<a name="upgrade-an-existing-python-installation"></a>

### Mettre à niveau une installation Python existante

Les commandes `subnyx`, `subnyx-gui` et `subnyx-mcp` coexistent avec `nyx-translator`, `nyx-translator-gui` et `nyx-translator-mcp`. Lanceurs, profils, projets et historique restent en place. Conservez le nom de paquet Python `nyx-ai-translator` et vos noms de dossiers actuels.

**Retour à la version 0.20.4 ?** L’ancienne version peut ne pas reconnaître les nouvelles mentions SRT, surtout après un changement d’ordinateur. Laissez l’écrasement désactivé, excluez les fichiers terminés et prévisualisez le lot avant tout envoi. Consultez [migration et retour en arrière](MIGRATION_V0.21.0.md) pour éviter de payer deux fois.

Enregistrez les brouillons, arrêtez SubNyx et sauvegardez en lieu privé profil, projets, sous-titres et progression. Gardez l’ancien programme d’installation. Suivez [mise à niveau, réparation et retour en arrière](ADVANCED_USAGE.md#upgrade-an-existing-python-installation) et vérifiez vos préférences avant de reprendre. Voir [migration des anciennes versions](MIGRATION_V0.3.1.md) et [notes de version](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Réglages, outils et assistance

Dans **Paramètres**, enregistrez les valeurs par défaut des prochaines tâches. Modifiez une seule tâche dans **Traduire**. Exportez vos préférences dans un nouveau JSON pour les transférer. Les adresses et modèles y figurent, les clés sont exclues. Vérifiez l’espace utilisé avant de vider les caches autorisés.

Dans **Aide → Outils facultatifs**, vérifiez les outils multimédias et téléchargez les langues OCR avant déconnexion. Dans **Aide → Vérification du système**, lancez le diagnostic et vérifiez le contenu du ZIP d’assistance. Choisissez une destination puis **Exporter l’archive d’assistance**. Le ZIP exclut le texte des sous-titres et les clés.

<a name="trace-a-failed-job"></a>

### Retrouver la trace d’un échec

Copiez l’identifiant d’assistance de la tâche pour retrouver ses événements dans les journaux locaux. Vérifiez l’archive avant partage. Conservez séparément les rapports de traduction susceptibles de contenir dialogue et chemins de fichiers.

<a name="use-subnyx-with-an-ai-agent"></a>

## Utiliser SubNyx avec un agent IA

Choisissez si l’agent gère seulement la tâche ou traduit aussi le dialogue. Une session connectée Claude Code, Codex ou Hermes utilisée comme traducteur reçoit de petits lots et répond par identifiant. SubNyx valide les réponses et reconstitue le fichier. Le quota et la politique de données du service s’appliquent.

Donnez à l’agent le **[guide d’utilisation de SubNyx pour agents IA](AGENT_INTEGRATION.md)**. Il décrit la CLI automatisable, les options JSON, les 23 outils MCP, les contrôles de coût et confidentialité, les tâches, la récupération et la vérification des résultats. L’agent peut piloter SubNyx même si un autre service traduit le dialogue.

> Examine les pistes de sous-titres de ce dossier. Estime le coût de traduction en français du dialogue anglais. Indique les épisodes ignorés, les services pouvant recevoir le texte, les coûts incertains et les fichiers prévus. Arrête-toi avant tout envoi de dialogue ou démarrage de traduction.

Pour le menu du terminal, lancez `subnyx`. Pour lister les fonctions dans un format exploitable par programme, utilisez `subnyx agent capabilities`. Voir [référence des commandes](../examples/COMMANDS.md), [compétence de l’agent](../agent-skills/nyx-translate-subtitles/SKILL.md) et [schémas](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Se reconnecter à une tâche automatisée

Gardez la clé de soumission et l’identifiant de tâche. Après coupure, vérifiez la tâche avant de renvoyer quoi que ce soit. Réutilisez la clé uniquement pour une demande de lancement identique. Pour les corrections groupées, vérifiez les correspondances et utilisez l’identifiant d’aperçu reçu pour appliquer le changement convenu à une copie. [Commandes et exemples pour agents](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Aide complémentaire

L’interface web regroupe toutes les fonctions usuelles de traduction, révision et gestion de projets. Ouvrez **Aide → Toutes les fonctionnalités** pour retrouver un réglage, ses commandes et les contrôles automatiques en arrière-plan. L’interface existe en anglais, arabe, persan, indonésien, français, vietnamien, portugais du Brésil, danois, espagnol et italien. Les langues de sous-titres disponibles dépendent du traducteur choisi.

[Guide de l’interface web](WEB_GUI_GUIDE.md) · [Utilisation avancée](ADVANCED_USAGE.md) · [Notes de version](../CHANGELOG.md) · [Sécurité](../SECURITY.md) · [Licence MIT](../LICENSE) · [Mentions relatives aux tiers](../THIRD_PARTY_NOTICES.md)
