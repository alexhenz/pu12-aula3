# Documentacao de Entrega - Atividade Pratica (Vue.js + Options API)

**Data:** 13/03/2026  
**Projeto:** Mini E-commerce com Vue 3 + TypeScript

Apresento a entrega da atividade pratica de desenvolvimento de um mini e-commerce com Vue.js, estruturado com Options API e TypeScript.

Foram implementadas as entidades de dominio em arquivos separados, com tipagem explicita para Product (id, name, price, category), Category (id, title) e CartItem (product, quantity). O componente ProductCard foi desenvolvido de forma reutilizavel, recebendo os dados por props tipadas e emitindo evento de adicao para o componente pai.

No componente principal, a aplicacao foi organizada por meio de data, methods e computed, com renderizacao da vitrine por v-for e atualizacao dinamica do estado do carrinho. O resumo apresenta, em tempo real, o total de itens e o preco final.

Como extensao da entrega minima, foram implementadas funcionalidades de gestao de itens (remocao de uma unidade e exclusao completa) e listagem detalhada do carrinho. Tambem foi adotada a abordagem de model rica, delegando as regras de negocio para a classe Cart.

Por fim, a validacao tecnica foi concluida com sucesso por meio do comando npm run build, sem erros de tipagem ou compilacao.

## 1. Objetivo da atividade
Construir a interface de um e-commerce em Vue.js, integrando models TypeScript, componentizacao e atualizacao dinamica de carrinho com Options API.

## 2. O que foi implementado
- Estrutura com **Vue 3 + Vite + TypeScript**.
- Separacao de responsabilidades entre **models** e **componentes visuais**.
- Componente de produto reutilizavel (`ProductCard`) com `props` tipadas.
- Emissao de evento do componente filho para o pai (`add`).
- Componente principal em **Options API** com `data`, `computed` e `methods`.
- Renderizacao da lista de produtos com `v-for`.
- Carrinho com atualizacao reativa de totais.

## 3. Models e tipagem
### Product
- Campos: `id`, `name`, `price`, `category`.

### Category
- Campos: `id`, `title`.

### CartItem
- Interface que relaciona:
  - `product: Product`
  - `quantity: number`

### Cart (model rica)
A regra de negocio foi centralizada na classe `Cart`, com os metodos:
- `addItem(product, quantity)`
- `removeOne(productId)`
- `removeItem(productId)`
- `getTotalItems()`
- `getFinalPrice()`
- `getItems()`

## 4. Componente ProductCard
- Recebe `product` via `props` com `PropType<Product>`.
- Exibe nome, preco e categoria no template.
- Botao **Adicionar** que dispara evento para o componente pai.

## 5. Integracao no App (Options API)
No componente principal:
- `data()` contem:
  - `products` com dados ficticios;
  - `cart` como instancia da classe `Cart`;
  - `cartItems` para refletir o estado visual do carrinho.
- `methods` contem:
  - `addToCart(product)`;
  - `removeOne(productId)`;
  - `removeItem(productId)`;
  - `syncCartItems()` para sincronizar a tela com a model.
- `computed` contem:
  - `totalItems`;
  - `finalPrice`.

## 6. Resumo do carrinho na tela
Foram exibidos dinamicamente:
- Total de itens selecionados.
- Preco final calculado.
- Lista detalhada de itens (`Nome x Quantidade`) com acoes de:
  - remover 1 unidade;
  - excluir item completo.

## 7. Desafios extras concluidos
- Remocao de uma unidade por item.
- Exclusao completa de item.
- Uso de **model rica (`Cart`)** para manter regras de negocio fora do componente visual.
- Listagem detalhada dos itens no carrinho.

## 8. Criterios de entrega atendidos
- **Uso de Options API:** OK
- **Tipagem TypeScript sem `any`:** OK
- **Botao adicionar atualiza totais corretamente:** OK
- **Componente de produto separado:** OK

## 9. Como executar
1. `npm install`
2. `npm run dev`
3. Abrir a URL local exibida no terminal.

## 10. Validacao tecnica
Build de producao executada com sucesso:
- Comando: `npm run build`
- Resultado: compilacao e checagem de tipos sem erros.

## 11. Estrutura principal de arquivos
- `src/model/category.model.ts`
- `src/model/product.model.ts`
- `src/model/cart.model.ts`
- `src/components/ProductCard.vue`
- `src/App.vue`
- `src/main.ts`

