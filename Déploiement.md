# Déploiement Github
Via une crontab des github actions le scrap est lancer périodiquement tous les jours à 9H06 ( fuseau horaire inconnu ).
Le résultat est enregistrer dans des artefacts, qui sont utilisés pour générer une page via les githubs actions aussi.

 - Configuration : `.github/daily-scrap.yml`
 - Résultat : [Github Page](https://strategfirst.github.io/BingWall/)


# Déploiement Local
Pour déployer chez vous la solution assurez-vous d'avoir les dépendances suivantes :
| Dépendances    | version |
|----------------|---------|
| docker         | ^20.10  |
| docker-compose | ^1.29   |

Une fois le projet télécharger, adaptez le `docker-compose.yml` à vos besoin local, notamment au niveau du port d'exposition du site web.
Vous pouvez lancer le projet :
```bash
IDU=$(id -u) IDG=$(id -g) docker-compose up -d
```