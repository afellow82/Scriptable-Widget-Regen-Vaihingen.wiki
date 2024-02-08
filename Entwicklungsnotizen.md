# Entwicklungsnotizen
## Zielsetzung
* Widget beantwortet Frage „Wird es heute in Stuttgart-Vaihingen regnen?“
* Anzeige Ort, Datum, Regenwahrscheinlichkeiten, Sonnenstunden
* Keine Parameter (Ort fest auf Stuttgart-Vaihingen festgelegt)
* Größe: Medium
## Entwurf Design
### Entwurf Widget (positiv)
<img width="553" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen/assets/76851912/0f802f21-a639-44d0-b03a-0a7dc11ab143">

### Entwurf Widget (negativ)
<img width="553" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen/assets/76851912/e6375259-7b86-43a7-a497-9c045e2c9cf7">

## Datenquellen
* Allgemein: https://www.wetter.com/deutschland/stuttgart/vaihingen/DE0010287103.html
* Fester Text für „Stuttgart-Vaihingen“, Datum und Regenschirm-Symbol
* Niederschlagswahrscheinlichkeiten (Suchen nach „Niederschlagswahrscheinlichkeit und Nie“, dann suchen nach „<span class="">“, Wert auslesen bis „&#8239;“)
<img width="454" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen/assets/76851912/d9edf474-8528-451a-a2cf-d76e29a8c7d6">

* Sonnenstunden (aus Quelltext)
<img width="368" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen/assets/76851912/5e00f923-c20f-4d4c-ba55-6ec25254b1c6">

* Tageszeit (aus Quelltext)
<img width="454" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen/assets/76851912/4b2f9c2d-abb7-4a88-abf1-8293f06acc18">

* Beantwortung der Frage „Wird es heute in Stuttgart-Vaihingen regnen?
Logik: Wenn ein Wert der Regenwahrscheinlichkeiten morgens, mittags, abends größer als 50% ist, dann JA sonst NEIN
* Wetterbild kann aus Quelltext rausgelesen werden (z. B. https://cs3.wettercomassets.com/wcomv5/images/icons/weather/d_2.svg) 
Logik: Ermitteln zu welcher Tageszeit die höchste Niederschlagswahrscheinlichkeit ist
Auslesen des Wetterbildes für die entsprechende Tageszeit