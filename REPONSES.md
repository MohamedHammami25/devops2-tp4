# TP4 — Réponses

**Nom Prénom :** Hammami Mohamed

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage-npm.sh`, indiquez-le ici : **[À COMPLÉTER : utilisé / non utilisé]**

## Partie 1 — Les dépôts npm

**Q1.** En une phrase chacun : à quoi servent `npm-proxy`, `npm-hosted` et `npm-group` ? Lequel des trois les clients (npm, le build Docker) connaissent-ils ?

- `npm-proxy` relaie npmjs.org et garde en cache les paquets téléchargés.
- `npm-hosted` stocke les paquets internes que nous publions.
- `npm-group` réunit les deux derrière une seule URL.

Pour télécharger, les clients ne connaissent que `npm-group`. Seule la publication vise directement `npm-hosted`.

**Q2.** Pourquoi l'ordre des membres de `npm-group` compte-t-il ? Que se passerait-il si un paquet `@devops2/cours-utils` était aussi publié sur npmjs.org ?

Quand plusieurs membres proposent la même version d'un paquet, c'est le premier de la liste qui la fournit. On place donc `npm-hosted` avant `npm-proxy`, pour que notre paquet interne soit prioritaire. Si le proxy passait en premier, le paquet public du même nom pourrait être installé à la place du nôtre (attaque par *dependency confusion*).

L'ordre ne suffit pas à lui seul : le group fusionne les listes de versions, donc une version publique absente de `npm-hosted` resterait visible. Il faut aussi réserver le scope `@devops2` sur npmjs.org ou le bloquer sur le proxy (règle de routage).

**Q3.** Pourquoi publier avec l'utilisateur `deployer` plutôt qu'avec `admin` ? Pourquoi active-t-on la lecture anonyme ?

C'est le principe du moindre privilège : `deployer` n'a que les droits nécessaires pour publier, donc la fuite de son jeton a un impact limité, contrairement à `admin` qui contrôle tout Nexus. La lecture anonyme permet aux développeurs et au build Docker de télécharger sans identifiants. L'écriture reste authentifiée.

## Partie 2 — Consommer via le group

**Q4.** Après le `npm ci`, que contient `npm-proxy` ? Pourquoi le `package-lock.json` n'a-t-il pas changé alors que les paquets viennent désormais de Nexus ?

`npm-proxy` contient en cache les paquets publics demandés par le front, dépendances transitives comprises (archives `.tgz` et métadonnées). `npm ci` installe exactement ce que décrit le lockfile et ne le réécrit jamais. Les URL `registry.npmjs.org` qu'il contient sont remplacées à la volée par le registre configuré, et les empreintes `integrity` restent valables car les archives sont identiques.

**Q5.** Demain, npmjs.org est indisponible. Que se passe-t-il au prochain `npm ci` du front ? Et pour un paquet que personne n'a encore téléchargé via votre Nexus ?

Le `npm ci` du front réussit, car Nexus sert les paquets depuis son cache. Un paquet jamais téléchargé via Nexus n'est pas dans le cache : Nexus ne peut pas aller le chercher et l'installation échoue.

**Q6.** Pourquoi `frontend/.npmrc` est-il commité ? Pourquoi le build Docker du front n'a-t-il besoin d'aucun secret ?

Il est commité pour que tout le monde (développeurs, build Docker, CI) utilise le même registre. Il ne contient que son URL, aucun secret. Le build Docker ne fait que lire des paquets, et la lecture anonyme est activée.

## Partie 3 — Publier un paquet interne

**Q7.** À quoi servent les champs `files` et `publishConfig` ? Que se passerait-il au `npm publish` sans `publishConfig` ?

`files` liste les fichiers inclus dans l'archive publiée, ici le dossier `dist` (`package.json` et le README sont toujours inclus). `publishConfig` fixe le registre de publication, ici `npm-hosted`. Sans lui, `npm publish` utiliserait le registre configuré par défaut : avec `npm-group`, la publication serait refusée ; sans configuration, il viserait npmjs.org, avec le risque de publier du code interne en public si l'on y est connecté.

**Q8.** Recopiez le message obtenu à la seconde publication de 0.1.0. Pourquoi Nexus refuse-t-il ? Quel problème cela évite-t-il pour ceux qui ont déjà installé 0.1.0 (pensez au lockfile) ?

```
[À COMPLÉTER : coller le message d'erreur du terminal]
```

La version 0.1.0 existe déjà et le dépôt interdit le redéploiement : une version publiée est immuable. Sinon, le contenu de 0.1.0 pourrait changer alors que les lockfiles gardent l'ancienne empreinte `integrity`. Les `npm ci` échoueraient (`EINTEGRITY`), et deux machines pourraient avoir un code différent sous le même numéro.

**Q9.** Pourquoi la version 0.2.0, et pas 0.1.1 ni 1.0.0 ?

En versionnage sémantique, on ajoute une fonctionnalité, ce qui dépasse la simple correction : 0.1.1 ne convient pas. 1.0.0 annoncerait une API stable, ce qui n'est pas encore le cas. On incrémente donc le numéro mineur : 0.2.0.

**Q10.** Quelles versions la plage `^0.2.0` accepte-t-elle ? Si vous publiez 0.2.1 puis 0.3.0, lesquelles le front prendra-t-il au prochain `npm install` ? Et au prochain `npm ci` ?

`^0.2.0` accepte les versions `>=0.2.0` et `<0.3.0`. La 0.3.0 est donc exclue.

- `npm install` (sans argument) : si le lockfile contient déjà 0.2.0, il la conserve. La 0.2.1 est prise avec `npm update`, ou si la dépendance doit être résolue à nouveau (sans lockfile, par exemple).
- `npm ci` : installe exactement la version du lockfile, donc 0.2.0 tant que celui-ci n'a pas été mis à jour.

**Q11.** Où se trouve `NPM_AUTH` et pourquoi n'apparaît-il jamais dans Git ? Que faut-il faire si un jeton a été commité par erreur ?

`NPM_AUTH` est défini dans le fichier `.env`, qui est ignoré par Git. Le `.npmrc` n'en contient que la référence `${NPM_AUTH}`, jamais la valeur. Si un jeton est commité, il faut le considérer comme compromis : le révoquer (ou changer le mot de passe) immédiatement, puis le retirer des fichiers et de l'historique. Le supprimer dans un nouveau commit ne suffit pas.

## Partie 4 — L'image Docker

**Q12.** Décomposez `localhost:8082/cours-frontend:1.0.0` (registre, dépôt, tag). Pourquoi pousse-t-on sur le port 8082 et tire-t-on sur le port 8083 ?

- Registre : `localhost:8082`
- Dépôt : `cours-frontend`
- Tag : `1.0.0`

Le port 8082 correspond au dépôt Docker *hosted*, qui accepte les push. Le port 8083 correspond au dépôt *group*, point d'entrée unique en lecture pour les images internes et celles du proxy.

**Q13.** Recopiez le digest obtenu au push et celui obtenu au pull. Sont-ils identiques ? Que garantit le digest que le tag ne garantit pas ?

- Digest au push : `[À COMPLÉTER : sha256:...]`
- Digest au pull : `[À COMPLÉTER : sha256:...]`
- Identiques : **[À COMPLÉTER : oui / non]** (ils doivent l'être pour la même image)

Le digest est l'empreinte du contenu : il désigne toujours exactement la même image. Un tag peut être déplacé vers une autre image.

**Q14.** Pourquoi ne publie-t-on jamais une image sous le seul tag `latest` pour la déployer ?

`latest` est un tag mobile qui n'indique aucune version. On ne sait pas ce qui est déployé, deux machines peuvent exécuter des images différentes et le retour à la version précédente devient difficile.

**Q15.** Pourquoi Docker accepte-t-il ici de parler à Nexus en HTTP ? Que faudrait-il pour un Nexus partagé par toute une équipe ?

Docker tolère par défaut le HTTP pour les registres en `localhost` (`127.0.0.0/8`). Pour un Nexus partagé, il faudrait du HTTPS avec un certificat reconnu par les postes, par exemple via un reverse proxy, plutôt que de déclarer un `insecure-registries` sur chaque machine.

## Partie 5 — Synthèse

**Q16.** « Build once, deploy many » : pour l'image du front, qu'est-ce qui est construit une seule fois, où est-ce stocké, et comment le `docker-compose.yml` le déploie-t-il ? Citez deux étapes de ce TP qu'un serveur d'intégration continue (séance 6) devrait automatiser.

L'image `cours-frontend:1.0.0` est construite une seule fois et stockée dans le dépôt Docker *hosted* de Nexus. Le `docker-compose.yml` la référence avec `image:` (via le port 8083) : le service `frontend` n'a pas de `build:`, il télécharge donc l'image et la lance sans la reconstruire, sur n'importe quel environnement.

Deux étapes à automatiser :

1. La publication du paquet `@devops2/cours-utils` dans `npm-hosted`.
2. La construction de l'image du front et son push dans Nexus.