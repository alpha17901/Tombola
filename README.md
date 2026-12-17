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

1. In alto a destra c'è **📱 Sala 1234**. Il pallino verde vuol dire che i telefoni ricevono i numeri.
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
3. Le cartelle si segnano da sole. Chi preferisce segnare a mano toglie la spunta da “Segna da solo”.
4. Ogni telefono ha una **cartella gratuita** (numero da 1000 in su).
   Per quelle in più tocca **➕ Ho un'altra cartella** e scrive il numero ricevuto (1, 2, 3…).
5. Quando fa un premio, il telefono festeggia e avvisa da solo il tabellone.

## Come funziona la diretta

GitHub Pages può solo mostrare file: non può passare messaggi tra i dispositivi.
Per la diretta la pagina usa **ntfy.sh**, un servizio gratuito e pubblico di messaggi istantanei, senza account.

- Il tabellone pubblica lo stato della partita (numeri, premi, vincite, cartelle date) a ogni estrazione.
  Lo pubblica su un canale che dipende dal codice sala.
- I telefoni ascoltano quel canale e ricevono tutto in meno di un secondo.
  Chi entra a partita iniziata riceve subito i numeri già usciti, perché ntfy conserva i messaggi per 12 ore.
- Quando un telefono fa un premio, manda una richiesta su un secondo canale ascoltato dal tabellone.
- Le cartelle non viaggiano mai: ogni cartella si ricava dal suo numero con la stessa formula su tutti i dispositivi.
  Per questo il tabellone può controllare qualunque cartella da solo.

Se internet manca, si gioca lo stesso. Il pallino diventa rosso e sui telefoni ricompare il campo per segnare a mano.

## Limiti da conoscere

- **Serve internet**, sul PC del tabellone e sui telefoni. Basta poco traffico: pochi KB a numero.
- **Canale pubblico**: chi conosce il codice sala e l'indirizzo del canale può leggere i numeri usciti e i nomi dei vincitori.
  Potrebbe anche inviare messaggi falsi. Le vincite però le conferma sempre l'Host, con i numeri estratti davvero.
  Non scrivere nei nomi niente di più del necessario (es. “Maria, tavolo 4”).
  Per una nuova serata puoi cambiare il codice con “Cambia codice sala”.
- **Limiti di ntfy.sh**: il servizio gratuito limita le connessioni contemporanee che arrivano dalla stessa rete.
  Con tanti telefoni sullo **stesso Wi-Fi** (indicativamente oltre 25–30) alcuni potrebbero non collegarsi.
  Quei telefoni restano in “segno a mano”. Con i dati mobili il problema di solito non c'è.
  Per eventi grandi si può installare un proprio server ntfy e cambiare `server` in cima allo script di `index.html`.
- **Le cartelle date restano nel browser del PC del tabellone.** Usa sempre lo stesso PC e lo stesso browser per tutta la serata.
- **Cartella gratuita**: il numero è scelto a caso dal telefono tra 1000 e 9999.
  Può capitare, raramente, che due telefoni abbiano la stessa cartella gratuita.
  Non è un problema: vincono insieme e l'Host decide.
- **Audio**: i browser fanno partire l'audio solo dopo il primo clic sulla pagina.
