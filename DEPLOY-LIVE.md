# PIVUS — Activer l'édition EN DIRECT (publication pour tous)

Objectif : quand tu modifies un texte dans l'admin, le changement apparaît
**immédiatement pour tous les visiteurs** (ordinateur, mobile, etc.) — sans
réexporter ni redéployer.

Pour ça, le site a besoin d'un petit « backend » : deux fonctions Netlify
(déjà incluses dans ce dossier) + le stockage **Netlify Blobs** (intégré, rien
à installer ni à payer sur l'offre gratuite).

---

## ⚠️ Important : le glisser-déposer ne suffit PAS pour le mode live

Le dépôt par glisser-déposer publie des fichiers statiques mais **n'installe pas**
le composant nécessaire au backend. Pour l'édition en direct, déploie via **GitHub**
(recommandé, une seule fois) ou via la **CLI Netlify**.

Bonne nouvelle : une fois connecté à GitHub, c'est **plus simple** qu'avant —
tes futures modifications de texte sont instantanées et tu n'as plus jamais à
redéployer quoi que ce soit.

> Si tu restes en glisser-déposer, le site fonctionne quand même : l'admin passe
> en **mode LOCAL** (tu modifies, tu cliques « Exporter », tu remplaces
> `content-overrides.json` et tu redéploies). C'est le comportement de secours.

---

## Méthode recommandée — GitHub + Netlify (≈ 5 min, une seule fois)

1. **Crée un dépôt** sur https://github.com (bouton « New repository »).
2. **Mets-y ce dossier** (`pivus-netlify`). Le plus simple sans ligne de commande :
   sur la page du dépôt vide → « uploading an existing file » → glisse tous les
   fichiers **et le sous-dossier `netlify/`** → « Commit ».
3. Sur https://app.netlify.com → **Add new site → Import an existing project →
   GitHub** → choisis ton dépôt.
   - Build command : *(laisse vide)*
   - Publish directory : `.` (le point)
   - Clique **Deploy**.
4. **Définis le mot de passe admin** : dans Netlify → **Site configuration →
   Environment variables → Add a variable** :
   - Key : `ADMIN_PASSWORD`
   - Value : *(ton mot de passe — choisis-en un solide)*
   - Enregistre, puis **Deploys → Trigger deploy → Deploy site** pour qu'il soit pris en compte.

C'est fini. Va sur `https://ton-site.netlify.app/admin-pivus`, connecte-toi avec
ce mot de passe (le champ « identifiant » peut rester `admin`), modifie un texte :
la barre du bas affiche **« EN DIRECT »** puis **« À jour ✓ — visible par tous »**.
Vérifie sur ton mobile : le changement y est. 🎉

### Mettre à jour le site (design, images…) ensuite
Re-upload les fichiers modifiés dans le dépôt GitHub : Netlify redéploie tout
seul. Tes **textes** publiés via l'admin, eux, ne nécessitent jamais de redéploiement.

---

## Alternative — Netlify CLI (si tu es à l'aise en ligne de commande)
```bash
npm i -g netlify-cli
cd pivus-netlify
netlify deploy --build --prod
```
Puis définis `ADMIN_PASSWORD` dans le dashboard Netlify (étape 4 ci-dessus).

---

## Comment savoir dans quel mode je suis ?
Connecte-toi à `/admin-pivus` et regarde la barre du bas :
- **« EN DIRECT »** (vert) = backend actif, publication pour tous automatique.
- **« LOCAL »** (jaune) = pas de backend, utilise « Exporter » + redéploiement.

---

## Sécurité
- Le mot de passe n'est **jamais** dans le code : il vit uniquement dans la
  variable d'environnement `ADMIN_PASSWORD`, côté serveur Netlify.
- La connexion renvoie un jeton signé (HMAC) valable 8 h ; toute écriture de
  contenu exige ce jeton. Les visiteurs ne peuvent que **lire**.
- Pense à choisir un mot de passe long et unique.
