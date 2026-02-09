# BOFiP Data

Bulletin Officiel des Finances Publiques - Impots (BOFiP-Impots) en format texte structure.

Source : [bofip.impots.gouv.fr](https://bofip.impots.gouv.fr)

## Contenu

- **6300** documents de doctrine fiscale (Contenu)
- **2667** actualites
- **28** series
- **187** divisions

## Structure

```
contenu/          # Documents de doctrine fiscale
  SERIE/
    DIVISION/
      BOI-SERIE-DIVISION-XX-XX.md

actualite/        # Actualites
  ANNEE/
    ACTU-ANNEE-XXXXX.md

data/             # Donnees JSON brutes
  bofip-vigueur.json
```

## Series

| Serie | Description | Documents |
|-------|-------------|-----------|
| [AIS](contenu/AIS/) | Aides et subventions | 19 |
| [BA](contenu/BA/) | Benefices agricoles | 166 |
| [BIC](contenu/BIC/) | Benefices industriels et commerciaux | 801 |
| [BNC](contenu/BNC/) | Benefices non commerciaux | 155 |
| [CAD](contenu/CAD/) | Cadastre | 111 |
| [CF](contenu/CF/) | Controle fiscal | 238 |
| [CTX](contenu/CTX/) | Contentieux | 217 |
| [CVAE](contenu/CVAE/) | Contribution sur la valeur ajoutee | 29 |
| [DAE](contenu/DAE/) | Dispositions applicables aux entreprises | 5 |
| [DJC](contenu/DJC/) | Dispositions juridiques communes | 145 |
| [ENR](contenu/ENR/) | Droits d'enregistrement | 342 |
| [IF](contenu/IF/) | Impots fonciers | 527 |
| [IMG](contenu/IMG/) | Images et cartes | 9 |
| [INT](contenu/INT/) | International | 386 |
| [IR](contenu/IR/) | Impot sur le revenu | 460 |
| [IS](contenu/IS/) | Impot sur les societes | 550 |
| [PAT](contenu/PAT/) | Patrimoine | 186 |
| [REC](contenu/REC/) | Recouvrement | 209 |
| [RES](contenu/RES/) | Rescrits | 165 |
| [RFPI](contenu/RFPI/) | Revenus fonciers | 192 |
| [RPPM](contenu/RPPM/) | Revenus de capitaux mobiliers | 308 |
| [RSA](contenu/RSA/) | Traitements et salaires | 190 |
| [SJ](contenu/SJ/) | Securite juridique | 91 |
| [TCA](contenu/TCA/) | Taxes sur le chiffre d'affaires | 110 |
| [TCAS](contenu/TCAS/) | Taxes sur les conventions d'assurance | 53 |
| [TFP](contenu/TFP/) | Taxes et participations | 40 |
| [TPS](contenu/TPS/) | Taxes et participations des employeurs | 35 |
| [TVA](contenu/TVA/) | Taxe sur la valeur ajoutee | 555 |
| [_MISC](contenu/_MISC/) | Documents sans serie | 6 |

## Actualites

| Annee | Documents |
|-------|-----------|
| [2012](actualite/2012/) | 67 |
| [2013](actualite/2013/) | 276 |
| [2014](actualite/2014/) | 289 |
| [2015](actualite/2015/) | 231 |
| [2016](actualite/2016/) | 229 |
| [2017](actualite/2017/) | 195 |
| [2018](actualite/2018/) | 151 |
| [2019](actualite/2019/) | 230 |
| [2020](actualite/2020/) | 199 |
| [2021](actualite/2021/) | 207 |
| [2022](actualite/2022/) | 138 |
| [2023](actualite/2023/) | 115 |
| [2024](actualite/2024/) | 215 |
| [2025](actualite/2025/) | 123 |
| [2026](actualite/2026/) | 2 |

## Format

Chaque document est un fichier Markdown avec un en-tete YAML :

```yaml
---
id: BOI-TVA-CHAMP-30-10-30
etat: VIGUEUR
titre: "..."
date: 2012-09-12
type: Contenu
serie: TVA
division: CHAMP
url: https://bofip.impots.gouv.fr/...
---
```

Le champ `etat: VIGUEUR` indique que ces documents sont en vigueur (droit applicable).

## Donnees brutes

Le fichier JSON source complet est disponible dans [`data/bofip-vigueur.json`](data/bofip-vigueur.json).
