# Hinweise für Claude

## Überblick

Domain `familienaufgaben`, Karte `custom:familienaufgaben-karte`, dazu ein Eintrag in der Seitenleiste
(`familienaufgaben-panel`). Daten in `<config>/familienaufgaben/aufgaben.json`, tägliche Sicherung.

- Aufgaben und Termine für mehrere Personen, Serien, Teilaufgaben, Fristen, Vorlagen, Papierkorb.
- Erinnerungen und Meldungen an die Beteiligten, „Ich bin“ je Gerät/Benutzer.
- Andere peBs-Karten legen Aufgaben über Sprunglink und Formular an.

## Thema → Datei

Zuerst hier nachsehen und nur die genannten Dateien öffnen. Pfade unter `custom_components/familienaufgaben/`; „Karte“ =
`frontend/familienaufgaben-karte.js`. „Einstieg“ sind Klassen und Funktionen
zum Suchen mit `grep`. Kommt eine Funktion dazu oder zieht sie um, Überblick und Tabelle mitpflegen.

| Thema | Dateien | Einstieg |
| --- | --- | --- |
| Aufgabe anlegen, bearbeiten, erledigen | `logik.py`, `kern.py` | `_erstellen`, `_bearbeiten`, `_aktion_anwenden`, `async_aktion_intern` |
| Serien und Folgetermine | `logik.py` | `_serie`, `_naechster`, `_folge_datum`, `_folge` |
| Erinnerungen | `logik.py`, `kern.py` | `_er_faellig`, `_erinnerungsplan`, `_async_erinnerungen_pruefen` |
| Meldungen an Personen (App und andere Wege) | `logik.py`, `kern.py` | `_meldungstext`, `_verteilen`, `_async_senden` |
| Einstellungen (blauer Bereich hinter dem Zahnrad) | `logik.py`, Karte | `_einst_sauber`, `_plZeichnen`, `_einstHtml`, `_eKlick`, `_einstKlick`, `_einstSpeichern` |
| peBs-Verbund, Verweise auf andere Einträge | `logik.py` | `verbund_eintraege`, `verweise` |
| Aufgaben aus anderen Karten („Als Aufgabe“), Dienst `verweise`, Abgleich | Karte, `kern.py`, `logik.py` | `neueAufgabe`, `_vorlageAnwenden`, `__faWeitergebenBruecke`, `_dienst_verweise` |
| Orange Zahlen, Untergruppen im Menü | Karte, `logik.py`, `sensor.py` | `FA_MENUE_GRUPPEN`, `_merkmale`, `menueWahl`, `_menue_merkmale` |
| Sensoren gesamt und je Person | `sensor.py` | `GesamtSensor`, `PersonenSensor` |
| Dateien, Sicherung | `speicher.py` | `datei_schreiben`, `datei_sichern` |
| Karte: Liste, Filter, Agenda-Gruppen | Karte | `_gruppen`, `_zeichneListe`, `_aufgabeHtml` |
| Karte: Formular | Karte | `_formOeffnen`, `_formHtml` |
| Karte: Sprunglink aus anderen Karten | Karte | `_linkPruefen` |
| Terminsuche über dem Familienkalender (`custom:familienkalender-suche`) | Karte | `FamilienkalenderSuche`, `termineZusammen`, `terminPasst`, `terminReihen` |
| Seitenleiste | `__init__.py`, Karte | `_frontend_anmelden`, `FamilienaufgabenPanel` |
| ✕ zum Leeren in Eingabe- und Suchfeldern (gemeinsamer Baustein) | Karte | `PebsLeeren`, `PebsLeeren.anbinden` |

Karte: Abschnitte stehen als Kommentar im Code (`grep -n -- "// ---"`), z. B. „Erinnerungen“, „Termin planen“, „Wer bin ich“, „Einstellungen“.

## Versionsnummern und Releases

- Umbenannt am 28.12.2026: Das Repo hieß bis dahin `peBs-ha_familytasks`. GitHub leitet alte Adressen weiter; der Marketplace
  behält in Home Assistant Ordner, Domain und Karten-Adresse unverändert – dort heißt also nichts neu.
- Jede Änderung an `custom_components/` bekommt eine neue Versionsnummer `x.y.z`: Fehlerbehebung → z, neue Funktion → y, große Umstellung → x.
- Die Nummer steht an diesen Stellen und muss überall gleich sein:
  - `custom_components/familienaufgaben/manifest.json` („version“)
  - `custom_components/familienaufgaben/const.py` (`VERSION`)
  - `custom_components/familienaufgaben/frontend/familienaufgaben-karte.js` (`FA_VERSION`)
- Nach dem Push auf `main` legt die Action „Release“ (`.github/workflows/release.yml`) Tag und GitHub-Release mit dieser Nummer an (ohne „v“, z. B. `1.4.0`). Die Commit-Texte seit dem letzten Release werden zu den Release-Notes, die Home Assistant im Update-Dialog zeigt – deshalb als Betreff „x.y.z: Was ist neu“ und darunter kurz auf Deutsch, was sich ändert.
- Ohne neue Nummer gibt es kein Release, und der Marketplace in Home Assistant bietet kein Update an; die Action schlägt dann fehl. Tags und Releases nicht von Hand anlegen oder verschieben.
- In Home Assistant installieren: warten, bis GitHub das Release in der Liste zeigt (`gh api repos/bryce2071/peBs-ha-familienaufgaben/releases --jq '.[0].tag_name'` ergibt `x.y.z`; das dauert manchmal einige Minuten, vorher sieht es der Marketplace nicht), dann im Marketplace `update_information` und `download` für dieses Repo, danach Home Assistant neu starten.

## Erklärungen in der Karte

- Jede neue oder geänderte Funktion auch in den zugeklappten Erklärungen der Karte beschreiben – „Wichtig zu wissen“ (`_hilfeAllgemein`) und „So funktioniert's“ (`_hilfeListe`) –, damit man sie später nachlesen kann.
- Auf jeder beteiligten Seite: Nutzt eine andere Integration Familienaufgaben (z. B. „Als Aufgabe“ in peBs Versicherungen & Verträge), das hier und in deren Karte erklären.

## Position halten (gemeinsamer Baustein)

- `PebsPosition` steht vor den übrigen gemeinsamen Bausteinen und ist in allen peBs-Karten gleich (zuletzt aus peBs
  Einkäufe, Stand 28.12.2026) – Änderungen in allen Karten mitziehen. Eingebunden mit `PebsPosition.anbinden(this.shadowRoot)`
  direkt nach `attachShadow`: Was angetippt wurde, bleibt beim Neuzeichnen an seiner Stelle (verschwindet es, rückt das
  Nächste nach); ohne Tippen bleibt stehen, was oben im Bild ist. Eigenes Rollen, Mausrad, Tasten und eine Größenänderung
  des Bildes (Handy-Tastatur) beenden den Halt.
- Von selbst rollt die Karte nur über `PebsPosition.zeigen(el)`: nur so weit, dass der Anfang zu sehen ist
  (`{ ganz: true }`: das ganze Element, wenn es passt) – kein `scrollIntoView` mit `block: "start"`/`"center"`, nie von
  selbst ganz nach oben. `{ oben: true }` nur für Sprünge aus einer anderen Karte (Link mit Parameter).
- `PebsPosition` ab 1.18.1: fängt `wurzel.innerHTML = …` ab und hält die Höhe der Karte, bis die neue `ha-card` ihren
  Inhalt zeigt (Lit zeichnet erst im nächsten Microtask – vorher rollte die Seite beim Tippen ganz nach oben); beim
  Tippen gelten zuerst Elemente mit `data-…`/`id`, dann erst Klassen. Gleich in allen peBs-Karten (seit 24.12.2026).
- `PebsPosition` ab 1.19.3 (28.12.2026) wieder gleich wie in allen peBs-Karten (aus peBs Einkäufe): kennt „Weitere zeigen“-Knöpfe: Mit dem Attribut `data-pebs-weiter` am Knopf (bei Umschaltern nur zugeklappt) hält er fest, was über dem Knopf steht, und neue Zeilen wachsen nach unten.

## ✕ zum Leeren (ab 1.14.0, gemeinsamer Baustein)

- Wunsch des Nutzers (8.12.2026): in jedem Eingabe- und Suchfeld ein ✕ zum Löschen des Eingetippten. `PebsLeeren` in
  `custom_components/familienaufgaben/frontend/familienaufgaben-karte.js` steht vor „Markieren und kopieren“ und ist in allen peBs-Karten mit Eingabefeldern gleich (am 8.12.2026 in
  14 Repos eingebaut) – Änderungen in allen Karten mitziehen; für neue Karten unverändert aus einer bestehenden nehmen.
  Eingebunden mit `PebsLeeren.anbinden(this.shadowRoot)` direkt nach `new PebsMarkieren(…)`, das Fenster mit eigener Wurzel (`…attachShadow`, an `document.body`) ebenso mit `PebsLeeren.anbinden(root)`. Neue Felder brauchen nichts: Der Baustein kennzeichnet sie selbst (MutationObserver, Attribut `data-pebs-x`).
- Verhalten: Steht etwas im Feld, zeigt es rechts ein ✕ – in Suchfeldern immer (`type="search"` oder „such“, „search“,
  „filter“ in Name, Klasse, Platzhalter bzw. `data-*` → `data-pebs-x="suche"`), in anderen Feldern nur mit Fokus, am
  Rechner auch beim Darüberfahren. Schmale Felder (unter 110 px, `data-pebs-x-eng`) bekommen ein kleineres ✕,
  mehrzeilige eins oben rechts (links vom Rollbalken). Tipp aufs ✕: Feld leer, `input` sofort, `change` beim Verlassen
  des Felds wie beim Tippen – oder sofort, wenn es nicht ausgewählt war; ein nicht ausgewähltes Suchfeld bekommt dabei
  keinen Fokus (am Handy geht keine Tastatur auf). Strg+Z gleich danach holt den Text zurück.
- Technik: Das ✕ ist ein Hintergrundbild im Feld (kein zusätzliches Element, das Layout bleibt); der Tipp in seinen
  Bereich wird in der Capture-Phase der Wurzel abgefangen (`pointerdown`, `mousedown`, `click`). Felder ohne Platzhalter
  bekommen `placeholder=" "`, damit `:placeholder-shown` „leer“ erkennt.
- Seit 28.12.2026 (Version 1.19.2): Kommt kein `pointerdown` an, prüft `mousedown` den Tipp – am Handy schluckt der
  Griff zum Vergrößern niedriger Textfelder (unten rechts, für Finger rund 30 px groß) sonst die Berührung, nur
  `mousedown` und `click` kommen an. Das betraf vor allem niedrige Textfelder (etwa 2 Zeilen ohne `min-height`).
- Ohne ✕ bleiben Datum und Uhrzeit, Haken, Schieber und Dateiauswahl, schreibgeschützte Felder und Felder mit
  `data-pebs-x="aus"` – für Felder mit eigenem Knopf zum Leeren (hier keins).
- Erklärt zugeklappt unter „Wichtig zu wissen“ (Punkt „✕ zum Leeren“) und unter „So funktioniert's“ der Liste (`_hilfeListe`, Punkt „Suche leeren“).

## peBs-Verbund (ab 1.18.0)

- Zentrale im peBs Assistenten (ab 1.69.0, Beschreibung dort in `docs/verbund.md`). Dienste hier: `verbund_eintraege`
  (`logik.verbund_eintraege`: nur Aufgaben mit `verweis`, Bezüge „eintrag:<Verweis>“ und „aufgabe:<id>“, Link
  `link_zu`), `verbund_status` (`verweis` oder `id`; erledigt/ignoriert → `async_aktion_intern` „erledigen“ mit
  `verbund_von`, Vermerk `verbund` an der Aufgabe; offen → „wieder_oeffnen“ nur, wenn die Zentrale abgehakt hatte).
  Eigene Wechsel erledigt ↔ offen einer Aufgabe mit Verweis (`async_aktion_intern`, `_dienst_speichern`) meldet
  `_verbund_melden` an `pebs_assistent.verbund_status`; selbst geändert löscht den Vermerk `verbund`. Nach jeder Änderung
  Ereignis `pebs_verbund_geaendert`. Karte: gemeinsamer Baustein `PebsVerbund` (gleich in allen peBs-Karten, nach
  „Markieren und kopieren“) unter Aufgaben mit Verweis (`.a-verbund`), Fuß „Erledigt … in <von_name>“.
- Behoben in 1.19.1: In 1.18.0 bis 1.19.0 fehlte `DOMAIN` im Import von `kern.py`. Jede Änderung wurde gespeichert und
  angezeigt, danach meldete der Dienst aber `NameError`; das Ereignis `pebs_verbund_geaendert` fiel aus, und
  `_verbund_melden` scheiterte still (nur im Debug-Log). Vor einem Release deshalb nach Namen suchen, die gelesen, aber
  weder importiert noch definiert werden (z. B. mit `pyflakes custom_components/familienaufgaben`).

## Terminsuche (ab 1.21.0)

- Wunsch des Nutzers (29.12.2026): Suche für den Kalender, die nicht nur die angezeigten 14 Tage, sondern alle künftigen
  Termine (1 bis 2 Jahre) findet, vergangene auf Wunsch; Termine lieber getrennt von den Aufgaben, beides zusammen optional.
- `custom:familienkalender-suche` umschließt die Kalenderkarte (Feld `karte`) und liest deren `entities` (Kalender, Farbe,
  `label`, `allowlist`/`blocklist`) – nur dort pflegen. Im Dashboard: `pebs-rahmen-card` → `familienkalender-suche` →
  `calendar-card-pro`. Während einer Suche (ab 2 Zeichen) ist die Agenda ausgeblendet.
- Daten: `hass.callApi("GET", "calendars/<entity>?start=…&end=…")`, je Richtung 5 Minuten gemerkt. Doppelte (Titel und
  Zeitraum gleich) nur einmal, Serien nach `uid` (ohne `_R…`) plus Titel zusammengefasst.
- Grenze: Die Google-Integration von Home Assistant holt einmalige Termine nur ab rund 90 Tagen vor dem Einbinden; Serien
  reichen weiter zurück. Die Karte nennt das früheste Datum bei „Vergangen“.

## Zahlen vom Menü bis zum Eintrag (ab 1.19.0, Regel für alle peBs-Karten)

- Wunsch des Nutzers: Jede Zahl im Menü führt über Tab → Reiter der Karte → Bereich bis zum einzelnen Eintrag; auf jeder
  Ebene ergibt die Summe die Zahl darüber. Keine Zahl neben der Kartenüberschrift. Orange (`.g-zahl`) zählt im Menü mit,
  `.g-zahl.grau` ist nur eine Anzahl. Die Zahl links, am Tab und die Farben setzt „peBs Menü-Zahlen“
  (`www/peBs-menue-zahlen/peBs-menue-zahlen.js` in Home Assistant, Liste PUNKTE) – ändert sich hier, was zählt, dort mitziehen.
- Ab 1.20.0 (Wunsch vom 28.12.2026) zählt jede Untergruppe einzeln: `offen`, `neu`, `planung`, `arbeit`, `heute`,
  `ueberfaellig` (Frist vorbei), `verpasst` (geplanter Tag vorbei); Standard an: `heute` und `ueberfaellig`. Schalter und
  Auswahl liegen in „peBs Menü-Zahlen“ (ab 2.7.0, dort KARTEN, Feld `zellen`), das der Karte die Auswahl mit
  `menueWahl([...])` meldet (`faMenueWahl`; ohne die Datei gilt der Standard).
- Jede Aufgabe zählt nur einmal: Attribut `zaehlung_menue` der Sensoren (`logik._menue_merkmale`) gibt je Kombination die
  Anzahl, z. B. `{"planung": 24, "planung+heute": 3}`. In der Karte `_merkmale`/`_zaehlt`/`_zahlen` – beides gleich halten.
  Gezählt werden die Aufgaben der angemeldeten Person; die Anzahlen oben in der Karte sind die der ganzen Familie.
  Das ältere Attribut `faellig` (heute oder überfällig) bleibt.

## Dubletten (Regel für alle peBs-Integrationen, festgelegt am 27.12.2026)

- Wunsch des Nutzers: Vor jedem automatischen Anlegen oder Übernehmen prüfen, ob es das schon gibt.
  - Sicher doppelt: das neue Exemplar von selbst weg, das ältere bleibt mit allem, was daran hängt. Nur eine Meldung
    „… war eine Dublette“ – keine Aufgabe, zählt nirgends mit –, mit „Zurückholen“, wo es geht.
  - Unsicher: eine Frage „Ist das doppelt?“ mit Ja und Nein und beiden Dokumenten bzw. Einträgen direkt darunter
    (nebeneinander, am Handy untereinander). Nur dann eine Aufgabe.
  - Anderes Datum, anderer Betrag, andere Nummer oder eine andere Person im Haushalt: kein Doppel, keine Frage.
- Dokumente (Paperless, Synology Drive) prüft und löscht nur peBs Assistent; hier geht es um die eigenen Einträge.
  Vorbild: Repo peBs-ha-assistent, `dubletten_logik.py`, `dubletten.py`, in der Karte `_dublettenHtml` und
  `_dubletteFrageHtml` (dort in der CLAUDE.md: „Dubletten ab“).
- Diese Regel ist hier nur festgehalten. Was es in dieser Integration schon gegen Doppeltes gibt, steht oben; bei der
  nächsten passenden Änderung angleichen. Verlangt eine Regel oben ausdrücklich ein OK vor dem Löschen, vorher fragen.

## Aufgaben aus anderen Karten, Verweise (ab 1.13.0) und Abgleich (ab 1.15.0)

- Wunsch des Nutzers (8.12.2026): „Als Aufgabe angelegt: …“ soll in den anderen peBs-Karten auf jedem Gerät stehen,
  nicht nur auf dem, mit dem die Aufgabe angelegt wurde.
- Andere Karten öffnen das Formular über `customElements.get("familienaufgaben-karte").neueAufgabe(hass, vorlage)`
  (Baustein „Weitergeben“, Knopf „Als Aufgabe“). Vorlage (`_vorlageAnwenden`): titel, notiz, tags, kategorie, fuer,
  quelle, dazu `frist` bzw. `geplant` (JJJJ-MM-TT, nur ab heute; `zeit` HH:MM) und `verweis` (fester Schlüssel des
  Eintrags dort, Muster `logik._VERWEIS`). `verweis` wird nur beim Anlegen gespeichert (`_erstellen`), `_bearbeiten`
  lässt ihn stehen. Ohne geladene Karte nimmt der Baustein den Dienst `speichern` (`aufgabe` mit denselben Feldern).
- Dienst `verweise` (nur mit Antwort, `VERBUND_ANTWORT`): `verweise` = { Verweis: { id, titel, status, link } }
  (`logik.verweise`: offene vor erledigten, sonst die neueste; optional nur gesuchte); `melden` = { Verweis: Aufgaben-ID }
  trägt fehlende Verweise nach (nur, wenn die Aufgabe noch keinen hat); `unbekannt` nennt Verweise, deren Aufgabe es
  nicht (mehr) gibt. Nutzer: der Baustein „Weitergeben“ (`verweiseLaden`) und der peBs-Verbund im Assistenten.
- Abgleich (ab 1.15.0, am Ende der Karte, `window.__faWeitergebenBruecke`): Die Datei ist auf allen Dashboards geladen.
  Beim Laden der Seite und alle 5 Minuten meldet sie den Speicher `pebs-weitergeben-aufgaben` des Geräts (Einträge ohne
  `server`/`gemeldet`) und schreibt die Liste zurück (`server: true`, erledigte „… (erledigt)“, gelöschte heraus). So
  zeigen auch Karten mit älterem Baustein den Hinweis auf jedem Gerät (nach dem nächsten Laden der Seite). Ändert sich
  das Format dieses Speichers im Baustein, hier mitziehen.
- Hinweis zu den Nummern: 1.14.0 wurde am 8.12.2026 gleichzeitig von zwei Chats vergeben; der Abgleich kam deshalb als
  1.15.0. Vor dem Push immer `git fetch` und die Nummer über die letzte auf GitHub setzen.

## Dienst `speichern`: die ID gehört ins Objekt (Stolperstein, 27.12.2026)

- Mit `aufgabe` (Objekt) liest `_dienst_speichern` (`kern.py`) nur dieses Objekt. Eine `id` daneben wird übergangen, und
  es entsteht eine neue Aufgabe – so am 27.12.2026 passiert (die Dublette kam in den Papierkorb). Zum Ändern die `id`
  ins Objekt schreiben (`aufgabe.id`) oder die Felder einzeln mit `id` schicken; dann ändert sich nur, was mitkommt
  (z. B. `{"id": "…", "notiz": "…"}`).
- Bei Gelegenheit: eine `id` neben dem Objekt mit übernehmen oder es in `services.yaml` beschreiben.

## Veröffentlichung: Lizenz, Haftungsausschluss, keine echten Daten

Das Repo ist öffentlich. Seit 6.12.2026 gilt (so für alle peBs-Repos festgelegt):

- Lizenz MIT (Datei `LICENSE`). Die README endet mit dem Abschnitt „Haftungsausschluss“ (privates Hobbyprojekt,
  kostenlos und ohne Gewähr, Nutzung auf eigene Gefahr, darunter eine englische Zeile) – beim Überarbeiten der
  README stehen lassen.
- Tests, Beispiele und Kommentare nur mit erfundenen Namen und Orten (z. B. „Musterstadt“): keine echten Namen,
  Adressen, Koordinaten, Kennzeichen, Vertrags- oder Versichertennummern, Zugangsdaten oder Messwerte.

## Auswahllisten von A bis Z (gemeinsamer Baustein, ab 1.22.0)

- Regel für alle peBs-Karten (Wunsch des Nutzers vom 30.12.2026): alle Pull-Down-Felder alphabetisch von A bis Z – deutsch
  sortiert, Groß/klein egal, Umlaute beim Grundbuchstaben, Zahlen nach ihrem Wert.
- Baustein `PebsAz` (steht vor „✕ zum Leeren“, in allen peBs-Karten gleich – Änderungen überall mitziehen), eingebunden mit
  `PebsAz.anbinden(…)` direkt nach `PebsLeeren.anbinden(…)`. Er sortiert nach jedem Zeichnen jede `<datalist>` und jedes
  `<select>` mit dem Attribut `data-pebs-az`; die Auswahl bleibt erhalten. Oben bleiben Einträge mit leerem Wert („alle“,
  „automatisch“, „bitte wählen“), unten Einträge zum Neuanlegen (Wert beginnt mit „+“ oder „__“, oder ist „-“).
- Kein `data-pebs-az` bekommen Listen mit eigener Reihenfolge: Zeiträume, Jahre, Sortierung, Zustand, Einheiten, Stufen,
  Ja/Nein. Eine `<datalist>` mit eigener Reihenfolge bekommt `data-pebs-az="aus"`.
- Hier gekennzeichnet – `familienaufgaben-karte.js`: `data-f="email_dienst"`.
- Neue Auswahllisten mit Namen (Personen, Kategorien, Konten, Gruppen …) immer mit `data-pebs-az` anlegen. Vorbild für
  Sortieren schon beim Erzeugen: peBs Geräteverwaltung (`az`, `azPaare`). Erklärt zugeklappt in der Hilfe der Karte
  („Auswahllisten von A bis Z“).

## Volle Breite (ab 1.23.0)

Regel des Nutzers (30.12.2026) für alle peBs-Karten: Die Karte nutzt immer die ganze Breite (100 %), passend zum Gerät.
Keine feste Höchstbreite (`max-width` in Pixeln) und kein `margin: 0 auto` am äußeren Rahmen der Karte (`:host`, `ha-card`,
äußerster Behälter). Begrenzt werden dürfen nur einzelne Teile im Inneren (Fenster, Hinweiszettel, Fließtext, einzelne Felder).
Im Dashboard steht eine Karte, die allein auf einer Ansicht ist, in einer Ansicht vom Typ `panel` – eine Abschnitts-Ansicht
(`sections`) begrenzt die Breite selbst. In der Karte zugeklappt erklärt („Volle Breite“).

## Fragezeichen und Zahnrad (ab 1.24.0, gemeinsamer Baustein `PebsLeiste`)

- Regel des Nutzers für alle peBs-Karten (30.12.2026, Muster: peBs FRITZ!Box-Infos 1.14.0): Erklärungen stehen nur hinter
  einem Fragezeichen, Einstellungen nur hinter einem Zahnrad – beide rechts außen in einer schmalen Zeile über der Karte.
  Nur die Zeichen öffnen (nicht die Zeile, kein Pfeil nach unten). Der Bereich geht direkt darunter auf: Erklärungen grün
  umrandet, Einstellungen blau (`#1976d2`), Kopf- und Fußzeile in der Rahmenfarbe mit Pfeil nach oben, beide schließen auf
  ganzer Breite. Abschnitte der Erklärungen als kräftige Balken: „Zu den Einstellungen“ (nur solange sie offen sind),
  „Zum Reiter …“ (nur der gerade offene Reiter – nicht überall dieselbe Hilfe), „Allgemein“.
- Baustein `PebsLeiste` (Block „Fragezeichen und Zahnrad (gleich in allen peBs-Karten)“, Vorlage: peBs-ha-update-ueberwachung (ab 1.3.0)) –
  unverändert übernehmen. Er hält Zeile und Bereiche in einem eigenen Knoten (`#pl`) und setzt ihn nach jedem Zeichnen an
  den Anfang des Schattenbaums: `PebsLeiste.zeichnen(this, { hilfe, einst, einstHilfe, geaendert, neu })` direkt nach
  dem Zeichnen, vor dem Anbinden der Klicks. Offen/zu: `PebsLeiste.offen(karte, name)`, `PebsLeiste.oeffnen(…)`.
- peBs Menü-Zahlen (ab 2.14.0): `pebsEinstellungenPlatz()` gibt `PebsLeiste.platz(this)` zurück – bei offenen
  Einstellungen `#pl-mz`, sonst `null`. Dort stehen die Schalter „Im Menü mitzählen“; Menü-Zahlen zeigt für die Karte kein
  eigenes Zahnrad mehr. Hat die Karte keine eigenen Einstellungen, zeigt sie das Zahnrad nur, wenn Menü-Zahlen nachfragt.
- In dieser Karte:
  - `.hilfen` in der Karte bleibt leer; `_hilfeListe()` und `_hilfeAllgemein()` gehen an `PebsLeiste` (ohne `neu`, die Karte baut ihr Gerüst nur einmal).
  - Die Einstellungen stehen seit 1.25.0 im blauen Bereich (siehe unten „Einstellungen im blauen Bereich“).
- Auf- und Zuklappen: gemeinsamer Baustein `PebsKlappen` (unverändert aus peBs News 1.10.0), eingebunden mit
  `PebsKlappen.anbinden(shadowRoot)` – Doppelpfeil rechts an jeder aufklappbaren Zeile, ganze Zeile antippbar, Zeile
  „Zuklappen“ am Ende; ausnehmen mit `data-pebs-klapp="aus"`. Keine eigene `summary::after`-Gestaltung in der Karte.
- Neue Erklärungen weiter mit `_hilfe(…)` im betroffenen Reiter schreiben – sie landen von selbst hinter dem Fragezeichen.
  Nicht wieder unten in den Reiter oder als eigenen Reiter „Hilfe“/„Einstellungen“ bauen.
- Geprüft am 30.12.2026 im Test-Browser (echtes Chrome mit nachgebautem Home Assistant: Fragezeichen, Reiterwechsel,
  Zuklappen, Platz für Menü-Zahlen übersteht das Neuzeichnen); im echten Home Assistant vom Nutzer noch nicht angesehen.

### Zeilenfarben, Version in der Kopfzeile (ab 1.24.1, Baustein `PebsLeiste` wie in peBs-ha-youtube 1.26.5)

- Aufklappbare Zeilen im grünen und blauen Bereich hinterlegt (`--pl-zeile` grau, `--pl-zeile-offen` hellgrün/hellblau, oben und „Zuklappen“ unten) und schmaler.
- Im blauen Bereich keine Trennlinien (`section`, `hr`) und kein Leerraum vor den Überschriften-Balken.
- Versionsnummer rechts in der Kopfzeile: Getter `pebsVersion` der Karte (oder `version` an `PebsLeiste.zeichnen`); eigene Versionszeilen in Erklärungen/Einstellungen entfernt.

### Einstellungen im blauen Bereich (ab 1.25.0)

- Wunsch des Nutzers (31.12.2026): Das Einstellungs-Fenster zieht in den blauen Bereich hinter dem Zahnrad über der Karte;
  das Zahnrad in der Kopfzeile der Karte ist weg. Fenster gibt es nur noch für Aufgabe, Termin planen, „Ich bin“ und Löschen.
- `_plZeichnen()` ruft `PebsLeiste.zeichnen` mit `einst: () => this._einstHtml()`, `einstHilfe`, `geaendert`, `schonen: true`
  und `neu`. `_einstHtml()` liefert `<div class="fa-einst">…` mit Fehlerzeile (`.d-fehler`) und Fuß („Änderungen verwerfen“, „Speichern“).
- Entwurf `this._ef` (`_efAnlegen`): entsteht beim ersten Zeichnen des offenen Bereichs, bleibt beim Zuklappen erhalten, solange
  etwas geändert ist (`_efGeaendert`, oranger Punkt am Zahnrad über `_efMerk`), und wird nach „Speichern“ oder „Änderungen verwerfen“
  neu aus den gespeicherten Einstellungen gebaut. Der Bereich bleibt nach dem Speichern offen.
- Ereignisse: Die Karte fängt `click`, `input`, `change`, `keydown` an ihrer Wurzel ab und leitet, was in `#pl-einst-inhalt` liegt,
  an `_eKlick` → `_einstKlick`/`_erKlick` sowie `_dEingabe(e, "einst")`/`_dAenderung(e, "einst")` – dieselben Funktionen wie die
  Fenster, der zweite Parameter `art` ersetzt dort `this._dlg`. Neu zeichnen nur über `_einstZeichnen()` (bzw. `_dNeu(art)`): Es wählt
  das Feld vorher ab, weil der Baustein mit `schonen` den Bereich stehen lässt, solange ein Feld (auch ein Haken) ausgewählt ist.
- Stil: `CSS_EINST` wird beim Laden aus `CSS_EBENE` erzeugt (jede Regel mit `.fa-einst ` davor, ohne die Regeln für das Fenster
  selbst). Neue Regeln für Einstellungen deshalb weiter in `CSS_EBENE` schreiben; Abweichungen für den blauen Bereich am Ende von `CSS_EINST`.
- Rückmeldung beim Speichern: `_spKarte` (`PebsSpeichern` an der Wurzel der Karte), Fehler über `_einstFehler`.
- Geprüft am 31.12.2026 im Test-Browser (echtes Chrome, nachgebautes Home Assistant mit echten Einstellungen): Haken, Reihenfolge,
  Kategorie und Person dazu, Erinnerungs-Vorgabe, Zuklappen mit Entwurf, Fehler beim Speichern, Speichern, Verwerfen, „Ich bin“,
  Tippen während Home Assistant neu zeichnet; im echten Home Assistant vom Nutzer noch nicht angesehen.

## Felder im Karten-Editor (ab 1.26.0)

- Wunsch des Nutzers (1.1.2027): alles im gewohnten Editor von Home Assistant in Feldern ändern, nie nur im Code.
- Gemeinsamer Baustein `PebsFelder` (gleich in allen peBs-Karten): Karten geben `PebsFelder.form([...])` in `getConfigForm()`
  zurück, Zeilen einer Entitäten-Karte `PebsFelder.element([...])` in `getConfigElement()`. Jede neue Einstellung dort eintragen.
- Regeln: lange Listen ans Ende, Überschriften nach oben; keine Listen in Listen (flache Felder nehmen und in `setConfig`
  umrechnen); Schalter nur so, dass „aus“ der Standard ist (`ohne_…`), weil ein fehlender Wert als „aus“ erscheint; Auswahlwerte
  als Text. `PebsFelder.sauber(config)` vor dem Mischen mit Standardwerten, geleerte Felder kommen als `undefined`.
- Die Terminsuche hat keinen `PebsFelder`, sondern `familienkalender-suche-editor`: Er bettet den Editor der inneren Kalenderkarte ein.


## Aufklappen statt Springen, Doppelpfeil an jeder Zeile (ab 1.27.0)

- Regeln des Nutzers (2.1.2027) für alle peBs-Karten: (1) „So wenig wie möglich rumspringen“ – was er antippt, öffnet sich
  genau dort als aufklappender Bereich; springen darf nur der Weg in den Persönlichen Berater. (2) Jede aufklappbare Zeile
  hat rechts einen Doppelpfeil (kein einfacher Pfeil links – der sieht aus wie ein Haken), reagiert auf ganzer Breite und
  hat unten eine Zeile „Zuklappen“, ebenfalls auf ganzer Breite.
- Baustein `PebsKlappen` (Stand 02.01.2027, gleich in allen Karten) kann das auch für Bereiche mit eigenem Verfahren:
  `${PebsKlappen.kopf(offen)}` in die Zeile oben (`kopf(offen, true)` mit dem Wort „aufklappen“, `kopf(offen, false, true)`,
  wenn der Inhalt in derselben Zeile steckt), `${PebsKlappen.fuss('data-aktion="…"')}` ans Ende mit denselben data-Angaben,
  `${PebsKlappen.kopfKlein(offen)}` an kleine Knöpfe. Keine eigenen `mdi:chevron-up/down` mehr in solche Zeilen.
- Gruppen: `kopf(!zu)` und Zeile unten; Tage erst ab drei Aufgaben mit Zeile unten, sonst stünde sie in der Wochenansicht überall.
  Suche: Schlüssel `aufgabe|<id>` in `_auf`.
