_Voraussetzung: Microsoft Word installiert (sollte ab Word 2010 gut funktionieren; getestet mit Microsoft Office 365 / Version 2002 unter Windows 10)_

# Installation des Templates

1. [Lade das ZIP herunter](https://github.com/Ordinateur-Hack/wordtex-dhbw/archive/main.zip). Extrahiere es. Öffne den Ordner.

2. Installiere alle Fonts, die sich im Ordner `Fonts` befinden. (Solltest du weitere Fonts benötigen, findest du sie [hier](https://ctan.org/tex-archive/fonts/lm/fonts/opentype/public/lm/)).

3. _Optional_: Wenn du die Vorlage (.dotx-Datei) direkt aus Word heraus öffnen willst, verschiebe sie in den entsprechenden Template-Ordner. Den Pfad findest du, wenn du in Word auf `Datei -> Optionen -> Speichern` klickst. Dort ist der Pfad unter dem Abschnitt "Dokument speichern" bei "Standardspeicherort für persönliche Vorlgaen" eingetragen. Falls dieser Pfad leer ist, füge einfach einen deinen gewünschten Pfad ein. Die neue Vorlage kannst du nun über `Datei -> Neu -> Benutzerdefiniert` öffnen.

![WordTeX Vorlage in Word öffnen](https://github.com/Ordinateur-Hack/wordtex-dhbw/wiki/images/Word-neue-Vorlage.jpg)

4. Öffne die Vorlage (entweder direkt in Word oder per Doppelklick auf die .dotx-Datei).

5. Stelle sicher, dass das Dokument so wie im [Referenz-PDF](TODO) aussieht. Prüfe insbesondere, ob Word korrekt die Schriftarten erkannt hat.

6. ⚠ Lese dir unbedingt den [Guide zur Verwendung des Templates](https://github.com/Ordinateur-Hack/wordtex-dhbw/wiki/verwendung) durch.

# Sprache in Office
Lege die Sprache in Word auf Englisch fest. Zum einen findest du so schneller Shortcuts im Internet. Zum anderen verwendet die Vorlage englische Ausdrücke für die Formatvorlagen, die in der deutschen Version zu Fehlern führen würden. Ganz nebenbei kann man so auch sein Englisch auffrischen.

Die Sprache kannst du ganz leicht umstellen. Gehe dazu auf `Datei -> Optionen -> Sprache` und wähle Englisch als bevorzugte Sprache aus. Starte anschließend Office neu.

![Word Spracheinstellung](https://github.com/Ordinateur-Hack/wordtex-dhbw/wiki/images/office-language.jpg)


# Microsoft Print to PDF
Die installierten Schriftarten sind allesamt OpenType-Fonts, die Word über `Datei -> Exportieren` [leider nicht in das PDF einbettet](https://answers.microsoft.com/en-us/msoffice/forum/all/word-export-as-pdf-keep-opentype-fonts-otf/fdbf2b87-4f52-4e2d-bbdd-2645c2e8c938), sondern rastert. Speichere dein Dokument deshalb nur mithilfe des Druckers "Microsoft Print to PDF" ab, den du über `Datei -> Drucken` auswählen kannst.

Standardmäßig ist der Drucker unter Windows aktiviert. Falls nicht, kannst du ihn in den optionalen Features aktivieren. Drücke `Windows + R` (Run-Menü öffnen) und öffne `%windir%\System32\OptionalFeatures.exe`. Stelle hier sicher, dass `Microsoft-Druckausgabe in PDF` aktiviert ist.

