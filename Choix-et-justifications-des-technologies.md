# Choix et justifications des technologies

## Frontend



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

## ORM

> Source : https://typeorm.io/#/
> Source : https://www.prisma.io/dataguide/database-tools/top-nodejs-orms-query-builders-and-database-libraries#prisma

Un ORM (Object-Relational Mapping) est un programme qui se situe entre l'application et la base de données orientés objet et qui a pour but de traduire des demande des requêtes du frontend vers le backend.