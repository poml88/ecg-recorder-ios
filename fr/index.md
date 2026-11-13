---
title: "Application d’enregistrement ECG pour Polar H10 (iOS)"
title_tagline: "Enregistrer, revoir et exporter un ECG"
subtitle: "Enregistrez les données du Polar H10, revoyez les ECG en direct ou enregistrés et partagez des extraits de 30 secondes en PDF sur iPhone et iPad."
description: "Enregistrez ECG, HR, RR et HRV avec le Polar H10. Revoyez les ECG en direct ou enregistrés et exportez des extraits de 30 secondes en PDF, ainsi que les données en CSV et EDF."
screenshots_string: "Captures d’écran"
screenshots_intro: "Découvrez l’enregistrement, la relecture ECG en direct, les ECG sauvegardés, l’export PDF et Apple Health. Touchez une capture pour l’agrandir."
lang: fr
permalink: /fr/
---

<section class="landing-intro">
  <p class="eyebrow">Concue pour les utilisateurs du Polar H10 qui veulent exploiter leurs données sur iPhone et iPad</p>
  <p class="lead">Enregistrez l’ECG, la fréquence cardiaque, les intervalles RR et la HRV avec le Polar H10. Revenez sur l’ECG en direct pendant que l’enregistrement continue, rouvrez des enregistrements sauvegardés et partagez les 30 secondes qui vous intéressent en PDF.</p>

  <div class="value-grid">
    <div class="value-card">
      <h3>Enregistrer des sessions complètes</h3>
      <p>Capturez les données ECG, HR, RR et HRV du Polar H10 avec horodatages et temps écoulé.</p>
    </div>
    <div class="value-card">
      <h3>Revoir les ECG en direct ou enregistrés</h3>
      <p>Faites défiler et zoomez sur les cinq dernières minutes de l’ECG en direct, ou ouvrez un enregistrement sauvegardé dans le lecteur de fichiers intégré.</p>
    </div>
    <div class="value-card">
      <h3>Partager 30 secondes d’ECG en PDF</h3>
      <p>Exportez l’ECG le plus récent ou un extrait choisi dans la relecture en direct ou un enregistrement sauvegardé. Conservez les sessions complètes en CSV, EDF et fichiers texte au format historique.</p>
    </div>
  </div>

  <div class="trust-strip" aria-label="Fonctionnalités clés">
    <span>ECG à 130 Hz</span>
    <span>Export CSV, EDF et PDF</span>
    <span>Apple Health pour HR, RR et HRV</span>
    <span>Relecture en direct et lecteur de fichiers</span>
  </div>
</section>

{% include screenshots.html %}

## Pourquoi utiliser cette application

- Enregistrer un ECG depuis le Polar H10 sans avoir besoin d’un Mac ou d’un PC.
- Exporter les données dans des formats adaptés à l’analyse, au partage ou à l’archivage.
- Revoir les graphiques ECG, HR, RR et HRV pendant que l’enregistrement continue.
- Rouvrir les ECG sauvegardés, passer d’un marqueur à l’autre et exporter des extraits choisis de 30 secondes en PDF.

## Revoir les données sans interrompre l’enregistrement

Touchez le bouton pause d’un graphique en direct pour examiner les données pendant que l’enregistrement continue en arrière-plan. Pour l’ECG, vous pouvez faire défiler et zoomer avec deux doigts sur une vue figée des cinq dernières minutes, régler la vitesse du papier et le gain d’amplitude, et repérer un instant avec le curseur central. Touchez le bouton lecture pour revenir au tracé en direct. Les graphiques HR, RR et HRV permettent aussi de faire défiler les données et de zoomer pendant la relecture.

Placez des marqueurs pendant l’enregistrement, ou au niveau du curseur lors de la relecture ECG. Les marqueurs placés lors de la relecture sont sauvegardés dans l’enregistrement EDF+ s’ils se trouvent dans la période d’enregistrement en cours.

## Ouvrir les ECG sauvegardés

Le lecteur de fichiers intégré permet de parcourir les ECG stockés sur votre appareil ou dans iCloud Drive si cette option est activée. Ouvrez les enregistrements EDF, CSV ou TXT au format historique de l’application directement sur iPhone ou iPad, faites défiler le tracé, zoomez avec deux doigts et réglez le gain d’amplitude. Utilisez le curseur de position pour vous déplacer dans une session, ou les boutons précédent/suivant et la liste des marqueurs pour atteindre un marqueur.

## Exporter les 30 secondes de votre choix

Depuis le graphique ECG en direct, exportez directement les 30 dernières secondes. Pour choisir un passage antérieur, ouvrez la relecture en direct ou un enregistrement sauvegardé, placez le curseur central à l’instant souhaité, touchez **Choisir 30 s**, puis **Enregistrer PDF**. La sélection est centrée sur le curseur si possible et décalée vers l’intérieur près du début ou de la fin. Si moins de 30 secondes sont disponibles, elle utilise la durée disponible.

Les PDF utilisent une grille ECG au format A4 à 25 mm/s et 10 mm/mV, prête à consulter, partager ou imprimer. Chaque PDF contient l’extrait choisi ; les enregistrements complets restent disponibles sous forme de fichiers de données pour une analyse ultérieure. L’export PDF nécessite un accès premium.

## Comment l’application fonctionne

Connectez le Polar H10 en Bluetooth, démarrez un enregistrement et visualisez les données entrantes en direct sur iPhone ou iPad. L’application enregistre les données ECG, la fréquence cardiaque (HR) et les intervalles R-R (RR), et peut calculer la HRV à partir des intervalles RR acceptés. **La version minimale du firmware du H10 pour que l’ECG fonctionne est 3.0.35.**

Avec un accès premium obtenu par abonnement ou achat unique, les enregistrements sont sauvegardés dans le dossier de l’application ECG Recorder sur votre appareil ou dans iCloud Drive si cette option est activée, et sont accessibles dans l’app Fichiers. Les noms des fichiers sont basés sur l’heure de début de l’enregistrement. L’ECG est exporté en `.csv`, `.edf` et en fichier texte ASCII au format historique. La HR et les RR sont exportés en `.csv` ainsi qu’en fichiers texte ASCII au format historique. La HRV est exportée en `.csv`. Les fichiers CSV incluent des horodatages locaux et les secondes écoulées, ce qui évite généralement de créer manuellement une colonne de temps séparée. Les fonctionnalités premium incluent aussi les graphiques ECG, HR, RR et HRV en direct avec relecture, ainsi que l’export PDF depuis l’ECG en direct et les enregistrements sauvegardés.

## Export et analyse

* `ECG` : échantillonné à environ 130 Hz en microvolts (`uV`), exporté en `.csv`, `.edf` et texte ASCII legacy.
* `HR` : environ une valeur par seconde, exportée en `.csv` et texte ASCII legacy.
* `RR` : intervalle battement par battement en millisecondes, exporté en `.csv` et texte ASCII legacy.
* `HRV` : calculée à partir des intervalles RR acceptés et exportée en `.csv` avec RMSSD et SDNN.

L’export CSV ECG contient des horodatages et les secondes écoulées. Ouvrez les enregistrements sauvegardés dans le lecteur de fichiers de l’application, ou utilisez les fichiers `.edf` dans [EDFbrowser](https://www.teuniz.net/edfbrowser) et les fichiers CSV dans Numbers ou Excel. Pour partager ou imprimer, exportez un extrait ECG de 30 secondes en PDF A4 depuis la relecture en direct ou le lecteur de fichiers, ou les 30 dernières secondes directement depuis le graphique en direct. Des [exemples de données ECG](/ecg-examples/examples.html) et des [vidéos de démonstration](/demo-video/videos.html) sont disponibles pour l’importation dans Apple Numbers et EDFbrowser.

## Support et contact de l'application

Veuillez envoyer un courriel à **ecg-recorder [ a t ] cmdline [ d o t ] net** pour toute question ou remarque. Vous pouvez également ouvrir une issue sur [GitHub](https://github.com/poml88/ecg-recorder-ios).

## Remarque concernant la prise en charge d'Apple Health
Apple n'autorise pas les applications tierces à écrire les tracés ECG dans Apple Health, sauf pour les ECG enregistrés par l'Apple Watch. Cette application peut toutefois exporter trois autres types de données vers Apple Health lorsque l'option est activée dans les réglages : la fréquence cardiaque, la chronologie battement par battement et la HRV (SDNN).

## Vidéos de démonstration

Regardez les vidéos de démonstration et les données d'exemple pour ouvrir les enregistrements dans Apple Numbers ou EDFbrowser.

* [Démo : comment ouvrir un fichier de données ECG txt ascii dans Numbers sur iPhone](https://youtu.be/N58LFXaAeIQ)
* [Démo : convertir un fichier txt avec EDFbrowser](https://youtu.be/dLscFwdWxSE)

### DONNÉES ECG

Conformément aux spécifications, les données ECG sont enregistrées à une fréquence de 130 Hz (mon appareil fonctionne à 130.061 Hz) en microvolts (µV). Cela signifie qu'il y a une valeur toutes les 7,692 millisecondes (ms). Un enregistrement de 10 minutes contient environ 78000 valeurs. Lors de l'importation des données dans, par exemple, Microsoft Excel ou Apple Numbers, vous pouvez diviser toutes les valeurs ECG par 1000 pour obtenir des millivolts (mV). L'export CSV ECG contient déjà les colonnes `timestamp` et `elapsed_seconds`.
Le bouton de marqueur du graphique ECG en direct ajoute un marqueur ponctuel : une valeur historique de 2000 µV dans les données CSV et TXT et une annotation dans l’EDF+. Les marqueurs apparaissent sous forme de drapeaux dans la relecture en direct et le lecteur de fichiers. Un marqueur placé au curseur pendant la relecture est sauvegardé uniquement en EDF+, sans modifier les échantillons ECG existants.

Les enregistrements ECG sont aussi exportés directement en fichiers `.edf`, qui peuvent être ouverts dans le lecteur de fichiers de l’application ou dans le logiciel open source [EDFbrowser](https://www.teuniz.net/edfbrowser). L’export PDF couvre les 30 dernières secondes de l’ECG en direct ou un extrait choisi dans la relecture en direct ou un enregistrement sauvegardé, sur une grille ECG A4 (25 mm/s, 10 mm/mV). Des [exemples de données ECG](/ecg-examples/examples.html) et des [vidéos de démonstration](/demo-video/videos.html) sont disponibles pour l’importation dans Apple Numbers et EDFbrowser.

### DONNÉES HR

Il y a environ une valeur HR (battements moyens par minute, bpm) enregistrée par seconde. Les exports CSV HR incluent des horodatages locaux et les secondes écoulées.

### DONNÉES RR

L'intervalle RR est le temps écoulé entre deux ondes R successives du signal QRS sur l'électrocardiogramme (la réciproque donne la fréquence cardiaque). Les intervalles RR sont enregistrés en ms. Les exports CSV RR incluent des horodatages locaux et les secondes écoulées.

### DONNEES HRV

La HRV est calculée à partir des intervalles RR acceptés et exportée sous forme de RMSSD et de SDNN en millisecondes. Pour réduire les artefacts évidents, les intervalles RR en dehors de 300-2000 ms sont ignorés, les intervalles qui diffèrent de plus de 200 ms de l'intervalle accepté précédent sont rejetés, et une fois qu'une courte ligne de base est disponible, les intervalles doivent rester dans une plage de 20 % autour de la médiane récente. Les exports CSV HRV incluent des horodatages locaux, les secondes écoulées, la longueur de fenêtre, le nombre de RR, le RMSSD et le SDNN.

## CONDITIONS D'UTILISATION

Veuillez noter : cette application a uniquement un but informatif. L'utilisation de l'application et du site ne doit pas se substituer à un avis médical professionnel et vous devriez contacter rapidement votre prestataire de soins en cas de problèmes médicaux ou de questions médicales. L'APPLICATION ET LE SITE WEB NE FOURNISSENT PAS DE CONSEILS MÉDICAUX, ET RIEN DANS LE CONTENU N'EST DESTINÉ À CONSTITUER UN AVIS PROFESSIONNEL POUR UN DIAGNOSTIC OU UN TRAITEMENT MÉDICAL.

## Pourquoi ai-je créé cette application ?

Je suis un coureur passionné et je recherchais un moniteur de fréquence cardiaque pour les applications sportives. Je suis tombé sur le Polar H10 et j'ai été intrigué par la possibilité d'obtenir de véritables données ECG à partir de cet appareil. À ma surprise, fin 2019 il n'y avait pas d'application iOS sur l'App Store offrant l'enregistrement ou l'affichage de ces données. Il y avait une exception, mais elle était assez coûteuse et peu claire quant à l'offre. Comme je ne voyais pas d'autres options et que Polar fournit un très bon SDK pour le H10, j'ai décidé de développer ma propre application.

## Pourquoi une application avec abonnements ?

Il est vite apparu que le développement de cette application allait demander beaucoup de temps et, au final, coûter de l'argent. J'espère que la petite somme demandée compensera un peu le temps et l'argent investis.
L'application est gratuite à télécharger pour se faire une première impression et se connecter à un appareil. Il est possible de voir quelques secondes des graphiques en direct. Pour activer les fonctionnalités premium, veuillez effectuer un des achats intégrés disponibles. Chaque abonnement comporte une période d'essai gratuite d'une semaine, de sorte que toutes les fonctionnalités peuvent être testées gratuitement. J'ai constaté qu'un modèle d'abonnements de diverses durées avec une semaine d'essai gratuit était le plus équitable. Il est aussi possible d'effectuer un paiement unique sans abonnement récurrent.

Cette application utilise les excellents SDK Purchase et PolarBle.

> **Remarque :** Les versions allemandes de l'[Impressum]({{ site.de_impressum_path | relative_url }}) et de la [Politique de confidentialité]({{ site.de_privacy_path | relative_url }}) sont les versions légalement contraignantes.
