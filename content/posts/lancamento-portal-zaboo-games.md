---
title: Lançamento do portal Zaboo Games
description: Lancei o zaboogames.com, um portal com jogos para jogar no navegador, artigos sobre eles e os apps das lojas. Tudo feito com IA para aprender e experimentar.
date: '2026-12-04'
published: '2026-12-04'
tags:
- games
- gamedev
- ia
publish: true
gerado: true
tipo: post
capa: assets/538d48ea-zaboogames-capa.png
---

# Lancei o portal Zaboo Games

![[assets/538d48ea-zaboogames-capa.png|Logo da Zaboo Games e o mascote Zaboo cercado de cartas, dados e um controle]]

Hoje coloquei no ar o [zaboogames.com](https://zaboogames.com), o portal da Zaboo Games. É o lugar onde reúno os jogos que estou desenvolvendo com ajuda de inteligência artificial, como forma de aprender e experimentar. Ele tem três partes: jogos para jogar no navegador, artigos sobre esses jogos e os apps que já publiquei no Google Play e na App Store.

<p><a class="external" href="https://zaboogames.com/pt/play/"><strong>Jogar no navegador</strong></a></p>

Este texto conta o que existe lá hoje, por que montei assim e o que ainda não está pronto.

## Por que um portal

Até aqui eu publicava cada jogo isoladamente, com uma página para cada um. Conforme os jogos aumentaram, ficou difícil mostrar tudo num lugar só, e quase todos têm algo em comum: são jogos de regras claras, que se aprendem em poucos minutos e se jogam sem pressa.

O portal resolve duas coisas. Quem quer só jogar abre o navegador, escolhe um jogo e começa, sem instalar nada e sem cadastro. Quem quer entender melhor um jogo encontra artigos com as regras, exemplos e os bastidores de como o jogo foi feito.

## O que dá para jogar no navegador

São seis jogos, todos grátis. Os de cartas e de tabuleiro têm partida contra robôs e salas online para jogar com amigos. Os puzzles são solitários e funcionam offline depois da primeira visita.

| Jogo | O que é | Jogadores |
|---|---|---|
| [Truco](https://zaboogames.com/pt/play/truco/) | Truco Paulista e Mineiro, 1×1 ou em duplas 2×2 | 2 a 4 |
| [Previsão](https://zaboogames.com/pt/play/previsao/) | Você aposta quantas vazas leva e pontua se acertar. As mãos começam com 10 cartas e vão caindo até 1 | 2 a 10 |
| [Caixeta](https://zaboogames.com/pt/play/caixeta/) | Cacheta com baralho duplo de 104 cartas: forme trincas e sequências e bata primeiro | 2 a 5 |
| [Expresso 2048](https://zaboogames.com/pt/play/expresso-2048/) | Arena online em que você engata vagões iguais, cresce e corta os trens menores | 1 a 20 |
| [Shih Tzudoku](https://zaboogames.com/pt/play/shih-tzudoku/) | Puzzle de lógica: um Shih Tzu por linha, coluna e região colorida, sem encostar em outro | 1 |
| [Shih Tzu Paths](https://zaboogames.com/pt/play/shihtzu-paths/) | Leve cada Shih Tzu até a caminha da mesma cor, preenchendo o tabuleiro sem cruzar caminhos | 1 |

O catálogo cresce um jogo por vez. Um jogo só entra quando está pronto, com regras, partida contra robôs e textos nos três idiomas do portal: português, inglês e espanhol.

## Os apps nas lojas

Os dois puzzles também existem como aplicativos de celular, e há um terceiro jogo que só roda no aparelho:

- **Shih Tzudoku:** 400 níveis em 8 mundos e um desafio diário. Está no [Google Play](https://play.google.com/store/apps/details?id=com.thyagoluciano.shihtzudoku) e na [App Store](https://apps.apple.com/us/app/shih-tzudoku/id6822452624).
- **Shih Tzu Paths:** 160 níveis em 16 mundos, 365 desafios diários e um editor de fases. Está no [Google Play](https://play.google.com/store/apps/details?id=br.com.tatubolagames.shihtzupaths) e na [App Store](https://apps.apple.com/us/app/shih-tzu-paths/id6831713846).
- **CapiJump Pro:** um arcade vertical em que a capivara sobe por 5 mundos e 50 fases, com um chefe no fim de cada mundo. Está no [Google Play](https://play.google.com/store/apps/details?id=com.zaboogames.capiJumpPro). A versão para iPhone ainda não saiu.

Os três são gratuitos, com anúncios entre as fases, e têm uma compra única que remove os anúncios.

![[assets/82a15a69-capijump-pro-mapa-de-fases.webp|Mapa do Mundo 1 do CapiJump Pro, o Pantanal Alagado, com as fases 1-1 a 1-5 e os outros quatro mundos bloqueados no topo]]
*O mapa do Mundo 1 do CapiJump Pro, o Pantanal Alagado. Cada mundo tem 10 fases, e os quatro seguintes abrem conforme você avança.*

## Os artigos

O portal também tem um blog com guias de como jogar, artigos sobre puzzles e jogos de cartas e textos de bastidores. Alguns exemplos:

- Como jogar Truco, as diferenças entre Paulista e Mineiro, a ordem das cartas e quando vale pedir Truco, com simulações feitas no próprio motor do jogo.
- Como jogar Shih Tzudoku e as técnicas que o solver usa, com tabuleiros reais da campanha.
- Como projetei a dificuldade dos níveis do Shih Tzu Paths.
- Um curso gratuito de Truco, em seis aulas, para quem nunca jogou.

Os textos existem em português, inglês e espanhol. A [política editorial](https://zaboogames.com/editorial/) explica como cada artigo é produzido: as regras são conferidas contra o código do jogo, e uma pessoa lê e aprova antes de publicar.

## Como foi feito

Eu uso o portal como laboratório para aprender a trabalhar com IA. O que está lá foi construído com apoio dela, desde o código até as imagens, as vozes e os textos de apoio. Cada uso tem um limite que defini:

- **Código:** uso o Claude Code e também os modelos da Gemini. Eu decido o que cada jogo faz e aprovo os planos, e a IA escreve a maior parte do código. Os jogos seguem um contrato comum, o que permite criar um jogo novo por turnos a partir de um modelo, sem reescrever lobby, sala online ou recompensa.
- **Regras:** o motor de cada jogo é código puro e determinístico, com testes. Os artigos descrevem o que o motor faz, não o que parece fazer.
- **Mascotes e vozes:** as poses dos mascotes e as vozes dos sotaques do Truco são geradas com IA a partir de personagens e roteiros que eu defini. As vozes são sintéticas, e o portal diz isso.
- **Textos:** a IA ajuda a pesquisar, organizar rascunhos e traduzir. Nada vai ao ar sem eu ler.

A stack é a que eu já usava: TypeScript, React, Next.js no portal, Astro no site institucional, Colyseus para as salas online e Docker numa VPS.

## O que ainda falta

- **Contas, moedas e ranking** já estão ligados. É possível criar uma conta, juntar moedas (virtuais, sem valor em dinheiro) e aparecer no ranking, mas os jogos continuam funcionando sem login.
- **As salas online dependem de gente por perto.** Por isso as arenas e as mesas se completam com robôs quando há poucos jogadores, e os robôs aparecem identificados como robôs.
- **A versão de iPhone do CapiJump Pro** ainda está por vir.

Se você jogar, me conta o que achou, principalmente o que travou ou ficou confuso. Os contatos estão em [zaboogames.com/contato](https://zaboogames.com/contato/).
