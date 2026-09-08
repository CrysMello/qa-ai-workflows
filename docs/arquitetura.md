# Arquitetura

Este repositório organiza prompts de IA para apoiar atividades de QA e análise de requisitos. A arquitetura é simples e orientada por workflow: cada pasta em `workflows/` representa um caso de uso específico, com instruções, contexto de entrada e exemplos de saída.

## Visão geral

O projeto segue um modelo de documentação por tarefas de QA, em que cada workflow responde a uma necessidade concreta:

- análise de requisitos;
- geração de cenários de teste de API;
- documentação de bugs;
- desenho de casos de teste e cenários em Gherkin;
- avaliação de histórias com INVEST.

Com isso, o repositório funciona como uma biblioteca de prompts reutilizáveis, em vez de um sistema de código executável.

## Estrutura principal

```text
qa-ai-workflows/
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── arquitetura.md
│   ├── como-funciona.md
│   └── mensuracao.md
├── workflows/
│   ├── analise-requisitos/
│   ├── api-test-scenario-generator/
│   ├── bug-report/
│   ├── casos-teste/
│   └── invest/
└── assets/
```

## Padrão de cada workflow

Cada diretório de workflow normalmente contém:

- um arquivo de instrução (`prompt.md`, `chatmode.md` ou similar);
- um exemplo de entrada para validar o prompt;
- um exemplo de saída para servir como referência.

Esse padrão reduz a ambiguidade e mantém o fluxo de uso consistente em todos os diretórios.

## Fluxo de funcionamento

1. O usuário identifica a etapa do QA em que está trabalhando.
2. Escolhe o workflow mais adequado.
3. Copia o prompt para o GitHub Copilot Chat ou ferramenta equivalente.
4. Fornece os dados reais do projeto ou do caso de uso.
5. Avalia se a resposta gerada está alinhada ao contexto e ao padrão esperado.
6. Ajusta o resultado manualmente quando houver regra de negócio, risco ou exceção específica.

## Relação entre workflows

Os prompts podem ser usados isoladamente, mas a arquitetura favorece encadeamento de etapas:

```text
requisito
	↓
analise-requisitos
	↓
casos-teste / invest
	↓
teste e validação
	↓
bug-report
```

Esse encadeamento ajuda a transformar uma ideia inicial em requisito estruturado, cenário validado e relatório de defeito consistente.

## Objetivo do projeto

A arquitetura do repositório busca padronizar a geração de artefatos de QA com IA, mantendo:

- consistência de formato;
- reutilização entre projetos;
- velocidade na criação de artefatos;
- maior clareza na comunicação entre QA, desenvolvimento e negócio.

> Em resumo, o repositório é um conjunto de prompts organizados por intenção de uso, e não uma aplicação de software tradicional.
