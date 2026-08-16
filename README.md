# kubix-pages

Pages publiques du jeu **KuBix 2D**, servies par GitHub Pages.

Ce dépôt est public **uniquement** parce que GitHub Pages n'expose pas un dépôt
privé sur le plan gratuit. Le code source du jeu reste dans un dépôt privé
distinct — ici, il n'y a que les quatre pages destinées à être lues par tout le
monde.

| Fichier | Rôle | Adresse |
|---|---|---|
| `index.html` | Page d'accueil — champ *Site web* de la fiche Play | `/` |
| `privacy.html` | Politique de confidentialité — **exigée** par Google Play | `/privacy.html` |
| `terms.html` | Conditions d'utilisation | `/terms.html` |
| `join.html` | Page d'invitation à un groupe : ouvre le jeu sur le code, ou renvoie vers le Store | `/join.html#ABC123` |

## Mise à jour

Les originaux vivent dans le dépôt du jeu, sous `docs/`. Après modification :

```bash
cp ../KuBix_2D/docs/{privacy,terms,join}.html .
git add -A && git commit -m "maj des pages" && git push
```

GitHub Pages republie en une à deux minutes.

## Réglage

*Settings → Pages → Source : Deploy from a branch → `main` / `(root)`*
