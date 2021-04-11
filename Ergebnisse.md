# Beschreibung der Inbetriebnahme
Die Inbetriebnahme erfolgt in drei simplen Schritten:

* Klonen des git Repositorys: git clone https://github.com/JayPi4c/SoftSkillsWetterViz.git
* Erstellen und Anpassen der secrets.h Datei. Stelle Sicher, dass alle Eingaben korrekt sind. *
* Hochladen und Stecker rein.

\* SSID und Passwort sind abhängig von deinem WLAN-Netzwerk. Einen Schlüssel für OpenWeatherMap kannst du dir kostenlos [hier](https://home.openweathermap.org/users/sign_up) erstellen. Den Schlüssel für Blynk kannst du der App entnehmen.

# Demonstration der Funktionalitäten

[![Demo-Video](https://img.youtube.com/vi/5HPHukewiGE/0.jpg)](https://www.youtube.com/watch?v=5HPHukewiGE)

Video Demonstration der Funktionalität
Es gibt zwei Hauptmodi, in denen sich das Gadget befinden kann:

Darstellung der aktuellen Wetterdaten
Darstellung einer Animation
Mit der oberen LED lässt sich sofort unterscheiden, in welchem Modus man sich befindet, leuchtet die LED oben nicht, so werden die echten Wetterdaten angezeigt. Ist sie hingegen an, so spielt eine Animation.

Aktuell kann das Gadget 7 verschiedene Wetterbegebenheiten unterscheiden:

1. Klar
2. Wolkig
3. Regnerisch
4. Gewitter
5. Schnee
6. Niesel
7. “Atmosphere”

Neben der Darsellung des Wetters wird auch grob die Temperatur dargestellt. Diese lässt sich an der vordersten Scheibe entnehmen. Erleuchtet die vorderste Scheibe bläulich, so liegt die Temperatur unter 10°C, liegt sie zwischen 10°C und 20°C, so erscheint sie in einem orangen Ton. Temperaturen über 20°C werden durch rote Farbe gekennzeichnet.

Sollte ein Fehler auftreten, werden alle Scheiben rot beleuchtet.

Im Animationsmodus sind verschiedene Sachen möglich.

* Darstellung des Wetters (Unabhängig des wirklichen Wetters)
* individuelle Färbung der Scheiben
* verschiedene Fading-Modi

Neben diesen Möglichkeiten ist es auch möglich per App alle LEDs zu deaktivieren, den Ort, für den das Wetter angezeigt werden soll, einzustellen, sowie den Update-Intervall, in dem die API nach neuen Daten gefragt wird. Und zu guter Letzt gibt es auch die Möglichkeit das Gadget per Zeitschaltuhr für einen bestimmten Zeitraum zu deaktivieren (beispielsweise Nachts).