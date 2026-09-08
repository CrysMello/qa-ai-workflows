# Exemplo de Entrada

Ao acessar a tela de cadastro e preencher todos os campos com dados válidos, clicar em "Salvar" e confirmar a operação, a página fica em loading infinito e o sistema exibe uma mensagem genérica de erro. O problema apareceu em produção no navegador Chrome 126 e no usuário com perfil de administrador. O cliente disse que as vezes o registro não foi salvo, mas não sabe dizer se o problema acontece sempre.

## Contexto

- Módulo: Cadastro de clientes
- Ambiente: produção
- Navegador: Chrome 126
- Usuário: administrador
- Versão: 2.4.1

## Observação do reportador

"Não consegui finalizar a criação do cliente. Ele fica carregando e depois aparece um erro no backend. O registro as vezes salva, as vezes não."
