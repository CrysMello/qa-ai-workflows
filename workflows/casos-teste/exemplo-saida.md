# Exemplo de Saída

| ID | Descrição | Pré-condição | Dado | Quando | E | Então |
|----|-----------|--------------|------|--------|---|-------|
| CT-01 | Login com credenciais válidas | Usuário possui conta ativa cadastrada | que o usuário está na tela de login | ele informa e-mail e senha válidos e clica em "Entrar" | | o sistema deve autenticar o usuário e redirecionar para a home |
| CT-02 | Login com e-mail em formato inválido | Usuário está na tela de login | que o usuário informou um e-mail em formato inválido | ele clica em "Entrar" | | o sistema deve exibir a mensagem "e-mail inválido" e não deve autenticar o usuário |
| CT-03 | Login com campo obrigatório em branco | Usuário está na tela de login | que o usuário deixou o campo senha em branco | ele clica em "Entrar" | | o sistema deve exibir a mensagem "campo obrigatório" e não deve autenticar o usuário |
| CT-04 | Bloqueio após tentativas inválidas consecutivas | Usuário possui conta ativa cadastrada | que o usuário informou a senha incorreta 4 vezes seguidas | ele tenta logar pela 5ª vez com senha incorreta | o sistema deve bloquear a conta | deve exibir mensagem informando o bloqueio e não deve autenticar o usuário |

### Premissas Assumidas

- Não foi informado o tempo de duração do bloqueio da conta; assumido que é liberado apenas por ação manual (ex.: suporte ou "esqueci minha senha").
