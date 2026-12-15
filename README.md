# js-quiz

Interaktive **JS-Übungsarena** für den Unterricht: 30 Übungen passend zur [Lernwebsite JavaScript-Grundlagen](https://win-lee.github.io/javascriptcourse_4e/) (Kapitel 01–14).

## Was drin ist

- **21 Code-Übungen** (Ü1–Ü30): Lösung im Browser-Editor tippen, „Prüfen“ klickt eine Checkliste durch, die prüft, ob alle Bausteine (`let`, `if/else`, `for`/`while`, `Math.random()`, Arrays mit `push`/`sort`/`includes`, …) in der Lösung stecken
- **5 Predict-Übungen**: erwartete Ausgabe hineinschreiben, automatischer Vergleich
- **4 Ankreuz-Aufgaben** (Bug-Hunt, Logik-Check, Zufalls-Bereich, for oder while?)
- Aufklappbare **Tipps** zu jeder Übung (Musterlösungen bewusst nicht eingebaut: erst knobeln, der echte Test ist der Code-Runner)
- **Fortschrittsanzeige** (X / 30 gelöst), Entwürfe und Checkboxen werden lokal im Browser gespeichert (localStorage)

## Wichtig zu wissen

Die Seite führt **kein echtes JavaScript aus** (GitHub Pages ist statisch). Die Prüfung ist Mustererkennung: Sie prüft, ob die wichtigsten Bausteine im Code vorhanden sind. Der echte Test bleibt **VS Code + Code Runner** (oder Browser-Konsole): Was dort läuft, zählt.

## Kontrolle für Lehrkräfte (Abgabecode)

Die Seite läuft ohne Server und ohne Anmeldung, der Fortschritt liegt lokal im Browser der Schülerin/des Schülers. Für die Kontrolle gibt es den **Abgabecode**:

1. Schüler:in öffnet unten den Block **„Abgabe für die Lehrkraft“**, trägt Name und Klasse ein und klickt auf **„Abgabecode erzeugen“**. Der Code (beginnt mit `JSUEB-`) enthält Name, Klasse, Datum und die 30 gelöst/nicht-gelöst-Flags, geschützt durch eine Prüfsumme.
2. Der Code wird über den üblichen Kanal (Teams, Mail, Abgabe) eingesendet.
3. Die Lehrkraft prüft ihn auf **verify.html** (im Browser öffnen, Code einfügen, „Prüfen“): Name, Klasse, Datum, X/30, Prozentbalken und die Liste der noch offenen Übungen erscheinen. „Zusammenfassung kopieren“ liefert eine Textzeile für Notizen/Tabellen.

**Ehrlichkeits-Grenze:** Der Code beweist den Stand bei der Erzeugung auf dem Gerät und ist gegen nachträgliche Veränderung des Codes geschützt. Ohne Server lässt sich nicht verhindern, dass jemand den Browser-Speicher vor der Code-Erzeugung manipuliert; gelegentliche Stichproben im Unterricht sind die sinnvolle Ergänzung.

## Live

Die Seite läuft als einzelne `index.html`, ohne Installation, ohne Abhängigkeiten.
