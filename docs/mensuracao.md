# Mensuração

Este repositório é estruturado para aumentar velocidade e consistência em atividades de QA, especialmente quando o trabalho é repetitivo ou exige padronização. A medição aqui pode ser feita em termos de tempo, padronização e qualidade da saída.

## Indicadores principais

### 1. Tempo de geração do artefato

Um prompt bem estruturado reduz o tempo necessário para transformar um contexto bruto em um artefato pronto para revisão.

Exemplo observado no workflow de bug report:

- tempo usando o prompt: 4 minutos;
- tempo manual no caso: 10 minutos.

### 2. Consistência de formato

Ao usar modelos padronizados, a equipe tende a produzir respostas com a mesma estrutura, o que ajuda em revisão, rastreio e integração com processos de QA.

### 3. Redução de retrabalho

Quando a saída já vem em formato útil, o time consegue:

- revisar menos texto sem estrutura;
- identificar lacunas mais rapidamente;
- centralizar a informação em um padrão único.

## Fórmula simples de ganho

Para comparar tempo manual e tempo assistido por IA:

```text
ganho = tempo manual - tempo com prompt
redução percentual = ((tempo manual - tempo com prompt) / tempo manual) * 100
```

No caso do bug report:

```text
ganho = 10 - 4 = 6 minutos
redução percentual = (6 / 10) * 100 = 60%
```

Isso indica que o uso do prompt pode reduzir em torno de 60% o tempo de produção do artefato, dependendo do contexto.

## Avaliação qualitativa

Além do tempo, a medição também pode considerar:

- clareza da documentação;
- facilidade de revisão;
- cobertura de campos esperados;
- menor risco de informações perdidas;
- padronização entre tarefas de QA.

## Como usar essa métrica no projeto

O objetivo não é substituir a análise humana, mas sim:

- acelerar a criação de artefatos de QA;
- padronizar a linguagem e o formato;
- dar mais tempo para validação de risco e qualidade efetiva.

## Conclusão

O valor do repositório está em combinar velocidade, consistência e padronização. A medição mais direta é o tempo economizado, mas a maior vantagem está na redução de ambiguidades e no aumento da qualidade das entregas de QA.
