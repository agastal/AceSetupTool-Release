# ACE Setup Tool

[English](README.md) | [Italiano](README.it.md) | [Español](README.es.md) | [Français](README.fr.md) | **Deutsch**

ACE Setup Tool ist eine Windows-Desktopanwendung zum Verwalten, Vergleichen und
Analysieren von Fahrzeug-Setups in **Assetto Corsa EVO**. Sie liest und schreibt
`.carsetup`-Dateien, importiert MoTeC-Telemetrie und stellt Leistungsdiagnosen bereit.

> Offizielles Repository für die Binärdistribution. Der Quellcode wird nicht verbreitet.

## Download

Laden Sie Installer, portable Version und Prüfsummen von der Seite
[Releases](https://github.com/agastal/AceSetupTool-Release/releases) herunter.

- `AceSetupTool-<version>-setup.exe` — empfohlener Installer;
- `AceSetupTool-<version>-portable.zip` — Version ohne Installation;
- `AceSetupTool-<version>-setup-net.exe` — kleinerer Installer für Computer, auf denen
  .NET 10 bereits vorhanden ist;
- `AceSetupTool-<version>-portable-net.zip` — dieselbe Version ohne Installation;
- `SHA256SUMS.txt` — SHA-256-Fingerabdrücke der Release-Dateien.

GitHub Releases ist der einzige offizielle Vertriebskanal. Laden Sie keine ausführbaren
Dateien von Spiegelservern oder über Links Dritter herunter.

## Funktionen

- `.carsetup`-Dateien lesen, bearbeiten und sichern;
- Setups vergleichen und als CSV exportieren;
- aktuelle Setup-Werte als mehrseitige PDF-Datei exportieren;
- MoTeC-Telemetrie in ein lokales Archiv importieren;
- EVO-Sitzungsergebnisse importieren und vollständige Klassifikationen nach Fahrzeug und Strecke anzeigen;
- Live-Dashboard mit Echtzeit-Fahrdaten und lokalisiertem Feedback aus dem ACE Shared Memory;
- eine archivierte Runde animiert mit einer externen MoTeC-`.ld`-Datei vergleichen;
- Reifendruck, Temperaturen, Aufhängung, Sturz und Bodenfreiheit diagnostizieren;
- Diagramme und Streckenkarten anzeigen;
- Benutzeroberfläche auf Italienisch, Englisch, Spanisch, Französisch und Deutsch;
- automatisches helles/dunkles Windows-Design.

## Voraussetzungen

- Windows 10/11 x64;
- Assetto Corsa EVO;
- keine separate Runtime: .NET und Windows App SDK sind enthalten.

Die Installation erfolgt benutzerbezogen und erfordert keine Administratorrechte. Das
portable Archiv muss vollständig entpackt werden: Kopieren Sie nicht nur die
Programmdatei.

Die `-net`-Dateien enthalten dasselbe Programm ohne die gebündelte .NET-Runtime: 158 MB
statt 235 MB nach der Installation. Sie benötigen
[.NET 10 (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) auf dem Computer.
Windows App SDK ist auch dort enthalten, daher ist .NET die einzige Voraussetzung. Der
`-net`-Installer prüft sie und bricht mit einer Meldung ab, statt etwas zu installieren,
das nicht starten würde. Wählen Sie im Zweifel die Standardversion.

Um zu prüfen, ob .NET 10 vorhanden ist, öffnen Sie ein Terminal und führen
`dotnet --list-runtimes` aus. Erscheint eine Zeile `Microsoft.NETCore.App 10.x`,
funktionieren die `-net`-Dateien. Andernfalls oder wenn der Befehl nicht gefunden wird,
verwenden Sie die Standardversion. Windows enthält .NET 10 nicht; das vorinstallierte
.NET Framework ist eine andere Plattform.

## Von Red Kongs anerkannt

<p align="left">
  &nbsp;&nbsp;<img src="media/red-kongs.png" alt="Red Kongs Racing Team" width="245" hspace="16" vspace="6"/>
</p>

ACE Setup Tool ist ein **von Red Kongs anerkanntes** Werkzeug.

## Vorschau

### Live-Dashboard

<p align="center">
  <img src="media/10-live-de.png" alt="Live-Dashboard mit Fahrdaten und Feedback in Echtzeit" width="70%"/>
</p>

Das Live-Dashboard liest das ACE Shared Memory und vereint Geschwindigkeit, Gang,
Drehzahl, Kraftstoff, Pedale, Runden- und Sektorzeiten, Delta, Position, Reifen- und
Elektronikstatus sowie Sitzungsdaten in einer responsiven Ansicht. Lokalisierte positive
und korrigierende Hinweise nutzen farbige Symbole; die Textgröße ist einstellbar.
### Setup und Reifenparameter

<p align="center">
  <img src="media/01-setup-gomme.png" alt="Editor für Setup und Reifenparameter" width="70%"/>
</p>

Wählen Sie Fahrzeug, Strecke und gespeichertes Setup und bearbeiten Sie Druck, Sturz
und Spur jeder Radposition in realen Einheiten. Die Kopfzeile zeigt zudem beste Runde,
Median und Anzahl brauchbarer Runden. Über die Werkzeugleiste können Sie speichern,
neu laden sowie CSV-Dateien importieren und exportieren.

### Setups nebeneinander vergleichen

<p align="center">
  <img src="media/04-confronto.png" alt="Vergleich zweier Setups nebeneinander" width="70%"/>
</p>

Wählen Sie zwei Konfigurationen und prüfen Sie deren Parameter in einer Tabelle,
einschließlich Einheiten, beider Werte und hervorgehobener Differenzen. Ein Filter
beschränkt die Liste auf Unterschiede, die Fußzeile nennt geänderte und gesamte
Parameter, und das Ergebnis lässt sich als CSV exportieren.

### Leistungsübersicht nach Setup

<p align="center">
  <img src="media/06-risultati-segnalazioni.png" alt="Nach Setup gruppierte Leistungswerte" width="70%"/>
</p>

Prüfen Sie für jedes Setup beste Runde, Median, Rundenzahl, Heißdruck aller vier Reifen
und den Rundenanteil auf den Anschlagpuffern. Diese Gesamtansicht erleichtert den
Vergleich von Tempo, Konstanz und wichtigen Reifen- und Aufhängungswerten.

### Gas-, Brems- und Lenkverläufe

<p align="center">
  <img src="media/07-risultati-grafici.png" alt="Gas-, Brems- und Lenkverläufe über die Rundendistanz" width="70%"/>
</p>

Stellen Sie Gas- und Bremsanteil sowie Lenkwinkel über die Rundendistanz dar. Mit der
Runden- und Referenzauswahl lassen sich Bremspunkte, Gasannahme und Lenkkorrekturen an
derselben Streckenposition leichter untersuchen.

### Animierter Telemetrievergleich

<p align="center">
  <img src="media/09-risultati-telemetria.png" alt="Animierter Vergleich einer archivierten Runde und externer MoTeC-Telemetrie" width="70%"/>
</p>

Überlagern Sie eine für das ausgewählte Setup gespeicherte Runde mit einer externen
MoTeC-`.ld`-Aufzeichnung. Die Wiedergabe synchronisiert beide Fahrzeugmarkierungen,
Geschwindigkeit, Gas und Bremse; Zoom, Verschieben und Einpassen erleichtern den
Vergleich von Linien und Eingaben.

### Rennvorbereitung und Strategieberechnung

<p align="center">
  <img src="media/08-preparazione.png" alt="Rechner für Rennvorbereitung und Strategie" width="70%"/>
</p>

Geben Sie Renn- und Qualifyingdauer, geplante Boxenstopps, Zeitverlust in der Boxengasse,
Tankinhalt und Kraftstoffreserve ein. Die Berechnung verwendet das gewählte Fahrzeug und
die Strecke für eine Strategieübersicht auf Grundlage des Setups und seiner medianen
Rundenzeit.

## Daten und Datenschutz

Einstellungen und Telemetriearchiv werden lokal gespeichert:

| Daten | Speicherort |
|---|---|
| Einstellungen | `%APPDATA%\AceSetupTool\` |
| Telemetriearchiv | `%LOCALAPPDATA%\AceSetupTool\` |

ACE Setup Tool implementiert weder Benutzertelemetrie noch eine Fernübertragung von
Setups oder Fahrdaten. Interaktionen mit GitHub für Downloads, Issues oder andere
Website-Funktionen erfolgen außerhalb der Anwendung und unterliegen den Bedingungen
von GitHub. Veröffentlichen Sie in einer Issue keine Protokolle, Setups oder
Telemetriedaten, die privat bleiben sollen.

## Lizenz

ACE Setup Tool ist **proprietäre Freeware**, die ausschließlich in Binärform verbreitet
wird. Sie darf gemäß der [deutschen Lizenz](LICENSE.de.txt) und der
[deutschen EULA](EULA.de.txt) kostenlos genutzt werden. Der englische Text der
[Lizenz](LICENSE.txt) und der [EULA](EULA.en.txt) ist maßgebend, soweit das anwendbare
Recht dies zulässt. Höflichkeitsübersetzungen sind außerdem auf
[Italienisch](LICENSE.it.txt), [Spanisch](LICENSE.es.txt) und
[Französisch](LICENSE.fr.txt) sowie als entsprechende EULAs auf
[Italienisch](EULA.it.txt), [Spanisch](EULA.es.txt) und [Französisch](EULA.fr.txt)
verfügbar.

Lizenzen und Namensnennungen der enthaltenen Komponenten finden Sie in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) und im Verzeichnis
[`third-party`](third-party/). Die Lizenztexte Dritter bleiben in ihrer Originalsprache.

## Support

Melden Sie Probleme über [Issues](https://github.com/agastal/AceSetupTool-Release/issues) und geben
Sie Anwendungsversion, Windows-Version und Schritte zum Reproduzieren an.

## Marken und Verbindung

ACE Setup Tool ist ein unabhängiges, inoffizielles Projekt. Es ist weder mit Kunos
Simulazioni oder dem Herausgeber von Assetto Corsa EVO verbunden noch von diesen
genehmigt oder unterstützt. Produktnamen und Marken gehören ihren jeweiligen
Eigentümern.

Copyright © 2026 Adriano Gastaldello. Alle Rechte vorbehalten.
