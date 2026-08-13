# Exemplo de Saída

```gherkin
Feature: Cotação de Seguro Auto

Como cliente
Quero solicitar uma cotação de seguro auto
Para comparar opções de cobertura antes da contratação.

Background:
  Given que o cliente acessou a tela de cotação

Scenario: Gerar cotação com sucesso
  Given que o cliente informou CPF, placa, CEP e data de nascimento válidos
  When solicitar a cotação
  Then o sistema deve consultar os dados do veículo
  And calcular as opções disponíveis
  And apresentar seguradora, cobertura, valor mensal e valor anual

Scenario: CPF inválido
  Given que o cliente informou um CPF inválido
  When solicitar a cotação
  Then o sistema deve informar que o CPF é inválido
  And não deve gerar a cotação
```
