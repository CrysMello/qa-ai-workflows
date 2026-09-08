# Exemplo de Saída

### Título

[Cadastro de clientes] Falha ao salvar cliente com carregamento infinito

### Ambiente

- Navegador: Chrome 126
- Dispositivo: Desktop
- Sistema operacional: Windows 11
- Ambiente: Produção
- Versão da aplicação: 2.4.1
- Usuário: administrador
- Informações ausentes: não informado — confirmar se o problema acontece em outros perfis e se há erro no backend

### Passos para Reproduzir

1. Acessar a tela de cadastro de clientes.
2. Preencher todos os campos obrigatórios com dados válidos.
3. Clicar em "Salvar".
4. Observar que a tela fica em carregamento.
5. Esperar alguns segundos.
6. Verificar que a mensagem de erro genérica é exibida.

### Resultado Esperado

O sistema deve salvar o cliente corretamente e exibir mensagem de sucesso ou retorno da operação concluída.

### Resultado Obtido

A tela permanece em estado de carregamento e, em seguida, mostra uma mensagem genérica de erro. Em alguns casos, o cadastro salva corretamente e em outros não.

### Evidências

- Captura de tela da tela de carregamento;
- Log de erro do backend;
- Vídeo do fluxo de cadastro;
- Print da mensagem exibida ao usuário.

### Severidade Sugerida

Alta.

Justificativa: a funcionalidade principal de cadastro está indisponível para o usuário, impactando diretamente o fluxo principal de negócio e podendo gerar inconsistência de dados.

### Observações

- Confirmar se o problema ocorre em outros navegadores ou dispositivos.
- Verificar se a falha depende do perfil do usuário.
- Confirmar se há registro duplicado ou inconsistência no banco ao salvar.
- Validar se o erro acontece em todos os cadastros ou apenas em alguns casos específicos.
