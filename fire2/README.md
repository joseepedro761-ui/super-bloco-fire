# Super Bloco Fire 2

Segundo jogo da série: conta, loja, amigos, skins em 3D que giram ao arrastar, 9 mapas e partida online.

## Como jogar
1. Escolha seu nome de jogador e clique em Entrar. Sem senha: a conta fica salva neste aparelho.
2. Para partida com amigos: no menu, clique em **Online**, crie uma sala e mande o código.
3. Quem criou a sala é o host: escolhe o modo (1v1 a 20v20) e o mapa, e clica em **Começar partida**.

## Supabase
O jogo usa um projeto do Supabase (região São Paulo) para contas, inventário, loja, amizades e a sala online (Realtime).
A chave no código é a chave pública (publishable); as regras de acesso (RLS) protegem os dados.
Para entrar sem senha, ligue o login anônimo (Allow anonymous sign-ins) em Authentication > Sign In / Providers no painel do Supabase.

## Limitações do modo online
- Conta sem senha: se trocar de aparelho ou limpar o navegador, a conta não volta.
- Não há servidor de jogo: quem é host comanda a partida no próprio navegador, e um jogador pode, em tese, trapacear.
- Partidas grandes (muitos jogadores) enviam muitas mensagens e podem ficar pesadas.
- Mecânicas novas ainda não estão prontas.
