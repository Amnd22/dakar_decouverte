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

---

## Fiches détaillées des lieux (`lieu-*.html`)

Chaque lieu dispose de sa propre fiche détaillée accessible depuis la liste des lieux, présentant son image, sa catégorie, son adresse ou sa zone, ses horaires indicatifs, une description complète et un bouton de retour à la liste.

### Île de Gorée (`lieu-goree.html`)
![Capture d'écran - Fiche Île de Gorée](screenshots/lieu-goree.jpg)

### Monument de la Renaissance africaine (`lieu-renaissance.html`)
![Capture d'écran - Fiche Monument de la Renaissance africaine](screenshots/lieu-renaissance.jpg)

### Lac Rose (Lac Retba) (`lieu-lac-rose.html`)
![Capture d'écran - Fiche Lac Rose](screenshots/lieu-lac-rose.jpg)

### Plage de Ngor (`lieu-ngor.html`)
![Capture d'écran - Fiche Plage de Ngor](screenshots/lieu-ngor.jpg)

### Chez Loutcha (`lieu-loutcha.html`)
![Capture d'écran - Fiche Chez Loutcha](screenshots/lieu-loutcha.jpg)

### Musée des Civilisations noires (`lieu-mcn.html`)
![Capture d'écran - Fiche Musée des Civilisations noires](screenshots/lieu-mcn.jpg)

---

## Formulaire de proposition d'un lieu (`proposer.html`)

La page de proposition permet aux utilisateurs de suggérer un nouveau lieu via un formulaire statique responsive regroupant le nom du lieu, la catégorie, l'adresse ou la zone, une description, l'adresse facultative de l'image, les horaires ou indications d'accès, ainsi que les boutons d'action (*Envoyer ma proposition* et *Annuler*).

### Aperçu du formulaire
![Capture d'écran - Formulaire de proposition d'un lieu](screenshots/proposer.jpg)