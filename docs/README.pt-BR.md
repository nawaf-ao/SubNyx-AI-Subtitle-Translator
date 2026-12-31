<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-pt-BR-mobile.png"><img src="../assets/nyx/banner-pt-BR.png" width="1400" alt="SubNyx — Tradutor de legendas com IA"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <a href="README.id.md" lang="id">Bahasa Indonesia</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.vi.md" lang="vi">Tiếng Việt</a> · <strong>Português do Brasil</strong> · <a href="README.da.md" lang="da">Dansk</a> · <a href="README.es.md" lang="es">Español</a> · <a href="README.it.md" lang="it">Italiano</a></p>

**[Baixar o SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Instalação](#install) · [Recursos](#features) · [Demonstração da Revisão ao vivo](#live-review) · [Como funciona](#how-a-subtitle-becomes-a-translation) · [Guia para agentes de IA](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Tradutor de legendas com IA

**Traduza legendas de filmes, séries e animes no Windows, macOS e Linux.** O SubNyx é gratuito e de código aberto. Comece com um arquivo SRT, ASS ou WebVTT, uma faixa de legendas embutida no vídeo ou uma temporada inteira.

O contexto inteligente mostra ao tradutor as falas próximas. Reutilize a [lista de personagens e os termos aprovados](#how-do-i-keep-character-names-consistent-across-a-season) entre episódios. O SubNyx mantém a sincronização, os estilos e a [posição dos letreiros](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). Viu um erro enquanto assistia? Corrija na hora com a [Revisão ao vivo](#live-review). [Serviços online podem cobrar pela tradução](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Recursos

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-pt-BR-mobile.png"><img src="../assets/nyx/feature-map-pt-BR.png" width="1400" alt="Ferramentas do SubNyx. Conheça 149 recursos em 17 grupos, de contexto e personagens a revisão, recuperação e automação."></picture></p>

- **História** · [Sinopse da série](#give-the-translator-the-story-behind-the-dialogue) · [Contexto inteligente](#how-smart-context-works) · [Metadados NFO](#read-a-synopsis-from-a-local-media-file) · [Resumo progressivo](#carry-the-story-across-batches)
- **Entre episódios** · [Personagens e apelidos](#cast-lists-and-speaker-labels) · [Memória da série](#how-do-i-keep-character-names-consistent-across-a-season) · [Verificações da temporada](#check-a-season-for-inconsistencies)
- **Na tela** · [Revisão ao vivo](#live-review) · [Sincronização](#how-a-subtitle-becomes-a-translation) · [Posição dos letreiros](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [OCR de legendas](#choose-a-track-and-read-picture-subtitles)
- **Qualidade** · [Quatro perfis](#fast-balanced-refined-and-best-quality) · [Comparar tradutores](#compare-translators-and-choose-backups) · [Recuperar falas omitidas](#when-a-reply-skips-a-line)

Abra uma seção para explorar **17 grupos** com **149 descrições de recursos**. Cada link leva ao guia correspondente.

<details>
<summary><strong>Contexto, personagens e memória da série · 35</strong></summary>

**Contexto e identificação de quem fala**

- **[Quanto diálogo compartilhar](#how-smart-context-works)** · Falas próximas inclui até três legendas de cada lado. Completo amplia o modo Inteligente se houver espaço. Nenhum ainda permite notas, termos e dicas sobre quem fala.
- **[Limite e uso do contexto](#how-smart-context-works)** · Reserve de 100 a 20.000 tokens estimados por solicitação. Termos correspondentes têm prioridade. Veja quantas traduções anteriores couberam e quantas ficaram de fora.
- **[Nomes de quem fala](#cast-lists-and-speaker-labels)** · O SubNyx lê os nomes no campo Name ou Actor de arquivos ASS e SSA e nas tags de voz de WebVTT.
- **[Identificação em SRT](#cast-lists-and-speaker-labels)** · Confirme quais nomes entre colchetes separar do início das falas individuais ou deixe o campo em branco para mantê-los.
- **[Falas na mesma legenda](#who-speaks-and-who-is-listening)** · O SubNyx conta as linhas que começam com um traço para indicar aos modelos compatíveis quantas falas pode haver na legenda.
- **[Pistas sobre quem ouve](#who-speaks-and-who-is-listening)** · Em algumas respostas do inglês para o árabe, uma mudança de interlocutor e um título usado como vocativo ajudam a identificar a quem se dirige a fala.

**Personagens e projetos**

- **[Montar a lista localmente](#build-a-cast-list-from-subtitles)** · Extraia no computador nomes recorrentes com inicial maiúscula de um arquivo de legendas. O gênero fica indefinido até você informá-lo.
- **[Sugestões de IA para personagens](#build-a-cast-list-from-subtitles)** · Defina um limite de gastos e autorize o envio de falas selecionadas ao OpenRouter para sugerir o gênero de cada personagem. Confira as sugestões antes de usar.
- **[Prévia das mudanças](#cast-lists-and-speaker-labels)** · Confira inclusões, alterações, exclusões e apelidos compartilhados por vários personagens antes de substituir a lista do projeto.
- **[Gênero por fala](#cast-lists-and-speaker-labels)** · Em idiomas de destino compatíveis, um nome ou apelido correspondente pode indicar ao modelo o gênero de quem fala ou de alguém citado.
- **[Personagens da cena](#cast-lists-and-speaker-labels)** · Inclua personagens conhecidos que falam ou são citados no lote ou nas duas legendas anteriores ou posteriores.
- **[Projetos portáteis de séries](#keep-a-series-consistent)** · Guarde termos, notas e histórico de episódios em uma pasta `.nyx-project`. Altere idiomas, estilo ou saída de uma tarefa sem mudar os padrões do projeto.
- **[Pastas de projeto](#manage-and-recover-a-project)** · Duplique, mova, arquive ou restaure um projeto. Marcá-lo como excluído preserva as mídias e os arquivos traduzidos.
- **[Diagnóstico e recuperação](#manage-and-recover-a-project)** · O Project Doctor detecta arquivos ausentes e bancos de dados danificados. O SubNyx pode restaurar configurações, personagens ou glossários ilegíveis a partir de backups válidos.

**Glossários e terminologia**

- **[Traduções preferidas](#glossary-series-memory-and-translation-memory)** · Anexe um glossário JSON ou aprove termos do projeto para orientar o tradutor e sinalizar omissões na revisão.
- **[Busca local de termos](#glossary-series-memory-and-translation-memory)** · Encontre nomes e palavras recorrentes em um arquivo, com contagens e IDs de legendas de exemplo.
- **[Glossário com IA](#glossary-series-memory-and-translation-memory)** · Peça uma análise por idioma de destino ou deixe modelos compatíveis sugerirem termos ao traduzir. Isso usa mais tokens de saída sem outra solicitação. Na versão 0.22.0, as sugestões aguardam revisão ao final e não orientam lotes posteriores.
- **[Sentido conforme a cena](#choose-where-a-term-applies)** · Se uma palavra mudar de sentido, restrinja a tradução no glossário JSON a um intervalo de legendas de determinado arquivo e idioma de destino.
- **[Termos regionais](#choose-where-a-term-applies)** · Defina preferências por par de idiomas. No mesmo escopo, a entrada regional correspondente prevalece sobre a geral.
- **[Variantes e maiúsculas](#choose-where-a-term-applies)** · Agrupe apelidos em uma tradução aprovada e detecte aprovações conflitantes. Use iniciais maiúsculas nos nomes para evitar correspondências com palavras comuns em minúsculas.
- **[Terminologia do projeto](#choose-where-a-term-applies)** · Busque no glossário e na memória por texto ou status, edite traduções e notas, aprove, rejeite ou exclua entradas.
- **[Mesclar entradas do glossário](#choose-where-a-term-applies)** · Una entradas compatíveis sem apelidos, mantendo a primeira tradução selecionada, todas as notas e a maior pontuação de confiança.
- **[Trocar glossários e memórias](#choose-where-a-term-applies)** · Exporte entradas do projeto em CSV, JSON ou TMX ou confira a prévia da importação e escolha se deseja ignorar ou substituir entradas conflitantes.

**Memória de tradução e verificações da temporada**

- **[Reaproveitar diálogos aprovados](#reuse-a-line-or-compare-similar-wording)** · O SubNyx pode reutilizar automaticamente uma tradução aprovada se o original normalizado, o par de idiomas e o contexto próximo coincidirem.
- **[Falas repetidas na cena](#reuse-a-line-or-compare-similar-wording)** · O SubNyx pode traduzir uma fala repetida uma única vez se os diálogos próximos, os interlocutores e as demais pistas coincidirem.
- **[Comparar frases parecidas](#reuse-a-line-or-compare-similar-wording)** · Confira a pontuação de similaridade e diferenças em números, maiúsculas ou negação em inglês antes de copiar uma tradução aprovada.
- **[Memória local](#reuse-a-line-or-compare-similar-wording)** · Escolha um arquivo SQLite novo ou existente e confira as traduções que o SubNyx salva como propostas antes de aprová-las para reutilização.
- **[Corrigir tradução salva](#reuse-a-line-or-compare-similar-wording)** · Editar a tradução preserva o contexto. Se mudar o original ou o par de idiomas, a entrada servirá apenas como sugestão.
- **[Buscas mais rápidas](#reuse-a-line-or-compare-similar-wording)** · Crie ou atualize um índice local para agilizar buscas em memórias grandes sem alterar entradas aprovadas.
- **[Glossário da temporada](#check-a-season-for-inconsistencies)** · Defina o mínimo de episódios para nomes e frases recorrentes. Traduza os termos escolhidos e salve na memória da série ou exporte o rascunho em JSON.
- **[Preferências por episódio](#how-do-i-keep-character-names-consistent-across-a-season)** · Escolha outra memória ou dê prioridade ao glossário da tarefa sobre os termos correspondentes da série.
- **[Atualizar personagens](#how-do-i-keep-character-names-consistent-across-a-season)** · Veja quantos nomes a lista do projeto vai adicionar ou atualizar antes de mesclá-la. Importe ou exporte listas em JSON ou CSV.
- **[Glossário da série](#how-do-i-keep-character-names-consistent-across-a-season)** · Confira quantos termos são novos ou mudaram antes de importar ou exporte termos aprovados por par de idiomas em JSON.
- **[Termos antigos](#how-do-i-keep-character-names-consistent-across-a-season)** · Copie termos sem identificação de idioma para um par de idiomas preservando as aprovações existentes.
- **[Alertas da temporada](#check-a-season-for-inconsistencies)** · Busque por episódio, legenda ou texto. Aceite uma variante, descarte um alerta ou corrija uma cópia depois que o SubNyx confirmar que os arquivos não mudaram.

</details>

<details>
<summary><strong>Arquivos, formatação e serviços de tradução · 40</strong></summary>

**Arquivos, faixas de vídeo e OCR**

- **[Verificação da entrada](#start-with-a-file-or-a-season)** · O SubNyx sinaliza caracteres corrompidos e texto solto e para antes de traduzir se detectar intervalos inválidos.
- **[Prévia de codificação](#choose-a-track-and-read-picture-subtitles)** · Compare até três amostras de texto ilegível antes de escolher uma codificação como Windows-1256 para árabe.
- **[Idioma de origem](#start-with-a-file-or-a-season)** · Compare os rótulos das faixas com amostras locais das falas e corrija o idioma detectado.
- **[Localizar a faixa de diálogo](#choose-a-track-and-read-picture-subtitles)** · Veja por que o SubNyx prefere diálogos completos a letreiros, confira idiomas e formatos ou escolha a faixa pelo número.
- **[Faixas de texto MP4 e MOV](#protect-existing-subtitles)** · Extraia um SRT sincronizado de uma faixa `mov_text` sem alterar o vídeo.
- **[OCR de imagens difíceis](#choose-a-track-and-read-picture-subtitles)** · Escolha entre 13 idiomas e sistemas de escrita, incluindo árabe e as duas escritas chinesas. O SubNyx pode repetir a leitura com outros ajustes de contraste e layout.
- **[Conferir OCR com a imagem](#choose-a-track-and-read-picture-subtitles)** · Pule para leituras duvidosas durante a reprodução. Compare com a imagem original e corrija linhas vazias ou tempos finais ausentes no SRT.
- **[Reutilizar texto reconhecido](#choose-a-track-and-read-picture-subtitles)** · O SubNyx salva os resultados do OCR separadamente para outras traduções.

**Temporadas, idiomas e arquivos de saída**

- **[Uma fonte por episódio](#folder-filters-and-multilingual-output)** · Examine subpastas, incluindo arquivos TS e M2TS. Confira a faixa ou arquivo de legendas de cada episódio e selecione os que estão prontos.
- **[Pular episódios traduzidos](#folder-filters-and-multilingual-output)** · Pule só resultados verificados do SubNyx, qualquer legenda válida correspondente ou traduza novamente.
- **[Vários idiomas de destino](#folder-filters-and-multilingual-output)** · Traduza e salve um arquivo por idioma, inclusive com códigos aceitos que não aparecem no menu.
- **[Legendas bilíngues](#folder-filters-and-multilingual-output)** · Mostre o original acima da tradução no mesmo arquivo sem outra solicitação.
- **[Sem sobrescrever](#protect-existing-subtitles)** · Mantenha o original e salve ao lado uma cópia numerada se o nome de arquivo daquele idioma já existir.

**Formatação, nomes e idioma**

- **[Tags e quebras de linha](#how-subnyx-protects-subtitle-formatting)** · O SubNyx substitui elementos protegidos por marcadores temporários e confere a ordem ao reconstruir cada legenda.
- **[Estrutura WebVTT](#how-subnyx-protects-subtitle-formatting)** · Traduza o texto visível mantendo IDs, ajustes de tempo, tags de voz, blocos de estilo e notas.
- **[Desenhos ASS](#how-subnyx-protects-subtitle-formatting)** · O SubNyx preserva desenhos vetoriais. Se um evento misturar comandos de desenho e diálogo, o programa avisa e deixa o evento sem traduzir.
- **[Ênfase no texto](#italics-and-other-inline-styles)** · Por padrão, o SubNyx remove negrito, itálico, sublinhado e tachado quando é seguro. Mantenha os estilos ou deixe o programa decidir conforme a escrita.
- **[Ajustar a ênfase](#italics-and-other-inline-styles)** · Modelos compatíveis podem traduzir frases inteiras quando possível. O SubNyx restaura a ênfase se identificar sem ambiguidade o trecho traduzido.
- **[Formato dos nomes](#names-text-direction-and-credits)** · Use aspas, parênteses ou nenhum sinal nos nomes aprovados ou detectados por IA. Por padrão, modelos compatíveis usam parênteses e a tradução automática direta deixa os nomes sem formatação.
- **[Tom e tratamento](#tone-formality-and-arabic-agreement)** · Escolha Natural, Formal, Anime ou Literal. Quando possível, peça tratamento formal ou familiar ou deixe o modelo decidir a cada cena.
- **[Perfis de idioma](#tone-formality-and-arabic-agreement)** · Use orientações automáticas para árabe, alemão, francês, espanhol, russo ou hebraico ou escolha o perfil universal.
- **[Concordância de gênero em árabe](#tone-formality-and-arabic-agreement)** · Do inglês para o árabe com modelos compatíveis, use o contexto, peça a revisão de falas duvidosas ou prefira o masculino se faltarem pistas.
- **[Escrita da direita para a esquerda](#names-text-direction-and-credits)** · O SubNyx remove direções forçadas, preserva controles de junção e acrescenta marcas de direção ao texto da direita para a esquerda. Players ASS compatíveis podem definir a direção por linha.
- **[Pontuação em árabe, persa e urdu](#names-text-direction-and-credits)** · O SubNyx ajusta a pontuação mantendo separadores numéricos e linhas inteiramente em inglês.
- **[Crédito do SubNyx](#names-text-direction-and-credits)** · Adicione seu nome abaixo do crédito fixo do SubNyx em uma tradução.

**Serviços e modelos de tradução**

- **[IA e servidores personalizados](#choose-a-translation-service)** · Use OpenAI, Gemini, OpenRouter ou um servidor compatível. Quando possível, consulte os modelos disponíveis para tradução e revisão.
- **[Tradução direta](#choose-a-translation-service)** · Conecte DeepL, Google Cloud Translation, Azure ou LibreTranslate. Idiomas e opções de contexto variam conforme o serviço.
- **[Tradução online sem chave](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Use o acesso não oficial ao Google Tradutor com o MyMemory como alternativa quando disponível ou escolha um serviço específico.
- **[Tradução offline](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Use um par instalado no Argos, o Ollama ou um servidor local. Confira se revisores opcionais e tradutores alternativos também são locais.
- **[Traduzir com um agente](#use-subnyx-with-an-ai-agent)** · Uma sessão autenticada do Codex, Hermes ou Claude Code traduz lotes usando a própria cota. O SubNyx verifica e reconstrói o arquivo.
- **[Testar o provedor](#check-a-provider-before-translating)** · Diferencie configurações salvas, conexão atual e teste de tradução anterior antes de traduzir um episódio. O teste opcional de três legendas pode consumir cota.
- **[Credenciais](#check-a-provider-before-translating)** · Mantenha a chave por uma sessão do SubNyx ou salve no cofre de credenciais do sistema quando disponível.
- **[Servidores do OpenRouter](#check-a-provider-before-translating)** · Ordene os servidores, permita ou bloqueie trocas e priorize preço, tempo de resposta ou velocidade de geração.
- **[Esforço de raciocínio](#check-a-provider-before-translating)** · Escolha um nível nos modelos compatíveis do OpenRouter e considere o tempo e os tokens extras.

**Custo, privacidade e velocidade**

- **[Quem recebe o quê](#estimate-costs-and-see-what-leaves-your-computer)** · Confira quais serviços podem receber falas, notas, dados de personagens, metadados e rascunhos por idioma de destino.
- **[Estimar antes de enviar](#estimate-costs-and-see-what-leaves-your-computer)** · Veja localmente lotes, solicitações e tokens, inclusive para faixas de texto embutidas. Informe preços de entrada e saída se os custos forem desconhecidos.
- **[Uso estimado e real](#estimate-costs-and-see-what-leaves-your-computer)** · Compare a estimativa da tarefa com o consumo informado, incluindo novas tentativas, reparos e revisões extras quando disponíveis.
- **[Lotes por cena](#batch-size-scene-boundaries-and-speed)** · Divida nas pausas, reúna mais falas por solicitação ou use lotes fixos mantendo os tempos originais.
- **[Simultaneidade e ritmo](#batch-size-scene-boundaries-and-speed)** · Defina lotes simultâneos por arquivo e o intervalo entre solicitações. O contexto e o provedor podem reduzir o limite.
- **[Limite de tokens por solicitação](#limit-the-complete-request)** · Reserve espaço para instruções, contexto, diálogo, resposta e uma margem de segurança em cada chamada ao modelo.

</details>

<details>
<summary><strong>Revisão ao vivo, edição e controle de qualidade · 42</strong></summary>

**Revisão ao vivo**

- **[Comparar faixas por tempo](#video-playback-and-track-matching)** · Clique em qualquer lado de um par sincronizado para pausar a cena. O original é somente leitura e um traço indica correspondência incerta.
- **[Localizar faixas](#video-playback-and-track-matching)** · Liste faixas embutidas e arquivos correspondentes ao lado do vídeo, priorize idiomas ou adicione outro arquivo.
- **[Estilos e sobreposições](#video-playback-and-track-matching)** · Veja efeitos ASS e SSA com libass. Linhas simultâneas SRT ou WebVTT aparecem empilhadas em texto simples com destaque para a legenda mais recente.
- **[Alertas durante a reprodução](#follow-playback-or-jump-to-a-line)** · Percorra alertas de estilo ou legibilidade. Buscar, rolar ou editar pausa a rolagem automática para manter a linha visível.
- **[Recuperar rascunhos](#recover-a-review-draft)** · Reabra o mesmo vídeo e a mesma faixa, escolha um rascunho correspondente e compare alterações sinalizadas com o original antes de confirmar.
- **[Histórico por faixa](#apply-an-edit-and-save-a-copy)** · Restaure a linha original ou desfaça e refaça alterações por faixa. Fora dos campos de texto use Ctrl+Z e Ctrl+Y.
- **[Salvar cópias revisadas](#apply-an-edit-and-save-a-copy)** · Salve uma faixa com Ctrl+S ou todas as editadas de uma vez. O SubNyx preserva as legendas originais e o vídeo.
- **[Reprodução no navegador](#video-playback-and-track-matching)** · Se o navegador não reproduzir o vídeo diretamente, o SubNyx pode preparar uma cópia local temporária. Você pode cancelar o preparo.

**Edição de texto e ortografia**

- **[Revisar sem vídeo](#review-two-files-without-video)** · Edite ao lado do original, expanda uma legenda para ver falas próximas, interlocutores e termos aprovados e salve uma cópia separada.
- **[Correções em massa reutilizáveis](#fix-repeated-wording-and-check-spelling)** · Confira substituições em sequência na seleção, nos resultados filtrados ou no arquivo inteiro. Desfaça tudo de uma vez ou salve até 50 regras em JSON.
- **[Filtrar e descartar alertas](#review-two-files-without-video)** · Pesquise nos dois textos e filtre por gravidade ou legibilidade. Alertas descartados continuam ocultos nas próximas execuções se o texto não mudar.
- **[Velocidade de leitura e extensão](#check-the-translation-before-delivery)** · Os dois editores comparam caracteres por segundo, linha mais longa e número de linhas com seus limites.
- **[Ortografia local](#fix-repeated-wording-and-check-spelling)** · Verifique até 100 legendas com o dicionário de inglês americano incluído ou um dicionário Hunspell próprio. O SubNyx ignora termos aprovados e nomes excluídos.
- **[Formas das palavras](#fix-repeated-wording-and-check-spelling)** · Para 12 idiomas de origem, o SubNyx sugere possíveis formas de termos aprovados do glossário para você conferir.
- **[Aprovar termos ao editar](#glossary-series-memory-and-translation-memory)** · Compare nomes e termos propostos com a tradução e aprove ou rejeite cada sugestão no editor.
- **[Editar tags](#review-two-files-without-video)** · Use Apenas texto para ajustar posições ASS ou guias de pronúncia ruby. A Revisão ao vivo protege a formatação oculta durante a edição.
- **[Página de revisão independente](#review-two-files-without-video)** · Abra o editor local pela linha de comando com um original, sua tradução e um CSV de revisão opcional.

**Qualidade e legibilidade**

- **[Rigor das verificações](#check-the-translation-before-delivery)** · Escolha Flexível, Normal ou Profissional para as verificações locais independentemente do perfil de qualidade da tradução.
- **[Números e falas](#check-the-translation-before-delivery)** · Verificações locais sinalizam números alterados, delimitadores sem par e possíveis fusões de falas de duas pessoas.
- **[Trechos sem traduzir](#check-the-translation-before-delivery)** · Detecte palavras que podem ter ficado no idioma de origem e sistemas de escrita inesperados.
- **[Respostas inesperadas](#check-the-translation-before-delivery)** · O SubNyx procura comentários do assistente, mensagens de erro, JSON solto e traduções suspeitamente idênticas para falas diferentes.
- **[Limites e equilíbrio](#check-the-translation-before-delivery)** · Defina limites de velocidade, duração e linhas. Identifique linhas desiguais ou traduções longas demais em relação ao original.
- **[Equilibrar linhas](#check-the-translation-before-delivery)** · Quando é seguro, o SubNyx pode redistribuir palavras entre duas linhas mantendo tempos e estilo.
- **[Quebras mal posicionadas](#check-the-translation-before-delivery)** · O SubNyx sinaliza linhas vazias ou só com pontuação e pode corrigir quebras em diálogos SRT simples de duas linhas.
- **[Verificações Netflix para árabe](#check-arabic-dialogue-in-context)** · Sinalize diálogos acima dos limites de leitura ou fora das regras de pontuação e identificação de falantes. O SubNyx ignora letreiros, músicas e títulos reconhecidos.
- **[Encurtar diálogos em árabe](#check-arabic-dialogue-in-context)** · Com essas verificações ativas, peça uma versão mais curta por legenda longa. O SubNyx confere nomes, números, negação e tratamento antes de aceitar.
- **[Nomes e tratamento em árabe](#check-arabic-dialogue-in-context)** · Do inglês para o árabe, verificações locais sinalizam possíveis nomes ausentes e conflitos de título, gênero ou dual sem reescrever o rascunho.
- **[Verificação final](#how-subnyx-protects-subtitle-formatting)** · O SubNyx confere texto e estrutura novamente após mudanças como formatar nomes ou incluir um crédito.

**Revisões e segundas opiniões**

- **[Revisões seletivas](#choose-a-reviewer-or-check-an-existing-draft)** · Refinada e Qualidade máxima podem revisar falas sinalizadas automaticamente antes de salvar. O SubNyx mantém o rascunho se houver perda de detalhes protegidos.
- **[Revisor independente](#choose-a-reviewer-or-check-an-existing-draft)** · Escolha outro serviço ou modelo para revisões seletivas. O SubNyx exige autorização explícita para enviar o original e o rascunho.
- **[Limite de revisões seletivas](#choose-a-reviewer-or-check-an-existing-draft)** · Limite o total de revisões de legendas, incluindo novas verificações mais rigorosas. O SubNyx mantém o consumo registrado ao retomar.
- **[Segunda opinião com Qualidade máxima](#fast-balanced-refined-and-best-quality)** · Após salvar, esse perfil experimental envia ao OpenRouter as legendas de maior risco para revisão paga. Se o idioma de origem for desconhecido, envia todas as elegíveis.
- **[Revisão completa](#fast-balanced-refined-and-best-quality)** · Peça uma opinião paga ao OpenRouter sobre cada legenda elegível com qualquer perfil. Com Qualidade máxima, você recebe uma única revisão aprofundada.
- **[Modelo de segunda opinião](#fast-balanced-refined-and-best-quality)** · Escolha um revisor do OpenRouter para Qualidade máxima ou Revisão completa. Para Qualidade máxima, você também pode ajustar o raciocínio no arquivo de configuração.
- **[Revisar rascunho existente](#choose-a-reviewer-or-check-an-existing-draft)** · Envie ao OpenRouter as legendas sinalizadas, um intervalo ou todas as elegíveis com as falas originais próximas para revisão paga.
- **[Orçamento de revisão](#choose-a-reviewer-or-check-an-existing-draft)** · Defina limites de solicitações e tokens estimados por par de arquivos. O consumo se acumula entre sessões. Você pode parar após a solicitação atual.
- **[Retomar revisão bloqueada](#choose-a-reviewer-or-check-an-existing-draft)** · Confira localmente uma resposta salva ou remova a rejeição após resolver problemas de saldo, login ou limite de frequência. Nenhuma dessas ações reenvia o texto.
- **[Revisar com seu agente](#decide-which-suggestions-to-keep)** · Copie até dez legendas originais e suas traduções para o agente e cole a resposta JSON no SubNyx para validação.
- **[Sugestões durante a reprodução](#decide-which-suggestions-to-keep)** · Pause para comparar uma sugestão com a cena, pule para a próxima legenda pendente ou visualize a cópia aprovada.
- **[Correções vinculadas](#decide-which-suggestions-to-keep)** · Se palavras mudarem de legenda, aceite ou rejeite as mudanças relacionadas em conjunto para evitar omissões ou repetições.
- **[Sugestões incertas](#decide-which-suggestions-to-keep)** · Examine as legendas em que o revisor não encontrou sinais claros de erro. O SubNyx preserva o rascunho.
- **[Salvar decisões](#decide-which-suggestions-to-keep)** · Leia cada explicação e aceite ou rejeite a mudança. Reabra os mesmos arquivos para continuar e salve as mudanças aceitas em outro arquivo de legendas.

</details>

<details>
<summary><strong>Recuperação, automação e configuração · 32</strong></summary>

**Respostas, novas tentativas e tradutores alternativos**

- **[Rejeitar IDs inesperados](#when-a-reply-skips-a-line)** · O SubNyx pode detectar um ID desconhecido na resposta antes de reconstruir o arquivo e evitar atribuir texto pela posição.
- **[Recuperar lote com falha](#when-a-reply-skips-a-line)** · O SubNyx pode explicar o erro ao tentar de novo ou dividir a solicitação. Falas pendentes podem manter o original com um alerta.
- **[Espera automática](#when-a-job-goes-wrong)** · Se um serviço compatível limitar solicitações, o SubNyx aguarda, reduz o paralelismo e o aumenta aos poucos conforme as solicitações dão certo.
- **[Tradutores de reserva](#compare-translators-and-choose-backups)** · Ordene os serviços alternativos e confira quem recebeu as falas se o primeiro falhou.

**Tarefas e recuperação**

- **[Prévia do rascunho](#job-history-reports-and-benchmarks)** · Ao fim de cada lote, compare as falas originais recentes com as traduções provisórias antes das verificações finais.
- **[Parada segura ou forçada](#job-history-reports-and-benchmarks)** · Pause e retome a tarefa, aguarde a solicitação atual terminar antes de parar ou force a parada se travar.
- **[Novas tentativas](#when-a-reply-skips-a-line)** · Veja contagens separadas de novas tentativas de rede, lotes repetidos e divisões nos detalhes da tarefa quando disponíveis.
- **[Resultados anteriores](#job-history-reports-and-benchmarks)** · Busque tarefas por arquivo ou status, consulte o caminho de saída de cada episódio e arquive ou restaure tarefas concluídas.
- **[Tarefas interrompidas](#resume-a-season-or-retry-selected-files)** · Ao reiniciar, o SubNyx procura resultados salvos sem reenviar solicitações de tradução automaticamente.
- **[Retomar por idioma](#when-a-job-goes-wrong)** · Com pontos de controle ativos, retome cada idioma de destino a partir do progresso compatível salvo para a mesma entrada e configuração.
- **[Tentar de novo](#resume-a-season-or-retry-selected-files)** · Ao escolher Tentar de novo após uma interrupção, o SubNyx confere quais traduções concluídas pode reutilizar com segurança antes de enviar mais trabalho.
- **[Retomar temporada](#resume-a-season-or-retry-selected-files)** · Use o ID da execução anterior para episódios pendentes ou repita apenas os arquivos selecionados que falharam ou precisavam de OCR.
- **[Repetir tarefa concluída](#resume-a-season-or-retry-selected-files)** · Inicie uma tradução separada com as configurações de saída originais da tarefa.
- **[Recuperar após falha ao salvar](#when-a-job-goes-wrong)** · Se falhar ao salvar um arquivo individual, confira o episódio e a faixa da cópia recuperada antes de salvar sem traduzir de novo.

**Relatórios, agentes e automação**

- **[Relatórios por legenda e tarefa](#job-history-reports-and-benchmarks)** · Exporte tempos, original, tradução e gravidade dos alertas por legenda em CSV ou salve um resumo JSON com caminhos e idiomas.
- **[Relatórios de pasta](#job-history-reports-and-benchmarks)** · Filtre o relatório HTML por status ou abra o CSV de tarefas incluído para comparar arquivos.
- **[Pastas de relatórios e progresso](#job-history-reports-and-benchmarks)** · Escolha locais separados para relatórios e arquivos de progresso e mantenha traduções junto aos originais.
- **[Terminal e scripts](#use-subnyx-with-an-ai-agent)** · Use opções numeradas para um arquivo ou faixa de vídeo ou automatize traduções repetíveis em várias pastas com a CLI.
- **[Automação JSON e MCP](#use-subnyx-with-an-ai-agent)** · Um agente pode inspecionar arquivos, estimar custos, iniciar tarefas, acompanhar o progresso e obter relatórios por comandos estruturados ou 23 ferramentas MCP.
- **[Acompanhamento automático](#reconnect-to-an-automated-job)** · Reutilize a chave de envio para uma solicitação inicial idêntica e reconecte pelo ID da tarefa se a conexão cair.
- **[Prévia das edições do agente](#reconnect-to-an-automated-job)** · Confira as correspondências e use o ID de prévia recebido para aplicar a alteração a outro arquivo.
- **[Avaliar correções](#job-history-reports-and-benchmarks)** · Compare resultados com seus registros de correções pela CLI de avaliação e reutilize avaliações em cache.

**Interface, instalação e suporte**

- **[Interface em dez idiomas](#more-help)** · Mude o idioma sem alterar as configurações da tradução. Árabe e persa têm layout da direita para a esquerda.
- **[Navegação pelo teclado](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Pule para o conteúdo principal, percorra controles pelo teclado e leia um resumo dos erros em texto.
- **[Busca na ajuda](#more-help)** · Localize um recurso na Ajuda e acesse o controle quando disponível.
- **[Instalação e reparo no Windows](#install)** · Instale Python, ferramentas de mídia e OCR em inglês juntos. Execute o instalador novamente para reparar ou desinstalar o SubNyx mantendo por padrão preferências e histórico.
- **[Dependências](#settings-tools-and-support)** · Identifique ferramentas ausentes como FFmpeg ou MKVToolNix, instale quando possível ou consulte os comandos do sistema.
- **[Preparar OCR offline](#settings-tools-and-support)** · Baixe arquivos de idioma verificados antes de desconectar. Gerencie a instalação do OCR do Windows separadamente.
- **[Transferir preferências](#settings-tools-and-support)** · Ajuste uma única tarefa ou leve preferências a outro computador em JSON sem transferir nem substituir chaves salvas.
- **[Recuperar configurações](#settings-tools-and-support)** · O SubNyx pode atualizar configurações antigas e restaurar um backup válido se o arquivo atual ficar ilegível.
- **[Espaço e histórico](#settings-tools-and-support)** · Confira o uso do disco, limpe caches disponíveis para remoção, logs antigos e temporários e reduza o histórico sem excluir legendas concluídas.
- **[Diagnóstico sem enviar falas](#trace-a-failed-job)** · Localize eventos nos logs locais com o ID de suporte. Confira a prévia do ZIP de suporte que exclui texto das legendas e chaves.

</details>

[Veja a Revisão ao vivo em ação](#live-review) · [Referência de recursos e comandos](FEATURES.md) · [Guia para agentes de IA](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Revisão ao vivo

**Assista à cena e corrija uma fala na hora.** Ative **Rolagem automática** para acompanhar a fala atual durante a reprodução. Clique em uma linha para ir até aquele momento e pausar. Compare o original com a tradução e selecione **Aplicar edição** para ver o resultado na hora. **Salvar legenda** cria uma cópia separada.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Baixar o vídeo da Revisão ao vivo (MP4, 14,8 segundos)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Reprodução, edição e recuperação](#video-playback-and-track-matching)

**Experimente a cena de Beacon.** Abra [Beacon.mp4](../examples/beacon/Beacon.mp4), escolha [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) para editar e [Beacon.en.srt](../examples/beacon/Beacon.en.srt) para comparar. Edite a legenda 2 e salve uma cópia. Para comparar a posição do letreiro, reproduza a cena com [Beacon.en.ass](../examples/beacon/Beacon.en.ass) e depois com [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Revisão ao vivo.** Este trecho curto mostra a faixa em inglês ao lado de uma tradução editável em português do Brasil.

![Ran no vídeo, fala em inglês, tradução em português do Brasil e linha selecionada](../assets/nyx/live-review-pt-BR.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## Como uma legenda é traduzida

No episódio 1223 de *Detective Conan*, Ran percebe que esqueceu o celular no quarto. Acompanhe a legenda **312** desde a faixa em inglês até o arquivo salvo em português do Brasil. **“Ah, não! Esqueci meu celular no quarto!”**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-pt-BR-mobile.png"><img src="../assets/nyx/cue-timeline-pt-BR.png" width="1400" alt="Legenda 312. Ran diz “Oh, no! I left my phone in the room!”. A tradução “Ah, não! Esqueci meu celular no quarto!” mantém os 3,75 segundos originais e o estilo DCMain."></picture></p>

O agente recebe a fala de Ran, a identificação de quem fala e o ID `312`. O SubNyx usa esse ID para recolocar a tradução em português no mesmo evento, com os tempos e o estilo `DCMain` originais. Com **Inteligente**, a solicitação pode incluir falas próximas. Algumas legendas exigem marcadores de formatação protegidos.

<details>
<summary>Ver como a solicitação representa esta fala</summary>

O SubNyx 0.22.0 preparou esta parte da solicitação localmente. A solicitação completa também inclui instruções. Neste exemplo, o agente Codex forneceu a tradução pelo SubNyx. [Conteúdo da solicitação](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Acompanhar o fluxo completo e inspecionar o evento ASS</strong></summary>

![O SubNyx lê as legendas, separa as falas, traduz em lotes, verifica as respostas, reconstrói o arquivo e abre para revisão](../assets/nyx/workflow-pt-BR.png)

![A fala de Ran “Oh, no! I left my phone in the room!” vira “Ah, não! Esqueci meu celular no quarto!” com os mesmos tempos e estilo ASS.](../assets/nyx/parse-pt-BR.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### Como traduzir legendas ASS de anime sem mover os letreiros?

Abra o arquivo ASS ou selecione a faixa ASS do vídeo. O SubNyx traduz o texto e salva um ASS com tempos, estilos e posições originais. Em **00:42.60** do episódio 1223 de *Detective Conan*, três textos ficam sobre a carta enquanto a fala de Ran aparece embaixo.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-pt-BR-mobile.png"><img src="../assets/nyx/sign-comparison-pt-BR.png" width="1400" alt="Faixas em inglês e português no mesmo quadro. ATTORNEY e ADVOGADO aparecem ao lado do texto japonês. O nome traduzido mantém a inclinação abaixo da assinatura."></picture></p>

Compare **ATTORNEY** e **ADVOGADO**. As duas palavras terminam no mesmo ponto ao lado do texto japonês. O nome abaixo da assinatura mantém a cor azul e a inclinação. O SubNyx preserva a posição e o estilo de cada letreiro independentemente das falas.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Como o SubNyx protege a formatação das legendas

O SubNyx mantém a estrutura do arquivo no computador. Uma faixa WebVTT, por exemplo, pode conter IDs de legendas, tags de voz, estilos e notas. O tradutor trabalha com as falas. Se uma tag ou quebra de linha precisar acompanhar uma frase, o SubNyx pode usar um marcador e conferir onde ele aparece na resposta. A falta de um marcador indica um problema de formatação mesmo que o texto esteja bom.

Um desenho ASS pode conter coordenadas no lugar de palavras. O SubNyx preserva o desenho e avisa sobre eventos mistos que podem conter falas sem tradução. Confira o resultado em um player com as fontes previstas.

<a name="italics-and-other-inline-styles"></a>

### Itálico e outros estilos no texto

Em **Configurações avançadas → Estilo e redação**, **Remover** é o padrão para todos os idiomas em instalações novas. Remove negrito, itálico, sublinhado e tachado nas falas quando é seguro. **Manter** conserva o tratamento da formatação. **Automático** considera a escrita de destino e quebras arriscadas no meio das palavras. Essas opções independem da qualidade e do contexto inteligente. O estilo base ainda pode ter itálico e os efeitos complexos continuam protegidos.

<a name="names-text-direction-and-credits"></a>

### Nomes, direção do texto e créditos

Em **Estilo e redação**, escolha como exibir os nomes dos personagens. Peça a um modelo compatível para usar parênteses ou aspas, formate localmente só nomes aprovados ou desative os delimitadores. Para legendas da direita para a esquerda, confira a direção automática ASS e a pontuação em um player. Traduções novas começam com `Translated by SubNyx` por três segundos. Adicione um colaborador à tarefa para exibir o nome abaixo na mesma legenda. Por exemplo, `--translator-note-text "Alex"` adiciona `Contributor — Alex`. Só uma tradução direta pela CLI com `--translator-note off` oculta o crédito visível nessa execução.

ASS, SSA e WebVTT também trazem um identificador do SubNyx em um comentário. SRT usa legendas temporizadas comuns. Um editor ou uma conversão de formato pode remover a atribuição. Rótulos personalizados antigos e configurações salvas que ocultavam o crédito não afetam mais as novas exportações.

Em ASS/SSA, só o novo crédito inicial usa 70% do tamanho da fonte do estilo `Default`. Os estilos compartilhados ficam intactos. Em WebVTT, o crédito aparece com 70% do tamanho normal em players que aceitam estilos por legenda. O estilo do crédito SRT não muda.

<a name="how-smart-context-works"></a>

## Como funciona o contexto inteligente

Abra **Configurações avançadas → Contexto e memória → Contexto visto pelo tradutor**. No episódio 15 de *Let This Grieving Soul Retire!*, Krai diz “Não sabia que os coelhos de areia podiam crescer tanto”. Aparecem dois eventos `Top` antes de Sitri responder “Bem, eles são monstros”. Para entender a que “eles” se refere, ajuda ver a fala de três legendas antes, mesmo que a resposta abra outro lote.

| Opção | O que pode acompanhar o lote | Máximo de lotes simultâneos por arquivo |
| --- | --- | ---: |
| **Nenhum** | Sem falas próximas ou histórico automáticos. Notas explícitas, termos do glossário e dicas sobre quem fala ainda podem ser usados. | 4 |
| **Falas próximas** | Diálogo original até três legendas antes e depois com identificação de quem fala quando disponível. Útil para conversas curtas. | 2 |
| **Inteligente** | Falas próximas e pares recentes de originais e traduções aceitas na primeira passagem deste arquivo. | 1 |
| **Completo** | Inteligente com mais falas originais se houver espaço. Experimente quando a resposta retomar algo dito várias linhas antes. | 1 |

Os ajustes do provedor e da tarefa podem reduzir esses limites. Gratuito envia só as falas. O DeepL tem uma opção separada de falas próximas para o diálogo original adjacente. Nenhum deles usa o histórico inteligente ou instruções de personagens.

**Como o modo Inteligente monta a solicitação.** O primeiro lote não tem traduções anteriores. Ao aceitar lotes em ordem, o SubNyx guarda pares recentes e prioriza a última ocorrência de uma fala repetida. São rascunhos que podem precisar de correção humana.

1. O SubNyx inclui primeiro os termos aprovados correspondentes e depois considera estilo, título e notas. Coloque os fatos essenciais no início de **Notas para o tradutor** ou de um arquivo de texto. Notas longas podem ser cortadas. Se só os termos já excederem o limite, aumente **Limite de tamanho do contexto** ou reduza o lote.
2. O SubNyx reserva espaço para o par mais recente que couber e acrescenta legendas originais próximas, começando pela mais perto. Com **200 tokens ou menos**, uma legenda próxima tem prioridade se couber.
3. Se ativar os resumos, até três dos mais recentes têm prioridade sobre pares antigos. Completo tenta incluir mais uma rodada de diálogo original antes dos pares antigos e amplia o contexto com o espaço restante.

O contexto começa com **800 tokens estimados por solicitação** e aceita de 100 a 20.000. Um limite alto pode repetir muito texto em cada solicitação. Confira **O que é enviado → Detalhes da transferência** antes de começar, sobretudo se ativou título, gênero e enredo de um arquivo `.nfo` junto ao vídeo.

O relatório de uso do contexto mostra quanto diálogo coube e quais pares recentes ficaram de fora. Consulte antes de aumentar o limite.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Conte ao tradutor a história por trás das falas

Na primeira cena, alguém chama outro personagem de “Capitão”. Talvez não haja falas anteriores que expliquem quem é. Em **Traduzir → Configurações avançadas → Contexto e memória**, digite **One Piece** em **Nome da série ou filme**. Em **Notas para o tradutor**, você pode escrever o seguinte.

> Luffy lidera os Piratas do Chapéu de Palha. Quando a tripulação o chama de “Capitão”, refere-se ao posto dele a bordo. Mantenha os nomes dos tripulantes consistentes.

Você fornece esses dados. Digitar apenas o título não baixa uma sinopse. Escreva as notas, carregue um arquivo de texto ou Markdown ou salve o contexto recorrente em **Contexto do projeto**. Coloque o essencial primeiro. Um modelo compatível pode usar essas informações desde o primeiro lote mesmo com o histórico automático de diálogos desativado.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Ler a sinopse de um arquivo de mídia local

Se o Kodi ou o Jellyfin já salvou um arquivo `.nfo` junto ao vídeo, ative **Ler título, gênero e enredo** para usá-lo. A opção vem desativada. O SubNyx lê o arquivo localmente e pode enviar os dados selecionados ao serviço de tradução como contexto. Confira **O que é enviado → Detalhes da transferência** antes de começar.

<a name="carry-the-story-across-batches"></a>

### Manter a continuidade da história entre lotes

Com **Inteligente** ou **Completo**, ative **Resumo progressivo da história** para um modelo compatível devolver um breve resumo junto com o lote traduzido. Ao longo do episódio, o SubNyx pode incluir até três resumos recentes se houver espaço. Eles são gerados durante a tradução e consomem mais tokens. Um resumo errado pode influenciar falas posteriores. Registre fatos confirmados nas notas.

<a name="keep-a-series-consistent"></a>

## Manter a consistência de uma série

Em **Projetos**, crie um projeto ou abra uma pasta `.nyx-project`. Defina idiomas, padrões e contexto compartilhado e escolha **Usar na área de trabalho**. Você pode ajustar a tarefa atual sem alterar os padrões do projeto.

<a name="manage-and-recover-a-project"></a>

### Gerenciar e recuperar um projeto

Duplique o projeto antes de testar outros padrões. Arquive os concluídos para removê-los dos trabalhos ativos. Se um projeto não abrir, use **Project Doctor** para verificar arquivos e bancos de dados. Um backup válido pode restaurar configurações, personagens ou glossários danificados. Guarde um backup separado antes de mover o projeto.

<a name="cast-lists-and-speaker-labels"></a>

### Listas de personagens e identificação de quem fala

Em **Nomes e personagens → Lista de personagens do projeto**, informe nomes e apelidos ou carregue um JSON de personagens. Use `unknown` em caso de dúvida. **Visualizar alterações** mostra inclusões e exclusões. **Aplicar a este projeto** substitui a lista salva. Para um arquivo só, use **Contexto e memória → Lista de personagens** ou carregue um JSON ou CSV ali.

![Contexto inteligente, título da série e três personagens inseridos à mão para o episódio 15](../assets/nyx/context-pt-BR.png)

*Inserimos Krai, Tino e Liz manualmente neste arquivo. Deixe dados incertos como desconhecidos.*

O SubNyx lê nomes de quem fala em ASS e WebVTT. Em SRT, informe só nomes confirmados em **Falantes conhecidos neste SRT**. O SubNyx pode separar da fala uma identificação inicial confirmada. Na cena do celular, `RAN` indica quem falou. Identificar quem ouviu exige outras pistas. Deixe o campo SRT em branco para manter as identificações nas falas.

Em [idiomas de destino compatíveis](PROJECT_CAST.md), uma correspondência na lista pode indicar o gênero de quem fala ou de uma pessoa citada. Entradas desconhecidas não dão essa pista. A lista opcional da cena inclui personagens identificados que falam ou são citados no lote ou até duas legendas antes ou depois.

<a name="build-a-cast-list-from-subtitles"></a>

### Montar a lista de personagens pelas legendas

Comece com um rascunho local de nomes recorrentes com inicial maiúscula. Confira cada candidato e reúna os apelidos da mesma pessoa. O gênero começa como desconhecido. Se pedir sugestões de IA, defina antes um limite de gastos e confira quais trechos das legendas podem sair do computador. Verifique as propostas e visualize as alterações antes de substituir a lista do projeto.

<a name="who-speaks-and-who-is-listening"></a>

### Quem fala e quem ouve

Duas linhas iniciadas por traço na mesma legenda podem representar duas pessoas. O SubNyx pode informar a um modelo compatível quantas falas detectou. Em alguns diálogos do inglês para o árabe, uma forma de tratamento seguida de mudança de interlocutor também dá pistas sobre quem ouve. Só a correspondência na lista não identifica o destinatário.

<a name="glossary-series-memory-and-translation-memory"></a>

### Glossário, memória da série e memória de tradução

Ao importar uma memória de tradução, confira o projeto e os pares de idiomas na prévia. Um arquivo de duas colunas usa o idioma de origem e o único destino do projeto. Para vários destinos, preencha a coluna `target_language` em cada linha.

- **Termos → Glossário → Adicionar entrada**. Informe original, tradução preferida e par de idiomas. Marque **Aprovado** e salve. As correspondências orientam o modelo e as verificações. Você pode [limitar uma entrada a um intervalo de legendas](SOURCE_EVIDENCE.md) se valer só para uma cena.
- **Sugestões de glossário após a tarefa**. **Neste computador** busca termos recorrentes localmente. **Com IA** adiciona uma solicitação de análise por destino. Modelos compatíveis também podem propor termos nos lotes usando tokens extras de saída. Revise as propostas antes de aprovar.
- **Conferir a grafia em contexto**. Abra original e tradução em **Revisão ao vivo → Apenas texto**. Se houver vários glossários, escolha o correspondente. Confira exemplos e códigos de idioma, edite e aprove a grafia ou rejeite a proposta. Selecione esse glossário em uma tarefa futura. A aprovação mantém as legendas atuais intactas.
- **Memória de tradução**. Aprove uma tradução completa para reutilizar quando coincidirem original normalizado, par de idiomas e contexto próximo. Uma entrada sem contexto fica como sugestão. Para tarefas separadas de uma temporada, ative **Memória da série** e use o mesmo título para compartilhar localmente personagens, termos aprovados e memória. As traduções do glossário são específicas de cada par de idiomas.

<a name="choose-where-a-term-applies"></a>

### Escolher onde um termo se aplica

Uma palavra pode ser nome próprio em uma cena e substantivo comum na seguinte. Limite a tradução ao intervalo correspondente no JSON do glossário. Para variantes regionais, confira também o par de idiomas. Revise os apelidos antes de aprovar entradas com a mesma grafia.

Na terminologia do projeto, visualize importações CSV, JSON ou TMX e decida quais conflitos ignorar ou substituir. Só é possível mesclar entradas compatíveis do glossário sem apelidos. A primeira tradução selecionada prevalece, então confira a ordem.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Reaproveitar uma fala ou comparar frases parecidas

Uma resposta curta pode ter sentidos diferentes em duas cenas. A reutilização automática exige uma entrada aprovada e coincidência de original normalizado, par de idiomas e contexto próximo. Na mesma cena, o SubNyx também pode evitar traduzir uma conversa idêntica duas vezes se as pistas relevantes coincidirem.

Em uma correspondência parcial, confira números, maiúsculas e negação antes de copiar. Um índice agiliza buscas em memórias SQLite locais grandes. Se mudar o original ou os idiomas de uma entrada salva, ela servirá apenas como sugestão.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### Como manter os nomes dos personagens consistentes durante a temporada?

Use o mesmo nome de série em todos os episódios e ative **Memória da série**. Adicione os personagens à lista. Na versão 0.22.0, as sugestões de glossário aguardam sua revisão ao fim de cada tarefa. Aprove as grafias que preferir e selecione esse glossário para o próximo episódio.

Veja a prévia das mudanças de personagens e importe ou exporte termos aprovados por par de idiomas. Para termos antigos sem indicação de idioma, escolha o par antes de copiar. As aprovações existentes são mantidas. A memória escolhida para uma tarefa prevalece sobre a da série e as entradas correspondentes do glossário da tarefa têm prioridade sobre os termos compartilhados.

<a name="check-a-season-for-inconsistencies"></a>

### Detectar inconsistências na temporada

Use a análise local de termos da temporada para reunir nomes recorrentes e aprovar as grafias. Após traduzir, execute a auditoria de consistência do projeto para encontrar termos omitidos ou falas sem tradução. Leia as falas próximas antes de aplicar correções a cópias separadas.

Filtre por arquivo ou texto. Se duas grafias forem intencionais, registre uma variante aceita ou descarte o alerta. Se houver erro, confira a legenda sinalizada. O SubNyx verifica os arquivos auditados antes de salvar uma cópia corrigida.

<a name="fast-balanced-refined-and-best-quality"></a>

## Rápida, Equilibrada, Refinada e Qualidade máxima

Para um episódio, comece com **Traduzir → Qualidade → Equilibrada**. Se precisar de um rascunho para detectar falas omitidas após o OCR, experimente **Rápida**. Os perfis mudam como o SubNyx agrupa falas, o que um tradutor de IA compatível vê e como o rascunho é verificado.

| Perfil | Tokens por lote¹ | Contexto | Verificações locais | Quando usar |
| --- | ---: | --- | --- | --- |
| **Rápida** | 1.500 | Nenhum | Flexível | Primeira leitura de um arquivo longo. Lotes grandes podem reduzir solicitações e instruções repetidas. |
| **Equilibrada** | 900 | Inteligente | Normal | Diálogo cotidiano. Uma resposta no início do lote pode levar em conta a pergunta anterior. |
| **Refinada** | 600 | Inteligente | Profissional | Revisão mais cuidadosa antes de editar. O SubNyx pode pedir mudanças nas legendas sinalizadas e manter automaticamente as que passarem nas verificações. Lotes menores e novas tentativas podem custar mais. |
| **Qualidade máxima (experimental)** | 600 | Inteligente | Profissional | Para avaliar uma segunda opinião. Após Refinada, o SubNyx salva as legendas e envia originais e rascunhos selecionados de maior risco a um revisor do OpenRouter. |

¹ Orçamento aproximado para falas. Instruções, contexto e respostas também contam. A tabela mostra os padrões para modelos que aceitam instruções. Confira os valores reais ao usar um projeto ou configurações salvas.

**Quanto o revisor deve ler?** Qualidade máxima inclui todas as legendas elegíveis se o SubNyx não identificar o idioma de origem. **Verificações de qualidade → Revisão completa** também seleciona todas. Com Qualidade máxima, você recebe uma única revisão aprofundada do conjunto. Com os outros perfis, uma revisão padrão. Ambas as opções exigem chave do OpenRouter e podem gerar cobranças mesmo com tradutor local. Escolha um modelo revisor ou deixe em branco para usar o configurado. Abra **Revisão** para aceitar ou rejeitar sugestões e salvar uma cópia separada. Mesmo uma revisão extra pode deixar passar uma troca de interlocutor ou uma piada.

![Do inglês para o português do Brasil · OpenRouter · Equilibrada](../assets/nyx/quality-pt-BR.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Tamanho do lote, limites de cena e velocidade

Em **Configurações avançadas**, altere separadamente o tamanho do lote, o contexto e o rigor das verificações. Trocar de perfil preserva os ajustes editados.

- **Tradutor, velocidade e custo** → **Lotes**. **Por cena** divide nas pausas que você escolher. Em entrevistas com pausas longas entre respostas curtas, experimente **Compactado** para reunir mais falas mantendo divisões nos grandes intervalos. **Tamanho fixo** ignora pausas. Os três mantêm os tempos originais. Compare o plano de lotes e a estimativa de custo antes de começar. Novas tentativas, reparos e idiomas extras podem aumentar o total.
- **Verificações de qualidade**. Escolha **Limites personalizados** em **Regras de velocidade de leitura** para sinalizar linhas acima dos limites de caracteres ou velocidade. Verificações locais não consomem tokens do provedor. Para revisões seletivas, você também pode limitar as verificações de legendas ou autorizar outro revisor. O limite vale só para revisões seletivas.

Ajuste os lotes simultâneos e a espera entre solicitações separadamente do número de arquivos em andamento. Inteligente e Completo processam lotes em ordem dentro de cada arquivo para aproveitar traduções anteriores.

<a name="limit-the-complete-request"></a>

### Limitar a solicitação inteira

Configure `--request-token-limit` para incluir instruções, contexto, diálogo, espaço para resposta e margem de segurança. Compare o plano de lotes resultante antes de traduzir. O limite de tokens por solicitação não limita a cobrança pelo episódio.

<a name="tone-formality-and-arabic-agreement"></a>

### Tom, formalidade e concordância em árabe

**Estilo e redação**. Escolha Natural, Formal, Anime ou Literal para orientar a redação. Do inglês para o árabe com tradutores de IA compatíveis, **Padrão** usa o contexto, **Verificação inteligente** pode pedir ao modelo que confira concordâncias duvidosas e **Rigoroso** acrescenta instruções por legenda e usa o masculino por padrão se o gênero da pessoa continuar indefinido. Rigoroso pode adicionar muitos tokens de entrada.

<a name="check-the-translation-before-delivery"></a>

## Conferir a tradução antes da entrega

Comece por textos ausentes e marcações corrompidas. Depois filtre por velocidade de leitura e linhas longas. Por fim, leia legendas consecutivas. Uma fala pode passar em todas as verificações estruturais e ainda se dirigir à pessoa errada.

- **Legibilidade** mede caracteres por segundo (CPS), caracteres por linha (CPL) e número de linhas. Ajuste os limites ao público. Uma linha longa pode precisar de uma quebra melhor ou de menos palavras.
- **Consistência** ajuda a encontrar nomes escritos de várias formas entre episódios. Confira quem fala, o glossário aprovado e o contexto antes de substituir texto em várias linhas.
- **Segundas opiniões** podem apontar um rascunho fraco ou propor uma correção que altere o sentido. Compare ambos com o original, aceite ou rejeite sugestões e salve suas decisões.
- **Entrega** pode incluir legendas traduzidas, cópia bilíngue e relatórios de revisão. Use o CSV por legenda para localizar alertas, HTML para leitura e JSON para automação. Trate relatórios com texto das legendas como privados.

Defina limites separados de comprimento da linha, velocidade de leitura e duração. Confira alertas de números alterados, trechos sem tradução e falas perdidas. Quando possível, a redistribuição pode mover a quebra entre palavras sem mudar os tempos.

<a name="check-arabic-dialogue-in-context"></a>

### Conferir diálogos em árabe no contexto

Ao traduzir do inglês para o árabe, confira quem fala e a conversa anterior antes de julgar um título, gênero ou dual. Um alerta de nome ausente pede que você leia a fala. O rascunho fica intacto.

As verificações opcionais **Netflix Arabic** se baseiam no guia público Arabic Timed Text Style Guide. Geram alertas sobre linhas longas, pontuação e identificação de falantes nos diálogos. Se ativar o encurtamento, ele pode solicitar uma versão mais concisa de uma linha longa. Confira o sentido mesmo que passe nas verificações de nomes, números, negação e tratamento.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Escolher revisor ou conferir um rascunho existente

Para revisões seletivas, escolha um revisor e limite quantas legendas ele pode conferir. Um revisor separado pode receber original e rascunho. Para uma tradução existente, compare os dois arquivos na revisão e selecione falas sinalizadas, um intervalo ou o arquivo inteiro. Confira o destino, o limite de solicitações e os tokens estimados antes de autorizar a revisão online. Aceite ou rejeite cada sugestão.

Em rascunhos existentes, o consumo da revisão pode se acumular entre sessões. Confira as solicitações restantes e o orçamento estimado de tokens. Consulte o consumo anterior ou confira novamente uma resposta salva sem outra solicitação paga.

<a name="decide-which-suggestions-to-keep"></a>

### Decidir quais sugestões manter

Se o revisor mover palavras entre legendas vizinhas, aceitar metade da correção pode repetir ou omitir uma frase. Revise as mudanças vinculadas em conjunto. Pause a cena para comparar rascunho, sugestão e motivo. Você pode deixar falas duvidosas para depois, reabrir os mesmos arquivos e salvar as alterações aceitas em um novo arquivo de legendas.

Para consultar seu agente, copie até dez falas originais com suas traduções. Confira para onde está enviando. Cole a resposta JSON no SubNyx para validação antes de decidir o que manter.

<a name="video-playback-and-track-matching"></a>

### Reprodução de vídeo e alinhamento de faixas

Escolha faixas embutidas ou legendas correspondentes junto ao vídeo ou use **Adicionar legenda** para abrir outro arquivo. Se uma faixa dividir uma frase em duas, a numeração pode se afastar da outra. O SubNyx alinha pelos tempos. Um traço indica que não há correspondência confiável. Confira a faixa e os tempos antes de editar.

Se o navegador precisar, o SubNyx pode preparar localmente uma cópia temporária para reprodução. ASS e SSA usam libass para exibir texto estilizado. A falta de fontes pode mudar a aparência. Linhas SRT e WebVTT sobrepostas aparecem empilhadas em texto simples.

<a name="follow-playback-or-jump-to-a-line"></a>

### Acompanhar a reprodução ou pular para uma fala

Com **Rolagem automática**, a lista acompanha o vídeo e mantém a legenda atual visível. Clique em qualquer lado de uma linha para ir até aquele ponto e pausar. Editar, buscar ou rolar suspende o acompanhamento para manter a linha parada. Reative para seguir o vídeo.

<a name="apply-an-edit-and-save-a-copy"></a>

### Aplicar uma edição e salvar uma cópia

Corrija a tradução e clique em **Aplicar edição**. O player mostra a mudança na hora e o SubNyx guarda um rascunho local de recuperação. Repita a fala ou use **Desfazer** e **Refazer**. Escolha **Salvar legenda** para criar um arquivo `.reviewed` separado ou **Salvar todas as editadas** para várias faixas. A legenda original e o vídeo ficam intactos.

<a name="recover-a-review-draft"></a>

### Recuperar um rascunho de revisão

Reabra o mesmo vídeo e a mesma faixa. Se houver vários rascunhos locais correspondentes, confira qual versão quer restaurar. Compare as falas sinalizadas de um rascunho antigo com o original atual antes de confirmar. As mudanças ficam no rascunho até você salvar uma cópia revisada.

<a name="review-two-files-without-video"></a>

### Revisar dois arquivos sem vídeo

Abra **Apenas texto**, carregue o original e a tradução e filtre por alerta ou pesquise nos dois lados. Expanda uma linha para ver falas próximas, interlocutores e termos aprovados. Também é possível inspecionar tags de posição ASS ou anotações ruby. Após editar tags, confira como a linha aparece. [Controles e atalhos de revisão](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Corrigir texto repetido e conferir a ortografia

Em **Apenas texto**, escolha legendas selecionadas, resultados filtrados ou todas. Informe uma substituição ou carregue um perfil JSON. As regras são aplicadas de cima para baixo. Selecione **Visualizar alterações**, confira as correspondências e use **Aplicar prévia**. Desfaça o grupo todo se necessário. Salve as regras em um perfil para outros episódios.

Confira a ortografia localmente em até 100 legendas por vez. O inglês americano está incluído. Para outros idiomas, selecione um arquivo Hunspell `.aff` ao lado do `.dic` correspondente e confirme o idioma. Carregue um glossário aprovado e informe o ID de uma legenda original para buscar possíveis formas das palavras.

<a name="start-with-a-file-or-a-season"></a>

## Começar com um arquivo ou uma temporada

1. Em **Traduzir**, escolha **Arquivo de legenda**, **Legenda dentro de um vídeo** ou **Pasta de arquivos**. Selecione a origem e clique em **Verificar**. Para um episódio, confira se a faixa contém o diálogo completo. Uma faixa forçada pode ter só letreiros.
2. Defina os idiomas de origem e destino. Se uma faixa estiver rotulada incorretamente, selecione-a explicitamente. Para legendas em imagem, confira primeiro o OCR local e os dados de idioma. Um nome lido errado pode chegar a todas as etapas seguintes.
3. Escolha tradutor e perfil de qualidade. Confira o plano de lotes e os dados que podem sair do computador. Para planejar, marque **Apenas estimar o custo, sem traduzir**. Para traduzir, desmarque a opção e comece após conferir destino e custo.
4. Para uma temporada, confira arquivos selecionados, legendas existentes e motivos para pular episódios. Tarefas de pasta sempre preservam arquivos existentes. Escolha **Traduzir tudo** para criar novas cópias. Acompanhe cada episódio em **Tarefas**. Depois abra o caminho indicado pelo SubNyx, sobretudo se foi necessária uma cópia numerada.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Escolher uma faixa e ler legendas em imagem

Defina **De** antes de escolher a faixa do vídeo. **Automático** procura primeiro um rótulo de idioma correspondente e depois considera faixas sem rótulo. Escolha o número da faixa se o rótulo estiver errado. Para texto ilegível, compare as amostras locais de codificação antes de traduzir.

Para PGS ou SUP, escolha o idioma visível nas imagens. Em **Revisão ao vivo → Com vídeo**, selecione a faixa de imagem e clique em **Executar OCR**. Use **Próximo problema de OCR** e **Ver imagem original** para conferir palavras duvidosas. Preencha legendas vazias, salve o SRT corrigido e use como origem da tradução.

Para imagens difíceis, o SubNyx pode repetir a leitura com outros ajustes de contraste e layout. Escolha o idioma na tela e, para chinês, a escrita correta. Reutilize os resultados do OCR em outra tradução ou use o SRT corrigido para evitar repetir um erro de reconhecimento.

<a name="folder-filters-and-multilingual-output"></a>

### Filtros de pasta e saída multilíngue

Escolha se deseja incluir subpastas e quando pular traduções existentes. Após a análise, filtre por status para ver por que o SubNyx pulou um episódio. Ocultar um arquivo marcado mantém a seleção. Volte a **Todos os estados** para conferir a seleção completa.

Defina **Arquivos por vez** entre 1 e 4. OCR, memória compartilhada e alguns provedores exigem processamento sequencial. Digite códigos como `fr, ja` em **Mais idiomas de destino**. Cada idioma acrescenta uma etapa de tradução e um arquivo separado. Em **Estilo e redação**, mostre o original acima de cada tradução sem solicitações extras.

<a name="protect-existing-subtitles"></a>

### Proteger as legendas existentes

Normalmente o SubNyx salva as legendas em UTF-8 junto ao original com o idioma de destino no nome do arquivo. Legendas de texto preservam o formato. Legendas em imagem e faixas mov_text extraídas usam SRT. Em tarefas de pasta, procure uma cópia numerada se o nome previsto já existir. Confira o caminho de cada destino antes de abrir.

<a name="choose-a-translation-service"></a>

## Escolher um serviço de tradução

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### Posso traduzir um arquivo SRT para português do Brasil de graça ou offline?

Abra o SRT, escolha **Português (Brasil)** como idioma de destino e selecione um serviço. Alguns serviços de IA online cobram pelo uso.

- **Gratuito** envia as falas a um tradutor online sem chave de API.
- Para **traduzir offline**, instale um pacote Argos para seu par de idiomas ou use um modelo compatível com os dois idiomas via Ollama ou servidor local. Baixe antes o necessário. Use revisores e tradutores alternativos locais ou desative-os.

<a name="which-service-fits-your-project"></a>

### Qual serviço combina com seu projeto?

| Se você quer… | Escolha | Confira primeiro |
| --- | --- | --- |
| Traduzir rápido sem chave | Gratuito | As falas vão pela internet ao Google Tradutor por acesso não oficial e talvez ao MyMemory. Não aceita instruções. |
| Controlar o modelo e as instruções | OpenAI, OpenRouter, Gemini ou servidor compatível | Modelo, preço, hospedagem e serviços de reserva opcionais. |
| Uma API de tradução direta | DeepL, Google Cloud, Azure ou LibreTranslate | Par de idiomas aceito, plano da conta, limites e estado atual dos testes da rota. |
| Usar uma sessão de agente existente | Codex, Hermes ou Claude Code | Login, cota e dados que o serviço do agente pode receber. |
| Traduzir no computador | Par instalado no Argos ou servidor local de modelos | Confira o endereço do servidor e desative alternativas externas, análise por IA e revisão online. Instalar o modelo pode exigir internet. |

<a name="check-a-provider-before-translating"></a>

### Verificar o provedor antes de traduzir

Em **Provedores**, confira os idiomas aceitos e escolha o servidor e o modelo. Guarde a chave nesta sessão ou use o cofre de credenciais do sistema quando disponível. Uma chave salva, uma conexão bem-sucedida e um teste anterior de tradução indicam coisas diferentes. O teste opcional de três legendas envia uma amostra ao provedor e pode consumir cota.

No OpenRouter, confira a ordem dos servidores e se outros podem assumir. Em modelos compatíveis, aumentar o esforço de raciocínio pode elevar a espera e o consumo cobrado. Confira os preços novamente ao mudar de modelo.

<a name="compare-translators-and-choose-backups"></a>

### Comparar tradutores e escolher alternativas

Abra um projeto e escolha **Comparar tradutores**. Selecione uma legenda de texto, um idioma de destino e pelo menos dois provedores configurados. Confira a estimativa antes de confirmar. Cada provedor recebe as mesmas 3–20 legendas iniciais e pode cobrar pela amostra. Avalie os resultados e escolha o padrão do projeto.

Em **Tradutor, velocidade e custo**, liste os **Tradutores alternativos** separados por vírgulas. Uma alternativa pode receber as falas se o serviço principal falhar. **Roteamento do OpenRouter** controla quais servidores oferecem o mesmo modelo. Defina uma ordem ou priorize preços baixos ou respostas rápidas.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Estimar custos e ver quais dados saem do computador

**Uma estimativa real para 522 legendas.** Com inglês → árabe, OpenRouter, Equilibrada e Inteligente, o SubNyx estimou **35 lotes na primeira passagem** para o episódio 15 de *Let This Grieving Soul Retire!*. Como o preço não foi informado, o custo ficou desconhecido. A captura foi feita antes do envio. Mudar de modelo ou contexto, adicionar um destino ou tentar de novo pode alterar o total.

![Estimativa local de 35 lotes para 522 legendas. Preço desconhecido e opção de apenas estimar marcada.](../assets/nyx/estimate-pt-BR.png)

Abra **O que é enviado → Detalhes da transferência** para cada destino. O serviço configurado pode receber falas, IDs, marcadores de formatação, metadados selecionados e contexto relevante. A revisão pode enviar original e rascunho. O vídeo fica no computador. Depois compare o consumo registrado com a cobrança do provedor. [Disponibilidade e limites dos provedores](PROVIDER_STATUS.md)

Para preços personalizados, informe tarifas separadas por milhão de tokens de entrada e de saída. Após traduzir, compare o consumo registrado com a estimativa e a fatura do provedor. Sem dados de consumo, alguns custos podem ficar desconhecidos.

<a name="when-a-job-goes-wrong"></a>

## Quando uma tarefa dá errado

| O que aconteceu | O que o SubNyx faz | O que conferir depois |
| --- | --- | --- |
| As legendas foram salvas com a revisão incompleta | A tradução válida e as edições aceitas foram mantidas. A revisão opcional parou. | Abra o arquivo salvo. Se a resposta se perdeu, confira o consumo no provedor antes de pedir outra revisão. |
| Um arquivo concluído volta à fila da pasta | Textos curtos podem ser difíceis de identificar. A análise bilíngue também precisa conferir as falas originais e não verifica faixas embutidas ou legendas em imagem. | Confira o arquivo salvo e desmarque entradas concluídas antes de começar para evitar pagar duas vezes. |
| Falta uma tradução | Mantém respostas válidas quando possível e solicita os IDs ausentes. Pode dividir um lote com falha. | Confira legendas pendentes e novas tentativas. Repetir solicitações pode gerar cobranças. |
| Um serviço limitou as solicitações | As rotas compatíveis respeitam os tempos de espera e reduzem o paralelismo. | Confira a cota e os serviços de reserva antes de tentar de novo. Uma alternativa pode ser outro destinatário. |
| A conexão caiu após o envio | O provedor pode ter processado a solicitação. | Confira a atividade no provedor antes de reenviar. A falta de confirmação não garante ausência de cobrança. |
| Você parou no meio | Pontos de controle compatíveis mantêm o trabalho concluído por destino. | Retome com a mesma entrada e configuração. Preserve o progresso incompatível e confira os custos antes de recomeçar do zero. |
| Tradução concluída, mas destino indisponível | Uma tarefa com falha de arquivo único pode ter uma cópia de recuperação verificada. | Em **Tarefas**, use **Buscar cópias recuperadas** e **Salvar cópia recuperada** antes de **Tentar de novo**. Guarde os arquivos de recuperação se a verificação falhar. |
| Uma frase soa estranha | As verificações locais podem sinalizar ou deixar como está. | Compare original, OCR, falante, termos, rascunho e texto salvo. Corrija a frase na revisão. Altere dados reutilizáveis do projeto só se houver evidências. |

[Recuperação e reversão](ADVANCED_USAGE.md) · [Limitações conhecidas](../KNOWN_LIMITATIONS.md) · [Diagnóstico e suporte](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Quando uma resposta pula uma fala

Se faltar uma fala em um lote, as demais respostas mantêm seus IDs. O SubNyx pode manter respostas válidas, pedir os IDs ausentes e dividir uma solicitação com falha em grupos menores. Também verifica IDs inesperados, marcadores danificados e comentários indevidos do modelo. Procure texto original ainda sem tradução nas falas pendentes.

Confira a contagem de novas tentativas. Uma tentativa de rede repete a solicitação, uma de validação pede uma resposta utilizável e uma divisão cria solicitações menores. Todas podem afetar a cobrança.

<a name="resume-a-season-or-retry-selected-files"></a>

### Retomar uma temporada ou repetir arquivos selecionados

Após reiniciar, confira primeiro os arquivos concluídos e as cópias recuperadas. Para uma pasta interrompida, use o ID da execução anterior e mantenha as mesmas entradas e configurações. O SubNyx verifica o progresso salvo antes de continuar. Se poucos episódios falharam, selecione esses arquivos após resolver problemas como dados de OCR ausentes. Repetir uma tarefa concluída inicia outra tradução.

<a name="job-history-reports-and-benchmarks"></a>

### Histórico de tarefas, relatórios e avaliações

Durante a tradução, abra a tarefa para visualizar o rascunho e acompanhar cada arquivo. Você pode pausar, continuar ou parar a tarefa. Confira quais arquivos terminaram antes de repetir só os que falharam.

Com uma entrada, a porcentagem conta legendas aceitas em todos os idiomas de destino. Novas tentativas não contam duas vezes. Ela fica abaixo de 100% durante as verificações de qualidade e o salvamento. Só chega a 100% com todas as saídas salvas e nenhuma legenda pendente. Tarefas de pasta mostram contagens de arquivos.

Se o navegador perder a conexão, escolha **Reconectar** para consultar a mesma tarefa. Se a resposta do envio não chegou, abra **Tarefas** e procure a original antes de tentar de novo. Descartar o alerta mantém a tarefa em execução no servidor se já começou. Reenviar o arquivo pode gerar cobrança dupla.

Busque em **Tarefas** por nome de arquivo ou filtre por status. Expanda uma tarefa para ver arquivos e custos. Antes de traduzir, escolha os relatórios CSV, JSON ou HTML disponíveis em **Arquivos de saída**. Em um projeto, **Comparar tradutores → Matriz de desempenho dos provedores** mostra solicitações, tokens e custos registrados por provedor. Pode haver cobrança mesmo com consumo desconhecido.

Para uma [avaliação privada](BENCHMARK.md) com registros de correções, execute `subnyx benchmark verify --data FOLDER` antes de comparar pontuações. A avaliação usa julgamentos em cache por padrão. Um valor positivo de `--max-usd` permite solicitações pagas ao OpenRouter.

<a name="install"></a>

## Instalação

[Novidades da versão 0.22.0](../CHANGELOG.md) · **Antes chamado Nyx AI Translator.** [Mudanças na versão 0.21.0](MIGRATION_V0.21.0.md).

Escolha `SubNyx-0.22.0-Public-Source.zip` em [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), compare o SHA-256 com `SHA256-DOWNLOADS.txt` nessa página e extraia em uma pasta com permissão de escrita. A instalação precisa de internet para baixar dependências. [Vai atualizar? Faça um backup primeiro.](#upgrade-an-existing-python-installation)

**Windows** · Clique duas vezes em `1 - Install SubNyx.cmd`. Ele instala as dependências e abre a interface web local. Depois use `2 - Open SubNyx Web GUI.cmd` ou `3 - Open SubNyx CLI Menu.cmd`. Veja o [guia rápido do Windows](../WINDOWS_QUICK_START.md).

**macOS e Linux** · Use CPython 3.11–3.13 com `venv`. No macOS com Homebrew, execute `brew install python@3.12` e use `python3.12` no lugar de `python3` nos comandos abaixo. No Debian com uma versão compatível do Python, instale `python3-venv`. Execute a partir da pasta extraída.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Para vídeo e faixas embutidas, adicione FFmpeg e FFprobe. MKVToolNix é opcional. Legendas em imagem PGS/SUP precisam de Tesseract e dos dados de idioma correspondentes para conversão em SRT por OCR local. A instalação completa do Windows inclui essas ferramentas e OCR em inglês. Consulte [ferramentas nativas](ADVANCED_USAGE.md#native-media-tools) e [limites por plataforma](../KNOWN_LIMITATIONS.md).

Para instalar como pacote Python, escolha `nyx_ai_translator-0.22.0-py3-none-any.whl` ou a distribuição de código-fonte `nyx_ai_translator-0.22.0.tar.gz`. Instale [o wheel local](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) em um ambiente virtual. Baixe o ZIP completo para obter os inicializadores do Windows.

<a name="upgrade-an-existing-python-installation"></a>

### Atualizar uma instalação Python existente

Os novos comandos `subnyx`, `subnyx-gui` e `subnyx-mcp` funcionam junto com `nyx-translator`, `nyx-translator-gui` e `nyx-translator-mcp`. Inicializadores, perfis, projetos e histórico são mantidos. Preserve o nome do pacote Python `nyx-ai-translator` e os nomes atuais das pastas.

**Vai voltar à versão 0.20.4?** O leitor antigo pode não reconhecer os novos créditos SRT, especialmente após trocar de computador. Mantenha a sobrescrita desativada, exclua da seleção os arquivos concluídos e confira a prévia do lote antes de enviar algo. Veja [migração e reversão](MIGRATION_V0.21.0.md) para evitar cobranças duplicadas.

Salve os rascunhos, feche o SubNyx e faça um backup privado do perfil, dos projetos, das legendas e do progresso. Guarde o instalador anterior. Siga o guia de [atualização, reparo e reversão](ADVANCED_USAGE.md#upgrade-an-existing-python-installation) e confira as preferências salvas antes de retomar. Consulte [migração de versões antigas](MIGRATION_V0.3.1.md) e [notas da versão](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Configurações, ferramentas e suporte

Em **Configurações**, salve padrões para tarefas futuras. Ajuste uma única tarefa em **Traduzir**. Para transferir preferências, exporte para um novo JSON. Ele inclui endereços de provedores e modelos, mas exclui chaves. Confira o espaço ocupado antes de limpar os caches disponíveis.

Abra **Ajuda → Ferramentas opcionais** para conferir as ferramentas de mídia e baixar idiomas de OCR antes de ficar offline. Em **Ajuda → Verificação do sistema**, execute o diagnóstico e confira o conteúdo previsto do ZIP de suporte. Escolha um destino e selecione **Exportar pacote de suporte**. O ZIP exclui o texto das legendas e as chaves.

<a name="trace-a-failed-job"></a>

### Investigar uma tarefa com falha

Copie o ID de suporte da tarefa com falha para localizar os eventos nos logs locais. Revise o pacote de suporte antes de compartilhar. Mantenha os relatórios de tradução separados, pois podem conter falas e caminhos de arquivos.

<a name="use-subnyx-with-an-ai-agent"></a>

## Usar o SubNyx com um agente de IA

Escolha se o agente gerencia a tarefa ou também traduz as falas. Com uma sessão autenticada do Claude Code, Codex ou Hermes como tradutor, o agente recebe lotes pequenos e devolve respostas por ID. O SubNyx valida as respostas e reconstrói as legendas. Valem a cota e a política de dados do serviço.

Entregue ao agente o **[guia de uso do SubNyx para agentes de IA](AGENT_INTEGRATION.md)**. Ele cobre a CLI para automação, opções JSON, as 23 ferramentas MCP, verificações de custo e privacidade, tarefas, recuperação e conferência de resultados. Um agente pode operar o SubNyx mesmo que outro serviço traduza as falas.

> Examine as faixas de legendas desta pasta. Estime o custo de traduzir as falas do inglês para o português do Brasil. Mostre quais episódios seriam pulados, quais serviços poderiam receber texto, as cobranças incertas e os arquivos de saída previstos. Pare antes de enviar falas ou iniciar a tradução.

Para o menu do terminal, execute `subnyx`. Para consultar os recursos em formato legível por máquina, use `subnyx agent capabilities`. Veja a [referência de comandos](../examples/COMMANDS.md), a [habilidade para agentes](../agent-skills/nyx-translate-subtitles/SKILL.md) e os [esquemas](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Reconectar a uma tarefa automatizada

Guarde a chave de envio e o ID da tarefa. Se a conexão cair, consulte a tarefa antes de reenviar algo. Reutilize a chave só para uma solicitação inicial idêntica. Para edições em massa, visualize as correspondências e use o ID da prévia recebido para aplicar a mudança combinada a uma cópia separada. [Comandos e exemplos para agentes](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Mais ajuda

A interface web reúne todas as ferramentas de uso cotidiano para traduzir, revisar e gerenciar projetos. Abra **Ajuda → Todos os recursos** para localizar um controle, ver quais comandos o oferecem e conhecer as verificações automáticas executadas em segundo plano. A interface está disponível em inglês, árabe, persa, indonésio, francês, vietnamita, português do Brasil, dinamarquês, espanhol e italiano. Os idiomas das legendas dependem do tradutor escolhido.

[Guia da interface web](WEB_GUI_GUIDE.md) · [Uso avançado](ADVANCED_USAGE.md) · [Notas da versão](../CHANGELOG.md) · [Segurança](../SECURITY.md) · [Licença MIT](../LICENSE) · [Avisos de terceiros](../THIRD_PARTY_NOTICES.md)
