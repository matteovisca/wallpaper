# Wallpaper

Collezione personale di wallpaper di Matteo (repo git, remote `matteovisca/wallpaper`).

## Struttura
- Root: wallpaper in uso, che rispecchiano il gusto attuale.
- `Old/`: archivio di immagini lontane dal gusto attuale (meme, citazioni, loghi, foto anni 2010). Non cancellarle.
- `.rename-map.tsv`: nome originale → nome attuale delle rinomine di dicembre 2026. Per `Old/` è l'unico modo per risalire ai nomi originali, perché quei file non sono tracciati da git.

## Nomi dei file
`categoria-soggetto-dettagli.ext`, in minuscolo con i trattini (es. `lofi-pixel-alley-lanterns.jpg`).
Categorie in uso: `lofi`, `cyber`, `city`, `landscape`, `space`, `minimal`, `retro`, `abstract`, `art`.

## Gusto attuale (dicembre 2026)
Notturno, distopico, solitario, malinconico, un po' informatico, stile lo-fi:
- sagome sole di notte, vie giapponesi buie, pioggia, luna rossa;
- pixel art molto dettagliata;
- stanza da hacker disordinata con la città al neon dietro la finestra (riferimento: `cyber-hacker-room-night.jpg`).

Scarta di solito: minimal/flat puro, synthwave a griglia, scene viola troppo sature, personaggi anime in posa, render 3D "puliti", scene vuote senza atmosfera.

## Dove cercare
**Wallhaven**, con l'API pubblica e senza chiave per i contenuti SFW:
`https://wallhaven.cc/api/v1/search?q=<query>&categories=110&purity=100&sorting=favorites&atleast=1920x1080&ratios=16x9&page=N`
- Query che hanno funzionato: `pixel art night`, `pixel art cyberpunk`, `japanese street night`, `lofi night`, `alley night rain`, `dark city rain`, `silhouette night city`, `red moon`, `cyberpunk room`.
- Le anteprime sono su `https://th.wallhaven.cc/lg/<id[0:2]>/<id>.jpg`; il file originale è nel campo `path` della risposta.
- `q=like:<id>` risponde 403 senza account.
- Il limite è di circa 45 richieste al minuto: metti una pausa (`sleep 2`) tra una query e l'altra.

**Pinterest** non funziona in automatico: le pagine dei pin sono vuote senza login, e chiamare gli endpoint interni non è ammesso. Si potrebbe passare dal browser dell'utente con Claude in Chrome, ma non è mai stato provato.

## Flusso di lavoro
1. Cerca circa 30-36 candidati e scarta gli ID già visti.
2. Crea una griglia di anteprime con ffmpeg (`xstack`) e guardala, poi scegline circa 10.
3. Scarica le immagini scelte in `tmp/`, già rinominate. L'utente cancella quelle che non gli piacciono.
4. Quando dice "portale dentro" o "sistemali", sposta in root senza sovrascrivere nulla e rimuovi `tmp/`.

Trappole di zsh: una variabile chiamata `path` sovrascrive `PATH`; `$k:layout` viene letto come modificatore (usa `${k}`); un glob senza risultati genera un errore.
