# Exemplo de Saída

## Título

[Cotação de Seguro Auto] Opções de seguro não são apresentadas após solicitar o cálculo

## Ambiente

- Navegador: não informado — confirmar
- Dispositivo: não informado — confirmar
- Versão do sistema: não informado — confirmar
- Ambiente: não informado — confirmar
- Usuário/perfil: cliente
- Dados utilizados: CPF, placa e CEP de pernoite — valores não informados, confirmar

## Passos para Reproduzir

1. Acessar a tela de cotação de seguro auto.
2. Informar o CPF.
3. Informar a placa do veículo.
4. Informar o CEP de pernoite.
5. Acionar o botão para calcular a cotação.
6. Aguardar o processamento.

## Resultado Esperado

O sistema deve apresentar as opções de cobertura e os respectivos valores para que o cliente possa continuar a contratação.

## Resultado Obtido

O sistema permanece em carregamento por alguns segundos e retorna para a mesma tela, sem apresentar opções de seguro e sem exibir mensagem de erro.

## Evidências

Anexar, quando disponíveis:

- captura de tela da página após o processamento;
- vídeo da execução;
- logs da requisição de cálculo da cotação;
- registros do console do navegador.

## Severidade Sugerida

**Alta**

O problema impede a conclusão do fluxo principal de cotação, pois o cliente não consegue visualizar as opções de seguro nem continuar a contratação.

A prioridade de negócio não foi definida.

## Observações

Confirmar com quem reportou:

- navegador e versão;
- dispositivo utilizado;
- ambiente;
- versão do sistema;
- valores informados nos campos;
- data e horário da ocorrência;
- recorrência do problema;
- existência de mensagens no console ou falhas de rede.
