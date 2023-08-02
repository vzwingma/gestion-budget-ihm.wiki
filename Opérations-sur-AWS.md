Cette page décrit les différentes étapes et configuration pour le déploiement du front-end sur AWS S3

# Déploiement avec SAM

## Pipeline GitHub Actions

Le déploiement du front-end est réalisé directement dans [GitHub Actions](https://github.com/vzwingma/gestion-budget-ihm/actions) du projet

La description des étapes est décrite dans le fichier [Build on Master](https://github.com/vzwingma/gestion-budget-ihm/blob/master/.github/workflows/build-on-master.yml) pour les versions Snapshot et dans le fichier [build on Tag](https://github.com/vzwingma/gestion-budget-ihm/blob/master/.github/workflows/build-on-tags.yml) pour les versions Release

Ces pipelines sont représentées dans la figure suivante : 

![image](https://github.com/vzwingma/gestion-budget-ihm/assets/10505762/1b43bde3-209a-407c-ba98-1686d7dc1a8d)

- Build : construit le package React de l'IHM et y injecte les [variables d'environnement](external-ressources/conf/.env.production)
- Deploy : déploie le package sur un bucket S3
- Lint : valide la syntaxe de tous les fichiers
- Sonar : réalise l'analyse SONAR


## Configurations

Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/secrets/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| AWS_ACCESS_KEY_ID | L'identifiant de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| AWS_SECRET_ACCESS_KEY | La clé de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| OIDC_CLIENT_ID | Le clientID vers l'authentification OAuth2 de Google (défini dans [IAM](https://console.cloud.google.com/apis/credentials/oauthclient/550431928138-edestj28rk5a0emk546p7ii28dl5boc5.apps.googleusercontent.com?hl=fr&project=budget-quarkus) ) |
| OIDC_CLIENT_SECRET |  Le secret vers l'authentification OAuth2 de Google (défini dans [IAM][(https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home](https://console.cloud.google.com/apis/credentials/oauthclient/550431928138-edestj28rk5a0emk546p7ii28dl5boc5.apps.googleusercontent.com?hl=fr&project=budget-quarkus)) ) |
| SONAR_TOKEN | Token vers [SonarCloud](https://sonarcloud.io/project/overview?id=vzwingma_gestion-budget-ihm) |
| API_GW_API_KEY | L'ApiKey pour les appels vers l'AWS API Gateway en frontal des lambdas des backends |

Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/variables/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| APP_CONFIG_URL_BACKENDS | URL vers l'API Gateway pour les flux vers les µServices |

_Remarque_ : pour que la transformation SED fonctionne correctement, la `APP_CONFIG_URL_BACKENDS` doit être structurée de la façon suivante : `https:\/\/<id api gateway>\.execute-api\.eu-west-3\.amazonaws\.com\/Prod`
