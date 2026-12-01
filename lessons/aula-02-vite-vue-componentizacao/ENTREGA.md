# Entrega — Aula 2

## Ticket de saída

1. O Vue é o framework e o Vite organiza o ambiente de desenvolvimento.
2. `AppHeader.vue` é um componente porque concentra a responsabilidade do cabeçalho e é usado por `App.vue`.
3. A aplicação está componentizada porque `App.vue` importa e usa `AppHeader`, `ProjectCard` e `AppFooter`.
4. A rota utilizada foi npm + Vite. Ela oferece recompilação e atualização automática com HMR.

## Conferência

- [x] Aplicação aberta por HTTP.
- [x] Três componentes filhos em arquivos `.vue`.
- [x] `App.vue` importa e usa os três componentes.
- [x] Há texto personalizado em cada componente.
- [x] Interface compilada sem erros.
- [x] Árvore de componentes explicável.
- [x] Build concluído com sucesso.
- [x] Commit local registrado.

## Evidência da rota utilizada

### Rota npm + Vite

- [x] Reconstrução iniciada a partir de `docs/App-monolitico.vue`.
- [x] HMR observado durante a alteração de um componente.
- [x] `npm run build` concluído sem erros.

### Rota Python

Não utilizada nesta entrega. Portanto, os critérios de build servido a partir de
`dist/` e de validação posterior por uma máquina com npm não se aplicam a esta
dupla.
