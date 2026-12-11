# 🎮 Breakout Neon

Um jogo arcade inspirado em **Breakout / Arkanoid**, com estética neon, efeitos visuais, power-ups, fases desafiadoras e batalhas contra chefões. Desenvolvido em HTML, CSS e JavaScript, pode ser executado diretamente no navegador, sem instalação de dependências.

## ✨ Funcionalidades

- 🎨 Visual neon com animações, partículas e efeitos especiais.
- 🧱 11 fases de Breakout com diferentes formatos e desafios.
- 🏓 Modo Pong para 2 jogadores.
- 👾 Duas batalhas contra chefões com movimentos e ataques próprios.
- ⚡ Sistema de power-ups.
- 🔊 Efeitos sonoros gerados dinamicamente.
- 🏆 Sistema de pontuação e recorde.
- ❤️ Sistema de vidas.
- ⏸️ Sistema de pausa.
- 📱 Suporte para mouse, teclado e telas sensíveis ao toque.
- 💾 Salvamento local de recordes e fases concluídas.

## 🕹️ Modos de jogo

### Breakout

Controle a raquete para rebater a bola e destruir os blocos. O ângulo do rebote depende da posição em que a bola atinge a raquete.

O objetivo é concluir todas as fases sem perder suas vidas.

### Pong para 2 jogadores

Uma versão multiplayer local do clássico Pong.

- Jogador 1: lado esquerdo.
- Jogador 2: lado direito.
- Vence quem alcançar 7 pontos primeiro.

## 🗺️ Fases

O jogo possui 11 fases:

| Fase | Nome | Característica |
|---|---|---|
| 1 | Clássico | Formação tradicional de blocos |
| 2 | Pirâmide | Blocos organizados em formato de pirâmide |
| 3 | Xadrez | Formação alternada |
| 4 | Avalanche | Parede de blocos descendente |
| 5 | Invasor | Formação inspirada em invasores espaciais |
| 6 | Olho Sentinela | Batalha contra chefão |
| 7 | Diamante | Formação geométrica |
| 8 | Fortaleza | Estrutura com blocos resistentes e indestrutíveis |
| 9 | Maré Alta | Parede de blocos descendente |
| 10 | Muralhas | Formação com barreiras indestrutíveis |
| 11 | Núcleo Prisma | Batalha final contra chefão |

Após concluir todas as fases, uma nova rodada começa com maior dificuldade.

## 🎮 Controles

### Breakout

| Ação | Controle |
|---|---|
| Mover raquete | Mouse ou toque |
| Mover para esquerda | `←` ou `A` |
| Mover para direita | `→` ou `D` |
| Lançar bola | Clique, toque ou `Espaço` |
| Atirar laser | Clique ou segurar `Espaço` |
| Pausar / continuar | `P` ou `Esc` |
| Escolher fase | `F` |
| Ativar / desativar som | `M` |

### Pong (2 jogadores)

| Jogador | Movimentação |
|---|---|
| Jogador 1 | `W` e `S` |
| Jogador 2 | `↑` e `↓` |

Em dispositivos com tela sensível ao toque, cada jogador pode arrastar o dedo em sua metade da tela.

## ⚡ Power-ups

Durante a partida, alguns blocos podem liberar melhorias que ajudam o jogador.

| Power-up | Efeito |
|---|---|
| ↔ Raquete maior | Aumenta temporariamente o tamanho da raquete |
| ●●● Multibola | Cria bolas adicionais |
| ⚡ Laser | Permite disparar lasers contra blocos e chefões |
| 🐢 Bola lenta | Reduz a velocidade das bolas |
| ❤️ Vida extra | Adiciona uma vida |

Os power-ups são coletados ao fazer a raquete tocar nos itens que caem dos blocos.

## 🧱 Tipos de blocos

- **Blocos coloridos:** destruídos com um golpe.
- **Blocos prateados:** precisam de dois golpes.
- **Blocos dourados:** são indestrutíveis.

Algumas fases possuem paredes de blocos que descem periodicamente. Se alcançarem a linha de perigo, o jogador perde uma vida.

## 👾 Chefões

O jogo possui dois chefões:

- **Olho Sentinela:** movimenta-se horizontalmente e dispara projéteis em direção ao jogador.
- **Núcleo Prisma:** movimenta-se pela arena e possui escudos orbitais.

Ambos possuem duas fases de combate. Quando recebem projéteis do chefão, as raquetes ficam atordoadas temporariamente.

É possível causar dano aos chefões utilizando a bola ou os lasers.

## 🏆 Pontuação e progresso

- Destruir blocos concede pontos.
- Atingir blocos resistentes concede pontos por golpe.
- Derrotar chefões concede bônus de pontuação.
- Concluir fases concede bônus adicional.
- A dificuldade aumenta a cada nova rodada.

O jogo salva localmente:

- Maior pontuação alcançada.
- Fases concluídas.
- Progresso de conclusão do modo Pong.

Os dados são armazenados no `localStorage` do navegador.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura do jogo |
| CSS3 | Estilização e interface |
| JavaScript | Lógica, física e mecânicas |
| HTML Canvas | Renderização dos elementos gráficos |
| Web Audio API | Geração de efeitos sonoros |
| LocalStorage | Persistência de recordes e progresso |

## 🚀 Como executar

O projeto não necessita de instalação de bibliotecas ou ferramentas adicionais.

1. Baixe ou clone este repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo diretamente em um navegador moderno.
4. Clique em **Jogar** para iniciar a partida.

### Executar pelo terminal

Também é possível iniciar um servidor local utilizando Python:

```bash
python -m http.server 8000
```

Depois, acesse:

```text
http://localhost:8000
```

## 📁 Estrutura do projeto

```text
breakout-neon/
│
└── index.html
```

Toda a implementação está concentrada em um único arquivo, incluindo HTML, CSS e JavaScript.

## 🌐 Compatibilidade

Compatível com navegadores modernos que oferecem suporte a:

- HTML5 Canvas.
- JavaScript moderno (ES6+).
- Web Audio API.
- LocalStorage.

O jogo adapta sua área visual ao tamanho da tela e oferece suporte a dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

**Breakout Neon** — Quebre os blocos, sobreviva aos desafios e derrote os chefões! 🎮
