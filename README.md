# 🎄 Tombolata di Natale

Il tabellone da proiettare in sala, più le cartelle da giocare sul telefono.
I numeri estratti arrivano **in diretta** sui telefoni.
È un sito statico: basta GitHub Pages, senza server propri e senza account.

## File da caricare

```
index.html
README.md
voci/1.mp3 … voci/90.mp3
voci/ambo.mp3  terno.mp3  quaterna.mp3  cinquina.mp3  tombola.mp3
```

I percorsi sono relativi (`voci/…`), quindi la pagina funziona a qualunque indirizzo.
Su GitHub i nomi dei file distinguono maiuscole e minuscole: la cartella va chiamata `voci`, tutto in minuscolo.

## Pubblicare su GitHub Pages (dal browser, senza programmi)

1. Su github.com fai **New repository**, per esempio `tombolata`, scegli **Public** e crealo.
2. Clicca **Add file → Upload files**.
3. Trascina `index.html`, `README.md` e la **cartella** `voci` intera, poi premi **Commit changes**.
4. Vai in **Settings → Pages** e imposta **Source: Deploy from a branch**, branch `main`, cartella `/ (root)`. Salva.
5. Dopo 1–2 minuti il sito è su `https://TUONOME.github.io/tombolata/`.

Indirizzi utili:

- Proiettore: `https://TUONOME.github.io/tombolata/#tabellone`
- Telefoni, già nella sala giusta: `https://TUONOME.github.io/tombolata/#giocatore-1234`
  (al posto di 1234 metti il codice sala che vedi sul tabellone).
  Fanne un QR code e mettilo sui tavoli: chi lo inquadra deve solo scrivere il proprio nome.

## Come si gioca

**Chi estrae (tabellone)**

1. In alto a destra c'è **📱 Sala 1234** con lo stato del collegamento.
   Gli stati sono 🟢 Connesso, 🟠 In connessione… e 🔴 Disconnesso.
   Cliccandolo appare il codice in grande da mostrare alla sala.
2. **Estrai numero** (o barra spaziatrice). Il numero compare subito sui telefoni collegati.
3. **🎟️ Dai una cartella**: quando qualcuno paga una cartella in più, scrivi il nome (facoltativo) e premi il pulsante grande.
   Esce “Cartella 1”, poi 2, 3… Di' quel numero al giocatore, o stampa i biglietti.
4. **Vincite**: quando un telefono fa un premio, sul tabellone si apre da sola la finestra **📣 Richiesta dal telefono**.
   La cartella è già controllata: se è tutto verde premi **✓ Sì, ha vinto!**.
   Partono il nome in grande, la voce (“Abbiamo un ambo!”) e la riga nello storico in basso.
   Se qualcuno grida “ambo!” senza telefono: **🏆 Controlla vincita** e scrivi il numero della cartella.

**Chi gioca (telefono)**

1. Apre il link (o il QR), scrive nome e codice sala.
2. Vede in alto il numero appena uscito con la sua frase della smorfia.
   Sotto c'è lo stato del collegamento: Connesso, In connessione o Disconnesso.
3. Le cartelle si segnano da sole. Chi preferisce segnare a mano toglie la spunta da “Segna da solo”.
   Si possono segnare **solo i numeri già usciti sul tabellone**: toccandone un altro appare “Il 47 non è ancora uscito”.
4. Ogni telefono ha una **cartella gratuita** (numero da 1000 in su).
   Per quelle in più tocca **➕ Ho un'altra cartella** e scrive il numero ricevuto (1, 2, 3…).
   Il telefono la accetta **solo se l'organizzatore l'ha davvero assegnata**.
   Altrimenti risponde “Questa cartella non è stata ancora assegnata dall'organizzatore”.
   Se l'organizzatore la toglie dall'elenco, sparisce anche dal telefono.
5. Ambo, terno, ecc. si calcolano sempre sui numeri estratti dal tabellone.
   Quando c'è un premio, il telefono festeggia e avvisa da solo il tabellone, che ricontrolla comunque la cartella.

## Come funziona la diretta

GitHub Pages può solo mostrare file: non può passare messaggi tra i dispositivi.
Per la diretta la pagina usa **MQTT su WebSocket**, il protocollo dei messaggi istantanei.
Si appoggia a due server pubblici gratuiti, senza account: **HiveMQ** ed **EMQX**.
Si collega a entrambi: basta che ne funzioni uno.

- Il tabellone pubblica lo stato della partita (numeri, premi, vincite, cartelle assegnate) a ogni modifica.
  Lo ripubblica comunque ogni 20 secondi.
- Il server conserva l'ultimo stato. Quando un telefono si apre o si ricarica chiede subito lo stato al tabellone.
  Così riceve in un attimo i numeri già usciti, l'ultimo numero e le cartelle assegnate.
  Nel frattempo mostra l'ultimo stato che aveva salvato.
- Se la connessione cade (Wi-Fi, schermo spento, server che si riavvia), la pagina si ricollega da sola.
  Riprova da 1 a 15 secondi, e subito quando il telefono torna in primo piano. Appena ricollegata riceve lo stato completo: nessun numero si perde.
- Quando un telefono fa un premio, manda la richiesta su un secondo canale ascoltato dal tabellone.
- I messaggi sono **cifrati** con una chiave ricavata dal codice sala: sul server pubblico nessuno legge nomi e numeri senza la sala.
- Le cartelle non viaggiano mai: ogni cartella si ricava dal suo numero con la stessa formula su tutti i dispositivi.

Perché non ntfy.sh (usato nella versione precedente): ntfy.sh **rifiuta le pubblicazioni che arrivano da una pagina web**.
Risponde con l'errore 403 “blocked” anche da github.io. Per questo i numeri non arrivavano ai telefoni.

## Limiti da conoscere

- **Serve internet**, sul PC del tabellone e sui telefoni. Basta poco traffico: pochi KB al minuto.
- **Server pubblici gratuiti**: HiveMQ ed EMQX li offrono per prove e piccoli progetti, senza garanzie.
  Se in futuro cambiassero, si sostituisce l'indirizzo nella lista `brokers` in cima allo script di `index.html`.
  Non ho provato la pagina con decine di telefoni insieme.
- **Protezione**: la cifratura impedisce a chi passa di leggere o falsificare i messaggi.
  Il codice sala però ha solo 4 cifre: chi conosce il programma e si impegna potrebbe indovinarlo.
  Le vincite le conferma sempre l'organizzatore, sui numeri estratti davvero.
  Nei nomi scrivi solo il necessario (es. “Maria, tavolo 4”).
- **Cartelle extra**: si aggiungono solo con il telefono collegato alla sala, perché serve l'elenco aggiornato dell'organizzatore.
- **Senza codice sala** il telefono funziona come una cartella di carta: si segna a mano qualunque numero.
  Non si aggiungono cartelle extra e le vincite si controllano col pulsante “Controlla vincita” del tabellone.
- **Le cartelle date restano nel browser del PC del tabellone.** Usa sempre lo stesso PC e lo stesso browser per tutta la serata.
- **Cartella gratuita**: il numero è scelto a caso dal telefono tra 1000 e 9999.
  Può capitare, raramente, che due telefoni abbiano la stessa cartella gratuita.
  Non è un problema: vincono insieme e l'Host decide.
- **Audio**: i browser fanno partire l'audio solo dopo il primo clic sulla pagina.
