<div align="center">

<a href="https://www.immobiliarefides.com">
  <img src="screenshots/home.jpg" alt="Immobiliare Fides — Home page" width="100%">
</a>

<br><br>

# Immobiliare Fides

### Piattaforma web per un'agenzia immobiliare con due anime: Torino e la Valle Po

<br>

<a href="https://www.immobiliarefides.com"><img src="https://img.shields.io/badge/VISITA_IL_SITO-immobiliarefides.com-10337d?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visita il sito"></a>

<br><br>

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

<br>

> **Progetto realizzato end-to-end**: dall'analisi del brief del cliente al design dell'interfaccia, dallo sviluppo frontend e backend fino all'infrastruttura di produzione e al rilascio continuo. Il sito è online, in uso quotidiano e gestito in autonomia dall'agenzia.

<br>

## Indice

- [Immobiliare Fides](#immobiliare-fides)
    - [Piattaforma web per un'agenzia immobiliare con due anime: Torino e la Valle Po](#piattaforma-web-per-unagenzia-immobiliare-con-due-anime-torino-e-la-valle-po)
  - [Indice](#indice)
  - [Il progetto](#il-progetto)
  - [In numeri](#in-numeri)
  - [Le scelte progettuali](#le-scelte-progettuali)
    - [01 — Due anime, un solo brand](#01--due-anime-un-solo-brand)
    - [02 — Mobile-first, per davvero](#02--mobile-first-per-davvero)
    - [03 — Performance come requisito, non come rifinitura](#03--performance-come-requisito-non-come-rifinitura)
    - [04 — Aggiornamenti in tempo reale](#04--aggiornamenti-in-tempo-reale)
    - [05 — Un gestionale su misura, non un CMS generico](#05--un-gestionale-su-misura-non-un-cms-generico)
    - [06 — Ogni pagina è un punto di contatto](#06--ogni-pagina-è-un-punto-di-contatto)
    - [07 — Analytics proprietarie](#07--analytics-proprietarie)
    - [08 — SEO e presenza locale](#08--seo-e-presenza-locale)
    - [09 — Sicurezza by design](#09--sicurezza-by-design)
    - [10 — Conformità GDPR](#10--conformità-gdpr)
    - [11 — Rilascio continuo e affidabilità](#11--rilascio-continuo-e-affidabilità)
  - [Architettura](#architettura)
  - [Stack tecnologico](#stack-tecnologico)
  - [Metodo di lavoro](#metodo-di-lavoro)

<br>

## Il progetto

**Immobiliare Fides** è un'agenzia immobiliare piemontese con due sedi dal carattere profondamente diverso:

- **Torino**: il mercato urbano, fatto di appartamenti in città, affitti e investimenti;
- **Paesana**: porta della Valle Po ai piedi del Monviso, con case di montagna, borgate e seconde case.

**La sfida** era raccontare entrambe le realtà sotto un unico marchio, senza che una oscurasse l'altra, e costruire uno strumento che non fosse una semplice vetrina ma il **cuore operativo dell'agenzia**.

**Il risultato** è una piattaforma completa e su misura. Gli annunci si pubblicano da un gestionale dedicato, le richieste dei clienti arrivano strutturate, i dati di traffico guidano le decisioni e ogni modifica va online in pochi minuti.

<br>

## In numeri

<div align="center">

| **275** | **11 mesi** | **19** | **~19.000** | **80+** | **2** |
|:---:|:---:|:---:|:---:|:---:|:---:|
| commit | di sviluppo continuo | pagine | righe di TypeScript | immobili online | sedi, un solo brand |

</div>

<br>

## Le scelte progettuali

### 01 — Due anime, un solo brand

La home page è uno **split-screen**: Torino da una parte, Paesana dall'altra. L'utente sceglie il proprio territorio **al primo clic**, accorciando al massimo il percorso verso l'annuncio giusto.

Ogni sede ha una propria sezione con un'identità visiva distinta, un proprio racconto (*"Immobili in città"*, *"Immobili in montagna"*), il proprio team e il proprio portafoglio. Palette, tipografia e componenti restano però condivisi, così il marchio Fides si riconosce in ogni pagina.

<table>
  <tr>
    <td width="50%"><img src="screenshots/torino.jpg" alt="Sezione Torino"></td>
    <td width="50%"><img src="screenshots/paesana.jpg" alt="Sezione Paesana"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Torino</b>: il mercato urbano</sub></td>
    <td align="center"><sub><b>Paesana</b>: la Valle Po</sub></td>
  </tr>
</table>

---

### 02 — Mobile-first, per davvero

Gran parte delle ricerche immobiliari avviene da smartphone, quindi l'esperienza mobile è stata progettata come un'app e non come una versione ridotta del desktop:

- **Bottom navigation** sempre visibile, con l'azione più importante (**contatto WhatsApp**) al centro, a portata di pollice;
- **filtri di ricerca** in un pannello dedicato, pensato per il touch;
- **gallery fotografica** con navigazione a swipe e striscia di miniature;
- layout fluidi e tipografia calibrata per ogni dimensione di schermo.

<div align="center">
<table>
  <tr>
    <td><img src="screenshots/mobile-home.jpg" alt="Home mobile" width="250"></td>
    <td><img src="screenshots/mobile-lista.jpg" alt="Lista immobili mobile" width="250"></td>
    <td><img src="screenshots/mobile-dettaglio.jpg" alt="Dettaglio immobile mobile" width="250"></td>
  </tr>
  <tr>
    <td align="center"><sub>Home</sub></td>
    <td align="center"><sub>Portafoglio immobili</sub></td>
    <td align="center"><sub>Scheda immobile</sub></td>
  </tr>
</table>
</div>

---

### 03 — Performance come requisito, non come rifinitura

Un sito immobiliare vive di fotografie, e le fotografie pesano. La velocità è stata quindi trattata come un requisito di progetto fin dal primo giorno:

| Tecnica | Effetto |
|---|---|
| **Code splitting per pagina** | Ogni sezione del sito viene scaricata solo quando serve |
| **Cache multilivello** (server + browser) | Le visite successive sono praticamente istantanee |
| **Prefetch all'hover** | I dati vengono caricati *prima* del clic: l'annuncio si apre senza attese |
| **Skeleton UI** | Nessuna pagina bianca: la struttura appare subito, i contenuti la riempiono |
| **Pipeline immagini automatica** | Ogni foto caricata viene ridimensionata e convertita in **WebP** lato server |
| **Lazy loading** | Le immagini fuori schermo si caricano solo quando l'utente ci arriva |
| **Build di produzione ottimizzata** | Bundle minificati, senza log di debug né source map |

<img src="screenshots/griglia.jpg" alt="Griglia immobili" width="100%">

---

### 04 — Aggiornamenti in tempo reale

Quando l'agenzia pubblica o modifica un annuncio, **chi sta navigando il sito vede la novità senza ricaricare la pagina**.

La scelta è ricaduta sui **Server-Sent Events** invece che sui WebSocket: il flusso di dati va in una sola direzione (dal server al browser), usano HTTP standard, si riconnettono da soli e passano senza configurazioni particolari attraverso il reverse proxy. Ogni aggiornamento invalida in modo coordinato le cache lato client, così i dati mostrati sono sempre coerenti.

---

### 05 — Un gestionale su misura, non un CMS generico

Un CMS generico avrebbe costretto l'agenzia ad adattarsi allo strumento. Qui è lo strumento che si adatta al flusso di lavoro dell'agenzia. Il **pannello di gestione riservato** permette di:

- creare e modificare annunci con una **scheda tecnica completa**: superfici, locali, piano, classe energetica, orientamento, altitudine, dati catastali, dotazioni;
- caricare le foto con **drag & drop**, riordinarle, scegliere la copertina e gestire le **planimetrie** separatamente;
- segnare un immobile come **Venduto** o **Affittato**: sul sito compare automaticamente il badge, e gli annunci conclusi diventano una prova concreta del lavoro dell'agenzia;
- gestire le **richieste dei clienti** con uno stato di avanzamento;
- consultare la **dashboard analytics** ed esportare i report.

<img src="screenshots/dettaglio.jpg" alt="Scheda immobile" width="100%">

<p align="center"><sub>La scheda immobile: gallery con miniature, dati chiave in evidenza, caratteristiche tecniche strutturate</sub></p>

---

### 06 — Ogni pagina è un punto di contatto

Il sito è progettato per **generare contatti qualificati**, non solo visite:

- **Vendi il tuo immobile**: richiesta di valutazione gratuita con i dati essenziali della proprietà;
- **Cerca immobile** e **Affitta il tuo immobile**: percorsi dedicati per ogni tipo di cliente;
- **WhatsApp** sempre raggiungibile, da desktop e da mobile;
- **condivisione rapida** di ogni annuncio;
- validazione dei dati sia lato client sia lato server, così all'agenzia arrivano richieste complete e pulite.

<img src="screenshots/vendi-casa.jpg" alt="Form Vendi il tuo immobile" width="100%">

---

### 07 — Analytics proprietarie

Oltre agli strumenti tradizionali, ho sviluppato un **sistema di analytics interno** che risponde alle domande concrete dell'agenzia: quali immobili attirano più interesse? Da dove arrivano i visitatori? Quanto tempo restano?

- visite, visitatori unici e pagine viste, con **trend** rispetto al periodo precedente;
- **durata reale** delle sessioni, misurata in modo affidabile anche alla chiusura del browser;
- classifica degli **immobili più visti**;
- **export Excel** multi-foglio (visite, richieste, immobili), pronto per l'uso.

I dati restano sull'infrastruttura dell'agenzia e non vengono ceduti a terze parti.

---

### 08 — SEO e presenza locale

Per un'agenzia immobiliare la visibilità locale vale quanto la vetrina su strada:

- **dati strutturati** `schema.org` (`RealEstateAgent`) con sedi, coordinate e orari, così i motori di ricerca capiscono chi è l'agenzia e dove opera;
- **Open Graph e Twitter Card**: un link condiviso su WhatsApp o sui social mostra un'anteprima curata;
- **URL parlanti in italiano**, come `/vendi-casa`, `/compra-casa` e `/chi-siamo/torino`;
- **sitemap XML**, `robots.txt` e **web app manifest**;
- **recensioni Google** integrate nel sito, con cache persistente e aggiornamento settimanale automatico: dati sempre freschi e chiamate alle API esterne ridotte al minimo.

---

### 09 — Sicurezza by design

La sicurezza è parte dell'architettura e non è stata aggiunta alla fine:

- area riservata protetta da **autenticazione a token firmati** e password salvate con **hashing robusto**;
- **protezione da brute-force** e **rate limiting** sulle API;
- **header HTTP di sicurezza** e **Content Security Policy** restrittiva;
- **validazione a schema** e **sanitizzazione** di ogni input, contro XSS e prototype pollution;
- controllo rigoroso di **tipo e dimensione** dei file caricati;
- **gestione centralizzata degli errori**: in produzione non viene mai esposto alcun dettaglio interno;
- **segreti** solo in variabili d'ambiente, mai nel codice.

---

### 10 — Conformità GDPR

- **Cookie banner** con consenso granulare per categoria;
- pagine dedicate di **Privacy Policy** e **Cookie Policy**, redatte in italiano e sempre raggiungibili dal footer.

---

### 11 — Rilascio continuo e affidabilità

- **Push-to-deploy**: ogni modifica sul ramo principale avvia una pipeline **GitHub Actions** che porta la nuova versione in produzione senza passaggi manuali;
- la pipeline esegue build, **migrazioni del database idempotenti** e riavvio controllato dei servizi;
- **process manager** con riavvio automatico e **reverse proxy** con caching a lungo termine degli asset statici;
- **migrazione dei dati legacy**: le immagini salvate in un vecchio formato nel database sono state convertite in WebP in modo automatico, ripetibile e senza interrompere il servizio;
- **modalità manutenzione** attivabile con un solo comando ed **endpoint di health check** per il monitoraggio.

<br>

## Architettura

```mermaid
flowchart LR
    V["Visitatori<br/>desktop e mobile"] -->|HTTPS| P["Reverse proxy"]
    S["Staff agenzia<br/>gestionale riservato"] -->|HTTPS| P
    P -->|asset statici| F["SPA React<br/>build ottimizzata"]
    P -->|API| B["API REST<br/>Node.js + Express"]
    B --> DB[("MySQL")]
    B --> IMG["Pipeline immagini<br/>ridimensionamento + WebP"]
    B --> R["Recensioni Google<br/>con cache"]
    B -.->|Server-Sent Events| V
    GH["GitHub Actions"] -->|deploy automatico| B
```

<br>

## Stack tecnologico

| Livello | Tecnologia | Perché |
|---|---|---|
| **Frontend** | React + TypeScript | Componenti riutilizzabili e tipizzazione su tutto il codice |
| **Build** | Vite + Terser | Sviluppo rapidissimo e bundle di produzione minimi |
| **Routing** | React Router | Navigazione istantanea, URL parlanti, caricamento per pagina |
| **Backend** | Node.js + Express (TypeScript) | Un solo linguaggio su tutto lo stack |
| **Database** | MySQL | Solidità relazionale e campi JSON per schede tecniche flessibili |
| **Validazione** | Zod | Uno schema unico per ogni input, errori chiari |
| **Immagini** | Sharp | Conversione WebP ad alte prestazioni |
| **Real-time** | Server-Sent Events | Aggiornamenti push su HTTP standard |
| **Report** | Export Excel | Dati pronti per l'uso dell'agenzia |
| **Infrastruttura** | VPS Linux, Nginx, PM2 | Controllo completo e costi contenuti |
| **CI/CD** | GitHub Actions | Deploy automatico a ogni rilascio |

<br>

## Metodo di lavoro

1. **Analisi**: il brief del cliente è stato tradotto in un'architettura dell'informazione essenziale (menu compatto e scelta immediata tra Torino e Valle Po).
2. **Design**: interfaccia coerente con l'identità Fides, progettata prima per mobile e poi estesa al desktop.
3. **Sviluppo iterativo**: rilasci frequenti, con ogni miglioramento online in pochi minuti grazie alla pipeline automatica.
4. **Ottimizzazione guidata dai dati**: performance, SEO ed esperienza utente affinate in base a come i visitatori usano davvero il sito.
5. **Evoluzione continua**: nuove sezioni e funzionalità aggiunte nel tempo, al ritmo delle esigenze dell'agenzia.

<br>

---

<div align="center">

**[immobiliarefides.com](https://www.immobiliarefides.com)**

<sub>Design · Frontend · Backend · Infrastruttura · Deploy, realizzati end-to-end.</sub>

<sub>Il codice sorgente è privato. Questo repository presenta il lavoro svolto e le scelte progettuali che lo hanno guidato.</sub>

</div>
