
# Roomies

Piattaforma web per la ricerca di alloggi e coinquilini per studenti universitari.

## 1. Descrizione del progetto

Roomies è un sito web che ha lo scopo di aiutare gli studenti universitari a trovare case, stanze e coinquilini adatti alle proprie esigenze.

Gli studenti potranno cercare annunci immobiliari, visualizzare gli alloggi su una mappa e trovare persone con interessi e abitudini compatibili con le proprie attraverso un sistema di matching.

Sarà inoltre possibile cercare solamente dei coinquilini nel caso in cui si abbia già a disposizione un alloggio, oppure creare un gruppo di studenti con cui cercare casa.

I proprietari potranno pubblicare annunci immobiliari e gestire le richieste ricevute dagli studenti.

Saranno presenti anche un sistema di recensioni, un servizio di assistenza e un'area dedicata all'amministratore per la gestione della piattaforma.

La piattaforma avrà due tipi di account, Base e Premium, con funzionalità differenti.

### 1.1 Contesto

Molti studenti universitari, soprattutto quelli fuori sede, incontrano difficoltà nel trovare un alloggio vicino alla propria università, che rispetti il loro budget e le loro esigenze.

Un altro problema riguarda la ricerca di coinquilini, poiché non è sempre facile trovare persone con abitudini e interessi compatibili.

Attualmente gli studenti utilizzano principalmente siti di annunci immobiliari, gruppi sui social network e passaparola.

Roomies nasce con l'obiettivo di riunire la ricerca di alloggi e coinquilini all'interno di un'unica piattaforma.

### 1.2 Target

Il target principale è composto da:

- Studenti universitari fuori sede.
- Studenti che cercano una casa o una stanza vicino all'università.
- Studenti che possiedono già un alloggio e cercano coinquilini.
- Gruppi di studenti che vogliono cercare casa insieme.
- Studenti Erasmus.

Il target secondario è composto dai proprietari di immobili che desiderano affittare case o stanze a studenti universitari.

### 1.3 Mission

Diventare un sito di riferimento in Lombardia e successivamente in Italia per gli studenti universitari alla ricerca di alloggi e coinquilini.

### 1.4 Vision

Ampliare il servizio attraverso lo sviluppo di un'applicazione mobile e rendere la piattaforma un punto di riferimento per gli studenti universitari anche a livello internazionale.

### 1.5 Tecnologie utilizzate

- HTML: struttura delle pagine web.
- CSS: grafica e stile delle pagine.
- JavaScript: gestione delle interazioni con l'utente.
- PHP: gestione della logica lato server.
- MySQL: gestione del database (previsto).
- Git e GitHub: gestione del codice e delle sue versioni.

## 2. Analisi dei competitor

Esistono già diverse piattaforme che permettono di cercare alloggi e coinquilini.

| Competitor | Descrizione |
| --- | --- |
| Roomies | Piattaforma per la pubblicazione e la ricerca di stanze e coinquilini. |
| Amber | Piattaforma internazionale specializzata nella ricerca di alloggi per studenti universitari. |
| Rumix | Servizio orientato alla ricerca di coinquilini e alla compatibilità tra persone. |
| Get Homies | Startup indicata come possibile concorrente nell'ambito della ricerca di coinquilini. |

Il nostro progetto vuole differenziarsi integrando la ricerca di alloggi, il matching tra studenti e la possibilità di creare gruppi con cui cercare casa.

## 3. Tabella delle funzionalità

Le funzionalità sono classificate secondo due criteri:

- Importanza: critica, alta, media o bassa.
- Tempo: numero di giornate di lavoro stimate per lo sviluppo della funzionalità.

| Azione | Chi | Importanza | Tempo |
| --- | --- | --- | --- |
| Visualizzare la homepage | Visitatore | Critica | 0,5 gg |
| Visualizzare come funziona il servizio | Visitatore | Alta | 0,5 gg |
| Visualizzare FAQ | Visitatore | Media | 0,5 gg |
| Registrarsi come studente | Visitatore | Critica | 1 gg |
| Registrarsi come proprietario | Visitatore | Critica | 1 gg |
| Effettuare login come studente | Studente | Critica | 0,5 gg |
| Effettuare login come proprietario | Proprietario | Critica | 0,5 gg |
| Recuperare password | Utente registrato | Alta | 0,5 gg |
| Modificare dati personali | Studente / Proprietario | Alta | 0,5 gg |
| Eliminare account | Studente / Proprietario | Media | 0,5 gg |
| Inserire età e dati personali | Studente | Alta | 0,5 gg |
| Inserire università | Studente | Critica | 0,5 gg |
| Inserire zona preferita | Studente | Critica | 0,5 gg |
| Inserire budget massimo | Studente | Critica | 0,5 gg |
| Inserire periodo di permanenza | Studente | Alta | 0,5 gg |
| Inserire interessi personali | Studente | Alta | 1 gg |
| Inserire abitudini di convivenza | Studente | Critica | 1 gg |
| Indicare preferenze su fumo e animali | Studente | Alta | 0,5 gg |
| Indicare preferenze sulla pulizia | Studente | Alta | 0,5 gg |
| Indicare preferenze su ospiti e feste | Studente | Media | 0,5 gg |
| Indicare preferenze sul tipo di coinquilino | Studente | Alta | 0,5 gg |
| Caricare foto profilo | Studente | Alta | 0,5 gg |
| Visualizzare il proprio profilo | Studente | Alta | 0,5 gg |
| Cercare case | Studente | Critica | 2 gg |
| Filtrare case per prezzo | Studente | Critica | 0,5 gg |
| Filtrare case per zona | Studente | Critica | 0,5 gg |
| Filtrare case per università | Studente | Critica | 0,5 gg |
| Filtrare case per numero di stanze | Studente | Alta | 0,5 gg |
| Filtrare case per disponibilità | Studente | Alta | 0,5 gg |
| Filtrare case per caratteristiche | Studente | Media | 1 gg |
| Visualizzare scheda completa della casa | Studente | Critica | 1 gg |
| Visualizzare foto della casa | Studente | Critica | 0,5 gg |
| Visualizzare posizione della casa | Studente | Critica | 0,5 gg |
| Visualizzare distanza dall'università | Studente | Alta | 1 gg |
| Visualizzare case sulla mappa | Studente | Critica | 2 gg |
| Cercare coinquilini | Studente | Critica | 1,5 gg |
| Filtrare coinquilini | Studente | Alta | 1 gg |
| Visualizzare profilo di un potenziale coinquilino | Studente | Critica | 0,5 gg |
| Visualizzare interessi del potenziale coinquilino | Studente | Alta | 0,5 gg |
| Visualizzare compatibilità con un coinquilino | Studente | Critica | 2 gg |
| Ricevere suggerimenti di coinquilini compatibili | Studente | Critica | 2 gg |
| Mettere "mi piace" a un coinquilino | Studente | Alta | 0,5 gg |
| Creare un match reciproco | Studente | Critica | 1 gg |
| Visualizzare i propri match | Studente | Alta | 0,5 gg |
| Contattare un coinquilino dopo il match | Studente | Alta | 1 gg |
| Creare un gruppo di potenziali coinquilini | Studente | Alta | 2 gg |
| Cercare casa insieme al gruppo | Studente | Critica | 2 gg |
| Salvare una casa tra i preferiti | Studente | Alta | 0,5 gg |
| Visualizzare lista case preferite | Studente | Alta | 0,5 gg |
| Ricevere notifiche per nuove case compatibili | Studente Premium | Alta | 1,5 gg |
| Ricevere notifiche per nuovi coinquilini compatibili | Studente Premium | Alta | 1,5 gg |
| Creare annuncio immobiliare | Proprietario | Critica | 1,5 gg |
| Inserire descrizione della casa | Proprietario | Critica | 0,5 gg |
| Inserire prezzo | Proprietario | Critica | 0,5 gg |
| Inserire indirizzo e zona | Proprietario | Critica | 0,5 gg |
| Inserire numero di stanze | Proprietario | Critica | 0,5 gg |
| Caricare foto della casa | Proprietario | Critica | 1 gg |
| Inserire disponibilità | Proprietario | Alta | 0,5 gg |
| Inserire regole della casa | Proprietario | Alta | 0,5 gg |
| Modificare un annuncio | Proprietario | Alta | 0,5 gg |
| Eliminare un annuncio | Proprietario | Alta | 0,5 gg |
| Mettere in pausa un annuncio | Proprietario | Media | 0,5 gg |
| Visualizzare candidature e interessamenti | Proprietario | Critica | 1 gg |
| Visualizzare profilo degli studenti interessati | Proprietario | Alta | 1 gg |
| Contattare studenti interessati | Proprietario | Critica | 1 gg |
| Ricevere richieste di contatto | Proprietario | Alta | 1 gg |
| Ricevere suggerimenti di studenti compatibili | Proprietario Premium | Alta | 2 gg |
| Mettere annuncio in evidenza | Proprietario Premium | Alta | 1 gg |
| Ottenere maggiore visibilità dell'annuncio | Proprietario Premium | Alta | 1 gg |
| Visualizzare statistiche dell'annuncio | Proprietario Premium | Media | 1,5 gg |
| Visualizzare numero di visualizzazioni | Proprietario Premium | Media | 0,5 gg |
| Visualizzare numero di studenti interessati | Proprietario Premium | Media | 0,5 gg |
| Gestire conversazioni con studenti | Proprietario | Alta | 1 gg |
| Segnalare un utente | Studente / Proprietario | Alta | 1 gg |
| Segnalare un annuncio | Studente | Alta | 0,5 gg |
| Recensire una casa | Studente | Alta | 1 gg |
| Recensire un coinquilino | Studente | Alta | 1 gg |
| Recensire il servizio | Studente / Proprietario | Media | 0,5 gg |
| Visualizzare recensioni di una casa | Studente | Alta | 0,5 gg |
| Visualizzare recensioni di un coinquilino | Studente | Alta | 0,5 gg |
| Gestire recensioni ricevute | Studente / Proprietario | Media | 0,5 gg |
| Contattare assistenza tramite bot | Tutti | Alta | 2 gg |
| Contattare assistenza umana | Tutti | Alta | 1 gg |
| Inviare richiesta di assistenza | Tutti | Alta | 0,5 gg |
| Ricevere notifiche | Studente / Proprietario | Alta | 1 gg |
| Gestire preferenze notifiche | Studente / Proprietario | Media | 0,5 gg |
| Gestire abbonamento Premium | Studente / Proprietario | Alta | 2 gg |
| Effettuare pagamento Premium | Studente / Proprietario | Alta | 2 gg |
| Disdire Premium | Studente / Proprietario Premium | Media | 0,5 gg |
| Gestire utenti | Admin | Critica | 1 gg |
| Visualizzare tutti gli annunci | Admin | Critica | 1 gg |
| Approvare o rifiutare annunci | Admin | Critica | 2 gg |
| Controllare foto degli annunci | Admin | Critica | 1,5 gg |
| Modificare o rimuovere annunci | Admin | Critica | 1 gg |
| Gestire segnalazioni | Admin | Critica | 1,5 gg |
| Sospendere utenti | Admin | Critica | 1 gg |
| Eliminare utenti | Admin | Alta | 0,5 gg |
| Gestire recensioni segnalate | Admin | Alta | 1 gg |
| Gestire richieste di assistenza | Admin | Alta | 1 gg |
| Gestire categorie e interessi | Admin | Media | 1 gg |
| Gestire piani Premium | Admin | Alta | 1 gg |
| Visualizzare statistiche piattaforma | Admin | Media | 2 gg |
| Visualizzare numero utenti | Admin | Media | 0,5 gg |
| Visualizzare numero annunci | Admin | Media | 0,5 gg |
| Visualizzare numero match | Admin | Media | 0,5 gg |
| Non visualizzare pubblicità | Studente / Proprietario Premium | Bassa | 0,2 gg |
| Visualizzare pubblicità | Visitatore / Utente Base | Media | 0,3 gg |
| Caricare più foto e di maggiori dimensioni | Proprietario Premium | Media | 0,5 gg |
| Inviare candidatura per un alloggio | Studente | Critica | 1 gg |
| Indicare di possedere già un alloggio | Studente | Alta | 0,5 gg |

## 4. Diagrammi dei casi d'uso

I diagrammi dei casi d'uso rappresentano le interazioni tra gli utenti e le funzionalità offerte dal sistema.

### 4.1 Attori

- Visitatore: utente non registrato o non autenticato.
- Studente: utente che cerca alloggi o coinquilini.
- Studente Premium: studente con accesso a funzionalità aggiuntive.
- Proprietario: utente che pubblica annunci immobiliari.
- Proprietario Premium: proprietario con accesso a funzionalità aggiuntive.
- Amministratore: utente che gestisce e controlla la piattaforma.
- Servizio di pagamento: sistema esterno utilizzato per i pagamenti degli abbonamenti.

### 4.2 Diagramma generale

![Diagramma generale dei casi d'uso](docs/diagrammi/casi-uso-generale.svg)

### 4.3 Ricerca alloggi e coinquilini

![Casi d'uso studente](docs/diagrammi/casi-uso-studente.svg)

### 4.4 Gestione annunci e funzionalità Premium

![Casi d'uso proprietario](docs/diagrammi/casi-uso-proprietario.svg)

### 4.5 Gestione account, assistenza e amministrazione

![Casi d'uso amministrazione](docs/diagrammi/casi-uso-amministrazione.svg)

## 5. User stories

Le user stories descrivono le funzionalità dal punto di vista degli utenti.

### Studente

- **US01:** Come studente, voglio registrarmi e creare un profilo personale.
- **US02:** Come studente, voglio cercare case in base al prezzo e alla posizione.
- **US03:** Come studente, voglio trovare coinquilini con interessi e abitudini simili alle mie.
- **US04:** Come studente, voglio visualizzare le case su una mappa per capire quanto sono vicine alla mia università.
- **US05:** Come studente, voglio salvare le case che mi interessano.
- **US06:** Come studente, voglio contattare altri studenti dopo aver ottenuto un match.
- **US07:** Come studente, voglio visualizzare il livello di compatibilità con un potenziale coinquilino.
- **US08:** Come studente, voglio creare un gruppo di coinquilini per cercare casa insieme.
- **US09:** Come studente, voglio cercare coinquilini anche se possiedo già un alloggio.
- **US10:** Come studente, voglio inviare una candidatura al proprietario di una casa.
- **US11:** Come studente, voglio lasciare recensioni su case e coinquilini.
- **US12:** Come studente Premium, voglio ricevere notifiche per nuovi alloggi e coinquilini compatibili.

### Proprietario

- **US13:** Come proprietario, voglio pubblicare annunci con foto e descrizioni.
- **US14:** Come proprietario, voglio modificare o eliminare i miei annunci.
- **US15:** Come proprietario, voglio visualizzare le candidature degli studenti e contattarli.
- **US16:** Come proprietario Premium, voglio mettere in evidenza i miei annunci e visualizzarne le statistiche.

### Utente generale

- **US17:** Come visitatore, voglio conoscere il funzionamento della piattaforma prima di registrarmi.
- **US18:** Come utente, voglio contattare l'assistenza in caso di problemi.
- **US19:** Come utente, voglio segnalare profili o contenuti sospetti.
- **US20:** Come utente, voglio poter attivare o disdire un abbonamento Premium.

### Amministratore

- **US21:** Come amministratore, voglio controllare e approvare gli annunci prima della pubblicazione.
- **US22:** Come amministratore, voglio gestire gli utenti e le segnalazioni ricevute.
- **US23:** Come amministratore, voglio visualizzare le statistiche della piattaforma.

## 6. Requisiti software

### 6.1 Requisiti funzionali

I requisiti funzionali descrivono le operazioni che il sito deve permettere di svolgere.

- **RF01:** Il sistema deve permettere la registrazione e il login degli utenti.
- **RF02:** Il sistema deve distinguere i ruoli di studente, proprietario e amministratore.
- **RF03:** Il sistema deve permettere agli studenti di creare e modificare il proprio profilo.
- **RF04:** Il sistema deve permettere la ricerca e il filtraggio degli annunci immobiliari.
- **RF05:** Il sistema deve mostrare le case su una mappa.
- **RF06:** Il sistema deve permettere la ricerca di coinquilini compatibili.
- **RF07:** Il sistema deve permettere ai proprietari di pubblicare e modificare annunci.
- **RF08:** Il sistema deve permettere agli studenti di salvare le case preferite.
- **RF09:** Il sistema deve consentire agli utenti di contattarsi.
- **RF10:** Il sistema deve permettere di inserire e visualizzare recensioni.
- **RF11:** Il sistema deve offrire un servizio di assistenza.
- **RF12:** Il sistema deve gestire gli account Base e Premium.
- **RF13:** L'amministratore deve poter controllare gli annunci e gestire le segnalazioni.
- **RF14:** Il sistema deve permettere la creazione di match reciproci.
- **RF15:** Il sistema deve permettere la creazione di gruppi di coinquilini.
- **RF16:** Il sistema deve permettere la gestione delle candidature agli annunci.
- **RF17:** Il sistema deve gestire le notifiche degli utenti.
- **RF18:** Il sistema deve permettere la ricerca di coinquilini anche a chi possiede già un alloggio.

### 6.2 Requisiti non funzionali

I requisiti non funzionali descrivono le caratteristiche che il sito deve avere.

- **RNF01:** Il sito deve essere semplice da utilizzare.
- **RNF02:** Il sito deve funzionare su computer, tablet e smartphone.
- **RNF03:** I dati personali degli utenti devono essere protetti.
- **RNF04:** Le password devono essere conservate in modo sicuro tramite hashing.
- **RNF05:** Le pagine devono caricarsi in tempi ragionevoli.
- **RNF06:** Il sistema deve impedire agli utenti di accedere alle funzioni riservate ad altri ruoli.
- **RNF07:** Il codice deve essere organizzato in modo da facilitare le modifiche future.

### 6.3 Requisiti di dominio

I requisiti di dominio sono le regole specifiche che riguardano il funzionamento della piattaforma.

- **RD01:** Ogni utente registrato deve avere un ruolo assegnato.
- **RD02:** Ogni annuncio deve contenere le informazioni principali della casa, come prezzo, posizione e descrizione.
- **RD03:** Solo i proprietari autorizzati possono modificare i propri annunci.
- **RD04:** Gli annunci devono essere controllati prima della pubblicazione.
- **RD05:** Il sistema di matching deve considerare budget, zona, interessi e abitudini degli studenti.
- **RD06:** Le case non più disponibili devono essere aggiornate o rimosse dagli annunci attivi.
- **RD07:** Le funzionalità Premium devono essere accessibili solo agli utenti con un abbonamento valido.
- **RD08:** Le recensioni devono rispettare le regole della piattaforma.
- **RD09:** Gli utenti devono poter segnalare annunci o profili sospetti.
- **RD10:** Un match viene creato quando due studenti esprimono interesse reciproco.
- **RD11:** Gli studenti possono contattarsi attraverso il sistema di matching solo dopo aver ottenuto un match.

## 7. Analisi SWOT

L'analisi SWOT permette di individuare i punti di forza e di debolezza del progetto, insieme alle opportunità e alle possibili minacce.

### 7.1 Analisi SWOT di Roomies

| Punti di forza (Strengths) | Punti di debolezza (Weaknesses) |
| --- | --- |
| Ricerca di case e coinquilini nella stessa piattaforma. | Numero limitato di utenti e annunci nella fase iniziale. |
| Matching basato su interessi e abitudini. | Difficoltà nel valutare la reale compatibilità tra due persone. |
| Servizio rivolto principalmente agli studenti universitari. | Necessità di controllare gli annunci e i profili. |
| Possibilità di creare gruppi per cercare casa insieme. | Costi di sviluppo e manutenzione della piattaforma. |
| Possibilità di cercare coinquilini anche se si possiede già un alloggio. | Scarsa notorietà iniziale rispetto ai competitor. |

| Opportunità (Opportunities) | Minacce (Threats) |
| --- | --- |
| Collaborazioni con università e associazioni studentesche. | Presenza di portali immobiliari già affermati. |
| Espansione in altre città universitarie. | Utilizzo di gruppi social gratuiti da parte degli studenti. |
| Introduzione di abbonamenti Premium. | Possibili annunci falsi e tentativi di truffa. |
| Sviluppo di un'applicazione mobile. | Scarsa disponibilità degli studenti a pagare per il servizio. |
| Crescente necessità di trovare alloggi per studenti fuori sede. | Possibile ingresso di nuovi competitor. |

### 7.2 Analisi SWOT del competitor Amber

Amber è una piattaforma internazionale specializzata nella ricerca di alloggi per studenti universitari.

| Punti di forza (Strengths) | Punti di debolezza (Weaknesses) |
| --- | --- |
| Presenza a livello internazionale. | Servizio maggiormente orientato alla ricerca di alloggi rispetto al matching tra coinquilini. |
| Specializzazione negli alloggi universitari. | La disponibilità degli alloggi dipende dalla città. |
| Ampia offerta di strutture e alloggi. | Alcune soluzioni abitative potrebbero non essere adatte agli studenti con budget ridotti. |
| Piattaforma già conosciuta nel settore. | Minore specializzazione sulle esigenze locali rispetto a un servizio dedicato inizialmente alla Lombardia. |

| Opportunità (Opportunities) | Minacce (Threats) |
| --- | --- |
| Espansione in nuove città universitarie. | Concorrenza di altre piattaforme immobiliari. |
| Collaborazioni con università e strutture residenziali. | Aumento dei prezzi degli affitti. |
| Aumento della mobilità internazionale degli studenti. | Utilizzo di servizi alternativi gratuiti. |
| Introduzione di nuove funzionalità per gli studenti. | Nascita di piattaforme specializzate nel matching tra coinquilini. |

### 7.3 Confronto con il competitor

Amber rappresenta un concorrente importante per la ricerca di alloggi universitari.

Roomies vuole differenziarsi concentrandosi maggiormente sulla ricerca di coinquilini compatibili, sulla creazione di gruppi e sulle esigenze degli studenti universitari italiani.

Il principale svantaggio di Roomies rispetto ad Amber è la mancanza iniziale di una base di utenti e di annunci già consolidata.

## 8. Sviluppi futuri

In futuro il progetto potrebbe essere ampliato con nuove funzionalità, tra cui:

- Verifica dell'identità degli utenti.
- Sviluppo di un'applicazione per Android e iOS.
- Miglioramento del sistema di matching.
- Introduzione di una chat interna in tempo reale.
- Collaborazioni con università e associazioni studentesche.
- Espansione in altre città italiane ed europee.
- Introduzione di ulteriori funzionalità Premium.

Lo sviluppo iniziale si concentrerà sulle funzioni principali, come la registrazione, la ricerca delle case, la ricerca dei coinquilini e la gestione degli annunci.
