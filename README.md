# README

## Lancer l'application

Cette application est une interface statique réalisée en **HTML5** et **Tailwind CSS** (chargé via CDN). Elle ne nécessite aucune compilation ni installation de dépendances pour fonctionner.

1. **Cloner ou télécharger le dépôt** :
   ```bash
   git clone https://github.com/Amnd22/dakar_decouverte.git
   cd dakar_decouverte
   ```

2. **Ouvrir l'application** :
   * **Directement dans le navigateur** : double-cliquez sur le fichier `index.html` pour l'ouvrir dans votre navigateur Web (une connexion Internet est requise pour charger Tailwind CSS et les polices Google Fonts).
   * **Via un serveur local (recommandé)** : utilisez l'extension *Live Server* dans VS Code ou lancez un serveur local depuis le dossier racine `dakar_decouverte` :
     ```bash
     python3 -m http.server 8000
     ```
     Puis ouvrez `http://localhost:8000` dans votre navigateur.

---

## Page d'accueil (`index.html`)

La page d'accueil présente brièvement l'application **Dakar Découverte**, propose des liens directs vers la liste des lieux et le formulaire de proposition d'un lieu, et met en avant trois lieux incontournables.

### Haut de page et présentation de l'application
![Capture d'écran - Accueil haut de page](screenshots/accueil-1.jpg)

### Aperçu des lieux à ne pas manquer et pied de page
![Capture d'écran - Accueil lieux mis en avant](screenshots/accueil-2.jpg)

---

## Liste des lieux (`lieux.html`)

La page de liste présente les **6 lieux d'exemple** de la région de Dakar sous forme de cartes en grille responsive, accompagnées d'une barre de recherche par nom et de filtres par catégorie (*Culture*, *Nature*, *Loisirs*, *Restauration*).

### Haut de page, recherche, filtres et premières cartes
![Capture d'écran - Liste des lieux haut de page](screenshots/lieux-1.jpg)

### Suite des cartes de lieux et pied de page
![Capture d'écran - Liste des lieux bas de page](screenshots/lieux-2.jpg)