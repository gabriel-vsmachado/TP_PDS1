# SeaQuest — Trabalho Prático de PDS-1 (UFMG)

Este repositório contém o desenvolvimento do **Trabalho Prático da disciplina de Programação e Desenvolvimento de Software 1 (PDS-1)**, do curso de **Engenharia de Computação da Universidade Federal de Minas Gerais (UFMG)**.

O projeto consiste na implementação de um jogo inspirado no clássico *SeaQuest* em **linguagem C** utilizando a biblioteca gráfica e multimídia **Allegro 5**. Ao longo do trabalho prático, são aplicados conceitos fundamentais de programação estruturada, modularização, manipulação de structs e arrays, detecção de colisões, controle de fluxo e estados do jogo, gerenciamento de recursos (como fontes, áudio e persistência de recordes) e compilação automatizada via `Makefile`.

## Estrutura do projeto

- `SeaQuest.c`: código-fonte principal do jogo.
- `Makefile`: automação de compilação (`make`, `make clean`) usando `gcc` e `pkg-config` para as bibliotecas do Allegro 5 (`allegro-5`, `allegro_font-5`, `allegro_ttf-5`, `allegro_primitives-5`, `allegro_image-5`, `allegro_audio-5`, `allegro_acodec-5`) e `-lm`.
- `arial.ttf`: fonte utilizada para renderização de textos na tela.
- `delphinus_delphis.ogg`: faixa de áudio em loop (quando presente no diretório de execução).
- `record.txt`: arquivo para persistência do recorde de pontuação.

## Dependências

Em sistemas baseados em Debian/Ubuntu, instale os pacotes de desenvolvimento do Allegro 5 (incluindo `liballegro-audio5-dev` e `liballegro-acodec5-dev`) e o `pkg-config`.

## Como compilar e executar

A partir da pasta do projeto:

```bash
make clean && make
./seaquest
