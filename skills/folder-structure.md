# Estrutura de Pastas - Arquitetura Modular React Native

## Visão Geral

O projeto segue uma separação clara entre **lógica de aplicação** (`app/`) e **interface visual** (`ui/`), usando path aliases `@app/*` e `@ui/*`.

```
src/
├── app/          # Lógica, regras de negócio, infraestrutura
├── ui/           # Tudo que é visual (telas, componentes, estilos)
├── App.tsx       # Entry point - providers globais
└── index.d.ts    # Tipagens globais
```

## Camada `app/` — Lógica e Infraestrutura

Tudo que **não é visual** fica aqui. Serviços, hooks de dados, tipos, navegação, contextos globais.

```
src/app/
├── config/         # Variáveis de ambiente e configurações
│   └── env.ts
├── context/        # Contexts globais e de tela (ver rules/context.md)
│   ├── AuthContext/
│   └── HomeContext/
├── hooks/          # Hooks organizados por responsabilidade
│   ├── app/        # Hooks utilitários da aplicação (useRender, useDebounce)
│   ├── mutations/  # Hooks de mutação (useCreateMeal, useUpdateGoal)
│   └── query/      # Hooks de consulta (useMeals, useAccount)
├── libs/           # Configuração de libs externas (QueryClient, AuthManager)
├── mocks/          # Dados mockados para desenvolvimento
├── navigation/     # Stacks de navegação (React Navigation)
│   ├── index.tsx       # Export principal
│   ├── RootStack.tsx   # Stack raiz (decide auth vs app)
│   ├── AuthStack.tsx   # Telas de autenticação
│   ├── AppStack.tsx    # Telas autenticadas
│   └── OnboardStack.tsx
├── schemas/        # Schemas de validação (Zod)
├── services/       # Camada de comunicação com API
│   ├── Service.ts      # Classe base (axios instance)
│   ├── AuthService.ts
│   ├── MealService.ts
│   └── ...
├── types/          # Interfaces e tipos do domínio
│   ├── Meal.ts
│   ├── Goal.ts
│   └── ...
└── utils/          # Funções utilitárias puras
    └── formatters/
```

### Onde cada coisa se encaixa em `app/`

| Pasta | O que vai aqui | Exemplo |
|-------|---------------|---------|
| `config/` | Env vars, constantes de config | `env.ts` com URLs de API |
| `context/` | Contexts globais (auth, tema) e de tela | `AuthContext`, `HomeContext` |
| `hooks/app/` | Hooks utilitários sem relação com API | `useRender`, `useDebounce` |
| `hooks/mutations/` | Hooks que **alteram** dados (POST/PUT/DELETE) | `useCreateMeal` |
| `hooks/query/` | Hooks que **buscam** dados (GET) | `useMeals`, `useAccount` |
| `libs/` | Setup de libs externas | `QueryClient.ts`, `AuthManagerToken.ts` |
| `mocks/` | Dados fake para dev/testes | `meals.ts` |
| `navigation/` | Definição de rotas e stacks | `AppStack.tsx` |
| `schemas/` | Validação com Zod | `goalSchema.ts` |
| `services/` | Classes de serviço (chamadas HTTP) | `MealService.ts` |
| `types/` | Tipos/interfaces do domínio | `Meal.ts`, `Goal.ts` |
| `utils/` | Funções puras reutilizáveis | `formatSecondsToTime.ts` |

## Camada `ui/` — Interface Visual

Tudo que o **usuário vê** fica aqui. Componentes, telas, estilos, assets.

```
src/ui/
├── assets/         # Imagens, ícones, fontes locais
├── components/     # Componentes reutilizáveis globais
│   ├── Button/
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── Input/
│   ├── Skeleton/
│   ├── EmptyState/
│   └── AppText.tsx     # Componente simples pode ser arquivo único
├── screens/        # Telas da aplicação
│   ├── Home/
│   │   ├── components/     # Componentes exclusivos da tela
│   │   │   ├── Header/
│   │   │   ├── CurrentGoal/
│   │   │   └── SwitchDate/
│   │   ├── index.tsx           # Componente da tela (View)
│   │   ├── styles.ts           # Estilos da tela
│   │   └── useHomeController.ts # Lógica da tela (Controller)
│   └── OnBoarding/
│       ├── components/     # Componentes do fluxo
│       ├── context/        # Context local da feature
│       ├── steps/          # Sub-telas/etapas do fluxo
│       ├── index.tsx
│       └── schema.ts       # Schema local da feature
└── styles/         # Sistema de design
    ├── theme/          # Cores, fontes, tamanhos
    │   └── index.ts
    └── utils/          # Helpers de estilo
```

### Onde cada coisa se encaixa em `ui/`

| Pasta | O que vai aqui | Exemplo |
|-------|---------------|---------|
| `assets/` | Arquivos estáticos (imagens, svgs) | `greetings-bg/` |
| `components/` | Componentes reutilizáveis em múltiplas telas | `Button`, `Input`, `Skeleton` |
| `screens/[Tela]/` | Tela completa com view + controller | `Home/index.tsx` |
| `screens/[Tela]/components/` | Componentes exclusivos daquela tela | `Home/components/Header/` |
| `screens/[Tela]/context/` | Context local de uma feature | `OnBoarding/context/` |
| `styles/theme/` | Tokens de design (cores, fontes, sizes) | `theme/index.ts` |
| `styles/utils/` | Funções auxiliares de estilo | Helpers de spacing, etc. |

## Padrões de Organização

### Componente com pasta
Quando tem estilo separado ou mais de um arquivo:
```
ComponentName/
├── index.tsx    # Componente
└── styles.ts    # StyleSheet.create()
```

### Tela com Controller
Separa lógica (hooks, estado) da view:
```
ScreenName/
├── index.tsx               # View (JSX puro, recebe dados do controller)
├── styles.ts               # Estilos
└── useScreenController.ts  # Lógica (hooks, handlers, estado)
```

### Tela com sub-componentes
Quando a tela tem componentes exclusivos:
```
ScreenName/
├── components/
│   ├── Header/
│   └── ListItem/
├── index.tsx
├── styles.ts
└── useScreenController.ts
```

### Feature complexa (multi-step, fluxo)
Quando a feature tem contexto próprio, steps, schema local:
```
FeatureName/
├── components/     # Componentes do fluxo
├── context/        # Context local (seguir rules/context.md)
├── steps/          # Sub-telas ou etapas
├── index.tsx       # Entry point da feature
├── schema.ts       # Validação local
└── step.ts         # Definição dos steps
```

## Path Aliases

```json
// tsconfig.json
{
    "paths": {
        "@ui/*": ["./src/ui/*"],
        "@app/*": ["./src/app/*"]
    }
}
```

### Uso nos imports:
```typescript
// Lógica/infra
import { useAuth } from '@app/context/AuthContext/useAuth';
import { useMeals } from '@app/hooks/query/useMeals';
import { MealService } from '@app/services/MealService';
import { theme } from '@ui/styles/theme';

// Visual
import { Button } from '@ui/components/Button';
import { Header } from './components/Header'; // relativo para componentes locais
```

## Regras de Decisão

| Pergunta | Resposta |
|----------|----------|
| É visual (JSX, estilo)? | → `ui/` |
| É lógica, tipo, serviço? | → `app/` |
| Componente usado em 2+ telas? | → `ui/components/` |
| Componente usado só em 1 tela? | → `ui/screens/[Tela]/components/` |
| Hook que busca dados da API? | → `app/hooks/query/` |
| Hook que altera dados na API? | → `app/hooks/mutations/` |
| Hook utilitário sem API? | → `app/hooks/app/` |
| Context global (auth, tema)? | → `app/context/` |
| Context de uma feature? | → dentro da pasta da feature |
| Schema de validação global? | → `app/schemas/` |
| Schema local de uma feature? | → dentro da pasta da feature |
| Tipo/interface do domínio? | → `app/types/` |
| Configuração de lib externa? | → `app/libs/` |
