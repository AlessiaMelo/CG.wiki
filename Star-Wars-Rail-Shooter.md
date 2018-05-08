Bem vindo a wiki do projeto!

Este projeto está em desenvolvimento (mais especificamente na 2º entrega, de 09/05/2018) e tem como objetivo construir um jogo 3D do gênero rail shooter com a temática de Star Wars utilizando WebGL e a biblioteca Three.js.

A gigantesca equipe do projeto é composta por [Aléssia](https://github.com/AlessiaMelo) e [Leonardo](https://github.com/Leonardo-Tozato). 

## Definições do Jogo
No momento, apenas são mostrados na tela dois objetos que serão utilizados no jogo, uma TIE Fighter e um asteroide. Eles são projetados através de uma matriz de projeção única para a cena e transformações individuais construídas em CPU e passadas aos Shaders customizados definidos pelo grupo. 

## Rodando o Projeto
Os requisitos imprescindíveis para rodar o jogo são ter uma versão razoavelmente recente do Node.js instalado em sua máquina e o NPM, para o caso das opções que envolvem clonar o projeto.

Existem duas principais opções para visualizar o que foi feito até o momento:
* Clonar o projeto, usar o comando **npm install** e então **npm run dev **, isso deixará um http server em **localhost: 8080** pronto exibindo o projeto.
* Clonar o projeto, usar **npm install** e simplesmente rodar um http server de sua preferência para rodar o index.html e visualizar o projeto em funcionamento. 

É necessário utilizar o server em vez de apenas abrir o index.html no navegador por questões de segurança dos próprios que não permitem carregamento de arquivos e portanto dos modelos que serão carregados e mostrados na tela.  

## Recursos Utilizados
* Vertex Shader e Fragment Shader definidos pelo grupo.
* 3 Matrizes de transformação definidas para cada objeto, construídas em CPU e passadas ao Vertex Shader.
* 1 Matrix de projeção definida para toda a cena, também construída em CPU e passada ao Vertex Shader.
* 2 Modelos utilizados, a TIE Fighter e o asteroide. 

  
