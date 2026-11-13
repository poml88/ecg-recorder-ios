---
title: "App ECG Recorder per Polar H10 (iOS)"
title_tagline: "Registra, rivedi ed esporta l’ECG"
subtitle: "Registra i dati del Polar H10, rivedi gli ECG live e salvati e condividi estratti di 30 secondi in PDF su iPhone e iPad."
description: "Registra ECG, HR, RR e HRV con il Polar H10. Rivedi gli ECG live, riapri le registrazioni salvate ed esporta estratti di 30 secondi in PDF e dati in CSV ed EDF."
screenshots_string: "Schermate"
screenshots_intro: "Scopri la registrazione, la revisione ECG live, gli ECG salvati, l’esportazione PDF e Apple Health. Tocca una schermata per ingrandirla."
lang: it
permalink: /it/
---

<section class="landing-intro">
  <p class="eyebrow">Pensata per gli utenti Polar H10 che vogliono usare i propri dati su iPhone e iPad</p>
  <p class="lead">Registra ECG, frequenza cardiaca, intervalli RR e HRV dal Polar H10. Rivedi i dati ECG precedenti mentre la registrazione continua, riapri le registrazioni salvate e condividi in PDF i 30 secondi che ti interessano.</p>

  <div class="value-grid">
    <div class="value-card">
      <h3>Registra sessioni complete</h3>
      <p>Acquisisci dati ECG, HR, RR e HRV dal Polar H10 con timestamp e tempo trascorso.</p>
    </div>
    <div class="value-card">
      <h3>Rivedi gli ECG live e salvati</h3>
      <p>Scorri e ingrandisci gli ultimi cinque minuti dell’ECG live oppure apri una registrazione salvata nel visualizzatore di file integrato.</p>
    </div>
    <div class="value-card">
      <h3>Condividi 30 secondi di ECG in PDF</h3>
      <p>Esporta l’ECG più recente o un estratto selezionato dalla revisione live o da una registrazione salvata. Conserva le sessioni complete in CSV, EDF e file di testo legacy.</p>
    </div>
  </div>

  <div class="trust-strip" aria-label="Funzionalità principali">
    <span>Acquisizione ECG a 130 Hz</span>
    <span>Esportazione CSV, EDF, PDF</span>
    <span>Apple Health per HR, RR e HRV</span>
    <span>Revisione live e visualizzatore di file</span>
  </div>
</section>

{% include screenshots.html %}

## Perché le persone usano questa app

- Registrare ECG dal Polar H10 senza bisogno di Mac o PC.
- Esportare i dati in formati adatti all’analisi, alla condivisione o all’archiviazione.
- Rivedere i grafici ECG, HR, RR e HRV mentre la registrazione continua.
- Riaprire gli ECG salvati, passare da un marcatore all’altro ed esportare estratti selezionati di 30 secondi in PDF.

## Rivedi i dati senza interrompere la registrazione

Tocca il pulsante pausa in un grafico live per esaminare i dati mentre la registrazione continua in background. Per l’ECG puoi scorrere e ingrandire con due dita una vista fissa degli ultimi cinque minuti, regolare la velocità della carta e il guadagno di ampiezza e usare il cursore centrale per individuare un momento. Tocca il pulsante di riproduzione per tornare al tracciato live. Anche i grafici HR, RR e HRV consentono di scorrere e ingrandire i dati durante la revisione.

Imposta marcatori durante la registrazione oppure posiziona un marcatore sul cursore durante la revisione ECG. I marcatori inseriti durante la revisione vengono salvati nella registrazione EDF+ se rientrano nell’intervallo della registrazione in corso.

## Apri gli ECG salvati

Il visualizzatore di file integrato consente di sfogliare gli ECG sul dispositivo o in iCloud Drive, se abilitato. Apri le registrazioni EDF, CSV o TXT legacy dell’app direttamente su iPhone o iPad, scorri il tracciato, ingrandisci con due dita e regola il guadagno di ampiezza. Usa il cursore di posizione per spostarti nella sessione oppure raggiungi un marcatore con i pulsanti precedente/successivo o con l’elenco dei marcatori.

## Esporta i 30 secondi che scegli

Dal grafico ECG live puoi esportare direttamente gli ultimi 30 secondi. Per scegliere un momento precedente, entra nella revisione live o apri una registrazione salvata, sposta il cursore centrale sul momento desiderato e tocca **Select 30 s**, poi **Save PDF**. La selezione viene centrata sul cursore quando possibile e spostata verso l’interno in prossimità dell’inizio o della fine. Se sono disponibili meno di 30 secondi, viene usata la durata disponibile.

I PDF usano una griglia ECG A4 a 25 mm/s e 10 mm/mV, pronta da visualizzare, condividere o stampare. Ogni PDF contiene l’estratto selezionato; le registrazioni complete restano disponibili come file di dati per ulteriori analisi. L’esportazione PDF richiede l’accesso premium.

## Come funziona
Collega il Polar H10 via Bluetooth, avvia una registrazione e visualizza i dati in arrivo in tempo reale su iPhone o iPad. L’app registra ECG, frequenza cardiaca (HR) e intervalli R-R (RR) e può calcolare l’HRV dagli intervalli RR accettati. **La versione minima del firmware H10 per l’ECG è 3.0.35.**

Con l’accesso premium tramite abbonamento o acquisto una tantum, le registrazioni vengono salvate nella cartella di ECG Recorder sul dispositivo o in iCloud Drive, se abilitato, e sono accessibili nell’app File. I nomi dei file si basano sull’ora di inizio della registrazione. L’ECG viene esportato come `.csv`, `.edf` e file di testo ASCII legacy. HR e RR vengono esportati come `.csv` e file di testo ASCII legacy. L’HRV viene esportata come `.csv`. I file CSV includono timestamp locali e secondi trascorsi, quindi in genere non serve creare manualmente una colonna del tempo separata. Le funzioni premium includono anche grafici live di ECG, HR, RR e HRV con revisione, oltre all’esportazione PDF dall’ECG live e dalle registrazioni salvate.

## Esportazione e analisi
- `ECG`: campionato a circa 130 Hz in microvolt (`uV`), esportato come `.csv`, `.edf` e testo ASCII legacy.
- `HR`: circa un valore al secondo, esportato come `.csv` e testo ASCII legacy.
- `RR`: intervallo battito per battito in millisecondi, esportato come `.csv` e testo ASCII legacy.
- `HRV`: calcolata dagli intervalli RR accettati ed esportata come `.csv` con RMSSD e SDNN.

L’esportazione CSV dell’ECG contiene timestamp e secondi trascorsi. Apri le registrazioni salvate nel visualizzatore di file dell’app oppure usa i file `.edf` in [EDFbrowser](https://www.teuniz.net/edfbrowser) e i CSV in Numbers o Excel. Per condividere o stampare, esporta un estratto ECG selezionato di 30 secondi in PDF A4 dalla revisione live o dal visualizzatore di file, oppure gli ultimi 30 secondi direttamente dal grafico live. Sono disponibili [dati ECG di esempio](/ecg-examples/examples.html) e [video dimostrativi](/demo-video/videos.html) per l’importazione in Apple Numbers ed EDFbrowser.

## Supporto e contatti
Per domande o commenti, scrivi a **ecg-recorder [ a t ] cmdline [ d o t ] net**. In alternativa, apri una issue su [GitHub](https://github.com/poml88/ecg-recorder-ios).

## Nota sul supporto Apple Health
Apple non consente alle app di terze parti di scrivere tracciati ECG in Apple Health, fatta eccezione per gli ECG registrati con Apple Watch. Questa app può però esportare altri tre tipi di dati in Apple Health quando l’opzione è attivata nelle impostazioni: frequenza cardiaca, intervalli battito per battito e HRV (SDNN).

## Video dimostrativi
Dai un’occhiata ai video dimostrativi e ai dati di esempio per aprire le registrazioni in Apple Numbers o EDFbrowser.
- [Demo su come aprire un file ECG txt ascii in Numbers su iPhone](https://youtu.be/N58LFXaAeIQ)
- [Demo conversione di un file txt con EDFbrowser](https://youtu.be/dLscFwdWxSE)

### DATI ECG
Secondo le specifiche, i dati ECG vengono raccolti a una frequenza di 130 Hz (il mio dispositivo lavora a 130.061 Hz) in microvolt (µV). Ciò significa che c’è un valore ogni 7,692 millisecondi (ms). In una registrazione di 10 minuti si ottengono circa 78000 valori. Quando importi i dati in software come Microsoft Excel o Apple Numbers, puoi dividere tutti i valori ECG per 1000 per ottenere millivolt (mV). L’esportazione CSV dell’ECG contiene già le colonne `timestamp` ed `elapsed_seconds`.
Il pulsante dei marcatori nel grafico ECG live aggiunge un marcatore puntuale, con un valore legacy di 2000 µV nei dati CSV e TXT e un’annotazione in EDF+. I marcatori appaiono come bandierine nella revisione live e nel visualizzatore di file. Un marcatore posizionato sul cursore durante la revisione viene salvato solo in EDF+, senza modificare i campioni ECG esistenti.

Le registrazioni ECG vengono anche esportate direttamente come file `.edf`, apribili nel visualizzatore di file dell’app o nel software open source [EDFbrowser](https://www.teuniz.net/edfbrowser). L’esportazione PDF comprende gli ultimi 30 secondi dell’ECG live o un estratto selezionato dalla revisione live o da una registrazione salvata, su una griglia ECG A4 (25 mm/s, 10 mm/mV). Sono disponibili [dati ECG di esempio](/ecg-examples/examples.html) e [video dimostrativi](/demo-video/videos.html) per l’importazione in Apple Numbers ed EDFbrowser.

### DATI HR
Viene registrato circa un valore HR (battiti medi al minuto, bpm) al secondo. Le esportazioni CSV HR includono timestamp locali e secondi trascorsi.

### DATI RR
L’intervallo RR è il tempo trascorso tra due onde R successive del segnale QRS sull’elettrocardiogramma (il reciproco è la frequenza cardiaca). Gli intervalli RR sono registrati in ms. Le esportazioni CSV RR includono timestamp locali e secondi trascorsi.

### DATI HRV
L’HRV viene calcolata dagli intervalli RR accettati ed esportata con RMSSD e SDNN in millisecondi. Per ridurre gli artefatti evidenti, gli intervalli RR fuori da 300-2000 ms vengono ignorati, gli intervalli che differiscono di oltre 200 ms dal precedente intervallo accettato vengono scartati e, una volta disponibile una breve baseline, gli intervalli devono restare entro il 20% della mediana recente. Le esportazioni CSV HRV includono timestamp locali, secondi trascorsi, lunghezza della finestra, conteggio RR, RMSSD e SDNN.

## TERMINI DI SERVIZIO
Nota: questa app è solo a scopo informativo. L’uso dell’app e del sito non intende sostituire il parere medico professionale e dovresti contattare tempestivamente il tuo medico o il tuo fornitore di assistenza sanitaria per qualsiasi condizione o domanda medica. L’APP E IL SITO WEB NON FORNISCONO CONSIGLI MEDICI E NULLA DI QUANTO CONTENUTO NEI CONTENUTI È INTESO COME CONSULENZA PROFESSIONALE PER DIAGNOSI O TRATTAMENTO MEDICO.

## Perché ho creato questa app?
Sono un appassionato di corsa e cercavo un cardiofrequenzimetro per uso sportivo. Mi sono imbattuto nel Polar H10 e sono rimasto incuriosito dalla possibilità di ottenere veri dati ECG da questo dispositivo. Con mia sorpresa, alla fine del 2019 non c’era nessuna app iOS sull’App Store che offrisse la registrazione o la visualizzazione di questi dati. C’era un’eccezione, ma era piuttosto costosa e non era chiaro cosa offrisse. Non vedendo altre opzioni e dato che Polar fornisce un ottimo SDK per l’H10, ho deciso di sviluppare la mia app.

## Perché un’app con abbonamenti?
È diventato subito chiaro che lo sviluppo di questa app avrebbe richiesto molto tempo e alla fine anche denaro. Spero che il piccolo costo richiesto compensi almeno in parte il tempo e i soldi investiti.\
L’app è gratuita da scaricare per farsi una prima idea e collegarsi a un dispositivo. È possibile vedere alcuni secondi dei grafici live. Per attivare le funzioni premium, effettua uno degli acquisti in-app disponibili. Ogni abbonamento include una prova gratuita di una settimana, così tutte le funzionalità possono essere provate senza costi. Ho ritenuto che un modello con abbonamenti di varie durate e una settimana di prova gratuita fosse il più equo. È anche possibile effettuare un pagamento una tantum senza abbonamenti ricorrenti.

Questa app utilizza gli eccellenti SDK Purchase e PolarBle.

> **Nota:** Le versioni tedesche di [Impressum]({{ site.de_impressum_path | relative_url }}) e [Informativa sulla privacy]({{ site.de_privacy_path | relative_url }}) sono le versioni legalmente vincolanti.
