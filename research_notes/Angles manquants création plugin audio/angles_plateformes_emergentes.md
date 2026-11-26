# Plateformes et écosystèmes émergents pour la création de plug-ins audio (angles manquants)

## Plugins audio basés sur l'IA/machine learning (2025-2026) : tendances, impact technique, acteurs

### Takeaway
L'IA audio en plug-in est passée d'un sujet de recherche à un marché commercial actif en 2025-2026 (séparation de sources, mastering, ampli-modeling neuronal), avec deux problèmes techniques récurrents pour un développeur indépendant : (1) faire tourner l'inférence en temps réel sans violer le thread audio, et (2) choisir un moteur d'inférence (ONNX Runtime, LibTorch, TensorFlow Lite, ou accélération GPU) adapté à la taille du modèle et à la plateforme cible. Aucune solution unique ne domine encore ; le choix dépend fortement du cas d'usage.

### Cited Findings
- Le framework open-source **anira** (papier de juin 2025) propose un moteur d'inférence C++ supportant ONNX Runtime, LibTorch et TensorFlow Lite comme backends interchangeables, et exécute l'inférence hors du thread audio pour éviter les violations temps réel — [arxiv.org](https://arxiv.org/pdf/2506.12665v1.pdf)
- Un papier DAFx26 (à paraître 2026) benchmark BNNSGraph, RTNeural, LibTorch, ONNX Runtime et anira sous contention CPU réaliste dans une DAW, sur Apple Silicon ; il note que ONNX Runtime ne montrait pas d'utilisation de l'AMX (Apple Matrix coprocessor) dans leurs tests — [DAFx26 paper 16](https://www.dafx.de/paper-archive/2026/papers/DAFx26_paper_16.pdf)
- Exemple concret d'intégration : un projet iPlug2 fait tourner un modèle LSTM de simulation d'ampli via ONNX Runtime, en utilisant des libs ONNX Runtime statiques personnalisées, élaguées pour ne contenir que les opérateurs nécessaires à ce modèle précis — ce qui permet de garder un binaire de plugin compact — [github.com/olilarkin/iPlug2OnnxRuntime](https://github.com/olilarkin/iPlug2OnnxRuntime)
- Le **Neutone SDK** est un framework open-source alternatif (basé PyTorch plutôt qu'ONNX) qui facilite le déploiement de modèles neuronaux audio en temps réel et hors-ligne — cité dans un papier arXiv 2025 — [arxiv.org](https://arxiv.org/html/2508.09126v1)
- Le **GPU Audio SDK** a été rendu public et gratuit le 20 mars 2025, ouvrant l'accès au traitement GPU à tous les développeurs ; il fournit tout le nécessaire pour construire un plugin VST3 sous Windows, et VST3/AUv2 sous macOS — [Sound on Sound](https://www.soundonsound.com/news/gpu-audios-sdk-released), [KVR Audio](https://www.kvraudio.com/news/gpu-audio-sdk-released---access-to-gpu-processing-open-to-all-63317)
- Le SDK GPU Audio comprend un exemple de plugin Neural Amp Modeler (NAM) avec inférence accélérée GPU : le gain en performance permet de faire tourner un nombre bien plus élevé d'instances simultanées en temps réel qu'en pur CPU — [rekkerd.org](https://rekkerd.org/gpu-audio-sdk-released-access-to-gpu-processing-open-to-all)
- GPU Audio a ensuite ajouté un module de séparation de sources en temps réel basé sur le modèle HS-TasNet, présenté à l'Audio Developer Conference 2025 à Bristol ; la division Pro Audio de GPU Audio a été rebaptisée "Soundcore" (date exacte non confirmée) — [Sound on Sound](https://www.soundonsound.com/news/gpu-audio-update-their-sdk)
- IRCAM a organisé un **RAVE Model Challenge** avec une cérémonie de remise de prix le 28 mars 2025 ; les modèles primés nécessitent un compte sur le forum IRCAM pour être téléchargés — [brahms.ircam.fr](https://brahms.ircam.fr/en/media/e3c94b43b26adb75b25b)
- **BRAVE** (Bravely Realtime Audio Variational autoEncoder), de chercheurs d'Imperial College London, est une variante basse-latence de RAVE publiée en 2025 sous forme de plugin audio "proof-of-concept" — [arxiv.org 2503.11562](https://arxiv.org/html/2503.11562v2), implémentation plugin sur [Zenodo (19 juin 2025)](https://zenodo.org/records/15699550)
- Marché commercial de la séparation de stems en plugin (actif fin 2025 / début 2026) : **LALAL.AI** a lancé son premier plugin VST de stem-splitting début 2026, fonctionnant localement, limité pour l'instant à voix/instrumental, sur abonnement Pro à 15 $/mois, licence autorisant l'usage commercial des sorties (production, DJ, publicité) sur jusqu'à 3 postes — [MusicRadar](https://www.musicradar.com/music-tech/lalal-ai-brings-its-ai-powered-stem-separation-into-your-daw-with-its-first-plugin), [LALAL.AI](https://lalal.ai/plugin/)
- **iZotope Photon** (lancé novembre 2026) est une app standalone + plugin ARA de séparation de stems accélérée GPU, construite sur 12 modèles entraînés sur mesure, traitement local (pas cloud) — [Mix Online](https://www.mixonline.com/?p=163619), [MusicTech](https://musictech.com/news/gear/izotope-photon/)
- **Zplane PEEL Stems 2** (plugin temps réel, séparation en batterie/basse/voix/autre, formats AAX/VST3/AU) et **Acon Digital Remix** (plugin temps réel avec flux de sortie séparés par stem, musique et post-prod) sont déjà sur le marché — [Production Expert](https://www.production-expert.com/production-expert-1/6-stem-separation-tools-compared-for-audio-pros-in-2026)
- **LANDR Stems** fonctionne en mode cloud : le plugin envoie le fichier au service LANDR et renvoie les stems dans la DAW (contrairement aux solutions locales ci-dessus) — [Boris FX](https://borisfx.com/blog/5-best-stem-separation-software-available-today/)
- Le plugin de mastering IA **LANDR Mastering Plugin** (AAX/VST3/AU, macOS/Windows, 299 $) date en réalité d'octobre 2023 (annonce du 18 oct. 2023) et n'est donc pas une nouveauté 2025-2026, mais reste représentatif d'un segment mature — [prweb.com](https://www.prweb.com/releases/landr-launches-new-ai-powered-mastering-plugin-for-digital-audio-workstations-301960329.html)
- Un fil de forum KVR Audio mentionne **OBSIDIAN-Neural**, un plugin génératif qui télécharge ses modèles depuis Hugging Face vers le dossier de l'application plutôt que de les embarquer dans le binaire — une approche de distribution alternative à l'embarquement complet du modèle — [KVR Audio forum](https://www.kvraudio.com/forum/viewtopic.php?p=9269318)

### Inferences
- Pour un développeur solo en 2025-2026, le choix réaliste pour intégrer de l'IA dans un plugin se résume à : (a) un petit modèle (LSTM/RNN pour l'ampli-modeling type NAM) exécutable en CPU pur via RTNeural ou ONNX Runtime allégé, (b) un modèle plus lourd (séparation de sources, synthèse neuronale type RAVE) nécessitant soit l'accélération GPU (SDK GPU Audio, désormais gratuit et ouvert), soit un traitement différé/asynchrone hors du thread audio temps réel (via anira ou équivalent), soit un renvoi vers un service cloud (modèle LANDR).
- La distribution de modèles volumineux pose un problème spécifique non couvert par les formats de plugin classiques (VST3/AU/CLAP/AAX ne gèrent pas le téléchargement de poids de modèles) — nécessite une infrastructure de téléchargement/mise à jour séparée (ex. Hugging Face comme CDN de modèles, cf. OBSIDIAN-Neural).
- Le marché de la séparation de stems en plugin est désormais concurrentiel (LALAL.AI, iZotope Photon, Zplane, Acon Digital, LANDR, CrumplePop), ce qui suggère qu'il s'agit d'un segment où un nouvel entrant solo aurait du mal à rivaliser sans un modèle propriétaire différenciant — l'opportunité pour un indépendant serait plutôt dans des niches (ampli-modeling signature, effets créatifs neuronaux de type RAVE/BRAVE) que dans la séparation de sources généraliste.

### Gaps
- Aucune source trouvée ne donne de chiffres de marché (taille, revenus, croissance) pour les plugins IA audio en 2025-2026 ; impossible de quantifier l'opportunité commerciale.
- Le statut actuel exact du rebranding "Soundcore" de GPU Audio Pro et la version courante du SDK n'ont pas pu être confirmés avec une date fiable — à vérifier directement sur gpu.audio.
- Aucune source ne traite spécifiquement du cadre réglementaire ou des risques juridiques (droits d'auteur sur les modèles entraînés, consentement des artistes dont la voix/le style a servi à l'entraînement) pour un développeur indépendant intégrant des modèles IA dans un plugin commercial — sujet probablement trop mouvant/instable pour une réponse ferme en 2025-2026.

---

## Plugins web-based / WebAudio : marché réel et crédibilité comme alternative

### Takeaway
Il n'existe pas de marché commercial de "plugins" web fonctionnant dans un navigateur comparable au marché VST/AU ; le candidat technique le plus sérieux (Web Audio Modules, WAM) est mature techniquement après dix ans de développement mais son API 2.0 reste étiquetée "alpha" sur npm en 2025, et aucune place de marché commerciale n'a été identifiée. Ce n'est pas une alternative crédible aux formats natifs pour un nouvel entrant cherchant un revenu en 2025-2026.

### Cited Findings
- **Web Audio Modules (WAM)** est décrit par ses créateurs comme une tentative de devenir l'équivalent du VST pour le web : les plugins se chargent avec la page web comme n'importe quelle ressource, s'intègrent à la Web Audio API, sans rien à installer — [KVR Audio](https://www.kvraudio.com/news/web-audio-modules-wam---a-new-audio-plug-in-format-for-the-web-browser-39307)
- Rétrospective "Ten Years of Web Audio Modules" publiée en mai 2025 dans le Journal of the Audio Engineering Society (AES) : WAM est qualifié de proposition mature pour les plug-ins Web Audio, démarré en 2015, ayant atteint la version 2.0 en 2021 — [AES eLibrary](https://aes2.org/publications/elibrary-page/?id=23110)
- Le package npm `@webaudiomodules/api` est toujours étiqueté `2.0.0-alpha.6` — [unpkg.com](https://app.unpkg.com/@webaudiomodules/api@2.0.0-alpha.6/files/README.md)
- Support ajouté pour les instruments polyphoniques et les processeurs spectraux basés sur Faust dans l'écosystème WAM — source académique (papier de ressources WAM)
- Travaux de recherche confirmant la faisabilité technique : du code Web Audio peut tourner comme plugin audio natif de bureau, et WASM est une voie courante pour le DSP (AudioWorkletProcessor exécutant du DSP compilé en WebAssembly ; Faust et Csound supportés via WASM) — [native-web-audio-api-plugins.pdf](https://webaudioconf.github.io/papers/native-web-audio-api-plugins.pdf)
- Limites structurelles confirmées par la recherche académique : les plugins audio natifs (RTAS, VST) ne peuvent pas exister tels quels dans un navigateur, car celui-ci n'exécute pas de code binaire utilisateur arbitraire pour des nœuds natifs — contrainte de sécurité du modèle navigateur — [hal.univ-cotedazur.fr](https://hal.univ-cotedazur.fr/hal-01721483/document)
- Le W3C Audio Working Group a tenu sa 9e conférence Web Audio à Paris en novembre 2025, mais son activité 2025/2026 documentée ne mentionne pas WAM spécifiquement comme axe de travail officiel du groupe — [w3.org Audio WG Activity 2025](https://www.w3.org/groups/wg/audio/activity/2025/), [2026](https://www.w3.org/groups/wg/audio/activity/2026/)

### Inferences
- Le web-based audio reste pertinent pour des usages spécifiques (DAW collaboratifs/éducatifs dans le navigateur, démos, outils pédagogiques) mais pas comme format de distribution commerciale de plugins pour un développeur indépendant visant les utilisateurs de DAW professionnels (Ableton, Logic, Cubase, Pro Tools, etc.), qui restent sur les formats natifs.
- L'absence de marketplace commerciale identifiable pour WAM huit ans après son lancement (2015→2025) suggère que la demande des utilisateurs/développeurs pour ce format reste faible comparée à VST3/CLAP/AU.

### Gaps
- Aucune source trouvée ne mentionne de marketplace ou de modèle de monétisation réel pour des plugins WAM ; impossible de confirmer ou d'infirmer un marché commercial, au-delà du simple constat qu'aucun n'a été trouvé.
- Pas d'information sur l'adoption de WAM par un DAW web commercial à but lucratif (ex. une intégration dans Soundtrap, BandLab Studio ou un autre DAW cloud) — lien possible avec la section suivante, non confirmé par les sources.

---

## Intégration DAW cloud/collaboratif (BandLab, Soundtrap, etc.) : support plugin tiers et opportunité

### Takeaway
À fin 2025 / début 2026, BandLab Studio ne propose aucun moyen officiel d'installer des plugins VST/VST3/AU/CLAP tiers, et le statut de Soundtrap est contradictoire selon les sources : une annonce évoque un partenariat avec Antares (AutoTune) pour un support de plugins d'effets tiers, mais la date de cette annonce n'a pas pu être confirmée avec certitude. Il n'existe donc pas, à ce stade, d'opportunité claire et stable pour un développeur indépendant de vendre un plugin natif sur ces plateformes cloud grand public.

### Cited Findings
- BandLab Studio ne propose pas de méthode supportée pour installer ou charger des plugins tiers VST, VST3, AU, CLAP, que ce soit en compte gratuit ou avec BandLab Membership (source note que les fonctionnalités et tarifs peuvent changer) — [techjockey.com](https://techjockey.com/question/14380/can-you-add-external-plugins-to-bandlab-not-the-cakewalk-version-but-the-free-bandlab-program)
- Une revue de musicproductionwiki (mise à jour mai 2026) liste l'absence de support VST/AU/AAX comme un inconvénient de Soundtrap — [musicproductionwiki.com](https://musicproductionwiki.com/articles/soundtrap-review)
- Un article de Mixdown Magazine titré « Soundtrap is launching support for third-party effects VST plugins » évoque un partenariat avec Antares (créateur d'AutoTune) offrant un mois gratuit de leur plugin AutoTune dans le cadre de ce lancement ; la page porte une date (29/09/2026) incohérente avec la date du jour de cette recherche, empêchant une confirmation fiable du calendrier — [mixdownmag.com.au](https://mixdownmag.com.au/news/soundtrap-is-launching-support-for-third-party-effects-vst-plugins/)
- **Audiotool** (alternative cloud) propose un helper desktop léger permettant de faire tourner des plugins VST3 locaux au sein de sessions navigateur — un modèle hybride différent du support plugin natif dans le cloud — [audiotool.com comparatif](https://www.audiotool.com/compare/audiotool-vs-bandlab)
- Rachael Note : Cakewalk (DAW desktop de BandLab, distinct de "BandLab Studio" dans le navigateur) supporte lui VST/VST3 nativement — confusion fréquente entre les deux produits, à ne pas mélanger dans une analyse ("un comparatif SoundBridge liste par erreur le support VST3 d'un produit desktop différent de BandLab Studio")

### Inferences
- Le segment "DAW cloud grand public" (BandLab, Soundtrap) cible un public débutant/occasionnel pour qui le plugin tiers payant n'est pas le modèle économique prioritaire des plateformes ; même si Soundtrap ouvre un support plugin, l'intégration probable serait via des partenariats commerciaux directs (type Antares) plutôt qu'un SDK ouvert à tout développeur indépendant — ce qui limiterait l'accès à ce canal pour un petit développeur sans relation commerciale avec la plateforme.
- Ce canal représente aujourd'hui une opportunité incertaine et non actionnable pour un développeur solo indépendant en 2025-2026 : pas de SDK public identifié, pas de marketplace ouverte équivalente à ce qui existe pour VST3/AU.

### Gaps
- Impossible de confirmer avec certitude si et quand Soundtrap a effectivement déployé un support plugin tiers ouvert (au-delà du partenariat Antares) ; la date de l'article source est suspecte (postérieure à la date de rédaction). Ce sujet est explicitement trop récent/mouvant pour une réponse stable — à vérifier via l'annonce officielle de Soundtrap/Spotify directement.
- Aucune information trouvée sur un SDK développeur public pour Soundtrap ou BandLab permettant à un tiers indépendant de soumettre un plugin.

---

## Matériel audio avec DSP embarqué (UAD, Neural DSP, Positive Grid) : accessibilité pour un développeur solo

### Takeaway
Le marché du DSP matériel embarqué (UAD) fonctionne historiquement sur un programme de partenariat fermé et sélectif ("Direct Developer"), réservé à des studios/éditeurs établis (SPL, Brainworx, Sonnox) plutôt qu'ouvert à un développeur solo via un SDK public ; Neural DSP et Positive Grid, de leur côté, fonctionnent sur un modèle de produits propriétaires signature-artiste, pas sur un programme tiers ouvert. Aucun des trois n'apparaît comme un canal accessible à un développeur indépendant sans relation commerciale directe avec l'entreprise.

### Cited Findings
- Universal Audio a ouvert son programme "Direct Developer" dès 2011 : SPL et Brainworx sont devenus développeurs tiers pour la plateforme UAD Powered Plug-Ins, avec un SDK fourni par UA pour développer et vendre via la boutique en ligne d'UA — [uaudio.de](https://www.uaudio.de/blog/ua-spl-brainworx-press-release/)
- Sonnox a ensuite été nommé "Direct Development Partner" d'UA, confirmant un modèle de partenariats sélectionnés plutôt qu'un accès ouvert — [uaudio.com](https://www.uaudio.com/blogs/press/sonnox)
- Le support UA précise que les plugins DSP UAD qui n'apparaissent pas dans la liste officielle des plugins développés par UA ont été développés par un tiers pour la plateforme UAD — confirmant l'existence d'un écosystème tiers mais fermé — [help.uaudio.com](https://help.uaudio.com/hc/en-us/articles/115005503246-List-of-UA-Developed-Plug-Ins)
- Aucune source trouvée ne documente les conditions actuelles (2025-2026) d'admission à ce programme pour un nouveau développeur, ni s'il est toujours ouvert à de nouvelles candidatures.
- **Neural DSP** (Helsinki, fondée par Doug Castro) construit son activité sur des plugins d'ampli-modeling signature-artiste (Archetype) ; une source note que les artistes choisis doivent être reconnus comme musiciens et savoir se commercialiser — modèle de collaboration artiste/marque, pas de SDK tiers ouvert — [musicradar.com](https://www.musicradar.com/news/rabea-massaad-guitar-interview-neural-dsp)
- **Positive Grid** a lancé BIAS X en septembre 2025 (149 $ recommandé) et opère sa communauté ToneCloud (plus de 50 000 presets d'ampli/pédale/pedalboard) ; décrit comme le concurrent direct de Neural DSP, également sur un modèle propriétaire fermé — [guitarplayer/guitarworld](https://www.guitarworld.com/gear/plugins-apps/page/7)

### Inferences
- Pour un développeur solo, le DSP matériel embarqué (UAD) et les plateformes d'ampli-modeling signature (Neural DSP, Positive Grid) ne constituent pas, sur la base des sources trouvées, un canal de distribution ouvert comparable à un store VST/AU généraliste (type KVR Marketplace, Plugin Boutique) : il s'agit de partenariats commerciaux sélectifs, pas de SDK public en libre accès.
- La différence technique de développement (DSP matériel propriétaire SHARC pour UAD vs plugin logiciel pur) n'a pas pu être documentée en détail à partir des sources disponibles ; ce point reste une zone d'ombre nécessitant une source technique dédiée (ex. documentation SDK UAD elle-même, non accessible publiquement dans cette recherche).

### Gaps
- Pas de confirmation sur l'ouverture actuelle (2025-2026) du programme UAD Direct Developer à de nouveaux candidats indépendants, ni sur les conditions d'accès (coût de licence, revenus partagés, barrière technique).
- Aucune source ne détaille les différences concrètes de workflow de développement (toolchain, contraintes temps réel, certification) entre un plugin logiciel classique et un plugin DSP matériel UAD — nécessiterait une recherche ciblée sur la documentation développeur UA elle-même, qui n'a pas été trouvée publiquement accessible.
- Rien trouvé sur un éventuel programme tiers ouvert chez Neural DSP ou Positive Grid (au-delà du modèle artiste-signature) — probablement inexistant mais non confirmé formellement par une déclaration officielle de ces entreprises.

---

## Standards émergents ou en évolution (CLAP, VST3, rumeurs "VST4")

### Takeaway
Le changement le plus significatif et confirmé de la période est le passage du SDK VST3 en open source sous licence MIT avec la version 3.8.0 (20 octobre 2025) — un tournant majeur pour l'accessibilité du format aux développeurs indépendants. CLAP, de son côté, n'a pas connu de nouvelle version de spécification majeure identifiée en 2025-2026 mais continue de gagner l'adoption des éditeurs existants ; un "VST4" reste à l'état de spéculation de forum, sans annonce officielle de Steinberg.

### Cited Findings
- **VST 3.8.0 SDK**, publié le 20 octobre 2025, constitue la release majeure de l'année : VST 3 est désormais open source, publié sous licence MIT ; il inclut aussi des changements d'interface et un support de nouveaux enums ControllerNumbers MIDI dans l'exemple de plugin legacy — [forums.steinberg.net](https://forums.steinberg.net/t/vst-3-8-0-sdk-released/1011988), [Developer Portal](https://steinbergmedia.github.io/vst3_dev_portal/pages/Versions/Version+3.8.0.html)
- Le passage à la licence MIT est confirmé par le communiqué de presse officiel de Steinberg daté du 29 octobre 2025 — [Steinberg press release PDF](https://ocl-steinberg-live.steinberg.net/_storage/asset/819253/storage/master/Press%20Release%20-%202025-10-29%20-%20VST%203.8%20-%20EN.pdf) (titre confirmé via recherche ; contenu détaillé du PDF non accessible directement — hôte bloqué par le réseau de cette session)
- Versions intermédiaires 2025 : **3.7.13** (28 février 2025, maintenance, mise à jour VSTGUI 4.14.2, corrections d'avertissements -Wundef) et **3.7.14** (23 juin 2025, mise à jour VSTGUI 4.14.3, changements de documentation) — [Developer Portal 3.7.13](https://steinbergmedia.github.io/vst3_dev_portal/pages/Versions/Version+3.7.13.html), [forums.steinberg.net 3.7.14](https://forums.steinberg.net/t/vst-3-7-14-sdk-released/996702)
- Une mention de version **3.8.1** évoque de nouveaux chemins système Linux pour VST3 (`/usr/lib64/vst3`, `/usr/local/lib64/vst3`) et une mise à jour VSTGUI 4.15.1, mais la date associée (2026/08/11, postérieure à aujourd'hui) n'a pas pu être validée comme fiable — [forums.steinberg.net tag](https://forums.steinberg.net/tag/vst3sdk-announcement/107)
- CLAP a été annoncé par u-he et Bitwig le 15 juin 2022 (nouveau système de métadonnées, scan de plugins plus rapide) ; aucune nouvelle version majeure de spécification datée 2025-2026 n'a été identifiée dans cette recherche — [KVR Audio](https://www.kvraudio.com/news/u-he-and-bitwig-announce-clap-a-new-plugin-standard-55131)
- L'adoption continue de CLAP par des éditeurs existants se confirme : Martinic a ajouté la compatibilité CLAP à l'ensemble de sa gamme logicielle, et A.O.M. a indiqué un support CLAP dans sa version 1.15.3 — dates précises non confirmées par les sources (probablement 2024-2025) — [Sound on Sound (Martinic)](https://www.soundonsound.com/news/martinic-introduce-clap-support), [KVR Audio (A.O.M.)](https://www.kvraudio.com/news/a-o-m-updates-plugins-to-v1-15-3---clap-plugin-format-is-now-supported-55769)
- Un fil de discussion KVR Audio titré « Bye bye VST2 » (mars 2025) débat de la nécessité d'un VST4 : certains participants estiment que CLAP et AU couvrent déjà les besoins des développeurs ; la peur que Steinberg abandonne un jour VST3 est citée comme raison de migration vers CLAP par un intervenant ; la question de pourquoi aucun VST4 n'est apparu en 16 ans revient régulièrement, sans réponse officielle — [KVR Audio forum](https://www.kvraudio.com/forum/viewtopic.php?p=9055425)
- Des fils sur le forum officiel Steinberg (« VST4 interface », « VST 4 suggestion ») restent des listes de souhaits d'utilisateurs (ex. accès type ARA au flux audio complet d'une piste, indicateur visuel de mise à jour dans l'interface du plugin) et non des éléments de roadmap officielle — [forums.steinberg.net](https://forums.steinberg.net/t/vst4-interface/104548), [forums.steinberg.net](https://forums.steinberg.net/t/vst-4-suggestion/1036436)

### Inferences
- Le passage de VST3 à la licence MIT (octobre 2025) réduit une friction historique majeure pour les développeurs indépendants (le SDK VST3 nécessitait auparavant un accord de licence Steinberg avec des contraintes) et pourrait accélérer encore l'adoption de VST3 face à CLAP, ou au contraire renforcer la position de CLAP si sa comparaison en termes de simplicité technique reste jugée supérieure par les développeurs — un sujet à suivre, non trancher par les sources.
- L'absence de spécification VST4 officielle ou de roadmap confirmée en 2025-2026 signifie qu'un développeur indépendant n'a pas besoin d'anticiper ce changement : les trois formats pertinents à moyen terme restent VST3 (maintenant open source), AU et CLAP.

### Gaps
- Le contenu détaillé du communiqué de presse PDF de Steinberg sur la licence MIT n'a pas pu être récupéré (hôte non accessible depuis cette session) ; seul le titre/l'existence du communiqué a été confirmé par la recherche web. Un report-writer souhaitant citer le détail exact des termes de la licence MIT devrait vérifier directement sur steinbergmedia.github.io/vst3_dev_portal ou le communiqué officiel.
- Aucune feuille de route officielle ou date pour un éventuel "VST4" n'existe ; ce sujet est à la fois spéculatif et à ne pas traiter comme une information actionnable pour 2025-2026.
- Pas de confirmation d'une nouvelle version majeure de la spécification CLAP (type "CLAP 2.0") en 2025-2026 — à vérifier directement sur le dépôt GitHub officiel de CLAP si besoin d'une réponse plus précise.

---

## Spatial audio et formats immersifs (Dolby Atmos, binaural, Ambisonics) : marché et contraintes de développement

### Takeaway
Le développement de plugins immersifs pour Dolby Atmos/Ambisonics en 2025-2026 passe très majoritairement par des outils tiers qui encapsulent des plugins VST3 standards dans un contexte multicanal/objet (ex. Fiedler Audio), plutôt que par un SDK Dolby public largement documenté pour créer un plugin Atmos natif ; le marché est actif mais reste une niche technique spécialisée (formats de sortie VST3/AAX/AU dominants, avec extensions propriétaires comme OBAM).

### Cited Findings
- **Fiedler Audio Armada** est un wrapper VST3 qui permet à n'importe quel plugin VST3 de traiter des mixages immersifs couvrant Dolby Atmos (9.1.6), Higher Order Ambisonics, NHK 22.2, Auro-3D et plus ; disponible aussi en AU, AAX et format OBAM — [rekkerd.org](https://rekkerd.org/fiedler-audio-armada-wraps-vst3-plugins-for-any-immersive-format/)
- **Fiedler Dolby Atmos Composer 1.6** (juin 2025) a introduit **OBAM**, une interface plugin pour le traitement au niveau objet dans un mixage immersif, avec un plugin de panoramique nommé "Dolby Atmos Beam" ; formats VST3 et AAX — [Sound on Sound](https://www.soundonsound.com/news/fiedler-audio-release-armada)
- Les outils propres de Dolby incluent l'Atmos Renderer (jusqu'à 128 objets et canaux de lit en parallèle de la DAW) et un plugin "Dolby Atmos Binaural Settings" pour accompagner ce renderer — [Dolby professional](https://professional.dolby.com/product/dolby-atmos-content-creation/dolby-atmos-settings-plugin)
- La recherche n'a pas trouvé de SDK ou documentation développeur Dolby public pour créer un plugin Atmos natif depuis zéro — les sources suggèrent plutôt un passage par le programme développeur Dolby directement (non documenté publiquement dans les résultats de recherche)
- Écosystème Ambisonics : la suite open-source **SPARTA** propose des plugins VST/VST3/AU/LV2/AAX pour la production et la lecture de scènes sonores spatiales ; les plugins ICST Ambisonics (VST3/AU) et la bibliothèque **Blue Ripple O3A** (formats objet, limites sur l'Ambisonics d'ordre supérieur direct) complètent ce paysage — [SPARTA](https://leomccormack.github.io/sparta-site), [Blue Ripple Sound](https://www.blueripplesound.com/news/new_plugins_o3a_spatial_audio)
- Autres plugins immersifs commerciaux : **HoRNet SAMP** (VST2/VST3/AU/AAX) et **Sound Particles 3** avec ajout du support ADM (Audio Definition Model) — cités dans un comparatif MusicRadar des meilleurs plugins audio immersifs — [musicradar.com](https://www.musicradar.com/news/best-immersive-audio-plugins)

### Inferences
- Pour un développeur indépendant, construire un plugin natif Atmos "from scratch" semble moins praticable que de développer un plugin VST3/AU classique conçu pour être compatible avec les wrappers immersifs existants (type Armada) ou pour traiter des flux Ambisonics via des bibliothèques ouvertes (SPARTA) — réduisant la barrière d'entrée technique en évitant de dépendre directement d'un SDK Dolby propriétaire.
- Le marché reste une niche spécialisée (post-production cinéma/broadcast, musique immersive haut de gamme) plutôt qu'un marché de masse comparable aux plugins stéréo classiques, mais semble en croissance avec plusieurs sorties actives en 2025 (Armada, Atmos Composer 1.6, Sound Particles 3).

### Gaps
- Les conditions d'accès au programme de certification/licence Dolby Atmos pour un développeur de plugin indépendant (coûts, processus d'approbation, royalties) n'ont pas pu être documentées à partir des sources trouvées — nécessiterait de contacter directement le programme développeur Dolby Professional.
- Pas de données chiffrées sur la taille ou la croissance du marché des plugins immersifs trouvées dans cette recherche.

---

## Plugins pour streaming live/broadcast (OBS, vMix) : marché adjacent et pertinence

### Takeaway
OBS et vMix supportent tous deux les plugins VST3 côté utilisateur final (via un plugin hôte tiers pour OBS, nativement pour vMix), mais aucune source trouvée ne documente de SDK ou API de développement spécifique à OBS/vMix pour créer un "plugin audio streaming" distinct des formats natifs ; il s'agit donc d'un canal de distribution supplémentaire pour un plugin VST3 déjà existant, pas d'un écosystème de développement à part.

### Cited Findings
- **OBS Studio** ne supporte nativement que les anciens plugins VST2 en filtre audio ; le support VST3 passe par un plugin tiers gratuit appelé **atkAudio**, qui agit comme hôte VST3 pour OBS (MIDI et sidechaining supportés, fonctionne sous Windows/macOS/Linux), mixant l'audio des sources OBS dans une nouvelle source audio OBS utilisable pour l'enregistrement et le streaming — [Elgato guide](https://www.elgato.com/explorer/news/streaming/how-to-use-vst3-plugins-in-obs-studio-1/), [atkAudio sur obsproject.com](https://obsproject.com/forum/resources/atkaudio-plugin.2099/)
- **vMix** supporte nativement tous les plugins VST3 64-bit : l'installation se fait simplement via l'installeur fourni par l'éditeur du plugin, puis le plugin apparaît automatiquement dans vMix sans configuration additionnelle — [documentation vMix](https://www.vmix.com/help23/AudioPlugins.html)
- Aucune documentation développeur, SDK ou API spécifique à OBS ou vMix pour la création de plugins audio n'a été trouvée dans cette recherche — seules des informations côté utilisateur final (installation, usage) ont été identifiées

### Inferences
- Pour un développeur indépendant, OBS et vMix ne constituent pas un nouveau format ou écosystème de développement à apprendre : un plugin VST3 classique, une fois développé pour le marché musique/post-prod, est automatiquement compatible avec vMix et compatible avec OBS via le pont atkAudio. Il n'y a donc pas de développement spécifique supplémentaire nécessaire — c'est un marché adjacent accessible "gratuitement" une fois le plugin VST3 déjà créé, plutôt qu'une plateforme émergente distincte nécessitant une architecture logicielle propre.
- L'opportunité commerciale pour ce segment (streamers, créateurs de contenu live) reste à évaluer qualitativement : les besoins typiques (réduction de bruit, compression vocale, effets de voix en direct) recoupent largement l'offre de plugins déjà existante pour le podcast/streaming vocal, donc l'angle "streaming/broadcast" est probablement un argument marketing de positionnement plutôt qu'un besoin de développement technique différent.

### Gaps
- Aucune information trouvée sur une éventuelle intégration AU ou CLAP dans OBS/vMix, ni sur un éventuel SDK propriétaire pour OBS (au-delà du plugin tiers atkAudio qui lui-même n'a pas de documentation technique publique trouvée).
- Pas de données sur la taille de ce marché adjacent (nombre d'utilisateurs OBS/vMix utilisant des plugins audio tiers, pertinence commerciale réelle pour un développeur de plugins musicaux) — sujet à traiter avec prudence comme une opportunité secondaire non quantifiée.
