# Tutoriel de démarrage Git

## Mise en place

### Clé SSH

En premier lieu il faut relier le compte GitHub avec son ordinateur pour éviter les soucis d'authentification. Pour cela il faut générer une clé SSH sur son ordinateur, et l'enregistrer dans son compte GitHub (`Settings > SSH and GPG keys > New SSH Key`). 
Pour générer une clé SSH, GitHub propose un guide [ici](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).


### Récupération du dépôt

Il faut cloner le dépôt distant du projet sur votre ordinateur : 

1. Ouvrir un terminal et se rendre dans le dossier voulu
2. Executer `git clone git@github.com:dataforgoodfr/offseason_missiontransition_simulateur.git`
3. Executer `git remote add origin git@github.com:dataforgoodfr/offseason_missiontransition_simulateur.git`

C'est bon ! Vous avez une version local du dépôt, et cette version est reliée au dépôt distant.

## Utilisation

Git est un logiciel de gestion de version, lorsque vous effectuerez des modifications sur les fichiers du dépôt, il faudra les intégrer dans le logiciel (1), les déclarer avec un message (2), et les pousser (3) sur le dépôt distant pour qu'elles apparaissent dans GitHub.

### Branches

Le projet est composé d'une branche principale (appelée `main`, ou `master`), et de branches secondaires. Les branches secondaires ressemblent toutes à `main`, modulo quelques modifications. Chaque nouvelle branche représente une novuvelle fonctionnalité, et une fois qu'elle a été validée, elle doit être fusionnée avec la branche principale, puis supprimée.

Pour éviter de casser les branche principale, les modifications doivent toujours être faites sur une branche secondaire dans un premier temps. Pour cela, il faut en créer une : 

* Executer `git checkout -b <nom de branche>`

Par exemple `git checkout -b sirene` va créer une nouvelle branche appelée `sirene`

Une fois la commande exécutée, la branche est crée et Git vous place automatiquement dessus en local.

### Add/Commit

Vous pouvez alors faire toutes les modifications que vous souhaitez dans les fichiers du projets.

Une fois faîtes, il faut les ajouter, et les déclarer.

* `git status` vous permet de comparer l'état actuel de vos fichiers avec le dernier état de la branche connu par Git, autrement dit cette commande vous montrera tous les fichiers que vous avez modifiés depuis votre dernière déclaration.

Pour chaque fichier que vous voulez mettre à jour dans Git, faîtes : 

`git add <nom du fichier>`

Ceci correspond à l'étape "d'intégration des modifications" (1).

Ensuite, toutes ces modifications sont rassemblées au sein d'une déclaration (2) appelée "commit". Pour cela, faire : 

`git commit -m "<message>"`

Un commit s'accompagne toujours d'un message succinct pour expliquer la raison du commit.

Une fois le commit fait, il faut pousser la branche sur le dépôt distant : 

`git push origin <nom de la branche>`

**Attention**, ne jamais faire `git push origin main`, puisque cela correspondrait directement à une fusion avec la branche principale. Il faut d'abord pousser sur une branche secondaire, puis après validation la branche sera directement fusionnée dans GitHub.

### Pull Request

Une fois une nouvelle branche poussée sur le dépôt distant, il est possible de faire une demande de fusion (merge) avec la branche principale, ceci s'appelle un "pull request". C'est sur cette page GitHub qu'on discutera des détails techniques de la branche et qu'on la validera avant la fusionner.

Il est possible de faire un pull request directement dans GitHub, une fois que la branche a été poussée (un bandeau apparaît alors en haut de la page GitHub).


### Récupération des modifications

Si des modifications ont eu lieu sur d'autres machines, et ont été poussées sur le dépôt distant, il faut que vous les récupéreriez sur votre dépôt local, et ce n'est pas automatique. Pour se faire, il faut se placer sur la branche concernée : 

1. Si elle existe déjà dans le dépôt local :
`git checkout <nom de la branche>`
(cette fois il n'y a pas de `-b`, car on ne crée pas de branche, on se contente d'aller dans une autre branche existante)

2. Si elle n'existe pas encore dans le dépôt local :
`git checkout -b <nom de la branche>`

Puis il faut la "pull" depuis le dépôt distant : 

`git pull origin <nom de la branche>`