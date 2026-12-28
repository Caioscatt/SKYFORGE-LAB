<p align="center">
  <img src="docs/img/logo.png" width="120" alt="Logo di SKYFORGE LAB">
</p>
<h1 align="center">SKYFORGE LAB</h1>
<p align="center"><b>Disegna. Simula. Lancia.</b><br>Disegna un razzo sonda, costruiscilo in 3D, fallo volare e ricevi un report completo. Tutto in un programma.</p>
<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/Caioscatt/SKYFORGE-LAB?label=versione&color=3E6BF2" alt="Ultima versione"></a>
  <img src="https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-1c2b4a" alt="Windows, macOS, Linux">
  <img src="https://img.shields.io/badge/lingue-Italiano%20%7C%20English-1c2b4a" alt="Italiano e inglese">
</p>
<p align="center"><a href="README.md">English</a> · <b>Italiano</b></p>

<p align="center"><img src="docs/img/hero.gif" width="800" alt="SKYFORGE LAB in azione: disegno, CAD 3D, volo, aerofreni e Monte Carlo"></p>

<p align="center"><a href="docs/presentation.mp4">▶ Guarda la presentazione (1:19, in inglese)</a></p>

## Scaricalo

Si scarica dall'**[ultima versione](../../releases/latest)**.

| Il tuo computer | File | Come si installa |
|---|---|---|
| Windows 10 / 11 | `SKYFORGE_Setup_….exe` | Doppio clic e scegli la cartella |
| macOS, Linux | `SKYFORGE_…_Mac_Linux.zip` | Estrai lo zip, apri il Terminale, scrivi `bash ` e trascina dentro `installa_mac.command` o `installa_linux.sh` |

Per installarlo serve internet. Python e le librerie li mette lui.
Windows può dire "autore sconosciuto", perché l'installazione non è firmata con un certificato a pagamento: premi **Ulteriori informazioni → Esegui comunque**.

### Serve una chiave

SKYFORGE LAB funziona con una chiave personale, una per computer.

1. Installalo. Il programma mostra il **codice del computer** (tipo `ABCD-EFGH-2345`).
2. Mandami il codice e il tuo nome. La mia e-mail è sul mio profilo GitHub: **[@Caioscatt](https://github.com/Caioscatt)**.
3. Incolla la chiave che ti rispondo. Fatto, e funziona anche senza internet.

Senza chiave puoi comunque aprirlo e guardarti intorno.

## Cosa fa

| | |
|---|---|
| **Disegno** | Disegni il razzo pezzo per pezzo, oppure dai una quota e il programma te ne propone uno. Stadi, booster laterali, grappoli di motori, aerofreni. Apre ed esporta i file `.ork` di OpenRocket |
| **Pezzi veri** | Motori in commercio, un catalogo di pezzi pronti in cui cercare, viti e flange, i tuoi file STEP |
| **CAD 3D e 2D** | Tutto il razzo in 3D, fino alle viti, con esportazione STEP e tavole |
| **Volo** | Un motore di volo suo mentre disegni, RocketPy per i voli a 6 gradi di libertà e il Monte Carlo |
| **Controlli** | Stabilità di ogni stadio, flutter delle pinne, carichi, giunti, calore, uscita dalla rampa, regole delle gare |
| **Volo 3D** | Guardi il lancio sul terreno vero, con distacchi e paracadute, e lo salvi come video |
| **Masse pesate** | Scrivi quanto pesano davvero i pezzi: massa, baricentro, margine e quota si aggiornano |
| **Versioni** | Salvi le versioni di un razzo e ne confronti due fianco a fianco |
| **Voli veri** | Carichi i dati del computer di volo e li confronti con la simulazione |
| **Lezioni** | Dieci video brevi su come funziona un razzo, coi sottotitoli in italiano e inglese |

<table>
<tr>
<td width="50%"><img src="docs/img/builder.png" alt="SKYFORGE Builder con un razzo in 3D"><br><sub>SKYFORGE Builder: i numeri cambiano mentre disegni</sub></td>
<td width="50%"><img src="docs/img/versions.png" alt="Due versioni di un razzo a confronto"><br><sub>Due versioni a confronto: cosa è cambiato e quanto conta</sub></td>
</tr>
<tr>
<td><img src="docs/img/masses.png" alt="Tabella delle masse pesate"><br><sub>Masse pesate</sub></td>
<td><img src="docs/img/lessons.png" alt="La pagina delle lezioni"><br><sub>Dieci lezioni, partendo da zero</sub></td>
</tr>
</table>

## Quanto è preciso

L'ho controllato su **26 voli veri** con motori in commercio, presi dagli esempi di RASAero II, da 1.090 m a 17.243 m e fino a Mach 3. L'errore medio sulla quota è circa il **7%** (6,5% o 7,3%, secondo la finitura che scegli) e 21 voli su 26 stanno entro il 10%. RASAero II sugli stessi voli fa 6,5%. La tabella completa è nella Guida del programma.

Sono stime. Controlla sempre il progetto, segui le regole del campo di lancio e fallo rivedere a chi ha esperienza prima di volare.

## Aggiornamenti

Quando esce una versione nuova, la Home mostra le novità e il pulsante **Aggiorna adesso**. Il programma controlla la firma dell'autore, cambia i file e si riapre. Razzi, progetti, impostazioni e chiave restano com'erano. Se qualcosa va storto torna alla versione di prima. Il controllo si spegne in Impostazioni.

## Licenza e ringraziamenti

© 2026 Caio Scattolini, sviluppato per **Aurora Rocketry**, il team studentesco di razzi dell'Università di Bologna. Non è un programma open source: le condizioni sono in [LICENZA.txt](LICENZA.txt). In breve: si usa con la propria chiave, non si può ridistribuire e non ha garanzia.

SKYFORGE LAB lavora con [RocketPy](https://github.com/RocketPy-Team/RocketPy) (MIT) e [three.js](https://threejs.org) (MIT), e può usare OpenRocket e RASAero II se li hai. Ognuno ha la sua licenza e i suoi autori.
