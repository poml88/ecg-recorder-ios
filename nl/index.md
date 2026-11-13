---
title: "ECG Recorder-app voor Polar H10 (iOS)"
title_tagline: "ECG opnemen, terugkijken en exporteren"
subtitle: "Neem Polar H10-data op, bekijk live en opgeslagen ECG’s en deel fragmenten van 30 seconden als PDF op iPhone en iPad."
description: "Neem ECG, HR, RR en HRV op met Polar H10. Kijk live ECG terug, open opgeslagen opnames en exporteer geselecteerde ECG-fragmenten van 30 seconden als PDF en data als CSV en EDF."
screenshots_string: "Schermafbeeldingen"
screenshots_intro: "Ontdek opnemen, live ECG terugkijken, opgeslagen opnames, PDF-export en Apple Health. Tik op een afbeelding om deze te vergroten."
lang: nl
permalink: /nl/
---

<section class="landing-intro">
  <p class="eyebrow">Gemaakt voor Polar H10-gebruikers die hun data op iPhone en iPad willen gebruiken</p>
  <p class="lead">Neem ECG, hartslag, RR-intervallen en HRV op met de Polar H10. Kijk terug in het live ECG terwijl de opname doorgaat, open opgeslagen opnames opnieuw en deel de gewenste 30 seconden als PDF.</p>

  <div class="value-grid">
    <div class="value-card">
      <h3>Leg volledige sessies vast</h3>
      <p>Neem ECG-, HR-, RR- en HRV-data van de Polar H10 op met tijdstempels en verstreken tijd.</p>
    </div>
    <div class="value-card">
      <h3>Bekijk live en opgeslagen ECG’s</h3>
      <p>Scrol en zoom door de laatste vijf minuten van het live ECG of open een opgeslagen opname in de ingebouwde bestandsviewer.</p>
    </div>
    <div class="value-card">
      <h3>Deel 30 seconden ECG als PDF</h3>
      <p>Exporteer het meest recente live ECG of een geselecteerd fragment uit de live terugblik of een opgeslagen opname. Bewaar volledige sessies als CSV, EDF en legacy tekstbestanden.</p>
    </div>
  </div>

  <div class="trust-strip" aria-label="Belangrijkste functies">
    <span>130 Hz ECG-opname</span>
    <span>CSV-, EDF- en PDF-export</span>
    <span>Apple Health voor HR, RR en HRV</span>
    <span>Live terugkijken en bestandsviewer</span>
  </div>
</section>

{% include screenshots.html %}

## Waarom mensen deze app gebruiken

- ECG opnemen van de Polar H10 zonder Mac of PC.
- Data exporteren in formaten die handig zijn voor analyse, delen of archiveren.
- ECG-, HR-, RR- en HRV-grafieken terugkijken terwijl de opname doorgaat.
- Opgeslagen ECG-opnames opnieuw bekijken, tussen markeringen springen en geselecteerde fragmenten van 30 seconden als PDF exporteren.

## Terugkijken zonder de opname te onderbreken

Tik op de pauzeknop in een live grafiek om de data te bekijken terwijl de opname op de achtergrond doorgaat. Bij ECG kun je door een vastgelegde weergave van de laatste vijf minuten scrollen, met twee vingers zoomen, de papiersnelheid en amplitudeversterking aanpassen en met de middelste cursor een moment vinden. Tik op de afspeelknop om terug te keren naar het live signaal. Ook HR-, RR- en HRV-grafieken ondersteunen scrollen en zoomen tijdens het terugkijken.

Plaats markeringen tijdens de opname of bij de cursor tijdens het terugkijken van ECG. Markeringen die tijdens het terugkijken zijn geplaatst, worden in de EDF+-opname opgeslagen als ze binnen de lopende opname vallen.

## Opgeslagen ECG-opnames openen

Met de ingebouwde bestandsviewer blader je door ECG-opnames op je apparaat of in iCloud Drive als dit is ingeschakeld. Open de EDF-, CSV- of legacy TXT-opnames van de app rechtstreeks op iPhone of iPad, scrol door het signaal, zoom met twee vingers en pas de amplitudeversterking aan. Gebruik de positieschuifregelaar om door een sessie te bewegen of spring naar een markering met de knoppen vorige/volgende of de lijst met markeringen.

## Exporteer de 30 seconden die je kiest

Vanuit de live ECG-grafiek kun je de laatste 30 seconden rechtstreeks exporteren. Voor een eerder moment open je de live terugblik of een opgeslagen opname, verplaats je de middelste cursor naar het gewenste moment en tik je op **Select 30 s**, gevolgd door **Save PDF**. De selectie wordt waar mogelijk rond de cursor gecentreerd en verschuift bij het begin of einde naar binnen. Zijn er minder dan 30 seconden beschikbaar, dan wordt de beschikbare duur gebruikt.

PDF’s gebruiken een A4-ECG-raster met 25 mm/s en 10 mm/mV, klaar om te bekijken, delen of afdrukken. Elke PDF bevat het geselecteerde fragment; volledige opnames blijven als databestanden beschikbaar voor verdere analyse. PDF-export vereist premiumtoegang.

## Hoe het werkt
Verbind de Polar H10 via Bluetooth, start een opname en bekijk de binnenkomende data live op iPhone of iPad. De app registreert ECG-, hartslag- (HR) en R-R-intervaldata (RR) en kan HRV berekenen op basis van geaccepteerde RR-intervallen. **De minimale H10-firmware voor ECG is 3.0.35.**

Met premiumtoegang via een abonnement of eenmalige aankoop worden opnames opgeslagen in de map van ECG Recorder op je apparaat of in iCloud Drive als dit is ingeschakeld, toegankelijk via de app Bestanden. Bestandsnamen zijn gebaseerd op de starttijd van de opname. ECG wordt geëxporteerd als `.csv`, `.edf` en een legacy ASCII-tekstbestand. HR en RR worden geëxporteerd als `.csv` en legacy ASCII-tekstbestanden. HRV wordt geëxporteerd als `.csv`. De CSV-bestanden bevatten lokale tijdstempels en verstreken seconden, waardoor je meestal geen aparte tijdkolom hoeft te maken. Premiumfuncties omvatten ook live ECG-, HR-, RR- en HRV-grafieken met terugkijken en PDF-export vanuit live ECG en opgeslagen opnames.

## Export en analyse
- `ECG`: bemonsterd op ongeveer 130 Hz in microvolt (`uV`), geëxporteerd als `.csv`, `.edf` en legacy ASCII-tekst.
- `HR`: ongeveer één waarde per seconde, geëxporteerd als `.csv` en legacy ASCII-tekst.
- `RR`: slag-tot-slag-timing in milliseconden, geëxporteerd als `.csv` en legacy ASCII-tekst.
- `HRV`: berekend uit geaccepteerde RR-intervallen en geëxporteerd als `.csv` met RMSSD en SDNN.

De ECG CSV-export bevat tijdstempels en verstreken seconden. Open opgeslagen opnames in de bestandsviewer van de app, of gebruik `.edf`-bestanden in [EDFbrowser](https://www.teuniz.net/edfbrowser) en CSV-bestanden in Numbers of Excel. Om te delen of af te drukken exporteer je een geselecteerd ECG-fragment van 30 seconden als A4-PDF vanuit de live terugblik of de bestandsviewer, of de laatste 30 seconden rechtstreeks vanuit de live grafiek. Er zijn [voorbeeld-ECG-data](/ecg-examples/examples.html) en [demo-video’s](/demo-video/videos.html) beschikbaar voor import in Apple Numbers en EDFbrowser.

## App-ondersteuning en contact
Stuur een e-mail naar **ecg-recorder [ a t ] cmdline [ d o t ] net** voor alle vragen en opmerkingen. Of open een issue op [GitHub](https://github.com/poml88/ecg-recorder-ios).

## Opmerking over Apple Health-ondersteuning
Apple staat niet toe dat apps van derden ECG-golfvormen naar Apple Health schrijven, behalve ECG’s die met Apple Watch zijn opgenomen. Deze app kan echter wel drie andere datatypen naar Apple Health exporteren wanneer dit in de instellingen is ingeschakeld: hartslag, slag-tot-slag-timing en HRV (SDNN).

## Demo-video’s
Bekijk de demo-video’s en voorbeelddata voor het openen van opnames in Apple Numbers of EDFbrowser.
- [Demo: txt ascii ECG-databestand openen in Numbers op iPhone](https://youtu.be/N58LFXaAeIQ)
- [Demo: txt-bestand converteren met EDFbrowser](https://youtu.be/dLscFwdWxSE)

### ECG-DATA
Volgens de specificaties wordt ECG-data verzameld met een snelheid van 130 Hz (mijn apparaat werkt op 130.061 Hz) in microvolt (µV). Dat betekent dat er elke 7,692 milliseconde (ms) één waarde is. Voor een opname van 10 minuten zijn dat ongeveer 78000 waarden. Bij het importeren van de data in bijvoorbeeld Microsoft Excel of Apple Numbers kun je alle ECG-waarden door 1000 delen om millivolt (mV) te krijgen. De ECG CSV-export bevat al de kolommen `timestamp` en `elapsed_seconds`.
De markeringsknop in de live ECG-grafiek voegt een puntmarkering toe, met een legacy waarde van 2000 µV in CSV- en TXT-data en een annotatie in EDF+. Markeringen verschijnen als vlaggetjes in de live terugblik en de bestandsviewer. Een markering die tijdens het terugkijken bij de cursor is geplaatst, wordt alleen in EDF+ opgeslagen, zonder bestaande ECG-meetwaarden te wijzigen.

ECG-opnames worden ook rechtstreeks geëxporteerd als `.edf`-bestanden, die je kunt openen in de bestandsviewer van de app of in de opensourcesoftware [EDFbrowser](https://www.teuniz.net/edfbrowser). PDF-export omvat de laatste 30 seconden van het live ECG of een geselecteerd fragment uit de live terugblik of een opgeslagen opname, op een A4-ECG-raster (25 mm/s, 10 mm/mV). Er zijn [voorbeeld-ECG-data](/ecg-examples/examples.html) en [demo-video’s](/demo-video/videos.html) beschikbaar voor import in Apple Numbers en EDFbrowser.

### HR-DATA
Er wordt ongeveer één HR-waarde (gemiddelde slagen per minuut, bpm) per seconde opgenomen. HR CSV-exporten bevatten lokale tijdstempels en verstreken seconden.

### RR-DATA
Het RR-interval is de tijd tussen twee opeenvolgende R-toppen van het QRS-signaal op het elektrocardiogram (het omgekeerde hiervan is de HR). RR-intervallen worden vastgelegd in ms. RR CSV-exporten bevatten lokale tijdstempels en verstreken seconden.

### HRV-DATA
HRV wordt berekend uit geaccepteerde RR-intervallen en geëxporteerd als RMSSD en SDNN in milliseconden. Om duidelijke artefacten te verminderen, worden RR-intervallen buiten 300-2000 ms genegeerd, worden intervallen die meer dan 200 ms verschillen van het vorige geaccepteerde interval afgewezen, en zodra er een korte basislijn beschikbaar is, moeten intervallen binnen 20% van de recente mediaan blijven. HRV CSV-exporten bevatten lokale tijdstempels, verstreken seconden, vensterlengte, RR-aantal, RMSSD en SDNN.

## GEBRUIKSVOORWAARDEN
Let op: deze app is alleen bedoeld voor informatieve doeleinden. Het gebruik van de app en website is niet bedoeld als vervanging van professioneel medisch advies en je moet bij medische aandoeningen of vragen altijd tijdig contact opnemen met je eigen arts of zorgverlener. DE APP EN DE WEBSITE GEVEN GEEN MEDISCH ADVIES, EN NIETS IN DE INHOUD IS BEDOELD ALS PROFESSIONEEL ADVIES VOOR MEDISCHE DIAGNOSE OF BEHANDELING.

## Waarom heb ik deze app gemaakt?
Ik ben een gepassioneerde hardloper en was op zoek naar een hartslagmeter voor sporttoepassingen. Ik kwam de Polar H10 tegen en was geïntrigeerd door de mogelijkheid om echte ECG-data van dit apparaat te verkrijgen. Tot mijn verrassing was er eind 2019 geen iOS-app in de App Store die het opnemen of weergeven van die data aanbood. Er was één uitzondering, maar die was vrij duur en het was onduidelijk wat precies werd aangeboden. Omdat ik geen andere opties zag en Polar een zeer goede SDK voor de H10 levert, besloot ik mijn eigen app te ontwikkelen.

## Waarom een app met abonnementen?
Al snel werd duidelijk dat de ontwikkeling van deze app veel tijd zou kosten en uiteindelijk ook geld. Ik hoop dat de kleine vergoeding die wordt gevraagd een beetje compenseert voor de geïnvesteerde tijd en kosten.\
De app is gratis te downloaden om een eerste indruk te krijgen en verbinding te maken met een apparaat. Het is mogelijk om een paar seconden van de live grafieken te zien. Om de premiumfuncties te activeren, kun je een van de beschikbare in-app aankopen doen. Elk abonnement bevat een gratis proefperiode van één week, zodat alle functies kosteloos kunnen worden uitgeprobeerd. Ik vond een model met abonnementen van verschillende duur en een gratis proefweek het eerlijkst. Het is ook mogelijk om een eenmalige betaling te doen zonder terugkerend abonnement.

Deze app gebruikt de uitstekende Purchase- en PolarBle-SDK’s.

> **Opmerking:** De Duitse versies van het [Impressum]({{ site.de_impressum_path | relative_url }}) en het [privacybeleid]({{ site.de_privacy_path | relative_url }}) zijn de juridisch bindende versies.
