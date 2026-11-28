# Issa NIANG — Portfolio

Portfolio personnel d’Issa Niang, développeur front-end basé à Dakar. Le site présente son profil, ses projets et ses moyens de contact.

## Contenu

- Présentation personnelle et compétences
- Sélection de projets avec liens vers les démonstrations et dépôts
- Page « À propos »
- Téléchargement du CV
- Coordonnées, liens sociaux et formulaire de contact
- Mise en page responsive

## Technologies

- HTML5
- CSS généré avec Tailwind CSS
- JavaScript côté client pour le menu mobile
- Font Awesome pour les icônes

Le dépôt ne contient pas de `package.json` : le site est actuellement servi comme un site statique, sans étape de compilation documentée.

## Lancer le site en local

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/issaniang17/Issa-Portfolio.git
   cd Issa-Portfolio
   ```

2. Ouvrir `index.html` dans un navigateur.

   Pour tester avec un serveur HTTP local, vous pouvez utiliser, par exemple :

   ```bash
   python3 -m http.server 8000
   ```

   Puis ouvrir [http://localhost:8000](http://localhost:8000).

## Structure du dépôt

```text
Issa-Portfolio/
├── cv/
│   └── Issa_NIANG_CV.pdf
├── img/                 Images du profil et des projets
├── src/
│   ├── about.html       Page de présentation
│   ├── input.css        Source CSS
│   └── output.css       Feuille de style utilisée par le site
└── index.html           Page d’accueil et section contact
```

## Personnalisation

- Modifiez `index.html` pour mettre à jour la page d’accueil, les projets ou les coordonnées.
- Modifiez `src/about.html` pour actualiser la page « À propos ».
- Placez les images et autres ressources dans `img/`, puis mettez à jour leurs chemins dans les pages HTML.
- Remplacez `cv/Issa_NIANG_CV.pdf` pour publier une nouvelle version du CV.

## Contact

- GitHub : [@issaniang17](https://github.com/issaniang17)
- LinkedIn : [issa-niang](https://www.linkedin.com/in/issa-niang-82435725b/)
- E-mail : [niangissa705@gmail.com](mailto:niangissa705@gmail.com)

## Licence

Aucun fichier de licence n’étant présent dans le dépôt, les conditions de réutilisation ne sont pas spécifiées. Ajoutez une licence si vous souhaitez autoriser explicitement la réutilisation du projet.
