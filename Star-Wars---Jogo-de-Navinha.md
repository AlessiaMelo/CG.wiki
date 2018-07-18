Bem vindo a wiki do projeto!

Este projeto está em desenvolvimento (apesar de já estar na entrega final, para a disciplina) e tem como objetivo construir um jogo 3D com a temática de Star Wars em que o jogador tenta sobreviver o máximo de tempo possível acumulando pontos e destruindo asteroides e naves inimigas que ameaçam sua própria nave, a icônica Millenium Falcon. Para auxiliar o desenvolvimento do jogo estamos utilizando WebGL com a biblioteca Three.js.

A gigantesca equipe do projeto é composta por [Aléssia](https://github.com/AlessiaMelo) e [Leonardo](https://github.com/Leonardo-Tozato). E seu orçamento, é importante ressaltar, é de incríveis R$0 (o que explica a qualidade dos modelos, nada é de graça nesse mundo :p) 

## Definições do Jogo
O jogo inicialmente mostra o icônico letreiro de Star Wars, enquanto carrega tudo que será usado durante a partida (por isso ele da umas engasgadas nesses momentos). A nave do jogador aparece ao fundo num ambiente de fundo espacial enquanto o letreiro roda, e assim que tudo é carregado já é possível pular a introdução e ir ao jogo. 

Começando a partida propriamente dita, começarão a aparecer aleatoriamente objetos na tela variando entre três tipos de asteroides diferentes, que possuem sua trajetória em linha reta em direção a nave, e uma nave inimiga TIE Fighter, que possui sua trajetória de movimentação definida por uma Curva de Bezier cúbica gerada com pontos de controle aleatórios. 

A nave do jogador pode movimentar-se em 4 direções, definidas pelas teclas w, a, s e d até um determinado ponto onde a mensagem "Volte para a rota" aparece. Além disso, o mesmo pode efetuar uma troca no modo de visão da câmera, alternando a visão de trás da nave para de cima da nave com a barra de espaço. A última opção que o jogador tem é de efetuar disparos dos canhões laser da Falcon através de cliques do mouse.

Quando os tiros acertam um inimigo, ou estes acertam a nave, o que foi acertado perde uma quantidade de hit points. Quando for menor ou igual a zero o objeto desaparece, e no caso da Falcon, começa uma animação de explosão que ficará em loop e a mensagem de game over com a pontuação final obtida é exibida. Nesse momento o jogador pode clicar em "play again" e tudo é resetado, começando uma nova partida. 

E é issae, divirta-se experimentando o joguim.

## Rodando o Projeto
É fácil, clona o projeto, sobe um http server de sua preferência (sugestão do grupo é o http-server do node, só dar um npm install http-server, subir ele e ser feliz) senão o navegador não vai conseguir carregar nada e tu não vai ver nada. 

## Recursos Utilizados
* Objetos: Millenium Falcon, cilindro que compõe propulsor da Falcon, semiesfera que compõe o propulsor também, cilindros que são os tiros, asteroide grande, asteroide utilizando phong, asteroide de gelo, TIE Fighter e por fim mas não menos importante, esfera que contém todo o cenário do jogo. 
* Shaders próprios: Vertex e Fragment Shaders para gerar o Modelo de Iluminação de Phong no meteoro pequeno, Vextex e Fragment Shaders próprios para gerar o efeito de brilho dos tiros, do propulsor da Falcon e da animação de explosão no game over e Shaders customizados também para gerar o efeito de textura que faz o asteroide de gelo parecer feito de gelo.
* Texturas: Textura de espaço que cobre todo o fundo, textura para a Falcon, tipos de asteroide grande e de gelo, TIE Fighter e do efeito de disparo dos canhões laser da Falcon.
* Alteração de posicionamento da câmera, sendo possíveis duas posições, alternadas com a barra de espaço.
* Curva de Bezier cúbica que dita a trajetória que as TIE Fighter irão performar, sendo gerada com pontos de controle aleatórios. 
* Segmentos de retas que definem as trajetórias dos asteroides todos.
* Animação carregada que é exibida em loop quando a nave do jogador é abatida, com a tela de Game Over.
* Animação com CSS que é utilizada para fazer o efeito do letreiro de Star Wars na introdução do jogo.
* Animação hierárquica montada para os propulsores da nave, onde quando a nave se movimenta os propulsores fazem movimentos próprios, calculados em relação ao movimento que a Falcon está fazendo em intenção de acompanha-la mantendo o efeito de brilho e iluminação que eles devem ter.
 


  
