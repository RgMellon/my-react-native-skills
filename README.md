# My React Native Skills

Repositório de documentação pessoal que registra **padrões arquiteturais e convenções** que utilizo em projetos React Native com Expo.

## Propósito

Este projeto serve como uma **base de conhecimento viva** — um guia de referência rápida para manter consistência entre projetos e facilitar onboarding em novos contextos. Não é um boilerplate executável, mas sim a documentação das decisões arquiteturais e padrões de código que aplico no dia a dia.

## O que está documentado

| Arquivo | Conteúdo |
|---------|----------|
| [folder-structure.md](skills/folder-structure.md) | Arquitetura modular com separação `app/` (lógica) e `ui/` (visual), path aliases, regras de decisão de onde colocar cada artefato |
| [services.md](skills/services.md) | Camada de comunicação HTTP com Axios — classe base abstrata, interceptors de refresh token, upload S3 presigned, tipagem com namespaces |
| [react-query.md](skills/react-query.md) | Padrões de uso do TanStack Query — hooks de query/mutation, cache, polling condicional, invalidação, fluxo completo de dados |
| [controller-hooks.md](skills/controller-hooks.md) | Separação de lógica e UI via Controller Hooks — View "burra" + hook com toda a lógica de estado, efeitos e handlers |
| [forms.md](skills/forms.md) | Formulários com Zod + React Hook Form — schemas, validação por step, multi-step com FormProvider, preenchimento com dados da API |
| [navigation.md](skills/navigation.md) | React Navigation — stacks tipadas, navegação condicional por auth, NavigationIndependentTree para fluxos isolados |
| [context.md](skills/context.md) | Context API — padrão de criação (context + provider + hook), contexts globais vs. de tela vs. de feature, uso do `use()` do React 19 |
| [development.md](skills/development.md) | Regras gerais de qualidade de código, git, tratamento de erros e acessibilidade |

## Stack coberta

- React Native + Expo
- TypeScript
- Axios (HTTP)
- TanStack React Query (cache e estado servidor)
- React Hook Form + Zod (formulários e validação)
- React Navigation (navegação)
- React Context API (estado compartilhado)

## Arquitetura em resumo

```
src/
├── app/    # Lógica, serviços, hooks, tipos, navegação, contextos
└── ui/     # Telas, componentes visuais, estilos, assets
```

Fluxo de dados:

```
Componente (View) → Controller Hook → Hook de Query/Mutation → Service → API
```

Princípios centrais:

- **Separação clara** entre lógica (`app/`) e interface (`ui/`)
- **Views burras** — componentes apenas renderizam, toda lógica fica em controller hooks
- **Services como única porta de saída HTTP** — nenhum outro lugar chama axios diretamente
- **Colocation** — tipos de request/response ficam no namespace do service, schemas locais ficam na pasta da feature
- **Cache declarativo** — React Query gerencia estado do servidor, invalidação e refetch

## Como usar

Navegue pelos arquivos em `skills/` como referência ao iniciar um novo projeto ou ao precisar relembrar um padrão específico.
