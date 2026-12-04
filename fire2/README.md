# Super Bloco Fire 2

Segundo jogo da série: conta, loja, inventário, amigos, skins em 3D que giram ao arrastar, 9 mapas, pulo duplo, dash e partida online.

## Como jogar
1. Digite seu nome de jogador (de 3 a 16 letras, números ou _) e clique em Entrar. Sem e-mail e sem senha.
   Para trocar o nome depois, no menu clique em **Conta**.
2. Para jogar com amigos: no menu, clique em **Online**, crie uma sala e mande o código.
3. Quem criou a sala é o host: escolhe o modo (1v1 a 20v20) e o mapa, e clica em **Começar partida**.
4. Nas partidas, todos têm o mesmo visual (o Rex, roupa azul, arma padrão). As skins aparecem no lobby e na loja. Nas partidas por equipe, a cor do time (azul ou vermelho) continua para diferenciar aliados e inimigos.
5. Começo da partida: todos nascem num ônibus que cruza a ilha. Aperte **Pular** (ou Espaço) para saltar, escolha onde cair com WASD/joystick; perto do chão abre o planador.
6. Inventário: 5 quadradinhos. Começa só com a picareta; as armas ficam espalhadas pelo chão (passe por cima para pegar). Teclas 1 a 5 trocam; com o inventário cheio, E troca a arma da mão pela do chão.
7. Picareta: bater em árvores, pedras e casas dá material (árvores, pedras e casas quebram).
8. Construção (10 de material cada): Z parede, X piso, C escada, F cone. Olhando para cima, piso, cone e parede vão um andar acima. Clique para colocar.
9. Mira: botão direito do mouse (com o mouse travado) ou o botão Mirar no celular aproxima a visão; a mira tem um círculo em volta do ponto.
10. Escudo (barra azul) leva o dano antes da vida; caixas azuis dão 50 de escudo.
11. Baús dourados: chegue perto e aperte E (ou toque em "Abrir baú") para ganhar arma, munição, material e às vezes escudo.
12. Sons gerados no próprio navegador; números de dano e de material aparecem na tela.
13. Configurações na pausa: sensibilidade, qualidade gráfica (Leve tira as sombras e deixa o jogo mais rápido; é o padrão no celular) e som.
14. Edição (G ou botão Editar, mirando numa construção). Dois modos, escolhidos nas Configurações (aba Jogo) ou trocados na hora:
    - Simples: uma roda com edições prontas e uma bola ✔ no meio. Parede: porta, janela, meia parede, arco, triângulo, inteira. Piso: ¼, meio, ¾. Escada: para frente/direita/trás/esquerda (em relação a onde você olha). Cone: aberto na frente, dos lados, rampa, fechado. Um toque já edita.
    - Avançada: quadrados azuis aparecem em cima da própria peça (parede 3x3, piso 2x2, escada 2x2, cone com 4 lados). No celular, arraste o dedo sobre eles; no computador, segure o clique e passe a mira. Começar num quadrado inteiro tira; começar num tirado põe de volta. Na escada, arrastar de um quadrado para outro muda a direção. G ou ✔ Confirmar aplica.
    A grade de construção tem 6 m, para a porta ficar mais alta que o personagem.
15. Treino (botão no menu): sem zona e sem ônibus, todas as armas, material e munição infinitos e bonecos que andam de lado para treinar a mira, com contagem de acertos, precisão e tiros na cabeça.
16. Configurações (menu e pausa): aba Jogo com sensibilidade geral, mirando, com luneta e construindo, e som; aba Vídeo com qualidade gráfica, campo de visão e contador de FPS.
17. Mapas: a Ilha é uma ilha no mar com praias; a Praia e o Porto têm mar de um lado (o mar fundo não deixa passar; quem cai na água nada até a terra); a Montanha tem montanhas altas com neve; o Vale é cercado por montanhas; o Porto tem cais, contêineres, guindastes e navios; a Cidade tem faixas, calçadas e postes; todos têm céu em degradê, nuvens e luz própria.
18. Lobby: personagem 3D grande (arraste para girar), prévia do mapa com setas para trocar, amigos online com Convidar/Entrar na sala e botão JOGAR.
19. Amigos: mostra quem está Online, Em partida ou Na sala; Convidar cria a sua sala e manda um aviso para o amigo, que entra com um toque; pedidos recebidos aparecem com um número no botão Amigos do menu.
20. Conta: nível e XP, ranque, estatísticas (partidas, vitórias, abates, abates por morte...), últimas 10 partidas e 10 conquistas.
21. Controles: WASD move, Espaço pula (e pula mais uma vez no ar), Q dá dash (recarga de 3 segundos). V (ou o botão "1ª pessoa" no topo da tela) troca entre primeira e terceira pessoa. No celular, use os botões Pular e Dash.

## Supabase
O jogo usa um projeto do Supabase (região São Paulo) para contas, inventário, loja, amizades e a sala online (Realtime).
Para entrar só com o nome, o jogo chama a função **criar-conta-nome** (Edge Function já publicada no projeto). Ela cria a conta com um e-mail interno e uma senha aleatória, e devolve a sessão. Não precisa de configuração extra.
A chave no código é a chave pública (publishable); as regras de acesso (RLS) protegem os dados.

## Limitações
- Sem e-mail, a conta fica só neste aparelho: se sair ou limpar os dados do navegador, não dá para voltar a ela.
- A função criar-conta-nome é pública e não tem limite de criação de contas. Se houver abuso, dá para limitar depois.
- Não há servidor de jogo: quem é host comanda a partida no próprio navegador, e um jogador pode, em tese, trapacear.
- Partidas grandes (muitos jogadores) enviam muitas mensagens e podem ficar pesadas.
- O equilíbrio do dash e do pulo duplo ainda não foi testado com jogadores de verdade.
