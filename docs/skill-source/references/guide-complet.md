# Guide complet — Création de plug-ins audio VST3/AU/CLAP/AAX

*Compilation des recherches menées : pipeline technique, mesures et validation, business avant/pendant/après, et audit des angles manquants. Document de référence pour un producteur de musique professionnel envisageant de créer un plug-in audio commercial.*

---

# PARTIE 1 — Pipeline complet et formats

## 1.1 Les 10 étapes du cycle de vie

1. **Spécification** : fonction, paramètres, entrées/sorties (mono, stéréo, sidechain), DAW et OS cibles.
2. **Framework et formats** : JUCE (C++) est le standard de fait. Génère VST3, AU, AAX et Standalone.
3. **Architecture** : cœur DSP séparé de l'UI. Le DSP doit être testable sans interface.
4. **Implémentation temps réel** : règles strictes (partie 2).
5. **Build multi-format** : CMake, une cible par format.
6. **Tests** : unitaires, rendu hors ligne, validateurs (partie 4).
7. **Matrice de validation DAW** (partie 5).
8. **Mesures de performance et de qualité** (partie 3).
9. **Signature, notarisation, installeur** (partie 6).
10. **Licence, distribution, mises à jour, support** (partie 9).

## 1.2 Comparatif des formats

| Format | Plateformes | Usage | Remarques |
|---|---|---|---|
| **VST3** | Win / macOS / Linux | Format majoritaire | SDK Steinberg, **passé open source sous licence MIT en version 3.8.0 le 20 octobre 2025** — déblocage majeur pour un indépendant |
| **AU** | macOS uniquement | Logic Pro, GarageBand | Validation stricte via `auval` |
| **CLAP** | Win / macOS / Linux | Format ouvert, modulation par voix | Support hôte inégal (Bitwig, Reaper en tête). Pas de nouvelle version majeure de spec identifiée en 2025-2026 |
| **AAX** | Win / macOS | Pro Tools uniquement | Passe par PACE/Eden, partenariat Avid requis |
| **AUv3** | iOS/iPadOS | Distribution App Store uniquement | Doit être livré **dans une app**, jamais seul. Host doit être sandboxé (règle 2.4.5 App Review) |

**Recommandation :** JUCE + CMake, VST3 + AU + CLAP (wrapper `clap-juce-extensions`). AAX seulement si Pro Tools est une cible.

```cmake
juce_add_plugin(MonPlugin
    COMPANY_NAME "MaSociete"
    PRODUCT_NAME "MonPlugin"
    PLUGIN_MANUFACTURER_CODE Mysc
    PLUGIN_CODE Mpl1
    FORMATS VST3 AU Standalone
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE)
```

**"VST4" :** pure spéculation de forum (fil KVR mars 2025), aucune annonce officielle — non actionnable.

## 1.3 Frameworks alternatifs à JUCE

| Framework | Licence | Points forts |
|---|---|---|
| **JUCE** | Gratuit sous 50k$ de revenus, sinon payant, ou GPLv3 pour code source ouvert | Le plus complet. Modules cœur (`juce_core`, etc.) en ISC permissif ; modules GUI/plug-in en GPLv3/commercial |
| **iPlug2** | Libre (vérifier licence exacte) | Plus léger, bonne base synthés |
| **nih-plug** | Rust, licence permissive | Évite C++, sécurité mémoire native |
| **DPF (DISTRHO)** | ISC | Léger, très utilisé pour plug-ins open source Linux |

**Attention JUCE** : si tu distribues un binaire fermé, la licence commerciale est nécessaire — ne présume pas la gratuité juste parce que le projet est petit.

---

# PARTIE 2 — Règles temps réel (ce qui casse le plus souvent)

Le thread audio a un deadline strict (souvent 1-5 ms par buffer). Tout ce qui peut bloquer de façon non bornée y est interdit.

## 2.1 Interdits dans `processBlock`

| Interdit | Alternative |
|---|---|
| `new`, `malloc`, `std::vector::push_back`, `std::string` | Pré-allouer dans `prepareToPlay` |
| Mutex, `std::lock_guard` | `std::atomic`, FIFO lock-free |
| I/O (fichiers, logs, `printf`) | FIFO vers thread secondaire |
| Exceptions | Codes d'erreur |
| `sin`/`tan`/`pow` recalculés à chaque sample | Recalcul par bloc ou au changement de paramètre |
| Toucher l'UI (`Component`, `repaint`) | Lire un snapshot atomique |

```cpp
// ❌ Mauvais : allocation, I/O et verrou sur le thread audio
void MyPlugin::processBlock(juce::AudioBuffer<float>& buffer, juce::MidiBuffer&)
{
    std::vector<float> tmp(buffer.getNumSamples());   // allocation
    juce::Logger::writeToLog("block");                // I/O
    std::lock_guard<std::mutex> lock(mtx);            // blocage possible
}

// ✅ Bon : tampons pré-alloués, paramètres atomiques, denormals désactivés
void MyPlugin::prepareToPlay(double sr, int maxBlock)
{
    gain.reset(sr, 0.02);     // lissage 20 ms
    tmp.setSize(2, maxBlock); // allocation hors audio thread
}

void MyPlugin::processBlock(juce::AudioBuffer<float>& buffer, juce::MidiBuffer&)
{
    juce::ScopedNoDenormals noDenormals;
    gain.setTargetValue(*apvts.getRawParameterValue("gain"));
    // traitement sur buffer et tmp, sans allocation
}
```

## 2.2 Checklist d'implémentation

- **Tailles de buffer variables** : gérer de 1 à `maxBlock`, jamais un buffer fixe.
- **`reset()`** : effacer tous les états internes (sinon clics au redémarrage).
- **Lissage des paramètres** : `juce::SmoothedValue`, 5-20 ms, contre le zipper noise.
- **Latence** : `setLatencySamples()` obligatoire si oversampling/lookahead, sinon désynchronisation. **Les DAW n'acceptent que des valeurs entières de latence** — ton filtre d'oversampling doit reporter un nombre entier d'échantillons.
- **Queue de réverbération** : `getTailLengthSeconds()` pour ne pas couper la traîne.
- **Bypass** : crossfade pour éviter les clics.
- **Paramètres** : ID stables, **jamais renommés ni réordonnés** après release (presets et automation cassés sinon — bug documenté chez Steinberg où déplacer un bypass en 1ère position a désaligné le mapping VST3/VST2).
- **État** : `getStateInformation`/`setStateInformation` versionnés (voir 2.4).
- **Garde-fous** : filtrer NaN et Inf en sortie.
- **État statique/global partagé entre instances** : piège classique — une variable `static` ou un singleton casse dès que l'utilisateur charge deux instances. Isoler totalement chaque instance.
- **Précision 32/64 bits** : VST3 supporte le double précision ; vérifier que `processBlock` gère les deux si l'hôte envoie des buffers 64 bits.
- **Mode non temps réel** (bounce/export) : l'hôte expose `isNonRealtime()` — le DSP doit rester déterministe dans ce mode (même sortie qu'en lecture live).
- **Sidechain** : bus audio additionnel à déclarer explicitement dans la config des bus.

## 2.3 Robustesse face aux entrées invalides

Pratique de défense (folklore DSP, pas une norme officielle) :
- Flags **FTZ/DAZ** (Flush-To-Zero / Denormals-Are-Zero) en tête de `process()` — attention : le FTZ matériel global peut casser certains calculs légitimes (a-b=0 alors que a≠b).
- Blocage DC léger (~5 Hz) en entrée.
- Scan NaN/Inf réservé au build **debug** (coûteux en release) — un seul NaN peut geler une chaîne récursive entière.
- Garde-fou anti-larsen (clamp ±2) pour éviter qu'un feedback explose.

## 2.4 Versionnage de l'état et des presets

**Il n'existe aucun mécanisme de versionnage natif en VST3 ou CLAP** — la responsabilité revient entièrement au développeur.
- Steinberg fournit `VST3::tryVst2StateLoad` uniquement pour la transition VST2→VST3.
- CLAP expose de simples callbacks `save`/`load` sans champ de version protocolaire.
- **Pratique recommandée (communauté JUCE, pas une norme)** : préfixer son blob d'état par un `uint32 stateVersion` indépendant du numéro de version produit, et écrire une chaîne de fonctions de migration.
- **Piège réel** : Studio One a cassé des migrations en matchant par **nom** de plugin plutôt que par ID — l'ID stable doit rester la clé de référence, jamais le nom affiché.

## 2.5 Priorité des threads temps réel

Chaque OS a son propre mécanisme pour élever la priorité du thread audio — l'ignorer risque des glitches sous charge même avec un DSP optimisé.

| OS | Mécanisme | Détail |
|---|---|---|
| **macOS** | Mach time-constraint policy | N'accepte **pas** `SCHED_FIFO` POSIX ; plage valide 15-47 (vs 1-99 Linux) |
| **Windows** | MMCSS, tâche "Pro Audio" | Service multimédia dédié |
| **Linux** | `rtkit` via D-Bus, ou `SCHED_FIFO` direct | Direct nécessite root, `CAP_SYS_NICE`, ou `RLIMIT_RTPRIO` (via `systemd LimitRTPRIO` ou `limits.conf`) |

**Règle pratique** : utiliser le mécanisme natif de chaque OS ; traiter un échec d'élévation de priorité comme un **repli**, jamais une erreur fatale. Pertinent si tu lances des threads secondaires (convolution, streaming).

## 2.6 Architecture instrument vs effet vs metering

- Gestion de latence/PDC incohérente selon le type et l'hôte : Logic distingue explicitement instrument/effet ; Digital Performer ne compenserait que les effets ; Reaper ignore parfois un changement de latence déclaré.
- Synthés : voice stealing et clics associés (voir partie 2.7), comportement spécifique en rendu offline.
- **Aucune source ne documente l'architecture propre aux plugins d'analyse/metering** — inférence raisonnable : latence zéro, pass-through strict, mais non confirmé par une doc officielle.

## 2.7 MIDI, polyphonie, voice stealing, MPE

- **JUCE `MPESynthesiser`** : le nombre de voix définit la polyphonie max (une voix = monophonique).
- **Voice stealing activable/désactivable** : l'algo JUCE vole en priorité les notes les plus anciennes, en protégeant en général la note la plus basse et la plus haute tant qu'elles sont tenues (vérifier selon version JUCE).
- **MPE = modèle différent** : chaque note est un objet indépendant (`MPENote`), contrôlable séparément (pitch bend, aftertouch par note). Les patterns de conception diffèrent vraiment d'un synthé classique.
- **Règle générale de l'industrie** (Max/MSP, RNBO) : quand aucune voix n'est libre, deux choix — ignorer la nouvelle note, ou voler une voix déjà en release. Suivre l'âge de chaque note pour savoir laquelle tuer.
- **MIDI 2.0** : encore porté surtout par le firmware matériel (contrôleurs), pas par les plugins eux-mêmes. NKS (Native Instruments) reste un système de métadonnées propriétaire distinct, sans unification confirmée avec MIDI 2.0 Property Exchange (discussions publiques SUPERBOOTH26 2026, sans déploiement confirmé).

## 2.8 Oversampling et anti-aliasing

- **FIR linéaire-phase vs IIR/minimum-phase** : FIR = phase linéaire mais latence plus élevée ; un FIR linéaire-phase peut être converti en minimum-phase pour réduire la latence. IIR = latence minimale mais phase non linéaire.
- **Alternatives à l'oversampling classique** : la recherche académique récente (Kahles, Esqueda, Välimäki) montre que les méthodes de correction bandlimited et l'antialiasing antidérivé surpassent l'oversampling en efficacité pour le waveshaping spécifiquement.
- **Latence entière obligatoire** pour la compensation hôte (voir 2.2).

## 2.9 ARA (Audio Random Access)

- Extension des formats VST/AU/AAX pour un échange bidirectionnel riche plugin↔DAW (édition audio, détection tempo/accords, audio-vers-MIDI). Co-développée par Celemony (Melodyne) et PreSonus.
- **SDK open source, licence Apache 2.0**, compatible intégration GPLv3.
- **Support JUCE** : module optionnel via CMake, **pas intégré nativement**. Un développeur ayant eu une implémentation antérieure prévient que ce n'est pas un simple "interrupteur à activer".
- Pertinent seulement pour un outil d'édition audio profonde (pitch/time), pas pour un effet ou synthé classique.

## 2.10 Bugs cross-format VST3/AU/CLAP

- **Normalisation des paramètres** : VST3 force une plage normalisée 0-1 (y compris pour la modulation), rendant les paramètres log pénibles à automatiser. AU et CLAP acceptent des valeurs non normalisées — ne pas présumer qu'un même code de paramètre se comporte pareil partout.
- **Décalage d'index au changement de layout** : ajouter un bypass en première position a désaligné le mapping VST3/VST2 chez un développeur (bug Steinberg documenté) — ne jamais réordonner les paramètres après release, toujours ajouter en fin de liste.
- **Automation cassée en changeant de format** : migration VST2→VST3 a cassé la lecture d'automation existante (support de migration variable selon l'hôte).
- Pas de traqueur de bugs CLAP dédié trouvé — CLAP encore sous-documenté sur ce terrain.

## 2.11 Comportement de scan/blacklist côté DAW

- **Scanner hors-process** : les hôtes sérieux (Ardour) scannent dans un process externe isolé pour qu'un crash au scan ne fasse pas tomber tout le DAW. Le plug-in doit supporter d'être instancié dans un contexte minimal/scan sans planter.
- **Blacklist écrite avant le scan, levée après succès** : design recommandé pour éviter qu'un crash se répète à chaque lancement.
- **Limite de fichiers ouverts** : un système avec beaucoup de plug-ins peut dépasser la limite OS (1024 signalé) — facteur aggravant si l'installeur dépose beaucoup de fichiers annexes.
- **Timeout de scan peu fiable** : plusieurs DAW n'ont pas de timeout garanti. **Implication directe** : `prepareToPlay`/constructeur doit être rapide ; toute vérification de licence réseau doit être asynchrone, jamais bloquante à l'instanciation.

---

# PARTIE 3 — Mesures à effectuer

| Mesure | Méthode | Référence / seuil |
|---|---|---|
| **CPU** | Temps de process / durée du buffer, à 44,1 et 96 kHz, buffers 64 et 512, mono/stéréo, plusieurs instances | Ordre de grandeur à calibrer sur un effet de référence |
| **Allocations audio thread** | Hook d'allocateur pendant `processBlock` | **0** |
| **Latence** | Impulsion, mesure du décalage réel | Doit égaler la valeur déclarée (entière) |
| **Réponse en fréquence** | Sweep log, FFT | Écart vs cible dans la bande utile |
| **THD+N / SINAD** | Sinus 1 kHz à −1 dBFS, FFT fenêtre Blackman-Harris | Selon le type d'effet |
| **Aliasing** | Sinus haute fréquence en saturation, énergie des replis | Très faible après oversampling |
| **Null test** | Soustraction vs référence | Résidu sous −90 dBFS si identique |
| **Déterminisme** | Même entrée deux fois | Sortie identique au bit |
| **Round-trip d'état** | Save → load → comparer | Identique au bit |
| **Denormals** | CPU après release sur silence | Pas de pic |
| **Stabilité** | Paramètres aux extrêmes, fuzz, SR 8 kHz→384 kHz | Aucun NaN, aucun crash |
| **Offset DC** | Moyenne du signal sortie | Proche de zéro |

## 3.1 Tests d'écoute perceptuelle (ABX)

**Il n'existe pas de protocole ABX formalisé spécifique aux plug-ins** (par opposition aux codecs audio). L'outillage existant (foobar2000, EffeTune "Double Blind Test") est détourné d'usages hi-fi/codec.
- Seuil statistique standard : **13/16 identifications correctes pour p<0,01**.
- Un développeur validant une saturation ou un EQ doit construire son propre harnais : rendu offline A/B, gain-matching RMS/LUFS, latence égalisée, avant de lancer un test aveugle.

## 3.2 Gestion mémoire avancée

- **Allocation nulle au runtime** : pools de taille fixe et allocateurs linéaires pré-réservés à l'initialisation, zéro `malloc`/`new`/`std::string` dans `processBlock`.
- **Fuites sur sessions longues** : aucun outil "plugin-aware" mûr n'existe — signaux uniquement anecdotiques (une session Cubase passée de 16 à 50 Go de RAM imputée à un plugin de metering). Méthode d'isolement pragmatique : **recherche binaire** en désactivant la moitié des plugins chargés.

---

# PARTIE 4 — Outils de validation et tests

- **Unitaires** : Catch2, GoogleTest, ou `juce::UnitTest`. DSP isolé de l'UI.
- **Rendu hors ligne** : WAV de référence (golden files), comparaison avec tolérance.
- **Sanitizers** (CI Linux) : ASan, UBSan, TSan, Valgrind.
- **pluginval** (Tracktion) : valide VST3/AU/VST2 sur les 3 OS, process séparé. Niveaux élevés = fuzz des paramètres, états multiples, détection d'allocations sur le thread audio. **Viser niveau 5 minimum.**
- **auval** (macOS) : `auval -v aufx <subtype> <manufacturer>`. Obligatoire pour l'AU.
- **clap-validator** : validation CLAP.
- **MathWorks `validateAudioPlugin`** : test dynamique si MATLAB disponible.

## 4.1 CI/CD

- **Matrice GitHub Actions** : `windows-2022` + `macos-14`, checkout avec sous-modules récursifs.
- **Universal binary macOS** : `CMAKE_OSX_ARCHITECTURES="arm64;x86_64"` — un seul binaire Apple Silicon + Intel, sinon perte de la moitié des utilisateurs Mac.
- **Validation automatisée en CI** : validateur VST3 officiel Steinberg + pluginval sur chaque pull request.
- **Packaging automatique** : installeur Windows + `.pkg` macOS en parallèle, attachement à une GitHub Release.
- Un ancien repo CI JUCE (`ellapollack/juce-plugin-ci`) est **archivé/déprécié** — référence seulement.

```yaml
strategy:
  matrix:
    os: [windows-2022, macos-14]
runs-on: ${{ matrix.os }}
steps:
  - uses: actions/checkout@v4
    with: { submodules: recursive }
  - name: Configure (macOS universal)
    if: runner.os == 'macOS'
    run: cmake -B build -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
```

## 4.2 Matrice de test DAW

| DAW | Formats | Points de vigilance |
|---|---|---|
| Ableton Live | VST3, AU | Scan au démarrage, Live Set rechargé |
| Logic Pro | AU | Validation la plus stricte |
| Cubase / Nuendo | VST3 | Automation, multi-bus |
| Reaper | VST3, AU, CLAP | Bon banc de test, très permissif |
| Bitwig | CLAP, VST3 | Modulation par voix |
| FL Studio | VST3 | Comportement de l'automation |
| Studio One | VST3 | Plug-in chains ; **piège : matching de preset par nom plutôt que par ID** |
| Pro Tools | AAX | Format requis, PACE |

**Scénarios à tester sur chaque DAW** : ouverture/fermeture, sauvegarde/rechargement projet, automation, bypass, bounce offline, plusieurs instances, changement de SR/buffer en session, veille/réveil, mise à l'échelle UI (Retina, Windows 125%/150%, multi-écrans).

## 4.3 Linux en profondeur

- **Le vrai obstacle est le sandboxing, pas le format** : Flatpak et Snap isolent l'hôte et empêchent l'accès aux plugins système ou à JACK (service système). PipeWire atténue le problème pour Flatpak (détails techniques du threading temps réel non confirmés).
- **`.deb` ou AppImage/tarball restent le choix pragmatique** pour un petit éditeur.
- Convention de chemin : `~/.vst3/`, `~/.clap/`.

## 4.4 Accessibilité (angle mort fréquent)

- L'hôte fournit l'UI de chargement/sauvegarde des presets ; le plug-in fournit seulement les données d'état — ne pas réinventer un gestionnaire de presets qui casse ce contrat.
- Une UI sans contrôles standards ou hooks d'accessibilité VST3 **casse les lecteurs d'écran** — régression réelle vécue par des utilisateurs malvoyants (cas documentés Waves, SpectMorph). Prévoir les hooks d'accessibilité dès la conception de l'UI, pas en rattrapage.

## 4.5 Localisation UI (i18n/l10n)

- JUCE propose `TRANS()`/`LocalisedStrings`, mais seules les fenêtres système type Alert Window sont nativement "wrappées".
- VSTGUI (SDK VST3 natif) n'a **aucun support i18n intégré confirmé** — feature request ouverte sans suivi connu.

---

# PARTIE 5 — SIMD

| Option | Portée | Verdict |
|---|---|---|
| **JUCE `dsp::SIMDRegister`** | SSE/AVX x86 | Résultats **inconstants** : gains réels sur multi-canal/FIR larges, parfois **plus lent** que le scalaire. Catastrophique en Debug — juger seulement en Release |
| **xsimd** | x86 (SSE2→AVX-512), ARM NEON/SVE, WASM, RISC-V, PowerPC | Header-only, BSD-3. Bon compromis simplicité/portabilité. C++17 requis |
| **Google Highway** | x86, ARM, RISC-V, WASM | Jugé le plus performant de façon constante par une évaluation académique 2023. Moins de haut niveau, plus de contrôle bas niveau |

**Règles pratiques :**
1. Ne jamais présumer un gain — benchmarker en Release uniquement.
2. Vérifier l'assembleur généré — du code "vectorisé" ne l'est parfois pas réellement.
3. Les filtres IIR classiques ne se vectorisent pas bien sample par sample (dépendance séquentielle) — vectoriser **à travers les canaux**, pas à l'intérieur d'un flux.
4. L'alignement mémoire compte.
5. Le micro-benchmark isolé trompe — benchmarker l'application complète.

**Recommandation** : rester sur `SIMDRegister` si déjà en JUCE et goulot FIR/multi-canal ; passer à **xsimd** pour la portabilité (ARM/Apple Silicon natif) avant d'investir dans Highway.

## 5.1 GPU et inférence IA temps réel embarquée

- **anira** (TU Berlin) : ONNX Runtime/LibTorch/TensorFlow Lite, thread pool dédié hors thread audio.
- **RTNeural** (Stanford) : modèles légers type ampli-modeling.
- **Neutone SDK**, **GPU Audio SDK** : ce dernier permet plus de 100 instances NAM simultanées sur un seul GPU via batching.
- **Consensus académique (DAFx26)** : le GPU reste globalement incompatible avec la latence du callback temps réel, sauf approche batch à grande échelle côté serveur. **Pour un indépendant, le CPU-only (RTNeural/anira) est la voie réaliste ; le GPU se réserve à un usage cloud/SaaS.**

---

# PARTIE 6 — Crash reporting

**Architecture in-process vs out-of-process :**

| Backend | Fonctionnement | Implication plugin |
|---|---|---|
| **Breakpad** | Handler dans le process qui crashe | Rapport envoyé seulement au **prochain lancement** — inacceptable si l'hôte n'est jamais relancé dans la session |
| **Crashpad** (recommandé) | Handler dans un process séparé | Envoie le rapport **au moment du crash** |
| **inproc** (Sentry Native) | Fallback minimal | Si l'environnement interdit un process externe |

**Points spécifiques plugin (DLL dans un process tiers) :**
- Chaque process hôte qui charge le plug-in doit initialiser le SDK séparément.
- **Conflit avec Windows Error Reporting (WER)** : Crashpad termine le process avant que WER traite le rapport ; Breakpad empêche WER de gérer les exceptions SEH. Collision silencieuse possible avec le handler propre du DAW — **non documenté publiquement pour un plugin audio, à tester soi-même**.
- **macOS** : crashs natifs → fichiers `.ips` (texte brut), exploitables sans outil tiers.
- **Windows** : `procdump` est l'outil de référence communautaire (dumps ~500 Mo, à filtrer).
- **Symbolication obligatoire** : uploader `.pdb` (Windows) / `.dSYM` (macOS) à chaque release, sinon rapports illisibles.

**Recommandation** : Crashpad, upload automatisé des symboles en CI, tester dans 2-3 DAW différents, isoler la base de données de crash par plug-in.

---

# PARTIE 7 — Signature, installeur, licence

| Étape | macOS | Windows | Linux |
|---|---|---|---|
| Signature | Developer ID Application (Apple Developer Program, 99$/an), hardened runtime | Certificat EV ou Azure Trusted Signing, signer DLL + bundles | Non obligatoire |
| Notarisation | `notarytool submit`, puis *staple* sur chaque bundle (pas le ZIP) | N/A | N/A |
| Installeur | Developer ID Installer, signé + notarisé séparément | Signer l'installeur | `.deb` ou archive |
| Emplacements | `/Library/Audio/Plug-Ins/VST3`, `/Components`, `/CLAP` | `C:\Program Files\Common Files\VST3`, `\CLAP` | `~/.vst3`, `~/.clap` |

- **AAX** : passe par PACE/Eden, Avid Alliance Partner Program requis. Signature Windows+macOS en amont.
- **Licence** : iLok (standard pro) ou système maison (activation en ligne/hors ligne). Prévoir révocation et réinstallations.
- **Mises à jour** : pas de renommage d'ID de paramètre, versionnage de l'état, changelog précis.

## 7.1 AUv3 / iOS-iPadOS (canal de distribution)

- Un AUv3 doit être livré **dans une app**, via l'App Store — jamais seul (contrairement à AUv2).
- Les apps Mac App Store doivent être **sandboxées** (règle 2.4.5 App Review) — une app sandboxée ne peut **pas** charger d'AUv2.
- Exception existante pour héberger des plug-ins tiers hors App Store (clause 3.1.1), mais les reviewers Apple n'apprécient pas les demandes d'exceptions temporaires — friction en review probable.
- Problèmes récurrents rapportés : crash sandbox en TestFlight, build introuvable selon version Xcode, AUv3 fonctionnant en standalone mais pas chargé par les DAW hôtes.
- **Sources datées (2013-2018)** — vérifier les guidelines App Review actuelles avant engagement.

---

# PARTIE 8 — Pièges qui cassent un plug-in en production

1. Renommer/réordonner un ID de paramètre → presets et projets cassés.
2. Latence non déclarée ou déclarée à tort → désynchronisation.
3. Oublier `reset()` → clics au redémarrage.
4. Buffer de taille fixe → crash ou sortie tronquée selon l'hôte.
5. Changement de SR sans nouveau `prepareToPlay` → mauvaises fréquences de coupure.
6. État non compatible entre versions → projets qui ne se rouvrent plus.
7. Accès concurrent UI/audio sans atomique → corruption, comportements aléatoires.
8. Éditeur fermé avec pointeur encore utilisé → crash.
9. Bibliothèques tierces qui allouent dans le process (FFT, convolution) → allocations cachées.
10. Tests sur une seule DAW/OS → bugs découverts par les clients.
11. État statique/global partagé entre instances → casse dès 2 instances chargées.
12. Initialisation lente (licence réseau bloquante) → timeout de scan du DAW, plugin blacklisté.

---

# PARTIE 9 — AVANT : valider avant de coder

## 9.1 Concept et marché

- **Analyse concurrentielle** : KVR, Plugin Boutique, Splice, Gearspace — pas de données de marché chiffrées fiables trouvées en ligne.
- **Taille du marché** : les estimations varient d'un facteur ~9 (594 M$ à 5,64 Md$ pour 2025 selon le cabinet) — **aucun chiffre à citer sans réserve**. Toutes les sources s'accordent sur une croissance à deux chiffres jusqu'en 2030-2035 et la domination persistante de VST.
- **Impact de l'IA générative sur la demande** : aucune étude chiffrée, seulement de l'inquiétude qualitative sur les forums (méfiance envers les plugins "potentiellement générés par IA").

## 9.2 Prototypage de l'algorithme (avant le C++)

- Max/MSP (gen~), Python (NumPy/SciPy), MATLAB pour itérer vite sans le coût du cycle de compilation C++.
- **`gen-dsp`** : exporte un patch Max/MSP `gen~` directement vers VST3/AU/CLAP/LV2.
- Objectif : valider le son et le comportement, pas la performance — le port C++ optimisé vient après.

## 9.3 Financement du développement

- **Aucune donnée fiable et consolidée sur le coût réel** d'un plugin commercial compétitif — la seule fourchette trouvée (300-2000$) vient d'un blog vendeur, probablement sous-évaluée.
- **Crowdfunding dédié marginal** (deux cas de niche identifiés côté logiciel pur) contre une pratique établie côté hardware — le **bootstrap reste la norme de facto**.
- → Obtenir des devis réels auprès de développeurs JUCE freelances pour un budget crédible.

## 9.4 Droit et structure

- **Statut juridique** : entreprise individuelle ou société — conditionne responsabilité et fiscalité.
- **EULA** : le client achète une **licence d'usage**, jamais le logiciel — formuler ainsi, comme chez Waves/iZotope/UA qui définissent explicitement algorithmes et savoir-faire comme propriété protégée.
- **Obligations open source (GPL)** : vérifier la licence de **chaque** dépendance ; être prêt à fournir le code source correspondant sur demande si des composants GPL sont utilisés.
- **Algorithmes sous licence tierce** : prévoir une clause si un algo externe est licencié (risque d'extinction de licence si l'accord avec le tiers prend fin).
- **Brevets vs secret commercial** : plusieurs éditeurs (Fourier Audio, UA) ont des brevets déposés — choix nécessitant un **avocat en propriété intellectuelle**, pas une réponse de recherche web.
- **Marque/nom commercial** : conflit possible même hors périmètre VST direct — **Audio Damage a dû renommer "Reverence" en "ADverb"** après conflit de marque réel. Recherche d'antériorité recommandée (USPTO classe 9 pour logiciel téléchargeable) avant de figer le nom. Utiliser le mot "VST" dans le marketing impose de respecter les règles d'usage de marque Steinberg.
- **Contrats freelances** : un freelance (designer UI, second dev DSP) garde par défaut la propriété de son code/design, sauf cession écrite et signée explicite — le "work for hire" ne s'applique pas automatiquement aux indépendants. Prévoir une clause de divulgation open source pour éviter une contamination GPL non détectée.

---

# PARTIE 10 — PENDANT : la bêta

- **Programme de bêta fermée** avant release publique, sur des configurations variées (pas seulement ta propre machine).
- Retour répété des forums : **le plus dur n'est pas de finir le plug-in, c'est d'obtenir que les gens le testent** — prévoir ce canal avant la sortie.

---

# PARTIE 11 — APRÈS : lancement et vie du produit

## 11.1 Modèle de distribution et pricing

- **Canaux** : vente directe ou marketplaces (Plugin Boutique, Splice). **Les conditions développeur exactes (commission, exclusivité, retrait de catalogue) ne sont pas publiques** — vraisemblablement accessibles seulement après inscription vendeur. Par analogie (JetBrains 15-25%, Bubble 25%), une commission de 15-30% est plausible mais non confirmée.
- **Démo/trial** : quasi unanime — version gratuite limitée ou essai à durée limitée avec fonctionnalités complètes convertit mieux qu'une fiche produit seule.
- **Positionnement prix** : le prix catalogue (MSRP) est largement considéré comme artificiellement élevé pour permettre des remises Black Friday profondes. Un développeur inconnu est structurellement poussé vers des prix de lancement bas (sous 30-50$) — la méfiance envers l'IA générative s'ajoute à la pression concurrentielle déjà présente. Seule une marque établie (ex. Xfer/Serum) peut se permettre de ne jamais solder.
- **Abonnement vs achat perpétuel** : **l'abonnement pur est à haut risque réputationnel** sans marque forte — précédent Waves Audio (2023, tollé massif, retour en arrière forcé) et Minimal Audio *Current* (a dû ajouter une option perpétuelle après critique généralisée). Le grief porte sur la perte de l'option de **posséder** le logiciel, plus que sur l'abonnement en soi.
- **Bundles/Black Friday** : aucune étude ne mesure l'effet sur la valeur perçue à long terme dans l'audio ; risque documenté par analogie (jeu vidéo) : revente de clés par des agrégateurs tiers non contrôlés — privilégier bundles via sa propre boutique ou un revendeur de confiance.

## 11.2 Marketing et lancement

- **Aucune donnée de ROI presse/influenceurs pour l'audio** ; par analogie jeu vidéo indé (un créateur reçoit ~50 sollicitations/mois) : cibler peu de créateurs pertinents en amont plutôt que solliciter en masse au lancement.
- **Programmes d'affiliation audio existants et actionnables** : 5% (Spitfire) à 30% (RoEx) de commission, ~20% (Sonarworks, Auphonic), 10% (Apogee).
- **Go-to-market "gratuit d'abord"** : bien documenté dans l'écosystème WordPress, **mais aucun cas chiffré trouvé pour l'audio** — transposition plausible, pas un fait établi.

## 11.3 Licence et anti-piratage

- **Aucune protection anti-piratage n'est infranchissable** (consensus forums : "tout plugin à succès finit cracké"). Pour un petit éditeur, une protection légère (activation en ligne simple) est probablement préférable à iLok/dongle — un représentant PACE situe lui-même la pertinence économique d'iLok "au-delà de quelques centaines de dollars" de prix produit, un seuil au-dessus du positionnement probable d'un nouvel entrant.
- **Système de licence et transition essai→achat** : gérer proprement pour que l'utilisateur n'ait pas l'impression de "racheter" ce qu'il a déjà testé (friction réelle documentée sur les forums).

## 11.4 Support et maintenance

- **Fenêtre de support à définir et publier explicitement** : les pratiques varient énormément (Plugin Alliance : version actuelle -3 ; Mixwave : plancher bas macOS 10.13 ; d'autres couvrent 12 mois post-sortie). **Choix stratégique assumé, pas contrainte technique** — à écrire noir sur blanc.
- **Mécanisme de mise à jour** : vérification intégrée au plug-in, gestionnaire d'installation dédié, ou téléchargement manuel — décider avant la release.
- **Archivage des versions legacy** : garder les anciens installeurs accessibles (u-he, Image-Line, Sonnox le font sans support actif).
- **Documentation utilisateur** : manuel accessible depuis fiche produit, espace compte, et idéalement livré localement dans le dossier d'installation.

## 11.5 TVA, fiscalité internationale, RGPD

- **TVA UE** : depuis 2015, obligation de collecter la TVA du client et de la reverser (règle EU-VAT-MOSS). **Solution standard** : Merchant of Record (FastSpring, Paddle) qui gère calcul/collecte/versement contre commission (~5% + 0,50$/transaction chez Paddle, FastSpring légèrement plus cher — chiffres non vérifiés officiellement). **Attention** : Paddle est contesté par un concurrent sur son statut de MoR "complet" — vérifier les conditions actuelles directement.
- **Sales tax US** : pas de taxe fédérale sur les biens numériques, chaque État a sa propre règle. Seuil de nexus économique post-*Wayfair* ~100 000$/an ou 200 transactions par État — à suivre par État dès que le volume devient significatif si vente en direct (hors marketplace facilitatrice de taxe). **Montage fiscal transfrontalier précis = expert-comptable international, pas une recherche web.**
- **RGPD et télémétrie d'activation** : schéma de conformité courant = base légale d'**intérêt légitime** (protection IP, suivi d'usage) plutôt que consentement explicite, mais **transparence obligatoire** dans la politique de confidentialité. Option "non phone-home" à envisager pour les utilisateurs soucieux de leur vie privée. **Leçon du cas Audacity (2021)** : un changement de politique de confidentialité a déclenché une accusation publique de "spyware" sur un simple UUID — toute télémétrie doit être **opt-in et annoncée dès la v1.0**, jamais ajoutée silencieusement après coup.
- **European Accessibility Act (directive UE 2019/882)** : en application pour le secteur privé depuis le **28 juin 2025**. Exemption micro-entreprise existe (<10 salariés, CA/bilan ≤2M€), **mais les sources se contredisent sur si elle couvre les produits ou seulement les services**, et aucune source ne confirme si un plugin téléchargeable entre dans la liste fermée de l'Annexe I. **Nécessite une lecture juridique directe du texte ou un avocat spécialisé droit numérique UE — pas tranchable par recherche web.**
- **Section 508 (US)** : ne lie pas les éditeurs privés (encadre seulement les achats fédéraux).

## 11.6 Droit de rétractation et remboursements

- **UE/EEE/UK** : droit de rétractation de 14 jours sur le numérique, qui s'éteint dès consentement explicite du client à la livraison immédiate + début d'utilisation/activation/téléchargement. **Nouvelle directive (UE) 2023/2673, en vigueur depuis le 19 juin 2026** : ajoute une exigence de fonction de rétractation en ligne. Le consentement **ne peut pas annuler les droits légaux impératifs** — ne pas copier aveuglément une politique de revendeur de clés contestée (cas Steam critiqué).
- **Royaume-Uni** : régime proche de l'UE (14 jours, Consumer Contracts Regulations 2013).
- **États-Unis** : **aucune règle fédérale claire** pour les biens numériques téléchargés (le Cooling-Off Rule FTC vise les ventes physiques en personne).
- **Canada** : patchwork provincial (Québec 30 jours sous conditions, Ontario diffère) — pas de règle fédérale uniforme.
- **Chargebacks** : quasi aucune donnée fiable trouvée sur la gestion anti-fraude spécifique aux plugins — conserver les preuves de livraison/logs d'activation pour répondre aux litiges de prestataires de paiement.

## 11.7 Export control (EAR, chiffrement)

- Si le système de licence utilise du chiffrement, il tombe potentiellement sous les ECCN 5A002/5D002 du règlement US EAR — mais une voie **"mass market"** replace la plupart des produits grand public sous ECCN 5A992/5D992, **hors du régime de licence lourd**.
- Démarche : **auto-classification** d'abord, puis si applicable un **rapport annuel d'auto-classification** sous "License Exception ENC" suffit — **pas une licence d'exportation individuelle par vente**.
- Rien trouvé de spécifique aux clés d'activation ou à la livraison SaaS. Probablement mass-market classique si chiffrement standard (HTTPS, vérification de signature) — **non vérifié comme avis juridique**.

## 11.8 Responsabilité produit et assurance

- **Une clause de limitation de responsabilité dans l'EULA réduit mais n'élimine pas l'exposition** en cas de dommage matériel/corporel causé par un bug (ex. volume incontrôlé endommageant du matériel) — une décision fédérale US de 2010 a écarté une telle clause en cas de négligence grave. La littérature juridique reconnaît elle-même peu de précédents applicables au logiciel. **Avis juridique professionnel requis**, jurisprudence rare et très dépendante des faits/juridiction.
- **Assurance E&O (errors & omissions)** : existe, coûte ~100-1500$/an selon les sources, mais c'est surtout une exigence **contractuelle** (imposée par un partenaire/éditeur) plutôt qu'une obligation légale. Avis partagés sur son intérêt pour un solo dev rarement poursuivi — décision à prendre avec un courtier assurance spécialisé tech.

---

# PARTIE 12 — Organisation et cycle de vie long terme

## 12.1 Composition d'équipe

- **64% des éditeurs démarrent en solo** (enquête Moonbase 2025, 95 répondants, échantillon auto-sélectionné et petit — à prendre avec prudence), 21% gagnant 20 000-100 000$/an.
- **Le design UI/UX est systématiquement la compétence la plus externalisée** — un marché de freelances spécialisés "Audio Plugin GUI Designer" existe (Fiverr, forum JUCE), signe que c'est un vrai point faible reconnu des devs DSP.

## 12.2 Git et communication roadmap

- **Aucun workflow Git officiel standardisé pour JUCE** : la communauté recommande d'épingler JUCE par tag/submodule/CPM plutôt que suivre `develop` en continu. **Aucune pratique documentée de "branches de release séparées par format"** (VST3/AU/AAX/CLAP) trouvée.

## 12.3 Fin de vie produit

- **La fin de vie se traduit le plus souvent par une dégradation progressive mal communiquée, pas une annonce formelle** : Soundspot a cessé ses mises à jour sans annonce officielle ; Dear Reality a au contraire distribué un installeur libéré de son gestionnaire de licence avant fermeture (bonne pratique rare).
- **iLok ajoute un risque indépendant de la santé de l'éditeur** : une mise à jour de l'iLok License Manager a supprimé des licences clients (incident documenté).
- **Prévoir dès la conception un engagement de sortie** (installeur sans DRM en cas de cessation d'activité) — pratique de bon sens absente de toute norme du secteur.

## 12.4 Compatibilité OS/DAW sur plusieurs années

- **Ruptures de compatibilité macOS récurrentes mais irrégulières** : Catalina (2019), Ventura, Sonoma 14.4 (mars 2024, plugins AU protégés iLok crashant sur Apple Silicon), Sequoia 15.4 (2025). **Apple ne publie aucune politique de compatibilité formelle** — responsabilité implicitement renvoyée aux éditeurs tiers. Budgéter une charge de maintenance quasi certaine à chaque sortie majeure d'OS.
- **Pas de norme unique de support des versions obsolètes** : chaque éditeur fixe son propre seuil (choix stratégique, pas contrainte technique).

## 12.5 Communauté et fidélisation

- Discord largement utilisé pour bêta-test/early access, **mais aucune donnée ne relie cette présence à une métrique de rétention mesurée**. Risque de perception négative si contenu gratuit réservé aux membres (barrière d'accès déguisée — cas documenté).

## 12.6 Burnout du porteur solo

- **Aucune étude ne documente spécifiquement le burnout des développeurs de plugins audio**, mais le recoupement entre threads KVR sur des projets abandonnés "en silence", les chiffres de revenus Moonbase, et la littérature générique du solo-fondateur ("CEO, CTO, CMO et support en même temps") suggère un risque réel et cumulatif. **À anticiper dans le business plan comme question de viabilité du support sur plusieurs années**, pas seulement du développement initial. (Une statistique "90% burnout en 1 an" circule en ligne sans source identifiée — ne pas la reprendre comme fait.)

## 12.7 Transition v1→v2 payante

- **Le ressentiment client vient de l'ambiguïté des règles d'éligibilité, pas du principe de faire payer la v2** : Arturia et discoDSP ont généré de la frustration par des règles floues/changeantes. Glitchmachines a évité tout risque en faisant coexister v1 et v2 comme produits séparés (bonne pratique).

---

# PARTIE 13 — Plateformes émergentes : opportunités en trompe-l'œil

## 13.1 IA/ML embarquée

- **Marché déjà concurrentiel en 2025-2026** pour la séparation de stems en plugin (LALAL.AI, iZotope Photon, Zplane PEEL Stems 2, Acon Digital Remix, LANDR). Un nouvel entrant solo aurait du mal à rivaliser sans modèle propriétaire différenciant. **Opportunité réaliste : niches** (ampli-modeling signature, effets créatifs neuronaux type RAVE/BRAVE) plutôt que séparation généraliste.
- **Distribution de modèles volumineux non gérée par les formats classiques** (VST3/AU/CLAP/AAX ne gèrent pas le téléchargement de poids de modèles) — nécessite une infrastructure séparée.

## 13.2 Web-based audio

- **Pas une alternative commerciale crédible** : Web Audio Modules (WAM) techniquement mature (10 ans) mais API 2.0 toujours "alpha" sur npm, aucune marketplace commerciale identifiée. Les navigateurs ne peuvent structurellement pas exécuter de code binaire natif arbitraire.

## 13.3 DAW cloud/collaboratif

- **BandLab, Soundtrap ne supportent pas les plugins tiers natifs** fin 2025/début 2026. Une annonce de partenariat Soundtrap-Antares existe mais sa date n'a pas pu être confirmée fiablement. **Aucun SDK public ouvert identifié — pas un canal actionnable aujourd'hui.**

## 13.4 Matériel DSP embarqué

- **UAD, Neural DSP, Positive Grid fonctionnent sur des partenariats fermés et sélectifs, pas sur un SDK public.** Le programme "Direct Developer" d'UA (SPL, Brainworx, Sonnox) et les modèles signature-artiste de Neural DSP/Positive Grid ne constituent **pas un canal ouvert à un développeur solo** sans relation commerciale directe préexistante.

## 13.5 Spatial audio (Dolby Atmos, Ambisonics)

- **Marché de niche actif, mais passe très majoritairement par des wrappers tiers** (Fiedler Audio Armada encapsule n'importe quel VST3 en multicanal) plutôt que par un SDK Dolby public documenté. Écosystème Ambisonics ouvert disponible (SPARTA, ICST, Blue Ripple O3A). Plus intéressant de viser la compatibilité avec ces wrappers que de développer un plugin Atmos natif.

## 13.6 Streaming/broadcast (OBS, vMix)

- **Pas un écosystème de développement distinct** : vMix supporte nativement tout VST3 64-bit ; OBS passe par le pont tiers atkAudio. Un VST3 déjà développé pour la musique y est automatiquement compatible, sans architecture spécifique à construire — positionnement marketing plus qu'opportunité technique nouvelle.

---

# PARTIE 14 — Synthèse : ce qui change la décision

Le fil conducteur de l'audit final n'est pas un angle unique mais une **lacune structurelle commune : presque rien n'est documenté sur ce qui se passe entre le lancement et l'arrêt du produit** — versionnage d'état sur plusieurs années, maintenance OS quasi annuelle, fin de vie non planifiée, burnout du porteur solo. Un développeur qui budgète uniquement le coût de développement initial sous-estime structurellement l'effort réel : la charge documentée (support, migrations macOS, gestion de licences) se prolonge sur toute la durée de vie commerciale du produit.

Sur le plan légal, l'**European Accessibility Act** et la **responsabilité produit en cas de dommage matériel** sont les deux expositions les plus susceptibles de changer concrètement la rédaction de l'EULA et le choix du marché cible — et ce sont précisément les deux points que la recherche web ne peut pas trancher seule.

Enfin, la tentation de chercher une opportunité différenciante dans les plateformes émergentes (web audio, DAW cloud, matériel DSP) doit être neutralisée : aucune de ces trois voies n'offre aujourd'hui de canal de revenu ouvert à un développeur indépendant sans relation commerciale préexistante. La vraie fenêtre d'opportunité technique de la période — l'**ouverture du SDK VST3 sous licence MIT en octobre 2025** — porte sur un format déjà maîtrisé plutôt que sur un nouvel écosystème à conquérir.

---

# PARTIE 15 — Priorités de recherche complémentaire

## 15.1 Trouvable par recherche web ciblée (sources officielles)
- Documentation officielle PipeWire sur le modèle de threading temps réel (vs JACK).
- Statut actuel de la spécification CLAP sur le dépôt GitHub officiel.
- Lecture directe du texte de la directive UE 2019/882 (Annexe I) pour vérifier si un logiciel téléchargeable y figure explicitement — première étape avant un avis d'avocat.
- Vérification État par État (US) des règles de sales tax sur les logiciels téléchargés, et règles d'accessibilité UK post-Brexit.
- Documentation JUCE sur les formats numériques régionaux, doc Apple sur la localisation AU.

## 15.2 Nécessite un avis professionnel
- Qualification d'un plugin audio téléchargeable au regard de l'Annexe I de l'EAA — **avocat spécialisé droit numérique UE**.
- Exposition réelle à la responsabilité du fait des produits — **avocat**.
- Montage fiscal transfrontalier complet — **expert-comptable/fiscaliste international**.
- Clauses de cession de droits dans les contrats freelances — **avocat local**.
- Opportunité de l'assurance E&O — **courtier assurance spécialisé tech**.
- Dépôt de marque effectif — **avocat en propriété intellectuelle** (la recherche d'antériorité initiale peut être faite soi-même).

## 15.3 Nécessite un cas d'usage concret
- Devis réels auprès de développeurs JUCE freelances pour un budget crédible.
- Conditions développeur exactes de Plugin Boutique et Splice — inscription vendeur ou contact direct.
- Conditions d'admission au programme UAD Direct Developer et au programme développeur Dolby Atmos — contact direct.
- ROI réel d'une campagne presse/influenceurs audio — interviewer directement des développeurs l'ayant fait.

## 15.4 Nécessite une expérimentation directe
- Protocole ABX maison pour valider perceptuellement son propre algorithme DSP.
- Profiling mémoire sur session simulée de plusieurs heures (Instruments/Valgrind).
- Benchmark comparatif RTNeural vs anira vs Neutone sur un modèle identique.
- Test réel du go-to-market "gratuit d'abord" (mesure du taux de conversion).
- Test de positionnement prix de lancement (pré-commandes, A/B).

---

*Document compilé à partir de recherches web menées en novembre 2026. Les informations datées ou contestées sont signalées comme telles dans le texte ; aucune n'a été présentée comme certaine quand la source elle-même exprimait un doute.*
