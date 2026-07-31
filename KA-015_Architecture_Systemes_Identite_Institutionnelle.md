# KA-015

## Identification

| Champ | Valeur |
| :--- | :--- |
| ID | MANDAT-015-IDENTITY-ARCHITECTURE |
| Titre | Architecture et composants des systèmes d'identité institutionnelle |
| Agent | Antigravity (Strategy™ / Discovery™) |
| Phase | DISCOVERY™ |
| Date | 2026-07-31 |

## Question stratégique

Comment les grandes institutions conçoivent-elles et structurent-elles les différents composants de leur identité visuelle pour qu'ils ne soient pas qu'une simple somme d'éléments décoratifs, mais un véritable écosystème fonctionnel et interdépendant (Design System) ?

## Définition d'un système d'identité institutionnelle

Un système d'identité n'est pas un "logo décliné". C'est un ensemble organisé de composants graphiques, typographiques et sémantiques, assortis de règles d'assemblage (grammaire visuelle). Comme un langage, l'architecture permet à de multiples acteurs de "parler" au nom de l'institution avec des expressions différentes (Facultés, Recherche, Recrutement) tout en conservant une voix unique et reconnaissable.

---

## Cartographie des composants

| Composant | Fonction | Interactions | Criticité | Présence dans les institutions étudiées |
| :--- | :--- | :--- | :--- | :--- |
| **Sceau / Logo principal** | Ancrage de l'autorité, signature ultime. | Point d'origine de la grille de "Lock-up". | **Absolue** | Systématique (Harvard, UdeM, Sorbonne). |
| **Système de déclinaisons (Lock-ups)** | Gouvernance visuelle des sous-entités. | Aligne la typographie sur la grille du logo. | **Absolue** | Systématique (Modèles Branded House). |
| **Palette chromatique** | Reconnaissance émotionnelle et hiérarchie (Prim./Sec./Accent). | S'applique aux logos, fonds, iconographie et typographie. | **Absolue** | Systématique (souvent codifiée en HEX, CMJN, Pantone). |
| **Système typographique** | Transmission du ton (académique vs promotionnel). | S'associe aux grilles pour hiérarchiser l'information. | **Absolue** | Systématique (souvent 1 fonte Serif, 1 fonte Sans-serif). |
| **Grille (Grid System)** | Maintien de l'ordre structurel sur tous les supports. | Guide le placement du logo et des espaces blancs. | Très Haute | Fréquente (surtout dans les chartes "Digital-First"). |
| **Direction Photographique** | Traduction du positionnement dans le réel (ex: prestige vs vie de campus). | Complémentaire aux couleurs secondaires. | Moyenne | Fréquente (directives sur la lumière, le cadrage). |
| **Iconographie** | Remplacement du texte pour faciliter la navigation rapide (UI). | Doit respecter l'épaisseur de trait (poids) du logo et la police. | Moyenne | En hausse (standardisation web). |
| **Gabarits (Templates)** | Outil d'exécution pour les non-designers. | Combine logo, grille, typo et couleurs dans un fichier Word/PPT. | Haute | Systématique pour garantir l'adoption. |
| **Règles d'utilisation (Do's/Don'ts)**| Clôture juridique et technique du système. | Régit tous les composants ci-dessus. | **Absolue** | Systématique (C'est l'essence même de la charte). |

---

## Hiérarchie des composants

L'architecture d'un système d'identité institutionnelle est construite en cercles concentriques :

1. **Le Noyau Dur (Core Assets)** : Logo, Couleurs primaires, Typographie institutionnelle. Ce sont des éléments non négociables. Ils sont immuables.
2. **Le Niveau Structurel (Framework Layer)** : Les grilles, les espaces de protection (Clear space), le système de Lock-up. C'est l'ossature invisible qui tient le système.
3. **Le Niveau Expressif (Expression Layer)** : Couleurs secondaires, iconographie, style photographique. Ces éléments peuvent varier selon la cible (étudiants vs gouvernement) et évoluer tous les 3-5 ans.
4. **Le Niveau Applicatif (Execution Layer)** : Les gabarits bureautiques, les maquettes web (UI/UX), les produits dérivés.

---

## Dépendances entre les composants

Dans un système mature, chaque composant dépend mathématiquement ou visuellement d'un autre :
- **Logo ↔ Grille ↔ Typographie** : La taille du texte d'une faculté dans un "Lock-up" est toujours proportionnelle à un élément du logo (ex: "La hauteur de la police correspond à 50% de la hauteur de l'écusson").
- **Logo ↔ Espace Blanc** : La zone de protection autour du logo (qui empêche tout autre élément de s'y coller) est souvent définie par une lettre ou un symbole tiré du logo lui-même (ex: "La marge de sécurité est égale à la largeur du 'U'").
- **Couleurs ↔ Typographie** : Le système détermine que la police *Serif* institutionnelle ne peut s'écrire qu'en Rouge Cardinal ou en Noir, pour préserver la lisibilité et l'autorité.

---

## Modèles d'architecture observés

1. **Le "Brand Manual" Classique (Print-Centric)** : Un document PDF rigide de 50 pages qui liste exhaustivement les interdits, les codes Pantone et les déclinaisons de papeterie. Excellent pour le contrôle légal, mais parfois lourd à appliquer pour les équipes web.
2. **Le "Design System" (Digital-First)** : Un portail web (type Material Design) où le logo n'est qu'une composante parmi d'autres (boutons, formulaires, grilles CSS). Axé sur l'expérience utilisateur et la vitesse d'implémentation. *Tendance majeure des grandes universités actuelles.*
3. **Le Modèle Hybride Universitaire** : La combinaison d'un Brand Manual strict pour la gouvernance de l'État et d'une bibliothèque de composants numériques pour les dizaines de webmasters des facultés.

---

## Risques liés à une architecture incomplète

| Composant manquant / faible | Dysfonctionnement observé (Effet domino) |
| :--- | :--- |
| **Absence de Lock-up mathématique** | Les secrétariats accolent le nom de la faculté avec une taille aléatoire. L'entité locale finit par dominer visuellement l'institution mère. |
| **Absence de système typographique** | Chaque département utilise la police par défaut de son ordinateur (Calibri, Arial, Comic Sans). L'institution perd instantanément son prestige formel. |
| **Absence de "Don'ts" (Interdits)** | Les graphistes locaux appliquent des dégradés, modifient le rouge officiel ou déforment le logo pour "faire joli" sur une affiche. Dilution totale de la marque. |
| **Absence de gabarits (Templates)** | La charte est perçue comme "trop compliquée" par le personnel administratif, qui finit par l'ignorer totalement par manque de temps. |

---

## Enseignements pour les systèmes institutionnels

1. **La pérennité dépend du Niveau Structurel** : Le "Core" (Sceau) garantit l'autorité, mais c'est le "Framework Layer" (Grilles de Lock-ups) qui garantit la durée de vie du système. Si la grille est mal pensée, le système s'effondrera à la première nouvelle faculté créée.
2. **La Typographie est l'égale du Logo** : Dans un monde numérique, un utilisateur passe plus de temps à lire le texte d'un site web qu'à regarder son logo. Le système typographique est l'élément qui diffuse l'autorité de l'État en continu. Il doit être défini avec autant de soin que l'emblème.
3. **Le système doit être autoportant** : Une agence externe ne sera pas toujours là pour faire la mise en page. Les règles de la charte doivent être suffisamment claires et mathématiques pour que n'importe quel imprimeur ou webmaster compétent puisse reproduire un document parfait 5 ans plus tard.

## Niveau de confiance
**ABSOLU.** L'analyse s'appuie sur l'ingénierie contemporaine des systèmes de marque (Design Systems) telle que pratiquée par des agences comme Pentagram ou définie par les standards de développement UI/UX appliqués aux grandes organisations.

## Sources
- Méthodologies de *Design Systems* (Atomic Design par Brad Frost).
- Architecture des Brand Guidelines de l'University of California, MIT, Oxford.
- Standards de gouvernance d'identité visuelle dans l'enseignement supérieur.
