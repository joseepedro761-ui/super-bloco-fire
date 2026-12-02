# Super Bloco Fire 2

Segundo jogo da série: conta, loja, amigos, skins em 3D que giram ao arrastar, 9 mapas e partida online.

## Como jogar
1. Digite seu e-mail e clique em Enviar código. Digite os 6 números que chegarem e clique em Entrar. Sem senha.
   Na primeira vez, escolha também o nome de jogador.
2. Para partida com amigos: no menu, clique em **Online**, crie uma sala e mande o código.
3. Quem criou a sala é o host: escolhe o modo (1v1 a 20v20) e o mapa, e clica em **Começar partida**.

## Supabase
O jogo usa um projeto do Supabase (região São Paulo) para contas, inventário, loja, amizades e a sala online (Realtime).
A chave no código é a chave pública (publishable); as regras de acesso (RLS) protegem os dados.
O login é por código de e-mail: no modelo "Magic Link" (Authentication > Email Templates) o e-mail precisa mostrar {{ .Token }}, que é o código de 6 números.

## Limitações do modo online
- Os e-mails usam o envio padrão do Supabase, que tem limite de envios por hora.
- Não há servidor de jogo: quem é host comanda a partida no próprio navegador, e um jogador pode, em tese, trapacear.
- Partidas grandes (muitos jogadores) enviam muitas mensagens e podem ficar pesadas.
- Mecânicas novas ainda não estão prontas.
