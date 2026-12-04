# 3SE2-Uebung-10

[Originaldatei](../../doc/3SE2-Uebung-10.pdf)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

3SE2 – UÜ bung 10
Themen: Code Coverage und Badges, Deployment mit Azure App Service
In dieser Übung aktivieren Sie die Test Coverage Messung (Teil 1). Danach deployen Sie die Freelancer-App
auf Azure (Teil 2). Ziel ist ein automatisiertes Deployment, d.h. nach jedem Commit und Push (sofern
entsprechend konfiguriert) wird die App gebaut, getestet (mittels der bestehenden CI-Action) und
anschliessend deployed (mit der neuen Deploy-Action dieser Übung).
Statt mit der Freelancer App können Sie auch mit Ihrer eigenen App arbeiten. Bei Schwierigkeiten
empfehlen wir jedoch, das Vorgehen zuerst mit der Freelancer App zu testen.
Abgaben: URL des privaten, an die Dozierenden freigegebenen GitHub-Repositories.
Bei dieser Übung muss zusätzlich zum Repository der Code Coverage-Report auf Moodle
abgegeben werden. Dazu im Finder/Explorer den Ordner target\site des Projekts öffnen, aus dem
darin enthaltenen Ordner jacoco ein Zip-File erstellen und die Datei jacoco.zip auf Moodle
abgeben.
Die URL der deployten Applikation muss nicht separat abgegeben werden, da das Deployment-Log
auf dem Repository ersichtlich ist (im Tab Actions). Nach erfolgreichem Deploy muss die
freelancer4u-App nicht mehr online zur Verfügung stehen, die vorhandene F1 App auf Azure kann
dann für das eigene Projekt verwendet werden.
Teil 1: Code Coverage
a) Ergänzen Sie das pom.xml mit den Anweisungen zum Messen der Code Coverage (im Bereich build
– plugins, nicht bei dependencies):
<plugin>
<groupId>org.jacoco</groupId>
<artifactId>jacoco-maven-plugin</artifactId>
<version>0.8.15</version>
<executions>
<execution>
<id>default-prepare-agent</id>
<goals>
<goal>prepare-agent</goal>
</goals>
</execution>
<execution>
<id>report</id>
<phase>prepare-package</phase>
<goals>
<goal>report</goal>
</goals>
</execution>
</executions>
</plugin>
Maven muss ebenfalls die Umgebungsvariablen wie MONGODB_URI und AUTH0_DOMAIN
kennen. Damit Sie diese nicht jedesmal manuell setzen müssen, ergänzen/erstellen Sie die
Datei .vscode/settings.json (Achtung: für macOS verwenden Sie terminal.integrated.env.osx,
zudem darf das settings.json mit den Zugangsdaten niemals in das GitHub-Repo gelangen – prüfen
Sie .gitignore):
{
"java.test.config": [
{
"name": "TestConfig",
"env": {
"MONGODB_URI": "***",
"MONGODB_DATABASE": "Freelancer_Test_Local",
"AUTH0_DOMAIN": "***"
}
}
],
"java.test.defaultConfig": "TestConfig",
"java.configuration.updateBuildConfiguration": "interactive",
"terminal.integrated.env.windows": {
"MONGODB_URI": "***",
"MONGODB_DATABASE": "Freelancer_Test_Local",
"AUTH0_DOMAIN": "***"
}
}
Führen Sie den Befehl mvnw verify (allenfalls ./mvnw verify) aus (in einem neuen VS-Code Terminal
im Projektverzeichnis oder in der Maven Sicht):
Prüfen Sie die Erstellung der JaCoCo Reports in target\site\jacoco. Öffnen Sie die index.html im
Browser und analysieren Sie das Resultat:
b) Nachdem der Report nun erstellt wird, ersetzen Sie die vorhandene CI-Action durch die YML-Datei
auf Moodle (alternativ kann auch eine zweite Action erstellt werden).
c) Damit werden die Tests ausgeführt, die JaCoCo-Reports erstellt und anschliessend die
Badges auf einem eigenen Branch erzeugt. Folgen Sie danach den Anweisungen aus der
Vorlesung, um die Badges auf der Startseite des GitHub-Repo anzuzeigen:
d) Die Modell-Klassen enthalten nun aber von Lombok generierten Code, welche auch hinzugezählt
wird. Dies muss korrigiert werden, damit die Auswertung sinnvoll ist.
Erstellen Sie dazu unter src/main/java die Datei lombok.config mit dem Inhalt
lombok.addLombokGeneratedAnnotation=true:
Damit wird Lombok angewiesen, den erstellten Code zu annotieren. JaCoCo kann diese
Annotationen erkennen und den generierten Code von der Auswertung ausschliessen.
Teil 2: Deployment
e) Ihr Telefon klingelt und der Frontend-Entwickler fragt nach dem Deployment der REST-Services.
Um ihn ruhig zu stellen, unterbrechen Sie das Schreiben der Tests und beginnen mit dem
Deployment.
Sofern Sie noch über kein «Azure für Bildungseinrichtungen» oder «Azure für
Bildungseinrichtungen: Starter» verfügen: Melden Sie sich mit Ihrem ZHAW-Konto bei Azure für
Bildungseinrichtungen ein und aktivieren Sie das kostenlose Angebot:
https://azure.microsoft.com/de-de/offers/ms-azr-0144p/ oder https://azure.microsoft.com/de-
de/free/students/
Hinweis: Wenn das Abonnement nicht angezeigt wird, so setzen Sie den
Standardabonnementfilter unter https://portal.azure.com/#settings/directory
f) Backend: Nun muss unter https://portal.azure.com ein neuer App Service erstellt werden:
Beachten Sie folgende wichtige Details:
• Korrektes Abonnement auswählen
• Ressourcengruppe: Neues Element erstellen, um eine neue Ressourcengruppe zu erstellen
• Instanzendetails – Name: Wählen Sie einen verfügbaren Namen (Vorschlag: zhaw-exercise-
[Ihr ZHAW-Kürzel] oder die Option «eindeutigen Standardhostnamen»), dann Container,
Linux und Switzerland North wählen
• Linux-Plan: Wählen Sie Erstellen, um den Plan zu benennen
• Tarifplan: Unbedingt F1 (Free) wählen!
• Warten Sie bis im Portal die Erstellung angezeigt wird: «Bereitstellung erfolgreich»
• Nur bei wiederholten Versuchen: Löschen Sie unbedingt vorher alle erstellten Elemente im
Azure Portal und warten Sie deren Entfernung ab. Sie können die Ressourcengruppe «se2-
freelancer» löschen, um alles darin zu entfernen.
Den App-Service erstellen Sie mit den Buttons «Überprüfen + erstellen» und danach «Erstellen».
g) Zugriff: Erlauben Sie den Zugriff auf die App mittels Ihrer Standard-Authentifizierung. Dazu
öffnen Sie unter
https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Web%2
Fsites ihren App Service (sobald dieser fertig erstellt wurde) und wählen Konfiguration >
Anmeldeinformationen für die SCM-Standardauthentifizierungsveröffentlichung: Checkbox
aktivieren. Anwenden nicht vergessen!
h) Analog für das Frontend: Erstellen Sie analog eine zweite Web-App für das Frontend:
• gleiche Ressourcengruppe wiederverwenden, gleichen F1-Plan wiederverwenden, gleiche
Region wie Backend App Service
• Name beispielsweise: se2-freelancer-frontend
• Zugriff mittels Standard-Authentifizierung ebenfalls erlauben
• trustedOrigin: SvelteKit prüft bei POST-Anfragen die Herkunft (CSRF-Schutz). Damit
Formularanfragen hinter dem Azure-Reverse-Proxy nicht fälschlicherweise blockiert
werden, werden vertrauenswürdige Origins in vite.config.js explizit zugelassen:
export default defineConfig({
plugins: [
sveltekit({
csrf: {
trustedOrigins: [
'http://localhost:3000',
'http://localhost:5173',
...(process.env.ORIGIN ? [process.env.ORIGIN] : [])
]
},
i) GitHub Zugriff: Erstellen Sie ein PAT (Personal Access Token «classic») für GitHub unter
der URL https://github.com/settings/tokens. Erteilen Sie die Rechte «repo» und
«read:packages». Danach wird Ihnen das PAT einmalig angezeigt, um es zu kopieren.
j) Azure Umgebungsvariablen: Öffnen Sie im Azure-Portal beide App Services unter der URL
https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Web%2
Fsites. Hinterlegen Sie alle Umgebungsvariablen (siehe Screenshots) mit den passenden Werten
unter Einstellungen > Umgebungsvariablen im Azure Portal und vergessen Sie nicht die
Änderungen zu speichern und anzuwenden (Button am unteren Rand)!
• das PAT (als DOCKER_REGISTRY_SERVER_PASSWORD)
• den GitHub-Benutzernamen (als DOCKER_REGISTRY_SERVER_USERNAME)
• die Mongo-DB Zugangsdaten (als MONGODB_URI)
• die Auth0 Werte
• die Backend Base URL (als API_BASE_URL)
• den Frontend Origin (als ORIGIN)
Frontend
Backend
k) Azure Zugriff: Laden Sie beide Azure Publish Profiles im Azure Portal. Dazu öffnen Sie
unter
https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Web%2
Fsites ihren App Service und wählen den (allenfalls unter … verborgenen) Menüpunkt:
Veröffentlichungsprofil herunterladen.
l) GitHub Secrets: Hinterlegen Sie die benötigten Parameter als GitHub Secrets im GitHub
Repository. Wählen Sie dazu die (angepasste) URL
https://github.com/<BENUTZER>/<REPO>/settings/secrets/actions und erstellen Sie beispielsweise
ein neues Repository-Secret AZURE_WEBAPP_PUBLISH_PROFILE mit dem Inhalt des
Veröffentlichungsprofils:
Frontend
Backend
m) Laden Sie die Dockerfiles und GitHub-Actions für Frontend und Backend und integrieren Sie diese
in Ihr Projekt. Es sind keine Anpassungen an diesen Dateien notwendig.
n) Damit Auth0 auch mit dem Deployment funktioniert, müssen Sie unter Auth0 > Applications >
Freelancer4u (die erstellte Auth0-App) > Settings die localhost-URLs mit den Azure-Frontend-URLs
ergänzt werden (Trennung der zwei URLs mit Komma oder neuer Zeile):
• Allowed Callback URLs
• Allowed Logout URLs
• Allowed Web Origins
• Allowed Origins (CORS)
Die localhost-URLs sollten nicht entfernt werden, da diese weiterhin für die Entwicklung auf dem
lokalen Rechner benötigt werden.
o) Anschliessend committen Sie die Dockerfiles und die Actions. Dadurch wird auf GitHub die
Action gestartet (sofern entsprechend konfiguriert) und auf Azure deployed.
Wenn alles richtig konfiguriert ist, sollte die App bei jedem gewünschten Commit (gemäss
Konfiguration) neu gebaut, alle Tests ausgeführt und deployed werden. Bei erfolgreichem
Deployment (kann mehrere Minuten dauern) erscheint das Frontend unter der entsprechenden
Adresse.
Hinweise:
• Bei Fehlern oder zum Verfolgen des Fortschritts konsultieren Sie im Azure Portal den
Protokollstream (Fehler beim Starten von Backend bzw. Frontend) sowie Bereitstellung >
Bereitstellungscenter > Protokolle (Fehler beim Deployment).
• Ebenfalls hilfreich sind die Logs auf GitHub sowie die Developer Tools im Browser.
• Bei Meldungen wie «Quota Exceeded» empfiehlt es sich, ca. 15min zu warten und danach
die Frontend-/Backend-Deployments einzeln und mit Abstand zu starten
