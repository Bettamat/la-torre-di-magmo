<div align="center">

# 🌋 La Torre di Magmo

**Un arcade in pixel art: scala la torre del vulcano, schiva i massi infuocati e conquista la Gemma di Fuoco!**

### [▶️ GIOCA ORA NEL BROWSER](https://GITHUB_USER.github.io/la-torre-di-magmo/)

<img src="img/title.png" alt="Schermata iniziale de La Torre di Magmo" width="512">

![HTML5](https://img.shields.io/badge/HTML5-Canvas-e34f26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-puro-f7df1e?logo=javascript&logoColor=black)
![Nessuna installazione](https://img.shields.io/badge/installazione-nessuna-2ea44f)
![PC e mobile](https://img.shields.io/badge/gioca%20su-PC%20%7C%20tablet%20%7C%20telefono-ff6a1a)

</div>

---

## 📖 La storia

Nel cuore di un vulcano si erge una torre di travi d'acciaio. In cima, **Magmo**, il golem di lava, custodisce la leggendaria **Gemma di Fuoco** e non ha nessuna intenzione di cederla.

Tu sei **Pip**, un piccolo minatore con l'elmetto giallo e tanto coraggio. Salta, arrampicati e schiva tutto ciò che Magmo ti scaglia contro per arrivare fino alla gemma!

<div align="center">
<img src="img/play.png" alt="Gameplay: Pip scala la torre mentre i massi rotolano" width="512">
</div>

## 👾 I personaggi

<div align="center">
<img src="img/cast.png" alt="Pip, Magmo, spirito di fuoco, masso, piccone e gemma" width="512">
</div>

| | Chi è | Cosa fa |
|---|---|---|
| 👷 | **Pip** | Sei tu! Corre, salta e si arrampica sulle scale. |
| 🗿 | **Magmo** | Il golem di lava in cima alla torre. Lancia massi infuocati, sempre più spesso. |
| 🪨 | **Masso infuocato** | Rotola lungo le travi e a volte scende dalle scale, soprattutto se sei sotto! |
| 🔥 | **Spirito di fuoco** | Nasce quando un masso cade nel calderone di lava e ti dà la caccia su per le scale. |
| ⛏️ | **Piccone** | Prendilo con un salto: per 10 secondi spacchi massi e spiriti. |
| 💎 | **Gemma di Fuoco** | Il traguardo. Raggiungila per conquistare la torre. |

## 🎮 Comandi

| Azione | Tastiera | Telefono / tablet |
|---|---|---|
| Muoversi | `←` `→` oppure `A` `D` | ◀ ▶ |
| Salire / scendere le scale | `↑` `↓` oppure `W` `S` | ▲ ▼ |
| Saltare | `Spazio` (oppure `Z` / `X`) | **SALTA** |
| Iniziare la partita | `Invio` | Tocca lo schermo |
| Pausa | `P` oppure `Esc` | — |
| Audio on/off | `M` | — |
| Solo musica on/off | `N` | — |
| Effetto TV retrò on/off | `C` | — |

## 🏆 Punteggio

| Azione | Punti |
|---|---|
| Saltare sopra un masso | **+100** |
| Raccogliere il piccone | **+100** |
| Spaccare un masso col piccone | **+300** |
| Spaccare uno spirito di fuoco | **+500** |
| Conquistare la torre | **+ il bonus rimasto** |
| Raggiungere 10.000 punti | **una vita extra** 🎁 |

> ⏱️ Il **bonus** parte da 5000 e scende col tempo: sbrigati! Se arriva a zero perdi una vita.
> Il **record** viene salvato nel browser.

<div align="center">
<img src="img/hammer.png" alt="Pip con il piccone affronta massi e spiriti di fuoco" width="400">
<img src="img/win.png" alt="Torre conquistata!" width="400">
</div>

## 🔁 Il ciclo di gioco

```mermaid
flowchart LR
    A([🎬 Titolo]) -->|Invio| B[🟡 PRONTI... VIA!]
    B --> C{🎮 Partita}
    C -->|Masso o fuoco ti colpisce<br/>oppure bonus a zero| D[💀 Perdi una vita]
    D -->|Ti restano vite| B
    D -->|Vite finite| E([GAME OVER])
    E -->|Invio| A
    C -->|Raggiungi la Gemma| F[💎 Torre conquistata!<br/>+ bonus]
    F -->|Livello successivo:<br/>più veloce e più spiriti| B
```

## 📈 Difficoltà crescente

Ogni torre conquistata alza la sfida:

- i massi rotolano **più veloci**
- Magmo li lancia **più spesso**
- possono esserci **più spiriti di fuoco** insieme (fino a 3)
- la **musica accelera** 🎵

## 🎨 Grafica e suono

- **Pixel art originale** disegnata nel codice: niente file immagine esterni
- **Luci e bagliori** su lava, massi, gemma e spiriti; fiumi di lava animati sullo sfondo
- **Effetti**: particelle, scintille, polvere, tremolio dello schermo, *hit-stop* sui colpi
- **Colonna sonora chiptune originale** con 3 brani (titolo, livello, piccone) generati in tempo reale con la Web Audio API
- **Effetto TV a tubo catodico** opzionale (tasto `C`)

## 💻 Giocare sul tuo computer

Non serve installare nulla:

1. Scarica il progetto (pulsante verde **Code → Download ZIP**) ed estrailo
2. Fai **doppio clic su `index.html`**
3. Si apre nel browser: buon divertimento! 🎉

Funziona anche **offline**.

## 🛠️ Come è fatto

Tutto il gioco sta in un unico file, [`index.html`](index.html), scritto in **HTML5 Canvas + JavaScript puro**, senza librerie esterne:

- risoluzione interna **256×256** ingrandita a pixel nitidi
- logica a **60 aggiornamenti al secondo** con timestep fisso (stessa velocità su ogni computer)
- piattaforme inclinate, scale, gravità e collisioni scritte da zero
- font pixel 3×5 disegnato a mano

Per rigenerare le immagini di questo README si può aprire il gioco con `#shot=title`, `#shot=play`, `#shot=hammer`, `#shot=win` o `#shot=cast` in fondo all'indirizzo.

---

<div align="center">

Fatto con ❤️ e pixel infuocati 🔥

</div>
