# Angles juridiques/conformité manquants — création commerciale de plug-ins audio (VST3/AU/CLAP/AAX)

Note méthodologique : ce document est une synthèse de recherche web, pas un avis juridique. Chaque fois qu'un sujet dépend fortement de la juridiction, du statut exact de l'entreprise ou des faits précis (contrat, dommage, taille d'entreprise), cela est signalé explicitement et renvoie à la nécessité de consulter un professionnel (avocat, expert-comptable, courtier en assurance). Les forums (KVR Audio, etc.) ne sont cités qu'à titre anecdotique, jamais comme source de droit.

---

## 1. Marque et nom commercial (trademark) pour le plugin/l'entreprise

### Conclusion
Un nom de plugin ou d'éditeur peut entrer en conflit avec une marque déjà déposée même dans un domaine voisin (pas seulement un concurrent direct en VST), et le dépôt auprès de l'USPTO (ou de l'EUIPO en Europe) suit une logique de classes de produits — pour un plugin téléchargeable, c'est la classe 9 (logiciel téléchargeable/enregistré) qui s'applique, la classe 42 concernant plutôt le SaaS/service en ligne. Une recherche d'antériorité (clearance search) est recommandée avant tout lancement commercial, mais elle ne garantit jamais la disponibilité définitive du nom.

### Constats sourcés
- La classe 9 de la classification de Nice couvre généralement les logiciels vendus ou fournis sous forme téléchargeable ou enregistrée ; un logiciel fourni comme service en ligne (SaaS) relève plutôt de la classe 42, et une société peut déposer dans les deux classes si elle propose les deux types de produits — [UpCounsel – Trademark Class 9](https://upcounsel.com/trademark-class-9) ; [SecureMark USA – How to Trademark a Software Company Name](https://securemarkusa.com/how-to-trademark-a-software-company-name/)
- L'USPTO recommande explicitement de faire une recherche de disponibilité (clearance search) dans sa base avant dépôt, pour vérifier qu'une marque n'entre pas en conflit avec des demandes ou enregistrements antérieurs ; les recherches par mot exact, puis variantes orthographiques et troncatures, sont conseillées — [USPTO – Federal trademark searching](https://www.uspto.gov/trademarks/search/federal-trademark-searching)
- Une recherche USPTO ne suffit pas à établir la disponibilité réelle d'un nom : des droits de marque « common law » (usage non enregistré) peuvent exister localement ; l'USPTO lui-même recommande d'élargir la recherche aux registres d'État, aux registres de noms d'entreprise et à Internet — [USPTO – Federal trademark searching](https://www.uspto.gov/trademarks/search/federal-trademark-searching)
- Précédent concret dans l'industrie des plugins : Audio Damage a renommé volontairement son plugin de reverb « Reverence » en « ADverb » après un conflit de nom avec une société plus importante, et a fourni les nouveaux installeurs aux clients existants — [KVR Audio News](https://www.kvraudio.com/news/audio_damage_renames_reverence_as_adverb_10506)
- Un enregistrement de marque pour un logiciel téléchargeable peut être opposé à un nom similaire même pour un type de logiciel différent ; une marque antérieure peut être citée contre une demande ultérieure même quand les produits diffèrent — [Mondaq / Tramatm – Is your business name already taken?](https://www.tramatm.com/blog/category/legal/is-your-business-name-already-taken-how-to-avoid-trademark-conflicts-before)
- Steinberg détient la marque « VST » et impose des règles d'usage précises : le nom du produit ne peut faire référence à la compatibilité VST que si « VST » apparaît en texte brut accompagné du logo « VST Compatible » officiel à proximité immédiate — [Steinberg – VST3 Dev Portal, Usage guidelines](https://steinbergmedia.github.io/vst3_dev_portal/pages/VST+3+Licensing/Usage+guidelines.html)
- Steinberg a aussi fait valoir ses droits sur « VST » via une procédure de règlement de noms de domaine (WIPO) contre des sites utilisant abusivement ce nom — [TorrentFreak – Steinberg Wins WIPO Domain Dispute](https://torrentfreak.com/steinberg-wins-wipo-domain-dispute-against-vst-plugin-pirate-sites-210625/)

### Déductions
- Pour un développeur solo, le risque de conflit de nom n'est pas purement théorique dans l'écosystème des plugins audio : il existe déjà un précédent de renommage forcé (Audio Damage/ADverb) et des discussions récurrentes sur KVR Audio quand un nouveau plugin reprend un nom déjà utilisé (ex. thread sur « Bloom » d'UVI) — à traiter comme un risque commercial réel, pas seulement théorique.
- Même sans déposer la marque soi-même, il est prudent de vérifier l'absence de conflit (recherche USPTO/EUIPO + recherche sur KVR/Plugin Boutique/Splice + recherche Google) avant de fixer le nom définitif du produit et de l'entreprise, car changer de nom après lancement a un coût (réécriture d'installeurs, perte de référencement, confusion client).
- Utiliser le terme « VST » dans le nom ou le marketing du produit doit respecter les règles d'usage imposées par Steinberg (marque déposée), distinctes du simple fait de développer un plugin au format VST3.

### Lacunes
- Aucune source trouvée ne chiffre précisément le coût et le délai d'un dépôt de marque USPTO actualisé pour 2026 (un chiffre de 350 $ par classe est mentionné mais provient d'un service commercial, pas de l'USPTO directement — à vérifier sur uspto.gov).
- Pas de données trouvées sur la fréquence des litiges de marque *spécifiquement* dans l'industrie des plugins audio (au-delà du cas Audio Damage et des discussions anecdotiques KVR) — gap réel, pas seulement une question de recherche insuffisante.
- Aucune information trouvée sur le dépôt de marque côté EUIPO (Union européenne) ou INPI (France) spécifiquement pour un éditeur de plugin — recherche non menée en détail, à creuser si le développeur est basé en UE.

---

## 2. Assurance professionnelle (responsabilité civile professionnelle / Errors & Omissions)

### Conclusion
L'assurance « Tech E&O » (errors and omissions / professional liability) existe et est couramment proposée aux développeurs de logiciels indépendants, mais son caractère « nécessaire » dépend surtout d'exigences contractuelles (ex. imposée par un partenaire ou un distributeur) plutôt que d'une obligation légale générale ; les avis divergent sur son intérêt réel pour un développeur solo rarement poursuivi.

### Constats sourcés
- L'assurance E&O (« tech professional liability ») aide à couvrir les frais de défense juridique, transactions et jugements lorsqu'un client affirme qu'une erreur du développeur lui a causé un préjudice ; certaines polices peuvent être étendues à la responsabilité liée à la propriété intellectuelle et aux médias — [Insureon – Software Developer/Programmer Insurance](https://insureon.com/technology-business-insurance/software-developers)
- Les coûts varient selon les sources : une plateforme indique une moyenne de 111 $/mois (≈1 330 $/an) pour l'E&O des développeurs de logiciels ; une autre indique des limites de couverture de 100 000 $ à 3 millions $ avec des primes à partir d'environ 25,83 $/mois — chiffres à prendre comme ordre de grandeur, pas comme référence fixe — [TechInsurance – Professional liability insurance for software developers](https://www.techinsurance.com/blog/professional-liability-insurance-for-software-developers/) ; [Insureon – Cost](https://www.insureon.com/technology-business-insurance/software-developers/cost)
- Dans l'industrie du jeu vidéo, l'E&O est très souvent exigée contractuellement, notamment entre éditeurs et développeurs ; les contrats clients demandent souvent une preuve d'assurance, et son absence peut faire perdre des contrats ou partenariats — [IGDA – Protecting the Games Industry](https://igda.org/?p=6883)
- Avis divergent (anecdotique, forum) : un commentateur sur CodeProject estime que, les développeurs indépendants étant rarement poursuivis, la prime peut ne pas être rentable — [CodeProject forum](https://forum.codeproject.com/post/3729858)

### Déductions
- Pour un développeur solo vendant directement en B2C (sans distributeur exigeant une preuve d'assurance), l'E&O n'est probablement pas une obligation légale mais un choix de gestion du risque — à mettre en balance avec le coût (souvent modeste, de l'ordre de quelques centaines à ~1 500 $/an) face à l'exposition potentielle (ex. clause de limitation de responsabilité dans l'EULA jugée inapplicable dans certains cas, cf. section 5 ci-dessous).
- Si le développeur solo passe par des marketplaces tierces (Plugin Boutique, Splice) ou signe un contrat de distribution, il est plausible que ces partenaires demandent une preuve d'assurance ou des garanties contractuelles — mais ceci n'a pas été confirmé directement dans les conditions publiques trouvées (voir section 8, lacune).

### Lacunes
- Aucune source trouvée ne confirme explicitement si Plugin Boutique, Splice, ou d'autres marketplaces de plugins audio *exigent* une preuve d'assurance E&O de leurs développeurs partenaires — question ouverte.
- Pas de données chiffrées trouvées spécifiquement pour le marché européen (primes, obligations) — la recherche s'est concentrée sur des sources américaines.

---

## 3. Accessibilité légale (obligations réglementaires, pas seulement techniques)

### Conclusion
Aux États-Unis, la Section 508 ne s'impose pas directement aux éditeurs privés — elle encadre les achats du gouvernement fédéral, donc un développeur ne vendant pas à des agences fédérales n'y est pas directement soumis, même si l'ADA (loi anti-discrimination plus large, sans norme technique propre) peut théoriquement s'appliquer aux logiciels/sites accessibles au public. Dans l'UE, l'« European Accessibility Act » (directive 2019/882) est entrée en application pour le secteur privé le 28 juin 2025 et pourrait concerner un éditeur de logiciel, mais une exemption existe pour les micro-entreprises — avec toutefois une ambiguïté documentée sur la question de savoir si cette exemption couvre les *produits* (comme un plugin vendu en téléchargement) ou seulement les *services*.

### Constats sourcés
- La Section 508 ne lie pas directement les entreprises privées ; elle oblige les agences fédérales américaines à considérer l'accessibilité lors de leurs achats logiciels, et les fournisseurs vendant à ces agences doivent parfois démontrer leur conformité via un VPAT (Voluntary Product Accessibility Template) — [Section508.gov](https://www.section508.gov/test/software/)
- L'ADA interdit la discrimination liée au handicap mais ne fixe pas elle-même de norme technique pour les logiciels/sites web ; les tribunaux et le Department of Justice l'ont appliquée en ligne, le DOJ ayant identifié les WCAG comme norme raisonnable (information rapportée par un blog vendeur, à vérifier auprès du DOJ directement) — [Deque – What is Section 508 and why does it matter?](https://www.deque.com/blog/what-is-section-508/)
- L'European Accessibility Act (Directive UE 2019/882) impose des exigences d'accessibilité au secteur privé pour la première fois, entrées en application le 28 juin 2025 ; une exemption existe pour les micro-entreprises — [CCPC Irlande – EAA becomes law in Ireland on 28 June 2025](https://www.ccpc.ie/business/?p=52419) ; [IBA – Digital accessibility France](https://www.ibanet.org/digital-accessibility-france)
- Définition de micro-entreprise (test cumulatif) : moins de 10 salariés ET un chiffre d'affaires annuel ou un bilan annuel ne dépassant pas 2 millions d'euros — [CCPC Irlande – Microenterprise Guidelines](https://ccpc.ie/business/?p=51685)
- Incohérence documentée entre sources sur la portée de l'exemption micro-entreprise : plusieurs sources affirment qu'elle ne couvre que les *services*, pas les *produits* (donc un éditeur de logiciel vendant un produit téléchargeable pourrait rester soumis même en étant micro-entreprise) ; le régulateur irlandais CCPC indique que « les obligations de l'EAA ne s'appliquent pas aux micro-entreprises fournissant des *services* » — sans trancher explicitement le cas des produits ; une source (accessible.org) se contredit elle-même sur ce point — [Taylor Wessing – Key EU accessibility act exemptions](https://www.taylorwessing.com/en/interface/2025/accessibility/key-eu-accessibility-act-exemptions-and-the-challenges-they-pose) ; [CCPC Irlande – Microenterprise Guidelines](https://ccpc.ie/business/?p=51685)
- La norme technique harmonisée EN 301 549 couvre plus que les sites web : sites, applications mobiles, logiciels (y compris applications de bureau, selon une source), matériel, documents électroniques ; la conformité à cette norme crée une présomption de conformité à l'annexe I de la directive mais ne la remplace pas totalement — [ETSI EN 301 549 V4.1.0 draft](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/04.01.00_20/en_301549v040100ev.pdf) ; [Acquia – EAA and EN 301 549 guide](https://www.acquia.com/blog/european-accessibility-act-and-en-301-549-your-complete-compliance-guide)
- Des périodes de transition existent pour certains produits/contrats de service déjà en cours, mais les sources divergent sur les dates exactes (2027 vs 2030 selon la source) — [Level Access – EAA compliance in 2026](https://www.levelaccess.com/blog/eaa-compliance-in-2026-how-enforcement-has-evolved-and-what-to-expect-next/)
- Mise en application : des régulateurs ont commencé des inspections de surveillance de marché et envoyé des demandes d'information formelles ; en Allemagne, un an après l'entrée en vigueur, pas encore d'action réglementaire publique mais des lettres d'avertissement privées étaient envoyées par des concurrents/associations de consommateurs (possible sous le droit de la concurrence déloyale) — [Taylor Wessing – EAA and BFSG recap](https://www.taylorwessing.com/en/insights-and-events/insights/2026/06/the-eaa-and-bfsg-recap-and-update) ; [Deloitte – EAA drives innovation](https://www.deloitte.com/lu/en/our-thinking/future-of-advice/European-accessibility-act-drives-innovation.html)

### Déductions
- Un développeur solo basé hors UE vendant uniquement en ligne à des clients privés n'est probablement pas directement concerné par la Section 508 (sauf vente à des agences fédérales américaines), mais pourrait l'être par l'EAA s'il vend à des consommateurs dans l'UE — la question clé non résolue est de savoir si un plugin audio vendu en téléchargement entre dans le champ des « produits » couverts par l'annexe I de la directive (qui liste des catégories précises : ordinateurs/OS, distributeurs automatiques, services de commerce électronique, etc.) ou s'il échappe à la liste fermée de produits visés. Cette qualification n'a pas pu être confirmée par la recherche et nécessite une lecture directe du texte de la directive (UE) 2019/882, idéalement avec un avis juridique.
- Même si l'éditeur est exempté comme micro-entreprise, le site e-commerce utilisé pour vendre le plugin (s'il s'agit d'un service de commerce électronique au sens de la directive) pourrait rester soumis à des obligations d'accessibilité distinctes de celles du logiciel lui-même.

### Lacunes
- Aucune source trouvée ne confirme explicitement qu'un plugin audio (VST/AU/CLAP/AAX) entre dans la liste fermée de produits/services couverts par l'annexe I de la directive EAA — à vérifier directement dans le texte officiel (Directive UE 2019/882) ou auprès d'un avocat spécialisé en droit numérique UE. C'est un point nécessitant un avis juridique professionnel plutôt qu'une réponse de recherche web.
- Pas de confirmation officielle (texte EUR-Lex) trouvée sur les dates exactes de transition pour les contrats en cours — seulement des sources secondaires discordantes.
- Aucune information trouvée sur une éventuelle obligation d'accessibilité équivalente au Royaume-Uni post-Brexit (Equality Act 2010 vs normes techniques) — recherche non menée, gap à combler si pertinent.

---

## 4. Protection des consommateurs hors UE : droit de rétractation pour biens numériques (US, UK, Canada)

### Conclusion
Le Royaume-Uni conserve, après le Brexit, un droit de rétractation de 14 jours pour le contenu numérique sous les Consumer Contracts Regulations 2013, mais ce droit s'éteint dès que le téléchargement commence si le consommateur a donné son consentement exprès et reconnu la perte de ce droit — un mécanisme très proche du régime UE déjà documenté. Les États-Unis n'ont pas d'équivalent fédéral clair pour les biens numériques (les règles FTC existantes, comme le « Cooling-Off Rule », visent les ventes physiques en personne, pas les téléchargements en ligne). Le Canada n'a pas de règle fédérale uniforme : la protection des consommateurs y est largement provinciale et varie (Québec, Ontario, etc.), sans règle claire et spécifique aux logiciels téléchargés identifiée dans la recherche.

### Constats sourcés
**Royaume-Uni**
- Sous les Consumer Contracts Regulations 2013, les consommateurs ont un droit de rétractation de 14 jours avec remboursement intégral pour le contenu numérique — [Which? – Consumer Contracts Regulations](https://www.which.co.uk/consumer-rights/regulation/consumer-contracts-regulations-ajWHC8m21cAk)
- Ce droit s'éteint dès le début du téléchargement, mais seulement si le consommateur a donné son consentement exprès et reconnu que son droit de rétractation (règlement 29(1)) serait perdu ; sans ce consentement, la période de 14 jours de réflexion s'applique toujours et le téléchargement n'est débloqué qu'à son issue — [Legislation.gov.uk – uksi/2013/3134/regulation/37](https://www.legislation.gov.uk/uksi/2013/3134/regulation/37)
- En cas de téléchargement défectueux, un remboursement, une réparation ou un remplacement peut être réclamé sous le Consumer Rights Act 2015 — [Which? – Can I cancel an online order?](https://www.which.co.uk/consumer-rights/advice/can-i-cancel-an-online-order)
- Un acheteur britannique conserve en principe ses droits de consommateur même en achetant auprès d'un vendeur basé à l'étranger, bien que l'application pratique soit plus difficile ; le paiement par carte de crédit peut offrir une protection supplémentaire via la Section 75 du Consumer Credit Act — [Which? – Can I cancel an online order?](https://www.which.co.uk/consumer-rights/advice/can-i-cancel-an-online-order)

**États-Unis**
- Le « Cooling-Off Rule » de la FTC donne 3 jours pour annuler certaines ventes conclues au domicile, au travail, ou dans un lieu temporaire du vendeur (hôtel, salon, foire) pour des achats ≥ 25 $ — son champ d'application est centré sur les ventes en lieu physique, donc son applicabilité à une vente de téléchargement en ligne n'est pas évidente et n'a pas pu être confirmée dans la recherche — [FTC Consumer – Buyer's remorse: when the FTC's Cooling-Off Rule may help](https://consumer.ftc.gov/articles/buyers-remorse-ftcs-cooling-rule-may-help)
- Il n'existe pas de règle fédérale claire équivalente au droit de rétractation UE/UK pour les biens numériques téléchargés aux États-Unis ; les lois des États peuvent, selon une source secondaire, permettre l'annulation de contrats pour davantage de types de biens/abonnements — information non confirmée précisément par État dans cette recherche — [FindLaw via FTC search results]

**Canada**
- Pas de règle fédérale uniforme ; la protection des consommateurs relève essentiellement des provinces — [Consumer Protection BC](https://www.consumerprotectionbc.ca/consumer-help/problem-with-an-online-purchase/)
- Au Québec, un délai de 30 jours après l'achat peut s'appliquer si le marchand ne transmet pas le contrat dans les 15 jours — [Office de la protection du consommateur (Québec)](https://www.opc.gouv.qc.ca/en/consumer/topic/purchase/online-purchase/cancelling)
- En Ontario, la Consumer Protection Act (2023) peut offrir des droits d'annulation pour certains contrats conclus sur Internet, et interdit la renonciation des droits substantiels/procéduraux des consommateurs — [Ontario – Consumer Protection Act, 2023](https://www.ontario.ca/laws/statute/23c23)
- Une page gouvernementale fédérale indique qu'un consommateur peut annuler un contrat de vente par Internet à tout moment avant la livraison du bien ou le commencement du service — mais la recherche n'a pas permis de confirmer si cette règle s'applique concrètement à un logiciel téléchargé instantanément (où la « livraison » est quasi immédiate) — [Industry Canada / ic.gc.ca](https://www.ic.gc.ca/eic/site/cmc-cmc.nsf/eng/fe00194.html)

### Déductions
- Pour un éditeur vendant au Royaume-Uni, le mécanisme le plus sûr (et cohérent avec le régime UE déjà documenté) est de faire cocher explicitement au client une case de consentement à la perte du droit de rétractation dès le début du téléchargement — sans cela, le client dispose de 14 jours pour changer d'avis.
- Aux États-Unis, en l'absence de règle fédérale claire, la politique de remboursement du vendeur et les lois de protection des consommateurs de l'État du client (très variables) priment probablement — un point qui justifierait un avis juridique si le volume de ventes US est significatif.
- Au Canada, le patchwork provincial signifie qu'un éditeur ne peut pas se fier à une règle unique ; le risque pratique reste toutefois probablement limité pour un petit éditeur de logiciel spécialisé, mais ce n'est pas une certitude juridique.

### Lacunes
- Aucune règle fédérale américaine spécifique aux biens numériques n'a pu être identifiée clairement — gap réel probable (pas seulement un manque de recherche), car les régimes existants (Cooling-Off Rule, Mail/Internet/Telephone Order Merchandise Rule) semblent conçus pour d'autres contextes.
- Pas de confirmation que la règle canadienne fédérale sur les « internet sales contracts » s'applique aux logiciels téléchargés instantanément — nécessite vérification juridique canadienne précise, idéalement province par province pour les principaux marchés (Ontario, Québec, Colombie-Britannique).
- Pas de recherche menée sur l'Australie ou d'autres juridictions anglophones mentionnées dans la demande initiale (non demandées explicitement mais potentiellement pertinentes) — hors scope ici.

---

## 5. Responsabilité du fait des produits défectueux (bug causant une perte de données ou un dommage matériel)

### Conclusion
Les clauses de limitation de responsabilité et d'exclusion de garantie dans les EULA réduisent l'exposition mais ne l'éliminent pas totalement : la jurisprudence (limitée) montre que les tribunaux peuvent écarter ces clauses en cas de négligence grave, et que la question devient plus sérieuse en cas de dommage matériel ou corporel (par opposition à une simple perte de données) — un domaine où la littérature juridique reconnaît elle-même qu'il existe peu de précédents directement applicables.

### Constats sourcés
- Une décision fédérale de 2010 (Hawaii, États-Unis) a jugé qu'une clause contractuelle de limitation de responsabilité ne faisait pas obstacle à des réclamations pour négligence grave (gross negligence) ni à des dommages punitifs contre une société de logiciel — [rapporté via Harvard TagTeam / Princeton CITP blog, citant la décision](https://blog.citp.princeton.edu/?p=6524)
- Une clause de limitation de responsabilité plafonne l'exposition financière en cas de perte subie par un utilisateur du fait du logiciel, mais un éditeur peut malgré tout être tenu responsable d'un problème logiciel causant un dommage corporel ou matériel — [Usercentrics – Software disclaimers explained](https://usercentrics.com/guides/website-disclaimers/software-disclaimers-explained/) ; [Insureon – What you need to know about software liability](https://www.insureon.com/blog/what-you-need-to-know-about-software-liability)
- Un article de revue de droit (Berkeley Technology Law Journal) souligne que peu d'affaires de responsabilité du fait des produits logiciels ont été plaidées à ce jour, laissant peu de guidance judiciaire directement applicable ; il cite un exemple historique où un bug logiciel de freinage antiblocage (ABS) aurait causé un accident — [Berkeley Tech L.J., vol. 5](https://www.btlj.org/data/articles2015/vol5/5_1/5-berkeley-tech-l-j-0001-0028.pdf)
- L'applicabilité d'une clause dépend fortement de la juridiction et du fait qu'elle figure dans un contrat d'adhésion (standard form) ; un guide de droit allemand souligne que le droit local régit ce qui est permis ou non dans les conditions générales — [Thomas Helbing – Liability and Warranty for Software under German Law](https://www.thomashelbing.com/sites/default/files/upload/Free%20Guide%20-%20Liability%20and%20Warranty%20for%20Software%20under%20German%20Law.pdf)
- Un article récent de la NYU Law Review (2025) plaide pour limiter la responsabilité des éditeurs de logiciels aux parties en quasi-lien contractuel direct (near-privity) — position doctrinale, pas une règle de droit établie — [NYU Law Review, vol. 100](https://nyulawreview.org/wp-content/uploads/2025/12/100-NYU-L-Rev-1666.pdf)

### Déductions
- Pour le scénario cité dans la demande (un bug causant un volume audio incontrôlé endommageant du matériel physique, ex. enceintes ou casque), le risque juridique semble réel mais peu documenté par la jurisprudence existante : les sources suggèrent qu'une clause de limitation de responsabilité standard dans un EULA réduit mais ne garantit pas l'absence totale de responsabilité, en particulier si le dommage est matériel/corporel plutôt qu'une simple perte de données, ou si une négligence grave peut être démontrée (ex. absence de limiteur de sécurité alors que le risque était connu).
- La rédaction de l'EULA (déjà couverte dans la recherche précédente pour sa structure de base) devrait donc, pour ce risque spécifique, inclure des clauses de garantie/exclusion robustes, mais le sujet dépasse ce qu'une clause contractuelle peut garantir : c'est un sujet qui nécessite un avis juridique professionnel pour évaluer l'exposition réelle selon la juridiction cible (US, UE, UK) et envisager éventuellement une assurance (cf. section 2).

### Lacunes
- Aucun précédent trouvé spécifiquement dans l'industrie des plugins audio (dommage matériel causé par un bug logiciel audio) — gap réel, sujet apparemment non testé par les tribunaux dans ce secteur précis à ce jour, du moins dans les sources trouvées.
- La question de la responsabilité du fait des produits défectueux proprement dite (strict product liability, par opposition à la négligence contractuelle) n'a pas pu être creusée en profondeur dans le temps de recherche disponible — c'est un sujet qui nécessite clairement un avis juridique professionnel plutôt qu'une réponse de recherche web, la jurisprudence étant peu développée et très dépendante des faits.

---

## 6. Fiscalité au-delà de la TVA UE : sales tax US et obligations fiscales transfrontalières

### Conclusion
Aux États-Unis, il n'existe pas de taxe fédérale sur les biens numériques : chaque État décide seul, ce qui crée un patchwork de règles très hétérogènes, avec un seuil de nexus économique post-Wayfair généralement autour de 100 000 $ de ventes annuelles ou 200 transactions dans l'État concerné (seuils variables). Le traitement fiscal diffère selon que le logiciel est téléchargé, vendu en SaaS, ou les deux, et certains États taxent l'un mais pas l vautre.

### Constats sourcés
- Il n'existe pas de taxe fédérale américaine sur les produits numériques ; la fiscalité des ventes est administrée au niveau des États, créant un patchwork de 50 régimes différents et évolutifs — [Stripe – Sales tax on digital products by state](https://stripe.com/resources/more/sales-tax-on-digital-products-by-state)
- Depuis l'arrêt *South Dakota v. Wayfair*, un vendeur peut devoir collecter la taxe dans des États où il n'a pas de présence physique, dès lors qu'il dépasse un seuil de nexus économique ; un seuil typique cité est 100 000 $ de ventes annuelles ou 200 transactions, mais chaque État avec une taxe sur les ventes a désormais sa propre loi de nexus économique avec des seuils et périodes de mesure différents — [Stripe / Avalara – State by state guide to digital products and sales tax](https://www.avalara.com/blog/state-by-state-guide-to-digital-products-and-sales-tax.html)
- La taxation des ventes de produits numériques suit une règle de « destination » dans tous les États américains qui les taxent : c'est la localisation du client qui déterminer le taux applicable — [Stripe – Sales tax on digital products by state](https://stripe.com/resources/more/sales-tax-on-digital-products-by-state)
- Le traitement fiscal dépend du type de logiciel (logiciel standard dit « canned », logiciel sur mesure, logiciel téléchargé vs livré sur support physique, ou SaaS) ; certains États taxent le SaaS mais exonèrent les téléchargements, ou l'inverse. Le Tennessee, le Dakota du Sud et l'État de Washington sont cités comme taxant largement à la fois les téléchargements et le SaaS — [TaxJar – Sales tax digital products](https://www.taxjar.com/blog/sales-tax-digital-products-)
- Exemples de divergence citée : le Colorado exonère actuellement le logiciel livré électroniquement, mais une loi (HB 26-1223) supprimerait cette exonération à partir du 1er janvier 2027 ; l'Illinois exonérerait les produits numériques ; l'Arkansas exonérerait le logiciel livré électroniquement selon une source Avalara — ces informations évoluent rapidement et doivent être vérifiées auprès des administrations fiscales des États concernés avant toute décision — [Avalara – State by state guide to digital products and sales tax](https://www.avalara.com/blog/state-by-state-guide-to-digital-products-and-sales-tax.html)

### Déductions
- Pour un développeur solo vendant mondialement via son propre site (plutôt que via une marketplace qui collecterait elle-même la taxe en tant que « marketplace facilitator », un mécanisme existant dans plusieurs États américains mais non confirmé en détail ici), le risque de devoir s'enregistrer et collecter la sales tax dans un État américain donné dépend du volume de ventes réalisées dans cet État précis (seuil de nexus économique) — un suivi des ventes par État est donc recommandé dès que le volume devient significatif.
- Le fait que le développeur et ses clients soient dans des pays différents ajoute une couche de complexité fiscale (impôt sur les sociétés dans le pays de résidence du développeur, TVA UE déjà documentée pour les clients UE, sales tax US pour les clients américains, retenues à la source éventuelles) — un sujet qui dépasse largement la recherche web et nécessite un expert-comptable international ou un service de type Merchant of Record (ex. Paddle, FastSpring, Lemon Squeezy) qui gère la collecte fiscale pour le vendeur, bien que cette option n'ait pas été vérifiée en détail dans cette recherche.

### Lacunes
- Aucune vérification détaillée, État par État, n'a été faite au-delà des exemples cités (Colorado, Illinois, Arkansas, Tennessee, Dakota du Sud, Washington) — un développeur ciblant spécifiquement le marché américain devrait faire vérifier sa situation par un professionnel fiscal US (ou utiliser un Merchant of Record qui gère la conformité sales tax).
- La question des obligations de retenue à la source ou de double imposition entre pays (ex. développeur basé en France vendant à un client basé aux États-Unis) n'a pas été recherchée dans cette session — gap à combler si pertinent, sujet qui nécessite clairement un avis d'expert-comptable/fiscaliste international plutôt qu'une réponse de recherche web.
- Rôle exact des marketplaces de plugins (Plugin Boutique, Splice) en tant que potentiels « collecteurs » de TVA/sales tax pour le compte du développeur non confirmé (voir section 8).

---

## 7. Contrats avec des contractuels/freelances (UI designer, second développeur DSP)

### Conclusion
Dans la plupart des juridictions (notamment US et UK), un freelance/contractuel conserve par défaut les droits d'auteur sur le code ou les créations qu'il produit, sauf cession écrite et signée explicite ; la doctrine du « work for hire » (travail de commande), bien connue en droit américain, ne s'applique généralement pas automatiquement aux contractuels indépendants et doit être complétée par une clause de cession de droits explicite pour être fiable.

### Constats sourcés
- Les freelances conservent généralement le droit d'auteur sur le code qu'ils écrivent, sauf cession écrite transférant ce droit à l'entreprise commanditaire ; en droit américain et britannique, un contractuel ne cède pas automatiquement sa propriété intellectuelle en livrant simplement le travail — [Sprintlaw – Who Owns Code Written By A Freelance Developer?](https://sprintlaw.com.au/articles/freelance-developer-ip-ownership/) ; [Proxify – Who owns the code when hiring contract developers?](https://proxify.io/knowledge-base/legal-considerations/who-owns-the-code-when-hiring-contract-developers)
- La doctrine du « work for hire » ne s'applique généralement pas aux contractuels/freelances indépendants (elle vise principalement les salariés, ou des catégories très spécifiques d'œuvres commandées définies par la loi américaine) — [Rocket Lawyer – What is the difference between IP assignment & work for hire](https://www.rocketlawyer.com/q-and-a/answer/what-is-the-difference-between-ip-assignment-work-for-hire)
- La solution recommandée dans plusieurs guides est de combiner une clause de cession de droits (assignment), qui doit être écrite et signée pour être valable, avec une clause de « work made for hire » de secours, pour couvrir les cas où cette doctrine s'appliquerait malgré tout — [DEV Community – Software development services contracts: how to protect your IP](https://dev.to/hypertools/software-development-services-contracts-how-to-protect-your-ip-without-scaring-clients-4n5a)
- Il est recommandé de préciser le moment du transfert de propriété (à la création, au paiement, ou à l'acceptation finale du livrable) — une structure courante étant le transfert à réception du paiement intégral — [Sprintlaw UK – IP Assignment Clauses for UK Mobile App Businesses](https://sprintlaw.co.uk/articles/ip-assignment-clauses-for-uk-mobile-app-businesses/)
- Les contrats devraient exclure explicitement la propriété intellectuelle préexistante du contractuel (outils, bibliothèques propres) et exiger la divulgation des composants open source utilisés, avec le respect des licences correspondantes (lien direct avec les obligations open source déjà documentées dans la recherche GPL précédente) — [Sprintlaw – IP ownership for freelancers](https://sprintlaw.com.au/articles/ip-ownership-freelancers/)
- Les investisseurs et acquéreurs potentiels vérifient souvent, en due diligence, l'existence de contrats de contractuels et la preuve effective de cession de droits — un point pertinent si le développeur solo envisage une levée de fonds ou une revente future de l'entreprise — [Sprintlaw / sources générales sur due diligence IP]

### Déductions
- Pour un développeur solo embauchant un designer UI freelance ou un second développeur DSP, il est essentiel d'avoir un contrat écrit avec une clause de cession de droits explicite (pas seulement une facture ou un accord verbal) — sans cela, le freelance pourrait légalement revendiquer la propriété de son travail (code DSP, design d'interface) même après paiement.
- Ce point a un lien direct avec la conformité open source déjà documentée (GPL) : le contrat avec le freelance devrait explicitement exiger la divulgation de tout code open source réutilisé, pour éviter qu'une dépendance virale (GPL) ne soit introduite dans le produit commercial sans que l'éditeur ne le sache.
- La rédaction précise (quel pays, quelle loi applicable, quel moment de transfert) reste spécifique au cas et justifie un modèle de contrat relu par un avocat local, en particulier si le freelance et le commanditaire sont dans des pays différents.

### Lacunes
- Aucun modèle de contrat spécifique à l'industrie audio/DSP n'a été trouvé — les sources sont génériques au développement logiciel, pas spécifiques aux plugins audio.
- La question de la propriété d'algorithmes DSP co-développés (vs. simple code d'interface) n'a pas été traitée séparément — pourrait être plus sensible si le freelance apporte une expertise algorithmique propre (risque de copropriété intellectuelle si pas clarifié).

---

## 8. Conformité des marketplaces tierces (Plugin Boutique, Splice) : obligations imposées au développeur

### Conclusion
Les conditions précises imposées aux développeurs par Plugin Boutique et Splice (commission, exclusivité, droit de retrait du catalogue) n'ont pas pu être trouvées directement dans cette recherche — les pages identifiées (conditions générales *clients*, pas *développeurs/vendeurs*) ne couvrent pas ce sujet, et l'accès direct au site de Plugin Boutique a été bloqué par les restrictions réseau de cette session. Des marketplaces comparables dans d'autres secteurs logiciels (JetBrains Marketplace, Adobe Commerce Marketplace, Bubble) donnent un ordre de grandeur utile par analogie, mais ne doivent pas être présentées comme représentatives de Plugin Boutique ou Splice spécifiquement.

### Constats sourcés
- La page trouvée sous le nom « Terms and Conditions » de Plugin Boutique semble être orientée client (conditions de revente, droit de l'entreprise de cesser de distribuer un produit), pas un accord développeur/vendeur distinct — [Plugin Boutique – Terms And Conditions](https://www.pluginboutique.com/articles/67-Terms-And-Conditions) *(contenu non vérifié directement : l'accès à ce domaine a été bloqué par la configuration réseau de cette session de recherche ; seul le résumé du moteur de recherche a pu être utilisé)*
- Splice a un document distinct nommé « Splice Plug-In Platform Terms of Use », confirmé par une référence croisée (les conditions d'un autre éditeur, Sample Magic, l'incorporent par référence), mais son contenu n'a pas pu être récupéré directement dans cette recherche — [Sample Magic – Terms of Use](https://www.samplemagic.com/terms) ; [Splice – Terms of Use (page principale, renvoyant à des conditions additionnelles par produit)](https://splice.com/terms)
- À titre de comparaison indicative (pas une donnée sur Plugin Boutique/Splice) : le JetBrains Marketplace prélève une commission de 15 % sur chaque achat de plugin, déduite avant versement au développeur, modifiable avec un préavis d'un mois mais plafonnée à 25 % selon l'accord développeur — [JetBrains – Revenue sharing and fees](https://plugins.jetbrains.com/docs/marketplace/revenue-sharing-and-fees.html)
- Toujours à titre comparatif : Bubble conserve une commission de 25 % sur les paiements de licence de plugin, modifiable avec préavis ; Adobe Commerce Marketplace prélève une commission sur les extensions et exige des développeurs qu'ils fournissent leurs propres conditions d'utilisation et licence utilisateur final — [Bubble – Marketplace policies](https://bubble.io/support/en/articles/11049816-marketplace-policies) ; [Adobe Commerce Marketplace Development Terms (PDF)](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe_Commerce_Marketplace_Development_Terms.pdf)

### Déductions
- Il est très probable que Plugin Boutique et Splice aient chacun un accord développeur/vendeur distinct des conditions générales clients, couvrant la commission, les droits de retrait du catalogue et d'éventuelles clauses d'exclusivité — par analogie avec d'autres marketplaces de plugins logiciels (JetBrains, Adobe), un modèle de commission de l'ordre de 15 à 30 % prélevée sur chaque vente est plausible, mais ce chiffre reste une hypothèse par analogie, pas une donnée confirmée pour Plugin Boutique ou Splice.
- Un développeur envisageant de distribuer via ces plateformes devrait demander directement l'accord développeur complet (généralement accessible uniquement après inscription en tant que vendeur, ce qui explique probablement pourquoi il n'est pas indexé publiquement) plutôt que de se fier aux conditions générales publiques, qui semblent concerner les clients finaux.

### Lacunes
- Lacune réelle et non résolue : impossible de confirmer dans cette recherche les clauses précises de commission, d'exclusivité et de droit de retrait du catalogue pour Plugin Boutique et Splice. Deux causes probables : (1) ces accords développeurs ne sont pas publiquement indexés par les moteurs de recherche (accessibles seulement après inscription comme vendeur) ; (2) l'accès direct au domaine pluginboutique.com a été techniquement bloqué dans cet environnement de recherche (restriction réseau de la session), empêchant une vérification directe même du contenu partiel trouvé par le moteur de recherche.
- Recommandation pour la suite de la recherche globale : obtenir ces accords directement (ex. en s'inscrivant comme vendeur test, ou en demandant au support commercial de chaque plateforme) plutôt que par recherche web publique, qui ne semble pas indexer ce contenu.

---

## Résumé des points nécessitant un avis juridique/professionnel plutôt qu'une réponse de recherche web

- Qualification exacte d'un plugin audio téléchargeable au regard du champ d'application (annexe I) de l'European Accessibility Act — dépend d'une lecture juridique précise du texte de la directive (UE) 2019/882.
- Exposition réelle à la responsabilité du fait des produits en cas de dommage matériel/corporel causé par un bug (ex. volume audio incontrôlé) — jurisprudence rare et très dépendante des faits et de la juridiction.
- Montage fiscal transfrontalier précis (sales tax US État par État selon le volume réel de ventes, double imposition éventuelle) — nécessite un expert-comptable ou fiscaliste international, pas seulement une recherche web.
- Rédaction des clauses de cession de droits dans les contrats de freelances/contractuels, en particulier si le contractuel et le commanditaire sont dans des pays différents — nécessite un avocat local pour la validité de la clause.
- Décision d'opportunité de l'assurance E&O — dépend du profil de risque réel de l'activité et devrait être discutée avec un courtier en assurance spécialisé tech, pas seulement estimée par recherche web.

## Sujets identifiés mais non pleinement résolus (lacunes transversales)

- Conditions développeur exactes de Plugin Boutique et Splice (commission, exclusivité, retrait du catalogue) — non trouvées publiquement.
- Portée précise de l'exemption micro-entreprise de l'EAA pour les *produits* logiciels (vs. services) — sources contradictoires, non tranchées.
- Équivalent du droit de rétractation américain pour les biens numériques — probablement un vide juridique réel au niveau fédéral, à confirmer État par État si pertinent.
- Règles d'accessibilité équivalentes au Royaume-Uni post-Brexit — non recherchées dans cette session.
