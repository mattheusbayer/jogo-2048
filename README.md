# 2048 — Matheus Bayer

Jogo 2048 clássico, com implementação original escrita do zero em HTML, CSS e JavaScript puro — sem bibliotecas, sem frameworks e sem nenhum recurso externo. Tudo vive em um único arquivo: [`index.html`](index.html).

🎮 **Jogue online:** https://mattheusbayer.github.io/jogo-2048/

## Como jogar

O objetivo é juntar blocos de mesmo valor até criar o bloco **2048**.

- A cada jogada, todos os blocos deslizam para a direção escolhida.
- Quando dois blocos iguais se encontram, eles se fundem em um só, com o dobro do valor — e você ganha esses pontos.
- Depois de cada movimento válido, surge um bloco novo (2 ou 4) em uma casa vazia.
- A partida termina quando a grade está cheia e não há mais pares iguais para fundir.
- Ao chegar ao 2048, você vence — e pode continuar jogando para tentar blocos ainda maiores (4096, 8192...).

### Controles

| Dispositivo | Como mover |
| --- | --- |
| Computador | Setas do teclado (`←` `↑` `↓` `→`) ou teclas `W` `A` `S` `D` |
| Celular / tablet | Deslizar o dedo sobre a grade (swipe) ou usar os botões direcionais na tela |

## Recursos

- 🧩 Grade 4×4 responsiva, com cores próprias para cada valor de bloco
- ✨ Animação suave de surgimento e de fusão dos blocos (CSS puro)
- 🏆 Placar da partida e recorde salvo no navegador (`localStorage`)
- ↩️ Botão **Desfazer** para voltar a última jogada (1 passo)
- 🔄 Botão **Novo jogo** para recomeçar a qualquer momento
- 🎉 Detecção de vitória ao criar o bloco 2048, com opção de continuar jogando
- 🏁 Detecção de fim de jogo, com mensagem final e resumo da partida
- 📱 Suporte a toque (swipe) e botões direcionais em telas pequenas, sem rolar a página ao jogar
- 🔊 Efeitos sonoros opcionais gerados com WebAudio (sem arquivos de áudio), com botão para ligar/desligar — a preferência fica salva
- 💾 Funciona offline: basta abrir o `index.html` no navegador

## Tecnologias

- **HTML5** — estrutura semântica e acessível
- **CSS3** — layout responsivo com Grid, animações e paleta de cores própria
- **JavaScript puro (vanilla)** — lógica do jogo comentada em português, `localStorage` e WebAudio API

Nenhuma dependência externa: sem CDN, sem imagens, sem fontes da web. O favicon é um SVG embutido no próprio arquivo.

## Estrutura do projeto

```
jogo-2048/
├── index.html   # o jogo completo (HTML + CSS + JavaScript)
└── README.md    # este arquivo
```

## Autor

**Matheus Bayer** — professor de robótica, IA e programação.

- 🔗 Links: https://mattheusbayer.github.io/links/
- 🐙 GitHub: https://github.com/mattheusbayer

---

*Projeto feito para fins de estudo e portfólio. A mecânica de juntar números é a clássica do gênero; todo o código e o visual foram criados do zero para este repositório.*
