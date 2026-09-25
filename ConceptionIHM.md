# Architecture React

# Diagramme global

![Diagramme global](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-ihm/schemas/diagram-ihm.png)

## Stack technique

| Catégorie | Technologie |
|---|---|
| Framework | React 19.1.1 (TypeScript strict) |
| UI | `@mui/material` 9.x + `@mui/icons-material` 9.x |
| Routing | `react-router-dom` 7.9.1 – `HashRouter` |
| Authentification | `react-oidc-context` 3.3.0 – Google OpenID Connect |
| Graphiques | `recharts` 3.2.1 (`TreeMap`, `AreaChart`) |
| Notifications | `react-toastify` 11.0.5 |
| UUID | `uuid` 14.0.0 |
| Build | Create React App (`react-scripts`) + Webpack (prod) |
| Tests | Jest + React Testing Library |
| Qualité | ESLint, SonarCloud |

## Structure de `src/`

```
src/main/
├── Components/          # Composants React TSX, organisés par domaine métier
│   ├── analyses/        # Pages et sous-composants de l'analyse budgétaire
│   ├── budgets/         # Page budget, opérations courantes et récurrentes
│   │   └── operations/
│   │       ├── courantes/detail/   # CRUD d'une opération (actions/, subcomponents/)
│   │       └── recurrentes/
│   ├── mainpages/       # Layout principal + barre latérale de navigation
│   ├── menuTopBar/      # Barre de navigation supérieure et profil utilisateur
│   └── shared/          # Composants réutilisables transverses
├── Models/              # Classes TypeScript de données + Context React
│   ├── budgets/         # BudgetMensuel, LigneOperation, CompteBancaire, etc.
│   ├── analyses/        # Modèles de filtres et de périodes d'analyse
│   ├── contextProvider/ # BudgetContextProvider.tsx – état global de l'application
│   └── profiles/        # ProfileUser
├── Services/
│   ├── ClientHTTP.service.ts   # Client fetch avec injection X-Api-Key + Bearer JWT
│   └── Auth.service.ts         # Gestion du token OAuth stocké en session
└── Utils/
    ├── AppTechEnums.constants.ts    # API_GW_ENUM (clé API Gateway), URLs des µServices
    ├── AppBusinessEnums.constants.ts # Enums métier : types, statuts, périodicités
    ├── Date.utils.ts
    └── OperationData.utils.ts
```

## Conventions des composants

- Tous les composants sont des **fonctions** typées `React.FC<Props>`.
- Les interfaces de props sont centralisées dans `Components.props.ts`.
- Chaque page décompose son UI en sous-composants : les actions dans `actions/`, les sous-vues dans `subcomponents/`.
- L'état global (compte sélectionné, budget courant, opération en cours, catégories) vit dans `BudgetContextProvider` consommé via `useContext(BudgetContext)`.
- Les appels backend passent **tous** par `ClientHTTP.service.ts`. Les URL utilisent `{{}}` comme marqueur de substitution positionnelle pour les paramètres de chemin.
- Les variables d'environnement sont préfixées `REACT_APP_*` et lues à la compilation via `process.env.*`.

## Flux d'authentification

```
Utilisateur → React App → react-oidc-context → Google OAuth2
                                ↓
                         id_token (JWT)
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

