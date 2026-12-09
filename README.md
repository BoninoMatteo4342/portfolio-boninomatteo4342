# 🌐 Portfolio Personale - Bonino Matteo

Progetto scolastico realizzato nell'ambito del corso di Informatica e TPSIT presso l'**Istituto di Istruzione Superiore "Giancarlo Vallauri"** di Fossano (CN).

---

## 👤 Informazioni Studente

* **Autore:** Bonino Matteo
* **Scuola:** I.I.S. "Giancarlo Vallauri" – Fossano (CN)
* **Classe:** III B Informatica
* **Anno Scolastico:** 2026/2027

---

## 📖 Descrizione del Progetto e Scelte Progettuali

Questo repository contiene il codice sorgente del mio portfolio web personale, sviluppato come **Single Page Application statica** per presentare in modo ordinato, immediato e interattivo chi sono, il mio percorso scolastico, le mie competenze e i miei progetti.

### Idee e scelte di design:
* **Struttura a sezioni richiudibili (Accordion):** Ogni macro-argomento è racchiuso in una sezione indipendente espandibile o richiudibile a piacimento, così l'utente può concentrarsi solo sulle informazioni che gli interessano senza affollare la pagina.
* **Doppia modalità visiva (Tema Scuro / Tema Chiaro):** Il sito parte con un tema scuro ad alto contrasto (`#222` / `#111` con accenti verde acqua `#4aa`), pensato per ridurre l'affaticamento visivo, ma integra un selettore in alto a destra per passare istantaneamente al tema chiaro (`#999` / `#bbb` con accenti blu `#009`).
* **Navigazione rapida e feedback visivo:** Una barra fissa in alto (`top-bar`) accompagnata da una barra di avanzamento dello scorrimento e da tooltip descrittivi permette di raggiungere subito qualsiasi sezione.

---

## 🗺️ Schema della Struttura della Pagina

Il sito è organizzato in un'unica pagina (`index.html`) suddivisa nei seguenti blocchi semantici:

```text
+-------------------------------------------------------------------+
| [Logo]   Chi sono | Competenze | Progetti | Studi | Contatti  [☀] | <-- nav.top-bar (fissa)
+-------------------------------------------------------------------+
| [================ Barra di avanzamento lettura =================] | <-- .barra-progresso
+-------------------------------------------------------------------+
|                                     +---------------------------+ |
|      [ LOGO MB ESTESO ]             | Informazioni su chi sono  | |
|                                     | Le mie competenze         | | <-- header + nav
|        Matteo Bonino                | Alcuni miei progetti      | |
|                                     | Il mio percorso di studi  | |
|                                     | Contatti utili            | |
+-------------------------------------------------------------------+
|  MAIN                                                             |
|  +-------------------------------------------------------------+  |
|  | ▼ Informazioni (#info)                                      |  |
|  |   [Avatar + Badge]   |   Biografia + Card Passioni/Obiettivi|  |
|  +-------------------------------------------------------------+  |
|  | ▼ Competenze (#skills)                                      |  |
|  |   [Programmazione & Web] [Strumenti & Workflow] [Soft Skill]|  |
|  +-------------------------------------------------------------+  |
|  | ▼ Progetti (#projects)                                      |  |
|  |   [TPSIT Playground]      | [Progetti Console in C#]        |  |
|  |   [Codici in ANSI C]      | [Archivio Progetti Base in C]   |  |
|  +-------------------------------------------------------------+  |
|  | ▼ Studi (#studies)                                          |  |
|  |   ● I.I.S. "Giancarlo Vallauri" (In corso + Certificazioni) |  |
|  |   ○ Scuola Media di Caramagna Piemonte (Trinity + DELF)     |  |
|  |   ○ Scuola Elementare di Caramagna Piemonte                 |  |
|  +-------------------------------------------------------------+  |
|  | ▼ Contatti (#contacts)                                      |  |
|  |   [Card Form: Cognome, Nome, Messaggio, Reset/Invia]        |  |
|  |   [Card Recapiti diretti: Email e Telefono]                 |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
|  FOOTER (Autore, Scuola, Copyright e link "Torna in cima")        |
+-------------------------------------------------------------------+
```

---

## 📋 Elenco Dettagliato dei Contenuti

### 1. Intestazione (`<header>`) e Navigazione (`<nav>`)
* **Barra superiore fissa:** Mini-logo per tornare in cima, collegamenti rapidi alle 5 sezioni con fumetti tooltip (`data-tooltip`) e pulsante per il cambio tema.
* **Header principale:** Logo personale esteso, nome e cognome in evidenza e menu di navigazione esteso a 5 pulsanti interattivi.

### 2. Sezione Informazioni (`#info`)
* **Colonna sinistra:** Avatar personale circolare e tre badge identificativi (*Studente IT*, *Developer*, *Amante del Nord Europa*).
* **Colonna destra:** Presentazione personale sulla passione per lo sviluppo software, Linux e le tecnologie web, accompagnata da due card:
  * *Oltre al codice...* (Nuoto, Videogiochi, Collezionismo LEGO®).
  * *Obiettivi e Prospettive* (proseguimento degli studi universitari in Norvegia e nel Nord Europa).

### 3. Sezione Competenze (`#skills`)
* **Programmazione & Web:** HTML5 & CSS3 (siti statici), C# (applicazioni console), ANSI C (programmazione strutturata).
* **Strumenti & Workflow:** Visual Studio Code, Visual Studio, Git & GitHub tramite PowerShell.
* **Soft Skills & Metodo:** Apprendimento autonomo, lavoro in team, problem solving individuale.

### 4. Sezione Progetti (`#projects`)
* **TPSIT Playground (HTML5, CSS3, GitHub):** Repository scolastico per esercitazioni di sviluppo web.
* **Progetti Console in C# (C#, Visual Studio):** Raccolta di programmi e algoritmi sviluppati per Informatica.
* **Codici in ANSI C (ANSI C, CLI):** Sorgenti dedicati alla gestione della memoria e alla programmazione strutturata per Sistemi e Reti.
* **Archivio Progetti Base in C (Linguaggio C, Google Drive):** Primi programmi introduttivi realizzati durante il secondo anno.

### 5. Sezione Studi (`#studies`)
* **I.I.S. "Giancarlo Vallauri" – Fossano (In corso):** Indirizzo Informatica e Telecomunicazioni; certificazione *ICDL Base* e partecipazione alle *Olimpiadi di Informatica a Squadre (OIS)* e alle *Olimpiadi di Problem Solving (OPS)*.
* **Scuola Media di Caramagna Piemonte:** Conseguimento delle certificazioni linguistiche *Trinity Grade 4 (Inglese A2.2)* e *DELF A2 (Francese A2.2)*.
* **Scuola Elementare di Caramagna Piemonte:** Formazione primaria di base.

### 6. Sezione Contatti (`#contacts`)
* **Modulo di contatto interattivo:** Campi per *Cognome*, *Nome* e *Messaggio* (textarea con larghezza fissa), pulsante di reset e pulsante di invio con schermata di conferma e possibilità di riaprire il modulo.
* **Card Recapiti diretti:** Indirizzo e-mail (`portfolio.email.esempio@gmail.com`) e recapito telefonico (`+39 000 000 0000`).

### 7. Risorse Grafiche (`./img/`)
* `MB_logo.ico`: Favicon del sito.
* `MB_logo_esteso.webp`: Sprite grafico contenente il logo personale nella versione per tema scuro e tema chiaro.
* `MB_avatar.webp`: Immagine avatar nella sezione Informazioni.
* `tema.webp`: Sprite grafico con le icone sole/luna per il selettore del tema.

---

## 🛠️ Tecnologie e Soluzioni Tecniche Utilizzate

Il sito è stato sviluppato **100% da zero**, senza framework, librerie esterne o JavaScript, utilizzando esclusivamente:

* **HTML5:** Struttura semantica (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`), intestazioni nascoste (`<h1 hidden>`) per mantenere una gerarchia corretta del documento e attributi `data-*` per i tooltip.
* **CSS3:**
  * **CSS Nesting nativo** per organizzare i selettori in modo gerarchico e leggibile.
  * **Gestione stati senza JavaScript:** Uso del *Checkbox Hack* (`:checked` / `:not(:checked)`) per il tema chiaro/scuro e per le sezioni a fisarmonica, e della pseudo-classe `:target` per l'apertura automatica delle sezioni da menu e per la conferma di invio del form.
  * **Scroll-Driven Animation:** Barra di avanzamento della lettura collegata allo scorrimento verticale tramite `animation-timeline: scroll(root block)`.
  * **CSS Sprites:** Gestione ottimizzata di logo e icona tema tramite `background-position`.
* **Media Query (Responsive Design):** Adattamento del layout su tre fasce di schermo: Desktop (`> 1024px`), Tablet (`<= 1024px`) e Smartphone (`<= 768px`).

---

## 📚 Fonti e Ispirazioni

* **Struttura e componenti UI:** Ideazione originale progettata su misura per il progetto scolastico, ispirata ai moderni portfolio per sviluppatori in stile *dark UI* con schede a bordo accentato e timeline verticale.
* **Documentazione tecnica di riferimento:** [MDN Web Docs](https://developer.mozilla.org/) per le specifiche ufficiali di HTML5, CSS Nesting, pseudo-classe `:target` e *Scroll-driven Animations*.
* **Grafica:** Loghi e sprite personalizzati realizzati appositamente per questo sito.

---

## 🌍 Pubblicazione Online

Il sito è ospitato gratuitamente tramite **GitHub Pages** ed è consultabile al seguente indirizzo:
👉 **https://boninomatteo4342.github.io/portfolio-boninomatteo4342/**
