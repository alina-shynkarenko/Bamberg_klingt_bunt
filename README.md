# Bamberg klingt bunt

Ein interaktives Storytelling-Projekt, das die Vielfalt der Bamberger Bevölkerung durch **Farbe und Klang** sichtbar und hörbar macht. Wer die Seite besucht, erzeugt am Ende den eigenen Akkord und wird so selbst Teil der Geschichte.

## Die Idee

Bamberg ist bunt: in den Farben und in den Klängen. Menschen unterscheiden sich, und doch sind alle eine Stadt. Diese Haltung steckt in der ganzen Geschichte: Die Farben und Töne der verschiedenen Gruppen stehen im Kontrast zueinander und harmonieren trotzdem.

## Aufbau der Geschichte

1. **Bevölkerung im Überblick:** Die Einwohnerzahlen Bambergs (Stand 2021) als Hexagone, ein Hexagon steht für 1000 Einwohner. Ein Line Chart zeigt die Größenunterschiede der Gruppen.
2. **Mal-Tool:** Die Nutzer:innen malen mit einem Pinsel und erleben die Daten selbst mit.
3. **Persönlicher Akkord:** Man wählt Alter, Herkunft und Geschlecht. Aus den Farben der Auswahl entsteht ein Farbverlauf und ein persönlicher Akkord, den man sich anhören kann.

## Daten

- Quellen: "Bamberger Zahlen 2021" und "Kreisfreie Stadt Bamberg. Statistik kommunal 2020" (Stadt Bamberg)
- Stand: 2021, auf ganze Zahlen gerundet
- Kategorien: Alter (0–25, 25–65, 65 und mehr), Herkunft (Deutschland, Ausland, Ausland mit Flucht-/Asylstatus), Geschlecht (männlich, weiblich, divers)
- Hinweis: Diverse und non-binäre Geschlechtsidentitäten werden in der amtlichen Statistik aktuell nicht erfasst. Das wird im Storytelling transparent gemacht.

## Technik

- JavaScript, HTML/CSS
- D3.js (Visualisierung)
- Tone.js (Klangerzeugung, bewusst elektronische Sounds)
- Daten als JSON, dynamisch geladen

## Entscheidungen im Projekt

Den ersten Prototyp mit einem Force-directed Graph haben wir verworfen: Er war schwer wartbar und hatte viel redundanten Code. Stattdessen nutzen wir fest positionierte Hexagone, ausgelagerte Funktionen und Daten in einer JSON-Datei. Das Ergebnis ist deutlich übersichtlicher und leichter erweiterbar.

Auch die Kommunikation mit den Lesenden war uns wichtig: Es wird vorher angekündigt, wenn Töne kommen, und die Lautstärke lässt sich einstellen.

## Teamprojekt

Entstanden im Team (4 Personen) im Rahmen meines Masterstudiums an der Universität Bamberg.

**Meine Beiträge:**
- Recherche offizieller Quellen, Auswahl und Extraktion der Daten nach Kategorien
- Datenaufbereitung: Konvertierung von XLSX nach JSON
- Personalisierungsteil: Auswahl von Alter, Herkunft und Geschlecht und der persönliche Klang
- Auswahl der Farben und Umsetzung im Code
- Unterstützung der anderen Teammitglieder

## Demo und Screenshots

[Link zur Live-Version]

<img width="1280" height="665" alt="image" src="https://github.com/user-attachments/assets/897d005e-bb06-494c-b4ed-0c9407473a77" />
<img width="1198" height="1030" alt="image" src="https://github.com/user-attachments/assets/8e60eb67-5598-432e-a96a-1f394ecf28ad" />
<img width="1280" height="538" alt="image" src="https://github.com/user-attachments/assets/637743b9-a641-4d38-84a6-52e5d70bd248" />
