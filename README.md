# Bumbatz (online)

Jogo de artilharia por turnos, para PC e Xbox 360 (RGH/JTAG). Esta é a versão **online**: você entra com a sua conta
e joga com os outros testadores pelo servidor.

## Instalar no PC (Windows)

1. Baixe o **[Instalar-Bumbatz.exe](https://github.com/Pidiotto/bumbatz-online/releases/latest/download/Instalar-Bumbatz.exe)**.
2. Abra, escolha a pasta e clique em Instalar. Ele baixa a versão mais nova (uns 47 MB) e cria os atalhos
   "Bumbatz Online" na área de trabalho e no menu Iniciar.
3. O Windows pode mostrar "O Windows protegeu o computador": clique em "Mais informações" e depois em
   "Executar assim mesmo" (o jogo ainda não tem assinatura digital).

Depois disso, o próprio jogo procura uma versão nova toda vez que abre e se atualiza sozinho.

## Xbox 360

Baixe da [última versão](https://github.com/Pidiotto/bumbatz-online/releases/latest) o `default.xex` e o `bumbatz-x360.pak`.
No console, ponha os dois em uma pasta (por exemplo `Hdd1:/Games/BUMBATZ/`), com o `.pak` renomeado para
`bumbatz.pak`. O jogo também se atualiza sozinho ao abrir, com o console na internet.

## Conta e servidor

- Para criar a conta você precisa de um **código de convite**: peça para quem te mandou o jogo.
- O servidor fica no PC de quem organiza os testes. Se ele estiver desligado, o jogo avisa que não conseguiu
  conectar (o Treino funciona sem servidor).
- A conexão passa por um servidor MQTT público só como ponte e vai cifrada de ponta a ponta: ninguém no meio
  consegue ler ou alterar o que o jogo manda.

## Achou um problema?

No PC, aperte **F12** dentro do jogo, escreva o que aconteceu e envie.
