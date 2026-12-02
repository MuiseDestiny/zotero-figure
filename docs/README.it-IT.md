# Zotero Figure

Estrai figure, tabelle e formule dai PDF in Zotero.

[English](../README.md) | [简体中文](README.zh-CN.md) | [Italiano](README.it-IT.md) | [Русский](README.ru-RU.md) | [日本語](README.ja-JP.md) | [Español](README.es-ES.md)

Zotero Figure rileva figure, tabelle, formule isolate, didascalie e note a piè di tabella. Lettura, rendering e rilevamento del layout PDF vengono eseguiti localmente con il modello incluso nel plugin.

## Funzioni

- Elimina singoli risultati locali dal menu delle schede della libreria, oppure cancella un documento dall’intestazione della colonna o dal pulsante accanto al filtro del documento. La cancellazione comprende tutti gli allegati PDF e i risultati nascosti dai filtri. La conferma consente di eliminare anche le annotazioni generate da Figure; i PDF originali e le note salvate vengono conservati. Una nuova analisi può ricreare i risultati. L’eliminazione non è disponibile durante l’analisi o l’aggiornamento degli allegati interessati.
- Analizza i PDF localmente, senza caricare pagine o scaricare un modello durante l'esecuzione.
- Se una figura di grandi dimensioni può essere abbinata alla didascalia numerata nella pagina successiva, il risultato apre la pagina della figura.
- Mostra i risultati in un pannello Reader dedicato, con filtri per tipo combinabili che nascondono i tipi non disponibili e con l'avanzamento dell'analisi.
- Consente di copiare, salvare o fissare immagini; modificare le didascalie o correggere i ritagli in una finestra adattata alla pagina PDF; aprire la pagina PDF; aggiungere a una nota o eliminare il risultato.
- Usa la rotella del mouse su un’immagine fissata per ingrandirla fino a 6 volte la dimensione iniziale.
- Nel PDF Reader, fai clic con il pulsante destro su un'annotazione immagine selezionata per aggiungerla ai risultati locali dell'analisi; i tag Figure, Table o Formula esistenti vengono mantenuti.
- Raccoglie i risultati di più documenti nella **Libreria di figure PDF**, con filtri per documento, anno, categoria, tipo e didascalia. Consente di alternare tra la vista a cascata e le colonne per documento memorizzando la scelta; nelle colonne i risultati mantengono un ordine stabile per pagina e sono disposti in righe di confronto allineate, facoltativamente denominate. Trascina le intestazioni per riordinare le colonne e le schede all'interno di un documento per riorganizzare le righe, oppure fai clic con il pulsante destro su un'immagine per aggiungerla a un gruppo di confronto. Quando un documento contribuisce con più immagini a un gruppo, la cella mostra un'immagine principale e miniature a sinistra; seleziona una miniatura per renderla principale. Sciogli un gruppo per rimuovere la relativa riga di confronto e usa il controllo di scala nella barra degli strumenti per ridimensionare tutte le anteprime.
- I layout di confronto vengono salvati localmente in `zotero-figure/comparison-layouts.json` nella cartella dei dati di Zotero, consentendo tabelle di grandi dimensioni. I layout esistenti vengono migrati automaticamente; includi questo file nei backup. I layout non vengono sincronizzati tramite Zotero Sync.
- Le schede usano evidenziazioni delicate al passaggio del puntatore e alla selezione. Il clic destro seleziona la scheda e ne mantiene l'evidenziazione mentre il menu è aperto; il doppio clic apre il PDF di origine.
- Analizza in batch elementi della libreria o allegati PDF e, facoltativamente, crea note o annotazioni Zotero.
- Traduce le didascalie quando Zotero PDF Translate è installato.
- Facoltativamente riconosce il LaTeX tramite SiliconFlow `Qwen/Qwen3.6-35B-A3B`, lo renderizza localmente con KaTeX e consente di copiarlo, riconoscerlo di nuovo o modificarlo con un editor sorgente CodeMirror e un'anteprima KaTeX in tempo reale.
- Crea note Zotero con immagini PNG incorporate che rimandano al PDF di origine.
- Facoltativamente duplica i risultati locali come annotazioni immagine Zotero per sincronizzazione e interoperabilità.
- Interfaccia in inglese, cinese semplificato, italiano e russo.

## Requisiti

- Zotero 9, Zotero 10 o Zotero 11 (beta).
- L'XPI di Zotero Figure dall'[ultima versione](https://github.com/MuiseDestiny/zotero-figure/releases/latest).
- Solo per l'OCR delle formule: accesso alla rete e una chiave API SiliconFlow o di un servizio personalizzato compatibile con OpenAI.

Java e `pdffigures2.jar` non sono necessari.

## Installazione

1. Scarica `zotero-figure.xpi` dall'ultima versione.
2. In Zotero apri `Strumenti > Plugin`, scegli l'installazione da file e seleziona l'XPI.
3. Riavvia Zotero se richiesto.

## Punti di accesso

- **Reader PDF:** Apri un PDF, seleziona l'icona Zotero Figure nella barra laterale sinistra e avvia l'analisi di figure, tabelle e formule.
- **Libreria di figure:** Apri `Strumenti > Libreria di figure PDF` per esplorare i risultati di più documenti. Fai doppio clic su una scheda per aprire il PDF di origine.
- **Elaborazione batch:** Seleziona elementi della libreria o allegati PDF, fai clic con il pulsante destro e apri `PDF Figure >` per analizzare, aggiungere risultati alle note o creare annotazioni. Seleziona annotazioni immagine e scegli `Aggiungi a Figure` per importarle in batch.
- **Preferenze:** Apri il pannello delle preferenze PDF Figure per gestire il modello integrato, la sincronizzazione delle annotazioni e l'OCR delle formule, oppure per aprire direttamente la Libreria di figure. Usa **Converti formule esistenti** per riconoscere le formule non memorizzate in tutte le librerie.

## Privacy

Analisi, rendering, rilevamento del layout e archiviazione dei risultati rimangono sul computer. I risultati locali non usano Zotero Sync a meno che non venga attivata la duplicazione come annotazioni.

L’OCR delle formule è facoltativo. Nelle preferenze, **Personalizza** consente di impostare URL API Chat Completions compatibile con OpenAI, chiave e modello con supporto immagini. Sono accettati URL di base e URL completi `/chat/completions`. **Salva e verifica** controlla automaticamente la connessione con una richiesta di solo testo, senza verificare il supporto immagini. È possibile ripristinare i valori predefiniti SiliconFlow. Il riconoscimento invia al servizio configurato solo ritagli PNG delle formule, mai pagine PDF complete. Le chiavi sono salvate nel gestore delle credenziali di Zotero; quelle nelle vecchie preferenze vengono rimosse dopo il salvataggio sicuro. L’uso dell’API può comportare costi.

## Collegamenti

- [Versioni](https://github.com/MuiseDestiny/zotero-figure/releases)
- [Segnalazioni](https://github.com/MuiseDestiny/zotero-figure/issues)
- [Licenza AGPL-3.0-or-later](../LICENSE)
