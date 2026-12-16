# Meteo App

Una semplice app meteo in JavaScript: scrivi il nome di una città e ottieni le condizioni attuali e le previsioni dei prossimi 5 giorni, in un formato facile da leggere. I dati arrivano da [Open-Meteo](https://open-meteo.com/), un servizio gratuito che non richiede chiave API.

Il progetto è stato realizzato con il supporto di strumenti di intelligenza artificiale, usati per progettare la struttura, scrivere e migliorare il codice e preparare la documentazione. Un breve riassunto del lavoro è in [`docs/Meteo-App-Riassunto.docx`](docs/Meteo-App-Riassunto.docx).

## Cosa fa

L'app trasforma il nome di una città in un riepilogo meteo: converte il nome in coordinate geografiche, interroga il servizio meteo e mostra i dati con descrizioni in italiano al posto dei codici numerici.

**Funzionalità**

- Ricerca per nome di città, in qualsiasi parte del mondo
- Temperatura attuale e percepita, umidità e vento
- Previsione a 5 giorni con minime, massime e probabilità di pioggia
- Indicatore di caricamento e messaggi chiari per campo vuoto, città non trovata ed errori di rete
- Cache di un'ora: una ricerca ripetuta non rifà la richiesta, e senza connessione vengono mostrati gli ultimi dati disponibili con un avviso
- Versione da terminale, per usare le stesse funzioni senza browser

**Esempio di risultato** (versione da terminale)

```
Previsioni a 5 giorni per Imola (Italia)
Adesso: ☁️ 7°C (percepita 5°C), coperto

☁️ Oggi            Coperto                  4° /  9°  pioggia 10%
🌧️ Domani          Pioggia debole           4° /  8°  pioggia 80%
⛅ Giovedì 17 dic  Parzialmente nuvoloso    0° /  8°  pioggia 20%
☀️ Venerdì 18 dic  Sereno                   1° / 10°  pioggia 0%
⛈️ Sabato 19 dic   Temporale                7° / 12°  pioggia 90%
```

I valori dell'esempio sono di prova: i dati reali cambiano a ogni richiesta.

## Come navigare il progetto

```
meteo-app/
├── index.html            # pagina dell'app web
├── css/
│   └── style.css         # stile (con tema chiaro e scuro automatico)
├── js/
│   ├── main.js           # punto di ingresso: collega form, API e interfaccia
│   ├── api.js            # chiamate a Open-Meteo (città e previsioni)
│   ├── cache.js          # cache di un'ora, adatta a browser, Node e React Native
│   ├── ui.js             # unico file che modifica la pagina (DOM)
│   └── utils.js          # codici meteo → testo e icona, formattazione date
├── cli/
│   ├── previsione.mjs    # previsione a 5 giorni da terminale
│   └── meteo.mjs         # temperatura di più città con una sola richiesta
├── tests/
│   └── meteo.test.js     # test automatici (senza rete)
├── docs/
│   └── Meteo-App-Riassunto.docx
├── package.json
├── .gitignore
├── LICENSE
└── README.md
```

Se vuoi capire il codice, il percorso più breve è `main.js` → `api.js` → `ui.js`. Le chiamate di rete stanno solo in `api.js` e `cli/meteo.mjs`, la manipolazione della pagina solo in `ui.js`.

## Come eseguire il codice

### App web

Serve un server locale, perché il browser non carica i moduli JavaScript (`import`) da un file aperto direttamente.

**Con VS Code:** installa l'estensione **Live Server**, poi fai clic destro su `index.html` e scegli **Open with Live Server**.

**Da terminale** (nella cartella del progetto), con uno di questi comandi:

```bash
python3 -m http.server 8000     # poi apri http://localhost:8000
npx serve .                      # richiede Node.js
```

Scrivi una città (per esempio `Imola`), premi **Cerca** o Invio e leggi il risultato.

### Versione da terminale

Richiede [Node.js](https://nodejs.org/) 18 o successivo. Non c'è nulla da installare.

```bash
node cli/previsione.mjs Imola               # previsione a 5 giorni
node cli/meteo.mjs Imola Roma "New York"    # temperatura di più città
```

### Test

```bash
npm test
```

I test usano risposte simulate: non richiedono connessione a internet.

## API esterne utilizzate

Un solo fornitore, [Open-Meteo](https://open-meteo.com/), con due servizi:

| Servizio | Endpoint | Scopo |
| --- | --- | --- |
| Geocoding | `https://geocoding-api.open-meteo.com/v1/search` | Trova le coordinate di una città |
| Forecast | `https://api.open-meteo.com/v1/forecast` | Restituisce meteo attuale e previsioni |

Open-Meteo non accetta il nome di una città nell'API meteo, quindi l'app fa due richieste in sequenza:

```
nome città → geocoding → latitudine e longitudine → previsioni → interfaccia
```

La richiesta chiede solo le variabili che vengono mostrate, per ridurre i dati scaricati. Il servizio è gratuito per uso non commerciale; per usi diversi controlla le condizioni sul loro sito.

## Come contribuire

1. Fai un fork del repository e crea un branch (`git checkout -b feature/nome`).
2. Prova le modifiche in locale ed esegui `npm test`.
3. Fai commit con messaggi chiari e apri una pull request verso `main`, spiegando cosa cambia e perché.

Per segnalare un problema apri una issue indicando cosa ti aspettavi, cosa è successo e, se possibile, la città cercata. Mantieni la separazione dei ruoli (rete in `api.js`, pagina in `ui.js`) e discuti in una issue prima di aggiungere dipendenze.

## Possibili sviluppi

- Cambio di unità (°C / °F, km/h / mph)
- Ricerca tramite geolocalizzazione del browser
- Pulizia automatica delle voci di cache scadute
- Più risultati per città con lo stesso nome

## Crediti e licenza

- Dati meteorologici: [Open-Meteo](https://open-meteo.com/), licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Se pubblichi l'app, cita la fonte.
- Codice distribuito con licenza MIT: vedi [`LICENSE`](LICENSE).
