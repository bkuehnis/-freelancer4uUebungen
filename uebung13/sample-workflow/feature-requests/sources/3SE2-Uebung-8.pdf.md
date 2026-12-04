# 3SE2-Uebung-8

[Originaldatei](../../doc/3SE2-Uebung-8.pdf)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

3SE2 – UÜ bung 8
Themen: JUnit Exception Testing und Mockito, Service Testing und CI mit GitHub Actions
In dieser Übung ergänzen Sie einige JUnit-Tests für die Freelancer-App (Teil 1). Danach werden
Services Tests erstellt (Teil 2). Als letzter Teil werden die Tests automatisiert bei jedem Push auf
GitHub ausgeführt (Teil 3).
Folgendes Artefakt muss auf Moodle abgegeben werden:
URL des privaten, an die Dozierenden freigegebenen GitHub-Repositories. Das Repository enthält
die erstellten Java-Klassen.
Teil 1: JUnit Exception Testing & Mockito
a) Leider hat ein Arbeitskollege aus dem Backoffice einen PercentageVoucher mit 100% Rabatt
erstellt, worauf alle Jobs kostenlos waren. Sie erhalten die Anforderung, den
PercentageVoucher wie folgt zu ergänzen:
• Der Prozentsatz darf nicht grösser als 50 sein. Werfen Sie andernfalls im Code eine
RuntimeException mit der Fehlermeldung «Error: Discount value must less or equal
50.»
• Der Prozentsatz darf nicht kleiner oder gleich 0 sein. Werfen Sie andernfalls im Code
eine RuntimeException mit der Fehlermeldung «Error: Discount value must be
greater zero.»
b) Schreiben Sie anschliessend Testfälle (mit Werten für kleiner 0, 0 und grösser 50) für den
PercentageVoucherTest. Testen Sie jeweils das Werfen einer RuntimeException sowie den
Inhalt der Error Message.
c) Mit Mockito können wir den Testfall «Testen Sie auch eine Job-Liste mit zwei Jobs mit
Earnings 42.0 und 77.0» aus der letzten Übung nun ohne Verwendung des Job-Konstruktors
schreiben. Damit werden die Abhängigkeiten reduziert und die Isolierung wird verbessert.
Schreiben Sie einen zusätzlichen Testfall und verwenden Sie die Mockito-Methoden mock,
when und thenReturn um die zwei Testprodukte anzulegen.
Teil 2: Service Testing
d) In dieser Aufgabe soll ein Service-Test für die Klasse JobController realisiert werden. Aktuell
verfügt der Controller über einen Endpoint um einen Job zu erstellen sowie Endpoints um
alle Jobs auszulesen und zu löschen. Ergänzen Sie – falls nicht bereits vorhanden – den
Controller um zwei Endpoints um einzelne Jobs basierend auf der ID auszulesen (GET) und
zu löschen (DELETE). Das Löschen von Jobs soll nur durch User mir der Rolle «Admin»
vorgenommen werden können. Hier die Lösung für den GET-Endpoint:
@DeleteMapping("/job/{id}")
public ResponseEntity<String> deleteJobById(@PathVariable String id) {
if (!userService.userHasRole("admin")) {
return new ResponseEntity<>(HttpStatus.FORBIDDEN);
}
jobRepository.deleteById(id);
return ResponseEntity.status(HttpStatus.OK).body("DELETED");
}
e) Erstellen Sie unter src/test/java/ch/zhaw/freelancer4u/security die Java-Klasse
TestSecurityConfig, welche in der Grossklasse auf Teams zur Verfügung gestellt wurde. Diese
Klasse wird bei der Ausführung der Tests anstelle der Original-Klasse verwendet werden,
wenn sie die Testklasse mit @Import(TestSecurityConfig.class) annotieren.
f) Erstellen Sie unter .vscode (neben der Datei launch.json) die Datei settings.json, welche in
der Grossklasse auf Teams zur Verfügung gestellt wurde und passen Sie MONGODB_URI und
AUTH0_DOMAIN an, so dass die Service Tests diese Zugangsdaten nutzen können. Hinweis:
Für macOS ändern Sie terminal.integrated.env.windows auf terminal.integrated.env.osx
g) Erstellen Sie nun eine Testklasse für den JobController mit vier Tests, die in geordneter
Reihenfolge ablaufen sollen:
a. Der erste Test legt einen Job mittels POST auf den REST-Service /api/job an.
Verarbeiten Sie die Response des Tests und extrahieren Sie die ID des erstellten Jobs.
Speichern Sie diese ID in einem statischen Klassenattribut, so dass die folgenden
Tests darauf zugreifen können.
b. Der zweite Test liest den neu erstellten Job mittels GET auf /api/job/{id} aus, prüft
den Statuscode (OK) und prüft mittels MockMvcResultMatchers und jsonPath, ob der
Titel, die Description und die Company-ID korrekt sind.
c. Der dritte Test löscht den im ersten Test erstellten Job mittels DELETE Request auf
/api/job/{id} und prüft den Statuscode (OK).
d. Der vierte und letzte Test prüft mittels GET auf /api/job/{id}, ob der im ersten Test
erstellte Job nicht mehr vorhanden ist. Dazu prüft der Test den Statuscode (NOT
FOUND).
Tipps: Jobs können nur mit einer gültigen Company-ID angelegt werden. Binden Sie das
CompanyRepository per @Autowired ein und ergänzen Sie die Klasse JobControllerTest mit
der folgenden Hilfsfunktion:
private String getCompanyId() {
var companies = companyRepository.findAll();
if (companies.isEmpty()) {
Company company = new Company("Test","test@test.com");
return companyRepository.save(company).getId();
}
return companies.get(0).getId();
}
Verwenden Sie diese Methode, um beim Erstellen des Jobs eine gültige Company-ID zu
erhalten. Speicher Sie die ID in einer statischen Klassenvariable, um diese in den weiteren
Tests verenden zu können.
Beachten Sie, dass alle Endpoints des JobControllers durch den Login geschützt sind.
Importieren Sie deshalb mit @Import die TestSecurityConfig. Orientieren Sie sich am Beispiel
aus der Vorlesung.
Hinweis: In der Praxis werden verschiedene Datenbanken verwendet, so dass die Tests keine
«produktiven» Daten manipulieren.
Teil 3: CI
In dieser Teilaufgabe richten Sie Continuous Deployment (CI) ein, so dass die Tests nach jedem
Commit automatisch ausgeführt werden.
CI wird nicht durch VS Code, sondern durch Maven gestartet. Stellen Sie sicher, dass die Erzeugung
der Lombok-Klassen auch mit Maven funktioniert:
...
<properties>
<java.version>25</java.version>
</properties>
...
<maven.compiler.proc>full</maven.compiler.proc>
Fügen Sie nun die auf Moodle verfügbare GitHub-Action (ci.yml) zum Repository (Pfad
.github/workflows/ci.yml) hinzu. Bevor Sie die Datei committen und pushen, erfassen Sie die Werte
für die Secrets MONGODB_URI und AUTH0_DOMAIN auf GitHub:
Committen und pushen Sie nun die neue Datei. Öffnen Sie danach die Action auf GitHub
(https://github.com/<GitHub-User>/<Repo>/actions/workflows/ci.yml) und prüfen Sie die
erfolgreiche Ausführung. Wenn erfolgreich, ist CI eingerichtet:
