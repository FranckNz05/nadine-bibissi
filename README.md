# Portfolio de Nadine Madassou

Site statique d'une page (HTML et CSS, sans dépendance ni étape de build).

| Fichier | Rôle |
| --- | --- |
| `index.html` | Le portfolio : accueil, à propos, expérience, formation, compétences, contact |
| `cv.html` | Le CV d'une page, imprimable (format A4) |
| `Nadine-Madassou-CV.pdf` | Le CV en PDF, téléchargé par les boutons du site |
| `favicon.svg` | Icône d'onglet (initiales) |
| `vercel.json` | URL propres (`/cv`) et téléchargement forcé du PDF |

## Avant la mise en ligne

1. **Photo** : déposer la photo dans `assets/photo.jpg`, puis remplacer `NM` par la balise `<img>` indiquée en commentaire dans `index.html` (bloc `.portrait`) et dans `cv.html` (bloc `.photo`).
2. **Téléphone** : il figure dans le CV (HTML et PDF) mais il est en commentaire sur le site. Le décommenter dans la section Contact de `index.html` si Nadine accepte qu'il soit public. À l'inverse, s'il ne doit pas être public, le retirer aussi de `cv.html` puis régénérer le PDF : le PDF est téléchargeable par tout le monde.
3. Régénérer le PDF après toute modification de `cv.html` (voir ci-dessous).

## Régénérer le PDF

Avec Microsoft Edge (ou Chrome), depuis ce dossier, dans PowerShell :

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --no-pdf-header-footer --print-to-pdf="$PWD\Nadine-Madassou-CV.pdf" "$PWD\cv.html"
```

Si le chemin contient des caractères non latins et que la commande échoue, copier `cv.html` dans un dossier comme `C:\temp`, lancer la commande là-bas puis recopier le PDF. On peut aussi ouvrir `cv.html` dans le navigateur, faire Ctrl+P, choisir « Enregistrer au format PDF », marges « Aucune », sans en-têtes ni pieds de page, avec les graphiques d'arrière-plan.

## Déployer sur Vercel

**Option A : sans ligne de commande**

1. Créer un dépôt GitHub (privé ou public) et y pousser ce dossier.
2. Sur vercel.com : *Add New… → Project*, importer le dépôt.
3. Framework Preset : **Other**. Pas de Build Command, Output Directory vide (la racine). Cliquer sur *Deploy*.

**Option B : avec la CLI**

```powershell
npm i -g vercel
```

```powershell
vercel
```

```powershell
vercel --prod
```

La première commande `vercel` (lancée dans ce dossier) demande de se connecter et de lier le projet ; répondre « Other » / pas de build si on vous le demande.

Le site est servi tel quel : aucune police ni script externe, donc rapide même sur une connexion mobile lente.
