# Immobiliare Fides

**Portale immobiliare e gestionale per Torino e la Valle Po**<br>
Sviluppo full stack in TypeScript · React · Node.js · MySQL · Linux

[![Home di Immobiliare Fides con Torino al tramonto e il Monviso innevato sopra Paesana](assets/home.jpg)](https://www.immobiliarefides.com/)

<p align="center">
  <strong><a href="https://www.immobiliarefides.com/">Visita il sito ↗</a></strong> &nbsp; · &nbsp;
  <a href="https://www.immobiliarefides.com/torino">Immobili a Torino</a> &nbsp; · &nbsp;
  <a href="https://www.immobiliarefides.com/paesana">Immobili in Valle Po</a>
</p>

Ho progettato e sviluppato il portale pubblico e il gestionale di Immobiliare Fides, dalla modellazione dei dati al rilascio su Linux. La parte più delicata è tenere allineate **tre rappresentazioni dello stesso immobile**. L’agente modifica la scheda completa, il catalogo ne mostra una sintesi e chi ha già aperto l’annuncio deve poter vedere il nuovo prezzo.

Il progetto combina un’applicazione React, API REST in TypeScript e un flusso di eventi dal server. Le fotografie seguono un percorso distinto dai dati commerciali. Un’immagine può restare nella cache per mesi, mentre un cambio di prezzo deve raggiungere anche le pagine già aperte.

| Area | Approfondimenti |
| --- | --- |
| **Progettazione** | [Architettura](#architettura) · [Modello dei dati](#modello-dei-dati) · [API e validazione](#api-e-validazione) |
| **Applicazione** | [Frontend](#frontend) · [Aggiornamenti in tempo reale](#aggiornamenti-in-tempo-reale) · [Prestazioni](#prestazioni) |
| **Esercizio** | [Sicurezza](#sicurezza) · [Produzione](#produzione) |
| **Prodotto** | [Cataloghi](#cataloghi) · [Scheda immobile](#scheda-immobile) · [Mobile](#mobile) · [Richieste](#richieste) · [Gestionale](#gestionale) |

## Architettura

Il browser esegue una **single-page application**. Nginx serve i file generati da Vite e inoltra le richieste dinamiche al processo Node.js. Express espone le operazioni del portale e del gestionale, MySQL conserva i dati e Sharp elabora le fotografie sul server.

```mermaid
flowchart LR
    B["Browser<br/>React + TypeScript"] -->|HTTPS| N["Nginx"]
    N -->|HTML, JS, CSS| F["Build Vite"]
    N -->|HTTP| A["Node.js + Express"]
    A -->|Letture e scritture| D[("MySQL")]
    A -->|Elaborazione foto| S["Sharp"]
    S --> W["Immagini WebP"]
    A -.->|SSE| N
    N -.->|SSE| B
```

| Tecnologia | Responsabilità nel progetto | Motivo della scelta |
| --- | --- | --- |
| **React · React Router** | Cataloghi, dettaglio, moduli e navigazione | Riutilizzare le stesse interazioni nei due territori e assegnare un URL a ogni scheda |
| **TypeScript · Zod** | Tipi durante lo sviluppo e validazione a runtime | Individuare gli errori nel codice e controllare i dati che arrivano via HTTP |
| **Node.js · Express** | API REST, caricamenti e notifiche | Gestire richieste brevi e connessioni persistenti nello stesso ambiente TypeScript |
| **MySQL · JSON** | Dati comuni e caratteristiche variabili | Conservare una struttura interrogabile senza imporre a ogni immobile gli stessi attributi |
| **Sharp · WebP** | Ridimensionamento e codifica delle foto | Pagare il costo della conversione al caricamento e riutilizzare il risultato nelle visite successive |
| **Vite · Terser** | Build, suddivisione e minificazione del codice | Separare il codice delle pagine e ridurre la dimensione dei file distribuiti |
| **Nginx · PM2 · GitHub Actions** | Distribuzione HTTP, gestione dei processi e rilasci | Separare il ciclo di vita del processo Node.js dalla pubblicazione dei file statici |

## Modello dei dati

### Contratto e stato della trattativa

Nel catalogo di Torino un annuncio può avere contemporaneamente le etichette **Affitto** e **Affittato**. La prima esprime il tipo di contratto, la seconda l’esito della trattativa. Tenerle distinte consente di conservare lo storico e spiega perché il numero di annunci filtrati per contratto può superare quello delle proposte disponibili.

| Concetto | Domanda a cui risponde | Esempio dal portale |
| --- | --- | --- |
| Catalogo | Quale filiale segue l’immobile? | Paesana |
| Comune | Dove si trova la proprietà? | Sanfront |
| Contratto | Come si interpreta il prezzo? | Canone mensile per un affitto, importo complessivo per una vendita |
| Stato | La trattativa si è conclusa? | Un annuncio venduto resta consultabile |
| Media | Quale immagine identifica l’immobile? | La copertina scelta dall’agente nella galleria ordinata |

### MySQL e attributi variabili

Il modello abbina dati relazionali e campi JSON. Comune, prezzo e superficie ricorrono nelle operazioni di ricerca e ordinamento. Le informazioni tecniche hanno una distribuzione più irregolare. Per una baita possono essere rilevanti altitudine e accesso alle utenze, per un appartamento il piano e l’ascensore.

Il criterio progettuale è **come verrà interrogato il dato**. Un attributo descrittivo occasionale si presta a una struttura flessibile. Se diventa un filtro frequente, entrano in gioco il tipo, la gestione dei valori mancanti e il costo delle query. In MySQL, per esempio, si può estrarre un valore JSON in una colonna generata indicizzabile. La scelta richiede una verifica sul piano di esecuzione delle query effettive. [Documentazione MySQL sui campi JSON](https://dev.mysql.com/doc/refman/8.4/en/json.html).

<sub>La tabella descrive il dominio applicativo. Nomi delle colonne, indici e schema fisico appartengono al repository privato.</sub>

## API e validazione

### Dal modulo alla richiesta dell’agenzia

Il modulo di ricerca consente di indicare un budget minimo e massimo. È un buon esempio dei diversi controlli necessari tra interfaccia e persistenza.

1. **React** raccoglie i valori e fornisce un riscontro immediato vicino ai campi. Un importo mancante e un importo pari a zero hanno significati diversi.
2. **TypeScript** rende espliciti i tipi attesi nel codice. Un errore come passare una stringa a una funzione che accetta un numero può emergere già durante lo sviluppo.
3. **Express e Zod** controllano a runtime il corpo della richiesta. Un client può inviare dati diversi da quelli previsti dal modulo, anche quando il frontend è interamente tipizzato.
4. **Il gestionale** presenta la richiesta con i criteri raccolti e permette agli agenti di seguirne lo stato.

Il controllo di forma e quello di dominio rispondono a domande diverse. Due importi possono essere entrambi numerici e formare comunque un intervallo impossibile. L’esempio seguente illustra come esprimere questa regola con [Zod](https://zod.dev/basics) e ricavare il tipo dallo schema.

<details>
<summary><strong>Esempio TypeScript · Un intervallo di budget con estremi facoltativi</strong></summary>

Esempio didattico con valori già convertiti in numeri. I nomi dei campi sono illustrativi.

```ts
import { z } from "zod"

const budgetSchema = z.object({
  minimo: z.number().finite().nonnegative().optional(),
  massimo: z.number().finite().nonnegative().optional(),
}).refine(
  ({ minimo, massimo }) =>
    minimo === undefined || massimo === undefined || minimo <= massimo,
  { path: ["massimo"], message: "Il massimo deve essere almeno pari al minimo." },
)

type Budget = z.infer<typeof budgetSchema>

budgetSchema.safeParse({ massimo: 180000 }).success                  // true
budgetSchema.safeParse({ minimo: 200000, massimo: 180000 }).success  // false
```

</details>

## Frontend

### React e React Router

Le pagine `/torino` e `/paesana` cambiano fotografia, contesto geografico e insieme di annunci. Condividono le interazioni della griglia, il pannello dei filtri e la scheda di riepilogo. Questa separazione consente di intervenire sul comportamento di un filtro in entrambe le sezioni, mantenendo distinte le scelte grafiche delle filiali.

Nel frontend convivono tre tipi di stato con tempi di vita differenti.

| Stato | Esempio | Quando cambia |
| --- | --- | --- |
| **Navigazione** | Catalogo selezionato o identificativo in `/immobile/:id` | Apertura di un link, passaggio di pagina o navigazione nella cronologia |
| **Interfaccia** | Pannello mobile aperto, indice della foto, intervallo selezionato | Interazione locale dell’utente |
| **Dati del server** | Prezzo, dotazioni e stato della trattativa | Risposta delle API o aggiornamento pubblicato dall’agenzia |

Il vantaggio si vede quando cambia un prezzo. La selezione delle foto appartiene alla sessione di chi sta navigando, mentre il prezzo dipende dai dati pubblicati. Aggiornare la scheda e azzerare la navigazione sono due operazioni indipendenti.

### Vite, Terser e caricamento per pagina

Vite costruisce moduli separati per le pagine e il codice condiviso. Terser minifica il JavaScript di produzione. La compressione gzip riduce ulteriormente i byte inviati via HTTP. Ogni passaggio agisce su un costo diverso, dalla quantità di codice richiesta per una pagina al volume trasferito sulla rete.

Nella build osservata, home e catalogo di Paesana richiedono rispettivamente **3 e 4 file JavaScript**, di cui **2 in comune**. I file condivisi possono essere riutilizzati dalla cache. La suddivisione introduce anche richieste aggiuntive quando si apre una nuova sezione.

Il portale usa segnaposto durante il caricamento e anticipa la richiesta dei dati al passaggio del puntatore su un annuncio. Il prefetch può ridurre l’attesa dopo il clic, al costo di scaricare anche dati di schede che l’utente potrebbe ignorare.

## Aggiornamenti in tempo reale

### Dal gestionale alla scheda aperta

Immaginiamo che un agente modifichi il prezzo di un bilocale mentre un visitatore sta consultando il catalogo. Il prezzo può apparire nella griglia, nella scheda e tra i risultati di un filtro per budget. Cambiare soltanto il testo sulla scheda lascerebbe aperto il problema dell’appartenenza ai risultati.

```mermaid
sequenceDiagram
    participant G as Gestionale
    participant A as API Express
    participant D as MySQL
    participant B as Browser del visitatore
    B->>A: Apre il flusso SSE
    G->>A: Invia il nuovo prezzo via REST
    A->>A: Valida la modifica
    A->>D: Salva i dati
    D-->>A: Conferma la scrittura
    A-->>G: Conferma l'aggiornamento
    A-->>B: Notifica la variazione via SSE
    B->>B: Invalida i dati in cache interessati
    B->>A: Richiede i dati aggiornati
    A-->>B: Restituisce la versione corrente
```

Il diagramma rappresenta il flusso logico. L’evento segnala che una copia locale può essere obsoleta. La lettura tramite API restituisce il dato corrente e consente di riutilizzare il normale percorso di caricamento.

### Perché Server-Sent Events

| Meccanismo | Conseguenza per il catalogo |
| --- | --- |
| Polling periodico | Ogni browser interroga il server anche durante le ore senza modifiche. Un intervallo più breve aumenta il numero di richieste. |
| WebSocket | Offre comunicazione bidirezionale persistente. Le modifiche degli agenti dispongono già di un percorso REST. |
| **SSE con EventSource** | Tiene aperto un flusso HTTP dal server al browser e lascia alle API le operazioni di lettura e scrittura. |

Sul sito pubblico il browser apre una risposta `text/event-stream`. [EventSource](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) gestisce la riconnessione dopo un’interruzione. Il recupero degli eventi persi richiede una strategia ulteriore, per esempio rileggere i dati correnti alla riconnessione. È una distinzione importante quando un telefono torna online dopo aver perso il segnale.

Anche il proxy incide sulla latenza. Se accumula i dati prima di inoltrarli, una notifica piccola può arrivare in ritardo. Per questo il [buffering di Nginx](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering) è un punto da verificare separatamente per il flusso SSE e per le normali risposte JSON.

## Prestazioni

### Quanto pesa il catalogo di Paesana

In una visita a cache vuota, **le sole fotografie degli annunci pesavano circa 55 volte il JavaScript compresso**. Questa proporzione aiuta a decidere dove intervenire prima di ottimizzare ulteriormente la build.

| Risorsa osservata su `/paesana` | Quantità | Dimensione dei corpi HTTP |
| --- | ---: | ---: |
| JavaScript con gzip | 4 file | 81,3 kB |
| CSS principale con gzip | 1 file | 5,0 kB |
| Sfondo fotografico della pagina | 1 JPEG | 561,3 kB |
| Copertine degli immobili già caricate | 24 WebP | 4,45 MB |

<sub>Misura del 19 dicembre 2026 con Chromium, finestra da 1440 × 900 pixel e accesso diretto a /paesana. Campione raccolto circa 5 secondi dopo DOMContentLoaded, prima dello scorrimento. Valori decimali da Resource Timing, senza intestazioni HTTP. La tabella riporta risorse selezionate e non misura il tempo di rendering.</sub>

Tutte le **59 immagini** delle schede avevano `loading="lazy"`. Il browser ne aveva già caricate **24**, comprese alcune fuori dall’area visibile. Il caricamento differito lascia al browser la scelta di quanto anticipare il download. Il numero dipende dalla finestra, dalla rete e dal contenuto del catalogo.

<details>
<summary><strong>Ripetere la misura con gli strumenti di sviluppo del browser</strong></summary>

Aprire una nuova finestra privata, visitare [il catalogo di Paesana](https://www.immobiliarefides.com/paesana) e attendere circa cinque secondi senza scorrere. Eseguire il frammento nella console della pagina. Il codice legge le misure già registrate dal browser.

```js
const risorse = performance.getEntriesByType("resource")
  .filter(r => new URL(r.name).origin === location.origin)

const gruppi = {
  javascript: risorse.filter(r => r.initiatorType === "script"),
  foto: risorse.filter(r => new URL(r.name).pathname.startsWith("/uploads/properties/")),
}

console.table(Object.entries(gruppi).map(([gruppo, file]) => ({
  gruppo,
  richieste: file.length,
  byte: file.reduce((totale, r) => totale + r.encodedBodySize, 0),
})))
```

La somma usa `encodedBodySize`, ossia il peso del corpo dopo l’eventuale compressione HTTP. Una visita con cache già popolata può riutilizzare risorse senza trasferirne di nuovo il contenuto. Per confrontare due build vanno mantenuti costanti anche il catalogo e le dimensioni della finestra.

</details>

### Elaborazione e migrazione delle immagini

Quando un agente carica una foto, **Sharp** la ridimensiona e la converte in **WebP** sul server. L’elaborazione costa CPU durante la pubblicazione, ma il file ottenuto può servire molte visite. Per le immagini già presenti nel database ho realizzato una procedura ripetibile di conversione, mantenendo il sito online durante la migrazione.

La misura suggerisce un esperimento successivo. Servire alla griglia miniature dimensionate per la larghezza della scheda e confrontare i byte scaricati con la versione attuale, a parità di catalogo. Il controllo visivo andrebbe ripetuto anche su schermi ad alta densità.

### Cache e frequenza di aggiornamento

| Risorsa | Strategia | Conseguenza |
| --- | --- | --- |
| JavaScript e CSS della build | File con nome versionato e direttiva `immutable` con durata di un anno | Una nuova versione può cambiare URL, lasciando in cache i file invariati |
| WebP degli annunci | Nelle risposte osservate, `max-age=31536000` e `immutable` | Sostituire il contenuto allo stesso URL rischia di lasciare una foto precedente nella cache |
| Prezzi e stato dell’annuncio | Cache applicativa con invalidazione su evento | Una modifica può aggiornare i dati senza scaricare nuovamente tutti gli asset |
| Recensioni Google | Cache persistente e aggiornamento settimanale | Si riducono le chiamate esterne accettando un ritardo nella comparsa delle nuove recensioni |

La distinzione operativa è tra **invalidare i dati applicativi** e **rinnovare una risorsa HTTP**. Un evento SSE può far rileggere la scheda, ma se l’URL della foto è identico il browser può ancora usare la copia locale. [Guida alla cache HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching).

## Sicurezza

Il portale accetta richieste anonime dai moduli pubblici, mentre la modifica degli annunci richiede l’accesso al gestionale. I controlli si distribuiscono tra browser, API e configurazione del server.

| Punto di ingresso | Controllo | Responsabilità |
| --- | --- | --- |
| Accesso al gestionale | Hash delle password, token firmati e limiti sui tentativi | Proteggere le credenziali memorizzate, verificare l’autenticità dei token e contenere i tentativi ripetuti |
| Moduli e API | Schemi Zod, sanitizzazione e rate limiting | Controllare i dati ricevuti e limitare il volume di richieste |
| Fotografie e planimetrie | Verifica del tipo e della dimensione dei file | Limitare i formati accettati e le risorse impegnate dagli upload |
| Pagine pubbliche | Header HTTP e Content Security Policy | Definire le origini da cui il browser può caricare le risorse |
| Errori e configurazione | Gestione centralizzata delle eccezioni e segreti in variabili d’ambiente | Evitare che messaggi interni e credenziali finiscano nelle risposte pubbliche o nel codice |

Le preferenze sui cookie sono gestite per categoria. Il visitatore può modificarle dal piè di pagina, dove trova anche le informative sul trattamento dei dati.

## Produzione

### Due cicli di pubblicazione

**Aggiornare un annuncio** è un’operazione applicativa. L’agente salva i dati dal gestionale e il portale riceve la notifica. **Cambiare il software** richiede invece una nuova build e, se cambia la struttura dei dati, una migrazione.

```mermaid
flowchart LR
    P["Push sul ramo principale"] --> A["GitHub Actions"]
    A --> B["Build di produzione"]
    B --> M["Migrazioni MySQL"]
    M --> R["Riavvio dei servizi"]
```

- **GitHub Actions** rende ripetibile la sequenza di rilascio sulla VPS Linux. La build di produzione usa Vite e Terser, con log di debug rimossi e senza source map pubbliche.
- **Le migrazioni idempotenti** permettono di ripetere un passaggio già applicato senza duplicarne gli effetti. Se il rilascio si interrompe dopo la modifica del database, il nuovo tentativo può incontrare uno schema già aggiornato. L’idempotenza copre questo caso. Il ripristino dello schema precedente è un’operazione distinta.
- **PM2** gestisce il ciclo di vita del processo Node.js e il riavvio dopo un arresto imprevisto. **Nginx** continua a occuparsi della distribuzione dei file statici e del passaggio delle richieste alle API.
- **L’endpoint di health check** permette di interrogare lo stato del servizio. Per gli interventi programmati è disponibile una modalità di manutenzione.

### Indicizzazione e condivisione

Gli URL del portale permettono di aprire direttamente una sezione o una scheda. La sitemap XML elenca le pagine pubbliche, i dati strutturati `RealEstateAgent` descrivono sedi, coordinate e orari e i metadati Open Graph e Twitter Card definiscono le anteprime dei link condivisi.

---

## Cataloghi

La home divide lo schermo tra città e montagna. La scelta del territorio apre il catalogo corrispondente. In alto, i contatori distinguono le vendite dagli affitti. Subito sotto, la griglia permette di confrontare le proposte senza aprirle una per volta.

| [Torino](https://www.immobiliarefides.com/torino) | [Paesana e Valle Po](https://www.immobiliarefides.com/paesana) |
| :--- | :--- |
| [![Catalogo di Torino con tre annunci in affitto, di cui uno già affittato](assets/torino.jpg)](assets/torino.jpg) | [![Catalogo di Paesana con le prime proposte in vendita a Paesana e Sanfront](assets/paesana.jpg)](assets/paesana.jpg) |
| **25 annunci** · 18 in vendita e 7 in affitto | **59 annunci** · tutti in vendita |

<sub>Schermate del sito pubblico acquisite il 19 dicembre 2026. Gli 84 annunci includono le trattative concluse, riconoscibili dalle etichette «Venduto» e «Affittato». Prezzi e disponibilità possono cambiare.</sub>

### Come si restringe la ricerca

A Torino, selezionando **Affitto**, il conteggio passa da **25 a 7**. Il pulsante indica quanti filtri sono attivi e il comando di azzeramento ripristina il catalogo. Il campo *Comune* consente di circoscrivere ulteriormente l’area, per esempio a Sanfront all’interno del catalogo di Paesana.

- **Tipologia e spazi.** Appartamento, casa, villa, rustico o baita. Locali e camere da letto hanno selettori separati, così chi cerca due camere può specificarlo indipendentemente dal numero complessivo di vani.
- **Dotazioni.** Giardino, garage o parcheggio e arredamento si possono combinare con gli altri criteri.
- **Prezzo e superficie.** Due cursori per ogni intervallo definiscono minimo e massimo. I risultati si possono ordinare per data, prezzo o metratura.

<details>
<summary><strong>Vedi il pannello dei filtri con il contratto di affitto selezionato</strong></summary>

![Filtri desktop di Torino con sette risultati, un filtro attivo e intervalli di prezzo e superficie](assets/filtri.jpg)

</details>

### Confronto tra annunci

![Sei annunci in Valle Po con fotografie, prezzi, comune, locali, superficie, bagni e piano](assets/griglia.jpg)

La prima riga mostra perché **il comune resta visibile su ogni annuncio**. La stessa filiale propone un bilocale a Paesana e una casa con cortile a Sanfront. Le frecce sulla fotografia permettono di esplorare gli ambienti direttamente dalla griglia. Prezzo e tipo di contratto restano in vista mentre cambia l’immagine.

## Scheda immobile

La prima proposta della griglia è un bilocale in **frazione San Lorenzo, Paesana**. Aprendo la scheda su desktop, la galleria occupa la colonna principale. A destra, il riepilogo raccoglie prezzo, posizione, comando di condivisione e dati tecnici.

[![Scheda del bilocale di San Lorenzo con galleria di 17 fotografie e caratteristiche nella colonna destra](assets/scheda.jpg)](assets/scheda.jpg)

| Livello di dettaglio | Dati del bilocale mostrato |
| --- | --- |
| **Anteprima** | 39.000 €, 60 m², 2 locali, 2 bagni, primo piano |
| **Galleria** | 17 fotografie con contatore, frecce e miniature per passare da un ambiente all’altro |
| **Fabbricato** | 4 piani, doppia esposizione, ascensore, classe energetica G |
| **Posizione e pertinenze** | 1.000 m di altitudine, 2 balconi, cantina e 2 posti auto coperti |

La descrizione completa i campi numerici. In questo caso spiega che i due appartamenti hanno ingressi indipendenti e comunicano attraverso una porta interna. È un dettaglio che cambia il modo in cui si può usare la casa e che il solo conteggio dei locali non esprime.

## Mobile

| Scelta del territorio | Filtri | Risultati | Galleria |
| :---: | :---: | :---: | :---: |
| [![Home mobile con Torino sopra Paesana](assets/mobile-home.jpg)](assets/mobile-home.jpg) | [![Pannello mobile per contratto, tipologia, locali e dotazioni](assets/mobile-filtri.jpg)](assets/mobile-filtri.jpg) | [![Anteprima mobile del bilocale a Paesana](assets/mobile-lista.jpg)](assets/mobile-lista.jpg) | [![Fotografia del soggiorno e miniature sopra la descrizione](assets/mobile-annuncio.jpg)](assets/mobile-annuncio.jpg) |

Su smartphone le due fotografie della home si dispongono in verticale. La barra inferiore porta direttamente ai servizi, ai due cataloghi e alle sedi. Al centro rimane il collegamento a **WhatsApp**, raggiungibile anche durante la lettura di un annuncio.

I filtri si aprono dal basso e lasciano spazio alle fotografie quando il pannello è chiuso. La griglia passa a una sola colonna. Nella scheda si può scorrere la galleria con il dito o scegliere una miniatura per tornare a una foto precisa.

## Richieste

Chi ha già scelto un immobile può condividerne la scheda o contattare l’agenzia. Per chi vuole affidare una ricerca o proporre una proprietà ho realizzato tre moduli. Ognuno raccoglie nome, email e telefono, poi chiede i dati che servono per preparare il primo colloquio.

| Percorso | Informazioni richieste all’utente |
| --- | --- |
| [Cercare casa](https://www.immobiliarefides.com/compra-casa) | Zona preferita, tipologia, urgenza, budget minimo e massimo, locali e superficie minimi |
| [Vendere un immobile](https://www.immobiliarefides.com/vendi-casa) | Indirizzo, tipologia, dimensioni, prezzo richiesto e urgenza della vendita |
| [Dare in affitto](https://www.immobiliarefides.com/affitta-immobile) | Ubicazione, caratteristiche della proprietà, canone mensile desiderato e tempi di locazione |

<details>
<summary><strong>Confronta i tre moduli completi</strong></summary>

| Ricerca | Valutazione per la vendita | Locazione |
| :---: | :---: | :---: |
| [![Modulo di ricerca con budget e dimensioni](assets/ricerca.jpg)](assets/ricerca.jpg) | [![Richiesta di valutazione con dati della proprietà](assets/vendi.jpg)](assets/vendi.jpg) | [![Richiesta di consulenza per la locazione con canone mensile](assets/affitta.jpg)](assets/affitta.jpg) |

</details>

<details>
<summary><strong>Le filiali e i riferimenti locali</strong></summary>

[![Pagina Chi siamo con le fotografie delle filiali di Torino e Paesana](assets/chi-siamo.jpg)](https://www.immobiliarefides.com/chi-siamo)

La pagina [Chi siamo](https://www.immobiliarefides.com/chi-siamo) presenta le filiali con le fotografie degli ingressi, gli indirizzi e i collegamenti ai rispettivi team. Nel piè di pagina sono riportati separatamente i recapiti e gli orari dei due uffici di Torino e di quello di Paesana.

</details>

## Gestionale

Il pannello riservato segue il lavoro degli agenti dalla preparazione della scheda alla chiusura della trattativa. Pubblicare una foto, cambiare un prezzo o aggiornare la disponibilità sono operazioni che l’agenzia esegue in autonomia.

| Operazione | Funzioni del pannello | Risultato sul portale |
| --- | --- | --- |
| **Compilare la scheda** | Superfici, locali, piano, orientamento, classe energetica, altitudine, dati catastali e dotazioni | Riepilogo sintetico nel catalogo e caratteristiche estese nel dettaglio |
| **Preparare la galleria** | Caricamento delle foto, riordino per trascinamento, scelta della copertina e gestione separata delle planimetrie | La fotografia di copertina identifica l’annuncio nella griglia. L’ordine scelto guida la visita fotografica |
| **Concludere la trattativa** | Impostazione dello stato *Venduto* o *Affittato* | L’annuncio resta consultabile con un’etichetta che segnala la conclusione |

### Gestione dei contatti e report

Gli agenti seguono lo stato di avanzamento delle richieste ricevute dai moduli. La dashboard affianca alla classifica degli immobili più visti il numero di visite, i visitatori unici, le pagine viste e la durata delle sessioni. Il confronto con il periodo precedente aiuta a leggere le variazioni di interesse.

L’esportazione Excel separa **visite**, **richieste** e **immobili** in tre fogli. L’agenzia può così confrontare l’attenzione ricevuta dagli annunci con i contatti raccolti nello stesso periodo.

---

**[Immobiliare Fides ↗](https://www.immobiliarefides.com/)** · [Torna in alto](#immobiliare-fides)

Questo repository raccoglie la documentazione del progetto e le schermate del sito pubblico. Il codice dell’applicazione e il pannello di gestione sono privati.
