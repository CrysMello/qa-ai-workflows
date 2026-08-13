# Exemplo de Saída

# 1. Resumo do Requisito

A funcionalidade permite ao cliente obter uma cotação de seguro auto a partir dos dados pessoais e do veículo.

# 2. Avaliação da Qualidade

| Dimensão | Status | Observação |
|----------|--------|------------|
| Critérios de aceite | Claro | Fluxo principal descrito |
| Regras de negócio | Parcialmente claro | Critérios de cálculo não definidos |
| Cenários de erro | Não especificado | Não trata falhas de consulta |
| Permissões | Não especificado | Não informa necessidade de autenticação |
| Casos de borda | Não especificado | Não trata veículo inexistente |
| Integrações | Parcialmente claro | Serviço externo não informado |

# 3. Gaps e Ambiguidades

## Gap 1

**Trecho**

> O sistema deve calcular as opções de seguro disponíveis.

**Problema**

Não informa as regras de cálculo.

**Risco**

Implementações divergentes.

## Gap 2

**Trecho**

> O sistema deve consultar os dados do veículo.

**Problema**

Não informa o comportamento quando a consulta falhar.

**Risco**

Não permite definir cenários negativos.

# 4. Perguntas para Validação

## Regra de Negócio

 Quais fatores influenciam o cálculo da cotação?

 Existe prazo de validade para a cotação?

## Integrações

 Qual serviço consulta os dados do veículo?

## Casos de Erro

 O que deve acontecer quando a placa não for encontrada?

# 5. Conclusão

Requisito utilizável, porém necessita refinamento antes do desenvolvimento.
