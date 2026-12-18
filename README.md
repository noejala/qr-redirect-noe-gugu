# qr-redirect-noe-gugu

Un QR code fixe dont on choisit la destination. Le QR ne change jamais ; seule la destination change.

![QR code](qr-code.png)

* `qr-code.png` : pour partager ou imprimer en petit
* `qr-code.svg` : pour imprimer en grand (vectoriel, reste net à toutes les tailles)

⚠️ Pour que le QR reste valable pour toujours, ne jamais : renommer le repo, changer le pseudo GitHub `noejala`, désactiver GitHub Pages, repasser le repo en privé, ou le supprimer.

* URL du QR : `https://noejala.github.io/qr-redirect-noe-gugu/`
* Hébergement : GitHub Pages, redéploiement automatique à chaque push sur `main`
* Repo public (obligatoire pour GitHub Pages gratuit) : tout le monde peut le lire, seuls le propriétaire et les collaborateurs peuvent le modifier.

## Changer la destination

Le **seul** fichier à modifier est `index.html`, et une seule ligne dedans (signalée par un commentaire) :

```html
<meta http-equiv="refresh" content="0; url=https://destination-actuelle.com">
```

Remplace uniquement l'URL après `url=`. Garde le `0; ` devant et les guillemets.

### Depuis un téléphone (github.com)

1. Ouvre le repo sur github.com dans le navigateur du téléphone (connecté à ton compte).
2. Touche le fichier `index.html`.
3. Touche l'icône crayon (✏️) en haut à droite du fichier. Si elle n'apparaît pas, passe en « version ordinateur » via le menu du navigateur.
4. Remplace l'URL par la nouvelle destination (elle doit commencer par `https://`).
5. Touche **Commit changes…**, laisse l'option « Commit directly to the main branch » cochée, puis confirme.

### Délai

* Redéploiement GitHub Pages : environ **1 minute** (visible dans l'onglet **Actions** du repo).
* GitHub Pages garde la page en cache jusqu'à **10 minutes** : un téléphone qui a scanné récemment peut encore voir l'ancienne destination pendant ce temps.
* Pour vérifier tout de suite : ouvre l'URL en navigation privée.

## Mise en place (déjà faite)

* GitHub Pages activé : Settings → Pages → Deploy from a branch → `main` / `/ (root)`.
* Ajouter l'ami : Settings → Collaborators → Add people (droits d'écriture).
* Domaine perso (optionnel) : à brancher dans Settings → Pages → Custom domain **avant** de générer le QR, puisque l'URL du QR ne peut plus changer ensuite.
