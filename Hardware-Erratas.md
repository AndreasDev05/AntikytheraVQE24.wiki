| Board + Version | Fehler-Nummer| Fehler | Behebung |
|----|-----|-----|-----|
| Frontplatte Ver.1.0 | E-FP-1.0-01|Anschlußbuchse vertauscht (gespiegelt) | Workaround: Steckverbinder auf der anderen Seite anlöten; In der Version der Hauptplatine V1.1 wird dort der Stecker gespiegelt |
|| E-FP-1.0-02|Pinlayout von Port 1 auf der Anschlußbuchse nach einem alten Layout| In der Headerdatei die Pins entsprechend zugeordnet; In der Version der Hauptplatine V1.1 werden die Pins getauscht|
||E-FP-1.0-03|Bei den Transistoren T501 - T504 sind Drain und Source vertauscht| bei der Bestückung werden Transistoren vertauscht, das Gate über ein Draht herangeführt; in Ver.1.2 wird der Fehler korrigiert|
||E-FP-1.0-04|Die DunkeltastungsPins von IC500 wurden vertauscht; es werden in bestimmten Konstellationen keine Nullen angezeigt|durch eine entsprechende Verdrahtung wird das richtige Pin angesteuert|
||||
| Hauptplatine Ver.1.0| E-HP-1.0-01|Der Spannungsteiler R418, R421, R417 ist falsch aufgeteil. Die Spannung würde zu klein. Es muss die Spannung für IC405 Pin3 zwischen R421 und R417 abgegriffen werden.| R418 oder R421 wird durch ein 0Ohm-Widerstand ersetzt. R417 wird durch zwei 3M3-Widerstände ersetzt. Neues Design in der Version 1.1|
||E-HP-1.0-02|R420 wird nicht mit dem Ausgang des OPVs verbunden, sondern mit dem negativen Eingang|Aufbohren einer Durchkontaktierung bzw. unterbrechen des etsprechenden Leiterzuges. Richtige Verbindung legen. Neues Design in der Version 1.1|
|| E-HP-1.0-03|Die Durchkontaktierungen der Analogmasse Oben sind nicht mit der Fläche verbunden. Die Pads für den Masseverbinder (für Messungen) sind ohne Bezug.|Von einem Pin mit Massebezug mit einer unteren DuKo verbinden|
||E-HP-1.0-04|Beim Transistor T1 sind Drain und Source vertauscht |bei der Bestückung werden Transistoren vertauscht, das Gate über ein Draht herangeführt; in Ver.1.1 wird der Fehler korrigiert|
||E-HP-1.0-05|Die Stromquelle IC402 hat einen sehr hohen Temperaturkoeffizienten (Steuerung des PT100-Temp.Sensors IC401|es wird eine eigene Platine für eine temperatusstabile Stromquelle erstellt; in Ver.**1.2** wird der Fehler korrigiert|


----------

## Projektplanung der zukünfigen Platinenversionen ##

### V1.1

* gibt es nur für die Hauptplatine
* Fehler E-FP-1.0-01 und E-FP-1.0-02 der **Frontplatine** werden korrigiert. <u> Begründung:</u> Ich habe 10 FrontPlatinen. Es wäre schade diese wegzuschmeißen. Die Fehler der FP sind leicht zu korrigieren. Die Fehler der HP sind etwas tiefgreifender. **Die Belegung des Frontkonnektors wird in den folgenden Versionen wieder aufgenommen.** 

### V1.2

* Es wird diese Version nur bei entsprechender Nachfrage geben.
* Diese Version wird in KiCad neu erstellt, um aus der Begrenzung der Anzahl der Pins auszubrechen.
* Die Belegung des Frontkonektors wird von der Version 1.0 wieder verwendet
* Fehler der Frontplatine werden beseitigt
* Die Konstantstromquelle auf der Hauptplatine integriert.
* EMV wird verbessert:
  * Es wird eine Induktivität vor U300 eingebaut
  * Die Sensoren werden mit Varistoren o.ä. geschützt