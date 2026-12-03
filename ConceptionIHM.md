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
│   │       ├── courantes/detail/   # CRUD d'une opération : OperationDetailPage (orchestration), OperationDetailPage.controller.ts (fonctions pures), actions/, subcomponents/ (dont OperationDetail{Header,CategoriesSection,MensualiteSection,EtatSection,ActionsSection})
│   │       ├── recurrentes/
│   │       └── shared/  # OperationRecurrenteDetailDateFin : composant partagé courantes / récurrentes
│   │   └── shared/      # BudgetPageShell (squelette commun des pages Budget / Recurrents) + useBudgetPageData (hook des données communes)
│   ├── mainpages/       # Layout principal + barre latérale de navigation
│   ├── menuTopBar/      # Barre de navigation supérieure et profil utilisateur
│   └── shared/          # Composants réutilisables transverses (dont AuthTokenSync, monté à la racine)
├── hooks/               # Hooks custom : useAuthTokenSync, useBudgetContext (+ useBudgetSelection, useCurrentBudget), useFetch
├── Models/              # Classes TypeScript de données + Context React
│   ├── budgets/         # BudgetMensuel, LigneOperation, CompteBancaire, etc.
│   ├── analyses/        # Modèles de filtres et de périodes d'analyse
│   ├── contextProvider/ # BudgetContextProvider.tsx – état global (contexte scindé : sélection / budget courant)
│   └── profiles/        # ProfileUser
├── Services/
│   ├── ClientHTTP.service.ts   # Client fetch avec injection X-Api-Key + Bearer JWT
│   ├── Auth.service.ts         # Gestion du token OAuth stocké en session
│   └── CallAndNotify.service.ts # callWithNotify (lectures, pour useFetch) / callAndNotify (actions) : log d'erreur + toast centralisés
└── Utils/
    ├── AppTechEnums.constants.ts    # API_GW_ENUM (clé API Gateway), URLs des µServices
    ├── AppBusinessEnums.constants.ts # Enums métier : types, statuts, périodicités
    ├── Debug.utils.ts          # debug() : logs actifs si VITE_CONFIG_DEBUG est défini
    ├── Date.utils.ts           # getLabelISOFromDate : yyyy-mm-dd en composantes locales
    ├── Banque.utils.ts         # getBanqueIconSrc : icône de banque assainie (nom de fichier sûr, sinon /img/icon.webp)
    └── OperationData.utils.ts
```

## Conventions des composants

- Tous les composants sont des **fonctions** typées `React.FC<Props>`.
- Les interfaces de props sont définies à côté du composant (`*.component.tsx`), ou dans un fichier `*.props.ts` voisin quand elles sont partagées au sein d'une feature (l'ancien fichier centralisé `Components.props.ts` a été supprimé).
- Chaque page décompose son UI en sous-composants : les actions dans `actions/`, les sous-vues dans `subcomponents/`.
- L'état global vit dans `BudgetContextProvider`, **scindé en deux contextes** pour limiter les re-renders : `BudgetSelectionContext` (comptes, compte et date sélectionnés, catégories), lu via `useBudgetSelection()`, et `CurrentBudgetContext` (budget et opération courants), lu via `useCurrentBudget()`. `useBudgetContext()` reste l'agrégat des deux (à réserver aux composants qui lisent les deux moitiés : seuls `OperationDetailLibelle`, `OperationDetailCategoriesSection` et `OperationRecurrenteDetailPage` y restent). Hooks définis dans `hooks/useBudgetContext.ts`, ré-exportés par `BudgetContextProvider`.
- Les hooks custom vivent dans `src/main/hooks/`. `useFetch(fetcher, deps)` retourne `{ data, loading, error, refetch }` et ignore les réponses périmées ; il est **adopté** par `Budget`, `Recurrents`, `AnalysesFiltrePeriode`, `Infos`, `MainPage`, `ProfileInfos` et `CompteItem`.
- Les appels backend passent **tous** par `ClientHTTP.service.ts` (erreurs relancées avec `cause`). Les URL utilisent `{{}}` comme marqueur de substitution positionnelle pour les paramètres de chemin ; chaque paramètre est encodé (`encodeURIComponent`) avant substitution. Dans les `*.extservices.ts`, les lectures sont exposées en variantes Promise `fetch*` (`fetchComptes`, `fetchBudget`, `fetchCategories`, …) enveloppées par `callWithNotify` (log + toast + relance de l'erreur) et consommées par `useFetch` ; les actions et sauvegardes utilisent `callAndNotify` (callback). Un 503 d'authentification (corps `text/plain` « Service d'authentification momentanément indisponible ») affiche un message dédié, sans déconnexion ni relance (détail dans `docs/ARCHITECTURE.md` du dépôt IHM).
- Les variables d'environnement sont préfixées `VITE_*` et lues via `import.meta.env.*`. `VITE_CONFIG_DEBUG` (si renseigné) active les logs `debug()` ; pas de `console.log` direct (`no-console`).
- Performance : routes `MainPage` et `Infos` chargées en code splitting (`React.lazy` + `Suspense` dans `Main.tsx`) ; `React.memo` sur les items de liste (`OperationItem`, `OperationRecurrenteItem`, `CompteItem`) avec handlers stabilisés par `useCallback`.
- **Pages budget** : `BudgetPage` et `RecurrentsPage` sont des wrappers fins autour du hook `useBudgetPageData` (`Components/budgets/shared/`), qui porte le fetch du budget, le reset du contexte au changement de compte ou de date, l'injection du budget chargé (une seule fois par budget reçu), le regroupement des opérations et les droits utilisateur. Chaque wrapper garde son groupe d'actions.
- **Icône de banque** : la valeur `itemIcon` renvoyée par l'API passe par `getBanqueIconSrc` (nom de fichier `[\w.-]+` sans `..`, sinon `/img/icon.webp`) avant d'être utilisée dans `<img src>`.
- Les tooltips recharts des analyses partagent le composant générique `AnalyseTooltip`.
- **État d'édition immuable** : on ne mute jamais un state React ni l'opération du contexte (`currentOperation`) ; on copie (`{ ...x }`, `cloneOperation`). Le hook `useOperationEditForm` (dans `Components/budgets/operations/courantes/detail/`, à côté de la page) porte l'état de la page `OperationDetailPage` (`editForm`, `editOperation`, `errors`, `resetKey`) ; la logique de modification est dans des fonctions pures de `OperationDetailPage.controller.ts`.

## Flux d'édition d'une opération

```
Saisie → handleClick / fonctions pures (fillOperationField, applyX…)
       → editOperation (brouillon copié, currentOperation inchangée)
       → validate (sur le brouillon)
       → saveOperation(updated, budget, wrapper)
            ├─ succès : onOperationChange → onOperationCommit → le brouillon devient currentOperation
            └─ échec  : ni commit ni changement d'écran
```

En création, `handleDateOperationFromAction(date, etat)` transmet la date du jour ; `resetKey` remet le montant à zéro entre deux créations. Un montant non numérique (« abc ») ou ambigu (« 2 3 ») est refusé (« Le champ Montant est incorrect »). Le calcul du montant (formule `+ - * / ( )`, décimaux `.` ou `,`) est évalué par `evaluateEquation` (`Utils/Equation.utils.ts`), un parseur arithmétique à descente récursive sans `eval` ni `new Function` ; garde-fous : 100 caractères max, imbrication de 10 niveaux max, division par zéro refusée. `%` et `**` ne sont pas acceptés.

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

