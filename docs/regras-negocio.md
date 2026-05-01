# Regras de Negócio e Validação

Este documento descreve as regras utilizadas pelo bot RPA para validar as solicitações antes do cadastro no sistema web.

## Objetivo das Regras

Garantir que apenas solicitações com dados mínimos válidos sejam cadastradas no sistema.

Registros inválidos não devem ser cadastrados. Eles devem ser marcados na planilha com o status de validação e o motivo do erro.

## Campos Obrigatórios

Os seguintes campos são obrigatórios:

- ID
- Nome
- CPF
- Email
- TipoSolicitacao
- Prioridade
- Descricao

Caso algum desses campos esteja vazio, o registro deve ser marcado como inválido.

## Regra 1: Nome

O campo `Nome` deve estar preenchido.

### Exemplo válido

```text
João Silva
```

### Exemplo inválido

```text

```

### Resultado esperado

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = Nome obrigatório
```

## Regra 2: CPF

O campo `CPF` deve conter 11 dígitos numéricos.

Nesta primeira versão do projeto, a validação será simples, verificando apenas se o campo possui 11 números.

### Exemplo válido

```text
52998224725
```

### Exemplos inválidos

```text
123
abc12345678
529.982.247-25
```

### Resultado esperado

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = CPF inválido
```

## Regra 3: Email

O campo `Email` deve possuir formato básico válido.

A validação inicial considera que o e-mail precisa conter `@` e `.`.

### Exemplo válido

```text
usuario@email.com
```

### Exemplos inválidos

```text
usuario.email.com
usuario@email
usuario@
```

### Resultado esperado

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = Email inválido
```

## Regra 4: Tipo de Solicitação

O campo `TipoSolicitacao` deve estar dentro da lista de tipos permitidos.

### Tipos permitidos

- Acesso
- Cadastro
- Financeiro
- Suporte
- Compras
- RH

### Exemplo válido

```text
Suporte
```

### Exemplo inválido

```text
Jurídico
```

### Resultado esperado

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = Tipo de solicitação inválido
```

## Regra 5: Prioridade

O campo `Prioridade` deve estar dentro da lista de prioridades permitidas.

### Prioridades permitidas

- Baixa
- Média
- Alta
- Crítica

### Exemplo válido

```text
Alta
```

### Exemplo inválido

```text
Urgente
```

### Resultado esperado

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = Prioridade inválida
```

## Regra 6: Descrição

O campo `Descricao` deve estar preenchido.

### Exemplo válido

```text
Solicitação de acesso ao sistema interno.
```

### Exemplo inválido

```text

```

### Resultado esperado

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
MensagemErro = Descrição obrigatória
```

## Comportamento para Registro Válido

Quando o registro passar por todas as validações, o bot deve marcar:

```text
StatusValidacao = Válido
StatusCadastro = Pendente cadastro
MensagemErro = -
```

Depois do cadastro no sistema web, o bot deve atualizar:

```text
StatusCadastro = Cadastrado
Protocolo = código retornado pelo sistema
DataExecucao = data e hora do processamento
```

## Comportamento para Registro Inválido

Quando o registro for inválido, o bot não deve acessar o sistema web para cadastrar a solicitação.

O bot deve apenas atualizar a planilha com:

```text
StatusValidacao = Inválido
StatusCadastro = Não cadastrado
Protocolo = -
MensagemErro = motivo da falha
DataExecucao = data e hora do processamento
```

## Ordem de Validação

O bot deve validar os campos na seguinte ordem:

1. ID
2. Nome
3. CPF
4. Email
5. TipoSolicitacao
6. Prioridade
7. Descricao

Caso encontre erro em algum campo, o bot pode registrar a primeira falha encontrada e seguir para a próxima linha.

Em uma versão futura, o bot poderá acumular todos os erros encontrados em uma única mensagem.

## Exemplos de Mensagens de Erro

| Situação | MensagemErro |
|---|---|
| Nome vazio | Nome obrigatório |
| CPF vazio | CPF obrigatório |
| CPF com menos de 11 dígitos | CPF inválido |
| Email sem @ | Email inválido |
| Tipo não permitido | Tipo de solicitação inválido |
| Prioridade não permitida | Prioridade inválida |
| Descrição vazia | Descrição obrigatória |

## Status Possíveis

### StatusValidacao

| Status | Significado |
|---|---|
| Válido | Registro passou nas regras de validação |
| Inválido | Registro possui erro de preenchimento |

### StatusCadastro

| Status | Significado |
|---|---|
| Pendente cadastro | Registro válido, mas ainda não cadastrado |
| Cadastrado | Registro cadastrado com sucesso |
| Não cadastrado | Registro inválido ou não enviado ao sistema |
| Falha no cadastro | Houve erro durante o cadastro no sistema web |

## Observações

As regras foram mantidas simples para facilitar a implementação inicial no Automation Anywhere.

Em uma versão futura, o projeto pode evoluir para:

- validação real de CPF com cálculo dos dígitos verificadores;
- validação de e-mail com expressão regular;
- leitura de regras a partir de uma aba de configuração;
- integração com banco de dados;
- geração automática de relatório consolidado;
- envio de e-mail com o resumo final da execução.
