# Exemplo de Saída

| ID | Cenário | Método/Endpoint | Payload/Params | Resultado Esperado (status + corpo) | Prioridade |
|---|---|---|---|---|---|
| API-001 | Criar cotação com dados válidos | POST /api/v1/quotes | CPF, placa e CEP válidos | 201 Created e objeto da cotação | Alta |
| API-002 | CPF obrigatório | POST /api/v1/quotes | CPF ausente | 400 Bad Request | Alta |
| API-003 | Placa inválida | POST /api/v1/quotes | Placa inválida | 422 Unprocessable Entity | Média |
| API-004 | Token ausente | POST /api/v1/quotes | Sem Authorization | 401 Unauthorized | Alta |
| API-005 | Validar contrato OpenAPI | POST /api/v1/quotes | Dados válidos | Schema conforme contrato OpenAPI | Alta |

## Premissas

- O contrato não informa limites de tamanho dos campos.
- Não há descrição dos códigos de erro além do 201.
