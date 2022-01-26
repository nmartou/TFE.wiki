# Choix et justifications des technologies

## Frontend

### Librairies
<img src="https://blog.wildix.com/wp-content/uploads/2020/06/react-logo.jpg" alt="logo react" width=200>

### Utilisation de React.js
> Source : https://fr.wikipedia.org/wiki/React

React (aussi appelé React.js ou ReactJS) est une bibliothèque JavaScript libre développée par Facebook depuis 2013. Le but principal de cette bibliothèque est de faciliter la création d'application web monopage, via la création de composants dépendant d'un état et générant une page (ou portion) HTML à chaque changement d'état.

React est une bibliothèque qui ne gère que l'interface de l'application, considéré comme la vue dans le modèle MVC. Elle peut ainsi être utilisée avec une autre bibliothèque ou un framework MVC comme AngularJS. La bibliothèque se démarque de ses concurrents par sa flexibilité et ses performances, en travaillant avec un DOM virtuel et en ne mettant à jour le rendu dans le navigateur qu'en cas de nécessité.

La bibliothèque est utilisée par Netflix (côté serveur uniquement depuis le 25 octobre 2017 pour gagner 50 % de performance), Yahoo, Airbnb, Sony, Atlassian ainsi que par les équipes de Facebook, appliquant le dogfooding sur le réseau social éponyme, Instagram ou encore WhatsApp. À la fin de 2015, WordPress.com annonce Gutenberg, une interface pour les éditeurs de sites WordPress, développée en JavaScript avec Node.js et React.

### Premières impressions 
React est un outil très efficace et facile à utiliser de mon expérience. Je l'ai déjà utilisé pour deux projets et j'ai été assez content des résultats que j'ai eut avec. J'ai apprécié son efficacité et maintenant que je maîtrise correctement cet outil, je n'aurais pas de difficulté à l'utiliser.

### Avantages
- Il est facile à à apprendre en raison de sa simplicité au niveau de la syntaxe. 
- Il a un haut niveau de flexibilité et réactivité. 
- Intégration pour mobile est très rapide grâce à react native
- Il est 100% Open Source, il a donc beaucoup de contributions et de mises à jour. 
- Il a également une réduction du nombre d'opérations sur le DOM (Document Model Object), ce qui optimise et accélère le processus des mises à jour. 
### Inconvénients
Les inconvénients pour react sont peu nombreux et ça fait parti d'un de ses grand atouts malgré que ses inconvénients peuvent être lourd. 
- Il y a très peu de documentation officielle, donc quand nous devrons faire des recherches nous devrons bien vérifier où s'appuient les dires et explications que l'on trouvent.
- React est dit unopinionated, ce qui signifie que nous aurons parfois trop de choix. 
- Il est long à maitriser, react nécessite une connaissance approfondie de la façon d'intégrer l'interface utilisateur dans le framework MVC.

### Les autres technologies
|  | **Différences** | **Avantages** | **Inconvénients** |
|--|--|--|--|
| **Angular** | - Créer par Google<br>- TypeScript<br>- Changements instantannées entre le modèle et la vue finale<br>- Pas facile à apprendre                                                      | - Grande communauté pour apprendre, réparer ses erreurs, ...<br>- Réduction de lignes de codes grâce aux fonctionnalités par défaut<br>- Les dépendances jouent un poids fort dans le framework | - Difficultés et besoin de beaucoup d'apprentissage pour les applications dynamiques            |
| **VueJs**   | - Framework le plus populaire de nos jours<br>- Application web et applications web progressives<br>- Moins populaires chez les grands développeurs (Silicon Valley)                | - Grande documentation complète<br>- Syntaxe simple<br>- Grande flexibilité<br>- TypeScript                                                                                                     | - Manque de stabilité dans les composants<br>- Barrière de langues avec les plugins(chinois)    |
| **JQuery**  | - Un des premiers framework pour le frontend<br>- Manipule l'interactivité du site, le css et la DOM<br>- Pas d'application dans le mobile (ça commence à venir avec JQery Mobile)  | - "Vieux" donc grande communauté et beaucoup de connaisseurs du framework<br>- DOM flexible<br>- Requêtes HTTP simplifiées<br>- Facilite le contenu dynamique                                   | - Capacité de travail relativement lente<br>- Les API du modèle objet de document sont obsolète |

Source : 
> https://github.com/nightcoding-ai/projet-dintegration/wiki/Technologies/

### Bootstrap

![Bootstrap logo](https://miro.medium.com/max/1168/1*3lqaDRoWPgXMYgRZddLOoQ.png)

### Utilisation

Bootstrap est un framework HTML, CSS et JavaScript qui a pour but de développer facilement des applications responsive. C'est un outil utile lorsque l'on souhaite arriver rapidement à un résultat convaincant pour des sites web.

Sa documentation est complète et très claire.

### Expérience
Cela fait déjà deux projets sur lesquels j'ai bossé avec cette technologie et j'en ai été très content lorsque je souhaitais réaliser des éléments du projet que l'on peut retrouver partout (exemple : formulaire, liste, connexion, affichage de produits, etc).

Source : 
> https://getbootstrap.com/docs/3.4/

## Backend

![logo Node](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Node.js_logo.svg/langfr-440px-Node.js_logo.svg.png)

### Node.js 

> Source : https://fr.wikipedia.org/wiki/Node.js

Node.js est une plateforme logicielle libre en JavaScript, orientée vers les applications réseau événementielles hautement concurrentes qui doivent pouvoir monter en charge.

Elle utilise la machine virtuelle V8, la librairie libuv pour sa boucle d'évènements, et implémente sous licence MIT les spécifications CommonJS.

Parmi les modules natifs de Node.js, on retrouve http qui permet le développement de serveur HTTP. Il est donc possible de se passer de serveurs web tels que Nginx ou Apache lors du déploiement de sites et d'applications web développés avec Node.js.

Concrètement, Node.js est un environnement bas niveau permettant l’exécution de JavaScript côté serveur.

Node.js est utilisé notamment comme plateforme de serveur Web, elle est utilisée par Groupon, Vivaldi, SAP, LinkedIn, Microsoft, Yahoo!, Walmart, Rakuten, Sage et PayPal.

### Expérience

J'ai déjà travaillé avec Node.js dans le cadre du cours d'intégration et j'avais déjà pu en comprendre une grande partie de son fonctionnement. Grâce à cette expérience préalable, il y a un gain de temps non-négligeable dans le fait de ne pas devoir apprendre cette technologie qui est conséquente.

### Avantages
Les avantages de Node.js sont nombreux et font un contre poids par rapports au désavantages qui ne sont pas tant des désavantages c'est grâce à ça que j'ai choisis Node.js. 

- La communauté Node.js semble très présente, ce qui implique que les informations seraient bien plus facile et rapide à trouver. C'est un des éléments principaux que je recherche en tant qu'étudiant, car la découverte et la manière d'apprentissage sont très importantes dans le développement.

- Node.js est également utilisé par un grand nombre de noms connus (tels que Netflix, Trello ou encore Paypal). Cela me semble donc plus intéressant de me familiariser avec ce dernier qu'avec d'autres application de back-end car à première vue, un back-end bien plus répandu sous-entend un gage de qualité, et ces grandes marques nous prouvent que de grands projets peuvent largement être basé sur un back-end Node.js.

- Node.js est également très stable dans le sens où les créateurs ne souhaitent pas faire de conséquentes mises à jour qui "casseraient" les codes déjà créé ou changeraient trop les habitudes des développeurs.

### Inconvénients

- Node.js est réputé assez difficile. En effet, la simplicité n'est pas le fort de ce back-end, et cela peut rapidement se faire ressentir si on ne s'informe pas profondément sur ce qu'on compte utiliser comme package.

- Il est assez difficile d'être rapide lorsqu'on code en Node.js. En effet, beaucoup de développeurs affirment trouver ce langage assez lent contrairement à d'autre langages pour avoir le même résultat, souvent comparé à PHP.

> Source : https://github.com/nightcoding-ai/projet-dintegration/wiki/Technologies

### Framework

![Logo Express](https://expressjs.com/images/express-facebook-share.png)
### Utilisation d'Express JS
> https://expressjs.com/
> https://github.com/nightcoding-ai/projet-dintegration/wiki/Technologies/

### Raisons de l'utilisation 

> Au niveau des application web : 
```
Express est une infrastructure d'applications Web Node.js minimaliste et flexible qui fournit 
un ensemble de fonctionnalités robuste pour les applications Web et mobiles.
```
> Au niveau des API
```
Grâce à une foule de méthodes utilitaires HTTP et de middleware mise à votre disposition, 
la création d'une API robuste est simple et rapide.
```
> Au niveau des performances

```
Express apporte une couche fine de fonctionnalités d'application Web fondamentales, 
sans masquer les fonctionnalités de Node.js que vous connaissez et appréciez.
```

Source : 
> https://github.com/nightcoding-ai/projet-dintegration/wiki/Technologies/

### ORM

![TypeORM logo](https://user-images.githubusercontent.com/3450879/82937367-050ae900-9fcb-11ea-9371-8cd0c4bf77a0.png)
> Source : https://typeorm.io/#/
> Source : https://www.prisma.io/dataguide/database-tools/top-nodejs-orms-query-builders-and-database-libraries#prisma

Un ORM (Object-Relational Mapping) est un programme qui se situe entre l'application et la base de données orientés objet et qui a pour but de traduire des demande des requêtes du frontend vers le backend.

TypeORM est devenu très populaire dès sa sortie en 2016. Sa documentation est très complète et la communauté est assez présente.