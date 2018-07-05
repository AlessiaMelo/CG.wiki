Bem vindo a wiki do projeto!

Este projeto está em desenvolvimento (mais especificamente na 3º entrega, referente a 11/07/2018) e tem como objetivo construir um jogo 3D com a temática de Star Wars em que o jogador tenta sobreviver o máximo de tempo possível acumulando pontos e destruindo asteroides e naves inimigas que ameaçam sua própria nave, a icônica Millenium Falcon. Para o desenvolvimento do jogo estamos utilizando WebGL com a biblioteca Three.js.

A gigantesca equipe do projeto é composta por [Aléssia](https://github.com/AlessiaMelo) e [Leonardo](https://github.com/Leonardo-Tozato). E seu orçamento, é importante ressaltar, é de incríveis R$0 (o que explica a qualidade dos modelos, nada é de graça nesse mundo :p) 

## Definições do Jogo
Até o momento o jogo ainda não é exatamente jogável, mas já da para ter uma ideia da proposta dele. O jogo inicialmente carrega a nave do jogador num ambiente de fundo espacial. Após um tempo quando todos os modelos inimigos forem carregados, começarão a aparecer aleatoriamente objetos na tela variando entre três tipos de asteroides diferentes, que possuem sua trajetória em linha reta em direção a nave, e uma nave inimiga TIE Fighter, que possui sua trajetória de movimentação definida por uma Curva de Bezier cúbica gerada com pontos inicial e de controle aleatórios. 

A nave do jogador pode movimentar-se em 4 direções, definidas pelas teclas w, a, s e d. Além disso, o mesmo pode efetuar uma troca no modo de visão da câmera, alternando a visão de trás da nave para de cima da nave com a barra de espaço. A última opção que o jogador tem é de efetuar disparos dos canhões laser da Falcon através de cliques do mouse.

Ainda não foram adicionadas transformações ao modelo da Falcon durante a movimentação da mesma, para dar a impressão mais clara de estar realizando o movimento, então esse não se dá tão claramente ainda, mas acredite, a nave está andando para o lado que você quiser.

Além disso, apesar de já existirem, as caixas de colisão ainda não fazem nada, por isso, os meteoros passam direto pela nave e os tiros passam direto pelos meteoros ¯\_(ツ)_/¯

E é issae, divirta-se experimentando o joguim.

## Rodando o Projeto
É fácil, clona o projeto, sobe um http server de sua preferência (sugestão do grupo é o http-server do node, só dar um npm install http-server, subir ele e ser feliz) senão o navegador não vai conseguir carregar nada e tu não vai ver nada. 

## Recursos Utilizados
* Objetos: Millenium Falcon, cilindro que compõe propulsor da Falcon, semiesfera que compõe o propulsor também, cilindros que são os tiros, asteroide grande, asteroide meio feio, asteroide de gelo, TIE Fighter e por fim mas não menos importante, esfera que contém todo o cenário do jogo. 
* Shaders próprios: Vertex e Fragment Shaders para gerar o Modelo de Iluminação de Phong no meteoro pequeno, Vextex e Fragment Shaders próprios para gerar o efeito de brilho dos tiros e do propulsor da Falcon e Shaders customizados também para gerar o efeito de textura que faz o asteroide de gelo parecer feito de gelo.
* Texturas: Textura de espaço que cobre todo o fundo, textura para a Falcon, tipos de asteroide grande e de gelo, TIE Fighter e do efeito de disparo dos canhões laser.
* Alteração de posicionamento da câmera, sendo possíveis duas posições.
* Curva de Bezier cúbica que dita a trajetória que as TIE Fighter irão performar, sendo gerada com pontos inicial e de controle aleatórios. 
* Segmentos de retas que definem as trajetórias dos asteroides todos, com ponto inicial aleatório. 


  
