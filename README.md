# Lezioni — registra, trascrivi, studia

**Lezioni** è un'app gratuita che gira nel browser e trasforma le lezioni di un corso in materiale di studio pronto. Registra la lezione dal vivo (o importa un audio già registrato), la trascrive e ne ricava appunti ordinati, mappe mentali, un'infografica e un documento Word per ogni lezione.

👉 **Apri l'app: https://molant85.github.io/skiu/**

Non serve installare nulla e non serve creare un account: basta Chrome, sul computer o sul telefono Android.

---

## Cosa fa

- **Registra le lezioni in presenza**, anche per ore. Ogni 30 minuti la registrazione si ferma e riparte da sola, senza perdere audio, e intanto i pezzi già registrati vengono trascritti.
- **Importa audio esterni** (mp3, m4a, wav, ogg, webm, mp4), per esempio registrazioni fatte con il telefono o con un registratore.
- **Trascrive** con Gemini 3.5 Transcribe di Google. Se la quota gratuita di Google finisce, può passare in automatico a Whisper (tramite Groq).
- **Organizza gli appunti** per argomento:
  - una frase che riassume la lezione e il riassunto;
  - i punti chiave e gli argomenti, ciascuno con il minuto e l'ora in cui se ne è parlato;
  - le citazioni importanti del docente;
  - il glossario, le domande di ripasso e le cose da approfondire, i compiti e le scadenze.
- **Mappa mentale** di ogni lezione e **mappa del corso**, divisa per argomento, che si aggiorna lezione dopo lezione.
- **Infografica** di fine lezione, scaricabile come immagine.
- **Documento Word (.docx)** per ogni lezione, con appunti, riferimenti temporali, mappa, infografica e trascrizione.
- **Cartella del corso**: tutti i documenti del corso, scaricabili anche insieme in un file .zip.
- **Ripasso**: domande da tutte le lezioni del corso, in ordine casuale, con la possibilità di ripetere solo quelle sbagliate.
- **Chiedi alla lezione**: fai una domanda e l'app risponde usando solo quello che è stato detto a lezione.
- **Ascolto**: tocchi un argomento o una citazione e l'audio riparte da quel punto.

## Come iniziare (5 minuti)

1. Apri **https://molant85.github.io/skiu/** in Chrome.
2. Crea una chiave gratuita su **https://aistudio.google.com/apikey** (accedi con il tuo account Google, poi "Create API key").
3. Nell'app: **⚙ Impostazioni → Trascrizione**. Incolla la chiave e premi "Salva e verifica chiave": deve comparire "✓ Chiave inserita con successo".
4. *(Facoltativo)* In **Corsi e glossari** crea il tuo corso e scrivi i termini tecnici, uno per riga: aiutano molto il riconoscimento.
5. *(Facoltativo)* Per avere un motore di riserva gratuito crea una chiave su **https://console.groq.com/keys** e inseriscila in Impostazioni.
6. Scegli il corso, premi **● Avvia registrazione** e consenti l'uso del microfono.

Sul telefono: menu ⋮ di Chrome → **"Aggiungi a schermata Home"**, così l'app si apre con un tocco.

## Privacy: dove finiscono i dati

- **Lezioni, audio, appunti e chiavi restano solo nel tuo browser**, sul tuo dispositivo. Non esiste un server dell'app e nessuno, nemmeno l'autore, può vederli.
- L'audio viene inviato a **Google** (o a **Groq**) solo per la trascrizione e per gli appunti, con la **tua** chiave e secondo le condizioni di quei servizi.
- Ogni dispositivo ha le sue lezioni: quelle registrate sul telefono non compaiono sul computer. Per conservarle, scarica i documenti Word o la cartella del corso.
- Se cancelli i dati di navigazione del sito, le lezioni salvate nell'app vengono cancellate.

## Consigli per la lezione

- **Chiedi il permesso** al docente (e ai presenti) prima di registrare.
- Metti il dispositivo vicino al docente, in carica, con **lo schermo acceso**.
- Non chiudere la scheda durante la registrazione. Se succede, al riavvio l'audio già salvato viene recuperato.

## Limiti da conoscere

- Le quote gratuite di Google e Groq hanno dei limiti giornalieri: controllali nel tuo account. Una lezione di 2 ore usa circa 4-10 richieste.
- Gemini 3.5 Transcribe è ancora un servizio in anteprima di Google e può cambiare.
- I minuti indicati negli appunti sono **stimati** dalla trascrizione, non esatti al secondo. Per gli audio importati, l'ora di inizio è ricavata dalla data del file.
- Su Android i file scaricati finiscono nella cartella Download.
- È uno strumento personale offerto gratuitamente **così com'è**, senza garanzie né assistenza. La correttezza degli appunti va sempre verificata: l'intelligenza artificiale può sbagliare.

---

## Aggiornamenti

Le novità più recenti in alto.

### 29 novembre 2026
- **Documento Word per ogni lezione**, con appunti, minuti e orari, citazioni, mappa mentale, infografica e trascrizione.
- **Cartella del corso**: elenco dei documenti e download di tutti insieme in un file .zip.
- Mappa mentale della lezione e **mappa del corso** per argomento.
- **Infografica** di fine lezione.
- Pagina del corso con **ripasso a domande** e glossario unico.
- Appunti con **riferimenti temporali** (parte, minuto, ora) e **citazioni del docente**.
- **Importazione di file audio** esterni.

### 28 novembre 2026
- Prima versione: registrazione con riavvio automatico ogni 30 minuti, trascrizione con Gemini 3.5 Transcribe e riserva Groq, appunti automatici, chat sulla lezione, esportazione in Markdown e PDF, recupero dopo un'interruzione.

### Prossimamente
- *(spazio per le prossime novità)*

---

## Segnalazioni e suggerimenti

Hai trovato un problema o hai un'idea? Apri una segnalazione nella sezione **[Issues](https://github.com/Molant85/skiu/issues)** di questo repository, descrivendo cosa stavi facendo, su quale dispositivo e browser, e l'eventuale messaggio di errore.

## Per chi vuole guardare il codice

L'intera app è un unico file, `index.html` (HTML, CSS e JavaScript, senza librerie esterne né installazione). Per provarla in locale basta servirla da un indirizzo `https://` o `http://localhost`, perché il microfono non funziona su pagine aperte da file.

## Licenza

Rilasciata con licenza **MIT** (vedi il file [LICENSE](LICENSE)): chiunque può usare, copiare, modificare e ridistribuire il codice, anche per scopi commerciali, mantenendo l'avviso di copyright. Il software è fornito "così com'è", senza garanzie.
