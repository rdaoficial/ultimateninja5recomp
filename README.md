# Ultimate Ninja 5 para Windows x64

Protótipo para executar **Ultimate Ninja 5** no Windows x64 usando o runtime do PS2 Web Recomp. A execução não depende do PCSX2.

> O projeto não inclui o jogo. É necessário fornecer sua própria ISO compatível.

## Como executar

1. Abra `Portable/Launcher.exe`.
2. Selecione uma ISO do jogo quando solicitado.
3. Escolha as configurações gráficas e inicie.

A ISO deve ser da versão europeia, no formato ISO 9660, conter `SYSTEM.CNF` e corresponder ao executável `SLES_556.05`. O launcher verifica esses dados e o SHA-256 do ELF; isso não significa que todos os arquivos da ISO sejam verificados.

Mantenha a pasta `Portable` em um local com permissão de escrita. O caminho da ISO fica salvo em `Portable/iso.txt`. Os dados do cartão de memória virtual ficam em `saves/un5.ps2`; faça uma cópia de segurança antes de trocar ou atualizar arquivos do projeto.

## Recursos gráficos

- Renderização por CPU ou aceleração experimental por GPU (WebGPU).
- Resolução interna em 1×, 2× ou 3×. O modo CPU oferece apenas 1×.
- Proporção 4:3 ou 16:9.
- Modos de saída PAL a 50 Hz, 60 Hz suave e 60 Hz acelerado.
- Opções de altura da janela: 720, 900, 1080 ou 1440 linhas. Em tela cheia, a saída acompanha a resolução do desktop; `F11` alterna os modos.

### Modos de frequência

| Modo | Descrição |
|---|---|
| **50 Hz PAL original** | Mantém a frequência original do jogo. |
| **60 Hz suave** | Mantém a simulação e o áudio no ritmo PAL e suaviza a apresentação. Requer WebGPU e pode gerar rastros em movimentos rápidos. |
| **60 Hz acelerado** | Executa a simulação a 60 Hz e pode acelerar a luta em cerca de 20%. |

A proporção 16:9 amplia o campo de visão 3D, mas pode esticar a interface e os vídeos. Use 4:3 para preservar a proporção original.

Se a opção de GPU causar tela preta ou instabilidade, feche o jogo, desative a aceleração por GPU e tente novamente.

## Controles

| Tecla | Ação |
|---|---|
| Setas | Direcional |
| `Z` / `X` / `A` / `S` | Cruz / Círculo / Quadrado / Triângulo |
| `Enter` / `Backspace` | Start / Select |
| `Q` / `W` / `1` / `2` | L1 / R1 / L2 / R2 |
| `I` / `J` / `K` / `L` | Analógico esquerdo |
| `8` / `4` / `5` / `6` | Analógico direito |
| `F11` | Alternar tela cheia |

## Compilação

O ambiente de desenvolvimento utilizado inclui:

- Windows x64;
- Visual Studio com ferramentas C++ e Clang x64;
- CMake e Ninja;
- Python 3;
- SDL2 em `deps/SDL2-2.32.10`.

Scripts disponíveis:

- `build.ps1`: compila apenas o launcher.
- `rebuild.ps1`: recompila o runtime e o executável. Pode receber `-Iso` com o caminho absoluto da ISO; sem esse argumento, usa o caminho salvo em `Portable/iso.txt`.
- `test.py`: executa um teste sem janela usando a ISO configurada no launcher. Exemplo: `python test.py 660 --pal`.

Feche o jogo antes de recompilar. Os caminhos e ferramentas acima refletem o ambiente de desenvolvimento usado no projeto e podem exigir ajustes em outras máquinas.

## Estado e limitações

O projeto ainda é um protótipo. A inicialização e o início de uma luta foram testados, mas nem todas as situações do jogo foram verificadas. Áudio nos alto-falantes, controle físico, gravação e retomada de progresso e conclusão de uma partida ainda precisam de validação.

A aceleração por GPU e os modos de 60 Hz também podem apresentar diferenças conforme a cena e o hardware. Os resultados de testes locais não garantem o mesmo desempenho em outros computadores.

## Créditos e base técnica

Baseado em [PS2 Web Recomp](https://github.com/snuri00/ps2-web-recomp), revisão `36006f7`, com modificações específicas para Windows registradas em `windows.patch` e já aplicadas em `upstream`.

O pacote `wgpu-native` utilizado é da versão [v29.0.1.1](https://github.com/gfx-rs/wgpu-native/releases/tag/v29.0.1.1).

## Aviso sobre arquivos do jogo

A ISO, os arquivos extraídos do jogo, os caches e os dados pessoais não devem ser incluídos em commits ou distribuições do projeto. Compartilhe apenas os arquivos de código e os componentes que você tem autorização para distribuir.
