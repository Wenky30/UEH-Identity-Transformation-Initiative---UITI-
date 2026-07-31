# KA-007

## Identification

| Champ | Valeur |
| :--- | :--- |
| ID | MANDAT-007-JURY-REVERSE-ENGINEERING |
| Titre | Décodage stratégique de la grille d'évaluation du jury UEH |
| Agent | Antigravity (Strategy™ / Discovery™) |
| Phase | DISCOVERY™ |
| Date | 2026-07-31 |

## Question stratégique

Comment transformer la grille d'évaluation de 100 points du jury de l'UEH en un système d'exigences opérationnelles, mesurables et opposables, permettant à l'équipe de création (Creative™ / Design System™) de valider objectivement sa proposition avant soumission ?

## Source analysée

Cahier des charges UEH — Rectorat Bureau de Communication, Section 10 — Critères d'évaluation.

---

## Matrice d'évaluation du jury

| Critère Officiel | Poids | Ce que le jury évalue *réellement* (Sens stratégique) | Preuves attendues dans le livrable | Risques de perte de points (Anti-patterns) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Pertinence institutionnelle** (Lien avec mission, valeurs, devise) | **25 %** | L'autorité académique et la souveraineté. Le logo ressemble-t-il à la plus grande université d'État du pays ? | Symboles historiques réinterprétés de façon justifiée. Registre formel et statutaire (Classicisme moderne). | Esthétique de startup, d'ONG, ou de parti politique. Déconnexion avec la devise nationale ou universitaire. |
| **2. Originalité et créativité** | **25 %** | La capacité à se moderniser sans se banaliser. Le design est-il distinctif par rapport aux autres universités caribéennes et francophones ? | Approche conceptuelle unique dans la stylisation du Sceau/Logo. Typographie exclusive ou hautement personnalisée. | Plagiat, utilisation de logos "banques d'images" (vectoriels de diplôme, livre ou lauriers standards), traitement visuel daté (ombres portées). |
| **3. Lisibilité, simplicité et mémorisation** | **15 %** | La viabilité cognitive et ergonomique. Le logo peut-il être décrit au téléphone ? Est-il reconnu en 2 secondes ? | Silhouette identifiable en noir et blanc (test de la silhouette). Nombre minimal d'éléments constitutifs (règle des 3 éléments max). | Sur-détail illustratif (trop de feuilles, de hachures, de mots entremêlés). Impossibilité de le reproduire de mémoire. |
| **4. Polyvalence et adaptabilité** (Web, print, favicon, entités) | **10 %** | La viabilité technique du *Design System*. Le logo fonctionne-t-il sur l'avatar Instagram du Rectorat et sur le diplôme de la Faculté de Médecine ? | Grille de déclinaison (Lock-up). Tests de réduction prouvés (favicon 16x16px). Fichiers vectoriels responsives (Full, Horizontal, Monogramme). | Logo qui devient une "tache" à la réduction. Système de déclinaison qui détruit les proportions quand le nom de la faculté est long. |
| **5. Cohérence rouge cardinal / blanc** | **10 %** | La maîtrise de l'ADN visuel et de la respiration. Le design respire-t-il la rigueur ? | Usage massif de l'espace négatif (White space). Respect des codes hexadécimaux et Pantone du rouge dominant. | Rouge écrasant, manque d'air (design étouffé), introduction de couleurs secondaires qui prennent le dessus sur le rouge. |
| **6. Qualité et exhaustivité charte** | **10 %** | Le professionnalisme de l'agence. Le livrable permet-il à un imprimeur externe de faire son travail sans erreur ? | Document PDF structuré : Do/Don't, codes CMJN/RVB/Pantone/HEX, zones de protection mathématiques, règles typographiques. | Absence de codes Pantone. Manque de règles d'interdiction (Don'ts). Document purement esthétique sans spécifications techniques. |
| **7. Clarté note conceptuelle** | **5 %** | La capacité à "vendre" le concept au Rectorat. L'explication intellectuelle soutient-elle l'intuition visuelle ? | Texte argumentatif structuré (1 à 2 pages). Décodage sémiotique des choix. | Note verbeuse, jargonnante, ou note qui décrit littéralement ce qu'on voit sans en expliquer le *pourquoi* philosophique/historique. |

---

## Analyse des critères prioritaires

**Le bloc de tête (50 % de la note) : Le paradoxe de l'innovation institutionnelle**
- Critère 1 (Pertinence institutionnelle, 25 %) et Critère 2 (Originalité, 25 %) concentrent à eux seuls la moitié des points.
- **L'insight** : Le jury demande un exercice d'équilibriste. Le design doit être perçu comme immédiatement familier et chargé d'histoire (Critère 1), tout en étant esthétiquement inédit et frappant de modernité (Critère 2). Une proposition uniquement "traditionnelle" perdra 25 points. Une proposition uniquement "moderne/commerciale" perdra 25 points.

**Le bloc technique (35 % de la note) : La viabilité opérationnelle**
- Critères 3 (Lisibilité), 4 (Polyvalence), et 6 (Exhaustivité charte) évaluent la robustesse mathématique et technique du système.
- **L'insight** : Un excellent dessin de logo sera rejeté s'il n'est pas pensé comme un outil informatique et d'impression. C'est ici que l'approche *Design System* et les *stress-tests* de réduction feront gagner ou perdre des points face à des concurrents moins rigoureux.

---

## Interdépendances entre critères (Effets Domino)

Les critères ne sont pas isolés. Échouer sur une exigence entraîne mécaniquement une perte de points sur une autre :

1. **Relation Simplicité (C3) ↔ Adaptabilité (C4)** :
   Un logo trop complexe (C3 raté) sera mécaniquement illisible sur un favicon ou une broderie (C4 raté). Perte combinée : 25 points.
   
2. **Relation Rouge/Blanc (C5) ↔ Lisibilité (C3)** :
   Si l'espace blanc n'est pas maîtrisé (C5 raté), le logo manquera de contraste et d'impact visuel, ce qui pénalisera immédiatement sa mémorisation (C3 raté). Perte combinée : 25 points.

3. **Relation Note Conceptuelle (C7) ↔ Pertinence Institutionnelle (C1)** :
   Même si la pertinence est bien conçue visuellement, si la note conceptuelle (C7) ne parvient pas à expliciter le lien avec l'histoire, le jury risque de ne pas voir la pertinence institutionnelle (C1). La note conceptuelle est le "vendeur" silencieux de la pertinence.

---

## Checklist de validation avant soumission (QA Layer)

Avant validation finale, l'équipe Quality Assurance™ devra valider ces 7 points bloquants :

- [ ] **QA-C1** : L'argumentaire écrit justifie-t-il la présence de *chaque* symbole utilisé en lien avec la mission de l'UEH ?
- [ ] **QA-C2** : Une recherche d'antériorité (Reverse Image Search) prouve-t-il que la silhouette du logo est unique dans le paysage universitaire ?
- [ ] **QA-C3** : Le logo est-il parfaitement lisible lorsqu'il est imprimé en noir pur (sans niveaux de gris) et affiché en 16x16 pixels ?
- [ ] **QA-C4** : Le système de déclinaison (Lock-up) a-t-il été testé avec l'entité au nom le plus long ("Faculté d'Agronomie et de Médecine Vétérinaire") et fonctionne-t-il visuellement ?
- [ ] **QA-C5** : Le rouge cardinal est-il la seule couleur dominante ? La zone de protection (Clear space) est-elle mathématiquement verrouillée autour du logo ?
- [ ] **QA-C6** : La charte graphique contient-elle les 4 espaces colorimétriques obligatoires (Pantone, CMJN, RVB, HEX) et une page d'interdictions (Don'ts) ?
- [ ] **QA-C7** : La note explicative relie-t-elle explicitement le concept graphique à la devise nationale/institutionnelle ?

---

## Insights stratégiques

1. **Le concours se gagne sur la rigueur, pas seulement sur l'esthétique.** La majorité des agences concurrentes vont se concentrer sur le dessin du logo. Or, 35 % de la note dépend strictement de la mécanique du design system (C3, C4, C6). C'est la zone de différenciation majeure.
2. **L'espace blanc (C5) est un critère de jugement explicite.** C'est exceptionnel dans un cahier des charges. Cela signifie que le Rectorat a probablement souffert par le passé de designs "lourds", "bruyants" et étouffants. Le minimalisme et l'élégance ne sont pas des options, ce sont des exigences contractuelles (10 % de la note).
3. **Le critère d'originalité (25 %) autorise la disruption (contrôlée).** Si l'institution voulait simplement rafraîchir ses anciennes armoiries, elle n'aurait pas mis 25 points sur l'originalité. Le jury attend une vraie "idée" créative, pas juste une vectorisation moderne.

---

## Implications pour UEH Identity Transformation Initiative™

- **Processus de conception** : Creative™ doit commencer par dessiner le système de déclinaison (Lock-up) en noir et blanc avant même de dessiner le sceau de l'UEH en rouge. Si la mécanique de déclinaison ne fonctionne pas, le dessin du sceau est inutile.
- **Rédaction de la charte** : La création du PDF de la charte graphique ne doit pas être une réflexion après coup (afterthought). Elle vaut autant de points (10 %) que l'adaptabilité web/print ou la maîtrise des couleurs.
- **Plaidoyer** : La note de 5 % (C7) doit être rédigée avec le même soin rhétorique qu'un discours officiel. Elle doit fournir au jury les arguments exacts pour attribuer les 25 % du critère C1.

## Niveau de confiance
**ABSOLU.** L'analyse est une déduction logico-mathématique directe des pondérations du cahier des charges officiel, recoupée avec les standards d'évaluation des appels d'offres publics en design institutionnel.

## Sources
- Cahier des charges du Rectorat de l'UEH (Section 10).
- Méthodologies d'évaluation des marchés publics de communication.
- Grilles de validation "Quality Assurance" en Design de Marque.
