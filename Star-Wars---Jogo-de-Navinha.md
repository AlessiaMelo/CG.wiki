Bem vindo a wiki do projeto!

Este projeto está em desenvolvimento (apesar de já estar na entrega final, para a disciplina) e tem como objetivo construir um jogo 3D com a temática de Star Wars em que o jogador tenta sobreviver o máximo de tempo possível voando pelo espaço e acumulando pontos, destruindo com tiros asteroides e naves inimigas que ameaçam sua própria nave, a icônica Millenium Falcon. Para auxiliar o desenvolvimento do jogo estamos utilizando WebGL com a biblioteca Three.js.

A gigantesca equipe do projeto é composta por [Aléssia](https://github.com/AlessiaMelo) e [Leonardo](https://github.com/Leonardo-Tozato). E seu orçamento, é importante ressaltar, é de incríveis R$0 (o que explica a qualidade dos modelos, nada é de graça nesse mundo :p) 

## Desenvolvimento do Projeto
O projeto foi desenvolvido utilizando tecnologias front-end web, HTML, CSS e JS. Em especial, praticamente tudo que se trata do jogo em si, tanto no visual quanto nas mecânicas foram feitos com a biblioteca Three.js (https://threejs.org/). Além disso, uma extensão da mesma foi utilizada, a ThreeX (http://www.threejsgames.com/extensions/), que possui funcionalidades mais específicas para jogos. Nos utilizamos dessa extensão para produzir os tiros laser através de uma modificação nossa em um arquivo que provia a classe Laserbeam, que são os tiros laser no jogo.

Precisamos estudar algumas teorias e técnicas de CG para incrementar no desenvolvimento do jogo a pedidos do professor. (Sim, isso mesmo! Definir matrizes no braço, fazer shader próprio... Choramos algumas vezes, mas sobrevivemos.)

Pra deixar o jogo ainda mais temático acrescentamos uma animação do letreiro inicial de Star Wars, usando CSS3 que foi baseado nesse (site) [https://code4coders.wordpress.com/2017/03/09/desenvolvendo-intro-do-filme-star-wars-com-html-css3-javascript/] , com algumas alterações. Frufru é com a [Aléssia](https://github.com/AlessiaMelo) mesmo! 

A divisão de tarefas foi feita da seguinte maneira, um projeto na plataforma Meistertask foi criado (https://www.meistertask.com/app/dashboard) onde ficou uma espécie de quadro kanban dividido em blacklog obrigatório, opcional, tarefas sendo feitas, tarefas sendo testadas e tarefas completadas. Tudo que era ideia ou necessário era jogado nos backlogs e os membros da equipe iam puxando tarefas conforme pudessem/quisessem. Assim, pudemos manter uma organização fácil do que deveria ser feito e obtivemos um desenvolvimento ágil. 

Diversas dificuldades foram encontradas no desenvolvimento do projeto. Para começar, achar modelos 3D decentes e gratuitos de Star Wars é muito difícil, seja qual for o modelo. Mesmo sendo uma franquia mega popular, ninguém faz nada de graça nesse mundo e isso levou a horas de busca para encontrar os modelos que estão sendo utilizados. Sério, o meteoro maior (que é o mais bonito e pesado também) foi resultado de encontrar uma parte no site da nasa com modelos bem acurados depois de horas buscando para ter pelo menos um modelo menos poligonal. 

Outra dificuldade é que a máquina utilizada por [Leonardo](https://github.com/Leonardo-Tozato) no desenvolvimento está nas últimas, é antiga e não aguenta rodar quase nada. Com isso, depois de um tempo era praticamente impossível testar o jogo em seu desenvolvimento, de forma que calibrar as coisas para ajustar a dificuldade e a jogabilidade exigia a utilização de outra máquina. Ai entra [Abner](https://github.com/mistakenn) com seu notebook gamer de rico que permitiram os testes e ajustes finais que acrescentaram muito na qualidade da experiência de jogar nosso humilde joguinho.

E por fim, a pior dificuldade, fazer os foguetes da Millenium Falcon. Foram alguns dias de pesquisa e tentativas para acertar a combinação de objetos com um shader próprio que gerava o efeito desejado de brilho dos propulsores da nave. Felizmente, depois de tanto perrengue os foguetes ficaram bonitos e o shader serviu para gerar o efeito de brilho utilizado em todos os objetos que precisavam brilhar no jogo. 


## Rodando o Projeto
É fácil, clona o projeto, sobe um http server de sua preferência (sugestão do grupo é o http-server do node, só dar um npm install http-server, subir ele e ser feliz) senão o navegador não vai conseguir carregar nada e tu não vai ver nada. 

## Definições do Jogo
O jogo inicialmente mostra o icônico letreiro de Star Wars, enquanto carrega tudo que será usado durante a partida (por isso ele da umas engasgadas nesses momentos). A nave do jogador aparece ao fundo num ambiente de fundo espacial enquanto o letreiro roda, e assim que tudo é carregado já é possível pular a introdução e ir ao jogo. 

Começando a partida propriamente dita, começarão a aparecer aleatoriamente objetos na tela variando entre três tipos de asteroides diferentes, que possuem sua trajetória em linha reta em direção a nave, e uma nave inimiga TIE Fighter, que possui sua trajetória de movimentação definida por uma Curva de Bezier cúbica gerada com pontos de controle aleatórios. 

A nave do jogador pode movimentar-se em 4 direções, definidas pelas teclas w, a, s e d até um determinado ponto onde a mensagem "Volte para a rota" aparece. Além disso, o mesmo pode efetuar uma troca no modo de visão da câmera, alternando a visão de trás da nave para de cima da nave com a barra de espaço. A última opção que o jogador tem é de efetuar disparos dos canhões laser da Falcon através de cliques do mouse.

Quando os tiros acertam um inimigo, ou estes acertam a nave, o que foi acertado perde uma quantidade de hit points. Quando for menor ou igual a zero o objeto desaparece, e no caso da Falcon, começa uma animação de explosão que ficará em loop e a mensagem de game over com a pontuação final obtida é exibida. Nesse momento o jogador pode clicar em "play again" e tudo é resetado, começando uma nova partida. 

E é issae, divirta-se experimentando o joguim.

## Recursos Obrigatórios Utilizados
* Objetos carregados de arquivos: Millenium Falcon, asteroide grande, asteroide que utiliza a iluminação Phong, asteroide de gelo e TIE Fighter.
* Objetos simples gerados através da Three.js: cilindro que compõe propulsor da Falcon, semiesfera que compõe o propulsor também, cilindros que são os tiros e por fim mas não menos importante, esfera que contém todo o cenário do jogo. 
* Movimentos: a nave se movimenta em 4 direções através da interação com o jogador, além do movimento composto com as rotações da nave e seus propulsores toda vez que ela se desloca para dar uma impressão da nave estar mesmo virando e indo para a direção que o jogador determina. Além disso, os asteroides tem o movimento de trajetória em linha reta para vir para cima da nave e suas próprias rotações para dar a impressão de estarem vagando em alta velocidade pelo espaço. Os tiros, obviamente, também movimentam-se em linha reta a uma alta velocidade a partir de onde forem disparados. Por fim, a nave inimiga TIE Fighter movimenta-se em um trajeto gerado a partir de amostragens em uma curva de bezier com pontos de controle definidos aleatoriamente dentro de um intervalo, e tem sua própria rotação que tenta dar a impressão suave de que a nave realmente está sendo pilotada por algo e não é apenas um objeto estático sendo arrastado num espaço.   

* Curvas de Bezier: Curvas de Bezier Cúbicas que ditam as trajetórias que as TIE Fighter irão performar, geradas e amostradas como já descrito previamente neste documento.

* Texturas: textura de espaço que cobre todo o fundo colocada na esfera simples gigante que é o espaço em que se passa o jogo. Textura em objeto para a Falcon, para o asteroide grande e para o asteroide de gelo, além da TIE Fighter e do efeito de disparo que pisca dos canhões laser da Falcon.

* Posições da câmera: são possíveis duas posições, de cima e de trás da Millenium,  alternadas com a barra de espaço pelo jogador.

* Interação com o usuário: o jogador controla pelo teclado os movimentos da nave e posicionamento da câmera, e através do mouse os tiros utilizados para abater os inimigos.

* Shader próprio com cálculo de iluminação phong: utilizamos esse shader para o meteoro rochoso, e ele é o que determina principalmente a aparência do mesmo. Fizemos a escolha de deixar apenas o shader com o cálculo de iluminação sobre esse modelo para evidenciar totalmente seu efeito sobre o objeto (e porque estava dando muito trabalho conciliar bem a textura com o shader). 

* Animação hierárquica montada para os propulsores da nave, onde quando a nave se movimenta os propulsores fazem movimentos próprios, calculados em relação ao movimento que a Falcon está fazendo em intenção de acompanha-la mantendo o efeito de brilho e iluminação que eles devem ter.

* Outro movimento hierarquizado é o de articulação entre a translação e rotação que a nave faz sobre seu próprio eixo quando o jogador movimenta-a em uma direção. Esse movimento é calculado também sobre e portanto é relativo a direção em que a nave está indo, produzindo uma rotação em direções que fazem com que a nave pareça estar virando para o lado que ela está transladando passando a impressão de movimento mais suave e realista para o jogador quando ele anda com a nave durante a partida.

## Recursos Extras Utilizados
* Detecção de colisão: utilizamos a box3 do Three.js que possui métodos para detectar colisão para gerar o bounding box dos asteroides, da Falcon e da TIE Fighter. Com isso, conseguimos fazer um sistema de detecção de colisão que detecta quando os tiros da Millenium acertam um inimigo, dando dano nele como efeito, se os tiros da TIE acertam a nave do jogador da mesma maneira e se algum asteroide acerta a Millenium Falcon, essas duas últimas colisões são as responsáveis por tirar dano da nave e portanto todo esse sistema de detecção de colisão montado é o que possibilita o fluxo de uma partida do nosso jogo.  

* Shaders próprios: Vextex e Fragment Shaders próprios para gerar o efeito de brilho dos tiros, do propulsor da Falcon e da animação de explosão no game over e shaders customizados também para gerar o efeito de sobreposição e combinação de textura que faz o asteroide de gelo parecer feito de gelo.

* Animação carregada de arquivo que é exibida em loop quando a nave do jogador é abatida, com a tela de Game Over.

* Animação feita com CSS3 que é utilizada para fazer o efeito do letreiro de Star Wars na introdução do jogo.

## Desenvolvimento Futuro
Para o futuro, creio que a coisa mais prioritária seja conseguir animações de explosão para usar na retirada tanto dos inimigos quanto da nave do jogador de jogo. Procuramos por dias animações decentes de explosão de graça e não encontramos nada, fato que levou a animação que é vista no jogo atual no evento de gameover ser mega simples. Creio que com certo investimento e tempo poderíamos encontrar animações de qualidade para utilizar. 

Outro ponto é a expansão das mecânicas do jogo. De começo queríamos adicionar um Star Destroyer, porém os modelos encontrados tornavam tudo pesado demais e geravam uma série de problemas e empecilhos durante o funcionamento do jogo, de forma que a equipe optou por ignorar a utilização dessa nave inimiga e pensar em como mudar o jogo para encaixa-la posteriormente, já que nosso tempo para desenvolver a parte da disciplina não é infinito. Adicionar chefes que vem de forma aleatória, como a nave de Vader, elementos que ficam estáticos no espaço para dificultar a movimentação, mais inimigos na tela para aumentar a dificuldade. Tudo isso fica para a futura expansão do jogo.

Também é de interesse da equipe no futuro melhorar a otimização e jogabilidade do jogo. Provavelmente por inexperiência nessa área nosso jogo acaba sendo muito mais pesado do que idealmente deveria, sendo que em máquinas mais modestas sua taxa de frames por segundo cai consideravelmente já. É de suma importância buscar uma forma de aumentar os recursos no jogo e diminuir o consumo que ele está apresentando para deixa-lo mais acessível e jogável possível. 

E por fim, para o futuro é imperativo a implementação de uma maneira de guardar a pontuação das partidas, para gerar rankings e outras formas de competição, dado que é um jogo com o objetivo principal de acumular pontos para competição consigo mesmo ou com outras pessoas. 