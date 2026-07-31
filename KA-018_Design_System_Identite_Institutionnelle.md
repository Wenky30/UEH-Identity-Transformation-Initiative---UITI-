# KA-018

## Identification

| Champ | Valeur |
| :--- | :--- |
| ID | MANDAT-018-DESIGN-SYSTEM-GOVERNANCE |
| Titre | Ingénierie des Design Systems et gouvernance des règles visuelles |
| Agent | Antigravity (Strategy™ / Discovery™) |
| Phase | DISCOVERY™ |
| Date | 2026-07-31 |

## Question stratégique

Comment les grandes universités parviennent-elles à "programmer" le comportement graphique de milliers d'employés non-designers, afin qu'une identité conçue par une agence reste intacte lorsqu'elle est utilisée quotidiennement pour produire des centaines d'affiches, de courriels et de sites web locaux ?

## Définition d'un Design System institutionnel

Une "Charte Graphique" traditionnelle est un document PDF statique qui dicte ce qu'il faut faire. Un **Design System** est une infrastructure opérationnelle qui *permet* de le faire. C'est le passage de la loi visuelle à l'outil de production. Il rassemble les atomes de la marque (logo, couleurs, fontes) et les composants prêts à l'emploi (boutons web, masques PowerPoint, gabarits Word) dans une bibliothèque centralisée.

---

## Composants observés

| Composant | Fonction | Niveau d'importance | Exemples institutionnels |
| :--- | :--- | :--- | :--- |
| **Règles Fondamentales (Core)** | Définir l'inviolabilité du logo (Clear space, taille minimale, codes HEX/Pantone). | **Absolu (Critique)** | *Brand Guidelines* MIT, Harvard. |
| **Système de Déclinaison (Lock-ups)** | Grille mathématique alignant le nom des facultés avec le logo central. | **Absolu (Critique)** | UdeM, UC System. |
| **Hiérarchie Typographique** | Spécifier les tailles de titres (H1, H2) et le corps de texte pour garantir la lisibilité et l'autorité. | Très Élevé | *Yale Typeface guidelines*. |
| **Gabarits de bureautique (Templates)**| Traduire le design complexe en fichiers MS Office (.potx, .dotx) utilisables par le secrétariat. | Très Élevé | Portails de marque standards. |
| **UI Kit / Web Framework** | Composants codés (HTML/CSS) pour que tous les sites facultaires partagent la même navigation et apparence. | Élevé | UCOP (Univ. of California). |
| **Ressources Digitales (Avatars)** | Versions du logo pré-cadrées pour Instagram, LinkedIn, X, évitant les rognages sauvages. | Moyen | Standards actuels (Brand Centers). |

---

## Structure des chartes graphiques (Niveaux de règles)

L'ingénierie normative d'une charte moderne repose sur 3 strates :
1. **Les Lois (Mandatory)** : Interdictions absolues (modifier la proportion du logo, changer le rouge officiel, empiéter sur la zone de protection). La violation entraîne le retrait du support.
2. **Les Standards (Recommended)** : Directives sur le style photographique (ex: "privilégier la lumière naturelle et les étudiants en action"), les grilles de mise en page. Marge d'interprétation tolérée pour les agences.
3. **Les Exceptions (Edge cases)** : Règles spécifiques pour des impressions très complexes (gravure sur bois, embossage à sec, sérigraphie 1 couleur) ou pour des instituts jouissant d'une autonomie historique (ex: Harvard Business School).

---

## Mécanismes de contrôle (La science des "Don'ts")

Les chartes graphiques d'institutions complexes consacrent souvent plus de pages à montrer **ce qu'il ne faut pas faire** qu'à montrer ce qu'il faut faire. C'est le mécanisme anti-dégradation absolu. Exemples de "Don'ts" systémiques :
- *Ne pas appliquer d'ombre portée.*
- *Ne pas utiliser le logo en filigrane (watermark) derrière du texte.*
- *Ne pas changer la police du logo ou du nom de la faculté.*
- *Ne pas entourer le logo d'un cadre non réglementaire.*
- *Ne pas pivoter le logo.*

---

## Outils de diffusion (L'exécution de la gouvernance)

Une identité ne vit que si elle est facilement accessible. Les universités ont abandonné l'envoi de logos par email au profit de :
1. **Le Brand Center (Portail de marque)** : Un site web public ou intranet (ex: `brand.university.edu`) contenant la charte en version HTML interactive.
2. **Le Digital Asset Management (DAM)** : Une banque de téléchargement dynamique (ex: Bynder, Frontify) où l'utilisateur sélectionne son besoin ("Je veux le logo de la Faculté de Médecine pour une impression couleur") et le système génère le bon fichier (EPS CMJN).
3. **Les générateurs de signature d'email** : Un outil interne forçant tout le personnel administratif à avoir une signature HTML conforme et standardisée.

---

## Indicateurs de maturité d'un système visuel

Un système est mature lorsqu'il atteint les stades suivants :
1. **Zéro friction** : Un chercheur qui n'y connaît rien en design peut créer une présentation de colloque internationale impeccable en 5 minutes grâce au *Template* officiel.
2. **Cohérence du parc digital** : Si l'on ouvre 10 sites web de 10 facultés différentes, la barre de navigation supérieure, le pied de page (footer) et la position du logo sont mathématiquement identiques.
3. **Scalabilité** : Si l'université crée une nouvelle "Faculté de l'Intelligence Artificielle" demain, la charte permet de générer son logo (Lock-up) instantanément sans faire appel à l'agence de création originale.

---

## Risques d'un système insuffisant

- **La charte "Livre d'art"** : Une agence livre un magnifique PDF de 100 pages, mais aucun fichier Word ou PowerPoint fonctionnel. Le personnel, incapable d'utiliser Adobe Illustrator, ignore la charte et retourne à ses anciennes habitudes. Le projet de rebranding échoue par manque d'outils opérationnels.
- **La fracture digitale** : La charte est parfaite pour le Print, mais ne précise rien pour les réseaux sociaux. Les community managers bricolent, le logo est rogné sur Instagram, l'image numérique se dégrade.

---

## Enseignements stratégiques (Critère d'évaluation n°6)

Le jury du concours UEH évaluera la "Qualité et exhaustivité de la charte graphique" (10%).
1. L'agence victorieuse ne pourra pas se contenter de fournir de belles maquettes (Mock-ups). Elle devra livrer une "boîte à outils" (Gabarits Word/PPT, avatars sociaux pré-découpés).
2. La charte UEH devra inclure une section d'Interdits (*Don'ts*) féroce pour stopper immédiatement les pratiques actuelles de déformation ou de fusion de logos observées dans la phase d'audit (KA-009).
3. Le système de "Lock-up" (KA-017) doit y être codifié comme une règle mathématique inviolable.

## Niveau de confiance
**ABSOLU.** Ces pratiques constituent l'état de l'art du *Brand Management* et du *DesignOps* moderne, tels que théorisés et implémentés par les grandes organisations pour assurer l'adoption de leur identité à grande échelle.

## Sources
- Méthodologies *DesignOps* et *Brand Portals*.
- Manuels de marque officiels (University of California *Brand Guidelines*, MIT *Graphic Identity*).
- Théories de l'adoption utilisateur (UX) appliquées aux outils internes de communication.
