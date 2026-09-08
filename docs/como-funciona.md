# Como Funciona

Este repositório funciona como uma coleção de prompts de IA para apoiar rotinas de qualidade de software. A ideia central é simples: cada workflow define um objetivo e um formato de saída, permitindo que a IA transforme contexto bruto em artefatos úteis para QA.

## 1. Escolha o workflow adequado

O usuário entra na pasta [workflows](../workflows) e identifica qual etapa do processo ele precisa:

- análise de requisitos;
- cenário de teste de API;
- relatório de defeito;
- casos de teste e cenários BDD em Gherkin;
- avaliação de histórias com INVEST.

## 2. Copie o prompt

Cada diretório do workflow contém um arquivo de instrução, como `prompt.md` ou `chatmode.md`. Esse arquivo descreve:

- o objetivo do prompt;
- o tipo de entrada esperado;
- as regras de extração e análise;
- o formato final da resposta.

## 3. Forneça o contexto real

O prompt precisa receber informação concreta sobre o projeto, por exemplo:

- história de usuário;
- requisito funcional;
- documentação de API;
- descrição de defeito;
- critérios de aceite.

Sem contexto, a IA pode inventar premissas ou preencher lacunas sem confirmação.

## 4. A IA gera a resposta

Com o prompt e o material de entrada, a IA produz uma saída estruturada. A resposta costuma seguir um padrão específico de tema, seções e campos, como:

- título;
- ambiente;
- passos para reproduzir;
- resultado esperado;
- resultado obtido;
- severidade sugerida;
- observações.

## 5. Compare com o exemplo de saída

Cada diretório também inclui um exemplo de saída para servir de referência. Isso ajuda a validar se o formato e o nível de detalhe estão corretos antes da entrega final.

## 6. Revise antes de usar em produção

Os artefatos gerados por IA são úteis, mas não substituem a revisão humana. É importante verificar:

- se a informação está correta;
- se houve suposições indevidas;
- se faltam dados importantes;
- se a linguagem está clara para quem vai executar ou avaliar.

## 7. Fluxo recomendado

O uso mais eficiente acontece em sequência:

1. analisar requisitos;
2. transformar em casos de teste e cenários Gherkin;
3. avaliar a qualidade da história com INVEST;
4. gerar testes de API quando necessário;
5. registrar defeitos com bug report quando surgir problema.

## Resumo

O projeto funciona como um conjunto de roteiros de IA para QA: você escolhe a etapa, fornece o contexto certo e usa a saída como base para revisão, documentação e alinhamento do time.
