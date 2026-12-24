# Stick Fight

Lutas de stickman animadas, direto no navegador. Escolha os lutadores (ou crie o seu) e assista: cada combate é diferente.

### ▶ [Jogar agora](https://stick-fighter-23d02.web.app)

Funciona no computador e no celular, sem instalar nada.

![Uma luta em andamento](imagens/luta.gif)

## O jogo

- **8 lutadores**, cada um com um elemento, 4 ataques especiais e um golpe final
- **Criador de personagem**: nome, corpo, visual, trajes e golpes
- **Combate**: combos, golpes críticos, aparos, combos aéreos, estamina e finalizações
- **Apresentação**: cena de abertura com falas, câmera dinâmica, replay do nocaute, 6 cenários e música
- **Gravação** da luta em vídeo

## Palpite e trajes

Antes da luta, aposte moedas fictícias em quem vai vencer: acertando, você recebe o dobro. As moedas liberam os trajes **Dourado**, **Sombrio** e **Cristal**, para todos os lutadores.

![Tela de palpite](imagens/palpite.jpg)

![Trajes para liberar](imagens/trajes.jpg)

## Modos

| Modo | Como é |
| --- | --- |
| Arcade | Cinco rivais e um chefe final, com um final para cada lutador |
| Torneio | Chave com 8 lutadores |
| Sobrevivência | Uma melhoria a cada vitória, até cair |
| Melhor de 3 | A revanche clássica |
| Treino | Um lutador aprende luta após luta até conseguir vencer |

Há ainda troféus, estatísticas, ranking global e progresso salvo na nuvem com a conta Google.

## Imagens

| | |
| --- | --- |
| ![Tela de título](imagens/titulo.jpg) | ![Seleção de lutadores](imagens/selecao.jpg) |
| ![Cena de abertura](imagens/cutscene.jpg) | ![Ataque especial](imagens/especial.jpg) |
| ![Nocaute](imagens/nocaute.jpg) | ![Modo Arcade](imagens/arcade.jpg) |
| ![Criador de personagem](imagens/editor.jpg) | |

## Como foi feito

- **HTML5 Canvas e JavaScript**, sem motor de jogo nem bibliotecas para desenhar
- Animação procedural: esqueleto com cinemática inversa e keyframes, sem sprites
- Efeitos sonoros e música sintetizados em tempo real com Web Audio
- **Firebase**: hospedagem, login e banco de dados do ranking

Este repositório é uma vitrine: apresenta o jogo, sem o código-fonte.
