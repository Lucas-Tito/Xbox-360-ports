# Port sem decomp: recompilação estática

Anotações de 20/12/2026 sobre como foi feito o port do God of War Collection (PS Vita) para o Xbox 360:
https://github.com/rogerzinho9/gow-collection-x360

## A ideia

Esse port não usa decomp. Ele usa **recompilação estática**: uma ferramenta lê o executável ARM do jogo
(descriptografado da cópia do próprio usuário) e traduz cada função, instrução por instrução, para C. Esse C é
compilado com o GCC de PowerPC do xsdk e vira um `.xex` sem assinatura, que roda em console RGH/JTAG.

Ninguém precisa entender a lógica do jogo para isso funcionar. O C gerado só imita a CPU original: cada função
mexe numa struct com os registradores e as flags do ARM, e a memória do Vita vira um bloco de memória dentro do
processo. É a mesma família do N64Recomp e do XenonRecomp.

## As peças

- **Recompilador**: Nativ (o README também chama de VitaRecompiler). Ele não está no repositório e não achei
  uma versão pública. Gera milhões de linhas de C, e cada XEX leva cerca de 45 minutos para compilar.
- **Correção da análise**: às vezes uma constante parecia endereço de código, então a análise cortava uma função
  em duas. O `tools/join_functions.py` junta de novo. Sem isso, os baús e os altares de save do GoW II
  sumiam.
- **Runtime (HLE, ou emulação de alto nível)**: a parte escrita à mão. Quando o código do jogo chama o sistema
  do Vita (kernel, threads, arquivos, controle, áudio NGS/ATRAC9, gráficos GXM), quem responde é código nativo
  do port (`runtime/vita/`).
- **Gráficos**: o port traduz a API gráfica do Vita (GXM) para a GPU do 360 (Xenos). Os shaders vieram de um
  port anterior para Android, que já estavam em SPIR-V. O `tools/spv2glsl.py` converte esse SPIR-V para GLSL,
  e o compilador do xsdk gera o microcódigo do Xenos. O shader que não converte cai num caminho por software.
- **Endianness**: o Vita é little-endian e o Xenon é big-endian. Toda leitura de memória inverte os bytes, e
  o `tools/vfp_big_endian.py` troca os índices dos registradores de ponto flutuante no C gerado.
- **Otimização em cima do C gerado**: vários scripts reescrevem o C antes de compilar. Eles passam argumentos
  em registradores em vez de memória, trocam as flags emuladas por comparações diretas, mantêm a matemática
  NEON em floats e agrupam leituras de float. Só essas mudanças reduziram o XEX de 38 para 18 MB.
- **Hooks**: algumas funções do jogo foram trocadas por código nativo (`tools/recomp_hooks.py`). O exemplo
  principal é o Bink. Decodificar vídeo recompilado dava uns 3 fps no console, então as cutscenes são
  convertidas antes para MPEG-1 e tocadas com pl_mpeg, enquanto o Bink continua cuidando do tempo e do som.
- **Build de teste em x86** (`host_test/`): roda o mesmo código no PC para depurar e para converter os vídeos.

Tudo indica que o autor já tinha o recompilador e o runtime de um projeto anterior (Android e um backend para o
Vita3K) e só adaptou para o Xbox. O repositório nasceu em 22/11/2026 e em menos de um mês o GoW 1 já dava para
zerar no console.

## Dá para modificar o jogo sem decomp?

Dá, mas o trabalho é outro. Com decomp você tem o código-fonte com nomes, structs e tipos, então mudar algo é
editar C legível. Com recompilação você tem funções com nome de endereço (`0x81016b18`) mexendo em registradores.
Para mudar algo, primeiro é preciso achar onde está, fazendo engenharia reversa (Ghidra, logs, comparação de
memória).

O **Ghidra** é uma ferramenta gratuita e de código aberto de engenharia reversa, feita pela NSA. Você abre o
executável (o ELF do jogo, por exemplo) e ele mostra o assembly e tenta reconstruir cada função como pseudo-C.
Dá para renomear funções e variáveis, definir structs e ver quem chama quem. É assim que se descobre qual endereço
é, por exemplo, a função que tira vida do personagem e onde vale fazer o hook. O IDA é a alternativa paga.
Os projetos de decomp também costumam começar nele e depois reescrevem o código à mão até compilar igual ao
original.

Depois de achar, você muda de um destes jeitos:

1. **Hook numa função**: injeta uma chamada para código nativo no começo de uma função recompilada, que pode
   rodar antes, mudar argumentos ou substituir tudo. O port faz isso com o Bink, o produto de matrizes e um bug
   do GoW II com nome nulo.
2. **Mudar o runtime**: tudo que passa pelo sistema é seu. O port se apresenta como PS TV para ganhar
   L2/R2/L3/R3, troca os ícones dos botões para os do Xbox e libera o jogo de 30 para 60 fps controlando o tempo
   do frame.
3. **Mudar os dados**: arquivos do jogo, fontes e textos. A tradução para PT-BR e espanhol foi feita reempacotando
   o `.psarc`.
4. **Mudar os shaders**: eles passam por conversão, então dá para corrigir ou trocar no caminho. O bug do olhar
   da Medusa foi corrigido assim.

O que fica difícil sem decomp é mudança grande de lógica (mecânica nova, modo novo, multiplayer local), porque
cada mudança exige entender código de máquina sem nome. O Zelda64Recomp (Majora's Mask via N64Recomp) tem um
sistema de mods que substitui ou faz hook em funções. Lá ajuda muito que o jogo também tem decomp, que dá os
nomes e as structs. Ou seja, recompilação e decomp se complementam: a recompilação faz rodar, e a decomp facilita
modificar.

## Para os meus ports

- Jogo sem decomp **não está fora** se houver recompilador para a plataforma de origem (N64Recomp, XenonRecomp,
  ps2recomp etc.), mas o runtime/HLE da plataforma original vira a maior parte do trabalho.
- Plataforma de origem ARM ou little-endian sempre vai pagar o custo da inversão de bytes no 360.
- Recompilar código "burro" fica lento no Xenon (load-hit-store); o ganho de fps desse port veio quase todo de
  reescrever o C gerado.
