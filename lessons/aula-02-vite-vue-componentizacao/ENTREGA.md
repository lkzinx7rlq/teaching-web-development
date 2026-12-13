# Entrega - Aula 2: Vite, Vue 3 e Componentização

## Identificação

- Aluno: Lucas Kauã Dutra Rodrigues
- Instituição: IFMA
- Disciplina: Desenvolvimento de Sistemas Web
- Equipe: integrante único
- Rota utilizada: A - npm

## Comparação antes e depois

1. Foram separadas as responsabilidades do cabeçalho, do card principal e do rodapé.
2. Os arquivos AppHeader.vue, ProjectCard.vue e AppFooter.vue podem ser compreendidos separadamente.
3. Criar componentes demais pode dificultar a organização e a leitura de um projeto simples.

## Árvore de componentes

- App.vue
  - AppHeader.vue
  - ProjectCard.vue
  - AppFooter.vue

## Alterações realizadas

- Reconstrução a partir da versão monolítica.
- Reconexão progressiva dos três componentes.
- Personalização do cabeçalho com o nome do aluno.
- Personalização do card sobre comunicação com a comunidade.
- Identificação da atividade individual no rodapé.

## Validação

- [x] Aplicação executada via HTTP.
- [x] Três componentes filhos em arquivos Vue.
- [x] Imports e tags dos três componentes em App.vue.
- [x] Textos personalizados nos três componentes.
- [x] Interface renderizada corretamente.
- [x] Reconstrução monolítica realizada.
- [x] HMR observado sem atualização manual.
- [x] Console sem erros visíveis.
- [x] Build concluído sem erros.
- [x] Commit final.
- [ ] Revisão por pares.

## Ambiente utilizado

- Node.js: 26.15.0
- npm: 11.21.3
- Vite: 8.2.1
- Git: 2.56.1
- Build: 18 módulos processados em 145 ms.

O npm identificou quatro vulnerabilidades de severidade alta.
As dependências originais foram mantidas.

A revisão por pares ficou pendente porque a equipe possui apenas um integrante.

## Ticket de saída

1. Vue 3 é o framework e Vite organiza o ambiente de desenvolvimento.
2. AppHeader.vue é um componente porque possui estrutura, estilos e responsabilidade própria.
3. A separação dos três componentes e seus imports e tags em App.vue demonstra a componentização.
4. Utilizei a rota npm, que depende do Node.js e das dependências instaladas.


