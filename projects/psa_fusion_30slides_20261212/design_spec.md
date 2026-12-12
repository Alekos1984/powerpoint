<!-- ppt-master-schema: design-spec/v1 -->
# Psychiatrie du sujet âgé - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Psychiatrie du sujet âgé |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 30 |
| Primary Language | fr-FR |
| Target Audience | Médecins et psychologues, non spécialistes de gérontopsychiatrie |
| Communication Intent | Enseigner : poser le cadre de la psychiatrie du sujet âgé, puis zoomer dans l'ordre sur l'EHPAD et la liaison, la dépression, la téléconsultation |
| Desired Audience Outcome | Le public sait citer les trois missions, repérer les spécificités en institution, reconnaître et traiter une dépression du sujet âgé, et décider quand proposer une téléconsultation |
| Core Message / Ask / Action | Chez le sujet âgé, le trouble psychiatrique est souvent masqué, sous-diagnostiqué et mal traité : le repérer est une mission à part entière |
| Delivery Context | Cours magistral présenté de 45 minutes, 16:9, en français |
| Artifact Afterlife | Support de cours remis aux participants, avec notes orateur |
| Reading Mode | balanced |
| Content Strategy | Équilibré : fusion de deux cours sans redondance, plan imposé par l'utilisateur, tous les faits restent sourcés (sources du cours ou recherche récente datée) |
| Design Style | Revue médicale éditoriale : crème, bleu encre, terre cuite, vert sauge ; serif Calibri pour les titres, Calibri pour le corps ; filets fins, grands chiffres, motif de cernes d'arbre |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — workflow default |
| Custom Animations | disabled — workflow default |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-12 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 64 px left/right, 56 px top, 40 px bottom |
| Content Area | x 64–1216, y 150–650 |

## III. Visual Theme

### Theme Style

- **Mode**: instructional
- **Visual style**: editorial
- **Theme**: Revue clinique imprimée. Fond crème, filets fins, kicker en terre cuite, titres serif, grands chiffres serif. Motif récurrent : les cernes d'un tronc (arcs concentriques), image de l'âge qui s'accumule, utilisé en grand sur les pages d'ouverture et de chapitre, en petit repère dans le pied de page.
- **Tone**: Sobre, chaleureux, précis, jamais gadget

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F4F7FA | Fond de page |
| Secondary background | #E1EBF4 | Panneaux, bandeaux, lignes de tableau |
| Primary | #0B2545 | Titres, champs sombres, chiffres clés |
| Accent | #D63F1F | Kicker, chiffre ou mot porteur, filet d'accent |
| Secondary accent | #0E8C8C | Éléments de soin, repères positifs, motif secondaire |
| Body text | #1B2B3A | Texte courant |
| Secondary text | #52616F | Sources, légendes, notes de bas de page |
| Divider | #C5D1DC | Filets, bordures, quadrillage |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Serif éditorial, chiffres alignés | Calibri | Calibri | serif |
| Body | Sans humaniste lisible | Calibri | Calibri | sans-serif |
| Stat | Serif pour grands chiffres | Calibri | Calibri | serif |
| Display | Serif pour titre de couverture et chiffres de chapitre | Calibri | Calibri | serif |

- **Title stack**: Calibri, sans-serif
- **Body stack**: Calibri, sans-serif
- **Stat stack**: Calibri, sans-serif
- **Display stack**: Calibri, sans-serif
- **Role rationale**: stat et display restent dans la famille des titres pour que les grands chiffres appartiennent à la voix éditoriale ; Calibri a des chiffres alignés (Georgia a des chiffres elzéviriens, inadaptés aux statistiques).

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 26 |
| Annotation | 17 |
| Footnote | 14 |
| Stat | 48 |
| Display | 72 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: kicker terre cuite (partie et sujet) → titre serif en phrase-assertion → filet fin → corps ; l'œil descend par colonne, le chiffre clé en serif attire en premier.
- **Composition tendency**: colonnes asymétriques et filets plutôt que grilles de cartes ; un grand chiffre ou une citation par page quand la donnée s'y prête ; flux et algorithmes tracés en ligne fine.
- **Cross-page continuity**: pied de page constant (partie + numéro) ; motif de cernes en grand sur couverture et chapitres, en réduction en pied de page ; kicker identique.
- **Spacing posture**: variable selon le rythme de page, aéré sur les chapitres et les pages de respiration, dense sur les pages de preuves.
- **Spacing anchors**: page margin 64, block gap 24, column gutter 32, corner radius 4, body leading 1.5 (33 px)

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/users | |
| tabler-outline/brain | |
| tabler-outline/stethoscope | |
| tabler-outline/building-community | |
| tabler-outline/pill | |
| tabler-outline/alert-triangle | |
| tabler-outline/bulb | |
| tabler-outline/zoom-question | |
| tabler-outline/eye | |
| tabler-outline/mood-sad | |
| tabler-outline/video | |
| tabler-outline/wifi | |
| tabler-outline/clipboard-check | |
| tabler-outline/file-text | |
| tabler-outline/heartbeat | |
| tabler-outline/trending-up | |
| tabler-outline/hourglass | |
| tabler-outline/moon | |
| tabler-outline/bed | |
| tabler-outline/heart-handshake | |
| tabler-outline/target | |
| tabler-outline/book | |
| tabler-outline/checklist | |
| tabler-outline/ban | |
| tabler-outline/arrows-split | |
| tabler-outline/refresh | |
| tabler-outline/clock | |
| tabler-outline/bolt | |
| tabler-outline/ear | |
| tabler-outline/message-circle | |
| tabler-outline/map-pin | |
| tabler-outline/first-aid-kit | |
| tabler-outline/calendar | |
| tabler-outline/user-search | |
| tabler-outline/phone-call | |
| tabler-outline/arrow-right | |
| tabler-outline/check | |
| tabler-outline/x | |
| tabler-outline/home | |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 0: Ouverture

#### Slide 01 - Couverture

- **Audience move**: indifférent → curieux, en voyant que le trouble psychiatrique du sujet âgé est une affaire de repérage
- **Relationships**: none
- **Composition**: Champ crème, grands arcs concentriques (cernes) qui débordent à droite, titre serif à gauche, une phrase-accroche sous le titre.
- **Title**: Psychiatrie du sujet âgé
- **Core message**: Après 65 ans, le trouble psychiatrique se cache ; le repérer est un métier.
- **Content**: Titre « Psychiatrie du sujet âgé » · sous-titre « Repérer, traiter, accompagner : de l'EHPAD à la téléconsultation » · accroche « Après 65 ans, le trouble psychiatrique se cache. Le repérer est un métier. » · mention « Cours de 45 min · médecins et psychologues »
- **Cover impact**: hook = l'accroche ; composition = cernes d'arbre en grand format comme image de l'âge qui s'accumule.

#### Slide 02 - Fil rouge

- **Audience move**: sans repère → sait où va le cours et combien de temps chaque partie dure
- **Relationships**: ordre en quatre parties, de la définition vers la pratique (1 → 2 → 3 → 4)
- **Composition**: Quatre grands numéros alignés en colonnes avec titre de partie et minutage ; filet continu en dessous.
- **Title**: Quatre étapes, du cadre à la pratique
- **Core message**: Le cours va du général (le champ) vers le particulier (EHPAD, dépression) puis vers l'outil (téléconsultation).
- **Content**: 1 Qu'est-ce que la psychiatrie du sujet âgé ? (≈ 12 min) · 2 Spécificités en EHPAD et en liaison (≈ 10 min) · 3 Focus dépression (≈ 11 min) · 4 Téléconsultation (≈ 7 min) · 5 min de questions

### Part 1: Qu'est-ce que la psychiatrie du sujet âgé ?

#### Slide 03 - Chapitre 1

- **Audience move**: entrée dans la partie 1 avec une question ouverte
- **Relationships**: none
- **Composition**: Grand « 1 » serif, cernes en arrière-plan, titre de partie et trois questions : qui, pourquoi, quoi.
- **Title**: Qu'est-ce que la psychiatrie du sujet âgé ?
- **Core message**: Trois questions : qui est âgé, que fait la spécialité, quelles sont ses missions ?
- **Content**: Qui est « âgé » ? · À quoi sert la spécialité ? · Trois missions

#### Slide 04 - Qui est « âgé » ?

- **Audience move**: croit qu'« âgé » est un seuil unique → comprend qu'il dépend du contexte et qu'il pèse de plus en plus
- **Relationships**: contraste entre seuils selon le contexte (OMS, société, soins) ; lien avec la hausse démographique
- **Composition**: À gauche une règle graduée 60 → 90 ans avec les seuils posés ; à droite deux grands chiffres (22,2 % et 5,8 millions).
- **Title**: « Âgé » : un seuil qui dépend de qui le fixe
- **Core message**: Pas d'âge unique ; en psychiatrie on commence vers 60-65 ans, et ils sont de plus en plus nombreux.
- **Content**: Seuils : psychiatrie 60-65 ans · retraite 62 ans · gériatrie 75 ans · EHPAD 85-90 ans · OMS : personne ayant dépassé l'espérance de vie attendue à sa naissance · 22,2 % de la population a 65 ans ou plus au 1er janvier 2026, presque autant que les moins de 20 ans (22,5 %) · +5,8 millions de 65 ans ou plus d'ici 2070 (projections Insee 2026)
- **Visualization**: règle d'âge (positions proportionnelles à l'âge), non native
- **Hyperlinks**: none
- **Data class**: faits sourcés Insee ; seuils issus du cours H. Cohen

#### Slide 05 - Définition et raison d'être

- **Audience move**: ignorait la définition officielle → peut la citer et expliquer pourquoi la spécialité existe
- **Relationships**: définition → deux champs (découverte tardive, pathologies vieillies + troubles psychocomportementaux des démences) → conséquence (dépendance, placement)
- **Composition**: Citation OMS en grand à gauche ; à droite une chaîne en trois maillons : trouble → dépendance → placement en EHPAD ou hospitalisation.
- **Title**: Une spécialité récente, née d'un constat de dépendance
- **Core message**: Les troubles psychiatriques sont l'une des causes principales de dépendance et conduisent souvent à l'EHPAD ou à l'hôpital.
- **Content**: Définition OMS 1996 : « une branche de la psychiatrie qui a pour objectifs généraux de dépister, traiter, évaluer, prévenir tous les types de pathologies psychiatriques du sujet âgé et leurs conséquences » · deux champs : troubles psychocomportementaux des démences ; troubles psychiatriques de découverte tardive ou « vieillis » · pourquoi : cause principale de dépendance → placement en institution (EHPAD) ou hospitalisation

#### Slide 06 - Combien de personnes ?

- **Audience move**: sous-estime l'ampleur → voit l'écart population générale / institution
- **Relationships**: contraste entre population générale et sujets institutionnalisés pour deux familles de troubles
- **Composition**: Deux paires de barres de fourchettes (humeur, troubles psychotiques) population générale contre institution, avec un chiffre dominant ; source et année dessous.
- **Title**: En institution, les troubles psychiatriques changent d'échelle
- **Core message**: Les prévalences sont de 2-3 % (humeur) et 1,7 % (psychotiques) en population générale, contre 10-44 % et 10,1 % en institution.
- **Content**: Population générale : troubles de l'humeur 2-3 % · psychotiques 1,7 % · anxieux 7-14 % (Ritchie 2004) · Institution ou hospitalisation au long cours : dépression 10-44 % (McSweeney 2008) · psychotiques 10,1 % (Östling 2002) · prévalence difficile à comparer : méthodes et échelles différentes
- **Visualization**: barres de fourchettes, géométrie pilotée par les valeurs, non native
- **Data class**: faits sourcés (études du cours)

#### Slide 07 - Les trois missions

- **Audience move**: pas de cadre → retient trois verbes qui organisent toute la spécialité
- **Relationships**: trois missions parallèles et numérotées : détecter, traiter les pathologies vieillissantes, traiter les SPCD
- **Composition**: Trois colonnes très aérées avec grand numéro serif, verbe en terre cuite, une ligne d'explication ; page de respiration.
- **Title**: Trois missions pour le psychiatre du sujet âgé
- **Core message**: Détecter le nouveau, soigner ce qui a vieilli, apaiser les symptômes de la démence.
- **Content**: 1 Détecter les pathologies psychiatriques de novo · 2 Traiter les pathologies psychiatriques vieillissantes · 3 Traiter les symptômes psycho-comportementaux de la démence (SPCD)

#### Slide 08 - Mission 1 : détecter de novo

- **Audience move**: attend une présentation typique → sait repérer un trouble de début tardif derrière une plainte atypique
- **Relationships**: signes d'alerte → outil de repérage → piège à éviter (le masque)
- **Composition**: Colonne gauche : signes d'alerte avec icônes ; colonne droite : trousse d'outils (mini-GDS, MMSE ou MoCA, CAM, NPI) ; bandeau « piège ».
- **Title**: Mission 1 : détecter ce qui apparaît après 65 ans
- **Core message**: Un changement de comportement ou une plainte somatique inhabituelle doit faire chercher un trouble psychiatrique de novo.
- **Content**: Signes d'alerte : changement de comportement · plainte somatique nouvelle · insomnie · refus alimentaire · hostilité ou méfiance · retrait · Outils : mini-GDS (humeur) · MMSE ou MoCA (cognition) · CAM (confusion) · NPI (symptômes comportementaux) · Piège : les masques vont dans les deux sens, penser à la dépression
- **Fact note**: outils cités à titre pédagogique ; aucun chiffre

#### Slide 09 - Mission 2 : traiter les pathologies vieillissantes

- **Audience move**: pense que les patients psychiatriques sortent du champ après 65 ans → voit les enjeux propres de leur vieillissement
- **Relationships**: pathologie vieillie → trois enjeux (somatique, médicaments, lieu de vie)
- **Composition**: Un grand « vieillir avec » en tête, trois bandes horizontales sobres avec enjeu et conduite.
- **Title**: Mission 2 : accompagner la schizophrénie et la bipolarité qui vieillissent
- **Core message**: Le patient qui vieillit cumule comorbidités, polymédication et transition vers l'EHPAD ; son traitement se réadapte.
- **Content**: Pathologies concernées : schizophrénie, trouble bipolaire, troubles de l'humeur récurrents · Enjeux : comorbidités somatiques et espérance de vie réduite (ordre de grandeur de la littérature : plusieurs années à plusieurs dizaines) · doses et molécules à réadapter, nettoyer l'ordonnance · transition vers l'EHPAD et continuité des soins
- **Fact note**: pas de chiffre précis, aucun risque de citation erronée

#### Slide 10 - Mission 3 : SPCD

- **Audience move**: voit « les troubles du comportement » comme un bloc → sait relier chaque profil de démence à ses symptômes
- **Relationships**: quatre types de démence ↔ symptômes dominants (correspondance) ; les symptômes miment une dépression, une psychose, un état mixte ou une manie
- **Composition**: Tableau éditorial à quatre lignes : démence, symptôme dominant, ce que cela simule.
- **Title**: Mission 3 : chaque démence a ses symptômes psycho-comportementaux
- **Core message**: Le type de démence oriente le symptôme attendu et le diagnostic différentiel.
- **Content**: Alzheimer débutant : apathie, dépression · corps de Lewy et démences vasculaires : délire, hallucinations · démence vasculaire : irritabilité, apathie, hyper-émotivité · DFT : perte des convenances sociales, indifférence affective, négligence physique · à ne pas confondre avec : dépression, psychose, état mixte, manie · penser aussi aux causes organiques : tumeurs, encéphalites, endocrinopathies

### Part 2: Spécificités en EHPAD et en liaison

#### Slide 11 - Chapitre 2

- **Audience move**: bascule du cadre général vers les lieux de soins
- **Relationships**: none
- **Composition**: Grand « 2 » serif, cernes, titre et sous-titre.
- **Title**: Spécificités en EHPAD et en liaison
- **Core message**: L'institution change la clinique, les prévalences et la façon de poser un diagnostic.
- **Content**: Liaison · EHPAD · concordance diagnostique · agitation et prescription

#### Slide 12 - La gérontopsychiatrie de liaison

- **Audience move**: confond liaison et consultation → comprend sa définition et ses trois enjeux
- **Relationships**: définition → trois enjeux (représentations, tolérance des somaticiens, rôle du psychiatre)
- **Composition**: Définition en colonne principale, citation de Lipowski en encadré marginal, trois questions en bas.
- **Title**: La liaison : le psychiatre dans les services de gériatrie
- **Core message**: Les demandes gériatriques augmentent ; les psychiatres de liaison font de facto de la gérontopsychiatrie, parfois sans formation dédiée.
- **Content**: Définition : traitement des patients dont le trouble psychiatrique est lié ou surajouté à une pathologie organique et hospitalisés en MCO ; la liaison maintient la psychiatrie dans le champ de la médecine et soutient les soignants · Lipowski 1989 : la proportion de demandes gériatriques est croissante, et les psychiatres de liaison travaillent de facto en partie comme des gérontopsychiatres sans la formation ni l'expérience · spécialité récente (1950) ; option de formation PPA créée en 2017 · enjeux : quelles représentations, quelle tolérance des somaticiens, quel rôle

#### Slide 13 - L'EHPAD en chiffres

- **Audience move**: parle d'EHPAD sans mesurer le poids de la psychiatrie → retient cinq repères chiffrés
- **Relationships**: cinq repères indépendants ; contraste institution et domicile pour les antidépresseurs
- **Composition**: Un grand chiffre « 47 % » en tête, quatre repères en colonne.
- **Title**: En EHPAD, la psychiatrie est la règle
- **Core message**: Neuf résidents sur dix ont une affection neuropsychiatrique ; près de la moitié prennent un antidépresseur.
- **Content**: 47 % des résidents sous antidépresseur contre 14 % à domicile (DREES) · 91 % ont une affection neuropsychiatrique, état dépressif 40 %, troubles chroniques du comportement 35 % (DREES, enquête EHPA 2011) · un tiers en détresse psychologique contre un quart à domicile (CARE-Institutions, 2016) · environ 7 500 EHPAD, 615 000 places en 2022 (DREES)

#### Slide 14 - Ce que disent les études de liaison

- **Audience move**: croit disposer de chiffres solides → comprend que la littérature est mince et hétérogène
- **Relationships**: six études comparées ; limites communes
- **Composition**: Tableau à six lignes (auteur, année, effectif, diagnostics dominants) et colonne de limites.
- **Title**: Peu d'études, des chiffres qui divergent
- **Core message**: Neuf articles seulement ; la dépression varie de 3,5 à 33 % selon l'étude, la démence pèse environ 20 %.
- **Content**: Ruskin 1985 (n=67) : dépression 24 %, démence 19 %, délire 18 % · Hentsch 2004 (n=1106) : humeur 33 %, cognitif 20 % · Schellhorn 2009 (n=487 de plus de 60 ans) : dépression 29,3 %, délire 28,5 %, démence 33,3 % · Yamada 2010 (n=172) : humeur 3,5 %, démence 14 % · Mukaetova-Ladinska 2011 (n=4637) : humeur 28 %, troubles cognitifs de 17 à 48,8 % · limites : subjectivité, cohortes non comparables, effet centre

#### Slide 15 - Concordance diagnostique

- **Audience move**: ne sait pas si le diagnostic posé par le service demandeur est fiable → voit la question et la méthode de la thèse
- **Relationships**: question → méthode → résultats ; comparaison diagnostic demandeur et diagnostic du psychiatre
- **Composition**: Grande question en serif ; trois colonnes « Question, Méthode, Résultats » ; champs de résultats à compléter, marqués visiblement.
- **Title**: Le diagnostic du demandeur est-il celui du psychiatre ?
- **Core message**: La concordance entre le motif de demande et le diagnostic final mesure la qualité du repérage.
- **Content**: Question : quel taux de concordance entre le diagnostic évoqué par le médecin demandeur et le diagnostic final du psychiatre en institution ? · Méthode : à compléter (population, période, critères) · Résultats : à compléter (taux de concordance, diagnostics les plus discordants) · repère : Hentsch 2004 a étudié ce point en liaison hospitalière
- **Fact note**: les résultats de la thèse n'étaient pas dans les sources ; les champs restent vides et visibles (« à compléter »)

#### Slide 16 - Agitation en institution

- **Audience move**: réagit à l'agitation par un psychotrope → retient la démarche en quatre temps
- **Relationships**: chiffres de fréquence → quatre étapes ordonnées de conduite
- **Composition**: Colonne gauche : trois barres de pourcentage (80 %, 71 %, 60 %) ; colonne droite : démarche en quatre étapes numérotées.
- **Title**: Agitation : chercher la cause avant de prescrire
- **Core message**: L'agitation est fréquente ; 78 % reçoivent d'emblée un psychotrope, avec une iatrogénie importante.
- **Content**: Enquête OCEAAN : 80 % modification du comportement verbal · 71 % agressivité verbale · 60 % agitation physique · 78 % ont reçu en première intention un traitement contre l'agitation · conséquences : iatrogénie, morbidité et mortalité en hausse · démarche : 1 chercher la cause (douleur, rétention, constipation, médicaments, confusion) 2 mesures non pharmacologiques 3 si nécessaire traitement court 4 réévaluer
- **Visualization**: trois barres de pourcentage, géométrie pilotée par les valeurs, non native

#### Slide 17 - Règles de prescription

- **Audience move**: prescrit comme chez l'adulte → retient six règles simples
- **Relationships**: six règles parallèles
- **Composition**: Six verbes en très grand, chacun avec sa phrase ; en tête, un bandeau des quatre modifications du sujet âgé.
- **Title**: Six règles pour prescrire un psychotrope
- **Core message**: Réfléchir, nettoyer, ne pas associer, commencer bas, réévaluer, savoir attendre.
- **Content**: Bandeau : pharmacocinétique, physiologie, cognition, comorbidités et polymédication changent · Réfléchir avant de prescrire · Nettoyer l'ordonnance · Éviter les associations · Start low, go slow · Réévaluer régulièrement · Savoir attendre, pas d'impatience · à éviter : benzodiazépines, hydroxyzine (Atarax)

### Part 3: Focus dépression du sujet âgé

#### Slide 18 - Chapitre 3

- **Audience move**: bascule vers la pathologie centrale du cours
- **Relationships**: none
- **Composition**: Grand « 3 » serif, cernes, titre.
- **Title**: Focus : la dépression du sujet âgé
- **Core message**: Fréquente, masquée, dangereuse, et accessible au traitement.
- **Content**: Épidémiologie · masques · diagnostics différentiels · suicide · traitement

#### Slide 19 - Une dépression sous-diagnostiquée

- **Audience move**: pense que la dépression est rare après 65 ans → voit l'écart entre domicile et institution
- **Relationships**: prévalence à domicile → prévalence en institution ; contraste avec la population adulte
- **Composition**: Deux grands chiffres en opposition (domicile, EHPAD), filet, trois repères.
- **Title**: Rare à domicile en apparence, massive en institution
- **Core message**: 3 à 13 % à domicile selon les enquêtes, plus de 30 % en EHPAD ; le sous-diagnostic est la règle.
- **Content**: 65-75 ans : 2,9 % d'épisode dépressif caractérisé sur 12 mois en 2010 (4,7 % en 2005), Baromètre Santé · littérature : 4 à 13 % après 65 ans · en EHPAD : plus de 30 %, parfois plus de 40 % selon les études et les échelles · un résident sur cinq déclare une dépression (CARE-Institutions 2016) · repère tous âges : 15,6 % des 18-79 ans en 2024, présentation souvent atypique donc sous-diagnostic
- **Data class**: faits sourcés Santé publique France, DREES, Vidal

#### Slide 20 - Les masques de la dépression

- **Audience move**: attend un patient triste → repère huit visages possibles
- **Relationships**: huit présentations autour d'une dépression centrale ; les masques vont dans les deux sens
- **Composition**: Un cercle central « dépression » entouré de huit étiquettes réparties en arc.
- **Title**: La dépression se présente sous huit masques
- **Core message**: Hostile, délirante, hypocondriaque, démentielle, somatique, confusionnelle, anxieuse, conative : penser à la dépression d'abord.
- **Content**: Hostile · délirante · hypocondriaque · démentielle (pseudo-démence) · somatique · confusionnelle · anxieuse · conative · message : les masques vont dans les deux sens, penser à la dépression ++

#### Slide 21 - Diagnostics différentiels

- **Audience move**: confond dépression, démence et deuil → dispose de critères de tri
- **Relationships**: contraste dépression et démence débutante, ligne par ligne ; deux autres diagnostics à toujours évoquer (deuil, cause somatique)
- **Composition**: Tableau comparatif à trois colonnes (critère, dépression, démence débutante) et deux encarts latéraux.
- **Title**: Dépression ou démence débutante ? Deuil ? Cause somatique ?
- **Core message**: Le début, la plainte et la réponse au test orientent ; deuil et néoplasie ou endocrinopathie se cherchent toujours.
- **Content**: Début : daté et plus rapide / insidieux · Plainte : le patient se plaint, souvent « je ne sais pas » / minimise, réponses approximatives · Réponse au traitement antidépresseur : amélioration cognitive possible / pas de récupération · Deuil : à distinguer d'un épisode caractérisé · Somatique : néoplasie, endocrinopathie
- **Fact note**: critères cliniques classiques, présentés comme repères ; aucun chiffre

#### Slide 22 - Le suicide

- **Audience move**: sous-estime le risque → mesure le poids chez les hommes de 65 ans et plus
- **Relationships**: chiffre national → facteurs de risque → situations de rupture
- **Composition**: Page de respiration, deux grands chiffres serif et trois lignes de facteurs.
- **Title**: Le suicide des hommes âgés, un risque qui ne baisse pas
- **Core message**: 37 décès pour 100 000 hommes de 65 ans et plus en 2023, et un geste souvent létal.
- **Content**: 8 848 décès par suicide en 2023 en France, taux standardisé 13 pour 100 000 (Santé publique France) · hommes de 65 ans et plus : 37 pour 100 000 · une tentative pour quatre décès contre un pour deux cents chez l'adulte jeune (cours) · moyens violents, isolement, planification · facteurs de risque : dépression, désespoir, isolement, mauvaise condition physique, précarité · ruptures à risque : déménagement, deuil, entrée en établissement
- **Data class**: faits sourcés Santé publique France (bilan 2024) et cours

#### Slide 23 - Traiter la dépression

- **Audience move**: prescrit sans stratégie → suit un algorithme en cinq temps
- **Relationships**: étapes ordonnées avec embranchement : évaluer → traiter → réévaluer à 4-6 semaines → échec ou gravité ; durée
- **Composition**: Flux horizontal de cinq blocs avec un embranchement vers l'ECT en cas de gravité.
- **Title**: Un algorithme en cinq temps
- **Core message**: Évaluer et traiter la cause, commencer par un ISRS ou la mirtazapine à faible dose, réévaluer, escalader, maintenir au moins douze mois.
- **Content**: 1 Évaluer : suicide, cognition, somatique, médicaments · 2 Premier choix : ISRS (sertraline) ou mirtazapine, faible dose · 3 Réévaluer à 4-6 semaines · 4 Échec : optimiser, changer, potentialiser (lithium, lithémie 0,6-0,8 d'après le cours) · 5 Maintenir au moins 12 mois · gravité, risque suicidaire, symptômes psychotiques ou refus alimentaire : ECT · éviter benzodiazépines et hydroxyzine
- **Fact note**: schéma de synthèse pédagogique, à valider par l'auteur avant diffusion

#### Slide 24 - L'ECT chez le sujet âgé

- **Audience move**: perçoit l'ECT comme un dernier recours archaïque → voit qu'il est bien validé après 65 ans
- **Relationships**: avantages ↔ limites, contraste ; contexte historique
- **Composition**: Deux colonnes, atouts à gauche, limites à droite, histoire en pied.
- **Title**: L'ECT : une indication bien validée après 65 ans
- **Core message**: Rémission supérieure à celle du sujet jeune, action rapide sur les idées suicidaires et les symptômes psychotiques.
- **Content**: Atouts : indication bien validée · rémission supérieure à celle du sujet jeune · action rapide sur les idées suicidaires · action rapide sur les symptômes psychotiques · intérêt des M-ECT · Limites : seuil épileptogène plus élevé donc charge plus élevée et effets secondaires · plus de contre-indications somatiques · histoire : déclin après 1952 (neuroleptiques), controverse antipsychiatrique (Vol au-dessus d'un nid de coucou, 1962 et 1975)

### Part 4: Téléconsultation

#### Slide 25 - Chapitre 4

- **Audience move**: bascule vers l'organisation des soins à distance
- **Relationships**: none
- **Composition**: Grand « 4 » serif, cernes, titre.
- **Title**: La téléconsultation du sujet âgé
- **Core message**: Un outil pour rapprocher la gérontopsychiatrie des lieux de vie.
- **Content**: Cadre · indications · algorithme · conditions de réussite

#### Slide 26 - Cadre et indications

- **Audience move**: confond téléconsultation et téléexpertise → sait quand l'utiliser
- **Relationships**: deux actes ; indications ↔ non-indications (contraste)
- **Composition**: En tête, deux définitions ; dessous, deux colonnes : indications à gauche, limites à droite.
- **Title**: Quand proposer une téléconsultation ?
- **Core message**: Pour le suivi et l'avis spécialisé à distance ; jamais en première intention d'une urgence ou d'une confusion aiguë.
- **Content**: Téléconsultation : acte à distance avec vidéotransmission (HAS 2019) · téléexpertise : avis sur dossier, sans vidéo · atout : les résidents fragiles consultent sans se déplacer, avec un accès plus rapide à un avis · Indications proposées : suivi d'une dépression stabilisée, ajustement ou réduction des psychotropes, avis sur agitation ou SPCD avec l'équipe, avant hospitalisation · Limites : urgence suicidaire, confusion aiguë, examen somatique nécessaire, surdité ou trouble majeur sans relais
- **Fact note**: aucune liste officielle d'indications psychiatriques en EHPAD retrouvée ; indications proposées par le cours, à valider

#### Slide 27 - Algorithme de décision

- **Audience move**: hésite → suit un arbre de décision en quatre questions
- **Relationships**: arbre de décision : urgence → confusion → premier avis ou suivi → relais soignant présent
- **Composition**: Arbre horizontal avec quatre losanges de décision et trois issues (urgence, présentiel, téléconsultation).
- **Title**: Téléconsultation ou présentiel : quatre questions
- **Core message**: Urgence ou confusion : présentiel ou hospitalisation ; sinon, téléconsultation avec un soignant relais.
- **Content**: Q1 Urgence vitale ou suicidaire ? oui : 15 ou urgences · Q2 Confusion aiguë suspectée ? oui : bilan somatique et présentiel · Q3 Suivi d'un patient connu ? oui : téléconsultation · non : premier avis en présentiel si possible ou téléconsultation assistée · Q4 Un soignant relais est-il présent ? non : organiser le relais
- **Fact note**: arbre de synthèse pédagogique, pas une recommandation officielle

#### Slide 28 - Conditions de réussite

- **Audience move**: pense la technique suffisante → retient les facteurs organisationnels
- **Relationships**: facteurs de réussite ; deux exemples
- **Composition**: Quatre facteurs en colonne et deux retours d'expérience en marge.
- **Title**: La technique ne suffit pas
- **Core message**: Soignant relais, dossier préparé, matériel audio fiable et traçabilité font la téléconsultation.
- **Content**: Soignant relais présent · dossier et traitement préparés · audio et lumière fiables · compte rendu tracé · exemples : CH Cholet : accès plus rapide, gain de temps (ARS Pays de la Loire) ; CHU Toulouse : réponse asynchrone sur dossier ou téléconsultation de suivi

### Part 5: Clôture

#### Slide 29 - Ce qu'il faut retenir

- **Audience move**: dispersé → repart avec cinq messages
- **Relationships**: cinq messages numérotés
- **Composition**: Cinq phrases serif sur fond sombre, très aérées.
- **Title**: Cinq messages à emporter
- **Core message**: Repérer, comprendre le contexte, chercher la dépression, mesurer le risque, prescrire peu et réévaluer.
- **Content**: 1 Le trouble se cache : détecter est une mission · 2 L'institution change l'échelle · 3 Penser dépression d'abord · 4 Le risque suicidaire est élevé chez l'homme âgé · 5 Prescrire peu, réévaluer, et utiliser la téléconsultation avec un relais
- **Closing impact**: takeaway = les cinq messages ; composition = fond encre, texte clair, cernes en filigrane.

#### Slide 30 - Sources

- **Audience move**: veut vérifier → trouve chaque source
- **Relationships**: sources groupées par partie
- **Composition**: Liste en deux colonnes à petite taille.
- **Title**: Sources et références
- **Core message**: Chaque chiffre est daté et sourcé.
- **Content**: Insee (bilan démographique 2025 ; projections 2026) · Santé publique France (conduites suicidaires, bilan 2024 ; Baromètre) · DREES (EHPA, CARE-Institutions ; EHPAD 2022) · HAS (guides téléconsultation et téléexpertise, 2019) · ARS Pays de la Loire (télémédecine gérontopsychiatrie) · Ritchie 2004, McSweeney 2008, Östling 2002, Ruskin 1985, Hentsch 2004, Schellhorn 2009, Yamada 2010, Mukaetova-Ladinska 2011, Lipowski 1989 · cours du Dr H. Cohen, gérontopsychiatre

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: Notes orateur en français, 80 à 130 mots par slide, avec minutage cumulé en début de note ; les chiffres sont répétés avec leur source ; les repères pédagogiques non sourcés sont signalés comme tels
- **Total duration**: 45 minutes dont environ 5 minutes de questions
- **Notes style**: conversational
- **Presentation purpose**: Enseigner : poser le cadre de la psychiatrie du sujet âgé, puis zoomer sur l'EHPAD et la liaison, la dépression et la téléconsultation
