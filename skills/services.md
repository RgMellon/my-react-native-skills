# Services - Camada de Comunicação com API (Axios)

## Visão Geral

A camada de services é responsável por **toda comunicação HTTP** com a API. Nenhum outro lugar do código faz chamadas diretas ao axios — hooks de query/mutation sempre delegam para um Service.

```
Componente → Hook (query/mutation) → Service → API
```

## Estrutura de Pastas

```
src/app/
├── config/
│   └── env.ts              # Variáveis de ambiente validadas com Zod
├── services/
│   ├── Service.ts          # Classe base abstrata (axios instance + helpers)
│   ├── AuthService.ts      # Autenticação (sign-in, sign-up, refresh)
│   ├── AccountService.ts   # Dados do usuário
│   ├── MealService.ts      # CRUD de refeições
│   └── GoalService.ts      # Metas nutricionais
└── libs/
    └── QueryClient.ts      # Instância do React Query
```

## Configuração de Ambiente (`config/env.ts`)

Variáveis de ambiente validadas com Zod para garantir que a aplicação não inicie sem configuração correta:

```typescript
import Constants from 'expo-constants';
import z from 'zod';

const schema = z.object({
    EXPO_PUBLIC_API_URL: z.string(),
});

const parsedEnv = schema.parse({
    EXPO_PUBLIC_API_URL: Constants.expoConfig?.extra?.EXPO_PUBLIC_API_URL,
});

export const env = {
    api: {
        url: parsedEnv.EXPO_PUBLIC_API_URL,
    },
};
```

## Classe Base (`Service.ts`)

Classe abstrata que todas as services estendem. Contém:
- Instância compartilhada do axios com `baseURL`
- Gerenciamento de token (set/remove)
- Interceptor de refresh token automático
- Helper para upload via presigned POST (S3)

```typescript
import { env } from '@app/config/env';
import axios, { isAxiosError } from 'axios';

export abstract class Service {
    protected static client = axios.create({
        baseURL: env.api.url,
    });

    private static refreshTokenInterceptorId: undefined | number = undefined;

    // Define o token de autenticação no header padrão
    static setToken(token: string) {
        this.client.defaults.headers.common['Authorization'] = `Bearer ${token}`;
    }

    // Remove o token (logout)
    static removeAccessToken() {
        this.client.defaults.headers.common['Authorization'] = undefined;
    }

    // Remove o interceptor de refresh (cleanup)
    static removeRefreshTokenHandler() {
        if (this.refreshTokenInterceptorId !== undefined) {
            this.client.interceptors.request.eject(this.refreshTokenInterceptorId);
            this.refreshTokenInterceptorId = undefined;
        }
    }

    // Interceptor que tenta refresh automático em 401
    static addRefreshTokenInterceptor(refreshHandler: () => Promise<void>) {
        this.removeRefreshTokenHandler();

        this.refreshTokenInterceptorId = this.client.interceptors.response.use(
            (response) => response,
            async (error) => {
                if (
                    !isAxiosError(error) ||
                    error.response?.status !== 401 ||
                    !error.config ||
                    error.config.url === '/auth/refresh-token' // evita loop infinito
                ) {
                    return Promise.reject(error);
                }

                await refreshHandler();

                // Retry da request original com novo token
                return this.client(error.config);
            },
        );
    }

    // Upload para S3 via presigned POST (assinatura em base64)
    static async uploadPresignedPOST({ uploadSignature, file }: Service.UploadPresignedPOSTParams) {
        const decodedSignature = base64.decode(uploadSignature);
        const { url, fields } = JSON.parse(decodedSignature) as Service.DecodedUploadSignature;

        const form = new FormData();
        for (const [key, value] of Object.entries(fields)) {
            form.append(key, value);
        }
        form.append('file', file as any);

        await axios.post(url, form, {
            headers: { 'Content-Type': 'multipart/form-data' },
        });
    }
}

export namespace Service {
    export type UploadPresignedPOSTParams = {
        uploadSignature: string;
        file: { name: string; type: string; uri: string };
    };

    export type DecodedUploadSignature = {
        url: string;
        fields: Record<string, string>;
    };
}
```

### Pontos-chave da classe base

| Conceito | Detalhe |
|----------|---------|
| `protected static client` | Instância única do axios compartilhada por herança |
| `abstract class` | Não pode ser instanciada diretamente |
| Métodos estáticos | Todos os métodos são `static` — não há `new Service()` |
| Interceptor de refresh | Captura 401, executa refresh, e faz retry automático da request |
| Guard no interceptor | Ignora 401 da própria rota de refresh para evitar loop |
| Upload presigned | Helper reutilizável para upload direto ao S3 |

## Padrão de Service Específico

Cada recurso da API tem sua própria classe que estende `Service`:

```typescript
import { Service } from './Service';

export class ExampleService extends Service {
    // GET simples
    static async getItems(): Promise<ExampleService.ItemsResponse> {
        const { data } = await this.client.get<ExampleService.ItemsResponse>('/items');
        return data;
    }

    // GET com query params
    static async getItemsByDate(date: string): Promise<ExampleService.ItemsResponse> {
        const { data } = await this.client.get<ExampleService.ItemsResponse>('/items', {
            params: { day: date },
        });
        return data;
    }

    // GET com path param
    static async getItemById(id: string): Promise<ExampleService.ItemResponse> {
        const { data } = await this.client.get<ExampleService.ItemResponse>(`/items/${id}`);
        return data;
    }

    // POST
    static async createItem(payload: ExampleService.CreatePayload): Promise<ExampleService.CreateResponse> {
        const { data } = await this.client.post('/items', payload);
        return data;
    }

    // PUT
    static async updateItem(data: ExampleService.UpdatePayload): Promise<void> {
        await this.client.put('/items', data);
    }
}

// Tipagem de payloads e responses no namespace
export namespace ExampleService {
    export type ItemsResponse = { items: Item[] };
    export type ItemResponse = { item: Item };
    export type CreatePayload = { name: string };
    export type CreateResponse = { id: string };
    export type UpdatePayload = { id: string; name: string };
}
```

## Transformação de Dados no Service

O service é o lugar correto para transformar dados da API antes de entregar ao app (ex: strings de data → objetos `Date`):

```typescript
static async me(): Promise<AccountService.MeResponse> {
    const { data } = await this.client.get<AccountService.MeResponse>('/me');

    return {
        ...data,
        profile: {
            ...data.profile,
            birthDate: new Date(data.profile.birthDate), // transforma string → Date
        },
    };
}
```

```typescript
static async getMealByDate(date: string): Promise<MealService.MealResponse> {
    const { data } = await this.client.get<MealService.MealResponse>('/meals', {
        params: { day: date },
    });

    return {
        meals: data.meals.map((meal) => ({
            ...meal,
            createdAt: new Date(meal.createdAt), // transforma cada item
        })),
    };
}
```

## Operações Compostas (POST + Upload)

Quando uma operação envolve múltiplos passos (ex: criar registro + upload de arquivo):

```typescript
static async createMeal(payload: MealService.CreateMealPayload): Promise<MealService.CreateMealResponse> {
    // 1. Cria o registro e recebe a assinatura de upload
    const { data } = await this.client.post('/meals', payload);

    // 2. Faz upload direto ao S3 usando o helper da classe base
    await this.uploadPresignedPOST({
        uploadSignature: data.uploadSignature,
        file: {
            type: payload.file.type,
            uri: payload.file.uri,
            name: payload.file.name,
        },
    });

    return { mealId: data.mealId };
}
```

## Tipagem com Namespace

Cada service usa um `namespace` com o mesmo nome da classe para agrupar tipos de request/response:

```typescript
export class GoalService extends Service {
    static async updateGoal(data: GoalService.UpdateGoalPayload): Promise<void> {
        await this.client.put('/goal', data);
    }
}

export namespace GoalService {
    export type UpdateGoalPayload = {
        calories: number;
        proteins: number;
        carbohydrates: number;
        fat: number;
    };
}
```

### Por que namespace?

- Coloca tipos junto do service que os usa (colocation)
- Evita poluir `@app/types/` com tipos de request/response HTTP
- Permite usar `GoalService.UpdateGoalPayload` — fica claro de onde vem
- Tipos de domínio (ex: `Meal`, `Goal`) continuam em `@app/types/`

## Gerenciamento de Autenticação

### Fluxo de token

```
Login → Service.setToken(accessToken)
       → Service.addRefreshTokenInterceptor(refreshFn)

Request 401 → Interceptor captura
            → Executa refreshHandler (busca novo token)
            → refreshHandler chama Service.setToken(novoToken)
            → Retry automático da request original

Logout → Service.removeAccessToken()
       → Service.removeRefreshTokenHandler()
```

### Service de Auth

```typescript
export class AuthService extends Service {
    static async signIn(payload: AuthService.SignInPayload): Promise<AuthService.SignInResponse> {
        const { data } = await this.client.post<AuthService.SignInResponse>('/auth/sign-in', payload);
        return data;
    }

    static async signUp(payload: AuthService.SignUpPayload): Promise<AuthService.SignUpResponse> {
        const { data } = await this.client.post<AuthService.SignUpResponse>('/auth/sign-up', payload);
        return data;
    }

    static async refreshToken(payload: AuthService.RefreshTokenPayload): Promise<AuthService.RefreshTokenResponse> {
        const { data } = await this.client.post<AuthService.RefreshTokenResponse>('/auth/refresh-token', payload);
        return data;
    }
}
```

## Convenções

| Regra | Detalhe |
|-------|---------|
| Herança | Toda service estende `Service` (classe base) |
| Métodos estáticos | Nunca instancia — usa `ExampleService.method()` |
| Tipagem genérica no get/post | `this.client.get<TipoResponse>(url)` |
| Retorno limpo | Sempre retorna `data` (nunca o AxiosResponse inteiro) |
| Transformação de dados | Feita dentro do service (ex: `new Date()`) |
| Namespace para tipos | `export namespace ServiceName { export type ... }` |
| Tipos de domínio | Ficam em `@app/types/`, não no namespace |
| Sem try/catch | Service não trata erros — quem consome (hook/controller) decide |
| Upload | Usa helper `uploadPresignedPOST` da classe base |
| Void em PUT/DELETE | Quando não há response body, retorna `Promise<void>` |

## Regras de Decisão

| Pergunta | Resposta |
|----------|----------|
| Onde fica a instância do axios? | Na classe base `Service.ts` |
| Onde configuro baseURL? | Em `config/env.ts` validado com Zod |
| Onde transformo dados da API? | Dentro do método do service |
| Onde trato erros HTTP? | No hook de mutation ou no controller (try/catch) |
| Onde ficam tipos de payload/response? | No `namespace` do service |
| Onde ficam tipos de domínio (Meal, Goal)? | Em `@app/types/` |
| Como adiciono auth? | `Service.setToken(token)` após login |
| Como faço refresh automático? | `Service.addRefreshTokenInterceptor(fn)` |
| Como faço upload? | `this.uploadPresignedPOST({ uploadSignature, file })` |
