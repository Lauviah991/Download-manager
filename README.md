# 📥 Download Manager — Édition complète

Application web de gestion de téléchargements multi-liens, inspirée d'IDM /
JDownloader / Motrix : authentification, planification, catégories/étiquettes,
vérification de hash, limitation de bande passante, détection de doublons,
journal d'événements, historique, import/export, système de plugins et
tableau d'administration.

## Fonctionnalités

### Cœur du système (MVP)
- Ajout d'un lien unique, de plusieurs liens, ou import d'un fichier `.txt` /
  glisser-déposer
- Téléchargements en parallèle, limite configurable (5 par défaut)
- Progression détaillée : nom, taille, vitesse, ETA, %, barre de progression
- Statuts : En attente, Téléchargement, Pause, Terminé, Erreur, Annulé
- Organisation automatique en dossiers (`Fichier.zip` → `Fichier/`), avec
  dédoublonnage `(1)`, `(2)`...
- Contrôles individuels et globaux (pause/reprendre/annuler/supprimer)
- Exécution et persistance côté serveur — continue même onglet fermé
- Reprise automatique après redémarrage du serveur, via HTTP Range

### Fonctionnalités avancées (ajoutées)
- **Authentification** : connexion par utilisateur/mot de passe, sessions
  JWT, compte admin créé automatiquement au premier démarrage
- **Tableau d'administration** : gestion des utilisateurs (créer/supprimer,
  rôles admin/utilisateur), réservé au rôle `admin`
- **Catégories & étiquettes** : classe chaque téléchargement, filtre/affiche
  par tag
- **Planification** : démarre un téléchargement à une date/heure précise
- **Vérification de hash** : MD5 / SHA-1 / SHA-256, comparaison automatique
  après téléchargement, badge ✓/✗
- **Détection des doublons** : option pour ignorer un fichier déjà présent
  (même nom + même taille)
- **Limitation de bande passante** : limite globale et/ou par lien (KB/s)
- **Journal des événements** : historique horodaté de chaque action
  (créé, démarré, pause, erreur, terminé, etc.)
- **Historique** : durée, taille, vitesse moyenne, statut de hash pour
  chaque téléchargement terminé/échoué/annulé
- **Import / Export** : sauvegarde/restauration de la liste en JSON
- **Notifications navigateur** : à la fin d'un téléchargement ou en cas
  d'erreur
- **Système de plugins** : dépose un `.js` dans `backend/src/plugins/`
  pour te brancher sur les événements du gestionnaire (exemple fourni)
- **API REST complète** et **WebSocket** authentifié pour le temps réel

---

## Démarrage rapide avec Docker (recommandé)

```bash
git clone <ce-repo>
cd download-manager
docker compose up --build
```

→ **http://localhost:4000**

**Connexion par défaut : `admin` / `admin123`** — change-la immédiatement,
ou définis `ADMIN_USERNAME` / `ADMIN_PASSWORD` dans `docker-compose.yml`
avant le premier démarrage. Change aussi `JWT_SECRET` en production.

Les données (base SQLite + fichiers) persistent dans le volume Docker
`downloads-data`. Pour tout réinitialiser :

```bash
docker compose down -v
```

---

## Démarrage en local sans Docker

### Backend

```bash
cd backend
cp .env.example .env   # personnalise ADMIN_USERNAME / ADMIN_PASSWORD / JWT_SECRET
npm install
npm run dev
```

### Frontend (développement, hot-reload)

```bash
cd frontend
npm install
npm run dev
```

→ `http://localhost:5173` (proxy automatique vers l'API backend sur 4000)

### Build de production sans Docker

```bash
cd frontend && npm run build
cp -r dist ../backend/public
cd ../backend && npm start
```

---

## Architecture

```
download-manager/
├── Dockerfile                 # build multi-stage : frontend puis backend
├── docker-compose.yml
├── backend/
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── server.js          # Express + WebSocket authentifié, sert API + frontend
│       ├── db.js              # SQLite, schéma + migrations légères + réglages
│       ├── auth.js            # bcrypt, JWT, middleware requireAuth / requireAdmin
│       ├── bandwidth.js        # TokenBucket pour la limitation de débit
│       ├── eventLog.js         # journal d'événements
│       ├── hashVerify.js       # calcul de hash MD5/SHA1/SHA256 en streaming
│       ├── pluginLoader.js     # charge dynamiquement backend/src/plugins/*.js
│       ├── plugins/
│       │   └── console-notifier.js  # exemple de plugin
│       ├── downloadEngine.js   # streaming HTTP/HTTPS bas niveau, Range, throttle
│       ├── downloadManager.js  # file d'attente, concurrence, planification,
│       │                       # doublons, hash, persistance, reprise
│       ├── utils.js
│       └── routes/
│           ├── downloads.js    # endpoints téléchargements, réglages, export/import, events
│           └── auth.js         # login, /me, gestion des utilisateurs (admin)
└── frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tailwind.config.js
    └── src/
        ├── App.tsx              # auth + navigation par onglets
        ├── api.ts                # client REST (avec token Bearer)
        ├── auth.ts               # session locale (localStorage) + login/logout
        ├── ws.ts                 # WebSocket authentifié, reconnexion auto
        ├── notifications.ts      # Web Notifications API
        ├── types.ts
        └── components/
            ├── Login.tsx
            ├── AddDownloads.tsx   # + catégorie, étiquettes, planification, hash
            ├── Dashboard.tsx
            ├── GlobalControls.tsx # + import/export
            ├── DownloadList.tsx   # recherche, filtre, tri
            ├── DownloadItem.tsx   # + badges catégorie/tags/hash/planification
            ├── History.tsx
            ├── EventLog.tsx
            ├── SettingsPanel.tsx
            └── AdminPanel.tsx
```

### Comment fonctionne la reprise (resume)

1. Premier lancement : requête `GET` avec `Range: bytes=0-0` pour connaître
   taille totale, nom de fichier et support des requêtes par plage.
2. Si le fichier partiel existe et que le range est supporté, reprise avec
   `Range: bytes=<taille_actuelle>-`.
3. Un `AbortController` par tâche coupe le flux proprement en cas de pause
   ou d'annulation.
4. Au redémarrage, toute tâche restée `downloading` repasse en `queued` et
   reprend automatiquement.

### Organisation automatique des fichiers

Le dossier est nommé d'après le fichier sans extension (`Ubuntu.iso` →
`Ubuntu/`). Collision → `Ubuntu (1)/`, `Ubuntu (2)/`, etc.

### Détection de doublons

Si `skip_duplicates` est activé (Paramètres), chaque nouveau lien est
comparé — nom de fichier + taille — aux téléchargements déjà `completed`.
En cas de correspondance, la tâche est marquée terminée sans re-télécharger.

### Limitation de bande passante

Un `TokenBucket` global (réglage `global_speed_limit_bytes`) et, en option,
un bucket par tâche (`speedLimitBytes` à la création) contrôlent le débit en
mettant le flux HTTP en pause/reprise (`res.pause()` / `res.resume()`).

### Vérification de hash

Fournis un hash attendu + algorithme (MD5/SHA-1/SHA-256) à la création d'un
lien. Une fois le fichier terminé, il est relu en streaming pour calculer son
hash réel, comparé au hash attendu (`hash_status`: `match` / `mismatch`).

### Système de plugins

Chaque fichier `.js` dans `backend/src/plugins/` doit exporter une fonction
par défaut recevant `{ downloadManager, logEvent }`. Elle peut s'abonner aux
événements `update`, `progress`, `removed` de `downloadManager` (un
`EventEmitter` Node standard). Voir `console-notifier.js` pour un exemple
minimal (log console à chaque téléchargement terminé/en erreur).

---

## API REST

Toutes les routes sous `/api` (sauf `/api/auth/login`) exigent un en-tête
`Authorization: Bearer <token>`.

| Méthode | Route                             | Description                                |
|---------|-------------------------------------|---------------------------------------------|
| POST    | `/api/auth/login`                   | `{ username, password }` → `{ token, user }` |
| GET     | `/api/auth/me`                      | Utilisateur courant                         |
| GET     | `/api/admin/users`                  | Liste des utilisateurs (admin)              |
| POST    | `/api/admin/users`                  | Créer un utilisateur (admin)                |
| DELETE  | `/api/admin/users/:id`              | Supprimer un utilisateur (admin)            |
| POST    | `/api/downloads`                    | `{ url\|urls, category?, tags?, scheduledAt?, expectedHash?, hashAlgo?, speedLimitBytes? }` |
| GET     | `/api/downloads`                    | Liste toutes les tâches                     |
| GET     | `/api/downloads/export`             | Exporte la liste en JSON                    |
| POST    | `/api/downloads/import`             | Importe une liste JSON                      |
| GET     | `/api/downloads/:id`                | Détail d'une tâche                          |
| DELETE  | `/api/downloads/:id`                | Supprime la tâche et ses fichiers           |
| POST    | `/api/downloads/:id/pause`          | Met en pause                                |
| POST    | `/api/downloads/:id/resume`         | Reprend                                     |
| POST    | `/api/downloads/:id/retry`          | Relance après erreur                        |
| POST    | `/api/downloads/:id/cancel`         | Annule                                      |
| POST    | `/api/downloads/pause-all`          | Pause toutes les tâches actives             |
| POST    | `/api/downloads/resume-all`         | Reprend toutes les tâches en pause/erreur   |
| POST    | `/api/downloads/cancel-all`         | Annule tout ce qui n'est pas terminé        |
| DELETE  | `/api/downloads/completed/clear`    | Supprime les tâches terminées               |
| GET     | `/api/stats`                        | Statistiques agrégées                       |
| GET     | `/api/settings`                     | Réglages actuels                            |
| PUT     | `/api/settings`                     | Met à jour les réglages                     |
| GET     | `/api/events?taskId=&limit=`        | Journal d'événements                        |

### WebSocket (`/ws?token=...`)

- `task:list`, `task:update`, `task:progress`, `task:removed`, `stats`

---

## Réglages disponibles (`/api/settings`)

- `max_concurrent` — téléchargements simultanés (5 par défaut)
- `max_retries` — tentatives automatiques après erreur (3 par défaut)
- `retry_delay_ms` — délai entre tentatives (3000 ms)
- `global_speed_limit_bytes` — limite de débit globale (0 = illimité)
- `skip_duplicates` — `"1"` pour ignorer les fichiers déjà présents
- `destination_root` — dossier racine des téléchargements (chemin serveur)

---

## Sécurité

- Mots de passe hashés avec bcrypt, jamais stockés en clair
- Sessions signées par JWT (`JWT_SECRET` à changer en production)
- Toutes les routes API (hors `/auth/login`) protégées par authentification
- Le tableau d'administration est réservé au rôle `admin`
- Les URLs sont validées (`http`/`https` uniquement) avant tout ajout

## Limites connues de cette version

- Pas de rafraîchissement de token (renouvelle-toi via un nouveau login
  après expiration, 7 jours par défaut)
- La limitation de bande passante est approximative (granularité de l'ordre
  de la seconde), pas un lissage parfait
- Le `destination_root` n'est appliqué qu'aux nouveaux téléchargements
