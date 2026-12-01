# XM Gato

Gatinho unicórnio de pixel art que vive na barra de tarefas do Windows e voa pela tela toda: branquinho,
cabeção, chifre dourado, crina e rabo em tons pastel e asinhas de pena. Vomita arco-íris (o jato cai em
arco e vira uma poça colorida com brilhinhos) e deixa um rastro de brilhos quando voa.

E é meio motivacional: de vez em quando (ou clicando nele) solta uma frase sobre bater meta, cada uma
com uma carinha:
- "O SLA NÃO VAI BATER SOZINHO!" (patinha pro alto)
- "ESSES ENTREGADORES..." (pata na cara)
- "SHOPEE? O QUE É ISSO?" (se fazendo de bobo)
- "BORA BATER A META DE DS!" (pulinho animado)
- "SLA 100% OU NADA!" (chifre brilhando)
- "META DE DS NÃO ESPERA!" (apontando pra você)

Um arquivo só (`gato.exe`), sem GIF nem pasta junto. Windows 10/11 64 bits.

## Instalar (PowerShell)

```powershell
$ProgressPreference='SilentlyContinue'; $d="$env:LOCALAPPDATA\XM Gato"; Stop-Process -Name gato -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://github.com/xmtt1337/xm-gato/releases/latest/download/gato.exe" -OutFile "$d\gato.exe"; Start-Process "$d\gato.exe"
```

Rodar de novo o mesmo comando atualiza para a versão mais recente.

## Mouse e teclado

- **Clique direito em qualquer lugar da tela:** ele vai até lá (voando; perto da barra, correndo) e fica
  do lado do clique olhando pra você.
- **Alt+C+D** (as três juntas, em qualquer janela): ele vem, morde a setinha do mouse e leva pra outro canto
  ("PEGUEI!" ... "TOMA!"). De vez em quando, com o mouse parado, ele faz isso sozinho.
  Puxou o mouse de volta ou apertou um botão: ele larga na hora ("EI!").
- Os olhos seguem o cursor.
- Passar o cursor pra lá e pra cá em cima dele: carinho (ronrona e solta coraçõezinhos).
- Mexer o cursor rápido perto dele, lá embaixo: ele abaixa, rebola e dá o bote.
- Mouse parado muito tempo: ele dorme. Mexeu perto: acorda assustado.
- Clique: miau, vômito de arco-íris, voo, rolar... Arrastar: segura pelo cangote; arremessar: rodopia.
- Clique direito nele ou no ícone perto do relógio: menu com tudo, tamanho, atravessar cliques,
  iniciar com o Windows, e pra desligar "Vir até o clique direito" e "Pegar o cursor de vez em quando".

Observação: as teclas do Alt+C+D também chegam no programa aberto (no navegador, Alt+D seleciona a barra de
endereço).
