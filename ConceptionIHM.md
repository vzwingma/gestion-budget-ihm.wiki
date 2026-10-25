# Diagramme global

![Diagramme global](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-ihm/schemas/diagram-ihm.png)

## Stack technique

| Catégorie | Technologie |
|---|---|
| Framework | React 19.3.1 (TypeScript strict) |
| UI | `@mui/material` 9.x + `@mui/icons-material` 9.x |
| Routing | `react-router-dom` 7.9.1 – `HashRouter` |
| Authentification | `react-oidc-context` 3.3.0 – Google OpenID Connect |
| Graphiques | `recharts` 3.2.1 (`TreeMap`, `AreaChart`) |
| Notifications | `react-toastify` 11.0.5 |
| UUID | `uuid` 14.0.0 |
| Build | Vite 8.1.4 (esbuild en dev, Rollup en prod) + `@vitejs/plugin-react` 6.0.3 |
| Tests | Vitest ^5.0.0 + React Testing Library (`@testing-library/react` ^16.3.0) |
| Qualité | ESLint (règle `no-console`), SonarCloud |

## Structure de `src/`

```
src/main/
├── Components/          # Composants React TSX, organisés par domaine métier
│   ├── analyses/        # Pages et sous-composants de l'analyse budgétaire
│   ├── budgets/         # Page budget, opérations courantes et récurrentes
│   │   └── operations/
│   │       ├── courantes/detail/   # CRUD d'une opération (actions/, subcomponents/)
│   │       └── recurrentes/
│   │   └── shared/      # BudgetPageShell : squelette commun des pages Budget / Recurrents
│   ├── mainpages/       # Layout principal + barre latérale de navigation
│   ├── menuTopBar/      # Barre de navigation supérieure et profil utilisateur
│   └── shared/          # Composants réutilisables transverses (dont AuthTokenSync, monté à la racine)
├── hooks/               # Hooks custom : useAuthTokenSync, useBudgetContext, useFetch
├── Models/              # Classes TypeScript de données + Context React
│   ├── budgets/         # BudgetMensuel, LigneOperation, CompteBancaire, etc.
│   ├── analyses/        # Modèles de filtres et de périodes d'analyse
│   ├── contextProvider/ # BudgetContextProvider.tsx – état global de l'application
│   └── profiles/        # ProfileUser
├── Services/
│   ├── ClientHTTP.service.ts   # Client fetch avec injection X-Api-Key + Bearer JWT
│   ├── Auth.service.ts         # Gestion du token OAuth stocké en session
│   └── CallAndNotify.service.ts # callAndNotify : then/catch + log d'erreur + toast centralisés
└── Utils/
    ├── AppTechEnums.constants.ts    # API_GW_ENUM (clé API Gateway), URLs des µServices
    ├── AppBusinessEnums.constants.ts # Enums métier : types, statuts, périodicités
    ├── Debug.utils.ts          # debug() : logs actifs si VITE_CONFIG_DEBUG est défini
    ├── Date.utils.ts
    └── OperationData.utils.ts
```

## Conventions des composants

- Tous les composants sont des **fonctions** typées `React.FC<Props>`.
- Les interfaces de props sont centralisées dans `Components.props.ts`.
- Chaque page décompose son UI en sous-composants : les actions dans `actions/`, les sous-vues dans `subcomponents/`.
- L'état global (compte sélectionné, budget courant, opération en cours, catégories) vit dans `BudgetContextProvider`, consommé via le hook `useBudgetContext` (`hooks/`, ré-exporté par `BudgetContextProvider`).
- Les hooks custom vivent dans `src/main/hooks/`. `useFetch(fetcher, deps)` retourne `{ data, loading, error, refetch }` : T11 du plan 005 = infra livrée, adoption par les 7 composants restante.
- Les appels backend passent **tous** par `ClientHTTP.service.ts` (erreurs relancées avec `cause`). Les URL utilisent `{{}}` comme marqueur de substitution positionnelle pour les paramètres de chemin. Les `*.extservices.ts` utilisent `callAndNotify`.
- Les variables d'environnement sont préfixées `VITE_*` et lues via `import.meta.env.*`. `VITE_CONFIG_DEBUG` (si renseigné) active les logs `debug()` ; pas de `console.log` direct (`no-console`).
- Performance : routes `MainPage` et `Infos` chargées en code splitting (`React.lazy` + `Suspense` dans `Main.tsx`) ; `React.memo` sur les items de liste (`OperationItem`, `OperationRecurrenteItem`, `CompteItem`) avec handlers stabilisés par `useCallback`.
- Les tooltips recharts des analyses partagent le composant générique `AnalyseTooltip`.

## Flux d'authentification

```
Utilisateur → React App → react-oidc-context → Google OAuth2
                                ↓
                         id_token (JWT)
                                ↓
              AuthTokenSync (racine, hook useAuthTokenSync)
              recopie le token via Auth.service.ts
                                ↓
                    ClientHTTP.service.ts
                    Authorization: Bearer <id_token>
                    X-Api-Key: <API_GW_KEY>
                                ↓
                    AWS API Gateway → Lambda µService
```

# Diagrammes C4

> Sources PlantUML : schemas/*.puml ; rendus PNG régénérés via scripts/generate-c4-png.ps1.

## C1 - Contexte

![Diagramme C1](schemas/C1/C1.png)

## C2 - Conteneurs "Application Budgets"

![Diagramme C2](schemas/C2/C2_budget.png)

## C3 - Composant "IHM"

![Diagramme C3](schemas/C3_ihm/C3_ihm.png)

