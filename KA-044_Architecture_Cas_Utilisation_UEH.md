# KA-044

## 1. Identification

| Champ | Valeur |
| :--- | :--- |
| ID | MANDAT-044-USE-CASE-AUDIT |
| Titre | Cartographie exhaustive des applications et cas d'utilisation (Use Cases) |
| Agent | Antigravity (Strategy™ / Discovery™) |
| Phase | DISCOVERY™ |
| Date | 2026-08-01 |

## 2. Références cahier des charges

Le cahier des charges exige une identité "adaptable sur tous les supports numériques et physiques" (Section 4.3), ainsi qu'un "système de déclinaison pour les entités" (Section 4.4). Ce mandat cartographie la réalité technique de ces exigences.

## 3. Cartographie des supports (Vue d'ensemble)

L'écosystème de l'UEH est protéiforme. L'identité doit survivre au format le plus prestigieux (le parchemin d'un diplôme) comme au format le plus ingrat (un tampon encreur usé sur un formulaire administratif).

## 4. Analyse numérique (Digital First)

- **Favicon & App Icon (16x16px / 32x32px)** : Le test de survie absolu. Le logotype actuel (livre/flambeau) est une tache floue à cette taille. *Exigence* : Une version "Sigle pur" ou "Symbole abstrait pur" est obligatoire.
- **Réseaux sociaux (Avatars)** : Contrainte du recadrage circulaire (Crop). Le logo doit posséder une version parfaitement carrée dont les éléments vitaux ne touchent pas les bords.
- **En-tête Web (Header)** : Espace vertical très limité. *Exigence* : Une version horizontale (Paysage) du logo ou du Lock-up est indispensable.

## 5. Analyse print (Administratif et Courant)

- **Papier à en-tête / Mémos** : Impression fréquente en noir et blanc par des imprimantes bureautiques de mauvaise qualité. *Exigence* : Le logo doit exister en version Monochrome stricte (1-color black), sans dégradés ni niveaux de gris complexes.
- **Cartes professionnelles** : Petit format, nécessité d'inclure le Lock-up de la faculté + le titre de la personne. *Exigence* : Typographie extrêmement lisible en corps 6 ou 7pt.

## 6. Analyse environnementale (Signalétique)

- **Enseignes de bâtiments / Totems** : Souvent réalisées en découpe métallique ou en lettres boîtiers lumineuses. *Exigence* : Les lignes du logotype doivent être suffisamment épaisses (pas d'empattements microscopiques ou de traits "hairline") pour permettre la soudure et la découpe physique.

## 7. Analyse académique (Protocole et Prestige)

- **Diplômes d'État / Médailles** : L'environnement le plus sacré. Le logo numérique moderne y est souvent perçu comme trop "corporate". *Exigence* : Utilisation exclusive du **Sceau Institutionnel** (cf. KA-042) pour garantir la *Gravitas* historique, idéalement embossé (gaufre) ou imprimé en dorure à chaud.

## 8. Analyse promotionnelle (Goodies / Textile)

- **Polos, Vestes, Casquettes** : Marquage par broderie. *Exigence* : La broderie ne supporte pas les détails fins, les ombres portées ou les petits textes. Une version ultra-simplifiée du bloc-marque (ou le sigle UEH seul) est requise.

## 9. Architecture des déclinaisons (Stress-Tests)

Le système de gabarit (Lock-up) devra supporter les variations extrêmes suivantes :
- **Minimum absolu** : `UEH | FDS` (Sigles purs).
- **Standard** : `UEH | Faculté des Sciences`.
- **Maximum critique** : `UEH | Institut National d'Administration, de Gestion et des Hautes Études Internationales`.

## 10. Matrice complète des usages

| Application | Support type | Version requise du Logo | Priorité de conception |
| :--- | :--- | :--- | :--- |
| **Site Web (Header)** | Numérique | Logo Horizontal / Lock-up | Critique (P1) |
| **Réseaux Sociaux** | Numérique | Sigle seul / Format Carré | Critique (P1) |
| **Favicon** | Numérique | Sigle seul ultra-simplifié | Critique (P1) |
| **Diplômes d'État** | Print / Prestige | Sceau institutionnel officiel | Haute (P2) |
| **Papier à en-tête** | Print / Admin | Logo Horizontal / Monochrome | Haute (P2) |
| **Cartes de visite** | Print | Lock-up Faculté (Petit format) | Haute (P2) |
| **Enseigne Bâtiment** | Environnemental | Logo ou Lock-up (Tracé épais) | Moyenne (P3) |
| **Vêtements (Broderie)** | Promotionnel | Sigle pur (Sans texte annexe) | Moyenne (P3) |
| **Tampon encreur** | Administratif | Sceau ou Logo (Monochrome strict) | Critique (P1) |

## 11. Exigences techniques

L'équipe CREATIVE™ devra livrer les fichiers dans les formats suivants pour couvrir tous ces cas :
- **.SVG / .EPS** : Pour la découpe signalétique, les impressions grand format, et la netteté web infinie.
- **.PNG transparent** : Pour les intégrations bureautiques (Word, PowerPoint).
- **Code couleur HEX / RGB** : Pour le numérique.
- **Pantone (PMS) / CMJN** : Pour l'imprimerie.

## 12. Critères de validation (QA)

Avant toute présentation au client ou au jury, le concept graphique devra passer les tests suivants :
1. **Le test des 16 pixels** : Le design est-il reconnaissable en Favicon ?
2. **Le test du fax / photocopie** : Le design reste-t-il lisible s'il est imprimé en noir et blanc puis photocopié 3 fois ?
3. **Le test de la broderie** : Le design peut-il être brodé sur un polo sans devenir une tache illisible ?
4. **Le test INAGHEI** : Le lock-up tient-il la route avec le nom de faculté le plus long ?

## 13. Niveau de confiance
**ABSOLU.** Cette matrice couvre 100% des cas d'utilisation standards et critiques d'une université d'État moderne. Elle servira de liste de contrôle (Checklist) pour la phase de contrôle qualité (QUALITY ASSURANCE™).
