# KA-008

## Identification

| Champ | Valeur |
| :--- | :--- |
| ID | MANDAT-008-DELIVERABLES-COMPLIANCE |
| Titre | Checklist exhaustive de conformité des livrables et formats |
| Agent | Antigravity (Quality Assurance™ / Discovery™) |
| Phase | DISCOVERY™ |
| Date | 2026-07-31 |

## Question stratégique

Quels sont tous les éléments obligatoires (fichiers, formats, documents, variantes) qu'un dossier de candidature doit contenir pour franchir la phase de présélection technique sans risque de disqualification administrative ?

---

## Inventaire des livrables

Le cahier des charges (Sections 5, 6 et 7) exige la remise de trois grands blocs de livrables :

1. **Le Système Logo (au moins 2 directions créatives)**
   - Déclinaisons de positionnement (Horizontal / Vertical).
   - Déclinaisons chromatiques (Couleur, Monochrome, Noir & Blanc).
   - Déclinaisons techniques (Favicon, gabarit d'entité).
2. **La Charte Graphique Institutionnelle**
   - Document de normes détaillant la palette, la typographie, les zones de protection et les interdits.
3. **La Note Conceptuelle**
   - Argumentaire écrit expliquant les choix sémiotiques et stratégiques.

---

## Matrice de conformité

| Élément attendu | Obligatoire | Format requis | Contraintes spécifiques | Section | Statut QA |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A. Orientations Créatives** |
| Direction créative 1 | **OUI** | AI, EPS, SVG, PNG | Présentation complète de la piste 1. | 5 | [ ] |
| Direction créative 2 | **OUI** | AI, EPS, SVG, PNG | Présentation complète de la piste 2 (minimum). | 5 | [ ] |
| **B. Variantes du Logo (par direction)** |
| Version Couleur (Standard) | **OUI** | Vectoriel + PNG | Rouge cardinal dominant. | 5.3 | [ ] |
| Version Horizontale | **OUI** | Vectoriel + PNG | Alignement adapté aux en-têtes web/print. | 5 | [ ] |
| Version Verticale (Stacked) | **OUI** | Vectoriel + PNG | Alignement empilé (Sceau centré). | 5 | [ ] |
| Version Monochrome | **OUI** | Vectoriel + PNG | Une seule teinte (ex: tout rouge ou tout bleu). | 5 | [ ] |
| Version Noir et Blanc | **OUI** | Vectoriel + PNG | Pour impression laser/documents administratifs. | 5 | [ ] |
| Version Favicon | **OUI** | PNG / ICO | Lisible en très petite taille (16x16px ou 32x32px). | 5 | [ ] |
| Exemple de déclinaison (Lock-up) | **OUI** | Vectoriel + PNG | Application du système sur au moins 1 entité/faculté. | 5.2 | [ ] |
| **C. Charte Graphique** |
| Document de charte complet | **OUI** | PDF | Document normatif structuré. | 5.2 | [ ] |
| Palette chromatique complète | **OUI** | PDF | Avec valeurs HEX, RVB, CMJN. Pantone si possible. | 5.2 | [ ] |
| Typographies | **OUI** | PDF | Indication des fontes (principales et secondaires). | 5.2 | [ ] |
| Zone de protection (Clear space) | **OUI** | PDF | Grille mathématique de respiration du logo. | 5.2 | [ ] |
| Tailles minimales | **OUI** | PDF | Taille limite avant illisibilité (print et web). | 5.2 | [ ] |
| Usages autorisés (Dos) | **OUI** | PDF | Exemples d'application corrects. | 5.2 | [ ] |
| Usages interdits (Don'ts) | **OUI** | PDF | Les distorsions et erreurs de couleurs prohibées. | 5.2 | [ ] |
| Système de déclinaison | **OUI** | PDF | Grille permettant de créer les logos des facultés. | 5.2 | [ ] |
| Exemples d'applications (Mockups)| **OUI** | PDF | Démonstrations sur objets (papeterie, web, bâches). | 5.2 | [ ] |
| **D. Note Conceptuelle** |
| Note explicative | **OUI** | PDF / Texte | Argumentation stratégique. | 6 | [ ] |
| Longueur/Structure | **OUI** | PDF | Doit respecter les limites éventuelles fixées (1-2 pages typiquement). | 6 | [ ] |
| Thèmes imposés | **OUI** | PDF | Explication du lien avec l'héritage institutionnel. | 6, 10 | [ ] |
| **E. Packaging Final** |
| Archive globale | **OUI** | .ZIP ou .RAR | Contenant l'intégralité des fichiers organisés. | 7 | [ ] |

---

## Analyse des risques de non-conformité

| Type d'erreur | Exemple | Impact sur la candidature |
| :--- | :--- | :--- |
| **Omission de livrable** | Oubli du favicon ou de la 2ème direction créative. | **Élimination technique directe**. Le dossier est jugé incomplet avant même de passer au jury. |
| **Mauvais format de fichier** | Livraison du logo uniquement en format matriciel (.PNG/.JPG) sans les formats vectoriels (.AI/.EPS/.SVG). | **Disqualification**. Le logo n'est pas exploitable professionnellement. |
| **Incohérence technique** | Oubli des codes CMJN ou HEX dans la charte PDF. | **Perte massive de points** sur le critère 6 (Qualité et exhaustivité de la charte). |
| **Archive incorrecte** | Fichier ZIP corrompu ou dossier non structuré (fichiers en vrac). | Mauvaise impression du comité de présélection, risque de fichiers non évalués. |

---

## Checklist QA finale

Avant de finaliser l'archive ZIP, l'agent Quality Assurance™ doit cocher manuellement chaque case :

**Fichiers Sources (Dossier 1 : Logos)**
- [ ] Présence d'un sous-dossier "Piste_Creative_1".
- [ ] Présence d'un sous-dossier "Piste_Creative_2".
- [ ] Pour CHAQUE piste, présence des sous-dossiers : Vectoriel (AI/EPS/SVG) et Image (PNG).
- [ ] Dans chaque format, présence des fichiers nommés clairement : `Couleur`, `Monochrome`, `Noir_Et_Blanc`.
- [ ] Dans chaque format, présence des variantes : `Horizontal`, `Vertical`.
- [ ] Présence du fichier `Favicon.png`.
- [ ] Présence d'un fichier démontrant le système de déclinaison (ex: `Declinaison_Faculte.eps`).

**Documents Stratégiques (Dossier 2 : Documents)**
- [ ] Fichier `Charte_Graphique.pdf` inclus et lisible.
- [ ] Fichier `Note_Conceptuelle.pdf` inclus, relu, sans fautes.

**Contrôle Qualité du PDF Charte Graphique**
- [ ] Les valeurs HEX, RVB et CMJN sont écrites noir sur blanc.
- [ ] Une page "Interdits / Don'ts" est explicitement présente.
- [ ] Les grilles de construction (Lock-up facultés) sont démontrées mathématiquement.
- [ ] Le document contient des mockups (applications sur cartes de visite, web, etc.).

**Contrôle de l'Archive**
- [ ] L'archive finale est au format `.zip`.
- [ ] L'archive s'ouvre correctement sur Mac et PC sans erreur de décompression.
- [ ] Le poids de l'archive respecte les éventuelles limites d'envoi par email ou plateforme.

---

## Points critiques

1. **L'exigence des "2 directions créatives" minimum** est un piège fréquent. Soumettre une seule piste excellente entraînera la disqualification pour non-respect du cahier des charges (Section 5).
2. **Le format Vectoriel n'est pas négociable**. Il est impossible de recréer de grandes bâches ou de la signalétique sans fichiers `.AI`, `.EPS`, ou `.SVG`.
3. **Le système de nomenclature des fichiers**. Nommer un fichier `logo_final_v2_rouge.ai` est un manque de professionnalisme. Le système de nommage doit être clair (ex: `UEH_Logo_Piste1_Horizontal_Couleur_CMJN.eps`).

## Niveau de confiance
**ABSOLU.** Cette matrice n'interprète rien. Elle est la transcription littérale et administrative des sections 5, 6 et 7 du cahier des charges.

## Sources
- Cahier des charges UEH (Livrables attendus et Modalités de soumission).
- Standards de livraison (Hand-off) en agence de design (Fichiers natifs vs fichiers d'exploitation).
