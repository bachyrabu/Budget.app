# Budget

Une appli de suivi de budget hebdomadaire, simple et sobre (noir et blanc).
Elle fonctionne **sans internet** et garde tes données **sur ton téléphone**.

## Fonctions

- Budget de la semaine, montant restant et barre de progression
- Ajout rapide des dépenses (montant, note, catégorie) et de l'argent reçu
- Calendrier intégré : programme une dépense à une date future, elle s'ajoute toute seule le jour venu
- Statistiques : dépenses par jour, répartition par catégorie, semaine après semaine
- Alerte quand tu dépasses ton montant du jour
- Sauvegarde et restauration de tes données

## Contenu du projet

| Fichier | Rôle |
| --- | --- |
| `index.html` | Toute l'appli (page, style et code) |
| `manifest.webmanifest` | Nom, couleurs et icônes pour l'installation |
| `sw.js` | Fait marcher l'appli hors ligne |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Icônes de l’appli |
| `.nojekyll` | Demande à GitHub Pages de publier les fichiers tels quels |

## Mettre l'appli en ligne (GitHub Pages)

1. Crée un nouveau dépôt sur GitHub, par exemple `budget-app`.
2. Envoie-y tous les fichiers de ce dossier (« Add file » > « Upload files »), sans les mettre dans un sous-dossier.
3. Dans « Settings » > « Pages », choisis « Deploy from a branch », la branche `main` et le dossier `/ (root)`, puis enregistre.
4. Après une ou deux minutes, l'appli est disponible à l'adresse `https://TON-NOM.github.io/budget-app/`.

## L'installer sur le téléphone

- **Directement depuis le navigateur** : ouvre l'adresse dans Chrome, puis menu ⋮ > « Ajouter à l'écran d'accueil » ou « Installer l'application ».
- **Sous forme d'APK** : sur un ordinateur, va sur [pwabuilder.com](https://www.pwabuilder.com), colle l'adresse de l'appli, puis « Package for stores » > Android. L'APK se trouve dans le zip téléchargé.

## Faire une mise à jour

1. Modifie `index.html`.
2. Dans `sw.js`, change `budget-v1` en `budget-v2` (puis `v3`, etc.) pour que les téléphones récupèrent la nouvelle version.
3. Renvoie les fichiers modifiés sur GitHub.
