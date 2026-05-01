# Design do Main Bot

Este documento descreve o funcionamento planejado do bot principal no Automation Anywhere.

## Objetivo do Main Bot

O `Main_Bot` será responsável por orquestrar todo o processo de automação.

Ele controla a execução geral, acessa a planilha, percorre as solicitações, chama as regras de validação, realiza o cadastro web e atualiza os resultados.

## Estrutura Geral

```text
Main_Bot
│
├── 1. Inicializar variáveis
├── 2. Abrir Excel Web
├── 3. Abrir planilha de solicitações
├── 4. Percorrer registros
├── 5. Validar dados
├── 6. Processar registros inválidos
├── 7. Cadastrar registros válidos
├── 8. Capturar protocolo
├── 9. Atualizar planilha
├── 10. Salvar evidências
├── 11. Gerar resumo
└── 12. Finalizar execução
```

## 1. Inicializar Variáveis

O bot começa definindo as variáveis principais:

```text
vUrlExcelWeb
vUrlSistemaCadastro
vLinhaInicial
vLinhaAtual
vTotalProcessados
vTotalValidos
vTotalInvalidos
vTotalCadastros
vTotalFalhas
vDataInicio
```

Também define os valores padrão para status e mensagens.

## 2. Abrir Excel Web

O bot abre o navegador e acessa o link da planilha no Excel Web.

A automação deve aguardar a planilha carregar completamente antes de iniciar a leitura.

## 3. Abrir Aba Correta

O bot deve garantir que está na aba correta da planilha, chamada:

```text
Solicitações
```

## 4. Percorrer Registros

O bot começa na linha 2, considerando que a linha 1 contém os cabeçalhos.

Para cada linha, o bot lê os campos:

```text
ID
Nome
CPF
Email
TipoSolicitacao
Prioridade
Descricao
StatusValidacao
StatusCadastro
```

O bot deve processar apenas linhas pendentes.

## 5. Validar Dados

Para cada solicitação, o bot executa as regras de validação:

- nome preenchido;
- CPF com 11 dígitos;
- e-mail contendo `@` e `.`;
- tipo de solicitação permitido;
- prioridade permitida;
- descrição preenchida.

Se qualquer regra falhar, o bot marca o registro como inválido.

## 6. Processar Registro Inválido

Quando o registro for inválido, o bot atualiza a planilha com:

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
Protocolo = -
MensagemErro = motivo da falha
DataExecucao = data e hora atual
```

Também incrementa o contador:

```text
vTotalInvalidos = vTotalInvalidos + 1
```

## 7. Cadastrar Registro Válido

Quando o registro for válido, o bot acessa o sistema web de cadastro.

O bot preenche o formulário com os dados da solicitação e envia o cadastro.

Campos preenchidos:

- Nome
- CPF
- Email
- Tipo de Solicitação
- Prioridade
- Descrição

## 8. Capturar Protocolo

Após o envio do formulário, o sistema retorna um protocolo.

O bot captura esse protocolo e armazena na variável:

```text
vProtocolo
```

## 9. Atualizar Planilha

Para registros válidos cadastrados com sucesso, o bot atualiza:

```text
StatusValidacao = Válido
StatusCadastro = Cadastrado
Protocolo = vProtocolo
MensagemErro = -
DataExecucao = data e hora atual
```

Também incrementa os contadores:

```text
vTotalValidos = vTotalValidos + 1
vTotalCadastros = vTotalCadastros + 1
```

## 10. Salvar Evidências

O bot salva screenshots em momentos importantes da execução:

- planilha aberta;
- formulário preenchido;
- protocolo gerado;
- planilha atualizada;
- tela de erro, caso ocorra.

As evidências devem ser armazenadas na pasta:

```text
evidencias/screenshots/
```

## 11. Gerar Resumo

Ao final do processamento, o bot gera um resumo da execução.

Resumo esperado:

```text
Total processados: X
Total válidos: X
Total inválidos: X
Total cadastrados: X
Total com falha: X
Início: data/hora
Fim: data/hora
```

## 12. Finalizar Execução

O bot finaliza o processo após:

- atualizar todos os registros;
- salvar evidências;
- gerar resumo;
- registrar possíveis falhas;
- fechar ou manter o navegador conforme configuração.

## Packages Planejados no Automation Anywhere

| Package | Uso |
|---|---|
| Browser | Abrir Excel Web e sistema de cadastro |
| Recorder | Capturar elementos da tela e preencher campos |
| String | Validar CPF, email e campos de texto |
| If/Else | Aplicar regras de decisão |
| Loop | Percorrer as linhas da planilha |
| Date Time | Registrar data e hora de execução |
| File/Folder | Organizar evidências |
| Log to File | Registrar histórico da execução |
| Email | Enviar resumo final, em versão futura |
| Error Handler | Tratar falhas durante a automação |

## Observações Técnicas

Como o projeto utiliza Excel Web, o bot depende da estabilidade da interface web.

Para reduzir falhas, recomenda-se:

- usar zoom do navegador em 100%;
- manter a estrutura da planilha fixa;
- evitar alterar nomes de colunas;
- aguardar carregamento das páginas;
- salvar prints em caso de erro;
- usar mensagens claras de status.
