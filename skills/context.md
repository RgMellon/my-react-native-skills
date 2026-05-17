# Context API - Compartilhamento de Estado

## Estrutura de Pastas

Contexts globais ficam em `@app/context/`, contexts locais ficam dentro da feature:

```
src/app/context/
├── AuthContext/
│   ├── index.ts          # createContext + interface
│   ├── AuthProvider.tsx   # Provider com lógica
│   └── useAuth.ts        # Hook de consumo
└── HomeContext/
    ├── index.ts
    ├── HomeProvider.tsx
    └── useHome.ts

src/ui/screens/OnBoarding/context/
├── index.ts
├── OnBoardProvider.tsx
└── useOnboard.ts
```

## Padrão de Criação

### 1. Definição do Context (`index.ts`)

```typescript
import { createContext } from 'react';

interface IExampleContext {
    value: string;
    action: () => void;
}

export const ExampleContext = createContext({} as IExampleContext);
```

### 2. Provider (`ExampleProvider.tsx`)

```typescript
import { useCallback, useState } from 'react';
import { ExampleContext } from '.';

export function ExampleProvider({ children }: { children: React.ReactNode }) {
    const [value, setValue] = useState('');

    const action = useCallback(() => {
        // lógica
    }, []);

    return (
        <ExampleContext.Provider value={{ value, action }}>
            {children}
        </ExampleContext.Provider>
    );
}
```

### 3. Hook de consumo (`useExample.ts`)

```typescript
import { use } from 'react';
import { ExampleContext } from '.';

export function useExample() {
    return use(ExampleContext);
}
```

> **Nota:** O projeto usa `use()` do React 19 ao invés de `useContext()`.

## Tipos de Context

### Context Global (AuthContext)

- Fica em `@app/context/`
- Envolve toda a aplicação
- Gerencia estado que afeta múltiplas telas (autenticação, usuário)
- Provider fica no topo da árvore de componentes

### Context de Tela (HomeContext)

- Fica em `@app/context/` mas é usado localmente
- Provider é montado dentro da tela que precisa compartilhar dados com filhos
- Recebe valores via props e repassa via context

```typescript
// Provider que recebe props e distribui via context
interface IHomeProviderProps extends IHomeContextValue {
    children: React.ReactNode;
}

export function HomeProvider({ children, ...ctxValue }: IHomeProviderProps) {
    return (
        <HomeContext.Provider value={ctxValue}>{children}</HomeContext.Provider>
    );
}

// Uso na tela - Provider como wrapper de componentes filhos
<HomeProvider meals={meals} date={selectedDate} nextDay={handleNextDay} prevDay={handlePrevDay}>
    <FlatList ListHeaderComponent={() => <Header />} ... />
</HomeProvider>
```

### Context de Feature (OnboardContext)

- Fica dentro da pasta da feature (`src/ui/screens/OnBoarding/context/`)
- Escopo limitado ao fluxo específico
- Gerencia estado local da feature (steps, navegação interna)

## Consumo nos Componentes

```typescript
import { useAuth } from '@app/context/AuthContext/useAuth';
import { useHome } from '@app/context/HomeContext/useHome';
import { useOnboard } from '../context/useOnboard';

// Dentro do componente
const { signedIn, account, signOut } = useAuth();
const { meals, date, nextDay, prevDay } = useHome();
const { currentStepIndex, nextStep, prevStep } = useOnboard();
```

## Convenções

- Interface do context: `I[Name]Context` ou `[Name]ContextValue`
- Provider: `[Name]Provider`
- Hook: `use[Name]`
- Use `use()` (React 19) ao invés de `useContext()`
- Context global → `@app/context/[Name]Context/`
- Context de feature → dentro da pasta da feature
- Provider que só repassa props → desestruture `{ children, ...ctxValue }`
- Provider com lógica → use `useCallback` e `useState` internamente
- Não retorne `null` do Provider a menos que haja loading crítico (como auth)
