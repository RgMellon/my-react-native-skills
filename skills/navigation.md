# Navegação - React Navigation

## Dependências

```json
"@react-navigation/native": "^7.1.17",
"@react-navigation/native-stack": "^7.3.26",
"@react-navigation/stack": "^7.4.8",
"react-native-safe-area-context": "~5.6.0",
"react-native-screens": "~4.16.0"
```

## Estrutura de Stacks

Esse é exemplo de um produto que vc pode utilizar como base para entender como funciona, nao quero que implemente ele
apenas para ter como base.

```
NavigationContainer
└── RootStack (condicional por autenticação)
    ├── AppStack (signedIn = true)
    │   ├── Home
    │   ├── MealDetail { meailId: string }
    │   └── Goals
    └── AuthStack (signedIn = false)
        ├── Greetings
        └── OnBoarding
            └── OnboardStack (NavigationIndependentTree)
                ├── Goal
                ├── ActivityLevel
                ├── BirthDate
                ├── CreateAccount
                ├── Gender
                ├── Height
                └── Weight
```

## Padrão de Criação de Stack

### Arquivo de Stack (`@app/navigation/`)

```typescript
import {
    createNativeStackNavigator,
    NativeStackNavigationProp,
    NativeStackScreenProps,
} from '@react-navigation/native-stack';

// 1. Definir ParamList com tipos dos parâmetros de cada rota
type ExampleStackParamList = {
    ScreenA: undefined;
    ScreenB: { id: string };
};

// 2. Criar o Stack
const Stack = createNativeStackNavigator<ExampleStackParamList>();

// 3. Exportar tipos de navegação
export type ExampleStackNavigationprops =
    NativeStackNavigationProp<ExampleStackParamList>;

export type ExampleStackScreenProps<TName extends keyof ExampleStackParamList> =
    NativeStackScreenProps<ExampleStackParamList, TName>;

// 4. Componente da Stack
export function ExampleStack() {
    return (
        <Stack.Navigator screenOptions={{ headerShown: false }}>
            <Stack.Screen name="ScreenA" component={ScreenA} />
            <Stack.Screen name="ScreenB" component={ScreenB} />
        </Stack.Navigator>
    );
}
```

## Uso nos Componentes

### Navegar para uma tela (useNavigation)

```typescript
import { useNavigation } from '@react-navigation/native';
import { AppStackNavigationprops } from '@app/navigation/AppStack';

export function MyComponent() {
    const { navigate } = useNavigation<AppStackNavigationprops>();

    // Sem parâmetros
    navigate('Goals');

    // Com parâmetros
    navigate('MealDetail', { meailId: '123' });
}
```

### Acessar parâmetros da rota (useRoute)

```typescript
import { useRoute } from '@react-navigation/native';
import { AppStackScreenProps } from '@app/navigation/AppStack';

export function MealDetail() {
    const { params } = useRoute<AppStackScreenProps<'MealDetail'>['route']>();
    // params.meailId está tipado
}
```

## Navegação Condicional (Autenticação)

O `RootStack` usa renderização condicional baseada no estado de autenticação:

```typescript
const { signedIn } = useAuth();

{signedIn && <Stack.Screen name="App" component={AppStack} />}
{!signedIn && <Stack.Screen name="Auth" component={AuthStack} />}
```

## Navegação Independente (NavigationIndependentTree)

Para stacks que precisam de navegação isolada (ex: fluxo de onboarding):

```typescript
import {
    createNavigationContainerRef,
    NavigationContainer,
    NavigationIndependentTree,
} from '@react-navigation/native';

// Ref para controlar navegação externamente
export const onBoardNavigation =
    createNavigationContainerRef<OnboardStackParamList>();

export function OnboardStack() {
    return (
        <NavigationIndependentTree>
            <NavigationContainer ref={onBoardNavigation}>
                <Stack.Navigator>...</Stack.Navigator>
            </NavigationContainer>
        </NavigationIndependentTree>
    );
}

// Uso externo via ref
onBoardNavigation.navigate('NextScreen');
onBoardNavigation.goBack();
onBoardNavigation.canGoBack();
```

## Convenções

- `headerShown: false` em todas as stacks (headers customizados)
- Tipos exportados: `[Stack]Navigationprops` e `[Stack]ScreenProps<TName>`
- Parâmetros de rota: `undefined` quando não há params, objeto tipado quando há
- Use `createNativeStackNavigator` (não `createStackNavigator`)
- Importe `useNavigation` de `@react-navigation/native`
- Importe tipos de navegação de `@app/navigation/[Stack]`
