(_WIKI language: German - most likely only German end users, everything else is in English_)

# Anleitung

## Buchung erstellen und ausführen

Ein Klick auf `Neue Buchung hinzufügen` erzeugt einen neuen Eintrag.

Ein Klick auf das `E` ermöglicht das bearbeiten der Buchung.

![mstsc_dKjMqcuGUR](https://user-images.githubusercontent.com/2158550/180061108-3c819d88-54f2-4419-a185-95f0c01c2971.png)

* `Name` gibt der Buchung eine Bezeichnung
* `Verwendung` wenn angegeben, wird die folgende Verwendung gesetzt, mehr dazu später. 
    * ⚠️ Die Verwendung muss in MB bereits existieren!
* `Konto` die SKR03/04 Kontonummer, die verwendet werden soll.
    * ⚠️ Das Konto muss sichtbar sein bzw. existieren
        * Zahlung auswählen und bearbeiten (F11), dann bei Steuerkonto unten auf "Weitere" (F2), dann unten auf "Sichtbarkeit bearbeiten" (F9) und dann das gewünscht Steuerkonto sichtbar machen (Standard und/oder Erweitert - beides geht)
* `Steuersatz` der zu verwenden Steuersatz
    * ⚠️ Hier unbedingt den richtigen auswählen

![mstsc_NevMkaZcK5](https://user-images.githubusercontent.com/2158550/180062222-8940432b-bf50-4461-8feb-469986944cf0.png)

Danach muss in MB die Zahlung ausgewählt werden und danach kann die Buchung ausgeführt werden.

![mstsc_Yo5ncel7t5](https://user-images.githubusercontent.com/2158550/180614521-0f8bdc85-f279-49f3-ae1a-117616bd100e.gif)

## Splittbuchung erstellen und ausführen

Splittbuchung wird ähnlich wie eine Buchung erstellt.

![mstsc_DVmdR0WHwT](https://user-images.githubusercontent.com/2158550/180066500-83c743eb-52be-4381-928c-6672944777c7.png)

Gewünschte Anzahl an neuen Einträgen hinzufügen und danach bearbeiten

![mstsc_zoPuvPXvYn](https://user-images.githubusercontent.com/2158550/180071454-45a66c15-1db0-49eb-abc7-5bf5fc99f104.png)

Nach dem speichern:

![mstsc_mvW8RimFWZ](https://user-images.githubusercontent.com/2158550/180071492-96a5acfb-da24-46c1-9e75-a96a05573178.png)

Ein Klick auf den Namen, führt die Buchung dann aus:

![mstsc_JU3TMm4ryS](https://user-images.githubusercontent.com/2158550/180615460-2ece9e3a-a79c-42f1-b375-5c88d30d4d46.gif)

## Quick Buchung & Splittbuchung

Für temporäre Einträge geeignet. Daten werden nach dem beenden nicht gespeichert.

## Bearbeiten-Modus

Ein Klick auf `Bearbeiten` oben rechts, ermöglicht das sortieren und löschen von Buchungen & Splittbuchungen

![mstsc_wIf0nFXs0K](https://user-images.githubusercontent.com/2158550/180625676-8ee0ba98-b608-4054-991a-28f227cac9e1.gif)

## Verwendungen

Die Verwendungen müssen 1 zu 1 dem der in MB entsprechen (wenn man diese setzen möchte)

`Aktionen` > `Verwendungen`

![mstsc_GMtRkeZ81U](https://user-images.githubusercontent.com/2158550/180620265-b83a101a-a73c-4f76-9f95-7ea7fca99b7a.gif)

## Belegnummer & Verwendung setzen

`Aktionen` > `Belegnummer` / `Verwendung` (hotkey: `STRG + SHIFT + K`)

![mstsc_PPy7sJuZK1](https://user-images.githubusercontent.com/2158550/180620328-c0819885-6e08-4526-be93-05cefcbcefde.gif)

> ⚠️ Für Verwendungen bei Splittbuchungen muss die Checkbox aktiviert sein und die Positionsnummer (`1-x`, wobei `x` gleich Anzahl der Splittbuchungen ist) angegeben werden.

## Einstellungen

`Aktionen` > `Einstellungen`

- `Programm Ordner Öffnen` öffnet den Ordner, wo die Einstellungen, Buchung und Log-Einträge gespeichert werden
- `Warnung Buchungsperiode ignorieren` schließt automatisch das Warnung-Fenster nach dem speichern
- `"Keine Werbung"-Modus` schließt automatisch die Fenster mit Werbung
- `SKR04` die Anwendung wird SKR04 standard Konten verwenden, anstelle von SKR03 Konten (aktuell nur für Privatentnahme)
- `Verzögerung der Automatisierung` wie viele Sekunden (Standard 1sek) gewartet werden soll, bis die Automatisierung gestartet werden soll
    - 📝 Dadurch kann im remote desktop die Maus noch aus dem Fenster bewegt werden, ohne Probleme zu verursachen

## Tastenkombinationen (Hotkeys)

- `ESC`: (nur wenn Automatisierung aktiv ist) Neuladen der Applikation und als _Killswitch_ um Automatisierung zu beenden
- `SHIFT + ESC`: Beenden der Applikation (_Killswitch_)
- `STRG + SHIFT + K`: Setzen von ausgewählter Verwendung (Vorsicht bei Splittbuchungen, erfordert korrekte Einstellung!)
- `STRG + SHIFT + V`: Fügt Werte "bereinigt" ein, z.b. aus Excel und MB hat keine Probleme damit (bsp.: `1.254,45 €` -> `1254,45`)