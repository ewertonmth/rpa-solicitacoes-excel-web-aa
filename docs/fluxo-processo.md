# Fluxo do Processo RPA

Este documento descreve o fluxo do processo automatizado pelo bot RPA de cadastro e validação de solicitações.

## Visão Geral

O processo simula uma rotina corporativa em que solicitações são recebidas em uma planilha online, validadas e cadastradas em um sistema web.

O bot acessa a planilha no Excel Web, lê cada solicitação, valida os dados, cadastra os registros válidos e atualiza o resultado do processamento.

## Fluxo Geral do Bot

```text
[Início]
   ↓
[Abrir navegador]
   ↓
[Acessar Excel Web]
   ↓
[Abrir planilha de solicitações]
   ↓
[Ler primeira solicitação pendente]
   ↓
[Validar dados]
   ↓
[Registro válido?]
   ↓ Sim                          ↓ Não
[Acessar sistema web]       [Atualizar planilha com erro]
   ↓                              ↓
[Preencher formulário]      [Registrar status inválido]
   ↓                              ↓
[Enviar cadastro]           [Salvar evidência]
   ↓
[Capturar protocolo]
   ↓
[Atualizar planilha]
   ↓
[Salvar evidência]
   ↓
[Próxima solicitação]
   ↓
[Existem mais registros?]
   ↓ Sim
[Repetir processo]
   ↓ Não
[Gerar resumo da execução]
   ↓
[Finalizar]
```

## Etapas Detalhadas

## 1. Início da Execução

O bot inicia o processo e prepara as variáveis principais, como:

- link da planilha no Excel Web;
- link do sistema web de cadastro;
- contadores de execução;
- data e hora inicial;
- status padrão de processamento.

## 2. Acesso ao Excel Web

O bot abre o navegador e acessa o Excel Web.

Em seguida, abre a planilha de solicitações na aba correta.

A planilha deve possuir estrutura fixa para evitar erros durante a automação.

## 3. Leitura dos Registros

O bot percorre as linhas da planilha e identifica os registros pendentes.

Um registro é considerado pendente quando as colunas de status ainda estão vazias.

## 4. Validação dos Dados

Para cada linha, o bot valida:

- nome;
- CPF;
- e-mail;
- tipo de solicitação;
- prioridade;
- descrição.

Se algum campo estiver inválido, o bot não realiza o cadastro no sistema web.

## 5. Tratamento de Registro Inválido

Quando o registro for inválido, o bot atualiza a planilha com:

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = motivo da falha
DataExecucao = data e hora atual
```

Depois disso, o bot segue para a próxima linha.

## 6. Cadastro de Registro Válido

Quando o registro for válido, o bot acessa o sistema web de cadastro e preenche os campos do formulário.

Campos preenchidos:

- nome;
- CPF;
- e-mail;
- tipo de solicitação;
- prioridade;
- descrição.

Após preencher, o bot envia o formulário.

## 7. Captura de Protocolo

Após o envio do cadastro, o sistema retorna um protocolo.

O bot captura esse protocolo e utiliza essa informação para atualizar a planilha.

## 8. Atualização da Planilha

Para registros cadastrados com sucesso, o bot atualiza:

```text
StatusValidacao = Válido
StatusCadastro = Cadastrado
Protocolo = código retornado pelo sistema
MensagemErro = -
DataExecucao = data e hora atual
```

## 9. Salvamento de Evidências

Durante a execução, o bot salva screenshots para comprovar o processamento.

As evidências podem incluir:

- tela da planilha antes do processamento;
- tela do formulário preenchido;
- tela com protocolo gerado;
- tela da planilha atualizada;
- tela de erro, caso ocorra falha.

## 10. Resumo da Execução

Ao final do processo, o bot gera um resumo com:

- total de registros processados;
- total de registros válidos;
- total de registros inválidos;
- total de cadastros realizados;
- total de falhas;
- data e hora de início;
- data e hora de fim.

## Resultado Esperado

Ao final da execução, a planilha estará atualizada com o resultado de cada solicitação.

O processo terá rastreabilidade por meio de status, mensagens de erro, protocolos e evidências.
