# Mini E-commerce com Vue.js + Options API

Projeto da atividade prática usando Vue 3, TypeScript e Options API.

## O que foi implementado

- Modelos tipados e exportados em arquivos separados.
- Componente de produto separado (`ProductCard.vue`) com `props` tipadas e evento de adicionar.
- Componente pai com Options API (`data`, `computed`, `methods`).
- Renderização da vitrine usando `v-for`.
- Resumo dinâmico do carrinho com total de itens e preço final.
- Desafio extra implementado: remover uma unidade e excluir item inteiro.
- Lógica de carrinho centralizada na classe `Cart` (modelo rico).

## Scripts

- `npm run dev`: inicia o servidor de desenvolvimento.
- `npm run build`: valida tipagem e gera build de produção.
- `npm run preview`: visualiza o build localmente.

## Como executar

1. Instale dependências: `npm install`
2. Rode em desenvolvimento: `npm run dev`
3. Abra o endereço exibido no terminal (normalmente `http://localhost:5173`)

## Estrutura relevante

- `src/model`: classes e interfaces (`Product`, `Category`, `Cart`, `CartItem`)
- `src/components/ProductCard.vue`: card de produto reutilizável
- `src/App.vue`: integração principal com Options API
