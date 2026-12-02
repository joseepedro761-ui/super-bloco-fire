# Super Bloco Fire 2

Segundo jogo da série: conta, loja, amigos, skins em 3D que giram ao arrastar, 9 mapas e partida online.

## Como jogar
1. Crie uma conta com nome de jogador, e-mail e senha.
2. Para partida com amigos: no menu, clique em **Online**, crie uma sala e mande o código.
3. Quem criou a sala é o host: escolhe o modo (1v1 a 20v20) e o mapa, e clica em **Começar partida**.

## Supabase
O jogo usa um projeto do Supabase (região São Paulo) para contas, inventário, loja, amizades e a sala online (Realtime).
A chave no código é a chave pública (publishable); as regras de acesso (RLS) protegem os dados.
Se o cadastro não entrar na hora, desligue a confirmação de e-mail em Authentication no painel do Supabase.

## Limitações do modo online
- Não há servidor de jogo: quem é host comanda a partida no próprio navegador, e um jogador pode, em tese, trapacear.
- Partidas grandes (muitos jogadores) enviam muitas mensagens e podem ficar pesadas.
- Mecânicas novas ainda não estão prontas.
