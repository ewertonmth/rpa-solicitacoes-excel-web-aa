# Bot RPA de Cadastro e Validação de Solicitações

Projeto de automação corporativa com foco em **Automation Anywhere**, **Excel Web** e processos empresariais.

O objetivo do projeto é simular um fluxo real de RPA onde solicitações recebidas em uma planilha online são lidas, validadas, cadastradas em um sistema web e atualizadas com status, protocolo e evidências.

## Objetivo

Desenvolver um bot RPA capaz de:

- acessar uma planilha no Excel Web;
- ler solicitações pendentes;
- validar campos obrigatórios;
- validar CPF, e-mail, tipo de solicitação e prioridade;
- cadastrar solicitações válidas em um sistema web;
- registrar solicitações inválidas com motivo do erro;
- capturar protocolo de cadastro;
- atualizar a planilha com o resultado do processamento;
- salvar evidências da execução;
- documentar o fluxo para implementação em Automation Anywhere.

## Contexto

Este projeto foi desenvolvido como portfólio para vaga de **RPA Júnior**, com foco em automação corporativa e ferramentas como:

- Automation Anywhere;
- Excel Web;
- Browser Automation;
- Recorder;
- validação de dados;
- logs e evidências;
- documentação técnica de processo.

## Ferramenta Principal

- Automation Anywhere Automation 360

## Aplicações Automatizadas

- Excel Web
- Sistema web de cadastro de solicitações

## Fluxo Geral

1. Iniciar execução do bot.
2. Abrir navegador.
3. Acessar o Excel Web.
4. Abrir a planilha de solicitações.
5. Ler registros pendentes.
6. Validar dados da solicitação.
7. Se inválido, atualizar a linha com erro.
8. Se válido, acessar sistema web de cadastro.
9. Preencher formulário.
10. Capturar protocolo.
11. Atualizar status na planilha.
12. Salvar evidência.
13. Repetir até finalizar os registros.
14. Gerar resumo da execução.
15. Finalizar processo.

## Estrutura do Repositório

```txt
rpa-solicitacoes-excel-web-aa/
│
├── docs/
│   ├── fluxo-processo.md
│   ├── regras-negocio.md
│   ├── mapeamento-automation-anywhere.md
│   ├── evidencias.md
│   └── roteiro-apresentacao.md
│
├── planilha-modelo/
│   └── estrutura-planilha.md
│
├── evidencias/
│   └── screenshots/
│
├── bot-design/
│   ├── main-bot.md
│   ├── variaveis.md
│   ├── validacoes.md
│   ├── tratamento-erros.md
│   └── email-resumo.md
│
├── support-app/
│   └── sistema-web-teste/
│
├── README.md
└── .gitignore

## Regras de Validação

O bot considera uma solicitação válida quando:

- o nome está preenchido;
- o CPF possui 11 dígitos numéricos;
- o e-mail possui formato básico válido;
- o tipo de solicitação está dentro da lista permitida;
- a prioridade está dentro da lista permitida;
- a descrição está preenchida.

Para detalhes completos, consulte [`docs/regras-negocio.md`](docs/regras-negocio.md).

## Tipos de Solicitação Permitidos

- Acesso
- Cadastro
- Financeiro
- Suporte
- Compras
- RH

## Prioridades Permitidas

- Baixa
- Média
- Alta
- Crítica

## Status do Projeto

Em desenvolvimento.

## Objetivo Profissional

Este projeto foi criado para demonstrar conhecimentos práticos em RPA, automação de processos, documentação técnica, validação de dados e automação web, servindo como base de portfólio para vagas de RPA Júnior.
