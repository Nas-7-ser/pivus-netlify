# PIVUS — Site (déploiement Netlify)

Le site peut tourner de **deux façons** :

| Mode | Comment | Édition du contenu |
|------|---------|--------------------|
| **EN DIRECT** (recommandé) | Déploiement via GitHub ou CLI Netlify | Tu modifies → **publié instantanément pour tous** |
| **LOCAL** (le plus simple) | Glisser-déposer du dossier | Tu modifies → « Exporter » → re-déposer le dossier |

👉 **Pour que tes modifications soient visibles par tous (mobile inclus) sans
redéployer, suis `DEPLOY-LIVE.md`.** C'est le mode qui résout le problème
« ça ne change que sur mon ordinateur ».

---

## Option A — EN DIRECT (publication pour tous) — voir `DEPLOY-LIVE.md`
Déploie via GitHub (≈ 5 min, une fois) puis définis la variable
`ADMIN_PASSWORD` dans Netlify. Ensuite, chaque édition dans `/admin-pivus` est
live immédiatement. Détails complets dans **`DEPLOY-LIVE.md`**.

## Option B — LOCAL (glisser-déposer)
1. Va sur https://app.netlify.com/drop
2. Glisse-dépose **ce dossier entier** (`pivus-netlify`).
3. C'est en ligne. Pour publier des modifications de texte : connecte-toi à
   l'admin, clique **Exporter**, remplace `content-overrides.json` par le fichier
   téléchargé, et re-dépose le dossier.

---

## Contenu du dossier
- `index.html` — la page
- `styles.css` — styles
- `velocity.js`, `fields.js` — moteur des champs de vitesses + cas
- `data.js` — textes/données des sections
- `icons.jsx`, `components.jsx`, `contact.jsx`, `app.jsx`, `edit.jsx`,
  `tweaks-panel.jsx` — interface (React, transpilé dans le navigateur)
- `assets/pivus-mark.png` — logo
- `mentions-legales.html`, `cgv.html`, `cgu.html` — pages légales (trames à compléter)
- `content-overrides.json` — textes (mode LOCAL ; vide au départ)
- `netlify/functions/` — backend (mode EN DIRECT) : `content.mjs`, `login.mjs`
- `netlify.toml`, `package.json` — config du backend
- `_redirects` — accès `/admin-pivus`
- `DEPLOY-LIVE.md` — activer la publication en direct
- `ADMIN-README.md` — guide de l'espace d'administration

---

## Admin
Accès discret : **`/admin-pivus`**.
- **Mode EN DIRECT** : mot de passe = la variable `ADMIN_PASSWORD` que tu définis sur Netlify.
- **Mode LOCAL** : identifiant `admin` / mot de passe `Pivus!2026` (à changer, voir `ADMIN-README.md`).

En mode édition, **tout le texte** est modifiable : titres, paragraphes, boutons,
et le pied de page (e-mail, téléphone, adresse). La barre du bas indique le mode
(**EN DIRECT** vert / **LOCAL** jaune) et l'état de publication.

Les pages légales (`mentions-legales.html`, `cgv.html`, `cgu.html`) sont des
**trames** : complète les passages en *italique* directement dans ces fichiers,
puis fais-les valider par ton conseil juridique avant publication.

> Sécurité : en mode EN DIRECT, le mot de passe vit uniquement côté serveur
> (variable d'environnement), les visiteurs ne peuvent que lire, et l'écriture
> exige un jeton signé. En mode LOCAL, la protection est « côté navigateur »
> (discrète mais pas forte) ; voir `ADMIN-README.md`.
