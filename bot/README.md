# Bot Discord : gestion du roster

Bot "serverless" (aucune machine à laisser allumée) : hébergé sur Cloudflare Workers,
il répond aux commandes Discord et met à jour `data/players.json` directement sur
GitHub, ce qui republie le site automatiquement.

## Commandes

- `/register` : accessible à tout le monde, inscrit le joueur et débloque automatiquement
  Trigger Happy Havoc, Goodbye Despair et Killing Harmony
- `/help` : liste les commandes disponibles
- `/liste joueur:@X` : affiche le roster d'un joueur (accessible à tout le monde)
- `/debloquer perso joueur:@X personnage:<nom>` : attribue un personnage à un joueur ⚠️ staff
- `/debloquer pack joueur:@X jeu:<jeu>` : attribue d'un coup tous les personnages d'un jeu (pack payant ; les 3 jeux gratuits ne sont pas proposés) ⚠️ staff
- `/retirer perso joueur:@X personnage:<nom>` : retire un personnage (il redevient « à débloquer ») ⚠️ staff
- `/retirer pack joueur:@X jeu:<jeu>` : retire d'un coup tous les personnages d'un jeu (ex : pack donné par erreur ; les jeux gratuits ne sont pas proposés) ⚠️ staff
- `/vip espoir donner joueur:@X` : donne le rôle Lycéen de l'Espoir pour 30 jours et débloque tous les personnages ⚠️ staff
- `/vip espoir retirer joueur:@X` : retire ce rôle et reverrouille ce qui a été débloqué par le VIP ⚠️ staff
- `/vip prepa donner joueur:@X` : donne le rôle Lycéen en Cours Préparatoire pour 30 jours et débloque tous les personnages ⚠️ staff
- `/vip prepa retirer joueur:@X` : retire ce rôle et reverrouille ce qui a été débloqué par le VIP ⚠️ staff
- `/inscription ouvrir titre type places max_chapitres min_perso` : remplis ces 5 options
  directement dans Discord, puis un modal s'ouvre pour les 3 derniers champs (personnages
  bannis, ton et attentes RP, planning) ; valide pour ouvrir les inscriptions ⚠️ staff ou Monokuma
- `/inscription image url:<lien> [saison]` : ajoute une image en tête de la page Inscription (inscriptions
  déjà ouvertes ; colle un lien d'image déjà hébergé ailleurs, pas de pièce jointe Discord car
  ces liens expirent au bout de 24-48h) ⚠️ staff ou Monokuma
- `/inscription fermer [saison]` : ferme des inscriptions (l'option saison, avec autocomplétion, est obligatoire seulement si plusieurs inscriptions sont ouvertes en même temps), remet la page Inscription en état "fermé" ⚠️ staff ou Monokuma
- `/inscription saison-finie saison:<saison>` : termine une saison : ferme les inscriptions si elles sont encore ouvertes, supprime l'onglet de la saison dans le Google Sheet et retire l'accès donné (via le champ Gmail de `/inscription ouvrir`) pour cette saison, sauf aux personnes encore concernées par une autre saison ⚠️ staff ou Monokuma
- `/recompense perso joueur:@X` : envoie un MP au joueur avec un menu déroulant pour qu'il
  choisisse lui-même le personnage qu'il veut débloquer parmi ceux qu'il n'a pas encore
  (d'abord une collection, puis un personnage dans cette collection) ⚠️ staff uniquement : "Gérer
  le serveur" ou rôle **Professeur de l'Académie** (`DISCORD_ROLE_PROF`). Le rôle Monokuma ne
  suffit pas : un Monokuma ne donne jamais lui-même les récompenses.

Pour les deux paliers `/vip`, les personnages attribués individuellement via `/debloquer`
restent acquis même après le retrait du rôle.

Le VIP donné via `/vip ... donner` expire automatiquement au bout de **30 jours** : un cron
(déclenché toutes les heures, voir `[triggers]` dans `wrangler.toml`) retire le rôle Discord,
reverrouille les personnages débloqués par le VIP, et envoie un MP au joueur ("Votre abonnement
s'est terminé. Merci de le renouveler !"). Relancer `/vip ... donner` sur un joueur déjà VIP
repart pour 30 jours à partir de ce moment-là.

### Inscriptions à une saison

Plusieurs inscriptions peuvent être ouvertes en même temps (chacune a son formulaire, son compteur, son responsable qui reçoit les MP et son onglet dans le Google Sheet). Deux saisons ouvertes ne peuvent pas avoir le même titre.

`/inscription ouvrir` remplace l'ancien lien Google Form par un vrai formulaire construit
sur le site (page Inscription), qui ne propose à chaque joueur que les personnages qu'il
possède réellement (vérifié aussi côté serveur, impossible de tricher en modifiant le
formulaire). Les réponses des joueurs sont envoyées en MP Discord à la personne qui a
ouvert les inscriptions.

### Google Sheet des inscriptions (facultatif)

Chaque inscription peut aussi être copiée dans un Google Sheet (une ligne par joueur et par saison,
mise à jour s'il renvoie le formulaire). Sans cette config, seuls les MP sont envoyés.

1. Crée un Google Sheet vide, puis Extensions > Apps Script.
2. Colle le contenu de `bot/google-sheet-script.gs` et remplace `CLE_SECRETE` par une chaîne de ton choix.
3. Déployer > Nouveau déploiement > Application Web : exécuter en tant que **toi**, accès **Tout le monde**. Copie l'URL.
4. Dans `bot/` : `npx wrangler secret put SHEETS_WEBHOOK_URL` et colle `<URL>?key=<ta clé>`.
5. `npm run deploy`.

Pour que la page du site puisse envoyer les réponses au bot, renseigne l'URL de ton Worker
déployé (la même que ton "Interactions Endpoint URL" du Developer Portal) dans
`js/main.js`, constante `INSCRIPTION_WORKER_URL`, en haut du fichier.

Les commandes marquées ⚠️ staff nécessitent la permission Discord **"Gérer le serveur"**
(modifiable dans Discord : Paramètres du serveur → Intégrations → Danganronpa Rebirth RP Bot).
Les commandes marquées ⚠️ staff ou Monokuma sont aussi accessibles aux membres qui ont le
rôle **Monokuma**, même sans "Gérer le serveur" (l'ID du rôle est dans `bot/wrangler.toml`,
`DISCORD_ROLE_MONOKUMA`).

---

## Mise en place (à faire une seule fois)

Étapes que **toi seul** dois faire (identifiants/comptes personnels) :

### 1. Créer l'application Discord
1. Va sur https://discord.com/developers/applications → **New Application**.
2. Onglet **Bot** → **Add Bot** → copie le **Token** (garde-le secret).
3. Onglet **General Information** → copie l'**Application ID** et la **Public Key**.
4. Onglet **OAuth2 → URL Generator** : coche `bot` et `applications.commands`,
   permission `Send Messages`. Ouvre l'URL générée pour inviter le bot sur ton serveur.

### 1bis. Pour la commande /vip (optionnel)
Le bot doit pouvoir gérer les rôles Lycéen de l'Espoir et Lycéen en Cours Préparatoire lui-même :
1. Dans **Paramètres du serveur → Rôles**, place le rôle du bot **au-dessus** de ces deux rôles
   dans la liste (Discord interdit à un bot de gérer un rôle placé au-dessus du sien).
2. Coche la permission **Gérer les rôles** pour le bot (Paramètres du serveur → Intégrations
   → Danganronpa Rebirth RP Bot, ou en réinvitant le bot avec cette permission cochée dans
   l'URL Generator).
3. Les IDs des deux rôles sont déjà renseignés dans `bot/wrangler.toml`
   (`DISCORD_ROLE_ESPOIR`, `DISCORD_ROLE_PREPA`). Si tu dois les changer, mode développeur
   activé → clic droit sur le rôle → Copier l'ID.

### 2. Créer un token GitHub (accès en écriture au repo)
1. https://github.com/settings/tokens?type=beta → **Generate new token** (fine-grained).
2. Repository access : seulement `danganronpa-rebirth-rp`.
3. Permissions : **Contents → Read and write**.
4. Génère et copie le token (il ne sera plus affiché ensuite).

### 3. Installer et déployer sur Cloudflare Workers
Dans le dossier `bot/` :

```bash
npm install
npx wrangler login
```

Ceci ouvre ton navigateur pour connecter ton compte Cloudflare (gratuit).

Ensuite, définis les secrets (ils te seront demandés en saisie masquée, jamais stockés dans le repo) :

```bash
npx wrangler secret put DISCORD_PUBLIC_KEY
npx wrangler secret put GITHUB_TOKEN
npx wrangler secret put DISCORD_BOT_TOKEN
```

Colle la Public Key Discord, le token GitHub, puis le **Bot Token** Discord (étape 1, nécessaire
pour que le bot puisse attribuer/retirer le rôle VIP).

Déploie :

```bash
npm run deploy
```

Wrangler affiche une URL du type `https://danganronpa-rebirth-rp-bot.<ton-compte>.workers.dev`.
**Copie cette URL.**

### 4. Connecter Discord au Worker
Retourne sur https://discord.com/developers/applications → ton app → **General Information**
→ champ **Interactions Endpoint URL** → colle l'URL du Worker → Save.
(Discord vérifie automatiquement la signature ; si ça échoue, revérifie l'étape des secrets.)

### 5. Enregistrer les commandes slash
Toujours dans `bot/` :

```bash
# PowerShell
$env:DISCORD_APP_ID="ton_application_id"; $env:DISCORD_BOT_TOKEN="ton_bot_token"; node register-commands.mjs
```

Les commandes `/roster ...` apparaissent alors dans Discord : **jusqu'à 1h** pour des commandes
globales (comportement par défaut). Pour un test instantané sur un seul serveur, ajoute
`DISCORD_GUILD_ID` (clic droit sur l'icône du serveur en mode développeur → Copier l'ID) :

```bash
$env:DISCORD_APP_ID="..."; $env:DISCORD_BOT_TOKEN="..."; $env:DISCORD_GUILD_ID="id_du_serveur"; node register-commands.mjs
```

---

> ⚠️ Enregistre toujours les commandes **avec** `DISCORD_GUILD_ID` (ID du serveur : 1178733678080294963). Une copie globale
> en plus d'une copie serveur donne des commandes en double dans Discord (dont une ancienne version).
> Si des doublons réapparaissent, supprime la copie globale : `PUT /applications/<APP_ID>/commands` avec le corps `[]`.

## Mettre à jour le bot plus tard
Après une modif de `bot/worker.js` :

```bash
npm run deploy
```

Après une modif des commandes dans `bot/register-commands.mjs`, relance l'étape 5.
