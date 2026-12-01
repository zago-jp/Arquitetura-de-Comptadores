# Arquitetura de Computadores

Atividades de Arquitetura de Computadores em Assembly RISC-V, organizadas em [`arquitetura2025/`](arquitetura2025/).

| Atividade | Conteúdo |
| --- | --- |
| [Jogo em Assembly](arquitetura2025/joguinho/) | Código-fonte, layout, binário em formato HEX e arquivos de compilação para o Emulsiv |
| [Lista 1](arquitetura2025/lista1/) | Enunciado e cinco programas em formato HEX |

Para abrir o jogo no Emulsiv, carregue [`jogo.hex`](arquitetura2025/joguinho/jogo.hex). No jogo, use as teclas minúsculas `w`, `a`, `s` e `d` para mover o ponto vermelho pelo caminho branco. O objetivo é chegar à saída no lado direito do mapa. Um movimento contra a parede encerra a partida.

![Labirinto em execução no bitmap do emulsiV](arquitetura2025/joguinho/jogo-emulsiv.jpg)

O [código em Assembly](arquitetura2025/joguinho/jogo.s) contém as rotinas de leitura do teclado, desenho do mapa e atualização da pontuação. Para gerar o arquivo HEX a partir do fonte, siga o [guia de compilação](arquitetura2025/joguinho/README.md).
