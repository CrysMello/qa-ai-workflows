# QA AI Workflows

Coleção de prompts e chat modes para apoiar análise de requisitos, desenho de testes, geração de cenários e documentação de defeitos em QA.

## Como usar

1. Abra a pasta `workflows/`.
2. Escolha o workflow que corresponde ao problema real: requisito, API, defeito, caso de teste/cenário BDD ou avaliação de história.
3. Copie o arquivo de instrução do workflow (`prompt.md`, `chatmode.md` ou variação equivalente) e cole na ferramenta de IA junto com o material real do projeto.
4. Compare a resposta gerada com o arquivo de exemplo de saída do mesmo diretório.
5. Revise o resultado com base no contexto do projeto, na regra de negócio e no que for exigido por quem testa.

## Estrutura das pastas

Cada workflow do repositório segue o mesmo padrão geral:

- arquivo de prompt/instrução: define o objetivo, a entrada esperada e o formato de saída;
- exemplo de entrada: material real ou sintético usado para testar o prompt;
- exemplo de saída: referência do formato final que a IA deve produzir.

No repositório atual, o nome do arquivo pode variar: `prompt.md`, `prompt(2).md`, `chatmode.md` e similares. A intenção é a mesma em todos os diretórios.

## Workflows disponíveis

- `analise-requisitos`: recebe uma história de usuário, requisito funcional ou documento de negócio e produz análise crítica, gaps, riscos e perguntas de validação.
- `api-test-scenario-generator`: recebe documentação de API ou contrato de endpoint e gera cenários de teste em formato de tabela, incluindo casos válidos, negativos e de contrato.
- `bug-report`: recebe uma descrição informal de defeito e transforma em um relatório estruturado com passos, resultado esperado, resultado obtido, evidências e severidade sugerida.
- `casos-teste`: recebe uma história de usuário, requisito ou critérios de aceite e gera casos de teste em tabela, com ID, descrição, pré-condição e passos em Gherkin (dado/quando/e/então).
- `invest`: recebe uma história de usuário e critérios de aceite e avalia os seis critérios da metodologia INVEST em tabela + justificativas + JSON.

## Ordem sugerida de uso

```text
material de negócio / requisito
      ↓
analise-requisitos      → identifica gaps, ambiguidades e perguntas
      ↓
casos-teste             → transforma o requisito em casos de teste / cenários Gherkin
      ↓
invest                  → avalia a qualidade da história antes de desenvolvimento

api-test-scenario-generator → roda em paralelo quando a entrada é contrato de API
bug-report                 → se aplica no momento de execução/reporte de defeitos
```

Os prompts funcionam isolados, mas rendem mais quando usados como parte do ciclo de QA: primeiro entender e validar o requisito, depois desenhar testes, e, em seguida, registrar defeitos observados.

## Limitações

- As saídas são rascunhos e exigem revisão de quem entende o produto e o risco do negócio.
- Os prompts não acessam sistemas, logs ou ferramentas automaticamente; o material real precisa ser fornecido manualmente.
- Quando a informação não está no documento, o workflow pode sinalizar ausência de dados ou assumir premissas; isso precisa ser validado antes de uso em produção.
- O repositório oferece modelos úteis para distintos estágios do QA, mas não substitui critérios de negócio, testes manuais nem validação técnica do time.


