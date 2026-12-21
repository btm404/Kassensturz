# Kassensturz

Trinkgeld- und Rechnungsaufteiler für unterwegs: Rechnung eingeben, Trinkgeld wählen, auf volle Euro aufrunden und gerecht aufteilen – als einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Kassensturz/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Rechnung** | Betrag in Euro, Ziffernblock am Handy |
| **Trinkgeld** | 0 %, 5 %, 10 % oder 15 % der Rechnung – oder ein eigener Betrag in Euro |
| **Aufteilen** | 1 bis 50 Personen; geht der Betrag nicht glatt auf, zahlen einzelne Personen einen Cent mehr, die Summe stimmt immer |
| **Aufrunden** | per Knopf auf volle Euro – bei einer Person der Gesamtbetrag, bei mehreren der Anteil jeder Person; der Aufschlag kommt zum Trinkgeld |
| **Ergebnis** | Betrag pro Person, Trinkgeld in Euro und Prozent, Gesamtbetrag, Rechenweg in einer Zeile |

---

## Bedienung

Alle Werte rechnen sofort mit. „Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ – dieser Teil wird nicht an einen Server übertragen; so lässt sich der Anteil direkt in die Gruppe schicken. „Zurücksetzen“ stellt die Ausgangswerte wieder her.
Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder gespeichert noch übertragen.
Als App: über die Übersicht „Als App nutzen“ bzw. „Zum Home-Bildschirm“.

---

## Annahmen & Grenzen

Unverbindliche Berechnung; maßgeblich ist der Betrag auf der Rechnung.
- Gerechnet wird in ganzen Cent. Trinkgeld in Prozent wird kaufmännisch auf den Cent gerundet.
- Aufrunden immer auf den nächsten vollen Euro, nie abrunden.
- Nur Euro, keine Fremdwährungen; nur gleiche Anteile.
- Grenzen: Rechnung bis 99.999,99 €, eigenes Trinkgeld bis 9.999,99 €, 1 bis 50 Personen.
- Bewusst keine Druckansicht.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Vollständig offline lauffähig; keine Online-Abrufe.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
