# React Query - Padrões de Uso

## Configuração

### QueryClient (`app/libs/QueryClient.ts`)

Instância global com configurações padrão:

```typescript
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
    defaultOptions: {
        queries: {
            retry: false,
        },
        mutations: {
            retry: false,
        },
    },
});
```

### Provider (`App.tsx`)

O `QueryClientProvider` envolve toda a aplicação no entry point:

```typescript
import { queryClient } from '@app/libs/QueryClient';
import { QueryClientProvider } from '@tanstack/react-query';

<QueryClientProvider client={queryClient}>
    {children}
</QueryClientProvider>
```

## Organização de Pastas

```
src/app/
├── hooks/
│   ├── query/          # Hooks de leitura (GET)
│   │   ├── useMeals.ts
│   │   ├── useAccount.ts
│   │   └── useMealDetail.ts
│   └── mutations/      # Hooks de escrita (POST/PUT/DELETE)
│       ├── useCreateMeal.ts
│       └── useUpdateGoal.ts
├── services/           # Camada HTTP (chamada real à API)
│   ├── Service.ts
│   ├── MealService.ts
│   └── AccountService.ts
└── libs/
    └── QueryClient.ts  # Instância do QueryClient
```

**Regra:** Hooks de query e mutation **nunca** fazem chamadas HTTP diretamente ao axios. Eles sempre delegam para a camada `services/`.

## Hooks de Query (`app/hooks/query/`)

Hooks que **buscam** dados. Usam `useQuery` do TanStack.

### Padrão base

```typescript
import { SomeService } from '@app/services/SomeService';
import { useQuery } from '@tanstack/react-query';

export function useSomething(param: string) {
    const { data, isLoading, isFetching, refetch } = useQuery({
        queryKey: ['something', param],
        queryFn: () => SomeService.getSomething(param),
        staleTime: Infinity,
    });

    return {
        something: data,
        isLoading,
        isFetching,
        refetch,
    };
}
```

### Convenções de Query

- `queryKey`: array descritivo — primeiro item é o recurso, demais são parâmetros
- `staleTime: Infinity`: padrão do projeto, dados não ficam stale automaticamente
- `placeholderData: (prevData) => prevData`: mantém dados anteriores enquanto refetch acontece (evita flash de loading)
- `enabled`: controla quando a query deve executar (ex: `enabled: !!mealId`)
- `refetchInterval`: polling condicional baseado no estado dos dados

### Exemplo com polling condicional

```typescript
export function useMeal(mealId?: string) {
    const { data: meal, isFetching } = useQuery({
        queryKey: ['meal', mealId],
        staleTime: Infinity,
        enabled: !!mealId,
        queryFn: async () => {
            if (!mealId) return;
            const { meal } = await MealService.getMealById(mealId);
            return meal;
        },
        refetchInterval: (query) => {
            const status = query.state.data?.status;
            if (status && processingStatuses.includes(status)) {
                return 3_000; // Poll a cada 3s enquanto processa
            }
            return false;
        },
    });

    return { meal, isLoading: isFetching };
}
```

### Exemplo com parâmetro opcional

```typescript
interface IUseAccountParams {
    enabled?: boolean;
}

export function useAccount(params?: IUseAccountParams) {
    const { data, refetch, isError } = useQuery({
        enabled: params?.enabled ?? true,
        queryKey: ['account'],
        queryFn: () => AccountService.me(),
        staleTime: Infinity,
    });

    return {
        account: data,
        refetchAccount: refetch,
        isError,
    };
}
```

## Hooks de Mutation (`app/hooks/mutations/`)

Hooks que **alteram** dados. Usam `useMutation` do TanStack.

### Padrão base

```typescript
import { SomeService } from '@app/services/SomeService';
import { useMutation } from '@tanstack/react-query';

export function useCreateSomething() {
    const { mutateAsync, isPending, data } = useMutation({
        mutationFn: (payload: SomePayload) => SomeService.create(payload),
    });

    return {
        createSomething: mutateAsync,
        isLoading: isPending,
        createdData: data,
    };
}
```

### Convenções de Mutation

- Sempre retorna `mutateAsync` (não `mutate`) — permite `await` no componente
- Renomeia `isPending` para `isLoading` no retorno (consistência)
- Usa `onSuccess` para invalidar queries relacionadas

### Exemplo com invalidação de cache

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { GoalService } from '@app/services/GoalService';

export function useUpdateGoal() {
    const queryClient = useQueryClient();

    const { mutateAsync, isPending } = useMutation({
        mutationFn: (payload: GoalService.UpdateGoalPayload) =>
            GoalService.updateGoal(payload),
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: ['account'] });
        },
    });

    return {
        updateGoal: mutateAsync,
        isLoading: isPending,
    };
}
```

## Camada de Services (`app/services/`)

Os services são classes estáticas que herdam de `Service` (classe base com axios instance).

```typescript
import { Service } from './Service';

export class ExampleService extends Service {
    static async getItems(): Promise<ExampleService.ItemsResponse> {
        const { data } = await this.client.get<ExampleService.ItemsResponse>('/items');
        return data;
    }

    static async createItem(payload: ExampleService.CreatePayload): Promise<ExampleService.CreateResponse> {
        const { data } = await this.client.post('/items', payload);
        return data;
    }
}

export namespace ExampleService {
    export type ItemsResponse = { items: Item[] };
    export type CreatePayload = { name: string };
    export type CreateResponse = { id: string };
}
```

### Convenções de Service

- Classes estáticas que estendem `Service`
- Tipagem de request/response via `namespace` com mesmo nome da classe
- Transformações de dados (ex: `new Date(data.createdAt)`) ficam no service
- Nunca expõe detalhes do axios para fora (retorna dados limpos)

## Fluxo Completo

```
Componente → useHook (query/mutation) → Service → API
                ↕
          QueryClient (cache)
```

1. **Componente** chama o hook (`useMeals`, `useCreateMeal`)
2. **Hook** usa `useQuery`/`useMutation` com `queryFn`/`mutationFn` que delega ao Service
3. **Service** faz a chamada HTTP real e retorna dados tipados
4. **QueryClient** gerencia cache, refetch, invalidação

## Regras de Decisão

| Situação | Onde colocar |
|----------|-------------|
| Buscar dados (GET) | `app/hooks/query/use[Resource].ts` |
| Alterar dados (POST/PUT/DELETE) | `app/hooks/mutations/use[Action][Resource].ts` |
| Chamada HTTP real | `app/services/[Resource]Service.ts` |
| Tipos de request/response | `namespace` dentro do Service |
| Config do QueryClient | `app/libs/QueryClient.ts` |

## Nomenclatura

| Tipo | Padrão | Exemplo |
|------|--------|---------|
| Hook de query | `use[Resource]` | `useMeals`, `useAccount` |
| Hook de mutation | `use[Action][Resource]` | `useCreateMeal`, `useUpdateGoal` |
| Query key | `['resource', ...params]` | `['meals', '2024-01-01']` |
| Service | `[Resource]Service` | `MealService`, `GoalService` |
| Retorno de query | `{ resource, isLoading, refetch }` | `{ meals, initialLoading, refetch }` |
| Retorno de mutation | `{ action, isLoading }` | `{ createMeal, isLoading }` |
