Cette page décrit les différentes étapes et configuration pour le déploiement du front-end sur AWS S3

# Déploiement avec SAM

## Pipeline GitHub Actions

Le déploiement du front-end est réalisé directement dans [GitHub Actions](https://github.com/vzwingma/gestion-budget-ihm/actions) du projet

La description des étapes est décrite dans le fichier [Build on Master](https://github.com/vzwingma/gestion-budget-ihm/blob/master/.github/workflows/build-on-master.yml) pour les versions Snapshot et dans le fichier [build on Tag](https://github.com/vzwingma/gestion-budget-ihm/blob/master/.github/workflows/build-on-tags.yml) pour les versions Release

Ces pipelines sont représentées dans la figure suivante : 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/0983c43b-d25e-4a32-a669-0875d7728ee9)

- Build Communs : construit le package Java commun à tous les microservices, et prépare les [fichiers de configuration SAM](https://github.com/vzwingma/gestion-budget-serverless/tree/master/communs/src/aws-deploy)
- Build µS : construit les packages Quarkus natifs de chacun des microservices et les packages sous forme de fonction Lambda
- Deploy Lambda Functions : exécute le déployement sur AWS via SAM


## Configurations

Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/secrets/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| AWS_ACCESS_KEY_ID | L'identifiant de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| AWS_SECRET_ACCESS_KEY | La clé de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| DATABASE_NAME | Nom de la base de données |
| DATABASE_URL | URL de la base de données |

_Remarque_ : pour que la transformation SED fonctionne correctement, la variable `DATABASE_URL` doit être structurée de la façon suivante : `mongodb\+srv:\/\/<login>:<mot_de_passe>@<url_du_cluster_atlas>.mongodb.net\/?retryWrites=true\&w=majority`


Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/variables/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| APP_CONFIG_URL_IHM | URL(s) de la partie IHM pour la configuration CORS |
| APP_CONFIG_URL_BACKENDS | URL vers l'API Gateway pour les flux inter-µServices |

_Remarque_ : pour que la transformation SED fonctionne correctement, les variables `APP_CONFIG_URL_IHM` et `APP_CONFIG_URL_BACKENDS` doivent être structurées de la façon suivante : `http:\/\/localhost:3000,http:\/\/localhost:4011,,http:\/\/<nom_du_bucket_S3>\.s3-website\.eu-west-3\.amazonaws.com`
