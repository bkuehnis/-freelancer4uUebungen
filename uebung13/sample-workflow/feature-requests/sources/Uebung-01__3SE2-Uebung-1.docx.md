# 3SE2-Uebung-1

[Originaldatei](../../doc/Uebung-01/3SE2-Uebung-1.docx)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

3SE2 – Übung 1
Themen: Projekt-Setup, GitHub, Markdown, Draw.io, Erfassen von Issues.
In dieser Übung starten wir mit der Anwendung Freelancer4u. Diese Anwendung wird uns bis ans Semesterende begleiten. Ziel ist ein vereinfachtes Job-Portal für Freelancer aus dem Bereich Softwareentwicklung.
1. Spring Boot Projekt Setup
Wir starten mit dem Erstellen eines neuen Spring Boot Projekts.  Voraussetzung ist, dass VS Code gemäss dem Dokument «VS Code Setup für 3SE2» konfiguriert wurde.
	•	Starte VS Code. Öffne ein neues Fenster (File  New Window) falls bereits ein Projekt geöffnet ist. Öffne die Command Palette (Menu View, Command Palette) oder mit dem entsprechenden Shortcut:
	•	Windows: Ctrl+Shift+P,
	•	Mac: ⇧⌘P
	•	Tippe Spring und wähle den Spring Initializer für Maven Projekte.


	•	Wähle die neuste stabile Spring Boot Version.


Wähle Java.


Und gib die group id ein. Diese wird für den Namen des Packages verwendet.


Gib die artifact Id ein. Dies ist der Name deines Projekts (freelancer4u).


Bestätige den Package Name


Wähle Jar als package type.


Wähle deine Java Version. Wir empfehlen dringend die Version 25 zu benutzen. Dies ist die aktuellste LTS Version.


Wähle «Spring Web» bei dependencies und klicke diese an.


Drücke Enter, um mit der gewählten Abhängigkeit fortzufahren.


	•	Als nächstes musst du den Ordner wählen, in dem das Projekt gespeichert werden soll. VS Code wird im gewählten Ordner einen neuen Unterordner erstellen mit dem Namen, den du als artifact-ID eingegeben hast. Der gewählte Ordner muss lokal sein. Verwende keinen Ordner, der sich in der Cloud befindet (OneDrive oder ähnliches). Verwende keine Umlaute oder Leerschläge im Namen des Ordners. Auch die Übergeordneten Ordner sollen keine Leerschläge und Umlaute enthalten.
	•	Das Projekt wird nun erzeugt. Klicke auf Open, sobald der entsprechende Dialog erscheint.

Falls die folgenden Dialoge erscheine: Trust the authors.

Null analysis können abgestellt werden.


	•	Öffne die Hauptklasse der Applikation.


	•	Warte bis der Build abgeschlossen ist (Status bar). Starte die Applikation mit dem run-Button oberhalb der Main-Methode, sobald dieser erschein. Im Terminal solltest du nun sehen, dass die Applikation erfolgreich gestartet werden konnte.


Den Actuator musst du nicht einschalten. Der braucht nur unnötig viele Ressourcen.


	•	Die Applikation läuft nun. Beim Öffnen von http://localhost:8080/ sollte die «Whitelabel Error Page» angezeigt werden.



	•	Mit dem Stop-Button kann die Applikation gestoppt werden.



	•	Alternativ kann die Applikation auch mit dem Spring Boot Dashboard gestartet und gestoppt werden.



	•	Ergänzen zum Schluss die Dependencies im pom.xml mit den devtools, welche die Applikation bei Änderungen automatisch neu starten.
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>

Vergiss nicht das pom-File zu speichern, den Classpath zu synchronisieren und die Anwendung nochmal manuell zu stoppen und zu starten. Von nun an sollte sich die Applikation bei Änderungen automatisch neu starten.




2. Projekt auf GitHub publizieren

	•	Bringe dein Projekt auf GitHub.

Wähle immer ein privates Repository.

Öffne das Repo auf GitHub

Falls das Publizieren nicht funktioniert, findest du im Dokument «VS Code Setup für 3SE2» Tipps zur Fehlerbehebung.

	•	Füge David (DavidZhaw) als Collaborator zum Projekt hinzu (in GitHub unter Setting).




3. Projekt erstellen, Sprints konfigurieren
Um unser Projekt zu managen und dokumentieren verwenden wir GitHub «Issues» und «Projects». Dazu müssen wir zunächst ein neues Projekt erstellen. Bemerkung: Dies wird nur einmal gemacht und in vielen Fällen ist dies bereits erfolgt, wenn du zum Projekt dazustösst.

Wähle in der Kategorie «Featured» das «Iterative development»:



Wähle als Projektnamen «Freelancer4u SCRUM Planning».

Nun sollte das SCRUM-Board und weitere Elemente angezeigt werden. Konfiguriere die Items wie folgt und speichere den view.

Nun wollen wir die Sprints (Iterations) erstellen. Öffne die Settings..

und lösche die vorhandenen Iterations. Erstelle zunächst eine Iteration mit der Dauer von einer Woche jeweils mit Start am Mittwoch:

Füge nun 12 weitere Iterations vom gleichen Typ hinzu.

Auf das Project-Board kannst aktuell nur du zugreifen. Füge in den Settings David hinzu:

4. Issues erfassen
Mit Issues werden Arbeiten geplant und dokumentiert. Grund und Zeitpunkt zum Erfassen eines Issues können sehr unterschiedlich sein. Issues können beispielsweise das Ergebnis des Requirements Engineering sein oder aufgrund eines Bug-Reports erstellt worden sein.
Viele Aufgaben können sowohl im Repo als auch unter Projects gemacht werden. Wir wählen diesmal den Weg über das Repo. Öffne im Browser je einen Tab mit dem Repo und einen mit dem Project so dass du einfache switchen kannst.
	•	Wir erstellen ein erstes Issue für die Dokumentation:
Dein Name
Dein Name
Konfiguriere das Issue wie gezeigt. Die Beschreibung des Issues wird mit Markdown formatiert. Den formatierten Text kannst du dir in der Lasche «Preview» ansehen. Drücke am Schluss auf Create. Text zum Kopieren:

Use Case Diagram
Füge dem Projekt ein Use Case Diagramm hinzu. Das Diagramm sollte die folgenden Akteure beinhalten:
- [ ] User
- [ ] Admin

Und die folgenden Use Cases.
- [ ] Company erfassen
- [ ] Job erfassen
- [ ] Job suchen
- [ ] Job übernehmen
- [ ] Job abschliessen


	•	Im Issues-Tab sollte das Issue nun angezeigt werden. Jedes Issue hat eine Nummer (#1)
Nummer
Nummer

	•	Das Issue ist auch im Project-Board sichtbar. Setze das Issue in den Zustand «Ready» und plane es Für den ersten Sprint.


	•	Nun sollte das Issue im SCRUM Board in der Spalte «Ready» erscheinen.


	•	Um den anderen (fiktiven) Projektmitarbeitenden zu signalisieren, dass du dich diesem Issue annimmst, schiebe das Issue in die Spalte «In progress».

5. Dokumentation beginnen

	•	Wir erstellen zu Übungszwecken einen Branch mit dem Namen «create-uc-diagram». Klicke in VS Code auf den Main-Branch unten links

Gibt den Namen ein und wähle «Create new branch..»

Unten links siehst du nun, dass du dich im neuen Branch befindest

Publishe anschliessend den Branch ins Repo

und prüfe im GitHub Repo, ob der neue Branch angezeigt wird.



	•	Zurück im VS Code: Füge dem Projekt auf der obersten Ebene die Datei README.md hinzu (gleicher Ordner wie pom.xml).


Ergänze diese mit dem folgenden Text:
# Freelancer4u
Freelancer4u ist ein vereinfachtes Job-Portal für Freelancer aus dem Bereich Softwareentwicklung.
Es werden zwei Rollen unterschieden:
- **Admin**: Kann Companies und Jobs verwalten.
- **User**: Kann Jobs suchen, übernehmen und abschliessen.

Prüfe mit der Preview-Funktion, ob die Formatierung stimmt:


	•	Diese Änderungen übermitteln wir nun ins Repo: Stage die Änderungen



Gib einen Kommentar ein und führe ein Commit & Push aus. Wichtig: der Kommentar ist Pflicht!


	•	Prüfe im Repo, ob diese Änderungen angekommen sind. Im main-Branch sollte sich nichts geändert haben. Wenn du aber auf den «create-uc-diagram» Branch wechselst, sollte das README angezeigt werden.



	•	Nun wollen wir auch noch das Use-Case Diagramm erstellen. Lege auf der obersten Ebene einen neuen Ordner mit dem Namen «doc» an und erstelle darin die Datei
«uc-diagram.drawio.svg». Es ist wichtig, dass du die Endung «.drawio.svg» wählst.



	•	Zeichne nun mit der drawio-Extension das folgende Diagramm:


Binde das Diagramm in das Readme unterhalb der Rollenbeschreibung ein. Prüfe im Preview, ob das Einbinden funktioniert.




	•	Stage die Änderungen. Du kannst entweder jede Datei einzeln stagen oder alle geänderten Dateien auf einmal:


	•	Jetzt wichtig: beim Committen wollen wir angeben, dass mit dem Commit das zugehörige Issue geschlossen werden kann. Dazu verwenden wir in der Commit-Message das Wort «closes» zusammen mit der Nummer des Issues (#1). Committe und Pushe das Diagramm und die Änderungen am Readme mit folgender Message:

 Added use case diagram. Closes #1



	•	Das Use Case Diagramm erscheint nun im Repo. Wenn du aber im Scrum-Board nachschaust, kannst du feststellen, dass das Issue immer noch im Zustand «In progress» ist. Der Grund dafür ist, dass sich die Änderungen noch nicht im main-Branch befinden. Es gibt verschiedene Möglichkeiten zum Mergen. Diesmal verwenden wir Git Graph. Wechsle als erstes zurück in den main-Branch: Klicke dazu unten rechts auf den aktuellen Branch

und wähle anschliessend den main-branch

	•	Nun sollte unten links wieder «main» stehen. Öffne nun den Git Graph

Mache einen rechts-Klick auf den letzten Commit und wähle «Merge into current branch..»

Bestätige den Merge mit den folgenden Einstellungen

Nun wird auch im Graph der Merge dargestellt

Der Merge befindet sich aktuell erst im lokalen Repo. Committe zum Schluss die Änderungen ins Remote Repo. Bestätig, dass du mit pull und push einverstanden bist.


	•	Prüfe, ob im SCRUM Board das Issue nun in der Spalte «Done» erscheint und ob das Readme nun auch im main-Branch richtig angezeigt wird.




	•	Gibt die URL deines Repos auf Moodle ab. Well done 😊
