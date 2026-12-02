# Super Bloco Fire 2

Segundo jogo da série: conta, loja, amigos, skins em 3D que giram ao arrastar, 9 mapas, pulo duplo, dash e partida online.

## Como jogar
1. Digite seu e-mail e clique em Entrar. Você recebe um link no e-mail: clique nele e pronto. Sem senha.
   Para escolher seu nome de jogador, no menu clique em **Conta**.
2. Para jogar com amigos: no menu, clique em **Online**, crie uma sala e mande o código.
3. Quem criou a sala é o host: escolhe o modo (1v1 a 20v20) e o mapa, e clica em **Começar partida**.
4. Controles: WASD move, Espaço pula (e pula mais uma vez no ar), Q dá dash (recarga de 3 segundos). No celular, use os botões Pular e Dash.

## Supabase
O jogo usa um projeto do Supabase (região São Paulo) para contas, inventário, loja, amizades e a sala online (Realtime).
A chave no código é a chave pública (publishable); as regras de acesso (RLS) protegem os dados.
Para o link de entrar funcionar, no Supabase: em Authentication > URL Configuration, inclua em Redirect URLs a página do jogo
(https://joseepedro761-ui.github.io/super-bloco-fire/fire2/), e o modelo "Magic Link" deve manter o link de confirmação ({{ .ConfirmationURL }}).

## Limitações
- Os e-mails usam o envio padrão do Supabase, que tem limite de envios por hora.
- Não há servidor de jogo: quem é host comanda a partida no próprio navegador, e um jogador pode, em tese, trapacear.
- Partidas grandes (muitos jogadores) enviam muitas mensagens e podem ficar pesadas.
- O equilíbrio do dash e do pulo duplo ainda não foi testado com jogadores de verdade.
