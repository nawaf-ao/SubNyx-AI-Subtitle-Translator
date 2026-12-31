<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-es-mobile.png"><img src="../assets/nyx/banner-es.png" width="1400" alt="SubNyx — Traductor de subtítulos con IA"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <a href="README.id.md" lang="id">Bahasa Indonesia</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.vi.md" lang="vi">Tiếng Việt</a> · <a href="README.pt-BR.md" lang="pt-BR">Português do Brasil</a> · <a href="README.da.md" lang="da">Dansk</a> · <strong>Español</strong> · <a href="README.it.md" lang="it">Italiano</a></p>

**[Descargar SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Instalación](#install) · [Funciones](#features) · [Demo de Revisión en vivo](#live-review) · [Cómo funciona](#how-a-subtitle-becomes-a-translation) · [Guía para agentes de IA](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Traductor de subtítulos con IA

**Traduce subtítulos de películas, series y anime en Windows, macOS y Linux.** SubNyx es gratuito y de código abierto. Empieza con un archivo SRT, ASS o WebVTT, una pista de subtítulos integrada en un video o una temporada completa.

El contexto inteligente muestra al traductor el diálogo cercano. Reutiliza la [lista de reparto y los términos aprobados](#how-do-i-keep-character-names-consistent-across-a-season) entre episodios. SubNyx conserva los tiempos, los estilos y la [posición de los carteles](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). ¿Ves un error durante la reproducción? Corrígelo al instante con [Revisión en vivo](#live-review). [Los servicios en línea pueden cobrar por traducir](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Funciones

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-es-mobile.png"><img src="../assets/nyx/feature-map-es.png" width="1400" alt="Herramientas de SubNyx. Explora 149 funciones en 17 grupos, desde contexto y reparto hasta revisión, recuperación y automatización."></picture></p>

- **Historia** · [Sinopsis de la serie](#give-the-translator-the-story-behind-the-dialogue) · [Contexto inteligente](#how-smart-context-works) · [Metadatos NFO](#read-a-synopsis-from-a-local-media-file) · [Resumen progresivo](#carry-the-story-across-batches)
- **Entre episodios** · [Reparto y alias](#cast-lists-and-speaker-labels) · [Memoria de serie](#how-do-i-keep-character-names-consistent-across-a-season) · [Comprobaciones de temporada](#check-a-season-for-inconsistencies)
- **En pantalla** · [Revisión en vivo](#live-review) · [Sincronización](#how-a-subtitle-becomes-a-translation) · [Posición de carteles](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [OCR de subtítulos](#choose-a-track-and-read-picture-subtitles)
- **Calidad** · [Cuatro perfiles](#fast-balanced-refined-and-best-quality) · [Comparar traductores](#compare-translators-and-choose-backups) · [Recuperar líneas omitidas](#when-a-reply-skips-a-line)

Abre una sección para explorar **17 grupos** con **149 descripciones de funciones**. Cada enlace lleva a la guía correspondiente.

<details>
<summary><strong>Contexto, reparto y memoria de serie · 35</strong></summary>

**Contexto e interlocutores**

- **[Cuánto diálogo compartir](#how-smart-context-works)** · Líneas cercanas añade hasta tres subtítulos por lado. Completo amplía Inteligente si hay espacio. Ninguno admite notas, terminología y pistas sobre quién habla.
- **[Límite y uso del contexto](#how-smart-context-works)** · Reserva de 100 a 20.000 tokens estimados por solicitud. Los términos coincidentes tienen prioridad. Consulta cuántas traducciones previas entraron y cuántas quedaron fuera.
- **[Nombres de los hablantes](#cast-lists-and-speaker-labels)** · SubNyx lee los nombres del campo Name o Actor en ASS y SSA y de las etiquetas de voz en WebVTT.
- **[Hablantes conocidos en SRT](#cast-lists-and-speaker-labels)** · Confirma qué nombres entre corchetes separar al inicio de una intervención individual o deja el campo vacío para conservarlos.
- **[Turnos en un subtítulo](#who-speaks-and-who-is-listening)** · SubNyx cuenta las líneas que empiezan con guion para indicar a los modelos compatibles cuántas intervenciones puede haber.
- **[Pistas sobre el destinatario](#who-speaks-and-who-is-listening)** · En algunas respuestas del inglés al árabe, un cambio de hablante y un título usado como vocativo ayudan a identificar a quién se habla.

**Reparto y proyectos**

- **[Crear el reparto en local](#build-a-cast-list-from-subtitles)** · Extrae de los subtítulos nombres recurrentes con inicial mayúscula en tu equipo. El género queda sin especificar hasta que lo indiques.
- **[Sugerencias de IA para el reparto](#build-a-cast-list-from-subtitles)** · Fija un límite de gasto y autoriza el envío de líneas seleccionadas a OpenRouter para sugerir el género de cada personaje. Revisa las propuestas antes de usarlas.
- **[Vista previa del reparto](#cast-lists-and-speaker-labels)** · Revisa altas, cambios, bajas y alias compartidos por varios personajes antes de sustituir la lista del proyecto.
- **[Género por línea](#cast-lists-and-speaker-labels)** · En idiomas de destino compatibles, un nombre o alias coincidente puede indicar al modelo el género de quien habla o de alguien mencionado.
- **[Reparto de la escena](#cast-lists-and-speaker-labels)** · Incluye personajes conocidos que hablan o se mencionan en el lote o en los dos subtítulos anteriores o posteriores.
- **[Proyectos de serie portátiles](#keep-a-series-consistent)** · Guarda términos, notas e historial de episodios en una carpeta `.nyx-project`. Cambia idiomas, estilo o salida de una tarea sin alterar los valores del proyecto.
- **[Carpetas de proyecto](#manage-and-recover-a-project)** · Duplica, mueve, archiva o restaura un proyecto. Marcarlo como eliminado conserva los archivos multimedia y las traducciones.
- **[Diagnóstico y recuperación](#manage-and-recover-a-project)** · Project Doctor detecta archivos ausentes y bases de datos dañadas. SubNyx puede restaurar ajustes, reparto o glosarios ilegibles desde copias válidas.

**Glosarios y terminología**

- **[Traducciones preferidas](#glossary-series-memory-and-translation-memory)** · Adjunta un glosario JSON o aprueba términos del proyecto para orientar al traductor y señalar omisiones al revisar.
- **[Buscar términos en local](#glossary-series-memory-and-translation-memory)** · Detecta nombres y palabras recurrentes en un archivo con recuentos e identificadores de subtítulos de ejemplo.
- **[Glosario con IA](#glossary-series-memory-and-translation-memory)** · Pide un análisis por idioma de destino o deja que los modelos compatibles propongan términos al traducir. Esto consume tokens de salida adicionales sin otra solicitud. En 0.22.0 las propuestas se revisan al terminar y no orientan los lotes posteriores.
- **[Significado según la escena](#choose-where-a-term-applies)** · Si una palabra cambia de sentido, limita su traducción en el glosario JSON a un intervalo de subtítulos, archivo e idioma de destino concretos.
- **[Términos regionales](#choose-where-a-term-applies)** · Define preferencias por par de idiomas. A igual alcance, la entrada regional coincidente prevalece sobre la general.
- **[Variantes y mayúsculas](#choose-where-a-term-applies)** · Agrupa alias bajo una traducción aprobada y detecta aprobaciones incompatibles. Usa mayúsculas en los nombres para evitar coincidencias con palabras comunes en minúscula.
- **[Terminología del proyecto](#choose-where-a-term-applies)** · Busca entradas del glosario y la memoria por texto o estado, edita traducciones y notas y aprueba, rechaza o elimina entradas.
- **[Combinar entradas del glosario](#choose-where-a-term-applies)** · Une entradas compatibles sin alias. Se conservan la primera traducción seleccionada, todas las notas y la puntuación de confianza más alta.
- **[Intercambiar glosarios y memorias](#choose-where-a-term-applies)** · Exporta entradas del proyecto en CSV, JSON o TMX o revisa la importación y elige si omitir o sustituir las entradas en conflicto.

**Memoria de traducción y comprobaciones de temporada**

- **[Reutilizar diálogos aprobados](#reuse-a-line-or-compare-similar-wording)** · SubNyx puede reutilizar automáticamente una traducción aprobada si coinciden el original normalizado, el par de idiomas y el contexto cercano.
- **[Diálogo repetido en una escena](#reuse-a-line-or-compare-similar-wording)** · SubNyx puede traducir una frase repetida una sola vez si coinciden el diálogo cercano, los hablantes y las demás pistas.
- **[Comparar frases parecidas](#reuse-a-line-or-compare-similar-wording)** · Revisa la similitud y las diferencias de cifras, mayúsculas o negación en inglés antes de copiar una traducción aprobada.
- **[Memoria local](#reuse-a-line-or-compare-similar-wording)** · Elige un archivo SQLite nuevo o existente y revisa las traducciones que SubNyx guarda como propuestas antes de aprobar su reutilización.
- **[Corregir una traducción guardada](#reuse-a-line-or-compare-similar-wording)** · Editar la traducción conserva su contexto. Cambiar el original o el par de idiomas deja la entrada solo como sugerencia.
- **[Búsquedas más rápidas](#reuse-a-line-or-compare-similar-wording)** · Crea o actualiza un índice local para agilizar las búsquedas en memorias grandes sin alterar entradas aprobadas.
- **[Glosario de temporada](#check-a-season-for-inconsistencies)** · Fija un mínimo de episodios para nombres y frases recurrentes. Traduce los términos elegidos y guárdalos en la memoria de serie o exporta el borrador en JSON.
- **[Preferencias por episodio](#how-do-i-keep-character-names-consistent-across-a-season)** · Elige otra memoria o da prioridad al glosario de la tarea sobre los términos coincidentes de la serie.
- **[Actualizar el reparto](#how-do-i-keep-character-names-consistent-across-a-season)** · Comprueba cuántos nombres añadirá o actualizará el reparto del proyecto antes de integrarlo. Importa o exporta listas en JSON o CSV.
- **[Glosario de serie](#how-do-i-keep-character-names-consistent-across-a-season)** · Consulta cuántos términos son nuevos o han cambiado antes de importar o exporta términos aprobados por par de idiomas en JSON.
- **[Términos antiguos](#how-do-i-keep-character-names-consistent-across-a-season)** · Copia términos sin etiquetas de idioma a un par de idiomas sin perder las aprobaciones existentes.
- **[Avisos de temporada](#check-a-season-for-inconsistencies)** · Busca por episodio, subtítulo o texto. Acepta una variante, descarta un aviso o corrige una copia cuando SubNyx confirme que los archivos siguen intactos.

</details>

<details>
<summary><strong>Archivos, formato y servicios de traducción · 40</strong></summary>

**Archivos, pistas de video y OCR**

- **[Comprobaciones de entrada](#start-with-a-file-or-a-season)** · SubNyx señala caracteres dañados y texto suelto y se detiene antes de traducir si detecta tiempos inválidos.
- **[Vista previa de codificación](#choose-a-track-and-read-picture-subtitles)** · Compara hasta tres muestras de texto ilegible antes de elegir una codificación como Windows-1256 para árabe.
- **[Idioma de origen](#start-with-a-file-or-a-season)** · Compara etiquetas de pistas con muestras locales del diálogo y corrige detecciones erróneas.
- **[Buscar la pista de diálogo](#choose-a-track-and-read-picture-subtitles)** · Consulta por qué SubNyx prefiere el diálogo completo a los carteles, revisa idiomas y formatos o elige por número.
- **[Pistas de texto MP4 y MOV](#protect-existing-subtitles)** · Extrae un SRT sincronizado de una pista `mov_text` sin modificar el video.
- **[OCR de imágenes difíciles](#choose-a-track-and-read-picture-subtitles)** · Elige entre 13 idiomas y sistemas de escritura, incluidos el árabe y las dos escrituras chinas. SubNyx puede reintentar la lectura con otro contraste y distribución.
- **[Verificar el OCR con la imagen](#choose-a-track-and-read-picture-subtitles)** · Salta a las lecturas dudosas durante la reproducción. Compara la imagen original y corrige líneas vacías o tiempos finales ausentes en el SRT.
- **[Reutilizar texto reconocido](#choose-a-track-and-read-picture-subtitles)** · SubNyx guarda los resultados del OCR por separado para otras traducciones.

**Temporadas, idiomas y archivos de salida**

- **[Una fuente por episodio](#folder-filters-and-multilingual-output)** · Explora subcarpetas, incluidos archivos TS y M2TS. Revisa la pista o archivo de subtítulos de cada episodio y selecciona los que estén listos.
- **[Omitir episodios traducidos](#folder-filters-and-multilingual-output)** · Omite solo resultados verificados de SubNyx, cualquier subtítulo válido coincidente o vuelve a traducir.
- **[Varios idiomas de destino](#folder-filters-and-multilingual-output)** · Traduce y guarda un archivo por idioma, incluso con códigos compatibles ausentes del menú.
- **[Subtítulos bilingües](#folder-filters-and-multilingual-output)** · Muestra el original encima de su traducción en el mismo archivo sin otra solicitud.
- **[Sin sobrescritura](#protect-existing-subtitles)** · Conserva el original y guarda a su lado una copia numerada si el nombre del archivo para ese idioma ya existe.

**Formato, nombres e idioma**

- **[Etiquetas y saltos de línea](#how-subnyx-protects-subtitle-formatting)** · SubNyx sustituye elementos protegidos por marcadores temporales y comprueba su orden al reconstruir cada subtítulo.
- **[Estructura WebVTT](#how-subnyx-protects-subtitle-formatting)** · Traduce el texto visible conservando identificadores, ajustes de tiempo, etiquetas de voz, bloques de estilo y notas.
- **[Dibujos ASS](#how-subnyx-protects-subtitle-formatting)** · SubNyx conserva los dibujos vectoriales. Si un evento mezcla comandos de dibujo y diálogo, lo deja sin traducir y te avisa.
- **[Énfasis en línea](#italics-and-other-inline-styles)** · Por defecto, SubNyx quita negrita, cursiva, subrayado y tachado cuando es seguro. Puedes conservarlos o dejar que decida según la escritura.
- **[Ajustar el énfasis](#italics-and-other-inline-styles)** · Los modelos compatibles pueden traducir frases aptas completas. SubNyx restaura el énfasis si identifica sin ambigüedad el fragmento traducido.
- **[Formato de nombres](#names-text-direction-and-credits)** · Usa comillas, paréntesis o ningún signo en nombres aprobados o detectados por IA. Los modelos compatibles usan paréntesis por defecto y la traducción automática directa deja los nombres sin formato.
- **[Tono y tratamiento](#tone-formality-and-arabic-agreement)** · Elige Natural, Formal, Anime o Literal. Si está disponible, pide trato formal o familiar o deja que el modelo decida en cada escena.
- **[Perfiles de idioma](#tone-formality-and-arabic-agreement)** · Usa indicaciones automáticas para árabe, alemán, francés, español, ruso o hebreo o elige el perfil universal.
- **[Concordancia de género en árabe](#tone-formality-and-arabic-agreement)** · Del inglés al árabe con modelos compatibles, usa el contexto, pide revisar líneas dudosas o prioriza el masculino si faltan indicios.
- **[Escritura de derecha a izquierda](#names-text-direction-and-credits)** · SubNyx elimina direcciones forzadas, conserva controles de unión y añade marcas de dirección al texto de derecha a izquierda. Los reproductores ASS compatibles pueden elegir la dirección por línea.
- **[Puntuación en árabe, persa y urdu](#names-text-direction-and-credits)** · SubNyx ajusta la puntuación conservando los separadores numéricos y las líneas íntegramente en inglés.
- **[Crédito de SubNyx](#names-text-direction-and-credits)** · Añade tu nombre bajo el crédito fijo de SubNyx para una traducción.

**Servicios y modelos de traducción**

- **[IA y servidores personalizados](#choose-a-translation-service)** · Usa OpenAI, Gemini, OpenRouter o un servidor compatible. Cuando sea posible, consulta los modelos disponibles para traducir y revisar.
- **[Traducción directa](#choose-a-translation-service)** · Conecta DeepL, Google Cloud Translation, Azure o LibreTranslate. Los idiomas y ajustes de contexto varían según el servicio.
- **[Traducción en línea sin clave](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Usa el acceso no oficial a Google Translate con MyMemory como alternativa si está disponible o elige un servicio concreto.
- **[Traducción sin conexión](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Usa un par de idiomas instalado de Argos, Ollama o un servidor local. Comprueba que los revisores opcionales y traductores de respaldo también sean locales.
- **[Traducir con un agente](#use-subnyx-with-an-ai-agent)** · Una sesión autenticada de Codex, Hermes o Claude Code traduce lotes con su propia cuota. SubNyx verifica y reconstruye el archivo.
- **[Probar el proveedor](#check-a-provider-before-translating)** · Distingue ajustes guardados, conexión actual y prueba de traducción anterior antes de traducir un episodio. La prueba opcional de tres subtítulos puede consumir cuota.
- **[Credenciales](#check-a-provider-before-translating)** · Conserva la clave durante una sesión de SubNyx o guárdala en el almacén de credenciales del sistema si está disponible.
- **[Servidores de OpenRouter](#check-a-provider-before-translating)** · Ordena los servidores, permite o bloquea cambios entre ellos y prioriza precio, tiempo de respuesta o velocidad de generación.
- **[Esfuerzo de razonamiento](#check-a-provider-before-translating)** · Elige un nivel en modelos compatibles de OpenRouter y ten en cuenta el tiempo y los tokens adicionales.

**Coste, privacidad y velocidad**

- **[Quién recibe qué](#estimate-costs-and-see-what-leaves-your-computer)** · Comprueba qué servicios pueden recibir diálogo, notas, datos del reparto, metadatos y borradores por idioma de destino.
- **[Estimar antes de enviar](#estimate-costs-and-see-what-leaves-your-computer)** · Consulta en local lotes, solicitudes y tokens, incluso para pistas de texto integradas. Añade precios de entrada y salida si se desconocen los costos.
- **[Uso estimado y real](#estimate-costs-and-see-what-leaves-your-computer)** · Compara la estimación de la tarea con el consumo registrado, incluidos reintentos, reparaciones y revisiones adicionales cuando haya datos.
- **[Lotes por escena](#batch-size-scene-boundaries-and-speed)** · Divide en las pausas, incluye más líneas por solicitud o usa lotes fijos conservando los tiempos originales.
- **[Simultaneidad y ritmo](#batch-size-scene-boundaries-and-speed)** · Fija los lotes simultáneos por archivo y la espera entre solicitudes. El contexto y el proveedor pueden reducir el límite.
- **[Límite de tokens por solicitud](#limit-the-complete-request)** · Reserva espacio para instrucciones, contexto, diálogo, respuesta y un margen de seguridad en cada llamada al modelo.

</details>

<details>
<summary><strong>Revisión en vivo, edición y controles de calidad · 42</strong></summary>

**Revisión en vivo**

- **[Comparar pistas por tiempo](#video-playback-and-track-matching)** · Haz clic en cualquier lado de un par sincronizado para pausar la escena. El original es de solo lectura y un guion indica una asociación dudosa.
- **[Buscar pistas](#video-playback-and-track-matching)** · Consulta pistas integradas y archivos coincidentes junto al video, prioriza idiomas o añade otro archivo.
- **[Estilos y superposiciones](#video-playback-and-track-matching)** · Previsualiza efectos ASS y SSA con libass. Las líneas simultáneas SRT o WebVTT se apilan como texto plano y se resalta el subtítulo más reciente.
- **[Avisos durante la reproducción](#follow-playback-or-jump-to-a-line)** · Recorre avisos de estilo o legibilidad. Buscar, desplazarte o editar pausa el desplazamiento automático para mantener la línea a la vista.
- **[Recuperar borradores](#recover-a-review-draft)** · Vuelve a abrir el mismo video y pista, elige un borrador coincidente y compara los cambios señalados con el original antes de confirmarlos.
- **[Historial por pista](#apply-an-edit-and-save-a-copy)** · Restaura una línea original o deshaz y vuelve a aplicar cambios por pista. Fuera de los campos de texto usa Ctrl+Z y Ctrl+Y.
- **[Guardar copias revisadas](#apply-an-edit-and-save-a-copy)** · Guarda una pista con Ctrl+S o todas las editadas a la vez. SubNyx conserva intactos los subtítulos originales y el video.
- **[Reproducción en el navegador](#video-playback-and-track-matching)** · Si el navegador no reproduce el video directamente, SubNyx puede preparar una copia local temporal. Puedes cancelar la preparación.

**Edición de texto y ortografía**

- **[Revisar sin video](#review-two-files-without-video)** · Edita junto al original, amplía un subtítulo para ver diálogo cercano, hablantes y términos aprobados y guarda una copia aparte.
- **[Correcciones en bloque reutilizables](#fix-repeated-wording-and-check-spelling)** · Previsualiza sustituciones en orden sobre la selección, los resultados filtrados o todo el archivo. Deshazlas juntas o guarda hasta 50 reglas en JSON.
- **[Filtrar y descartar avisos](#review-two-files-without-video)** · Busca en ambos textos y filtra por gravedad o legibilidad. Los avisos descartados siguen ocultos en tareas posteriores si el texto no cambia.
- **[Velocidad de lectura y longitud](#check-the-translation-before-delivery)** · Ambos editores comparan los caracteres por segundo, la línea más larga y el número de líneas con tus límites.
- **[Ortografía local](#fix-repeated-wording-and-check-spelling)** · Revisa hasta 100 subtítulos con el diccionario incluido de inglés estadounidense o uno propio de Hunspell. SubNyx omite términos aprobados y nombres excluidos.
- **[Formas de una palabra](#fix-repeated-wording-and-check-spelling)** · Para 12 idiomas de origen, SubNyx sugiere posibles formas de términos aprobados del glosario para que las verifiques.
- **[Aprobar términos al editar](#glossary-series-memory-and-translation-memory)** · Compara nombres y términos propuestos con la traducción y aprueba o rechaza cada sugerencia en el editor.
- **[Editar etiquetas](#review-two-files-without-video)** · Usa Solo texto para ajustar posiciones ASS o guías de pronunciación ruby. Revisión en vivo protege el formato oculto al editar.
- **[Página de revisión independiente](#review-two-files-without-video)** · Abre el editor local desde la línea de comandos con un original, su traducción y un CSV de revisión opcional.

**Calidad y legibilidad**

- **[Rigor de los controles](#check-the-translation-before-delivery)** · Elige Flexible, Normal o Profesional para los controles locales independientemente del perfil de calidad de traducción.
- **[Cifras y turnos](#check-the-translation-before-delivery)** · Los controles locales señalan cifras cambiadas, signos de apertura o cierre sin pareja y posibles fusiones de dos intervenciones.
- **[Fragmentos sin traducir](#check-the-translation-before-delivery)** · Detecta palabras que podrían seguir en el idioma de origen y sistemas de escritura inesperados.
- **[Respuestas inesperadas](#check-the-translation-before-delivery)** · SubNyx busca comentarios del asistente, errores, JSON suelto y traducciones sospechosamente idénticas de líneas distintas.
- **[Límites y equilibrio](#check-the-translation-before-delivery)** · Fija límites de velocidad, duración y líneas. Detecta líneas desiguales o traducciones demasiado largas respecto al original.
- **[Equilibrar líneas](#check-the-translation-before-delivery)** · Cuando es seguro, SubNyx puede redistribuir palabras entre dos líneas conservando tiempos y estilo.
- **[Saltos mal colocados](#check-the-translation-before-delivery)** · SubNyx señala líneas vacías o con solo puntuación y puede reparar saltos en diálogos SRT sencillos de dos líneas.
- **[Controles Netflix para árabe](#check-arabic-dialogue-in-context)** · Señala diálogos que superan límites de lectura o incumplen reglas de puntuación y formato de interlocutores. SubNyx omite carteles, canciones y títulos reconocidos.
- **[Acortar diálogos en árabe](#check-arabic-dialogue-in-context)** · Con esos controles activos, pide una versión más breve por subtítulo largo. SubNyx comprueba nombres, cifras, negación y tratamiento antes de aceptarla.
- **[Nombres y tratamiento en árabe](#check-arabic-dialogue-in-context)** · Del inglés al árabe, los controles locales señalan posibles nombres omitidos e incoherencias de títulos, género o dual sin reescribir el borrador.
- **[Control final](#how-subnyx-protects-subtitle-formatting)** · SubNyx vuelve a verificar texto y estructura tras cambios como dar formato a nombres o añadir un crédito.

**Revisiones y segundas opiniones**

- **[Revisiones selectivas](#choose-a-reviewer-or-check-an-existing-draft)** · Refinada y Máxima calidad pueden revisar automáticamente líneas señaladas antes de guardar. SubNyx conserva el borrador si se pierden detalles protegidos.
- **[Revisor independiente](#choose-a-reviewer-or-check-an-existing-draft)** · Elige otro servicio o modelo para revisiones selectivas. SubNyx requiere tu consentimiento expreso para enviarle el original y el borrador.
- **[Límite de revisiones selectivas](#choose-a-reviewer-or-check-an-existing-draft)** · Limita el total de revisiones de subtítulos, incluidas las comprobaciones adicionales más estrictas. SubNyx recuerda el consumo al reanudar.
- **[Segunda opinión con Máxima calidad](#fast-balanced-refined-and-best-quality)** · Tras guardar, este perfil experimental envía a OpenRouter los subtítulos de mayor riesgo para revisión de pago. Si no se identifica el idioma de origen, envía todos los aptos.
- **[Revisión completa](#fast-balanced-refined-and-best-quality)** · Pide una opinión de pago a OpenRouter para cada subtítulo apto con cualquier perfil. Con Máxima calidad recibes una única revisión ampliada.
- **[Modelo de segunda opinión](#fast-balanced-refined-and-best-quality)** · Elige un revisor de OpenRouter para Máxima calidad o Revisión completa. Para Máxima calidad también puedes ajustar el razonamiento en el archivo de configuración.
- **[Revisar un borrador existente](#choose-a-reviewer-or-check-an-existing-draft)** · Envía a OpenRouter los subtítulos señalados, un intervalo o todos los aptos junto al diálogo original cercano para revisión de pago.
- **[Presupuesto de revisión](#choose-a-reviewer-or-check-an-existing-draft)** · Fija límites de solicitudes y tokens estimados por par de archivos. El consumo se acumula entre sesiones. Puedes parar tras la solicitud en curso.
- **[Reanudar una revisión bloqueada](#choose-a-reviewer-or-check-an-existing-draft)** · Vuelve a verificar en local una respuesta guardada o borra el rechazo tras resolver problemas de saldo, acceso o límites de frecuencia. Ninguna acción reenvía el texto.
- **[Revisar con tu agente](#decide-which-suggestions-to-keep)** · Copia hasta diez subtítulos originales con sus traducciones al agente y pega su respuesta JSON en SubNyx para validarla.
- **[Sugerencias durante la reproducción](#decide-which-suggestions-to-keep)** · Pausa para comparar una sugerencia con la escena, salta al siguiente subtítulo pendiente o previsualiza la copia aprobada.
- **[Correcciones vinculadas](#decide-which-suggestions-to-keep)** · Si se trasladan palabras entre subtítulos, acepta o rechaza los cambios relacionados juntos para evitar omisiones o repeticiones.
- **[Sugerencias dudosas](#decide-which-suggestions-to-keep)** · Examina los subtítulos en los que el revisor no encontró indicios claros de error. SubNyx conserva el borrador.
- **[Guardar decisiones](#decide-which-suggestions-to-keep)** · Lee cada explicación y acepta o rechaza el cambio. Reabre los mismos archivos para continuar y guarda los cambios aceptados en otro archivo de subtítulos.

</details>

<details>
<summary><strong>Recuperación, automatización y configuración · 32</strong></summary>

**Respuestas, reintentos y traductores de respaldo**

- **[Rechazar identificadores inesperados](#when-a-reply-skips-a-line)** · SubNyx puede detectar un ID desconocido en la respuesta antes de reconstruir el archivo y evitar asignar texto por posición.
- **[Recuperar un lote fallido](#when-a-reply-skips-a-line)** · SubNyx puede explicar el error al reintentar o dividir la solicitud. Las líneas pendientes pueden conservar el original con un aviso.
- **[Espera automática](#when-a-job-goes-wrong)** · Si un servicio compatible limita las solicitudes, SubNyx espera, reduce el paralelismo y lo aumenta gradualmente tras respuestas correctas.
- **[Traductores de reserva](#compare-translators-and-choose-backups)** · Ordena los servicios alternativos y comprueba quién recibió el diálogo si falló el primero.

**Tareas y recuperación**

- **[Vista previa del borrador](#job-history-reports-and-benchmarks)** · Al terminar cada lote, compara líneas originales recientes y traducciones provisionales antes de los controles finales.
- **[Parada segura o forzada](#job-history-reports-and-benchmarks)** · Pausa y reanuda la tarea, espera a que termine la solicitud en curso antes de parar o fuerza la parada si se bloquea.
- **[Reintentos](#when-a-reply-skips-a-line)** · Consulta por separado reintentos de red, lotes repetidos y divisiones de lotes en los detalles de la tarea cuando haya datos.
- **[Resultados anteriores](#job-history-reports-and-benchmarks)** · Busca tareas por archivo o estado, revisa la ruta de salida de cada episodio y archiva o restaura tareas terminadas.
- **[Tareas interrumpidas](#resume-a-season-or-retry-selected-files)** · Al reiniciar, SubNyx busca resultados guardados sin reenviar automáticamente solicitudes de traducción.
- **[Reanudar por idioma](#when-a-job-goes-wrong)** · Con puntos de control activos, retoma cada idioma de destino desde el avance compatible guardado para la misma entrada y configuración.
- **[Reintentar una tarea](#resume-a-season-or-retry-selected-files)** · Al elegir Reintentar tras una interrupción, SubNyx comprueba qué traducciones terminadas puede reutilizar con seguridad antes de enviar más trabajo.
- **[Reanudar una temporada](#resume-a-season-or-retry-selected-files)** · Usa el ID de ejecución anterior para episodios pendientes o reintenta solo los archivos seleccionados que fallaron o necesitaban OCR.
- **[Repetir una tarea terminada](#resume-a-season-or-retry-selected-files)** · Inicia una traducción aparte con los ajustes de salida originales de la tarea.
- **[Recuperar tras un fallo al guardar](#when-a-job-goes-wrong)** · Si falla el guardado de un archivo individual, verifica el episodio y la pista de la copia recuperada antes de guardarla sin volver a traducir.

**Informes, agentes y automatización**

- **[Informes por subtítulo y tarea](#job-history-reports-and-benchmarks)** · Exporta tiempos, original, traducción y gravedad de avisos por subtítulo en CSV o guarda un resumen JSON con rutas e idiomas.
- **[Informes de carpeta](#job-history-reports-and-benchmarks)** · Filtra el informe HTML por estado o abre el CSV de tareas adjunto para comparar archivos.
- **[Carpetas de informes y progreso](#job-history-reports-and-benchmarks)** · Elige ubicaciones distintas para informes y archivos de progreso y conserva las traducciones junto a los originales.
- **[Terminal y scripts](#use-subnyx-with-an-ai-agent)** · Usa opciones numeradas para un archivo o pista de video o automatiza traducciones repetibles en varias carpetas con la CLI.
- **[Automatización JSON y MCP](#use-subnyx-with-an-ai-agent)** · Un agente puede inspeccionar archivos, estimar costos, iniciar tareas, seguir el progreso y obtener informes mediante comandos estructurados o 23 herramientas MCP.
- **[Seguimiento automatizado](#reconnect-to-an-automated-job)** · Reutiliza la clave de envío para una solicitud inicial idéntica y vuelve a conectar con el ID de tarea si se corta la conexión.
- **[Vista previa de cambios del agente](#reconnect-to-an-automated-job)** · Revisa las coincidencias y usa el ID de vista previa recibido para aplicar el cambio a otro archivo.
- **[Evaluar correcciones](#job-history-reports-and-benchmarks)** · Compara resultados con tus registros de correcciones mediante la CLI de evaluación y reutiliza valoraciones en caché.

**Interfaz, instalación y asistencia**

- **[Interfaz en diez idiomas](#more-help)** · Cambia de idioma sin alterar la configuración de traducción. El árabe y el persa se muestran de derecha a izquierda.
- **[Navegación con teclado](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Salta al contenido principal, recorre los controles con el teclado y consulta un resumen de errores en texto.
- **[Buscar en la ayuda](#more-help)** · Localiza una función en Ayuda y ve a su control cuando esté disponible.
- **[Instalación y reparación en Windows](#install)** · Instala Python, herramientas multimedia y OCR en inglés juntos. Repite la instalación para reparar o desinstalar SubNyx conservando por defecto preferencias e historial.
- **[Dependencias](#settings-tools-and-support)** · Detecta herramientas ausentes como FFmpeg o MKVToolNix, instálalas donde sea posible o consulta los comandos de tu sistema.
- **[Preparar OCR sin conexión](#settings-tools-and-support)** · Descarga archivos de idioma verificados antes de desconectarte. Gestiona la instalación del OCR de Windows por separado.
- **[Transferir preferencias](#settings-tools-and-support)** · Ajusta una sola tarea o traslada preferencias a otro equipo en JSON sin transferir ni sustituir claves guardadas.
- **[Recuperar ajustes](#settings-tools-and-support)** · SubNyx puede actualizar ajustes antiguos y restaurar una copia válida si el archivo actual queda ilegible.
- **[Espacio e historial](#settings-tools-and-support)** · Consulta el uso del disco, borra cachés aptas, registros antiguos y archivos temporales y reduce el historial sin eliminar subtítulos terminados.
- **[Diagnóstico sin enviar diálogos](#trace-a-failed-job)** · Localiza registros locales con el ID de asistencia. Previsualiza un ZIP de soporte que excluye texto de subtítulos y claves.

</details>

[Ver Revisión en vivo en acción](#live-review) · [Referencia de funciones y comandos](FEATURES.md) · [Guía para agentes de IA](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Revisión en vivo

**Mira la escena y corrige una línea al instante.** Activa **Desplazamiento automático** para seguir la línea actual durante la reproducción. Haz clic en una línea para ir a ese momento y pausar. Compara el original con la traducción y pulsa **Aplicar cambio** para ver el resultado al instante. **Guardar subtítulo** crea una copia aparte.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Descargar el video de Revisión en vivo (MP4, 14,8 segundos)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Reproducción, edición y recuperación](#video-playback-and-track-matching)

**Prueba la escena de Beacon.** Abre [Beacon.mp4](../examples/beacon/Beacon.mp4), elige [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) para editar y [Beacon.en.srt](../examples/beacon/Beacon.en.srt) para comparar. Edita el subtítulo 2 y guarda una copia. Para comparar la posición del cartel, reproduce la escena con [Beacon.en.ass](../examples/beacon/Beacon.en.ass) y después con [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Revisión en vivo.** Este breve fragmento muestra la pista en inglés junto a una traducción al español que puedes editar.

![Ran en el reproductor, la frase en inglés, la traducción al español y la fila seleccionada](../assets/nyx/live-review-es.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## Cómo se traduce un subtítulo

En el episodio 1223 de *Detective Conan*, Ran se da cuenta de que se ha dejado el teléfono en la habitación. Sigue el subtítulo **312** desde la pista en inglés hasta el archivo guardado en español. **“¡Ay, no! ¡Me dejé el teléfono en la habitación!”**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-es-mobile.png"><img src="../assets/nyx/cue-timeline-es.png" width="1400" alt="Subtítulo 312. Ran dice «Oh, no! I left my phone in the room!». La traducción «¡Ay, no! ¡Me dejé el teléfono en la habitación!» conserva los 3,75 segundos originales y el estilo DCMain."></picture></p>

El agente recibe la frase de Ran, su etiqueta de hablante y el ID `312`. SubNyx usa ese ID para colocar la traducción al español en el mismo evento con sus tiempos y estilo `DCMain` originales. Con **Inteligente**, la solicitud puede incluir líneas cercanas. Algunos subtítulos necesitan marcadores de formato protegidos.

<details>
<summary>Ver cómo aparece esta frase en la solicitud</summary>

SubNyx 0.22.0 preparó esta parte del diálogo de forma local. La solicitud completa también incluye instrucciones. En este ejemplo, el agente Codex proporcionó la traducción a través de SubNyx. [Contenido de la solicitud](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Seguir el proceso completo e inspeccionar el evento ASS</strong></summary>

![SubNyx lee los subtítulos, separa el diálogo, traduce por lotes, comprueba respuestas, reconstruye el archivo y lo abre para revisión](../assets/nyx/workflow-es.png)

![La frase de Ran «Oh, no! I left my phone in the room!» se traduce como «¡Ay, no! ¡Me dejé el teléfono en la habitación!» con los mismos tiempos y estilo ASS.](../assets/nyx/parse-es.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### ¿Cómo traducir subtítulos ASS de anime sin mover los carteles?

Abre el archivo ASS o selecciona la pista ASS del video. SubNyx traduce el texto y guarda un ASS con los tiempos, estilos y posiciones originales. En **00:42.60** del episodio 1223 de *Detective Conan*, tres rótulos permanecen sobre la carta mientras el diálogo de Ran aparece abajo.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-es-mobile.png"><img src="../assets/nyx/sign-comparison-es.png" width="1400" alt="Pistas en inglés y español en el mismo fotograma. ATTORNEY y ABOGADO aparecen junto al texto japonés. El nombre traducido conserva la inclinación bajo la firma."></picture></p>

Compara **ATTORNEY** y **ABOGADO**. Las dos palabras terminan en el mismo punto junto al texto japonés. El nombre bajo la firma mantiene el color azul y la inclinación. SubNyx conserva la posición y el estilo de cada rótulo por separado del diálogo.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Cómo protege SubNyx el formato de los subtítulos

SubNyx conserva la estructura del archivo en tu equipo. Una pista WebVTT, por ejemplo, puede contener identificadores de subtítulos, etiquetas de voz, estilos y notas. El traductor trabaja con el diálogo. Si una etiqueta o un salto de línea debe acompañar a una frase, SubNyx puede sustituirlo por un marcador y comprobar dónde aparece en la respuesta. Un marcador ausente indica un problema de formato aunque el texto se lea bien.

Un dibujo ASS puede contener coordenadas en lugar de palabras. SubNyx conserva el dibujo y avisa de eventos mixtos que podrían contener diálogo sin traducir. Comprueba el resultado en un reproductor con las fuentes previstas.

<a name="italics-and-other-inline-styles"></a>

### Cursiva y otros estilos en línea

En **Configuración avanzada → Estilo y redacción**, **Eliminar** es la opción predeterminada para todos los idiomas en instalaciones nuevas. Quita negrita, cursiva, subrayado y tachado dentro del diálogo cuando es seguro. **Conservar** mantiene el tratamiento del formato. **Automático** tiene en cuenta la escritura de destino y los saltos arriesgados dentro de palabras. Son ajustes independientes de la calidad y el contexto inteligente. El estilo base puede seguir en cursiva y los efectos complejos permanecen protegidos.

<a name="names-text-direction-and-credits"></a>

### Nombres, dirección del texto y créditos

En **Estilo y redacción**, elige cómo mostrar los nombres de personajes. Pide a un modelo compatible que use paréntesis o comillas, aplica formato en local solo a nombres aprobados o desactiva los delimitadores. Para subtítulos de derecha a izquierda, comprueba la dirección automática ASS y la puntuación en un reproductor. Las traducciones nuevas empiezan con `Translated by SubNyx` durante tres segundos. Añade un colaborador a esta tarea para mostrar su nombre debajo en el mismo subtítulo. Por ejemplo, `--translator-note-text "Alex"` añade `Contributor — Alex`. Solo una traducción directa por CLI con `--translator-note off` oculta el crédito visible en esa ejecución.

ASS, SSA y WebVTT también llevan un identificador de SubNyx en un comentario. SRT usa subtítulos temporizados normales. Un editor o una conversión de formato puede eliminar la atribución. Las etiquetas personalizadas antiguas y los ajustes guardados que ocultaban el crédito ya no afectan a las nuevas exportaciones.

En ASS/SSA, solo el nuevo crédito inicial usa el 70% del tamaño de letra del estilo `Default`. Los estilos compartidos se conservan. En WebVTT, el crédito aparece al 70% del tamaño habitual en reproductores compatibles con estilos por subtítulo. El estilo del crédito SRT no cambia.

<a name="how-smart-context-works"></a>

## Cómo funciona el contexto inteligente

Abre **Configuración avanzada → Contexto y memoria → Contexto que ve el traductor**. En el episodio 15 de *Let This Grieving Soul Retire!*, Krai dice «No sabía que los conejos de arena podían crecer tanto». Se intercalan dos eventos `Top` antes de que Sitri responda «Bueno, son monstruos». Para saber a qué se refiere el «they» del original, ayuda ver la frase de tres subtítulos antes, incluso si la respuesta abre otro lote.

| Ajuste | Qué puede acompañar al lote | Máximo de lotes simultáneos por archivo |
| --- | --- | ---: |
| **Ninguno** | Sin diálogo cercano ni historial automáticos. Se pueden incluir notas explícitas, términos del glosario y pistas sobre quién habla. | 4 |
| **Líneas cercanas** | Diálogo original hasta tres subtítulos antes y después con etiquetas de hablante disponibles. Útil para intercambios breves. | 2 |
| **Inteligente** | Líneas cercanas y pares recientes de originales y traducciones aceptadas en la primera pasada de este archivo. | 1 |
| **Completo** | Inteligente con más diálogo original si cabe. Pruébalo si una respuesta alude a varias líneas atrás. | 1 |

Los ajustes del proveedor y de la tarea pueden reducir estos límites. Gratis envía solo diálogo. DeepL ofrece una opción independiente de líneas cercanas para el diálogo original adyacente. Ninguno de los dos usa el historial inteligente ni instrucciones de reparto.

**Cómo prepara la solicitud el modo Inteligente.** El primer lote carece de traducciones anteriores. Al aceptar los lotes en orden, SubNyx conserva pares recientes y prioriza la última aparición de una frase repetida. Son borradores que pueden requerir corrección humana.

1. SubNyx incluye primero los términos aprobados coincidentes y luego tiene en cuenta estilo, título y notas. Pon los datos esenciales al principio de **Notas para el traductor** o de un archivo de texto. Las notas largas pueden recortarse. Si los términos solos superan el límite, aumenta **Límite de tamaño del contexto** o reduce el lote.
2. SubNyx reserva espacio para el par más reciente que quepa y añade los subtítulos originales próximos, empezando por el más cercano. Con **200 tokens o menos**, un subtítulo cercano tiene prioridad si cabe.
3. Si activaste los resúmenes, hasta tres recientes tienen prioridad sobre pares antiguos. Completo intenta incluir una ronda más de diálogo original antes de los pares antiguos y amplía el contexto con el espacio sobrante.

El contexto parte de **800 tokens estimados por solicitud** y admite de 100 a 20.000. Un límite alto puede repetir mucho texto en cada solicitud. Revisa **Qué se envía → Detalles de la transferencia** antes de empezar, especialmente si activaste título, género y argumento de un archivo `.nfo` junto al video.

El informe de uso del contexto muestra cuánto diálogo entró y qué pares recientes quedaron fuera. Consúltalo antes de aumentar el límite.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Explica al traductor la historia detrás del diálogo

En la primera escena, alguien llama «Capitán» a otro personaje. Puede que no haya diálogo previo que aclare quién es. En **Traducir → Configuración avanzada → Contexto y memoria**, escribe **One Piece** en **Nombre de la serie o película**. En **Notas para el traductor** podrías escribir lo siguiente.

> Luffy lidera a los Piratas de Sombrero de Paja. Cuando la tripulación lo llama «Capitán», se refiere a su rango a bordo. Mantén los nombres de los tripulantes siempre iguales.

Tú aportas estos datos. Introducir solo el título no descarga una sinopsis. Escribe las notas, carga un archivo de texto o Markdown o guarda el contexto recurrente en **Contexto del proyecto**. Pon primero lo esencial. Un modelo compatible puede usarlo desde el primer lote incluso con el historial automático de diálogos desactivado.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Leer la sinopsis de un archivo multimedia local

Si Kodi o Jellyfin ya guardaron un archivo `.nfo` junto al video, activa **Leer título, género y argumento** para usarlo. La opción viene desactivada. SubNyx lee el archivo en local y puede enviar los datos elegidos al servicio de traducción como contexto. Comprueba **Qué se envía → Detalles de la transferencia** antes de empezar.

<a name="carry-the-story-across-batches"></a>

### Mantener el hilo de la historia entre lotes

Con **Inteligente** o **Completo**, activa **Resumen progresivo de la historia** para que un modelo compatible devuelva un breve resumen junto al lote traducido. Según avanza el episodio, SubNyx puede incluir hasta tres resúmenes recientes si caben. Se generan durante la traducción y consumen más tokens. Un resumen erróneo puede influir en líneas posteriores. Guarda los hechos confirmados en tus notas.

<a name="keep-a-series-consistent"></a>

## Mantener la coherencia de una serie

En **Proyectos**, crea un proyecto o abre una carpeta `.nyx-project`. Define idiomas, valores predeterminados y contexto compartido y elige **Usar en el espacio de trabajo**. Puedes ajustar la tarea actual sin cambiar los valores del proyecto.

<a name="manage-and-recover-a-project"></a>

### Gestionar y recuperar un proyecto

Duplica el proyecto antes de probar otros ajustes. Archiva los terminados para retirarlos del trabajo activo. Si uno deja de abrirse, usa **Project Doctor** para revisar archivos y bases de datos. Una copia de seguridad válida puede restaurar ajustes, reparto o glosarios dañados. Guarda una copia aparte antes de mover el proyecto.

<a name="cast-lists-and-speaker-labels"></a>

### Listas de reparto y etiquetas de hablante

En **Nombres y reparto → Lista de reparto del proyecto**, introduce nombres y alias o carga un JSON de reparto. Usa `unknown` en caso de duda. **Previsualizar cambios** muestra altas y bajas. **Aplicar a este proyecto** sustituye la lista guardada. Para un solo archivo, usa **Contexto y memoria → Lista de reparto** o carga allí un JSON o CSV.

![Contexto inteligente, título de la serie y tres personajes introducidos a mano para el episodio 15](../assets/nyx/context-es.png)

*Introdujimos a Krai, Tino y Liz a mano para este archivo. Deja sin especificar los datos dudosos.*

SubNyx lee nombres de hablantes en ASS y WebVTT. Para SRT, introduce solo nombres confirmados en **Hablantes conocidos de este SRT**. SubNyx puede separar del diálogo una etiqueta inicial confirmada. En la escena del teléfono, `RAN` indica quién habló. Identificar al destinatario requiere otras pistas. Deja vacío el campo SRT para conservar las etiquetas dentro del diálogo.

En [idiomas de destino compatibles](PROJECT_CAST.md), una coincidencia en el reparto puede indicar el género de quien habla o de una persona mencionada. Las entradas desconocidas no dan esa pista. La lista opcional de la escena incluye las coincidencias de quienes hablan o se mencionan en el lote o hasta dos subtítulos antes o después.

<a name="build-a-cast-list-from-subtitles"></a>

### Crear el reparto a partir de subtítulos

Empieza con un borrador local de nombres recurrentes con inicial mayúscula. Revisa cada candidato y agrupa los alias de una misma persona. El género empieza sin especificar. Si pides sugerencias de IA, fija antes un límite de gasto y revisa qué fragmentos de subtítulos pueden salir del equipo. Verifica las propuestas y previsualiza los cambios antes de sustituir la lista del proyecto.

<a name="who-speaks-and-who-is-listening"></a>

### Quién habla y a quién se dirige

Dos líneas con guion inicial en un subtítulo pueden representar a dos hablantes. SubNyx puede indicar a un modelo compatible cuántas intervenciones detectó. En algunos diálogos del inglés al árabe, un tratamiento seguido de un cambio de hablante también da pistas sobre el destinatario. Una coincidencia en el reparto por sí sola no lo identifica.

<a name="glossary-series-memory-and-translation-memory"></a>

### Glosario, memoria de serie y memoria de traducción

Al importar una memoria de traducción, comprueba el proyecto y los pares de idiomas en la vista previa. Un archivo de dos columnas usa el idioma de origen y el único destino del proyecto. Para varios destinos, incluye una columna `target_language` con un valor por fila.

- **Términos → Glosario → Añadir entrada**. Introduce original, traducción preferida y par de idiomas. Marca **Aprobado** y guarda. Las coincidencias orientan al modelo y los controles. Puedes [limitar una entrada a un intervalo de subtítulos](SOURCE_EVIDENCE.md) si solo se aplica a una escena.
- **Sugerencias de glosario al terminar la tarea**. **En este equipo** busca términos recurrentes en local. **Con IA** añade una solicitud de análisis por destino. Los modelos compatibles también pueden proponer términos en cada lote a cambio de tokens de salida adicionales. Revisa las propuestas antes de aprobarlas.
- **Comprobar la grafía en contexto**. Abre original y traducción en **Revisión en vivo → Solo texto**. Si hay varios glosarios, elige el correspondiente. Revisa ejemplos y códigos de idioma, edita y aprueba la grafía o rechaza la propuesta. Selecciona ese glosario en una tarea posterior. Aprobar no cambia los subtítulos actuales.
- **Memoria de traducción**. Aprueba una traducción completa para reutilizarla cuando coincidan original normalizado, par de idiomas y contexto cercano. Una entrada sin contexto queda como sugerencia. Para tareas distintas de una temporada, activa **Memoria de serie** y usa el mismo título para compartir en local reparto, términos aprobados y memoria. Las traducciones del glosario son específicas de cada par de idiomas.

<a name="choose-where-a-term-applies"></a>

### Decidir dónde se aplica un término

Una palabra puede ser un nombre propio en una escena y un sustantivo común en la siguiente. Limita esa traducción al intervalo correspondiente en el JSON del glosario. Para variantes regionales, comprueba también el par de idiomas. Revisa los alias antes de aprobar entradas con la misma grafía.

En la terminología del proyecto, previsualiza importaciones CSV, JSON o TMX y decide qué conflictos omitir o sustituir. Solo se pueden combinar entradas compatibles del glosario sin alias. Prevalece la primera traducción seleccionada, así que comprueba el orden.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Reutilizar una frase o comparar expresiones similares

Una respuesta breve puede significar cosas distintas en dos escenas. La reutilización automática requiere una entrada aprobada y coincidencia de original normalizado, par de idiomas y contexto cercano. En una misma escena, SubNyx también puede evitar traducir dos veces un intercambio idéntico si coinciden las pistas relevantes.

Ante una coincidencia parcial, revisa cifras, mayúsculas y negación antes de copiar. Un índice agiliza las búsquedas en memorias SQLite locales grandes. Si cambias el original o los idiomas de una entrada guardada, solo servirá como sugerencia.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### ¿Cómo mantener los nombres de los personajes en toda una temporada?

Usa el mismo título de serie en todos los episodios y activa **Memoria de serie**. Añade los personajes a la lista de reparto. En 0.22.0, las propuestas del glosario esperan tu revisión al terminar cada tarea. Aprueba las grafías que prefieras y elige ese glosario para el episodio siguiente.

Previsualiza cambios del reparto e importa o exporta términos aprobados por par de idiomas. Para términos antiguos sin etiquetas de idioma, elige el par antes de copiarlos. Se mantienen las aprobaciones existentes. La memoria elegida para una tarea prevalece sobre la de serie y las entradas coincidentes de su glosario tienen prioridad sobre los términos compartidos.

<a name="check-a-season-for-inconsistencies"></a>

### Detectar incoherencias en una temporada

Usa el análisis local de términos de la temporada para recopilar nombres recurrentes y aprobar sus grafías. Tras traducir, ejecuta la auditoría de coherencia del proyecto para localizar términos omitidos o líneas sin traducir. Lee el diálogo cercano antes de aplicar correcciones a copias separadas.

Filtra por archivo o texto. Si dos grafías son intencionadas, registra una variante aceptada o descarta el aviso. Si hay un error, comprueba el subtítulo señalado. SubNyx verifica los archivos auditados antes de guardar una copia corregida.

<a name="fast-balanced-refined-and-best-quality"></a>

## Rápida, Equilibrada, Refinada y Máxima calidad

Para un episodio empieza con **Traducir → Calidad → Equilibrada**. Si necesitas un borrador para detectar diálogos omitidos tras el OCR, prueba **Rápida**. Los perfiles cambian cómo agrupa SubNyx el diálogo, qué ve un traductor de IA compatible y cómo se comprueba el borrador.

| Perfil | Tokens por lote¹ | Contexto | Controles locales | Cuándo usarlo |
| --- | ---: | --- | --- | --- |
| **Rápida** | 1.500 | Ninguno | Flexible | Primera lectura de un archivo largo. Los lotes grandes pueden reducir solicitudes e instrucciones repetidas. |
| **Equilibrada** | 900 | Inteligente | Normal | Diálogo cotidiano. Una respuesta al principio del lote puede tener en cuenta la pregunta anterior. |
| **Refinada** | 600 | Inteligente | Profesional | Revisión más detenida antes de editar. SubNyx puede pedir cambios en subtítulos señalados y conservar automáticamente los que pasen los controles. Los lotes pequeños y reintentos pueden costar más. |
| **Máxima calidad (experimental)** | 600 | Inteligente | Profesional | Para valorar una segunda opinión. Tras Refinada, SubNyx guarda los subtítulos y envía originales y borradores seleccionados de mayor riesgo a un revisor de OpenRouter. |

¹ Presupuesto aproximado para diálogo. Las instrucciones, el contexto y las respuestas también cuentan. La tabla muestra valores predeterminados para modelos que admiten instrucciones. Comprueba los valores reales si usas un proyecto o ajustes guardados.

**¿Cuánto debe leer el revisor?** Máxima calidad incluye todos los subtítulos aptos si SubNyx no identifica el idioma de origen. **Controles de calidad → Revisión completa** también los selecciona todos. Con Máxima calidad obtienes una única revisión ampliada del conjunto. Con los demás perfiles, una revisión estándar. Ambas opciones requieren clave de OpenRouter y pueden generar gastos incluso con un traductor local. Elige un modelo revisor o deja el campo vacío para usar el configurado. Abre **Revisión** para aceptar o rechazar propuestas y guardar una copia aparte. Incluso otra revisión puede pasar por alto un cambio de hablante o un chiste.

![Del inglés al español · OpenRouter · Equilibrada](../assets/nyx/quality-es.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Tamaño de lote, límites de escena y velocidad

En **Configuración avanzada**, cambia por separado el tamaño de lote, el contexto y el rigor de los controles. Al cambiar de perfil se conservan los ajustes editados.

- **Traductor, velocidad y costo** → **Lotes**. **Por escena** divide según las pausas que elijas. En entrevistas con pausas largas entre respuestas cortas, prueba **Compacto** para agrupar más diálogo respetando los silencios prolongados. **Tamaño fijo** ignora las pausas. Los tres conservan los tiempos originales. Compara el plan de lotes y el costo estimado antes de empezar. Reintentos, reparaciones e idiomas adicionales pueden aumentar el total.
- **Controles de calidad**. Elige **Límites personalizados** en **Reglas de velocidad de lectura** para señalar líneas que superen tus límites de caracteres o velocidad. Los controles locales no consumen tokens del proveedor. Para revisiones selectivas también puedes limitar las pasadas por subtítulo o autorizar a otro revisor. El límite solo afecta a las revisiones selectivas.

Ajusta los lotes simultáneos y la espera entre solicitudes por separado del número de archivos en curso. Inteligente y Completo procesan los lotes en orden dentro de cada archivo para aprovechar traducciones anteriores.

<a name="limit-the-complete-request"></a>

### Limitar la solicitud completa

Configura `--request-token-limit` para incluir instrucciones, contexto, diálogo, espacio de respuesta y margen de seguridad. Compara el plan de lotes resultante antes de traducir. El límite de tokens por solicitud no limita la factura del episodio.

<a name="tone-formality-and-arabic-agreement"></a>

### Tono, formalidad y concordancia en árabe

**Estilo y redacción**. Elige Natural, Formal, Anime o Literal para orientar la redacción. Del inglés al árabe con traductores de IA compatibles, **Estándar** usa el contexto, **Comprobación inteligente** puede pedir al modelo que revise concordancias dudosas y **Estricto** añade instrucciones por subtítulo y usa el masculino por defecto si no se determina el género de una persona. Estricto puede añadir muchos tokens de entrada.

<a name="check-the-translation-before-delivery"></a>

## Comprobar la traducción antes de entregarla

Empieza por el texto ausente y las etiquetas dañadas. Después filtra por velocidad de lectura y líneas largas. Por último, lee subtítulos consecutivos. Una frase puede superar todos los controles de estructura y aun así dirigirse a la persona equivocada.

- **Legibilidad** mide caracteres por segundo (CPS), caracteres por línea (CPL) y número de líneas. Adapta los límites al público. Una línea larga puede necesitar un salto mejor situado o menos palabras.
- **Coherencia** ayuda a detectar nombres escritos de varias formas entre episodios. Comprueba quién habla, el glosario aprobado y el contexto antes de sustituir texto en varias líneas.
- **Segundas opiniones** pueden señalar un borrador deficiente o proponer una corrección que cambie el sentido. Compara ambos con el original, acepta o rechaza sugerencias y guarda tus decisiones.
- **Entrega** puede incluir subtítulos traducidos, una copia bilingüe e informes de revisión. Usa el CSV por subtítulo para localizar avisos, HTML para leer y JSON para automatizar. Trata como privados los informes que contengan subtítulos.

Fija límites separados de longitud, velocidad de lectura y duración. Revisa los avisos sobre cifras cambiadas, fragmentos sin traducir e intervenciones perdidas. Cuando sea posible, el reajuste puede mover el salto entre palabras sin cambiar los tiempos.

<a name="check-arabic-dialogue-in-context"></a>

### Revisar diálogos en árabe según el contexto

Al traducir del inglés al árabe, comprueba quién habla y el intercambio previo antes de juzgar un título, género o dual. Un aviso de nombre ausente te invita a leer la frase. El borrador queda intacto.

Los controles opcionales **Netflix Arabic** se basan en la guía pública Arabic Timed Text Style Guide. Generan avisos sobre líneas largas, puntuación y formato de hablantes en el diálogo. Si activas la opción de acortar, puede solicitar una versión más concisa de una línea larga. Verifica el sentido aunque supere los controles de nombres, cifras, negación y tratamiento.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Elegir revisor o comprobar un borrador existente

Para revisiones selectivas, elige revisor y limita cuántos subtítulos puede comprobar. Otro revisor puede recibir original y borrador. Para una traducción existente, compara ambos archivos en revisión y selecciona líneas señaladas, un intervalo o todo el archivo. Comprueba el destino, el límite de solicitudes y los tokens estimados antes de autorizar la revisión en línea. Acepta o rechaza cada sugerencia.

En borradores existentes, el consumo de revisión puede acumularse entre sesiones. Comprueba las solicitudes restantes y el presupuesto estimado de tokens. Consulta el consumo anterior o vuelve a verificar una respuesta guardada sin otra solicitud de pago.

<a name="decide-which-suggestions-to-keep"></a>

### Decidir qué sugerencias conservar

Si el revisor mueve palabras entre subtítulos contiguos, aceptar media corrección puede repetir u omitir una frase. Revisa los cambios vinculados juntos. Pausa la escena para comparar borrador, propuesta y motivo. Puedes dejar líneas dudosas para después, reabrir los mismos archivos y guardar los cambios aceptados en un nuevo archivo de subtítulos.

Para consultar a tu agente, copia hasta diez líneas originales con sus traducciones. Comprueba adónde las envías. Pega la respuesta JSON en SubNyx para validarla antes de decidir qué conservar.

<a name="video-playback-and-track-matching"></a>

### Reproducción de video y emparejamiento de pistas

Elige pistas integradas o subtítulos coincidentes junto al video o usa **Añadir subtítulo** para abrir otro archivo. Si una pista divide una frase en dos, su numeración puede diferir de la otra. SubNyx empareja por tiempo. Un guion indica que no hay coincidencia fiable. Revisa pista y tiempos antes de editar.

Si el navegador lo necesita, SubNyx puede preparar en local una copia temporal para reproducción. ASS y SSA usan libass para mostrar texto con estilo. La falta de fuentes puede cambiar su aspecto. Las líneas SRT y WebVTT superpuestas se apilan como texto plano.

<a name="follow-playback-or-jump-to-a-line"></a>

### Seguir la reproducción o saltar a una línea

Con **Desplazamiento automático**, la lista sigue el video y mantiene visible el subtítulo actual. Haz clic en cualquier lado de una fila para ir a ese momento y pausar. Al editar, buscar o desplazarte se suspende el seguimiento para que la línea no se mueva. Reactívalo para seguir el video.

<a name="apply-an-edit-and-save-a-copy"></a>

### Aplicar un cambio y guardar una copia

Corrige la traducción y pulsa **Aplicar cambio**. El reproductor muestra el cambio al instante y SubNyx guarda un borrador local de recuperación. Repite la línea o usa **Deshacer** y **Rehacer**. Elige **Guardar subtítulo** para crear un archivo `.reviewed` aparte o **Guardar todas las pistas editadas** para varias pistas. El subtítulo original y el video quedan intactos.

<a name="recover-a-review-draft"></a>

### Recuperar un borrador de revisión

Reabre el mismo video y pista. Si coinciden varios borradores locales, comprueba qué versión quieres restaurar. Compara las líneas señaladas de un borrador antiguo con el original actual antes de confirmarlas. Los cambios quedan en borrador hasta que guardes una copia revisada.

<a name="review-two-files-without-video"></a>

### Revisar dos archivos sin video

Abre **Solo texto**, carga el original y la traducción y filtra por aviso o busca en ambas columnas. Amplía una línea para ver diálogo cercano, hablantes y términos aprobados. También puedes inspeccionar etiquetas de posición ASS o anotaciones ruby. Tras editar etiquetas, comprueba cómo se muestra la línea. [Controles y atajos de revisión](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Corregir texto repetido y revisar ortografía

En **Solo texto**, elige subtítulos seleccionados, resultados filtrados o todos. Introduce una sustitución o carga un perfil JSON. Las reglas se aplican de arriba abajo. Pulsa **Previsualizar cambios**, revisa las coincidencias y elige **Aplicar vista previa**. Deshaz todo el grupo si hace falta. Guarda las reglas como perfil para otros episodios.

Comprueba la ortografía en local en hasta 100 subtítulos a la vez. Se incluye inglés estadounidense. Para otros idiomas, selecciona un archivo Hunspell `.aff` junto a su `.dic` y confirma el idioma. Carga un glosario aprobado e introduce el ID de un subtítulo original para buscar posibles formas de palabras.

<a name="start-with-a-file-or-a-season"></a>

## Empezar con un archivo o una temporada

1. En **Traducir**, elige **Archivo de subtítulos**, **Subtítulo integrado en un video** o **Carpeta de archivos**. Elige el origen y pulsa **Comprobar**. Para un episodio, verifica que la pista incluya el diálogo completo. Una pista forzada puede incluir solo carteles.
2. Define los idiomas de origen y destino. Si una pista está mal etiquetada, selecciónala explícitamente. Para subtítulos en imagen, comprueba antes el OCR local y los datos de idioma. Un nombre mal reconocido puede propagarse a todos los pasos siguientes.
3. Elige traductor y perfil de calidad. Revisa el plan de lotes y la información que podría salir del equipo. Para planificar, marca **Solo estimar el costo, sin traducir**. Para traducir, desmarca esa opción y empieza tras verificar destino y costo.
4. Para una temporada, revisa archivos elegidos, subtítulos existentes y motivos de omisión. Las tareas de carpeta siempre conservan los archivos existentes. Elige **Traducir todo** para crear copias nuevas. Sigue cada episodio en **Tareas**. Después abre la ruta indicada por SubNyx, especialmente si se necesitó una copia numerada.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Elegir una pista y leer subtítulos en imagen

Configura **Desde** antes de elegir la pista del video. **Automático** busca primero una etiqueta de idioma coincidente y luego considera pistas sin etiquetar. Elige el número de pista si la etiqueta es incorrecta. Si ves texto ilegible, compara las muestras locales de codificación antes de traducir.

Para PGS o SUP, elige el idioma visible en las imágenes. En **Revisión en vivo → Con video**, selecciona la pista de imagen y pulsa **Ejecutar OCR**. Usa **Siguiente problema de OCR** e **Inspeccionar imagen original** para revisar palabras dudosas. Completa subtítulos vacíos, guarda el SRT corregido y úsalo como origen de la traducción.

Con imágenes difíciles, SubNyx puede repetir la lectura con otros ajustes de contraste y distribución. Elige el idioma en pantalla y, para chino, la escritura correcta. Reutiliza los resultados del OCR para otra traducción o usa el SRT corregido para evitar repetir un error de reconocimiento.

<a name="folder-filters-and-multilingual-output"></a>

### Filtros de carpeta y salida multilingüe

Decide si incluir subcarpetas y cuándo omitir traducciones existentes. Tras el análisis, filtra por estado para saber por qué SubNyx omitió un episodio. Ocultar un archivo marcado no lo deselecciona. Vuelve a **Todos los estados** para comprobar toda la selección.

Configura **Archivos simultáneos** de 1 a 4. El OCR, la memoria compartida y algunos proveedores requieren procesamiento secuencial. Introduce códigos como `fr, ja` en **Más idiomas de destino**. Cada idioma añade una pasada de traducción y un archivo aparte. En **Estilo y redacción**, muestra el original sobre cada traducción sin solicitudes adicionales.

<a name="protect-existing-subtitles"></a>

### Proteger los subtítulos existentes

Normalmente SubNyx guarda los subtítulos en UTF-8 junto al original con el idioma de destino en el nombre del archivo. Los subtítulos de texto conservan su formato. Los de imagen y las pistas mov_text extraídas usan SRT. En tareas de carpeta, busca una copia numerada si el nombre previsto ya existe. Comprueba la ruta de cada destino antes de abrirlo.

<a name="choose-a-translation-service"></a>

## Elegir un servicio de traducción

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### ¿Puedo traducir un archivo SRT al español gratis o sin conexión?

Abre el SRT, elige **Español** como idioma de destino y selecciona un servicio. Algunos servicios de IA en línea cobran por uso.

- **Gratis** envía el diálogo a un traductor en línea sin clave de API.
- Para **traducir sin conexión**, instala un paquete Argos para tu par de idiomas o usa un modelo compatible con ambos idiomas mediante Ollama o un servidor local. Descarga primero lo necesario. Usa revisores y traductores de respaldo locales o desactívalos.

<a name="which-service-fits-your-project"></a>

### ¿Qué servicio te conviene?

| Si quieres… | Elige | Verifica primero |
| --- | --- | --- |
| Traducir rápido sin clave | Gratis | El diálogo se envía por internet a Google Translate por una vía no oficial y quizá a MyMemory. No admite instrucciones. |
| Controlar el modelo y las instrucciones | OpenAI, OpenRouter, Gemini o un servidor compatible | Modelo, precio, alojamiento y servicios de reserva opcionales. |
| Una API de traducción directa | DeepL, Google Cloud, Azure o LibreTranslate | Par de idiomas compatible, plan, límites y estado actual de las pruebas de conexión del servicio. |
| Usar una sesión de agente existente | Codex, Hermes o Claude Code | Inicio de sesión, cuota y datos que puede recibir el servicio del agente. |
| Traducir en tu equipo | Par de Argos instalado o servidor de modelos local | Verifica la dirección del servidor y desactiva reservas externas, análisis con IA y revisión en línea. Instalar el modelo puede requerir internet. |

<a name="check-a-provider-before-translating"></a>

### Comprobar el proveedor antes de traducir

En **Proveedores**, comprueba los idiomas compatibles y elige servidor y modelo. Conserva la clave para esta sesión o usa el almacén de credenciales del sistema si está disponible. Una clave guardada, una conexión correcta y una prueba anterior de traducción indican cosas distintas. La prueba opcional de tres subtítulos envía una muestra al proveedor y puede consumir cuota.

Para OpenRouter, comprueba el orden de los servidores y si otros pueden tomar el relevo. En modelos compatibles, aumentar el esfuerzo de razonamiento puede elevar la espera y el consumo facturable. Vuelve a comprobar los precios al cambiar de modelo.

<a name="compare-translators-and-choose-backups"></a>

### Comparar traductores y elegir alternativas

Abre un proyecto y elige **Comparar traductores**. Selecciona subtítulos de texto, un idioma de destino y al menos dos proveedores configurados. Revisa la estimación antes de confirmar. Cada proveedor recibe los mismos 3–20 subtítulos iniciales y puede cobrar la muestra. Valora los resultados y elige un proveedor predeterminado para el proyecto.

En **Traductor, velocidad y costo**, indica los **Traductores de respaldo** separados por comas. Una alternativa puede recibir el diálogo si falla el servicio principal. **Enrutamiento de OpenRouter** controla qué servidores ofrecen el mismo modelo. Define un orden o prioriza precios bajos o respuestas rápidas.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Estimar costos y ver qué datos salen del equipo

**Una estimación real para 522 subtítulos.** Con inglés → árabe, OpenRouter, Equilibrada e Inteligente, SubNyx estimó **35 lotes en la primera pasada** para el episodio 15 de *Let This Grieving Soul Retire!*. Como no se indicó un precio, el costo quedó sin determinar. La captura se hizo antes del envío. Cambiar de modelo o contexto, añadir un destino o reintentar puede alterar el total.

![Estimación local de 35 lotes para 522 subtítulos. Precio desconocido y opción de solo estimar activada.](../assets/nyx/estimate-es.png)

Abre **Qué se envía → Detalles de la transferencia** para cada destino. El servicio configurado puede recibir diálogo, ID, marcadores de formato, metadatos seleccionados y contexto pertinente. La revisión puede enviar original y borrador. El video permanece en tu equipo. Después compara el consumo registrado con la facturación del proveedor. [Disponibilidad y límites de los proveedores](PROVIDER_STATUS.md)

Para precios personalizados, introduce tarifas separadas por millón de tokens de entrada y de salida. Tras traducir, compara el consumo registrado con la estimación y la factura del proveedor. Si faltan datos de consumo, algunos costos pueden quedar sin determinar.

<a name="when-a-job-goes-wrong"></a>

## Si una tarea falla

| Qué ocurrió | Qué hace SubNyx | Qué comprobar después |
| --- | --- | --- |
| Los subtítulos se guardaron sin completar la revisión | Se conservaron la traducción válida y los cambios aceptados. La revisión opcional se detuvo. | Abre el archivo guardado. Si se perdió la respuesta, comprueba el consumo del proveedor antes de pedir otra revisión. |
| Un archivo terminado reaparece en la cola de la carpeta | Los textos breves son difíciles de identificar. El análisis bilingüe también necesita que coincidan las líneas originales y no verifica pistas integradas ni subtítulos en imagen. | Comprueba el archivo guardado y desmarca las entradas terminadas antes de empezar para evitar pagar dos veces. |
| Falta una traducción | Conserva las respuestas válidas cuando puede y solicita los ID ausentes. Puede dividir un lote fallido. | Comprueba los subtítulos pendientes y los reintentos. Repetir solicitudes puede costar dinero. |
| Un servicio limitó las solicitudes | Las conexiones compatibles respetan los tiempos de espera y reducen el paralelismo. | Comprueba la cuota y los servicios de reserva antes de reintentar. Una alternativa puede ser otro destinatario. |
| Se cortó la conexión tras el envío | El proveedor podría haber procesado la solicitud. | Comprueba su actividad antes de reenviar. La falta de confirmación no garantiza que no haya cargos. |
| Paraste a mitad de tarea | Los puntos de control compatibles conservan lo terminado por destino. | Reanuda con la misma entrada y configuración. Conserva los avances incompatibles y comprueba los costos antes de empezar de cero. |
| Traducción terminada, pero destino no disponible | Una tarea fallida de un solo archivo puede tener una copia de recuperación verificada. | En **Tareas**, usa **Buscar copias recuperadas** y **Guardar copia recuperada** antes de **Reintentar**. Conserva los archivos de recuperación si falla la verificación. |
| Una frase suena mal | Los controles locales pueden señalarla o dejarla intacta. | Compara original, OCR, hablante, términos, borrador y texto guardado. Corrige la frase en revisión. Cambia datos reutilizables del proyecto solo si hay pruebas. |

[Recuperación y vuelta a una versión anterior](ADVANCED_USAGE.md) · [Limitaciones conocidas](../KNOWN_LIMITATIONS.md) · [Diagnóstico y asistencia](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Si una respuesta omite una línea

Si falta una línea en un lote, las demás respuestas conservan sus ID. SubNyx puede conservar respuestas válidas, pedir los ID ausentes y dividir una solicitud fallida en grupos pequeños. También comprueba ID inesperados, marcadores dañados y comentarios ajenos del modelo. Busca texto original pendiente de traducir en las líneas sin resolver.

Consulta los recuentos de reintentos. Un reintento de red repite la solicitud, uno de validación pide una respuesta utilizable y una división crea solicitudes más pequeñas. Todos pueden afectar a la factura.

<a name="resume-a-season-or-retry-selected-files"></a>

### Reanudar una temporada o reintentar archivos seleccionados

Tras reiniciar, comprueba primero los archivos terminados y las copias recuperadas. Si interrumpiste una carpeta, usa el ID de ejecución anterior y conserva las mismas entradas y ajustes. SubNyx verifica el progreso guardado antes de continuar. Si fallaron pocos episodios, selecciona esos archivos tras resolver problemas como la falta de datos de OCR. Repetir una tarea terminada inicia otra traducción.

<a name="job-history-reports-and-benchmarks"></a>

### Historial de tareas, informes y evaluaciones

Durante la traducción, abre la tarea para previsualizar el borrador y comprobar el progreso de cada archivo. Puedes pausar, continuar o detener la tarea. Comprueba qué archivos terminaron antes de reintentar solo los fallidos.

Con una entrada, el porcentaje cuenta los subtítulos aceptados en todos los idiomas de destino. Los reintentos no cuentan dos veces. Se mantiene por debajo del 100% durante los controles de calidad y el guardado. Solo llega al 100% al guardar todas las salidas sin subtítulos pendientes. Las tareas de carpeta muestran recuentos de archivos.

Si el navegador pierde la conexión, elige **Volver a conectar** para consultar la misma tarea. Si nunca llegó la confirmación de envío, abre **Tareas** y busca la original antes de reintentar. Descartar el aviso deja la tarea en marcha en el servidor si ya empezó. Reenviar el archivo podría duplicar el costo.

Busca en **Tareas** por nombre de archivo o filtra por estado. Despliega una tarea para ver archivos y costos. Antes de traducir, elige informes CSV, JSON o HTML disponibles en **Archivos de salida**. En un proyecto, **Comparar traductores → Matriz de resultados de proveedores** muestra solicitudes, tokens y costos registrados por proveedor. Puede haber cargos aunque se desconozca el consumo.

Para una [evaluación privada](BENCHMARK.md) con registros de correcciones, ejecuta `subnyx benchmark verify --data FOLDER` antes de comparar puntuaciones. La evaluación usa valoraciones en caché por defecto. Un valor positivo de `--max-usd` permite solicitudes de pago a OpenRouter.

<a name="install"></a>

## Instalación

[Novedades de 0.22.0](../CHANGELOG.md) · **Antes Nyx AI Translator.** [Cambios de 0.21.0](MIGRATION_V0.21.0.md).

Elige `SubNyx-0.22.0-Public-Source.zip` en [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), compara su SHA-256 con `SHA256-DOWNLOADS.txt` de esa página y extráelo en una carpeta con permisos de escritura. La instalación necesita internet para descargar dependencias. [¿Vas a actualizar? Haz antes una copia de seguridad.](#upgrade-an-existing-python-installation)

**Windows** · Haz doble clic en `1 - Install SubNyx.cmd`. Instala dependencias y abre la interfaz web local. Después usa `2 - Open SubNyx Web GUI.cmd` o `3 - Open SubNyx CLI Menu.cmd`. Consulta la [guía rápida de Windows](../WINDOWS_QUICK_START.md).

**macOS y Linux** · Usa CPython 3.11–3.13 con `venv`. En macOS con Homebrew, ejecuta `brew install python@3.12` y usa `python3.12` en lugar de `python3` en los comandos siguientes. En Debian con una versión compatible de Python, instala `python3-venv`. Ejecuta desde la carpeta extraída.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Para video y pistas integradas añade FFmpeg y FFprobe. MKVToolNix es opcional. Los subtítulos en imagen PGS/SUP necesitan Tesseract y los datos de idioma correspondientes para convertirlos en SRT mediante OCR local. La instalación completa de Windows incluye estas herramientas y OCR en inglés. Consulta las [herramientas nativas](ADVANCED_USAGE.md#native-media-tools) y los [límites por plataforma](../KNOWN_LIMITATIONS.md).

Para instalar como paquete Python, elige `nyx_ai_translator-0.22.0-py3-none-any.whl` o la distribución fuente `nyx_ai_translator-0.22.0.tar.gz`. Instala [el wheel local](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) en un entorno virtual. Descarga el ZIP completo para obtener los lanzadores de Windows.

<a name="upgrade-an-existing-python-installation"></a>

### Actualizar una instalación de Python existente

Los comandos nuevos `subnyx`, `subnyx-gui` y `subnyx-mcp` funcionan junto a `nyx-translator`, `nyx-translator-gui` y `nyx-translator-mcp`. Se conservan los lanzadores, perfiles, proyectos e historial. Mantén el nombre de paquete Python `nyx-ai-translator` y los nombres actuales de las carpetas.

**¿Vuelves a 0.20.4?** El lector anterior puede no reconocer los nuevos créditos SRT, sobre todo tras cambiar de equipo. Deja desactivada la sobrescritura, excluye los archivos terminados y revisa el lote antes de enviar nada. Consulta [migración y vuelta a una versión anterior](MIGRATION_V0.21.0.md) para evitar cargos duplicados.

Guarda los borradores, cierra SubNyx y haz una copia de seguridad privada del perfil, los proyectos, los subtítulos y el progreso. Conserva el instalador anterior. Sigue la guía de [actualización, reparación y restauración](ADVANCED_USAGE.md#upgrade-an-existing-python-installation) y verifica las preferencias guardadas antes de continuar. Consulta [migración desde versiones antiguas](MIGRATION_V0.3.1.md) y [notas de la versión](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Configuración, herramientas y asistencia

En **Configuración**, guarda valores predeterminados para futuras tareas. Ajusta una tarea concreta en **Traducir**. Para trasladar preferencias, expórtalas a un JSON nuevo. Incluye direcciones de proveedores y modelos, pero excluye las claves. Revisa el espacio ocupado antes de borrar las cachés disponibles.

Abre **Ayuda → Herramientas opcionales** para comprobar las herramientas multimedia y descargar idiomas de OCR antes de desconectarte. En **Ayuda → Comprobación del sistema**, ejecuta el diagnóstico y revisa el contenido previsto del ZIP de asistencia. Elige el destino y pulsa **Exportar paquete de soporte**. El ZIP excluye el texto de los subtítulos y las claves.

<a name="trace-a-failed-job"></a>

### Investigar una tarea fallida

Copia el ID de asistencia de la tarea fallida para localizar sus eventos en los registros locales. Revisa el paquete de asistencia antes de compartirlo. Mantén aparte los informes de traducción porque pueden contener diálogos y rutas de archivos.

<a name="use-subnyx-with-an-ai-agent"></a>

## Usar SubNyx con un agente de IA

Decide si el agente gestiona la tarea o también traduce el diálogo. Con una sesión autenticada de Claude Code, Codex o Hermes como traductor, el agente recibe lotes pequeños y devuelve respuestas por ID. SubNyx las valida y reconstruye los subtítulos. Se aplican la cuota y la política de datos del servicio.

Dale la **[guía de uso de SubNyx para agentes de IA](AGENT_INTEGRATION.md)**. Explica la CLI para automatización, opciones JSON, las 23 herramientas MCP, controles de costo y privacidad, tareas, recuperación y verificación de resultados. Un agente puede manejar SubNyx aunque otro servicio traduzca el diálogo.

> Examina las pistas de subtítulos de esta carpeta. Estima el costo de traducir los diálogos del inglés al español. Indica qué episodios se omitirían, qué servicios podrían recibir texto, los cargos inciertos y los archivos de salida previstos. Detente antes de enviar diálogos o iniciar la traducción.

Para el menú del terminal ejecuta `subnyx`. Para consultar las capacidades en formato legible por máquinas usa `subnyx agent capabilities`. Consulta la [referencia de comandos](../examples/COMMANDS.md), la [habilidad para agentes](../agent-skills/nyx-translate-subtitles/SKILL.md) y los [esquemas](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Volver a conectar con una tarea automatizada

Guarda la clave de envío y el ID de tarea. Si se corta la conexión, consulta la tarea antes de reenviar nada. Reutiliza la clave solo para una solicitud de inicio idéntica. Para cambios en bloque, previsualiza las coincidencias y usa el ID de vista previa recibido para aplicar el cambio acordado a una copia aparte. [Comandos y ejemplos para agentes](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Más ayuda

La interfaz web reúne todas las herramientas de uso habitual para traducir, revisar y gestionar proyectos. Abre **Ayuda → Todas las funciones** para localizar un control, ver qué comandos lo ofrecen y conocer las comprobaciones automáticas que se ejecutan en segundo plano. La interfaz está disponible en inglés, árabe, persa, indonesio, francés, vietnamita, portugués de Brasil, danés, español e italiano. Los idiomas de los subtítulos dependen del traductor elegido.

[Guía de la interfaz web](WEB_GUI_GUIDE.md) · [Uso avanzado](ADVANCED_USAGE.md) · [Notas de la versión](../CHANGELOG.md) · [Seguridad](../SECURITY.md) · [Licencia MIT](../LICENSE) · [Avisos de terceros](../THIRD_PARTY_NOTICES.md)
