<div align="center">

<img src="docs/images/logo.svg" width="96" alt="Logo Trame">

# Trame

**Dessine ton schéma de base de données une fois, récupère-le dans le format de ta stack.**

Trame est un éditeur visuel de schémas : tu poses les tables et les relations sur un canevas, puis
tu exportes en image (PNG, JPG, SVG, PDF) ou en code (SQL, Prisma, migrations Laravel, entités
Doctrine, DBML). Une IA peut aussi proposer le schéma à partir d'une description du projet.

![React 18 + TypeScript](https://img.shields.io/badge/interface-React%2018%20%2B%20TypeScript-6ea8ff)
![React Flow](https://img.shields.io/badge/canevas-React%20Flow%2012-ff0072)
![Vite](https://img.shields.io/badge/outil-Vite%206-646cff)
![Node.js](https://img.shields.io/badge/serveur-Node%2020%2B%2C%20sans%20d%C3%A9pendance-5fa04e)
![Groq](https://img.shields.io/badge/IA-Groq-f55036)

[Fonctionnalités](#fonctionnalités) · [Architecture](#architecture) · [Développer](#développer) ·
[Déployer](#déployer-sur-coolify)

<br>

<img src="docs/images/editeur.jpg" alt="L'éditeur de Trame avec le schéma d'exemple « Boutique »" width="900">

</div>

---

## Pourquoi Trame

Un schéma de base de données s'écrit souvent plusieurs fois : en diagramme pour en discuter, puis
en migrations ou en entités dans le framework du projet. Trame part du schéma dessiné et en tire
le reste.

- **Un modèle, plusieurs sorties.** Le schéma est un JSON simple ([`docs/MODEL.md`](docs/MODEL.md)) ;
  chaque exporteur le traduit vers sa cible et normalise les noms (snake_case, PascalCase…). Les
  exporteurs sont des fonctions pures, testées sans navigateur.
- **Rien côté serveur.** Les schémas restent dans le navigateur (`localStorage`). Pour passer d'un
  appareil à l'autre, on exporte en JSON puis on réimporte.
- **L'IA propose, tu gardes la main.** La réponse du modèle est validée (types, identifiants,
  clés étrangères) avant d'être appliquée, en une seule étape d'annulation. La clé Groq ne quitte
  jamais le serveur.
- **Léger.** Le serveur tient en un fichier Node sans aucune dépendance npm : il sert l'application
  et l'API de l'IA.

## Fonctionnalités

| | |
|---|---|
| **Canevas** | Double-clic pour ajouter une table, glisser du point d'une colonne vers une autre table pour créer une clé étrangère. Liens en pied de corbeau (un / plusieurs), cardinalité déduite, rangement automatique, mini-carte. |
| **Colonnes complètes** | 18 types logiques, clé primaire, nullable, unique, auto-incrément, valeur par défaut, longueur et précision, valeurs d'enum, commentaire, `ON DELETE` / `ON UPDATE`, index simples ou uniques. |
| **Trois bases cibles** | PostgreSQL, MySQL / MariaDB, SQLite. |
| **Export en code** | SQL pour les trois bases, Prisma, migrations Laravel, entités Doctrine, DBML pour dbdiagram.io, JSON Trame. Copie en un clic ; un fichier par migration ou par entité, téléchargés en `.zip`. |
| **Export en image** | PNG (fond transparent possible), JPG, SVG ou PDF à la taille du schéma, en ×1, ×2 ou ×3. Le schéma entier est exporté, quel que soit le zoom. |
| **IA (Groq)** | Décrire un projet pour obtenir un schéma, ou demander une modification du schéma ouvert (« ajoute un soft delete partout »). Le résultat s'applique en nouveau schéma, en remplacement ou en ajout. |
| **Au quotidien** | Plusieurs schémas, exemple « Boutique », import JSON, annulation sur 100 niveaux (`Ctrl+Z` / `Ctrl+Maj+Z`), thème sombre et clair. |

<p align="center"><img src="docs/images/export.jpg" alt="Panneau d'export de Trame, onglet Code et migrations" width="900"></p>
<p align="center"><sub>Export du schéma « Boutique » en SQL PostgreSQL</sub></p>

## Architecture

Trame est une application React servie, avec son API, par un petit serveur Node :

```mermaid
flowchart LR
    subgraph WEB["Navigateur · React 18 + React Flow"]
        UI["Canevas, inspecteur, dialogues"] <--> S["store.ts : modèle, annulation"]
        S --> X["Exporteurs purs : SQL, Prisma, Laravel, Doctrine, DBML"]
        S --> I["Export image : html-to-image + jsPDF"]
        S <--> L[("localStorage")]
    end
    subgraph SRV["server/index.mjs · Node, zéro dépendance"]
        D["Fichiers de dist/"]
        A["/api/generate : validation, limite par IP"]
    end
    UI -->|"description ou instruction"| A
    A <-->|"GROQ_API_KEY"| G["API Groq"]
```

- **Le modèle** ([`docs/MODEL.md`](docs/MODEL.md)) relie tables et colonnes par identifiant, jamais
  par nom. Toute modification passe par le store, qui gère l'annulation.
- **Les exporteurs** (`src/lib/export/`) sont des modules `.mjs` sans React ni DOM. Un nouvel
  exporteur ajouté au registre `EXPORTERS` apparaît tout seul dans l'interface.
- **L'IA** (`src/lib/ai/schema.mjs`) demande au modèle un format compact, plus fiable que le JSON
  complet, puis le convertit et le valide avant de le fusionner au schéma.

```
src/
  App.tsx                barre du haut, liste des tables, raccourcis
  store.ts               modèle et mutations (annulation / rétablissement)
  components/            canevas, carte de table, liens, inspecteur, dialogues
  lib/export/            exporteurs SQL, Prisma, Laravel, Doctrine, DBML
  lib/ai/                prompts, validation, fusion et placement des tables
  lib/image.ts           export PNG, JPG, SVG, PDF
server/index.mjs         sert dist/ et /api (Groq), limite de débit par IP
test/                    tests des exporteurs et de l'IA, sans navigateur ni réseau
deploy/Dockerfile        image Node unique pour Coolify
```

## Développer

**Prérequis** : [Node.js](https://nodejs.org) 20 ou plus récent. Une clé
[Groq](https://console.groq.com/keys) est facultative : sans elle, l'éditeur et les exports
fonctionnent, seul le bouton « IA » est désactivé.

```bash
git clone https://github.com/IbrahimKo95/Trame.git
cd Trame
npm install
cp .env.example .env   # renseigner GROQ_API_KEY
npm run api            # serveur IA sur :8787
npm run dev            # http://localhost:5173 (proxy /api vers :8787)
```

**Tests et vérifications** :

```bash
npm test               # exporteurs + IA, sans navigateur ni réseau
npx tsc --noEmit
npm run build          # -> dist/
```

**Production en local** : `npm run build && npm start`, puis http://localhost:8787.

| Variable | Défaut | Rôle |
|---|---|---|
| `GROQ_API_KEY` | aucune | Clé Groq, obligatoire pour l'IA, jamais envoyée au navigateur |
| `GROQ_MODEL` | `openai/gpt-oss-120b` | Tout modèle Groq qui gère `response_format: json_object` |
| `RATE_LIMIT` | `12` | Générations autorisées par IP et par tranche de 10 minutes |
| `PORT` | `8787` | Port du serveur (`3000` dans l'image Docker) |

## Déployer sur Coolify

Trame se déploie en un seul conteneur Node qui sert `dist/` et l'API.

1. Build Pack **Dockerfile**, emplacement `/deploy/Dockerfile`.
2. Port exposé : `3000`.
3. Variables d'environnement : `GROQ_API_KEY`, et au besoin `GROQ_MODEL` et `RATE_LIMIT`.
4. Domaine, puis **Deploy**. Le healthcheck interroge `/api/health`.

Derrière un Cloudflare Tunnel, l'IP du client est lue dans `cf-connecting-ip`, pour que la limite
de débit s'applique par personne. Détails et option statique sans IA dans
[`docs/DEPLOY.md`](docs/DEPLOY.md).

## Travailler avec Claude Code

Ouvre le dossier avec `claude` : [`CLAUDE.md`](CLAUDE.md) donne le contexte et les règles du
projet.

- [`docs/MODEL.md`](docs/MODEL.md) : le modèle de données, à lire avant de toucher au store ou aux
  exports.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) : les étapes du projet (l'IA est faite, le partage en temps
  réel est la suivante).
- `.claude/commands/` : `/add-exporter` ajoute un format d'export avec ses tests, `/check` lance
  tests, typage, build et captures.
- `scripts/shot.py` : capture d'écran Playwright, en sombre ou en clair.
