<div align="center">

# 🧭 Shy Navigator

### Un navigateur web desktop expérimental moderne et minimaliste

[![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)](https://github.com/Sanzcloud-web/Shy-Navigator)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
[![Electron](https://img.shields.io/badge/electron-30.0.8-47848F.svg)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/react-18.3.1-61DAFB.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/typescript-5.5.4-3178C6.svg)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-Not%20Specified-red.svg)](LICENSE)

[Fonctionnalités](#-fonctionnalités) • [Installation](#-installation) • [Utilisation](#-utilisation) • [Architecture](#-architecture) • [Contribution](#-contribution)

</div>

---

## 📋 Table des matières

- [À propos](#-à-propos)
- [Fonctionnalités](#-fonctionnalités)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
  - [Installation locale](#installation-locale)
  - [Installation avec Docker](#installation-avec-docker)
- [Utilisation](#-utilisation)
- [Technologies](#-technologies)
- [Architecture](#-architecture)
- [Structure du projet](#-structure-du-projet)
- [Scripts NPM](#-scripts-npm)
- [Configuration](#-configuration)
- [Contribution](#-contribution)
- [Dépannage](#-dépannage)
- [Feuille de route](#-feuille-de-route)
- [Licence](#-licence)

---

## 🎯 À propos

**Shy Navigator** est un navigateur web desktop expérimental construit sur Electron et React. Il s'agit d'un terrain d'expérimentation pour explorer des concepts innovants d'interface utilisateur de navigation web, en combinant un design minimaliste avec des fonctionnalités modernes de productivité.

Le projet mélange une interface chrome minimale avec une palette de commandes, une barre latérale d'onglets, un journal de téléchargements et un menu contextuel léger, ce qui en fait une plateforme idéale pour itérer sur des idées d'UX inspirées des navigateurs modernes.

### Pourquoi Shy Navigator ?

- **Expérimentation UX** : Plateforme pour tester rapidement de nouvelles idées d'interface
- **Minimalisme** : Interface épurée qui met l'accent sur le contenu
- **Personnalisable** : Architecture modulaire permettant des extensions faciles
- **Moderne** : Stack technique actuelle avec les meilleures pratiques

---

## ✨ Fonctionnalités

### 🖥️ Shell Desktop Electron

- **Fenêtre sans cadre** avec barre de titre personnalisée
- **Raccourcis clavier** globaux gérés dans le processus principal
- **Intégration système** complète (téléchargements, notifications)
- **Support multi-plateformes** : macOS, Windows et Linux

### ⚛️ Interface React Moderne

- **Gestion d'onglets en mémoire** avec persistance optionnelle
- **Barre latérale rétractable** pour une vue d'ensemble des onglets
- **Élément `<webview>`** pour une navigation web isolée et sécurisée
- **Animations fluides** avec Framer Motion

### 🎨 Palette de Commandes

- **Activation rapide** : `⌘/Ctrl + T`
- **Navigation instantanée** : Ouvrir rapidement des onglets
- **Options de mise en page** : Basculer entre différentes vues
- **Recherche intelligente** : Filtrage en temps réel

### 📂 Historique et Téléchargements

- **Overlay d'historique** : Revue de la navigation récente
- **Journal de téléchargements** : Suivi en temps réel des téléchargements
- **Accès sans interruption** : Consultation sans quitter la page actuelle

### 🌓 Thématisation

- **Mode clair/sombre** : Basculement instantané
- **Utilities Tailwind CSS** : Styling cohérent et moderne
- **Persistance** : Préférences sauvegardées via hook personnalisé
- **Responsive** : Interface adaptée à toutes les tailles

### 🔒 Sécurité

- **Pont preload sécurisé** : API restreinte via `window.shy` / `window.electronSecure`
- **Isolation de contexte** : Séparation stricte processus principal/renderer
- **API limitée** : Exposition contrôlée des fonctionnalités Electron
- **Gestion événements** : Callbacks sécurisés pour téléchargements et raccourcis

---

## 🔧 Prérequis

### Installation Locale

Avant de commencer, assurez-vous d'avoir installé les éléments suivants :

| Composant | Version minimale | Description |
|-----------|------------------|-------------|
| **Node.js** | `≥ 18.0.0` | Runtime JavaScript (Electron 30 nécessite Node.js récent) |
| **npm** | `≥ 9.0.0` | Gestionnaire de paquets (fourni avec Node.js) |
| **Système d'exploitation** | macOS, Windows, Linux | Environnement desktop pour exécuter Electron |

### Installation Docker (Optionnel)

| Composant | Version minimale | Description |
|-----------|------------------|-------------|
| **Docker** | `≥ 20.10` | Plateforme de conteneurisation |
| **Docker Compose** | `≥ 2.0` | Orchestration multi-conteneurs |

---

## 🚀 Installation

### Installation Locale

#### 1️⃣ Cloner le dépôt

```bash
git clone https://github.com/Sanzcloud-web/Shy-Navigator.git
cd Shy-Navigator
```

#### 2️⃣ Installer les dépendances

```bash
npm install
```

Cette commande installera toutes les dépendances nécessaires définies dans `package.json`, incluant :
- Electron et ses dépendances
- React et React Router
- Vite pour le bundling
- TypeScript et ses types
- Tailwind CSS et PostCSS
- Framer Motion pour les animations

#### 3️⃣ Lancer l'environnement de développement

```bash
npm run dev
```

Cette commande exécute trois tâches en parallèle via `concurrently` :

| Tâche | Commande | Description |
|-------|----------|-------------|
| **Serveur Vite** | `npm run dev:renderer` | Démarre le serveur de développement Vite pour le renderer React (port `5173` par défaut) |
| **Compilation TypeScript** | `npm run dev:ts` | Compile le TypeScript Electron (main/preload) en mode watch vers `dist-electron/` |
| **Lancement Electron** | `npm run dev:electron:host` | Attend le serveur Vite et lance Electron pointant vers le dev server |

**Le navigateur s'ouvrira automatiquement** et rechargera à chaque modification de fichier.

#### 4️⃣ Build de production

```bash
npm run build
```

Cette commande :
1. Nettoie les répertoires `dist/` et `dist-electron/`
2. Compile le bundle TypeScript main/preload
3. Produit un build renderer minifié optimisé pour la production

Lancer l'application en production :

```bash
# Build et lancement en une commande
npm start

# Ou lancer sans rebuild
npm run start:nobuild
```

### Installation avec Docker

Une configuration Docker Compose est fournie pour simplifier l'onboarding, particulièrement sur Linux où les GUI conteneurisées sont plus faciles à configurer.

#### 1️⃣ Build des images de développement

```bash
docker compose -f docker-compose.dev.yml build --no-cache
```

#### 2️⃣ Démarrer le stack de développement

```bash
docker compose -f docker-compose.dev.yml up
```

Cela lance le serveur Vite et le compilateur TypeScript Electron dans le conteneur.

#### Options de lancement Electron

**🍎 macOS / 🪟 Windows (Recommandé)**

Gardez le stack Compose en cours d'exécution et démarrez Electron sur la machine hôte :

```bash
npm run dev:electron:host
```

Cette approche réutilise les artefacts produits dans le conteneur (`dist-electron/`).

**🐧 Linux Desktop avec X11**

Activez le profil Compose qui monte votre socket X11 et exécute Electron dans le conteneur :

```bash
docker compose -f docker-compose.dev.yml --profile linux-gui up electron-linux
```

**Prérequis Linux** :
- Serveur X en cours d'exécution
- Permissions utilisateur configurées : `xhost +local:` peut être nécessaire

#### Arrêter le stack

```bash
# Ctrl+C puis
docker compose -f docker-compose.dev.yml down
```

---

## 💡 Utilisation

### Démarrage rapide

1. **Lancer l'application** : Exécutez `npm run dev`
2. **Naviguer** : Entrez une URL dans la barre d'adresse
3. **Ouvrir la palette** : Appuyez sur `⌘/Ctrl + T`
4. **Gérer les onglets** : Utilisez la barre latérale ou les raccourcis

### Raccourcis clavier

| Raccourci | Action |
|-----------|--------|
| `⌘/Ctrl + T` | Ouvrir la palette de commandes |
| `⌘/Ctrl + W` | Fermer l'onglet actuel |
| `⌘/Ctrl + Tab` | Onglet suivant |
| `⌘/Ctrl + Shift + Tab` | Onglet précédent |
| `⌘/Ctrl + R` | Recharger la page |
| `⌘/Ctrl + L` | Sélectionner la barre d'adresse |

### Exemples d'utilisation

#### Navigation de base

```typescript
// L'application est prête à l'emploi après le lancement
// Entrez simplement une URL comme :
https://github.com
example.com
localhost:3000
```

#### Utilisation de la palette de commandes

```
⌘/Ctrl + T → Tape "github" → Sélectionne un onglet existant
⌘/Ctrl + T → Tape "new tab" → Crée un nouvel onglet
⌘/Ctrl + T → Tape "theme" → Bascule le thème
```

#### Gestion des téléchargements

Les téléchargements sont automatiquement détectés et affichés dans le panneau de téléchargements accessible via l'interface ou la palette de commandes.

---

## 🛠️ Technologies

### Stack Technique Complète

<table>
<tr>
<td><strong>Catégorie</strong></td>
<td><strong>Technologie</strong></td>
<td><strong>Version</strong></td>
<td><strong>Rôle</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>Runtime Desktop</strong></td>
<td>Electron</td>
<td>30.0.8</td>
<td>Framework multi-plateformes pour applications desktop</td>
</tr>
<tr>
<td>Node.js</td>
<td>≥18</td>
<td>Runtime JavaScript côté serveur</td>
</tr>
<tr>
<td>electron-context-menu</td>
<td>4.1.1</td>
<td>Menu contextuel personnalisable</td>
</tr>
<tr>
<td rowspan="6"><strong>Frontend</strong></td>
<td>React</td>
<td>18.3.1</td>
<td>Bibliothèque UI composant-based</td>
</tr>
<tr>
<td>TypeScript</td>
<td>5.5.4</td>
<td>Superset typé de JavaScript</td>
</tr>
<tr>
<td>React Router DOM</td>
<td>6.26.2</td>
<td>Routing côté client</td>
</tr>
<tr>
<td>Framer Motion</td>
<td>12.23.12</td>
<td>Bibliothèque d'animations</td>
</tr>
<tr>
<td>Lucide React</td>
<td>0.542.0</td>
<td>Icônes SVG modernes</td>
</tr>
<tr>
<td>clsx</td>
<td>2.1.1</td>
<td>Utility pour classes CSS conditionnelles</td>
</tr>
<tr>
<td rowspan="3"><strong>Styling</strong></td>
<td>Tailwind CSS</td>
<td>3.4.10</td>
<td>Framework CSS utility-first</td>
</tr>
<tr>
<td>PostCSS</td>
<td>8.4.38</td>
<td>Transformation CSS</td>
</tr>
<tr>
<td>Autoprefixer</td>
<td>10.4.19</td>
<td>Préfixes CSS automatiques</td>
</tr>
<tr>
<td rowspan="4"><strong>Build & Dev Tools</strong></td>
<td>Vite</td>
<td>5.4.1</td>
<td>Build tool et dev server ultra-rapide</td>
</tr>
<tr>
<td>@vitejs/plugin-react</td>
<td>4.3.1</td>
<td>Plugin React pour Vite</td>
</tr>
<tr>
<td>concurrently</td>
<td>8.2.2</td>
<td>Exécution parallèle de scripts npm</td>
</tr>
<tr>
<td>wait-on</td>
<td>7.2.0</td>
<td>Attente de ressources (ports, fichiers)</td>
</tr>
<tr>
<td rowspan="2"><strong>Packaging</strong></td>
<td>electron-builder</td>
<td>26.0.12</td>
<td>Création d'installateurs multi-plateformes</td>
</tr>
<tr>
<td>rimraf</td>
<td>5.0.7</td>
<td>Nettoyage de répertoires cross-platform</td>
</tr>
</table>

### Architecture des Processus

```mermaid
graph TD
    A[Main Process - Electron] -->|IPC| B[Renderer Process - React]
    A -->|Manages| C[BrowserWindow]
    A -->|Handles| D[Menu & Shortcuts]
    A -->|Controls| E[Downloads & System]
    B -->|Renders| F[UI Components]
    B -->|Controls| G[Webview Navigation]
    B -->|Manages| H[Tab State]
    I[Preload Script] -->|Bridges| A
    I -->|Exposes| B
```

---

## 🏗️ Architecture

### Vue d'ensemble

Shy Navigator suit l'architecture multi-processus standard d'Electron avec quelques particularités :

#### Processus Principal (Main Process)

Localisation : `electron/main.ts`

**Responsabilités** :
- Création et gestion de la fenêtre du navigateur (`BrowserWindow`)
- Configuration des accélérateurs clavier et des menus
- Gestion des téléchargements et intégration système
- Communication IPC avec le renderer
- Gestion du cycle de vie de l'application

**Composants clés** :
```typescript
electron/
├── main.ts                      # Point d'entrée, configuration fenêtre
├── preload.ts                   # Bridge sécurisé main ↔ renderer
├── contextMenu.ts               # Menu contextuel personnalisé
└── browser/
    ├── index.ts                 # Exports du module browser
    ├── TabbedBrowserWindow.ts   # Logique fenêtre à onglets
    └── Tab.ts                   # Gestion d'un onglet individuel
```

#### Processus Renderer (Renderer Process)

Localisation : `src/`

**Responsabilités** :
- Rendu de l'interface utilisateur React
- Gestion de l'état des onglets et de la navigation
- Contrôle de l'élément `<webview>` pour le contenu web
- Gestion du thème et des préférences utilisateur
- Communication avec le processus principal via IPC

**Composants clés** :
```typescript
src/
├── main.tsx                     # Bootstrap du renderer
├── App.tsx                      # Router et layout principal
├── pages/
│   └── BrowserPage.tsx          # Page principale du navigateur
├── components/
│   ├── TopBar.tsx               # Barre supérieure (tabs, nav)
│   ├── Sidebar.tsx              # Barre latérale onglets
│   ├── CommandPalette.tsx       # Palette de commandes
│   ├── BrowserView.tsx          # Wrapper webview
│   ├── AddressBar.tsx           # Barre d'adresse
│   ├── NavigationView.tsx       # Contrôles navigation
│   ├── ArchiveView.tsx          # Vue historique
│   └── ContextMenu.tsx          # Menu contextuel UI
├── browser/
│   ├── index.ts                 # Logique browser côté renderer
│   ├── TabbedBrowserWindow.ts   # État fenêtre à onglets
│   └── Tab.ts                   # Modèle d'onglet
├── hooks/
│   └── useTheme.ts              # Hook thématisation
└── lib/
    ├── url.ts                   # Utilitaires URL
    ├── favicon.ts               # Gestion favicons
    └── youtube.ts               # Intégration YouTube
```

#### Script Preload

Le script preload (`electron/preload.ts`) agit comme un pont sécurisé :

```typescript
// Expose une API limitée au renderer
window.electronSecure = {
  onDownload: (callback) => ipcRenderer.on('download', callback),
  onAccelerator: (callback) => ipcRenderer.on('accelerator', callback),
  // ... autres méthodes sécurisées
}
```

**Avantages de sécurité** :
- Isolation de contexte activée
- API limitée et contrôlée
- Pas d'accès direct à Node.js depuis le renderer
- Validation des données IPC

### Flux de données

```
User Action → UI Component → IPC Message → Main Process
                ↓                              ↓
           State Update                System Operation
                ↓                              ↓
           Re-render                    IPC Response
                ↓                              ↓
           Updated UI ←──────────────────────┘
```

---

## 📁 Structure du projet

```
Shy-Navigator/
│
├── electron/                    # Code du processus principal Electron
│   ├── main.ts                  # Point d'entrée, création BrowserWindow
│   ├── preload.ts               # Script preload, bridge IPC sécurisé
│   ├── contextMenu.ts           # Configuration menu contextuel
│   ├── tsconfig.json            # Config TypeScript pour Electron
│   └── browser/                 # Modules navigation browser
│       ├── index.ts             # Exports du module
│       ├── TabbedBrowserWindow.ts  # Gestion fenêtre à onglets
│       └── Tab.ts               # Logique onglet individuel
│
├── src/                         # Code du processus renderer (React)
│   ├── main.tsx                 # Bootstrap React, point d'entrée Vite
│   ├── App.tsx                  # Router, layout principal
│   ├── vite-env.d.ts            # Déclarations TypeScript Vite
│   │
│   ├── pages/                   # Pages de l'application
│   │   └── BrowserPage.tsx      # Page principale navigateur
│   │
│   ├── components/              # Composants React UI
│   │   ├── TopBar.tsx           # Barre supérieure (tabs, contrôles)
│   │   ├── Sidebar.tsx          # Barre latérale onglets
│   │   ├── CommandPalette.tsx   # Palette commandes (Cmd+T)
│   │   ├── BrowserView.tsx      # Wrapper élément webview
│   │   ├── AddressBar.tsx       # Barre d'adresse URL
│   │   ├── NavigationView.tsx   # Contrôles navigation (back, forward)
│   │   ├── ArchiveView.tsx      # Vue historique/téléchargements
│   │   └── ContextMenu.tsx      # Menu contextuel personnalisé
│   │
│   ├── browser/                 # Logique browser côté renderer
│   │   ├── index.ts             # Exports du module
│   │   ├── TabbedBrowserWindow.ts  # État global fenêtre
│   │   └── Tab.ts               # Modèle et état d'onglet
│   │
│   ├── hooks/                   # React hooks personnalisés
│   │   └── useTheme.ts          # Hook gestion thème (light/dark)
│   │
│   ├── lib/                     # Fonctions utilitaires
│   │   ├── url.ts               # Parsing et validation URL
│   │   ├── favicon.ts           # Récupération favicons
│   │   └── youtube.ts           # Détection/gestion YouTube
│   │
│   └── types/                   # Déclarations TypeScript
│       └── electron-webview.d.ts   # Types pour élément webview
│
├── dist/                        # Build production du renderer (généré)
├── dist-electron/               # Build production d'Electron (généré)
│
├── docker-compose.dev.yml       # Orchestration Docker développement
├── Dockerfile.dev               # Image Docker base pour dev
│
├── vite.config.ts               # Configuration Vite (renderer)
├── tsconfig.json                # Config TypeScript globale
├── tailwind.config.ts           # Configuration Tailwind CSS
├── postcss.config.cjs           # Configuration PostCSS
├── index.html                   # Template HTML pour Vite
│
├── package.json                 # Dépendances et scripts npm
├── package-lock.json            # Versions verrouillées dépendances
│
├── .gitignore                   # Fichiers ignorés par Git
├── .dockerignore                # Fichiers ignorés par Docker
├── .cursorignore                # Configuration Cursor IDE
│
├── README.md                    # Ce fichier
├── guide.md                     # Guide de développement
└── debug-context-menu.md        # Notes debug menu contextuel
```

### Répertoires générés (non versionnés)

```
node_modules/                    # Dépendances npm installées
dist/                            # Build production du renderer
dist-electron/                   # Build production processus principal
```

---

## 📜 Scripts NPM

Tous les scripts sont définis dans `package.json` et peuvent être exécutés avec `npm run <script>`.

### Scripts de développement

| Script | Commande | Description |
|--------|----------|-------------|
| `dev` | `npm run dev` | **Principal** : Lance renderer, compiler TS et Electron en parallèle |
| `dev:renderer` | `npm run dev:renderer` | Lance uniquement le serveur Vite pour le renderer (port 5173) |
| `dev:ts` | `npm run dev:ts` | Compile TypeScript Electron en mode watch vers `dist-electron/` |
| `dev:electron` | `npm run dev:electron` | Lance Electron après génération du build dev (container) |
| `dev:electron:host` | `npm run dev:electron:host` | Lance Electron sur la machine hôte (utilise serveur Vite du container) |
| `compose:dev` | `npm run compose:dev` | Lance renderer et compiler TS (pour Docker, sans Electron) |

### Scripts de production

| Script | Commande | Description |
|--------|----------|-------------|
| `build` | `npm run build` | Build complet : nettoie, compile TS Electron, build Vite production |
| `start` | `npm start` | Build et lance l'application en mode production |
| `start:nobuild` | `npm run start:nobuild` | Lance Electron avec le build existant (sans rebuild) |

### Autres scripts

| Script | Commande | Description |
|--------|----------|-------------|
| `lint` | `npm run lint` | Placeholder : pas de linter configuré actuellement |

### Détail des commandes

#### `npm run dev`

```bash
concurrently -k "npm:dev:renderer" "npm:dev:ts" "npm:dev:electron:host"
```

Exécute trois processus simultanément :
1. **Vite dev server** : Interface React avec HMR (Hot Module Replacement)
2. **TypeScript compiler** : Compilation automatique des changements Electron
3. **Electron** : Application desktop pointant vers le dev server

L'option `-k` tue tous les processus quand l'un d'eux se termine.

#### `npm run build`

```bash
rimraf dist dist-electron && tsc -p electron/tsconfig.json && vite build
```

Étapes :
1. Nettoie les répertoires `dist/` et `dist-electron/`
2. Compile TypeScript Electron vers `dist-electron/`
3. Build production Vite vers `dist/`

---

## ⚙️ Configuration

### Variables d'environnement

Le projet utilise `dotenv` pour la gestion des variables d'environnement.

Créez un fichier `.env` à la racine du projet :

```env
# URL du serveur de développement Vite
VITE_DEV_SERVER_URL=http://localhost:5173

# Port du serveur Vite (optionnel, défaut: 5173)
VITE_PORT=5173

# Mode de développement (optionnel)
NODE_ENV=development
```

### Configuration Vite

Fichier : `vite.config.ts`

```typescript
export default defineConfig({
  plugins: [react()],
  base: './',
  server: {
    port: 5173,
    strictPort: true
  },
  build: {
    outDir: 'dist',
    emptyOutDir: true
  }
})
```

### Configuration TypeScript

Deux configurations TypeScript distinctes :

1. **Renderer** (`tsconfig.json`) : Configuration React/JSX
2. **Electron** (`electron/tsconfig.json`) : Configuration Node.js/CommonJS

### Configuration Tailwind

Fichier : `tailwind.config.ts`

```typescript
export default {
  content: [
    './index.html',
    './src/**/*.{js,ts,jsx,tsx}'
  ],
  darkMode: 'class',
  theme: {
    extend: {
      // Personnalisations...
    }
  }
}
```

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Voici comment participer au projet.

### Workflow de contribution

1. **Fork** le projet
2. **Créez** une branche pour votre fonctionnalité
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Committez** vos changements
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Pushez** vers la branche
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Ouvrez** une Pull Request

### Standards de code

- **TypeScript** : Utiliser des types stricts, éviter `any`
- **React** : Composants fonctionnels avec hooks
- **Styling** : Utiliser les utilities Tailwind, éviter le CSS inline brut
- **Nommage** : PascalCase pour composants, camelCase pour fonctions/variables
- **Commits** : Messages clairs et descriptifs (convention Conventional Commits recommandée)

### Convention de commit

Nous recommandons la convention [Conventional Commits](https://www.conventionalcommits.org/) :

```
<type>(<scope>): <description>

[corps optionnel]

[footer optionnel]
```

**Types** :
- `feat`: Nouvelle fonctionnalité
- `fix`: Correction de bug
- `docs`: Documentation uniquement
- `style`: Formatage, point-virgules manquants, etc.
- `refactor`: Refactoring de code
- `test`: Ajout de tests
- `chore`: Maintenance, config, etc.

**Exemples** :
```
feat(sidebar): add collapsible tab groups
fix(webview): prevent memory leak on tab close
docs(readme): update installation instructions
```

### Checklist Pull Request

Avant de soumettre une PR, assurez-vous que :

- [ ] Le code compile sans erreurs TypeScript
- [ ] L'application démarre correctement (`npm run dev`)
- [ ] Le build de production fonctionne (`npm run build`)
- [ ] Le code respecte les conventions du projet
- [ ] Les changements sont documentés si nécessaire
- [ ] Les commits sont clairs et atomiques

### Où contribuer ?

**Idées de contributions** :

- 🐛 **Bugs** : Rapport et correction de bugs
- ✨ **Features** : Nouvelles fonctionnalités (voir Roadmap)
- 📝 **Documentation** : Amélioration de la doc
- 🎨 **UI/UX** : Amélioration de l'interface
- ⚡ **Performance** : Optimisations
- 🧪 **Tests** : Ajout de tests (à venir)

### Code of Conduct

Ce projet adhère à un code de conduite professionnel :

- Soyez respectueux et inclusif
- Acceptez les critiques constructives
- Concentrez-vous sur ce qui est meilleur pour la communauté
- Faites preuve d'empathie envers les autres membres

---

## 🔍 Dépannage

### Problèmes courants et solutions

#### Electron ne démarre pas

**Symptômes** : L'application ne se lance pas après `npm run dev`

**Solutions** :

1. Vérifier que le port 5173 est libre :
   ```bash
   lsof -i :5173  # macOS/Linux
   netstat -ano | findstr :5173  # Windows
   ```

2. Vérifier que `dist-electron/main.js` existe :
   ```bash
   ls -la dist-electron/
   ```
   Si absent, compiler manuellement :
   ```bash
   npm run dev:ts
   ```

3. Vérifier les logs Electron :
   - Ouvrir DevTools : `View` → `Toggle Developer Tools`
   - Consulter la console pour les erreurs

#### Erreurs de compilation TypeScript

**Symptômes** : Erreurs `tsc` dans la console

**Solutions** :

1. Nettoyer et réinstaller les dépendances :
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

2. Vérifier la version de Node.js :
   ```bash
   node --version  # Doit être ≥ 18
   ```

3. Nettoyer les builds :
   ```bash
   npm run build  # Rebuild complet
   ```

#### Problèmes Docker sur Linux

**Symptômes** : Electron ne s'affiche pas dans le conteneur

**Solutions** :

1. Autoriser les connexions X11 :
   ```bash
   xhost +local:
   ```

2. Vérifier la variable `DISPLAY` :
   ```bash
   echo $DISPLAY  # Doit afficher :0 ou similaire
   ```

3. Tester X11 :
   ```bash
   docker run --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix alpine sh -c "apk add --no-cache xeyes && xeyes"
   ```

#### Webview ne charge pas les pages

**Symptômes** : Écran blanc dans le webview

**Solutions** :

1. Vérifier les permissions webview dans `electron/main.ts`
2. Consulter la console du webview :
   ```javascript
   // Dans DevTools du renderer
   document.querySelector('webview').openDevTools()
   ```

3. Vérifier les CSP (Content Security Policy) dans `index.html`

#### Build de production échoue

**Symptômes** : Erreurs lors de `npm run build`

**Solutions** :

1. Nettoyer les artefacts :
   ```bash
   rm -rf dist dist-electron node_modules
   npm install
   npm run build
   ```

2. Vérifier l'espace disque disponible

3. Vérifier les erreurs TypeScript :
   ```bash
   npx tsc --noEmit  # Vérification sans compilation
   ```

#### Problèmes de performance

**Symptômes** : Application lente ou figée

**Solutions** :

1. Profiler avec Chrome DevTools
2. Vérifier les memory leaks :
   - Ouvrir DevTools → Memory → Take Snapshot
   - Ouvrir/fermer des onglets plusieurs fois
   - Prendre un nouveau snapshot et comparer

3. Limiter le nombre d'onglets ouverts simultanément

### Obtenir de l'aide

Si les solutions ci-dessus ne résolvent pas votre problème :

1. **Vérifier les issues existantes** : [GitHub Issues](https://github.com/Sanzcloud-web/Shy-Navigator/issues)
2. **Ouvrir une nouvelle issue** avec :
   - Description détaillée du problème
   - Étapes pour reproduire
   - Logs et messages d'erreur
   - Système d'exploitation et versions (Node, npm, Electron)
   - Configuration (Docker, local, etc.)

3. **Logs utiles** :
   ```bash
   # Version Node.js
   node --version

   # Version npm
   npm --version

   # Informations système
   uname -a  # macOS/Linux
   systeminfo  # Windows

   # Logs Electron
   # DevTools → Console
   ```

---

## 🗺️ Feuille de route

### Version 0.2.0 (À venir)

- [ ] **Tests automatisés** : Jest + React Testing Library + Playwright
- [ ] **Extensions** : Système de plugins pour étendre les fonctionnalités
- [ ] **Sync cloud** : Synchronisation onglets/historique entre appareils
- [ ] **Gestionnaire de signets** : Organisation avancée des favoris
- [ ] **Mode lecture** : Vue simplifiée pour articles
- [ ] **Captures d'écran** : Outil de capture intégré

### Version 0.3.0 (Futur)

- [ ] **Profils utilisateurs** : Multi-profils avec isolation complète
- [ ] **VPN intégré** : Protection de la navigation
- [ ] **Bloqueur de publicités** : AdBlock natif
- [ ] **Onglets verticaux** : Organisation verticale des onglets
- [ ] **Collections** : Regroupement thématique d'onglets
- [ ] **Performance** : Optimisations mémoire et CPU

### Améliorations continues

- [ ] **Internationalisation (i18n)** : Support multi-langues
- [ ] **Accessibilité (a11y)** : Conformité WCAG 2.1
- [ ] **Documentation** : Guides développeur détaillés
- [ ] **CI/CD** : Pipeline automatisé (tests, build, release)
- [ ] **Packaging** : Installateurs pour toutes plateformes

### Contributions souhaitées

Nous cherchons activement de l'aide pour :

- 🧪 **Tests** : Mise en place de tests E2E et unitaires
- 📦 **Packaging** : Configuration electron-builder avancée
- 🌍 **Traductions** : Support multi-langues
- 🎨 **Design** : Amélioration UI/UX
- 📚 **Documentation** : Tutoriels et guides

Consultez les [issues GitHub](https://github.com/Sanzcloud-web/Shy-Navigator/issues) labelisées `good first issue` ou `help wanted`.

---

## 📄 Licence

Ce projet **ne déclare actuellement pas de licence explicite**.

### Implications

Sans licence, le code est automatiquement sous **copyright complet**. Cela signifie :

- ⚠️ **Pas de redistribution** : Vous ne pouvez pas distribuer ce logiciel
- ⚠️ **Pas de modification** : Vous ne pouvez pas créer de travaux dérivés
- ⚠️ **Pas d'usage commercial** : Aucune utilisation commerciale n'est autorisée
- ✅ **Lecture du code** : Vous pouvez lire et étudier le code source

### Actions recommandées

**Pour les mainteneurs du projet** :

Envisagez d'ajouter une licence open-source. Voici quelques options populaires :

| Licence | Permissivité | Restrictions | Cas d'usage |
|---------|--------------|--------------|-------------|
| **MIT** | Très permissive | Aucune restriction majeure | Projets open-source simples |
| **Apache 2.0** | Permissive | Protection contre brevets | Projets d'entreprise |
| **GPL v3** | Copyleft | Modifications doivent être open-source | Logiciel libre fort |
| **AGPL v3** | Copyleft fort | Même pour usage réseau/SaaS | Services web open-source |

**Pour ajouter une licence** :

1. Choisir une licence sur [choosealicense.com](https://choosealicense.com/)
2. Créer un fichier `LICENSE` à la racine du projet
3. Ajouter un en-tête de copyright dans les fichiers sources
4. Mettre à jour ce README avec les informations de licence

**Pour les contributeurs** :

- ⚠️ Vérifiez les politiques de votre organisation avant de contribuer
- 📧 Contactez les mainteneurs pour clarifier les droits d'utilisation
- 🤝 Proposez une licence appropriée via une Pull Request

---

<div align="center">

## 🙏 Remerciements

Merci à tous les contributeurs et aux projets open-source qui rendent Shy Navigator possible.

**Technologies principales** : [Electron](https://www.electronjs.org/) • [React](https://react.dev/) • [TypeScript](https://www.typescriptlang.org/) • [Vite](https://vitejs.dev/) • [Tailwind CSS](https://tailwindcss.com/)

---

**Shy Navigator** - Un navigateur expérimental pour explorer de nouvelles idées UX

[⭐ Star ce projet](https://github.com/Sanzcloud-web/Shy-Navigator) • [🐛 Reporter un bug](https://github.com/Sanzcloud-web/Shy-Navigator/issues) • [💡 Proposer une fonctionnalité](https://github.com/Sanzcloud-web/Shy-Navigator/issues)

</div>
