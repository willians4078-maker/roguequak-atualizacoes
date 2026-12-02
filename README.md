# RogueQuak · Atualizações

Jogo 2D top-down roguelike. Este repositório guarda o arquivo de versão que o jogo confere ao abrir o menu e os instaladores para Windows.

## Baixar o jogo

**[Baixar o instalador mais novo (Windows 10/11, 64 bits)](https://github.com/willians4078-maker/roguequak-atualizacoes/releases/latest/download/RogueQuak-Instalador-x64.exe)**

- Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo** (o instalador não tem assinatura digital).
- Instalar uma versão nova por cima da antiga mantém os saves.

## Como o aviso de atualização funciona

Ao abrir o menu, o jogo lê o arquivo [`versao.json`](versao.json). Se a versão de lá for maior que a do jogo, aparece o cartão **"Atualização disponível"** com as novidades e o botão **Baixar**.

## Como lançar uma versão nova

1. No projeto do GameMaker, mude `GAME_VERSION` em `scripts/scr_update_check` (ex.: `"1.2.0"`) e a versão em *Game Options → Windows* (ex.: `1.2.0.0`).
2. Gere o instalador em *Build → Create Executable → Package as Installer* (a opção **sem ARM64**) com o nome `RogueQuak-Instalador-x64.exe`.
3. Crie um Release em *Releases → Draft a new release*: tag `v1.2.0`, título `RogueQuak 1.2.0`, anexe o instalador e publique.
4. Edite o `versao.json` aqui (ícone de lápis): troque `"version"` e as `"notes"` (até duas aparecem no cartão do jogo).

O GitHub pode levar até uns 5 minutos para refletir a edição do `versao.json`.
