Essence Manager è un'applicazione web avanzata per la gestione di progetti, attività e log giornalieri, con funzionalità di diagramma di Gantt, calcolo dei costi e reportistica. Progettata per professionisti e aziende che necessitano di uno strumento completo ma leggero per la pianificazione e il monitoraggio delle attività.

Indice
Funzionalità

Tecnologie Utilizzate

Installazione

Utilizzo

Gestione Progetti

Gestione Attività

Log Giornalieri

Diagramma di Gantt

Reportistica

Struttura del Codice

Configurazione

Browser Supportati

Licenza

Contribuire

Roadmap

Autore

Funzionalità
✅ Gestione Progetti Completa

Creazione e modifica di progetti con nome, azienda e operatore

Caricamento logo aziendale

Salvataggio automatico su IndexedDB e localStorage

📊 Diagramma di Gantt Avanzato

Visualizzazione chiara delle attività e delle dipendenze

Identificazione del percorso critico

Supporto per attività composite (gerarchiche)

Personalizzazione colori e stili

📝 Gestione Attività

Creazione di attività base e composite

Specifica di durata, risorse, costi e dipendenze

Calcolo automatico delle date di fine

Stima dei costi e margini di profitto

📅 Log Giornalieri

Registrazione delle lavorazioni giornaliere

Caricamento di immagini (con ottimizzazione automatica)

Archiviazione settimanale in formato JSON

📤 Reportistica Avanzata

Esportazione in PDF, JPEG e testo

Dettagli su costi, ore lavorate e margini

Report settimanali con immagini

📱 Design Responsive

Interfaccia ottimizzata per mobile e desktop

Gestione touch avanzata

Sidebar collassabile su dispositivi mobili

⚡ Performance Ottimizzate

Web Workers per operazioni pesanti

Compressione dati con LZ-String

Caching intelligente delle immagini

Tecnologie Utilizzate
Frontend:

HTML5, CSS3 (con variabili CSS e design responsive)

JavaScript ES6+ (moduli, classi, async/await)

Tailwind CSS per l'UI

Font Awesome per le icone

Inter e Roboto Mono per i font

Librerie Principali:

Dexie.js (wrapper per IndexedDB)

jsPDF + AutoTable per i PDF

html2canvas per catturare il Gantt

LZ-String per la compressione dati

pdf-lib (usato nel worker per i PDF)

Pattern e Architettura:

Publisher-Subscriber per gli aggiornamenti UI

Factory Pattern per la creazione di attività

Memento Pattern per undo/redo

Strategy Pattern per l'esportazione

Singleton per i manager principali

Installazione
Essence Manager è un'applicazione web pura (PWA) che non richiede installazione server-side. Per utilizzarla:

Clona il repository:

bash
git clone https://github.com/tuoutente/essence-manager.git
cd essence-manager
Apri il file index.html nel tuo browser preferito (vedi Browser Supportati).

Alternative:

Distribuisci i file su qualsiasi server web (Apache, Nginx, etc.)

Hosta su servizi come GitHub Pages, Netlify o Vercel

Utilizzo
Gestione Progetti
Crea un nuovo progetto inserendo nome, azienda e operatore

Carica un logo aziendale (opzionale)

I dati vengono salvati automaticamente nel browser

Gestione Attività
Aggiungi attività con:

Nome, ditta/subcontractor, cliente/progetto

Data inizio, durata (giorni lavorativi)

Persone impegnate, costo orario, fee e imposte

Modifica attività esistenti:

Cambia parametri costi e risorse

Aggiorna la descrizione dei costi variabili

Elimina attività quando non più necessarie

Log Giornalieri
Seleziona un'attività dal menu a tendina

Naviga tra i giorni della settimana

Registra le lavorazioni in tre sezioni

Allega immagini (fino a 3 per giorno)

Salva il log per conservare i dati

Diagramma di Gantt
Visualizzazione automatica di tutte le attività

Percorso critico evidenziato in rosso

Zoom e scroll per navigare nel tempo

Tooltip con dettagli attività al passaggio del mouse

Reportistica
Apri il menu Esporta

Scegli il formato (PDF, JPEG o Testo)

Seleziona i dati da includere:

Costi intrinseci e venduti

Ore lavorate e costi variabili

Diagramma di Gantt

Report giornalieri/settimanali

Genera e scarica il report

Struttura del Codice
Il codice è organizzato in classi modulari:# Essence-management  text
EssenceManager/
├── index.html          # File principale HTML
├── css/                # Stili (incorporati nell'HTML)
├── js/                 # JavaScript (incorporato nell'HTML)
│   ├── ActivityLogger  # Sistema di logging
│   ├── ConfigManager   # Gestione configurazione
│   ├── DependencyManager # Calcolo dipendenze e percorso critico
│   ├── ImageOptimizer  # Ottimizzazione immagini
│   ├── ImageStorage    # Gestione immagini in IndexedDB
│   ├── ProjectDatabase # Persistenza dati progetto
│   ├── StateManager    # Gestione stato applicazione
│   ├── StorageManager  # Astrazione per il salvataggio
│   ├── StreamExporter  # Esportazione in streaming
│   ├── TaskFactory     # Factory per creazione attività
│   ├── TemplateEngine  # Motore di templating
│   ├── UIRenderer      # Gestione rendering UI
│   └── ExportService   # Servizio di esportazione
└── assets/             # Risorse statiche (logo, etc.)
Configurazione
L'applicazione può essere configurata modificando l'oggetto ConfigManager.config:

javascript
{
  maxImageSize: { width: 1024, height: 768 },  // Dimensioni massime immagini
  imageQuality: 0.8,                           // Qualità compressione immagini
  undoHistoryLimit: 50,                         // Limite storico undo/redo
  gantt: {
    taskHeight: 30,                             // Altezza attività nel Gantt
    colors: {
      baseTask: '#8ba888',                      // Colore attività base
      compositeTask: '#5a7247',                 // Colore attività composite
      criticalTask: '#ef4444'                   // Colore percorso critico
    }
  }
}
Browser Supportati
Essence Manager è testato e supportato su:

Chrome (ultime 3 versioni)

Firefox (ultime 3 versioni)

Edge (ultime 3 versioni)

Safari (ultime 3 versioni)

Mobile Chrome e Safari

Note:

Richiede supporto a IndexedDB per il salvataggio dati

Utilizza Web Workers per la generazione di PDF (supportato dalla maggior parte dei browser moderni)

Licenza
Questo progetto è rilasciato sotto licenza MIT. Vedi il file LICENSE per i dettagli.

Contribuire
Contributi sono benvenuti! Ecco come puoi aiutare:

Segnala bug aprendo una issue

Proponi nuove funzionalità

Invia pull request per correzioni o miglioramenti

Linee guida per i contributi:

Segui lo stile di codice esistente

Documenta le nuove funzionalità

Scrivi test per nuovo codice (se possibile)

Roadmap
Prossime funzionalità pianificate:

Supporto multi-progetto

Sincronizzazione cloud (Firebase/WebDAV)

Notifiche e promemoria

Integrazione calendario

Template attività predefiniti

Supporto multi-lingua
