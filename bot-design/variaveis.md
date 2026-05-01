# Variáveis do Bot

Este documento lista as principais variáveis planejadas para implementação do bot no Automation Anywhere.

## Variáveis de Configuração

| Variável | Tipo | Descrição |
|---|---|---|
| vUrlExcelWeb | String | Link da planilha no Excel Web |
| vUrlSistemaCadastro | String | Link do sistema web de cadastro |
| vNomeAbaPlanilha | String | Nome da aba onde estão as solicitações |
| vLinhaInicial | Number | Primeira linha de dados da planilha |
| vLinhaAtual | Number | Linha atual processada pelo bot |
| vTotalLinhas | Number | Total estimado de linhas da planilha |
| vDataInicio | DateTime/String | Data e hora de início da execução |
| vDataFim | DateTime/String | Data e hora de fim da execução |

## Variáveis de Dados da Solicitação

| Variável | Tipo | Descrição |
|---|---|---|
| vID | String | Identificador da solicitação |
| vNome | String | Nome do solicitante |
| vCPF | String | CPF do solicitante |
| vEmail | String | E-mail do solicitante |
| vTipoSolicitacao | String | Tipo da solicitação |
| vPrioridade | String | Prioridade da solicitação |
| vDescricao | String | Descrição da solicitação |

## Variáveis de Status

| Variável | Tipo | Descrição |
|---|---|---|
| vStatusValidacao | String | Resultado da validação do registro |
| vStatusCadastro | String | Resultado do cadastro no sistema |
| vMensagemErro | String | Mensagem de erro ou motivo de invalidação |
| vProtocolo | String | Protocolo retornado pelo sistema |
| vDataExecucao | String | Data e hora do processamento da linha |

## Variáveis de Controle

| Variável | Tipo | Descrição |
|---|---|---|
| vRegistroValido | Boolean | Indica se o registro passou pelas validações |
| vContinuarProcessamento | Boolean | Controla se o bot deve continuar processando |
| vExisteProximaLinha | Boolean | Indica se ainda existem registros a processar |
| vTentativaAtual | Number | Número da tentativa atual em caso de erro |
| vMaxTentativas | Number | Quantidade máxima de tentativas permitidas |

## Contadores

| Variável | Tipo | Descrição |
|---|---|---|
| vTotalProcessados | Number | Total de registros processados |
| vTotalValidos | Number | Total de registros válidos |
| vTotalInvalidos | Number | Total de registros inválidos |
| vTotalCadastros | Number | Total de cadastros realizados com sucesso |
| vTotalFalhas | Number | Total de falhas durante o cadastro |

## Variáveis de Evidência

| Variável | Tipo | Descrição |
|---|---|---|
| vCaminhoEvidencias | String | Pasta onde os screenshots serão salvos |
| vNomeArquivoEvidencia | String | Nome do arquivo de evidência |
| vCaminhoEvidenciaAtual | String | Caminho completo da evidência atual |

## Valores Padrão

No início da execução, algumas variáveis devem receber valores padrão.

```text
vStatusValidacao = ""
vStatusCadastro = ""
vMensagemErro = ""
vProtocolo = "-"
vRegistroValido = True
vTotalProcessados = 0
vTotalValidos = 0
vTotalInvalidos = 0
vTotalCadastros = 0
vTotalFalhas = 0
vLinhaInicial = 2
```

## Observações

As variáveis foram nomeadas com o prefixo `v` para facilitar a identificação dentro do Automation Anywhere.

Esse padrão ajuda a diferenciar variáveis de textos fixos, campos da planilha e elementos da interface.
