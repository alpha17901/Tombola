# 🎄 Tombolata di Natale

Il tabellone della tombola da proiettare in sala, su proiettore o TV.
È una sola pagina (`index.html`): si apre direttamente sul tabellone e non serve internet né alcun server.

## File

```
index.html
README.md
voci/1.mp3 … voci/90.mp3
voci/ambo.mp3  terno.mp3  quaterna.mp3  cinquina.mp3  tombola.mp3
```

I percorsi sono relativi (`voci/…`): basta tenere la cartella `voci` accanto a `index.html`.
Il nome della cartella va scritto tutto minuscolo.
Se manca qualche file audio, per quel numero o premio parla la voce del browser.

## Come aprirlo

- **Sul PC**: doppio clic su `index.html` (meglio con Chrome o Edge), poi **⛶** o il tasto **F** per lo schermo intero.
- **Su GitHub Pages** (facoltativo):
  1. Crea un repository pubblico.
  2. Carica `index.html`, `README.md` e la cartella `voci` intera.
  3. In **Settings → Pages** scegli il branch `main`, cartella `/ (root)`.
  4. Il sito sarà su `https://TUONOME.github.io/NOMEREPO/`.

## Comandi

| Cosa | Come |
|---|---|
| Estrarre un numero | **Estrai numero** oppure **barra spaziatrice** |
| Segnare o togliere un numero a mano | clic sulla casella del tabellone |
| Annullare l'ultima estrazione | **↶ Annulla ultimo** |
| Vedere tutti i numeri usciti | **Tutti i numeri ›** oppure tasto **T** (in ordine di uscita o numerico) |
| Schermo intero | **⛶** oppure tasto **F** |
| Voce / effetti sonori | 🗣️ e 🔊 in alto a destra (la scritta **MP3** indica che i file in `voci/` sono stati trovati) |
| Nuova partita | **⟲ Nuova partita**: chiede conferma e si conferma solo con un clic del mouse, mai con la tastiera |

## Premi

In alto c'è “Si va per” con **Ambo, Terno, Quaterna, Cinquina, Tombola**: il premio in palio è evidenziato in oro.

Quando qualcuno vince, clicca il premio. Puoi scrivere il nome del vincitore, per esempio “Nonna Maria, tavolo 4”, poi premi **🎉 Festeggia!**.
Partono la scritta grande, i coriandoli, la fanfara e la voce (“Abbiamo un ambo!”).
La vincita finisce nella barra **Vincite** in basso, con l'ora e a quale numero estratto è arrivata.

Vincere un premio chiude anche quelli più piccoli ancora aperti. Per esempio, una tombola senza cinquina chiude anche la cinquina.
Un premio assegnato per errore si riapre cliccandolo di nuovo.

## Da sapere

- **Salvataggio automatico**: numeri, premi e vincite restano salvati nel browser (`localStorage`).
  Se chiudi o ricarichi la pagina, la partita riprende da dove era.
  Usa lo stesso PC e lo stesso browser per tutta la serata.
- **Audio**: i browser fanno partire suoni e voce solo dopo il primo clic sulla pagina.
- **Schermo**: tabellone e numero grande si adattano da soli alla finestra.
  Funzionano su TV 4K, su proiettori 1024×768 o 800×600 e anche con lo schermo in verticale.
