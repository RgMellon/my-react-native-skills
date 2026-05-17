# Controller Hooks - Separação de Lógica e UI

## Princípio

A camada `ui/` **nunca** contém regras de negócio, estado complexo ou efeitos colaterais diretamente no JSX. Toda lógica é abstraída em um **Controller Hook** (`use[Name]Controller`) que o componente consome.

O componente (View) é **burro** — recebe dados prontos e funções de ação do controller, e apenas renderiza.

## Estrutura

```
ComponentOrScreen/
├── index.tsx                    # View (JSX puro)
├── styles.ts                    # Estilos
└── use[Name]Controller.ts       # Toda a lógica
```

## Padrão do Controller Hook

```typescript
// use[Name]Controller.ts
export function use[Name]Controller(params?: IParams) {
    // 1. Hooks externos (navigation, safe area, query client)
    // 2. Estado local (useState)
    // 3. Hooks de dados (useQuery, useMutation, useContext)
    // 4. Efeitos (useEffect)
    // 5. Handlers (funções de ação)

    return {
        // Dados para renderização
        // Handlers para interação
        // Estados de loading/error
    };
}
```

## O que vai no Controller

| Responsabilidade | Exemplo |
|-----------------|---------|
| Estado local | `useState`, `useRef` |
| Busca de dados | `useQuery`, hooks de `@app/hooks/query/` |
| Mutações | `useMutation`, hooks de `@app/hooks/mutations/` |
| Navegação | `useNavigation`, `goBack`, `navigate` |
| Formulários | `useForm` + `zodResolver` |
| Efeitos colaterais | `useEffect` para reações a mudanças de estado |
| Handlers de UI | `handleSubmit`, `handleRefresh`, `handleNextDay` |
| Permissões | Requests de permissão (câmera, microfone) |
| Refs de componentes | `useRef<CameraView>`, `useRef<BottomSheetModal>` |
| Cálculos derivados | Lógica de negócio baseada em estado |

## O que vai na View (index.tsx)

- JSX e renderização condicional
- Desestruturação do retorno do controller
- Composição de componentes
- Nenhum `useEffect`, `useState` ou lógica de negócio

## Tipos de Controller

### 1. Controller de Tela

Abstrai toda a lógica de uma tela completa.

```typescript
// useHomeController.ts
export function useHomeController() {
    const { top } = useSafeAreaInsets();
    const [selectedDate, setSelectedDate] = useState(new Date());
    const { meals, initialLoading, isFetching, refetch } = useMeals(selectedDate);

    function handleNextDay() {
        setSelectedDate((prev) => {
            const newDate = new Date(prev);
            newDate.setDate(prev.getDate() + 1);
            return newDate;
        });
    }

    return { meals, initialLoading, top, selectedDate, handleNextDay };
}

// Home/index.tsx
export function Home() {
    const { meals, initialLoading, top, selectedDate, handleNextDay } = useHomeController();
    // apenas JSX
}
```

### 2. Controller de Componente Complexo

Para componentes reutilizáveis com lógica interna (modais, bottom sheets).

```typescript
// usePictureModalController.ts
interface IUsePictureModalControllerParams {
    onClose: () => void;
    onCreate?: () => void;
}

export function usePictureModalController({ onClose, onCreate }: IUsePictureModalControllerParams) {
    const [photoUri, setPhotoUri] = useState<string | null>(null);
    const cameraRef = useRef<CameraView>(null);
    const { createMeal, isLoading, createdMealId } = useCreateMeal();
    const { meal } = useMeal(createdMealId);

    useEffect(() => {
        if (meal?.status === MealStatus.SUCCESS) {
            onClose();
            onCreate?.();
        }
    }, [meal?.status]);

    async function handleTakePicture() { /* ... */ }
    async function onConfirm() { /* ... */ }

    return { isLoading, photoUri, cameraRef, handleTakePicture, onConfirm };
}
```

### 3. Controller de Formulário

Encapsula `react-hook-form` + validação + submit.

```typescript
// useGoalsController.ts
export function useGoalsController() {
    const { goBack } = useNavigation();
    const { updateGoal, isLoading } = useUpdateGoal();
    const { account } = useAccount();

    const form = useForm<GoalFormData>({
        resolver: zodResolver(goalSchema),
    });

    useEffect(() => {
        if (account?.goal) form.reset(account.goal);
    }, [account?.goal]);

    const onSubmit = async (data: GoalFormData) => {
        try {
            await updateGoal(data);
            Alert.alert('Sucesso', 'Metas salvas!', [{ text: 'OK', onPress: goBack }]);
        } catch {
            Alert.alert('Erro', 'Não foi possível salvar.');
        }
    };

    return { form, onSubmit, isLoading, goBack };
}
```

## Convenções

- Nome: `use[ComponentName]Controller`
- Arquivo: `use[ComponentName]Controller.ts` (não `.tsx`)
- Parâmetros do controller via interface `IUse[Name]ControllerParams`
- Retorno: objeto plano com dados e handlers
- Handlers prefixados com `handle` ou verbos de ação (`onSubmit`, `onConfirm`)
- Loading unificado: combine múltiplos loadings em um só (`isLoading: isCreating || isFetching`)
- Callbacks de props: use `useRef` + `useLayoutEffect` para evitar re-renders em callbacks instáveis

## Regras de Decisão

| Pergunta | Resposta |
|----------|----------|
| Tela com estado ou efeitos? | → Criar `use[Screen]Controller.ts` |
| Componente com lógica complexa (modal, form)? | → Criar `use[Component]Controller.ts` |
| Componente simples sem estado? | → Não precisa de controller |
| Lógica reutilizável entre telas? | → Hook em `@app/hooks/` (não controller) |
| Lógica específica de uma tela? | → Controller dentro da pasta da tela |
