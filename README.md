# qr-redirect-noe-gugu

Redirection du QR code. L'URL imprimée dans le QR ne change jamais ; seule la destination change.

* URL du QR : `https://qr-redirect-noe-gugu.pages.dev`
* Hébergement : Cloudflare Pages, redéploiement automatique à chaque push sur `main`

## Changer la destination

Le **seul** fichier à modifier est `_redirects`. Il contient une seule ligne :

```
/  https://destination-actuelle.com  302
```

Remplace uniquement l'URL du milieu. Garde le `/` au début et le `302` à la fin.

### Depuis un téléphone (github.com)

1. Ouvre le repo sur github.com dans le navigateur du téléphone (connecté à ton compte).
2. Touche le fichier `_redirects`.
3. Touche l'icône crayon (✏️) en haut à droite du fichier. Si elle n'apparaît pas, passe en « version ordinateur » via le menu du navigateur.
4. Remplace l'URL par la nouvelle destination (elle doit commencer par `https://`).
5. Touche **Commit changes…**, laisse l'option « Commit directly to the main branch » cochée, puis confirme.

### Délai

Cloudflare redéploie automatiquement : la nouvelle destination est active après environ **1 minute**. Pour vérifier, scanne le QR (ou ouvre l'URL) en navigation privée.

## Pourquoi un 302 et pas un 301

Un 301 (« permanent ») est mis en cache par les navigateurs : les personnes ayant déjà scanné le QR continueraient d'aller vers l'ancienne destination. Le 302 (« temporaire ») est revérifié à chaque scan. **Ne jamais mettre 301.**

## Fichiers

| Fichier | Rôle |
|---|---|
| `_redirects` | La redirection. Seul fichier à modifier. |
| `index.html` | Page de repli minimale, affichée seulement si la redirection ne s'applique pas. |

## Mise en place (une seule fois)

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Autorise l'accès au repo privé `qr-redirect-noe-gugu`.
3. Nom du projet : `qr-redirect-noe-gugu` (c'est lui qui donne l'URL `.pages.dev`).
4. Framework preset : **None**. Build command : vide. Build output directory : `/`.
5. **Save and Deploy**, puis vérifie que l'URL redirige bien **avant** de générer le QR.
6. Ajoute l'ami comme collaborateur : GitHub → Settings → Collaborators → Add people (droits d'écriture).

Domaine perso (optionnel) : à brancher dans Cloudflare Pages → Custom domains **avant** de générer le QR, puisque l'URL du QR ne peut plus changer ensuite.
