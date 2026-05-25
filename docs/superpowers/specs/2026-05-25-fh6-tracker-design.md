# FH6 Tracker — Design Spec
*Date : 2026-05-25*

## Objectif

Application web locale (fichier `index.html` unique) pour suivre sa progression dans Forza Horizon 6 : voitures possédées au garage et voitures photographiées (mode Promo Horizon). Partageable par dépôt Git public — n'importe qui double-clique et ça fonctionne.

---

## Architecture

**Fichier unique `index.html`** — HTML + CSS + JavaScript vanilla inline. Aucune dépendance externe, aucun serveur. Données de progression stockées dans `localStorage`.

---

## Base de données des voitures

- Source : https://forza.net/fh6cars — scrapée directement lors de la génération
- Champs par voiture : `id`, `make`, `name`, `year`, `type`, `carClass` (lettre : D/C/B/A/S1/S2/X/R), `pi` (indice de performance 100–999), `country`, `collection`, `addons`
- ~530 voitures intégrées au moment de la génération (le site peut en ajouter avec les DLC futurs)
- Format : tableau JSON inline dans le `<script>`

---

## Interface

### En-tête
- Titre "⚡ FH6 TRACKER"
- Deux barres de progression globales :
  - 🏠 Garage : X / total
  - 📷 Photos : X / total
- Boutons "Exporter" et "Importer"

### Barre de filtres
- Recherche textuelle (marque ou nom, réactive)
- Menus déroulants par colonne :
  - Marque (`make`)
  - Type (`type`) — Hot Hatch, Classic Muscle, Hypercars…
  - Classe (`carClass`) — D, C, B, A, S1, S2, X, R
  - Pays (`country`)
  - Obtention (`collection`) — Autoshow, Wheelspin, Seasonal…
  - Add-Ons (`addons`) — base game vs DLC
- Boutons rapides : "Non possédées" / "Non photographiées"
- Bouton "Réinitialiser" pour effacer tous les filtres

### Tableau (vue principale)
Colonnes : Marque | Modèle (+ Année) | Type | Classe (badge coloré avec PI) | Pays | Obtention | 🏠 Garage | 📷 Photo

- En-têtes cliquables pour trier (toutes les colonnes)
- Chaque ligne : cases à cocher nationales dans les deux dernières colonnes
- Badge classe coloré par lettre (D=violet, C=bleu, B=vert, A=orange, S1=rouge, S2=rose, X=jaune, R=blanc)
- Lignes entièrement non cochées légèrement estompées (opacity 0.5)
- Tri par défaut : Marque A→Z

### Style
- Mode sombre gaming (`#0d1117` fond principal)
- Palette accent : bleu `#4fc3f7` pour Garage, orange-rouge `#ff7043` pour Photo
- Police : system-ui / sans-serif

---

## Persistance

- `localStorage` : sauvegarde automatique à chaque clic sur une case
- Clé : `fh6tracker_v1` → objet `{ garage: Set<id>, photo: Set<id> }` sérialisé en JSON
- **Export** : télécharge `fh6-sauvegarde.json` via Blob URL
- **Import** : input `<file>` déclenche le chargement du JSON et met à jour le state + localStorage

---

## Repo Git

- Dépôt initialisé dans `C:\Users\Teamr\Desktop\forza-photo`
- Fichiers : `index.html`, `README.md`, `.gitignore`
- `.gitignore` : `.superpowers/`
- README explique : ouvrir `index.html` directement, export/import pour sauvegarder

---

## Hors périmètre

- Pas de backend, pas de base de données
- Pas de récupération automatique depuis Steam/Xbox (données chiffrées, impossible sans outil tiers)
- Pas de mode multi-utilisateurs
