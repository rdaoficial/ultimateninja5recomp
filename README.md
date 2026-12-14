# Ultimate Ninja 5 para Windows x64

Abra Portable/Launcher.exe. Esta cópia local já aponta para a ISO usada nos testes. Para mudar de pasta, copie Portable inteira para um local com permissão de escrita e selecione a ISO novamente. O launcher usa o .NET Framework do Windows. As bibliotecas SDL2 e Visual C++ estão em runtime. Nenhum instalador separado foi necessário nesta máquina.

O launcher confere o disco ISO 9660, SYSTEM.CNF e o SHA-256 do ELF europeu SLES_556.05. Não verifica todos os arquivos do disco. Ao iniciar, extrai o ELF em cache, abre a ISO original em modo PAL e reserva saves/un5.ps2 para o cartão virtual. Faça backup do cartão antes de atualizar. O caminho da ISO fica em iso.txt.

## Vídeo

A opção Aceleração por GPU usa wgpu-native com uma superfície Win32 da janela SDL. O título indica WebGPU quando a apresentação é direta. Se houver tela preta, feche o jogo e desmarque a opção para renderizar na CPU. O launcher salva as opções em graphics.ini quando o jogo inicia e o registro da execução em ultimo-jogo.log. Se faltar wgpu_native.dll, usa o executável anterior ps2run-cpu.exe, que não inclui os módulos novos. O modo CPU normal usa o mesmo binário atualizado da GPU com PS2_GS=cpu.

Para medir a diferença, execute a partir da pasta PC-Port os comandos python bench.py gpu 660 e python bench.py cpu 660. Acrescente window para testar a janela oculta com áudio simulado. As medições em evidence comparam a compilação original CPU com a primeira compilação GPU antes da inclusão dos módulos adicionais. Os dois testes sem janela usam os mesmos comandos e capturam uma imagem a cada 60 quadros. As velocidades sem janela não representam o ritmo durante uma partida.

### Configurações gráficas do launcher

A configuração inicial usa WebGPU, 2×, 16:9, janela de 1280 × 720 e saída suave de 60 Hz. O launcher grava as preferências ao iniciar o jogo.

| Modo | Comportamento |
|---|---|
| 50 Hz PAL original | O jogo e a apresentação trabalham a 50 Hz. Escolha este modo se preferir evitar rastros. |
| 60 Hz Suave (ritmo PAL) | Mantém a simulação e o áudio no ritmo PAL. A GPU mistura quadros vizinhos para apresentar seis imagens a cada cinco quadros. Pode deixar rastros em movimentos rápidos. Nas cenas entrelaçadas conserva o desentrelaçamento. Requer apresentação direta WebGPU. Sem ela a saída volta a 50 Hz. |
| 60 Hz Acelerado | Aumenta a frequência da simulação para 60 Hz, o que pode acelerar a luta em 20%. |

A barra de título do modo suave mostra a taxa da simulação e a de apresentação separadas. A taxa de saída conta apresentações enviadas ao sistema de vídeo. Ela não mede a frequência física do monitor. UN5_PAL_DISPLAY mantém as 512 linhas da edição europeia.

- A resolução interna de 1×, 2× ou 3× afeta o desenho da GPU. No trecho de luta medido, os buffers capturados tinham 512 × 512, 1024 × 1024 e 1536 × 1536 pixels. As texturas e os vídeos continuam com os detalhes da ISO.
- A janela pode ter 720, 900, 1080 ou 1440 linhas. Em tela cheia, a saída acompanha o desktop. F11 alterna os modos. A opção de suavização atua na apresentação WebGPU.
- 16:9 amplia o campo de visão 3D. A interface 2D e vídeos podem aparecer alargados. Para preservar as proporções originais use 4:3. O arquivo Portable/runtime/wide.txt aplica em memória a correção de ElHecht para o CRC C071D4C1, adaptada de https://github.com/PCSX2/pcsx2_patches/blob/main/patches/SLES-55605_C071D4C1.pnach . A ISO permanece intacta.
- Para priorizar a regularidade em cenas com efeitos, experimente 1×. O modo CPU só oferece 1×.

### Testes de desempenho com efeitos

As medições usam um estado local de luta, comandos programados, janela oculta de 1280 × 720 e áudio simulado, na Radeon RX 580 2048SP com Xeon E3-1230 v2. A sequência inclui comandos de arremesso, recarga e ataques. Não cobre todos os especiais. O teste detalhado da GPU com PS2_GPU_PROFILE foi interrompido por falta de memória. Os testes comparativos usam apenas tempos no host, sem aquele perfilador.

Em evidence/fx/resultados.csv, frame mede intervalos no início da apresentação, e display mede os instantes após enviar a imagem ao sistema. Em cada série são descartados os 60 primeiros intervalos. Compare before com final na coluna frame para o modo acelerado a 2×, com a mesma sequência de 780 quadros. A contagem de intervalos acima de 45 ms caiu de 127 para 4. A execução ainda teve picos isolados. As séries smooth-final (2×) e smooth-1x (1×) usam 650 quadros PAL e mantêm suavização de bordas. Para repeti-las no diretório PC-Port use python fx.py ps2run smooth-reteste 2 650 e troque 2 por 1 para 1×. O programa usa upstream/build/win/ps2run.exe e grava um log separado em evidence/fx.

A versão anterior e suas configurações foram preservadas em backup-hd. Mantenha saves intacta ao trocar de versão.

## Teclado

| Teclas | Controle |
| --- | --- |
| Setas | Direcional |
| Z / X / A / S | Cruz / Círculo / Quadrado / Triângulo |
| Enter / Backspace | Start / Select |
| Q / W / 1 / 2 | L1 / R1 / L2 / R2 |
| I J K L | Analógico esquerdo |
| 8 4 5 6 | Analógico direito |
| F11 | Alternar tela cheia |

## Estado do protótipo

O executável Windows contém código recompilado do jogo. Use localmente com sua cópia. O launcher separado não transforma o executável em um pacote livre de conteúdo do jogo. Evite compartilhar a pasta de desenvolvimento, a ISO, os arquivos gerados, o cache e os dados pessoais.

A execução dispensa PCSX2. O runtime do PS2 Web Recomp ainda simula hardware do PS2 e pode interpretar instruções. A inicialização e o começo do combate foram testados com comandos programados. Áudio nos alto-falantes, controle físico, gravação e retomada de progresso e o fim de uma partida ainda não foram validados.

## Desenvolvimento

Base em https://github.com/snuri00/ps2-web-recomp revisão 36006f7, com mudanças locais registradas em windows.patch. O patch já está aplicado em upstream. Inclui ajustes de compilação clang-cl, janela SDL e chamadas 20 e 21 de sifcmd para o despacho manual de RPC. A revisão original está no histórico Git de upstream.

- build.ps1 compila só o launcher.
- rebuild.ps1 usa a ISO em Portable/iso.txt ou o argumento -Iso com caminho absoluto. Requer a instalação local do Visual Studio em D, Clang x64, Ninja, CMake, Python 3 e deps/SDL2-2.32.10. Feche o jogo antes de recompilar.
- test.py é um teste sem janela que usa a ISO indicada em Portable/iso.txt e o executável portátil. Execute python test.py 660 --pal. O cartão de teste fica separado em upstream/games/un5/test.ps2. Imagens e logs ficam em upstream/games/un5. A pasta evidence contém registros das execuções já realizadas.

O pacote wgpu-native v29.0.1.1 para Windows x64 MSVC está em deps/wgpu. SHA-256 do ZIP oficial verificado em 7e67d7445c42aeb85e30f88930fd8d7d83ee769e3390aeb1ada75ebf3cf78132.
Fonte https://github.com/gfx-rs/wgpu-native/releases/tag/v29.0.1.1

O script modules.py lê BTL, ADV e ETC diretamente da ISO. A compilação aproveita as unidades originais e substitui a tabela de despacho pela tabela com os módulos. O launcher permite interpretação de trechos desconhecidos com PS2_INTERP=1. O script explore.ps1 deve ser usado dentro de upstream e deixa um dump local de memória em games/un5.

## Testes com a Radeon RX 580 2048SP

Na tela de título, a opção padrão foi Load Game. Para um cartão vazio, selecione New Game com a seta para cima e confirme com Z. Na seleção de modos, desça até Free Battle. Use Z para confirmar as escolhas de lutador, parceiro, modo de assistência, adversário e arena.

A janela Win32 oculta apresentou diretamente via WebGPU. O teste de 400 quadros iniciado no estado de luta registrou oito amostras entre 41,7 e 51 fps (evidence/fight-window.log). O teste utilizou áudio simulado. A tela de título apresentou uma faixa durante a transição de confirmação. Não se presume a mesma taxa de quadros para outras arenas e modos.

Para repetir a rota de combate, execute ../battle.ps1 a partir de upstream. O teste usa o cartão separado em games/un5 e atualiza capturas e logs locais. A correção de fechamento do arquivo de som está em runtime/src/iop/io.cpp e se limita aos descritores de disco do IOMAN. Os códigos VU1 encontrados nos testes são recompilados por rebuild.ps1 se os dados estiverem em games/un5/vu1.
O teste com o executável portátil desde a inicialização atingiu 6.960 quadros, com movimento, golpes e redução de vida. Veja evidence/combate.png e evidence/portable-6960.log.
