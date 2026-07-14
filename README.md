# React Buscante

> **Observação:** a integração com a API Google Books não está funcionando no momento e será ajustada futuramente.

Projeto desenvolvido durante o curso [React: lidando com padrões e otimizações para aplicações web robustas](https://cursos.alura.com.br/course/padroes-otimizacoes-aplicacoes-robustas), da Alura.

## O que foi desenvolvido durante o curso

- Criação de um `fetchWithTimeout` reutilizável, com tempo limite e novas tentativas, aplicado às requisições da Google Books e dos favoritos.
- Uso de `Promise.allSettled` para tratar separadamente possíveis falhas ao buscar um livro e verificar se ele está entre os favoritos.
- Implementação do padrão Adapter, com uma interface genérica, uma classe base e adaptadores específicos para normalizar os dados da Google Books e dos favoritos antes de utilizá-los na aplicação.
- Centralização dos estados assíncronos em um `AsyncStateManager`, responsável pelos estados de carregamento e erro das operações nos contextos de busca e favoritos.
- Implementação de cache em múltiplas camadas, combinando memória e `localStorage`, com controle de validade por TTL para livros e favoritos.
- Deduplicação de requisições simultâneas por chave, evitando chamadas repetidas enquanto uma mesma operação ainda está em andamento.

<details>
<summary>Base</summary>

# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default tseslint.config([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      ...tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      ...tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      ...tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default tseslint.config([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

</details>
