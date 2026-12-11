# Desenvolvimento Frontend com React

Material didático aberto sobre os fundamentos do **React**, biblioteca JavaScript para construção de interfaces de usuário baseadas em componentes reutilizáveis e fluxo declarativo de dados.

## Apresentação

Este repositório reúne notas de aula teóricas, exemplos de código comentados, listas de erros comuns, questões para reflexão e referências oficiais sobre os principais conceitos do React. O material foi estruturado de forma modular e independente, podendo ser utilizado por docentes e estudantes em disciplinas de desenvolvimento web, grupos de estudo ou aprendizado autodidata.

## Objetivo geral

Capacitar estudantes e desenvolvedores iniciantes a compreender o modelo mental declarativo do React e a construir interfaces interativas, organizadas em componentes e integradas a APIs externas e rotas de navegação.

## Objetivos de aprendizagem

Ao longo das aulas deste repositório, espera-se que o estudante seja capaz de:

- Escrever marcação de interfaces com **JSX** combinada a expressões JavaScript.
- Decompor interfaces em **componentes** reutilizáveis com responsabilidades claras.
- Configurar e compor componentes utilizando **props** e `children`.
- Compreender o papel do **Virtual DOM** e da reconciliação nas atualizações da interface.
- Renderizar coleções de dados de forma declarativa com `map()` e chaves (`key`) estáveis.
- Aplicar **renderização condicional** de acordo com o estado e os dados disponíveis.
- Gerenciar estado local com `useState` respeitando a imutabilidade.
- Construir **formulários** acessíveis com campos controlados e validação.
- Sincronizar componentes com sistemas externos utilizando `useEffect` e funções de limpeza.
- Consumir **APIs HTTP** com `fetch`, tratando estados de carregamento, erro e sucesso.
- Estruturar navegação entre telas em aplicações de página única com **React Router**.

## Conteúdos abordados

- **Fundamentos:** JSX, componentes, composição, árvore de componentes, props e Virtual DOM.
- **Renderização:** listas dinâmicas, `key` na reconciliação e renderização condicional.
- **Interatividade e estado:** estado local, Hook `useState`, atualização imutável e formulários.
- **Efeitos e integração:** Hook `useEffect`, ciclo de limpeza, consumo de APIs com `fetch` e roteamento com React Router.

## Tecnologias utilizadas

- **React** (componentes funcionais e Hooks)
- **JavaScript (ES6+)** e **JSX**
- **HTML5** (semântica e acessibilidade em formulários)
- **Fetch API** (requisições HTTP assíncronas)
- **React Router** (roteamento declarativo no cliente)

## Estrutura do repositório

```text
aula-react/
├── README.md
├── 01-jsx.md
├── 02-componentes.md
├── 03-props.md
├── 04-virtual-dom.md
├── 05-listas-e-key.md
├── 06-renderizacao-condicional.md
├── 07-state-usestate.md
├── 08-formularios.md
├── 09-useeffect.md
├── 10-consumo-de-apis.md
└── 11-react-router.md
```

## Navegação para aulas

| Aula | Tema | Conteúdo principal |
|---|---|---|
| 01 | [JSX](01-jsx.md) | Sintaxe JSX, expressões JavaScript e diferenças para HTML |
| 02 | [Componentes](02-componentes.md) | Decomposição de interfaces, composição e árvore de componentes |
| 03 | [Props](03-props.md) | Passagem de dados, imutabilidade de props e `children` |
| 04 | [Virtual DOM](04-virtual-dom.md) | Modelo declarativo, renderização e reconciliação |
| 05 | [Listas e `key`](05-listas-e-key.md) | Transformação com `map()` e identidade estável de itens |
| 06 | [Renderização condicional](06-renderizacao-condicional.md) | Uso de `if`, operador ternário e operador lógico `&&` |
| 07 | [State e `useState`](07-state-usestate.md) | Estado local, atualizações funcionais e imutabilidade |
| 08 | [Formulários em React](08-formularios.md) | Campos controlados, envio, validação e acessibilidade |
| 09 | [`useEffect`](09-useeffect.md) | Sincronização externa, dependências e função de limpeza |
| 10 | [Consumo de APIs](10-consumo-de-apis.md) | Requisições com `fetch`, estados de carregamento, erro e sucesso |
| 11 | [React Router](11-react-router.md) | Rotas declarativas, `Link` e parâmetros de rota |

## Navegação para atividades e prática

Cada aula possui uma seção **Para refletir** com questões conceituais para fixação e discussão em sala de aula ou estudo individual. Não há arquivos separados de exercícios ou projetos práticos neste repositório; docentes podem utilizar essas questões como base para listas de exercícios, debates ou atividades em laboratório.

## Navegação para exemplos

Todas as aulas incluem uma seção **Exemplos adicionais de código** ao final do documento, com trechos autocontidos em JSX para estudo e adaptação:

- **JSX e componentes:** [Aula 1](01-jsx.md#exemplos-adicionais-de-código) e [Aula 2](02-componentes.md#exemplos-adicionais-de-código)
- **Props, Virtual DOM, listas e condições:** [Aula 3](03-props.md#exemplos-adicionais-de-código), [Aula 4](04-virtual-dom.md#exemplos-adicionais-de-código), [Aula 5](05-listas-e-key.md#exemplos-adicionais-de-código) e [Aula 6](06-renderizacao-condicional.md#exemplos-adicionais-de-código)
- **Estado e formulários:** [Aula 7](07-state-usestate.md#exemplos-adicionais-de-código) e [Aula 8](08-formularios.md#exemplos-adicionais-de-código)
- **Efeitos, APIs e rotas:** [Aula 9](09-useeffect.md#exemplos-adicionais-de-código), [Aula 10](10-consumo-de-apis.md#exemplos-adicionais-de-código) e [Aula 11](11-react-router.md#exemplos-adicionais-de-código)

### Exemplos rápidos

#### 1. Criando um elemento com JSX

```jsx
const titulo = <h1>Olá, React!</h1>;
```

#### 2. Criando um componente

```jsx
function BoasVindas() {
  return <p>Bem-vindo ao mundo do React!</p>;
}

export default BoasVindas;
```

#### 3. Utilizando props

```jsx
function Saudacao({ nome }) {
  return <p>Olá, {nome}!</p>;
}

// Exemplo de uso:
// <Saudacao nome="Ana" />
```

#### 4. Gerenciando estado

```jsx
import { useState } from "react";

function Contador() {
  const [contador, setContador] = useState(0);

  return (
    <button onClick={() => setContador(contador + 1)}>
      Cliques: {contador}
    </button>
  );
}
```

## Orientações de utilização

- **Para estudantes:** recomenda-se seguir a ordem numérica das aulas (`01` a `11`), lendo os conceitos, analisando a seção de erros comuns e respondendo às questões de reflexão antes de avançar.
- **Para docentes:** os arquivos podem ser adotados como roteiro de exposição teórica, material de apoio pré-aula ou base para atividades práticas em laboratório.
- **Execução dos exemplos:** os arquivos deste repositório são materiais de referência em Markdown. Para executar os exemplos de código, crie ou utilize um projeto React configurado (por exemplo, com Vite) e importe os componentes de exemplo conforme a necessidade.

## Referências técnicas

- [Documentação oficial do React](https://react.dev/)
- [Aprenda os fundamentos do React](https://react.dev/learn)
- [Documentação do React Router](https://reactrouter.com/)
- [MDN Web Docs — Fetch API](https://developer.mozilla.org/docs/Web/API/Fetch_API)
