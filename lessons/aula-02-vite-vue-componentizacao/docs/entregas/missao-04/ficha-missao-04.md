# IFMA – Campus Itapecuru-Mirim
## Ficha de evidências – Missão 04
Uma sugestão que o sistema entende

Resultado técnico: PASS (16/16).

## Identificação
Lucas Kauã Dutra Rodrigues | Turma INFO 31 | INF031 – Desenvolvimento de Sistemas Web | 2026.2

## Projeto
Protótipo Vue de comunicação com a comunidade e divulgação de atividades do Projeto Integrador do IFMA.

## Controle documental
WEB-E3-I1-M04 | Versão 1.0 | 13/12/2026 | Commit db7bd9f | https://github.com/lkzinx7rlq/teaching-web-development

## Ambiente
Windows, PowerShell, Node 26.15.0, npm 11.21.3, Git 2.56.1, Vite 8.2.1 e playwright-core 1.56.1 instalado fora do projeto. Execução: npm.cmd run dev -- --host 127.0.0.1 --port 5173 --strictPort. Navegador específico do checker não identificado no log.

## O que foi acrescentado e preservado?
Foi criado SuggestionForm.vue e integrado ao App.vue. Os dois cartões, seus eventos, bloqueio de repetição, contador de interesses, cabeçalho e rodapé foram preservados. Não há API, banco de dados ou armazenamento permanente.

## Como os dados chegam ao resumo?
Os campos usam ref e v-model. O formulário usa @submit.prevent, aplica trim e valida os tamanhos. Se válido, emite sugestao com titulo e descricao; o App incrementa totalSugestoes e atualiza ultimaSugestao. O formulário limpa os campos e mostra sucesso.

## Por que entradas inválidas não são registradas?
O título deve ter 5 a 60 caracteres e a descrição 15 a 300 após trim. Campos vazios ou fora dos limites recebem erros próprios. O retorno antecipado impede o emit e preserva os campos. Espaços internos são mantidos.

## Casos de teste
Evidência de todos os casos: `docs/entregas/missao-04/checker-04.json` e saída do checker em 13/12/2026. Os resultados observados são registrados conforme os cenários aprovados pelo checker.

### T01 – Campos vazios
Entrada/cenário: Título e descrição vazios.

Esperado: Dois erros; total inalterado.

Observado: OK no checker (Passou).

### T02 – Somente espaços
Entrada/cenário: Espaços nos dois campos.

Esperado: Tratados como vazios; sem registro.

Observado: OK no checker (Passou).

### T03 – Limites do título
Entrada/cenário: 4, 5, 60 e 61 caracteres; descrição válida.

Esperado: Rejeita 4 e 61; aceita 5 e 60.

Observado: OK no checker (Passou).

### T04 – Limites da descrição
Entrada/cenário: 14, 15, 300 e 301 caracteres; título válido.

Esperado: Rejeita 14 e 301; aceita 15 e 300.

Observado: OK no checker (Passou).

### T05 – Espaços
Entrada/cenário: Textos com espaços externos e internos.

Esperado: Remove externos; preserva internos.

Observado: OK no checker (Passou).

### T06 – Validação independente
Entrada/cenário: Título inválido e descrição válida; depois inverso.

Esperado: Erro no campo inválido; sem registro.

Observado: OK no checker (Passou).

### T07 – Correção
Entrada/cenário: Editar campo após erro e reenviar.

Esperado: Limpa erro do campo editado; revalida.

Observado: OK no checker (Passou).

### T08 – Clique e Enter
Entrada/cenário: Envio por clique e Enter no input.

Esperado: Um registro por envio válido.

Observado: OK no checker (Passou).

### T09 – Enter na descrição
Entrada/cenário: Enter no textarea.

Esperado: Nova linha; sem envio.

Observado: OK no checker (Passou).

### T10 – Limpar
Entrada/cenário: Durante edição, após erros e sucesso.

Esperado: Limpa formulário; preserva resumo.

Observado: OK no checker (Passou).

### T11 – Reenvio vazio
Entrada/cenário: Envio válido seguido de clique vazio.

Esperado: Sem duplicação; resumo preservado.

Observado: OK no checker (Passou).

### T12 – Dois registros
Entrada/cenário: Duas sugestões distintas.

Esperado: Total 2; última atualizada.

Observado: OK no checker (Passou).

### T13 – Cartões
Entrada/cenário: Interesses antes/depois de sugestão.

Esperado: Contadores independentes; bloqueio por cartão.

Observado: OK no checker (Passou).

### T14 – Acessibilidade
Entrada/cenário: Tab, rótulos, mensagens e foco.

Esperado: Navegação e associações verificadas pelo checker.

Observado: OK no checker (Passou).

### T15 – Recarregar
Entrada/cenário: Recarregar aplicativo.

Esperado: Estado da sessão reiniciado.

Observado: OK no checker (Passou).

### T16 – Build
Entrada/cenário: Build no ambiente preparado.

Esperado: Compilação concluída sem erro.

Observado: OK no checker (Passou).

## Microdesafio individual
Pendente: ainda não observado pelo professor. Nenhuma alteração de regra foi demonstrada em avaliação docente.

## Uso de IA generativa
ChatGPT auxiliou na elaboração do código, comandos PowerShell, interpretação dos erros e redação desta ficha. O código foi executado no computador do estudante e conferido por testes manuais e checker. A revisão individual da ficha e a explicação ao professor ainda são necessárias.

## Limitações e conclusão
O checker inicialmente não executou os testes de navegador por ausência do Playwright e depois por conexão recusada. Após instalar a ferramenta separadamente e iniciar o Vite em 127.0.0.1:5173, os 16 testes passaram. O build manual também concluiu com 21 módulos em 160 ms. O checker não determina nota, autoria ou domínio. A revisão docente, o microdesafio e a entrega pelo canal oficial permanecem pendentes. Os textos sintéticos exatos do checker não foram fornecidos; a tabela registra os cenários e resultados OK, não transcrições inventadas.