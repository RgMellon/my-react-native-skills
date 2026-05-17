# Formulários - Zod + React Hook Form

## Dependências

```json
"@hookform/resolvers": "^5.2.2",
"react-hook-form": "^7.68.0",
"zod": "^4.2.1"
```

## Organização de Schemas

| Escopo | Local | Exemplo |
|--------|-------|---------|
| Schema global/reutilizável | `@app/schemas/` | `goalSchema.ts` |
| Schema local de feature | Dentro da pasta da feature | `OnBoarding/schema.ts`, `SignInBottomSheet/signInSchema.ts` |

## Padrão de Schema

```typescript
import { z } from 'zod';

export const exampleSchema = z.object({
    name: z.string().min(1, 'Informe o nome'),
    email: z.email('Informe um e-mail válido'),
    age: z.number().min(1, 'Deve ser maior que 0'),
});

// Inferir tipo a partir do schema — NUNCA criar interface manual
export type ExampleFormData = z.infer<typeof exampleSchema>;
```

### Validações comuns

```typescript
// Campos de texto
z.string().min(1, 'Campo obrigatório')
z.string().min(8, 'Pelo menos 8 caracteres')

// E-mail
z.email('Informe um e-mail válido')

// Números
z.number().min(1, 'Deve ser maior que 0')

// Enums (valores fixos)
z.enum(GoalOptions)

// Datas
z.date()

// Objetos aninhados
z.object({
    password: z.string().min(8, 'Pelo menos 8 caracteres'),
    confirmPassword: z.string().min(1, 'Confirme a senha'),
}).refine(
    ({ password, confirmPassword }) => password === confirmPassword,
    { error: 'As senhas não coincidem', path: ['confirmPassword'] },
)
```

## Padrões de Uso

### 1. Formulário Simples (Controller Hook)

Form criado dentro do controller, view consome via `form.control`.

```typescript
// useGoalsController.ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { goalSchema, GoalFormData } from '@app/schemas/goalSchema';

export function useGoalsController() {
    const { updateGoal, isLoading } = useUpdateGoal();

    const form = useForm<GoalFormData>({
        resolver: zodResolver(goalSchema),
        defaultValues: { calories: 0, proteins: 0, carbohydrates: 0, fat: 0 },
    });

    const onSubmit = async (data: GoalFormData) => {
        try {
            await updateGoal(data);
            Alert.alert('Sucesso', 'Salvo!', [{ text: 'OK', onPress: goBack }]);
        } catch {
            Alert.alert('Erro', 'Falha ao salvar.');
        }
    };

    return { form, onSubmit, isLoading };
}
```

```typescript
// Goals/index.tsx
import { Controller } from 'react-hook-form';

export function Goals() {
    const { form, onSubmit, isLoading } = useGoalsController();
    const { control, handleSubmit, formState: { errors } } = form;

    return (
        <Controller
            control={control}
            name="calories"
            render={({ field: { onChange, value } }) => (
                <FormGroup label="Calorias" error={errors.calories?.message}>
                    <Input
                        value={value?.toString()}
                        onChangeText={(text) => onChange(Number(text) || 0)}
                        keyboardType="numeric"
                    />
                </FormGroup>
            )}
        />
        <Button onPress={handleSubmit(onSubmit)}>Salvar</Button>
    );
}
```

### 2. Formulário Multi-Step (FormProvider)

Form criado no componente pai, steps consomem via `useFormContext`.

```typescript
// OnBoarding/index.tsx — Pai cria o form e provê via FormProvider
import { FormProvider, useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { onboardingSchema, OnboardingSchema } from './schema';

export function OnBoarding() {
    const form = useForm<OnboardingSchema>({
        resolver: zodResolver(onboardingSchema),
        defaultValues: {
            weight: '',
            height: '',
            birthDate: new Date(),
            account: { email: '', password: '', confirmPassword: '', name: '' },
        },
    });

    return (
        <FormProvider {...form}>
            <StepNavigator />
        </FormProvider>
    );
}
```

```typescript
// steps/Height.tsx — Step consome via useFormContext
import { Controller, useFormContext } from 'react-hook-form';
import { OnboardingSchema } from '../schema';

export function Height() {
    const form = useFormContext<OnboardingSchema>();

    async function handleNextStep() {
        const isValid = await form.trigger('height'); // valida só o campo do step
        if (isValid) nextStep();
    }

    return (
        <Controller
            name="height"
            control={form.control}
            render={({ field, fieldState }) => (
                <FormGroup label="Altura" error={fieldState.error?.message}>
                    <Input
                        value={field.value}
                        onChangeText={field.onChange}
                        keyboardType="numeric"
                    />
                </FormGroup>
            )}
        />
    );
}
```

### 3. Formulário com handleSubmit inline

Form criado no controller, submit encapsulado com `form.handleSubmit`.

```typescript
// useSignInBottomSheetController.ts
export function useSignInBottomSheetController() {
    const form = useForm({ resolver: zodResolver(signInSchema) });

    const handleSubmit = form.handleSubmit(async (data) => {
        try {
            await signIn(data);
        } catch (err) {
            if (isAxiosError(err)) {
                Alert.alert('Dados incorretos');
            }
        }
    });

    return { form, handleSubmit };
}

// View — usa handleSubmit diretamente (sem precisar de handleSubmit(onSubmit))
<Button onPress={handleSubmit} isLoading={form.formState.isSubmitting}>
    Entrar
</Button>
```

## Componentes de Formulário

### FormGroup

Wrapper que exibe label + input + mensagem de erro.

```typescript
<FormGroup label="E-mail" error={fieldState.error?.message}>
    <Input ... />
</FormGroup>
```

### Input

Componente de input com suporte a `formatter`, estados visuais (focus, error, disabled) e `InputComponent` customizável (ex: `BottomSheetTextInput`).

```typescript
<Input
    value={field.value}
    onChangeText={field.onChange}
    formatter={toDecimal}          // formata valor antes de propagar
    error={!!fieldState.error}     // borda vermelha
    keyboardType="numeric"
    InputComponent={BottomSheetTextInput} // para uso dentro de BottomSheet
/>
```

## Validação por Step (Multi-Step)

Use `form.trigger('fieldName')` para validar campos individuais antes de avançar:

```typescript
async function handleNextStep() {
    const isValid = await form.trigger('goal'); // valida apenas esse campo
    if (isValid) nextStep();
}
```

Para validação inline enquanto digita:

```typescript
onChangeText={(value) => {
    field.onChange(value);
    form.trigger('account.email'); // valida em tempo real
}}
```

## Preenchimento com dados existentes (Edit)

Use `form.reset()` dentro de `useEffect` para popular o form com dados da API:

```typescript
const { account } = useAccount();

useEffect(() => {
    if (account?.goal) {
        form.reset({
            calories: Number(account.goal.calories) || 0,
            proteins: Number(account.goal.proteins) || 0,
        });
    }
}, [account?.goal]);
```

## Estados de Loading

| Cenário | Como usar |
|---------|-----------|
| Mutation externa | `isLoading` do hook de mutation |
| Submit inline | `form.formState.isSubmitting` |

```typescript
// Mutation
<Button disabled={isLoading}>{isLoading ? 'Salvando...' : 'Salvar'}</Button>

// isSubmitting (quando usa form.handleSubmit direto)
<Button isLoading={form.formState.isSubmitting}>Entrar</Button>
```

## Convenções

- Schema exporta o tipo via `z.infer<typeof schema>` — nunca crie interface manual
- `defaultValues` sempre definido no `useForm` para evitar inputs uncontrolled
- `Controller` do react-hook-form para conectar campos ao form
- Erros acessados via `fieldState.error?.message` dentro do `Controller`
- `handleSubmit(onSubmit)` na View ou `form.handleSubmit(fn)` no Controller
- Formulário simples → `useForm` no controller, retorna `form`
- Formulário multi-step → `FormProvider` no pai, `useFormContext` nos filhos
- Validação parcial → `form.trigger('campo')` antes de avançar step
- Navegação entre inputs → `returnKeyType="next"` + `ref` + `onSubmitEditing`

## Regras de Decisão

| Pergunta | Resposta |
|----------|----------|
| Form em uma única tela? | → `useForm` no controller |
| Form distribuído em múltiplos steps/componentes? | → `FormProvider` + `useFormContext` |
| Schema usado em múltiplas telas? | → `@app/schemas/` |
| Schema usado só em uma feature? | → Dentro da pasta da feature |
| Precisa validar antes de avançar step? | → `form.trigger('campo')` |
| Precisa popular form com dados da API? | → `form.reset(data)` em `useEffect` |
| Submit com feedback de loading? | → `form.formState.isSubmitting` ou `isPending` da mutation |
