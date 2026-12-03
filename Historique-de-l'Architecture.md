# Historique des architectures

Plus qu'une application de suivi de mon budget, ce projet est un bac à sable pour que j'expérimente : 
- les architectures (monolithe, µServices)
- les infrastrustructures (standalone, conteneur, cloud, serverless)
- les implémentations (Vaadin, React ; Spring, Spring Boot, Quarkus)
- les migrations techniques (upgrade de version, découpage modulaire)
- les migrations de données (changement de schéma, de modèle)

Les paragraphes ci dessous présentent (de bas en haut) toutes les évolutions de la solution depuis ses débuts en 2015

## v24+ : MicroServices Quarkus en serverless AWS, Front-end React 19

![Deploiement24](img/14_deploiementServerless-Ms17-React-Quarkus_OAuth2.png)

- la v24 est hébergée sur la solution full AWS (architecture identique à la v21).
   - le front-end **React 19.1.1** est stocké dans un bucket S3 et servi via CloudFront (et WAF)
   - les microservices en back-end sont hébergés sous forme de fonctions Lambda, exécutés sur **Quarkus 3.35.x** en mode natif (GraalVM Mandrel)
   - la base de données est sur Atlas (MongoDB)
   - l'authentification est déléguée à Google via OpenID Connect ; les tokens JWT sont validés (issuer, signature) à partir des [Google Certs](https://www.googleapis.com/oauth2/v1/certs)
   - côté IHM : migration vers React 19 (hooks, React.FC), **@mui/material 9.x**, **react-router-dom 7.9.1**, **react-oidc-context 3.3.0**
   - côté IHM : socle Vite + Vitest ; revue d'architecture React (plan 006, lot 1) : dossier `hooks/` (`useAuthTokenSync`, `useBudgetContext`, `useFetch`), `AuthTokenSync` à la racine, `callAndNotify`, mode debug `VITE_CONFIG_DEBUG`, code splitting des routes (`React.lazy`/`Suspense`), `React.memo`/`useCallback` sur les listes, `BudgetPageShell`, `AnalyseTooltip` générique.
   - côté back-end : hotfix sécurité JWT et bascule vers l'extension **`quarkus-oidc`** (plan serverless 004, phase 0, ADR-005) : les `id_token` Google sont validés (signature, issuer, audience, expiration, `email` vérifié) par l'extension, qui gère la rotation des clés JWKS ; la validation maison, le cache et la collection Mongo des clés JWKS ne servent plus à l'authentification. Backend en **Quarkus 3.40.1.1**.
   - impact IHM : le back-end renvoie désormais **401** (au lieu de 403) pour un jeton absent, invalide ou expiré, y compris sur les endpoints `@PermitAll` autres que `/_info` (ex. catégories) si un jeton invalide est envoyé (`/_info` fait exception, voir ci-dessous). L'IHM doit déconnecter l'utilisateur sur 401 comme sur 403. Limite connue : JWKS Google injoignable côté back-end → 500 (pas de déconnexion IHM)
   - côté IHM : revue d'architecture React (plan 006, lot 2) : `useFetch` adopté par 7 composants (variantes Promise `fetch*` des services + `callWithNotify`), contexte budget scindé en `BudgetSelectionContext` / `CurrentBudgetContext` (hooks `useBudgetSelection`, `useCurrentBudget`, agrégat `useBudgetContext`), composant `OperationRecurrenteDetailDateFin` mutualisé dans `operations/shared/`, correctif d'un `TypeError` sur l'infobulle des soldes. Reste : co-location des Props, décision sur TanStack Query (ADR 002, en attente)
   - côté IHM : revue d'architecture React (plan 006, lot 3) : correctif d'une régression du lot 1 (plus de re-rendu au clic sur un champ d'opération) ; `OperationDetailPage` découpée (429 → 106 lignes) avec le hook `useOperationEditForm`, des sous-composants `OperationDetail*` et des fonctions pures ; **état d'édition immuable** (le brouillon devient l'opération courante uniquement au succès de la sauvegarde) ; plusieurs défauts de saisie corrigés (montant « abc » refusé, date du jour en création, libellé numérique) ; 837 tests.
   - côté IHM : revue d'architecture React (plan 006, lot 4a, sécurité) : l'évaluation `new Function` du calcul de montant est remplacée par un parseur arithmétique à descente récursive (`Utils/Equation.utils.ts`, sans `eval`), avec garde-fous (100 caractères, 10 niveaux d'imbrication, division par zéro refusée) ; 951 tests.
   - côté IHM : revue d'architecture React (plan 006, lot 4b, T16) : les ~35 interfaces de props de `Components.props.ts` sont co-localisées (dans le composant consommateur, ou dans un `*.props.ts` voisin quand partagées dans une feature) ; aucun changement de comportement, 951 tests.
   - côté IHM : revue d'architecture React (plan 006, lot 5, finitions) : le hook `useOperationEditForm` quitte `hooks/` pour le dossier de la page `detail/` (plus de dépendance `hooks/` → `Components/`) ; le champ date d'opération est contrôlé (la date du jour s'affiche en création + « Valider l'opération ») ; les paramètres d'URL des appels HTTP sont encodés (`encodeURIComponent`) ; audit des URL / `href` / `window.open` réalisé (aucun sink à risque, points mineurs documentés dans `docs/ARCHITECTURE.md`) ; `Components.props.ts` supprimé ; 981 tests.
   - côté IHM : revue d'architecture React (plan 006, lot 6) : hook `useBudgetPageData` qui mutualise les données des pages Budget / Recurrents (et corrige un bug latent de réinjection d'un budget périmé) ; consommateurs du contexte migrés vers `useCurrentBudget()` / `useBudgetSelection()` (3 restent sur l'agrégat car ils lisent les deux moitiés) ; `getLabelISOFromDate` en composantes locales (une date API ne s'affiche plus la veille en France) ; spinner du filtre de période masqué sans compte ; icône de banque assainie (`getBanqueIconSrc`) ; ~150 tests ajoutés (1121 tests, couverture 97,7 %).
   - impact IHM du back-end (plan serverless 004, phase 1, fiabilité MongoDB) : le contrat d'API (chemins, DTO) ne change pas, mais des codes HTTP et comportements évoluent. **Toute erreur MongoDB renvoie désormais 503** (au lieu de 500, ou de 404 pour une lecture de budget). Un **budget absent reste 404**. Une donnée corrompue renvoie **500**. Virement interne : **406** vers un compte clos, **400** vers le compte source lui-même ou sans état, **404** vers un compte destination inconnu. Dernier accès d'un utilisateur inconnu : **404**. **F3** : le budget d'un compte **inactif** pour un mois sans budget renvoie **200** avec le **dernier budget antérieur** (`actif=false`) : l'IHM doit utiliser le mois et l'identifiant **du budget reçu**, pas ceux de l'URL. Un compte actif neuf reçoit un budget vierge, et un compte sans budget depuis plus de 24 mois reprend le solde de son dernier budget. L'adaptation de l'IHM (messages d'erreur, affichage du mois réellement servi) est portée par le **plan IHM 011**, **en cours** (Gate #1 GO) ; elle se coordonne avec le plan 010 (401) car les deux touchent `ClientHTTP.service.ts`.
   - impact IHM du back-end (plan serverless 005, ADR-008) : **`/_info` est public** sur les 4 services (`/comptes/v2/_info`, `/budgets/v2/_info`, `/parametres/v2/_info`, `/utilisateurs/v2/_info`) et répond **200 quel que soit le jeton** (absent, invalide, expiré, `Bearer null`, valide ignoré). Plus de 401 sur `/_info` : **la page Infos ne déconnecte plus l'utilisateur**. Plan IHM 010 : seules les **catégories** (GET `@PermitAll` de `parametrages`) gardent un 401 avec un jeton invalide. Implémenté par un tenant OIDC `info-public` désactivé et un `InfoPublicTenantResolver` ; les endpoints protégés sont inchangés.
   - côté IHM : **session et erreurs HTTP** (plan IHM 010, ADR-008) : erreur typée `HttpError` (statut, corps, cause) sur toute réponse non-2xx ; un 401 ou un 403 avec un jeton encore courant déclenche une **déconnexion unique** (`removeUser`, redirection, toast « Session expirée, reconnectez-vous » au retour) ; messages techniques centralisés (503, 500, réseau) dans `notifierErreur`, surchargeables par appel ; plus d'en-tête `Authorization` sans jeton ; `MainPage` attend l'authentification avant ses appels (cas du F5).
   - côté back-end : observabilité, modernisation et intégrité des écritures (plan serverless 004, phases 3 et 4, ADR-010 et ADR-011) : **OpenTelemetry est retiré**, les logs CloudWatch sont la source unique d'observabilité (pas de Micrometer ni de X-Ray) ; les logs sont corrélés entre les Lambdas par un identifiant `awsTraceId` extrait de l'en-tête `X-Amzn-Trace-Id` de l'API Gateway et propagé par `operations` vers `comptes` et `parametrages` ; le code d'authentification JWT maison et le rafraîchissement des clés JWKS sont supprimés (seul `quarkus-oidc` valide les jetons) ; les ports de la couche métier n'ont plus aucune dépendance à Panache ni à BSON (verrouillé par un test d'architecture par module) ; les écritures de budgets sont protégées par un **verrou optimiste** (champ `version`, jamais exposé par l'API) avec la migration MongoDB V003. Backend en **Quarkus 4.0.1** et Java 25.
   - impact IHM du back-end (plan serverless 004, phases 3 et 4) : le contrat d'API (chemins, DTO) ne change pas, mais deux comportements évoluent. **Modification concurrente d'un budget** : après 2 relances côté serveur, le back-end renvoie **409** avec le message « Modification concurrente : le budget a été modifié par une autre requête. Veuillez réessayer. » (distinct du 409 d'un virement dont l'identifiant d'opération existe déjà) ; la traçabilité de ce cas dans le plan IHM 011 reste à reporter. **Google (OIDC) injoignable ou lent** : le back-end renvoie désormais **503** (et non plus 500) avec un corps en **`text/plain`** (« Service d'authentification momentanément indisponible »), à ne pas interpréter comme du JSON ; un jeton forgé, expiré ou non signé reste en **401**. La limite « JWKS Google injoignable → 500 » indiquée plus haut est donc levée.
   - côté back-end : alignement de la documentation sur le code (plan serverless 004, phase 5) : `docs/ARCHITECTURE.md`, `README.md` et le wiki backend sont corrigés d'après les sources, sans modification de code ni de contrat d'API : verbes et chemins HTTP réels (`POST` pour la modification d'une opération et de l'état d'un budget, `GET /budgets/v2/soldes?idCompte&mois&annee`, `GET` et `DELETE /budgets/v2/{idBudget}`, `/budgets/v2/admin/compte/{idCompte}/operations/libelles/override`, `/_info` des 4 services), structure des dossiers, variables d'environnement du template SAM, versions de la pile et pipelines CI (profil `ci-sans-mongo`, 8 classes de tests Mongo exclues). Les phases 3, 4 et 5 closent le plan 004 côté documentation ; une tâche de tests (T4.6) reste en cours.
   - côté IHM : **message dédié au 503 d'authentification** (plan IHM 013, tâche C1, branche `fix/ihm-013-message-503-auth`) : un 503 dont le corps `text/plain` vaut exactement (après `trim`) « Service d'authentification momentanément indisponible » (cas Google OIDC injoignable côté back-end, plan serverless 008) affiche ce message dédié (`isAuthentificationIndisponible` dans `HttpError.ts`, `MESSAGE_AUTHENTIFICATION_INDISPONIBLE` dans `CallAndNotify.service.ts`) au lieu du message technique générique, sans déconnexion ni relance automatique. Les 401/403 (déconnexion) et 409 restent inchangés ; le message 503 du virement intercompte (`messagesParStatut`) reste prioritaire.

## v21 : MicroServices Quarkus en serverless AWS, Front-end React 18

![Deploiement21](img/14_deploiementServerless-Ms17-React-Quarkus_OAuth2.png)

- la v21 est hébergée sur une solution full AWS.
   - le front-end React 18.3 est stocké dans un bucket S3, et servit à l'utilisateur via CloudFront (et WAF)
   - les microservices en back-end sont hébergées sous forme de fonctions Lambda, exécutés sur Quarkus 3.11.3
   - la base de données est sur Atlas
   - les tokens JWT échangés entre le front-end et le back-end sont validés (issuer, google app content) et la siganture est également validée à partir de [Google Certs](https://www.googleapis.com/oauth2/v1/certs)

## v19 : MicroServices Quarkus en serverless AWS, Front-end React 18

![Deploiement19](img/13_deploiementServerless-Ms17-React-Quarkus_OAuth2.png)

- la v19 est hébergée sur une solution full AWS.
   - le front-end est stocké dans un bucket S3, et servit à l'utilisateur via CloudFront (et WAF)
   - les microservices en back-end sont hébergées sous forme de fonctions Lambda
   - la base de données est toujours sur Atlas

## v18 : MicroServices Quarkus, Front-end React 18 et Authentification OAuth2

![Deploiement18](img/12_deploiementMs17-React-Quarkus_OAuth2.png)

- La v18 voit la migration du Back-end vers Quarkus, et une migration Java 17
- Le Front-end passe en React 18
- L'authentification est déléguée à Google via le protocole OpenID Connect (OAuth2)

## v17 : MicroServices Java 11, Front en React et Authentification OAuth2 

![Deploiement17](img/11_deploiementMs11-React-ELK_OAuth2.png)

- La v17 voit la migration du Front-end vers React 17
- La partie Back-end a suivi les versions des frameworks, notamment vers Spring Boot 2.4
- La partie ELK est supprimée pour simplifier l'architecture, `docker-compose logs` est suffisant pour suivre l'activité de l'application

## v12 : MicroServices Java 11 et Authentification OAuth2 

![Deploiement12](img/10_deploiementMs11-ELK_OAuth2.png)

- La v12 voit la migration vers Vaadin 12, qui profite de l'intégration avec Spring Boot.
- L'authentification est déléguée à GitHub via le protocole OpenID Connect (OAuth2)
- Le modèle de données en MongoDB a été repensé et les documents sont définis en fonction des besoins
- Le déploiement Kubernetes n'est pas nécessaire. Retour à un déploiement `docker-compose`

## v11.2 : MicroServices Java 11 et Stack ELK en local avec Kubernetes

![Deploiement11.2](img/09_deploiementK8S-Ms-ELK.png)

- La v11.2 utilise l'orchestrateur Kubernetes pour faire le déploiement et le suivi du cycle de vie des composants

## v11.1 : MicroServices Java 11 et Stack ELK en local avec docker-compose 

![Deploiement11.1](img/08_deploiementMs11-ELK.png)

- La v11.1 ajoute la Stack ELK dans l'architecture pour avoir des tableaux de bord de suivi des API (nombres d'appels, codes retours, actions métier réalisées)
- La facturation sur MassiveGrid étant élevée par l'usage des nombreux conteneurs, le déploiement (re)devient local et est défini par docker-compose 

## v11.0 : MicroServices Java 11 sur MassiveGrid

![Deploiement11](img/07_deploiementMicroservices11MassiveGrid.png)

- La v11.0 voit les composants migrer sur Java 11. L'architecture logique et logicielle est identique, et les composants sont déployés sur des conteneurs Tomcat 9.0.30 et Tomcat Embeded 9 sur OpenJDK 11.

## v8.0 : MicroServices sur MassiveGrid

![Deploiement8](img/06_deploiementMicroservicesMassiveGrid.png)

- A partir de la v8.0, le back-end est découpé en 4 micro-services, chacun responsable d'une partie des données. Leur socle technique est migré vers Spring Boot 2.

## v7.3 : Architecture SOA sur la plateforme MassiveGrid & Atlas

![Deploiement7.3](img/05_deploiementMassiveGridAtlas.png)

- A partir de la v7.3, les données de l'application sont hébergées sur la plateforme SaaS MongoDB/Atlas. (MLab étant racheté par MongoDB) 
- L'architecture est inchangée.

## v7.2 : Architecture SOA sur la plateforme MassiveGrid & MLab

![DeploiementMassiveGrid](img/04_deploiementMassiveGrid.png)

- A partir de la v7.2, l'application est hébergée sur la plateforme MassiveGrid. (La durée de vie des comptes Openshift n'étant plus que de 60j) 

## v7.0 - v7.1 : Architecture SOA sur OpenShift v3

![Deploiement2Parts](img/03_deploiement2Phases.png)

- La v7 initie la migration vers une architecture micro services, en découpant le Front Vaadin du Back en Java, avec des API RESTful en interface. Les deux conteneurs sont hébergés sur la plateforme OpenShift v3

## v3 à v6 : Architecture monolithique sur le cloud OpenShift v2

![Monolith](img/02_deploiementMonolith.png)

- A partir de la v3, l'application est ensuite hébergée sur la plateforme OpenShift v2. La base de données est toujours sur MLab.

- La v4 migre vers la version 7.5 du framework Vaadin

- La v5 concerne la modification de l'algorithme de chiffrement des données dans la base de données.

- La v5.2 migre l'application vers la plateforme OpenShift v3. L'architecture est très similaire au schéma ci dessus, si ce n'est que le socle est orchestré par K8S

- La v6 migre vers la version 8 du framework Vaadin

## v1 à v2 : Architecture monolithique en Local

![Local](img/01_deploiementLocal.png)

- Jusqu'à la v2, l'application est monolithique dans des conteneurs docker sur une VM locale. La base de données MongoDB est d'abord hébergée dans un conteneur docker puis sur une DBaaS MLab.com
