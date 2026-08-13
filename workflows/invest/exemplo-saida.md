# Exemplo de Saída

## 1. Tabela Resumo

| História | Independent | Negotiable | Valuable | Estimable | Small | Testable |
|----------|-------------|------------|----------|-----------|-------|----------|
| Cotação de Seguro Auto | INFORMAÇÃO_INSUFICIENTE | INFORMAÇÃO_INSUFICIENTE | OK | PARCIAL | PARCIAL | PARCIAL |

## 2. Tabela de Justificativas

| Critério | Status | Evidência explícita | Justificativa |
|----------|--------|--------------------|---------------|
| Independent | INFORMAÇÃO_INSUFICIENTE | A história e os critérios de aceite não descrevem dependências com outras histórias ou funcionalidades. | Não existem evidências suficientes para avaliar se a história pode ser desenvolvida e entregue de forma independente. |
| Negotiable | INFORMAÇÃO_INSUFICIENTE | O conteúdo apresenta a necessidade e critérios de aceite, mas não informa quais elementos permanecem abertos à negociação. | Não existem evidências suficientes para avaliar objetivamente o caráter negociável da história. |
| Valuable | OK | “Para comparar coberturas e valores antes de contratar.” | O benefício esperado para o cliente está explicitamente declarado na história. |
| Estimable | PARCIAL | Os critérios informam os dados obrigatórios, a exibição das opções, o valor anual e a seleção para contratação. | Há descrição do fluxo principal, mas não estão explícitas as regras de validação dos dados nem as condições para determinar as opções de cobertura. |
| Small | PARCIAL | A história descreve informar dados, validar campos, apresentar opções e selecionar uma cotação. | Existe um escopo funcional delimitado, porém a ausência de detalhes sobre regras e integrações não permite confirmar objetivamente se o trabalho possui tamanho adequado. |
| Testable | PARCIAL | Os critérios permitem verificar campos obrigatórios, apresentação de coberturas, valor anual e seleção da opção. | Parte do comportamento esperado é verificável, mas não estão definidos os resultados esperados das validações nem as regras para apresentação das opções. |

## 3. JSON

```json
{
  "story": "Cotação de Seguro Auto",
  "invest": {
    "independent": "INFORMAÇÃO_INSUFICIENTE",
    "negotiable": "INFORMAÇÃO_INSUFICIENTE",
    "valuable": "OK",
    "estimable": "PARCIAL",
    "small": "PARCIAL",
    "testable": "PARCIAL"
  }
}
```
