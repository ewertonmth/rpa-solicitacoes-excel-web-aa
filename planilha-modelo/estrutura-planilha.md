# Estrutura da Planilha de Solicitações

A planilha será criada no Excel Web e usada como entrada e controle do processo de automação.

## Nome sugerido da planilha

`entrada_solicitacoes.xlsx`

## Nome sugerido da aba

`Solicitações`

## Colunas da planilha

| Coluna | Campo | Descrição |
|---|---|---|
| A | ID | Identificador único da solicitação |
| B | Nome | Nome do solicitante |
| C | CPF | CPF do solicitante |
| D | Email | E-mail do solicitante |
| E | TipoSolicitacao | Categoria da solicitação |
| F | Prioridade | Nível de prioridade |
| G | Descricao | Descrição da solicitação |
| H | StatusValidacao | Resultado da validação |
| I | StatusCadastro | Resultado do cadastro |
| J | Protocolo | Código retornado pelo sistema |
| K | MensagemErro | Motivo da falha ou invalidação |
| L | DataExecucao | Data e hora do processamento |

## Exemplo de Dados

| ID | Nome | CPF | Email | TipoSolicitacao | Prioridade | Descricao | StatusValidacao | StatusCadastro | Protocolo | MensagemErro | DataExecucao |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | João Silva | 52998224725 | joao@email.com | Suporte | Alta | Solicitação de acesso ao sistema |  |  |  |  |  |
| 2 | Maria Souza | 123 | maria@email.com | Financeiro | Média | Correção de dados cadastrais |  |  |  |  |  |
| 3 | Carlos Lima | 52998224725 | carlos.email.com | RH | Baixa | Atualização de cadastro |  |  |  |  |  |
| 4 | Ana Paula | 52998224725 | ana@email.com | Compras | Alta | Solicitação de compra |  |  |  |  |  |
| 5 | Pedro Santos | 52998224725 | pedro@email.com | Jurídico | Crítica | Solicitação fora do padrão |  |  |  |  |  |
| 6 |  | 52998224725 | teste@email.com | Acesso | Baixa | Nome vazio para teste |  |  |  |  |  |

## Observações

A planilha deve manter sempre a mesma estrutura de colunas para evitar falhas na automação.

O bot deve processar apenas registros onde as colunas de status ainda estão vazias ou marcadas como pendentes.
