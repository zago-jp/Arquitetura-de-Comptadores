# Jogo de labirinto em RISC-V

## Jogar no emulsiV

1. Baixe [jogo.hex](jogo.hex) pelo botão **Download raw file** do GitHub. Abra o [simulador emulsiV](https://eseo-tech.github.io/emulsiV/).
2. Abra o arquivo HEX pelo botão de pasta do simulador e clique em **Run**. Com a animação desativada, o mapa aparece mais rapidamente em **Bitmap output**.
3. Use a entrada de teclado do simulador e pressione `w`, `a`, `s` e `d` minúsculos. Conduza o ponto vermelho da borda esquerda até a saída na direita. Um passo fora do caminho encerra a rodada.

![Mapa carregado do HEX, com a posição inicial em vermelho](jogo-emulsiv.jpg)

Em [jogo.s](jogo.s), `read_input` lê o teclado. `update_game` calcula a próxima posição, verifica se ela pertence ao caminho e atualiza a pontuação. Na saída, o jogo escreve `VICTORY! SCORE:` e os pontos na saída de texto. Uma colisão produz `GAME OVER! SCORE:`.

## Recompilar

O [Makefile](Makefile) usa GNU Make, o compilador `riscv64-unknown-elf-gcc` e o utilitário `riscv64-unknown-elf-objcopy`. No terminal que fornece essas ferramentas, execute `make` nesta pasta. O linker usa [emulsiv.ld](emulsiv.ld) e [startup.s](startup.s). O resultado é um arquivo Intel HEX com registros de endereço e dados, pronto para carregar no simulador.

[Documentação do emulsiV em português](https://eseo-tech.github.io/emulsiV/doc/pt_BR/)
