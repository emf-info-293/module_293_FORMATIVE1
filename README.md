# Module 293 – Évaluation formative 1

## Une page pour la Médiathèque du Parc

La Médiathèque du Parc souhaite présenter ses services et ses horaires. Ta mission est de créer **une seule page web** en HTML et CSS. Cette activité te permet de t'entraîner avant une évaluation : soigne la structure du code et l'apparence de la page.

**Durée indicative :** 90 minutes.  
**Technologies :** HTML5 et CSS3.  
**Affichage évalué :** ordinateur.

## Travail demandé

Crée les fichiers `index.html` et `style.css` à la racine du dépôt. Utilise l'image fournie dans `images/livres.svg`. La page doit s'ouvrir directement dans un navigateur, sans installation ni serveur. Ne crée pas de deuxième page HTML et n'utilise pas de JavaScript ni de framework CSS.

### 1. En-tête et navigation

- Place le nom **Médiathèque du Parc** et un menu de trois liens dans l'en-tête.
- Les liens **Accueil**, **Services** et **Horaires** mènent aux sections correspondantes de cette même page grâce à des ancres.
- Utilise **Flexbox** pour placer le nom à gauche et les liens à droite, alignés verticalement.

### 2. Présentation

Dans la section « Bienvenue », affiche le titre et le texte suivants :

> Bienvenue à la Médiathèque du Parc
>
> Découvre un lieu ouvert à toutes et à tous pour lire, apprendre et partager. Notre équipe t'accueille et te conseille dans tes découvertes.

Place l'image fournie à côté du texte à l'aide de **Flexbox**. Ajoute un texte alternatif pertinent à l'image.

### 3. Services

Ajoute un titre « Nos services », puis trois blocs côte à côte grâce à **Flexbox**. Chaque bloc contient un titre et une phrase :

- **Emprunter** — Choisis des livres, des bandes dessinées et des magazines.
- **Étudier** — Profite d'un espace calme pour travailler ou lire.
- **Participer** — Découvre nos ateliers et nos rencontres autour des livres.

### 4. Tableau des horaires

Ajoute le titre « Horaires d'ouverture » et réalise un tableau HTML avec une ligne d'en-tête et les quatre lignes suivantes :

| Jour | Matin | Après-midi |
|---|---|---|
| Lundi | Fermé | 14h00 – 18h00 |
| Mardi | 09h00 – 12h00 | 14h00 – 18h00 |
| Mercredi | 09h00 – 12h00 | 14h00 – 17h00 |
| Samedi | 09h00 – 12h00 | Fermé |

Utilise les balises `table`, `thead`, `tbody`, `tr`, `th` et `td`. Les en-têtes de colonnes ont l'attribut `scope="col"`. Aucune fusion de cellules n'est demandée.

### 5. Pied de page

Ajoute le texte « © Médiathèque du Parc » et un lien vers [Bibliomedia](https://www.bibliomedia.ch/). Le lien s'ouvre dans un nouvel onglet et utilise `rel="noopener noreferrer"`.

## Mise en forme

Voici les valeurs à respecter :

| Élément | Mise en forme demandée |
|---|---|
| Ensemble de la page | Police Verdana, sans-serif ; texte noir ; largeur maximale de 800 px ; contenu centré |
| En-tête | Fond bleu foncé `#164b60`, texte et liens blancs, marge intérieure de 20 px |
| Menu | Liens sans soulignement, espacés de 20 px |
| Contenu principal | Marge intérieure de 20 px |
| Titre principal | Couleur `#164b60` |
| Présentation | Image d'environ 200 px de large ; espace de 20 px entre l'image et le texte |
| Blocs de services | Fond bleu pâle `#e8f2f5`, marge intérieure de 15 px, espace de 20 px entre les blocs |
| Tableau | Largeur 100 %, bordures fusionnées de 1 px gris `#cccccc`, cellules avec 10 px de marge intérieure, texte aligné à gauche |
| En-tête du tableau | Fond `#164b60`, texte blanc |
| Pied de page | Texte centré, bordure supérieure bleue, espace intérieur de 20 px |

À titre de repère, la page se lit de haut en bas ainsi : en-tête et menu, présentation avec image à côté du texte, trois blocs de services côte à côte, tableau, puis pied de page. Les tailles et espacements peuvent varier légèrement tant que le résultat reste lisible et proche de cette description.

## Structure et qualité du code

- Utilise les éléments sémantiques adaptés, notamment `header`, `nav`, `main`, `section` et `footer`.
- Définis la langue française, l'encodage UTF-8 et un titre de page pertinent.
- Lie correctement la feuille CSS au document HTML.
- Indente ton code et choisis des noms de classes et d'identifiants compréhensibles.
- Ne mets pas en page le contenu avec un tableau ; celui-ci sert uniquement aux horaires.

## Autoévaluation

| Critère | Points |
|---|---:|
| Structure HTML sémantique, document et CSS correctement liés | 4 |
| Contenus, image et texte alternatif | 3 |
| Flexbox : en-tête, présentation et trois services | 6 |
| Tableau : structure, données et en-têtes | 4 |
| Mise en forme et lisibilité | 4 |
| Liens et ancres fonctionnels | 2 |
| Code propre et fichiers nommés correctement | 2 |
| **Total** | **25** |

## Avant de rendre ton travail

- [ ] J'ai créé une seule page HTML et une feuille de style séparée.
- [ ] Ma page s'affiche correctement sur un écran d'ordinateur.
- [ ] Les trois liens du menu mènent aux bonnes sections.
- [ ] J'ai utilisé Flexbox pour les trois zones demandées.
- [ ] Mon tableau contient les bonnes données et des en-têtes de colonnes.
- [ ] L'image s'affiche et possède un texte alternatif.
- [ ] Le lien externe fonctionne et s'ouvre dans un nouvel onglet.
- [ ] J'ai enregistré et déposé tous mes fichiers dans le dépôt GitHub.


## Exemples de résultat attendu

Ces maquettes sont des repères visuels. De légères différences de police, de retour à la ligne et d'espacement sont acceptées. Le contenu de la page est évalué sur ordinateur ; la vue mobile est un exemple complémentaire d'adaptation, sans exigence de reproduction au pixel près.

### Sur ordinateur

![Maquette du résultat attendu sur ordinateur : en-tête, présentation, trois services et tableau des horaires](maquettes/resultat-ordinateur.svg)

### Sur mobile

![Maquette du résultat possible sur un écran mobile : éléments réorganisés en colonne](maquettes/resultat-mobile.svg)

### Précisions sur les styles et les dispositions

- **Largeur :** la page occupe l'espace disponible jusqu'à une largeur maximale de 800 px et est centrée. Le fond extérieur peut être blanc ou gris très clair.
- **Texte :** utilise Verdana ou une police sans empattement. Le texte courant et les liens du menu sont de 16 px. Le titre principal est gras et bleu foncé ; les titres de sections sont gras et mesurent environ 24 px. Les titres des services sont gras et mesurent environ 19 px.
- **En-tête :** les éléments sont alignés verticalement ; sépare le nom et le menu avec Flexbox. Le nom est en gras et les liens sont blancs et non soulignés.
- **Présentation :** l'illustration de 200 px de large est à gauche et le texte à droite, avec 20 px d'écart ; conserve les proportions de l'image.
- **Services :** les trois blocs sont de largeur similaire, alignés sur une ligne et séparés de 20 px. Prévois 15 px de marge intérieure par bloc et un fond bleu pâle.
- **Horaires :** utilise les couleurs, bordures et marges du tableau de mise en forme ci-dessus ; les trois colonnes restent lisibles et les données sont alignées à gauche.
- **Pied de page :** place une bordure bleue au-dessus du texte centré ; le lien externe est identifiable.

**Petit écran, sans media query :** laisse les éléments Flexbox passer à la ligne lorsque la place manque, par exemple avec `flex-wrap: wrap`, des largeurs souples et `max-width: 100%` pour l'image. Le menu peut alors passer sous le nom, la présentation s'empiler et les services passer les uns sous les autres. Le tableau doit rester lisible ; un défilement horizontal local est acceptable sur un écran très étroit. Ajoute la balise viewport à la page. N'utilise pas de `@media` pour cet exercice.
