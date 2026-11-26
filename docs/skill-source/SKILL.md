---
name: skills-creation-plugins-vst
description: Connaissances de référence pour accompagner la conception, le développement, la validation et la commercialisation de plug-ins audio (VST3/AU/CLAP/AAX/AUv3). Charge ce skill dès que l'utilisateur parle de créer, développer, tester, déboguer, valider, packager, vendre ou maintenir un plug-in audio/VST/AU/CLAP, même s'il ne mentionne pas explicitement JUCE, un format précis ou le mot "plugin" — des formulations comme "je veux faire un compresseur", "comment je code un synthé", "pourquoi mon plugin crashe dans Logic", "comment je vends mon effet audio" ou "mon automation VST3 casse" doivent aussi déclencher ce skill. Couvre le pipeline technique complet (formats, temps réel, mesures, tests, CI/CD, signature), le business (pricing, distribution, RGPD, TVA) et le cycle de vie long terme (maintenance, fin de vie, support). Issu d'un audit de recherche approfondi en français pour un producteur de musique professionnel.
---

# Création de plug-ins audio VST3/AU/CLAP/AAX — Mémoire de référence

Ce skill condense une recherche approfondie (recherche initiale + 5 tours d'approfondissement + audit indépendant par 5 sous-agents) sur tout ce qui entoure la création commerciale d'un plug-in audio. Le détail complet, avec toutes les sources citées, est dans `references/guide-complet.md` (15 parties). **Lis ce fichier de référence dès que la question posée dépasse la checklist ci-dessous** — ce SKILL.md n'est qu'un résumé actionnable, pas la connaissance complète.

Le style attendu avec cet utilisateur : français, direct, pragmatique, solution en premier, détails techniques exploitables (chiffres, outils, étapes), tableaux et listes plutôt que prose. Pas de blabla introductif.

## Comment utiliser ce skill

1. Identifie où se situe la question de l'utilisateur dans le cycle AVANT / PENDANT / APRÈS ci-dessous.
2. Réponds directement avec les points clés pertinents de ce résumé.
3. Si la question demande plus de profondeur (code précis, chiffres, source à citer, sujet non couvert ici), ouvre `references/guide-complet.md` et cherche la partie correspondante (numérotées 1 à 15, table des matières implicite via les titres `# PARTIE N`).
4. Si un sujet n'est couvert ni ici ni dans la référence, dis-le clairement plutôt que d'improviser — plusieurs sujets de ce domaine (qualification juridique précise, budget de développement réel, conditions commerciales des marketplaces) n'ont volontairement **pas** de réponse ferme dans la recherche parce qu'ils nécessitent un avis professionnel, un devis direct, ou une expérimentation — voir la section "Limites connues" en fin de ce fichier.

---

## AVANT de coder

- **Prototypage** : valider l'algo en Max/MSP (gen~), Python/NumPy ou MATLAB avant tout C++. `gen-dsp` exporte un patch Max vers VST3/AU/CLAP/LV2 directement.
- **Marché** : aucune donnée de taille de marché fiable (estimations divergeant d'un facteur ~9 selon les sources) — ne jamais citer un chiffre de marché sans réserve explicite.
- **Nom du produit** : vérifier une marque déposée avant de figer le nom (précédent réel : Audio Damage a dû renommer "Reverence" en "ADverb"). Recherche d'antériorité USPTO classe 9 en premier réflexe.
- **Droit** : le client achète une **licence d'usage**, jamais le logiciel — formuler l'EULA ainsi. Vérifier la licence de chaque dépendance (JUCE GPLv3 vs commercial selon le CA, obligations de divulgation de code si GPL).
- **Brevet vs secret commercial** sur un algo original → question pour un avocat IP, pas une réponse de recherche.

## PENDANT — Framework et formats

| Format | Plateformes | Remarque clé |
|---|---|---|
| VST3 | Win/macOS/Linux | **SDK open source MIT depuis la v3.8.0 (oct. 2025)** — majeur |
| AU | macOS | Validation stricte via `auval` |
| CLAP | Win/macOS/Linux | Support hôte inégal, pas de maj majeure de spec en 2025-2026 |
| AAX | Win/macOS | Pro Tools only, PACE/Eden, Avid Alliance Partner Program requis |
| AUv3 | iOS/iPadOS | Doit être livré dans une app sandboxée, jamais seul |

**Framework** : JUCE + CMake par défaut (vérifier la licence selon le CA). Alternatives : iPlug2 (léger), nih-plug (Rust), DPF (ISC, Linux).

## PENDANT — Règles temps réel (le plus de bugs viennent de là)

**Interdit dans `processBlock`** : allocation mémoire (`new`/`malloc`/`std::vector::push_back`/`std::string`), mutex/lock, I/O (fichiers, logs), exceptions, trig recalculé par sample, accès direct à l'UI.

Checklist non négociable :
- Buffers de taille variable gérés (1 → maxBlock), jamais de taille fixe supposée.
- `reset()` vide tout état interne (sinon clics au redémarrage).
- Paramètres lissés (`SmoothedValue`, 5-20ms) contre le zipper noise.
- Latence déclarée en **entier** via `setLatencySamples()` si oversampling/lookahead.
- **ID de paramètre jamais renommé ni réordonné après release** (casse presets + automation + mapping cross-format).
- État versionné manuellement (`uint32 stateVersion` en préfixe du blob) — **aucun format n'a de versionnage natif**.
- Pas d'état `static`/global partagé entre instances (casse dès 2 instances chargées).
- `isNonRealtime()` : le DSP doit rester déterministe en rendu offline.
- Initialisation rapide obligatoire : un constructeur lent ou une licence réseau bloquante peut déclencher le timeout de scan d'un DAW et blacklister le plugin.
- FTZ/DAZ + garde-fous NaN/Inf en entrée (surtout chaînes récursives).

Détail complet (MIDI/voice stealing/MPE, threads temps réel par OS, bugs cross-format VST3/AU/CLAP, oversampling, ARA, scan/blacklist DAW) → **Partie 2 de la référence**.

## PENDANT — Mesures et validation

Mesures clés : CPU (plusieurs SR/buffer sizes), 0 allocation sur l'audio thread, latence = valeur déclarée, THD+N, aliasing, null test (−90dBFS), déterminisme, round-trip d'état au bit près, pas de pic CPU sur denormals, pas de NaN aux extrêmes.

Outils : **pluginval niveau 5+** (VST3/AU/VST2), **auval** (AU macOS, obligatoire), **clap-validator**, sanitizers (ASan/UBSan/TSan) en CI.

CI/CD : matrice GitHub Actions macOS/Windows, universal binary (`CMAKE_OSX_ARCHITECTURES="arm64;x86_64"`), validateur VST3 Steinberg + pluginval sur chaque PR.

Matrice de test DAW minimale : Ableton, Logic (AU le plus strict), Cubase, Reaper, Bitwig, Studio One (piège : matching de preset par nom, pas par ID), Pro Tools si AAX.

Détail complet (ABX perceptuel, gestion mémoire, Linux/sandboxing, accessibilité, i18n, SIMD, crash reporting) → **Parties 3, 4, 5, 6 de la référence**.

## PENDANT — Signature et distribution technique

- macOS : Developer ID Application (99$/an), notarisation (`notarytool`, staple sur chaque bundle, pas le ZIP).
- Windows : certificat EV/Azure Trusted Signing, signer les DLL ET l'installeur (sinon Defender râle).
- AAX : PACE/Eden en plus du signing standard.
- Licence : iLok (seuil de pertinence économique situé par PACE lui-même "au-delà de quelques centaines de dollars" de prix produit) ou activation en ligne légère — **aucune protection n'est infranchissable**, choisir en fonction du prix cible.

Détail complet → **Partie 7 de la référence**.

## APRÈS — Business, pricing, distribution

- **Démo/trial** quasi obligatoire pour convertir — la fiche produit seule ne suffit pas.
- **Prix de lancement bas structurel pour un inconnu** (sous 30-50$) : pression du marché + méfiance anti-IA générative. Seule une marque établie peut se permettre de ne jamais solder.
- **Abonnement pur = risque réputationnel élevé** sans marque forte (précédents Waves 2023, Minimal Audio *Current* — tous deux forcés de faire machine arrière). Privilégier perpétuel ou hybride pour un premier produit.
- **Merchant of Record (FastSpring/Paddle)** pour gérer la TVA UE automatiquement — vérifier les conditions exactes et la commission (~5-15%) directement, pas de confirmation fiable trouvée en recherche.
- Conditions développeur Plugin Boutique/Splice (commission, exclusivité) **non publiques** — à obtenir par inscription vendeur directe.
- Affiliation : 5-30% de commission selon le partenaire, actionnable dès le lancement.

Détail complet (RGPD/télémétrie, droit de rétractation UE, export control EAR, responsabilité produit, assurance E&O, fiscalité transfrontalière) → **Partie 11 de la référence**.

## APRÈS — Cycle de vie long terme (le plus sous-estimé)

- **Maintenance macOS quasi annuelle obligatoire** : chaque sortie majeure d'OS (Sonoma 14.4, Sequoia 15.4...) a cassé des plugins existants par le passé, sans politique de compatibilité formelle d'Apple.
- **Fin de vie à planifier dès la conception** : prévoir un installeur sans DRM en cas de cessation d'activité (bonne pratique rare mais existante — cas Dear Reality vs. cas Soundspot qui a juste arrêté silencieusement).
- **iLok ajoute un risque indépendant de la santé de l'éditeur** (incident réel : mise à jour ayant supprimé des licences clients).
- **64% des éditeurs démarrent en solo** (dev + UI/UX + business) — le design UI/UX est la compétence la plus systématiquement externalisée, signe d'un vrai point faible reconnu.
- **Transition v1→v2 payante** : le ressentiment vient de règles d'éligibilité floues, pas du principe de payer — faire coexister les deux versions comme produits séparés évite ce risque (cas Glitchmachines).
- **Burnout du porteur solo** : pas d'étude dédiée au secteur, mais risque réel documenté indirectement — à budgéter comme un vrai facteur de viabilité, pas juste le coût de dev initial.

Détail complet → **Partie 12 de la référence**.

## Plateformes émergentes — à ne PAS surestimer comme opportunité

IA/ML embarquée (marché déjà concurrentiel, niche réaliste seulement), web audio (pas viable commercialement), DAW cloud (aucun SDK ouvert), matériel DSP type UAD/Neural DSP (partenariats fermés, pas un canal solo). **Aucune de ces voies n'offre de canal de revenu ouvert à un indépendant sans relation commerciale préexistante** — ne pas chercher là une différenciation facile. Détail → **Partie 13 de la référence**.

---

## Limites connues (ne pas improviser sur ces points)

Ces sujets n'ont **pas** de réponse ferme dans la recherche, et doivent être présentés comme tels à l'utilisateur plutôt que comblés par une supposition :

- **Qualification exacte d'un plugin audio au regard de l'European Accessibility Act (UE, en vigueur depuis juin 2025)** — avocat spécialisé droit numérique UE requis.
- **Responsabilité produit en cas de dommage matériel causé par un bug** — jurisprudence rare, avocat requis.
- **Budget de développement réel d'un plugin compétitif** — les seules fourchettes publiques trouvées (300-2000$) sont jugées non fiables par la recherche elle-même ; demander un devis réel à un développeur JUCE freelance.
- **Montage fiscal transfrontalier** (sales tax US par État, double imposition) — expert-comptable international requis.
- **Conditions commerciales exactes de Plugin Boutique/Splice** — non publiques, contact direct nécessaire.

Si l'utilisateur pose une question qui tombe dans une de ces zones, réponds avec ce que la recherche a trouvé (souvent : "aucune source fiable"), puis oriente-le vers le type de professionnel ou de démarche concret nécessaire — ne invente jamais un chiffre ou une certitude juridique qui n'existe pas dans la référence.
