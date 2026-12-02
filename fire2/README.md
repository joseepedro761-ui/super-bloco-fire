# Super Bloco Fire 2

Segundo jogo da série: conta, loja, amigos, skins em 3D que giram ao arrastar, 9 mapas, pulo duplo, dash e partida online.

## Como jogar
1. Digite seu nome de jogador (de 3 a 16 letras, números ou _) e clique em Entrar. Sem e-mail e sem senha.
   Para trocar o nome depois, no menu clique em **Conta**.
2. Para jogar com amigos: no menu, clique em **Online**, crie uma sala e mande o código.
3. Quem criou a sala é o host: escolhe o modo (1v1 a 20v20) e o mapa, e clica em **Começar partida**.
4. Controles: WASD move, Espaço pula (e pula mais uma vez no ar), Q dá dash (recarga de 3 segundos). No celular, use os botões Pular e Dash.

## Supabase
O jogo usa um projeto do Supabase (região São Paulo) para contas, inventário, loja, amizades e a sala online (Realtime).
Para entrar só com o nome, no Supabase ative em Authentication (Sign In / Providers) a opção **Anonymous Sign-Ins**.
A chave no código é a chave pública (publishable); as regras de acesso (RLS) protegem os dados.

## Limitações
- Sem e-mail, a conta fica só neste aparelho: se sair ou limpar os dados do navegador, não dá para voltar a ela.
- Não há servidor de jogo: quem é host comanda a partida no próprio navegador, e um jogador pode, em tese, trapacear.
- Partidas grandes (muitos jogadores) enviam muitas mensagens e podem ficar pesadas.
- O equilíbrio do dash e do pulo duplo ainda não foi testado com jogadores de verdade.
