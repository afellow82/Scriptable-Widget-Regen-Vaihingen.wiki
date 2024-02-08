# Widget "Regen Vaihingen"

Dieses Widget für iOS zeigt an, wie hoch die Regenwahrscheinlichkeit in den nächsten 24 Stunden ist. Dabei zeigt ein großes Indikator-Symbol auf den ersten Blick an, ob es regnen wird. Außerdem gibt es noch eine kurze grobe textuelle Wetterbeschreibung und es werden die Anzahl der Sonnenstunden des aktuellen Tages angezeigt.

Widget „Regen Vaihingen“
Inhaltsverzeichnis
Dokumentation aktueller Stand	1
Github-Repository	1
Screenshot	1
Beschreibung	1
Ideen weitere Ausbaustufen	2
Bekannte Einschränkungen/Probleme	2
Wetterdaten im Array	2
Entwicklung	2
Zielsetzung	2
Entwurf Design	2
Entwurf Widget (positiv)	2
Entwurf Widget (negativ)	3
Datenquellen	3
Grundaufteilung der Inhalte mit Symbolen	4
Formatierung OK	5
Regenwahrscheinlichkeiten und Sonnenstunden werden abgerufen	5
Widget vor Rückbau Stack Symbol	5

Dokumentation aktueller Stand
Github-Repository
https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen
Screenshot
 
Beschreibung
Der Grenzwert für das Umschalten von grün auf rot kann als Variable (gwRW) gepflegt werden.

Die Farben können als Variablen festgelegt werden.
Ideen weitere Ausbaustufen
•	Auto-Update-Funktion bei Eva einbauen (https://github.com/linusmimietz/Scriptable-Auto-Update)
•	Caching der HTML-Daten für 30 Minuten
Bekannte Einschränkungen/Probleme
•	Dynamisches Wetterbild liegt in der Quelle als SVG-Datei vor. Diese wird von Scriptable nicht unterstützt.
Wetterdaten im Array
Beispielbefüllung Array wetterdaten mit Tageszeit, Regenwahrscheinlichkeit und Wetterbeschreibung:
•	[1] = Abends
•	[2] = 30
•	[3] = leicht bewölkt
•	[4] = Nachts
•	[5] = 20
•	[6] = bewölkt
•	[7] = Morgens
•	[8] = 30
•	[9] = sonnig
•	[10] = Mittags
•	[11] = 0
•	[12] = klar
Entwicklung
Zielsetzung
•	Widget beantwortet Frage „Wird es heute in Stuttgart-Vaihingen regnen?“
•	Anzeige Ort, Datum, Regenwahrscheinlichkeiten, Sonnenstunden
•	Keine Parameter (Ort fest auf Stuttgart-Vaihingen festgelegt)
•	Größe: Medium
Entwurf Design
Entwurf Widget (positiv)
 

Entwurf Widget (negativ)
 

Datenquellen
•	Allgemein: https://www.wetter.com/deutschland/stuttgart/vaihingen/DE0010287103.html
 
•	Fester Text für „Stuttgart-Vaihingen“, Datum und Regenschirm-Symbol
•	Niederschlagswahrscheinlichkeiten (Suchen nach „Niederschlagswahrscheinlichkeit und Nie“, dann suchen nach „<span class="">“, Wert auslesen bis „&#8239;“)
 
•	Sonnenstunden (aus Quelltext)
 
•	Tageszeit (aus Quelltext)
 
•	Beantwortung der Frage „Wird es heute in Stuttgart-Vaihingen regnen?
o	Logik: Wenn ein Wert der Regenwahrscheinlichkeiten morgens, mittags, abends größer als 50% ist, dann JA sonst NEIN
•	Wetterbild kann aus Quelltext rausgelesen werden (z. B. https://cs3.wettercomassets.com/wcomv5/images/icons/weather/d_2.svg) 
o	Logik: Ermitteln zu welcher Tageszeit die höchste Niederschlagswahrscheinlichkeit ist
o	Auslesen des Wetterbildes für die entsprechende Tageszeit

Grundaufteilung der Inhalte mit Symbolen
 
Formatierung OK
 
Regenwahrscheinlichkeiten und Sonnenstunden werden abgerufen
 
Widget vor Rückbau Stack Symbol
 
