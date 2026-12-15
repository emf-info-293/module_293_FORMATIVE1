# Module 293 – Évaluation formative 1

## Une page pour le VéloClub Sarine

Le VéloClub Sarine souhaite présenter ses activités et ses prochaines sorties. Ta mission est de créer **une seule page web** en HTML et CSS. Cette activité te permet de t'entraîner avant une évaluation : soigne autant la structure du code que l'apparence de la page.

**Durée indicative :** 90 minutes.  
**Technologies :** HTML5 et CSS3.  
**Affichage évalué :** ordinateur. Aucune media query ni version mobile n'est demandée.

## Travail demandé

Crée les fichiers `index.html` et `style.css` à la racine du dépôt. Utilise l'image fournie dans `images/velo.svg`. La page doit s'ouvrir directement dans un navigateur, sans installation ni serveur. Ne crée pas de deuxième page HTML et n'utilise pas de JavaScript ni de framework CSS.

### 1. En-tête et navigation

- Place le nom **VéloClub Sarine** et un menu de trois liens dans l'en-tête.
- Les liens **Accueil**, **Activités** et **Sorties** mènent aux sections correspondantes de cette même page grâce à des ancres.
- Utilise **Flexbox** pour placer le nom à gauche et les liens à droite, alignés verticalement.

### 2. Présentation

Dans la section « Bienvenue », affiche le titre et le texte suivants :

> Bienvenue au VéloClub Sarine
>
> Notre club réunit les passionnés de vélo de la région de Fribourg. Débutants ou cyclistes confirmés, chacun trouve sa place lors de nos sorties conviviales.

Place l'image fournie à côté du texte à l'aide de **Flexbox**. Ajoute un texte alternatif pertinent à l'image.

### 3. Activités

Ajoute un titre « Nos activités », puis trois blocs côte à côte grâce à **Flexbox**. Chaque bloc contient un titre et une phrase :

- **Vélo de route** — Découvre les routes de la région en groupe.
- **VTT** — Explore les chemins et les sentiers en forêt.
- **Balades** — Profite de sorties tranquilles accessibles à tous.

### 4. Tableau des sorties

Ajoute le titre « Prochaines sorties » et réalise un tableau HTML avec une ligne d'en-tête et les trois lignes suivantes :

| Date | Activité | Départ | Niveau |
|---|---|---|---|
| 10 avril | Vélo de route | Fribourg | Intermédiaire |
| 24 avril | VTT | Marly | Confirmé |
| 8 mai | Balade | Granges-Paccot | Débutant |

Utilise les balises `table`, `thead`, `tbody`, `tr`, `th` et `td`. Les en-têtes de colonnes ont l'attribut `scope="col"`. Aucune fusion de cellules n'est demandée.

### 5. Pied de page

Ajoute le texte « © VéloClub Sarine » et un lien vers [SuisseMobile](https://www.schweizmobil.ch). Le lien s'ouvre dans un nouvel onglet et utilise `rel="noopener noreferrer"`.

## Mise en forme

Voici les valeurs à respecter pour obtenir une présentation cohérente :

| Élément | Mise en forme demandée |
|---|---|
| Ensemble de la page | Police Verdana, sans-serif ; texte noir ; largeur maximale de 800 px ; contenu centré |
| En-tête | Fond vert foncé `#006400`, texte et liens blancs, marge intérieure de 20 px |
| Menu | Liens sans soulignement, espacés de 20 px |
| Contenu principal | Marge intérieure de 20 px |
| Titre principal | Couleur `#006400` |
| Présentation | Image d'environ 200 px de large ; espace de 20 px entre l'image et le texte |
| Blocs d'activités | Fond vert pâle `#eef6ec`, marge intérieure de 15 px, espace de 20 px entre les blocs |
| Tableau | Largeur 100 %, bordures fusionnées de 1 px gris `#cccccc`, cellules avec 10 px de marge intérieure, texte aligné à gauche |
| En-tête du tableau | Fond `#006400`, texte blanc |
| Pied de page | Texte centré, bordure supérieure verte, espace intérieur de 20 px |

À titre de repère, la page se lit de haut en bas ainsi : en-tête et menu, présentation avec image à côté du texte, trois blocs d'activités côte à côte, tableau, puis pied de page. Les tailles et espacements peuvent varier légèrement tant que le résultat reste lisible et proche de cette description.

## Structure et qualité du code

- Utilise les éléments sémantiques adaptés, notamment `header`, `nav`, `main`, `section` et `footer`.
- Définis la langue française, l'encodage UTF-8 et un titre de page pertinent.
- Lie correctement la feuille CSS au document HTML.
- Indente ton code et choisis des noms de classes et d'identifiants compréhensibles.
- Ne mets pas en page le contenu avec un tableau ; celui-ci sert uniquement aux données des sorties.

## Autoévaluation

| Critère | Points |
|---|---:|
| Structure HTML sémantique, document et CSS correctement liés | 4 |
| Contenus, image et texte alternatif | 3 |
| Flexbox : en-tête, présentation et trois activités | 6 |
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
