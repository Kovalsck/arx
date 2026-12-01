# ARX

Servidor offline de bolso no ESP32-S3. Fork do Jcorp Nomad, com interface em português, dashboards e funções novas.

- Fork: github.com/Kovalsck/arx (antes atlas-nomad). Cópia no T480: ~/Documents/arx
- Upstream (original): github.com/Jstudner/jcorp-nomad
- Licença: GPL-3.0-or-later (firmware, páginas, Nomad Tools) e CC BY-SA 4.0 (caixas `.stl`), conforme `LICENSING.md`. O ARX mantém as licenças e os créditos. Quem ganha um ARX tem direito ao código daquela versão: link para a release do fork na página "Sobre". Nome e logo "Jcorp Nomad" não vêm com a licença: usar o nome ARX, "baseado no Jcorp Nomad" pode.
- Notas no Obsidian (só no T480): ~/Documents/Obsidian/Atlas/04 Electronics/Nomad/Nomad.md. Plano geral: ~/Documents/Obsidian/Atlas/02 Home Lab/Plano - caixa única e kit de viagem.md.

## Fase atual

Planejamento. Nada de compilar, gravar ou montar até o dono pedir. Conversar sobre uso real, o que entra, o que sai e a dashboard.

## Branches

- `main`: espelho do upstream. Nunca recebe commit nosso. Atualizar só puxando do original.
- `arx`: linha principal do ARX. Recebe as novidades do original pela `main`.
- Trabalho novo: branch a partir de `arx` (ex.: `arx-viagem`, `arx-dashboard`), depois PR para `arx`.
- Regra para seguir o original sem conflito: acrescentar mais do que alterar. Tradução em arquivos separados, dashboards como páginas novas, funções removidas ficam desligadas por chave em vez de apagadas.

## Commits e PRs

- Sem `Co-Authored-By` nos commits e sem "Generated with Claude Code" nos PRs. Vale para qualquer sessão, inclusive na nuvem.
- Commits pequenos. Perguntar antes de push e de PR.
- Merge de PR: Squash and merge.

## Hardware

- 2 Waveshare ESP32-S3-LCD-1.47 (USB-A) e 2 ESP32-S3-LCD-1.47B (USB-C), sem solda. A USB-C precisa de `BOARD_USB_C = 1`.
- PC: ThinkPad T480, Zorin OS. Placa ligada por USB neste PC para gravar.
- Impressora: Ender 3 V2, OrcaSlicer, PLA, perfis conservadores, peças sem ponte e sem balanço.

## Objetivos

1. Compilar e gravar o firmware completo pela linha de comando (arduino-cli), com as versões de bibliotecas que o README exige.
2. Montar o cartão: Wikipedia em português (maxi), ZIMs de medicina e sobrevivência, livros, músicas, filmes em MP4, com o Nomad Tools no Linux.
3. Configurar: hotspot, Wi-Fi Mode no GL.iNet Beryl 7, senha de admin, upload pelo celular.
4. Desenvolver: interface em português, dashboards (status do aparelho, espaço no cartão, quem está conectado), outras ideias do dono.
5. Caixa impressa na Ender para as duas versões.

## Como trabalhar com o dono

- Português. Curto e direto, resposta primeiro. Sem travessão nem meia-risca.
- O dono é visual e não programa. Claude escreve e roda o código. Para ele: o que mudou, como testar e o que aparece na tela.
- Um passo por vez quando ele precisar agir (ligar placa, apertar BOOT, testar no celular).
- Um valor fixo por configuração, nunca faixa.
- Nada inventado: versão, pino, biblioteca ou link só depois de conferir no repositório ou na documentação oficial.
- Senhas novas: mostrar no chat e salvar só em ~/Documents/Obsidian/Atlas/02 Home Lab/Credentials.md. Nunca no repositório.
- Obsidian: ao terminar cada sessão no T480, atualizar "Nomad.md" (estado, decisões, próximo passo), apagando o que ficou velho. Na nuvem não há Obsidian: deixar o próximo passo na descrição do PR.

## Skills

Carregar antes de cada tipo de tarefa, quando existirem na sessão:
- planning: antes de qualquer função nova ou mudança grande.
- project-config: antes do primeiro comando no repositório.
- source-driven-development: pinos, bibliotecas, versões (esp32 board package, SdFat, Async TCP).
- git-sync: em todo commit, push e PR.
- debugging-and-error-recovery: placa não liga, cartão não monta, compilação ou upload falha.
- frontend e design-guide: interface web e dashboards.
- code-quality: revisar antes de cada commit.
- obsidian-notes: manter a pasta do projeto organizada.
- handoff: ao pausar, deixar o próximo passo no "Nomad.md".
