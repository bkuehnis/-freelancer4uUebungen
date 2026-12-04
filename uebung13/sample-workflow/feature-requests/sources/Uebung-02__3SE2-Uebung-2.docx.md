# 3SE2-Uebung-2

[Originaldatei](../../doc/Uebung-02/3SE2-Uebung-2.docx)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

3SE2 – Übung 2
Themen: Mongo-DB Anbindung, Controller, Repository und Model, lombok, Optionals.
In dieser Übung machen wir weiter mit dem Freelancer-Jobportal. Wir wollen den Backend-Teil von der Entität «Company» umsetzen. Du kannst im bestehenden Projekt weiterarbeiten.
Verknüpfung zur MongoDB herstellen

	•	Öffne pom.xml und ergänze die Dependency für MongoDB:
    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-mongodb</artifactId>
        </dependency>

        <dependency>
            <...>

Danach das POM-File speichern und das Projekt synchronisieren lassen.
	•	Damit haben wir die nötigen Dependencies geladen. Als nächstes müssen wir die Verbindung zur MongoDB konfigurieren. Dazu benötigst du ein MongoDB-Cluster auf Atlas und die Compass-Applikation. Das hast du alles im Modul «Data Management» schon eingerichtet. Falls nötig ist im Dokument «MongoDB Setup» beschrieben, wie du dir ein MongoDB-Cluster einrichten kannst und wie Compass installiert und mit MongoDB verbunden werden kann.

	•	Erstelle mit Compass eine neue Datenbank mit dem Namen «Freelancer». Wähle für die erste Collection den Namen «Test».




	•	Öffne die Datei application.properties.


Füge die beiden folgenden mongodb Konfigurationen hinzu.
spring.application.name=freelancer4u
spring.mongodb.uri=${MONGODB_URI}
spring.mongodb.database=Freelancer

Hier legen wir fest, wie die verwendete DB heisst (Freelancer) und aus welcher Umgebungsvariable der Connection-String gelesen werden kann (MONGODB_URI).
	•	Logge dich unter https://account.mongodb.com/account/login ein und kopiere den Connection-String wie unten gezeigt.



Connection-String kopieren
Connection-String kopieren
	•	Der Connection-String enthält das Passwort für den DB-Zugriff. Dieses wollen wir nicht auf GitHub speichern sondern beim Aufstarten der Applikation aus einer Umgebungsvariable lesen.  Umgebungsvariablen werden beim Deployment konfiguriert (z.B. in der Azure Umgebung). Für die Entwicklungsumgebung können Umgebungsvariablen in der Datei «.env» konfiguriert werden. Erstelle diese Datei auf der obersten Ebene des Projekt. Stelle sicher, dass die Datei mit einem Punkt beginnt.





	•	Ergänze die Datei wie unten gezeigt. Verwende im gelb markierten Bereich den kopierten Connection-String. Ersetze <db_password> und <dp_username> im Connection-String mit Name und Passwort, welches du für den Admin-DB-User angegeben hast.
MONGODB_URI="mongodb+srv://..."

Achtung: das ist nicht der Login für Atlas, sondern der dort für den DB-Zugriff definierte Login. Du findest die DB-User unter «Database & Network Access». Der gesuchte User hat die Rolle «atlasAdmin@admin».


	•	Diese Datei soll niemals auf GitHub committet werden. Ergänze deshalb .gitignore mit .env.
### VS Code ###
.vscode/
.env

Wichtig: Prüfe, ob die .env Datei wirklich nicht mehr im Source-Control angezeigt wird:
.env darf hier NICHT erscheinen!
.env darf hier NICHT erscheinen!

	•	Für die Klassen wollen wir lombok verwenden. Öffne die Command Palette und führe den Befehl «Maven: Add a dependency..» aus. Suche nach «lombok» und wähle folgende Variante (manchmal braucht es ein paar Versuche bis es klappt):

Aktiviere im POM-File zudem die Verarbeitung der Annotationen mit folgender Ergänzung:
    <properties>
        <java.version>25</java.version>
        <maven.compiler.proc>full</maven.compiler.proc>
    </properties>

Speichere das POM-File und synchronisiere den classpath.
	•	Füge dem Projekt den Ordner «controller» und die Klasse «MongoTestController.java» hinzu. Achte darauf, dass der Ordner am richtigen Ort ist.


	•	Überschreibe die Klasse mit folgendem Inhalt.
package ch.zhaw.freelancer4u.controller;

import org.springframework.data.mongodb.core.MongoTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import com.mongodb.BasicDBObjectBuilder;
import com.mongodb.DBObject;
import lombok.RequiredArgsConstructor;

@RestController
@RequiredArgsConstructor
public class MongoTestController {
    private final MongoTemplate mongoTemplate;

    @GetMapping("/testmongodb")
    public ResponseEntity<String> testMongoDb() {
        String failure;
        try {
            // create test document
            Long time = System.currentTimeMillis();
            DBObject objectToSave = BasicDBObjectBuilder.start().add("time", time).get();
            // store test document
            DBObject saved = mongoTemplate.save(objectToSave, "Test");
            // retrive and verify test document
            DBObject read = mongoTemplate.findById(saved.get("_id"),DBObject.class,"Test");
            if (read != null && read.get("time").toString().equals(time.toString())) {
                return new ResponseEntity<>("Connection ok", HttpStatus.OK);
            } else {
                failure = "Retrived document does not match";
            }
        } catch (Exception e) {
            failure = e.toString();
        }
        return new ResponseEntity<>("Failed: "+failure, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
	•	Stoppe und Starte die Applikation neu (bei Änderungen der Umgebungsvariablen funktioniert der automatisch Restart nicht. Über dem MongoTestController kannst du jederzeit prüfen, ob die Verbindung zur MongoDB funktioniert. Beim Aufrufen von http://localhost:8080/testmongodb solltest du folgende Ausgabe erhalten:

Bei jedem Aufruf des Endpoints wir in der MongoDB ein neues Dokument mit der aktuellen Systemzeit erzeugt. Prüfe, ob das Dokument gespeichert wurde.
Refresh
Refresh

	•	Committe alle Änderungen auf GitHub (Stage -> Commit & Push). Vergiss nicht einen Kommentar einzutragen. Prüfe, ob die Änderungen auf GitHub angekommen sind.

Fachliches Datenmodell für die Freelancer-App
Die folgende Abbildung definiert die fachlichen Anforderungen an das Datenmodell der Freelancer-App. Dieses werden wir in den nächsten Übungen schrittweise umsetzen.

Sprint 2 planen
Diese Woche soll die Entität «Company» mit den zugehörigen Endpoints realisiert werden. Wir starten mit dem Erfassen der zugehörigen Issues:
	•	Erstelle im Projekt «Freelancer4u SCRUM Planning» ein Issue mit dem Title «API endpoint add company». Die folgende Tabelle enthält die Anforderungen an den Endpoint.
POST
/api/company
Fügt eine neue Firma hinzu
Request Body
{
  "name": "…",
  "email": "…"
}
Response Status
CREATED
Firma gespeichert

INTERNAL_SERVER_ERROR
Speichern fehlgeschlagen
Response Body
{
  "id": "….",
  "name": "…",
  "email": "…"
}

Die Beschreibung des Issues soll die Anforderungen aus der Tabelle enthalten und beschreiben, wie die Anforderung geprüft werden kann. Auf der nächsten Seite ist eine mögliche Lösung abgebildet (zum Kopieren).



Verwende das vorhandene Lable «enhancement», und das neu erstellte Label «backend». Weise das Issue dir zu und wähle unter Projects das zugehörige Projekt.

**Requirements**
Add the endpoint to add new companies.
| Item| Description|
| :----- | :----- |
| Method | `POST` |
| URL | `/api/company` |
| Request body | `{"name": "...", "email": "..."}` |
| Response status | `CREATED`: company added<br/> `INTERNAL_SERVER_ERROR`: adding failed |
| Response body| `{"id": ".", "name": "...", "email": "..."}` |

**Test**
- [ ] POST request with valid request body returns `CREATED` and a response body with id. Company is stored in DB.
- [ ] POST request with invalid request body returns `INTERNAL_SERVER_ERROR` and an empty response body. No modification in DB.

	•	Erstelle zwei zusätzliche Issues für die folgenden Endpoints. Verwende für beide Issues die Label «enhancement» und «backend» und weise sie dir und dem Projekt zu.
GET
/api/company
Gibt die Liste aller Firmen zurück
Responses
OK
[
    {
        "id": "6344ef34efc7c92e1ad8412",
        "name": "ENCOM",
        "email": "contact@encom.com"
    },{…}
]
Bemerkung
Sind keine Firmen vorhanden, wird OK und ein leeres Array zurückgegeben.

GET
/api/company/{id}
Gibt die Firma mit der angegebenen ID zurück
Responses
OK
{
    "id": "6344e458927b2b7d84923680",
    "name": "ENCOM",
    "email": "contact@encom.com"
}

NOT_FOUND
Company nicht gefunden

	•	Setze alle Issues auf Ready und plane sie für «Sprint 2».  Prüfe unter «Current iteration» ob die Issues korrekt im SCRUM-Board erscheinen. Bemerkung: Falls du die Übung vorzeitig lösts, sind die Issues in «Next Iteration»

Issue #2 implementieren

	•	Schiebe das Issue #2 (API endpoint add company) im Project-Board in die «In Progress» Spalte.

	•	Erstelle einen Branch mit dem namen «add-company». Publishe den neuen Branch.

	•	Für die Company benötigen wir zwei Datenklasse. Die Klasse CompanyCreateDTO definiert die Struktur der Daten, die zum Erstellen einer neuen Firma benötigt werden. Die Klasse Company enthält dagegen alle Daten, die in der Datenbank gespeichert werden sollen. Diese wird auch als DAO bezeichnet. Erstelle den Ordner «model» und füge die beiden folgenden Klassen hinzu:


	•	Gemäss dem Datenmodell von Seite 6 hat jede Company die Attribute name und email. Wir erstellen die folgende DTO Klasse um Companies zu erstellen. Da das DTO direkt über den Endpoint entgegengenommen wird, genügt ein parameterloser Konstruktor:
package ch.zhaw.freelancer4u.model;

import lombok.Getter;
import lombok.NoArgsConstructor;

@NoArgsConstructor
@Getter
public class CompanyCreateDTO {
    private String name;
    private String email;
}



	•	Die DAO Klasse für Company enthält zusätzlich die id. Weil wir diese Klasse mit den Daten aus dem DTO instanziieren wollen, braucht es einen Konstruktor, über den das E-Mail und der Name gesetzt werden können. Mit @NonNull und dem @RequiredArgsConstructor kann ein solcher erstellt werden. Durch die Annotation @Document("company") wird das Objekt der MongoDB-Collection «company» zugeordnet. Diese wird beim ersten Schreibzugriff automatisch erstellt.
package ch.zhaw.freelancer4u.model;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

import lombok.NonNull;
import lombok.RequiredArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;

@NoArgsConstructor
@RequiredArgsConstructor
@Getter
@Document("company")
public class Company {
    @Id
    private String id;
    @NonNull
    private String name;
    @NonNull
    private String email;
}

	•	Erstelle als nächstes das Repository. Beachte den Ordner:





	•	Ergänze die Klasse wie unten gezeigt. Durch das Erben von MongoRepository erhalten wir alle Basis-Methoden, um auf die Collection zuzugreifen.
package ch.zhaw.freelancer4u.repository;

import org.springframework.data.mongodb.repository.MongoRepository;
import ch.zhaw.freelancer4u.model.Company;

public interface CompanyRepository extends MongoRepository<Company,String>{
}

	•	Nun fehlt noch der Controller mit den Endpoints. Füge die Datei CompanyController.java im Ordner controller hinzu.





	•	Der folgende Programmcode enthält einen ersten Endpoint für Post-Requests. Mit der Annotation @RequestMapping kann ein gemeinsamer Pfad angegeben werden. Alle Endpoints in diesem Controller beginnen mit /api/company. Da dies dem vollständigen Pfad des Post-Endpoints entspricht, braucht es beim PostMapping keinen Pfad. Die Daten treffen im CompanyCreateDTO-Format ein. Mit diesen Angaben wird ein Company Objekt instanziiert und in die Datenbank geschrieben. Die Abhängigkeit zum CompanyRepository wird per Constructor-Injection aufgelöst.
package ch.zhaw.freelancer4u.controller;

import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.RequestMapping;

import ch.zhaw.freelancer4u.model.Company;
import ch.zhaw.freelancer4u.model.CompanyCreateDTO;
import ch.zhaw.freelancer4u.repository.CompanyRepository;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/company")
@RequiredArgsConstructor
public class CompanyController {
    private final CompanyRepository companyRepository;

    @PostMapping
    public ResponseEntity<Company> createCompany(
        @RequestBody CompanyCreateDTO fDTO) {
        Company fDAO = new Company(fDTO.getName(), fDTO.getEmail());
        Company f = companyRepository.save(fDAO);
        return new ResponseEntity<>(f, HttpStatus.CREATED);
    }
}

	•	Um den Endpoint zu testen, benötigen wir Postman. Falls du Postman noch nicht hast, installiere diesen. Teste den Post-Request wie unten gezeigt.
	•	Prüfe mit Compass, ob die Colletion erstellt und ob das Company-Dokument korrekt gespeichert wurde. Du musst bei der DB einen refresh machen, damit die neue Collection angezeigt wird.



	•	Teste das Verhalten für einen ungültigen Request Body (INTERNAL_SERVER_ERROR)

	•	Committe die Änderungen mit der Message «Implemented post endpoint for company. Closes #2.». Da wir uns in einem Branch befinden, wird sich das Schliessen des Issues noch nicht auf das SCRUM-Board auswirken. Wir werden erst zum Schluss der Übung alle Änderungen rund um «Company» in den main-Branch mergen.



Issue #3 implementieren
	•	Schiebe das Issue #3 (API endpoint read all companies) im Project-Board in die «In Progress» Spalte.

	•	Implementiere das Issue gemäss den Anforderungen. Verwende die Methode findAll aus dem Repository und eine ResponseEntity als Rückgabewert.

	•	Teste auch diesen Endpoint mit Postman. Es ist sinnvoll, wenn du alle Request zum Freelancer in einer Collection gruppierst und in Ordner unterteilst.


	•	Wenn alles funktioniert, committe deine Änderungen schliesse das Issue mit der passenden Commit Message
Issue #4 implementieren
	•	Schiebe das Issue #4 (API endpoint read company by id) im Project-Board in die «In Progress» Spalte.

	•	Implementiere das Issue gemäss den Anforderungen. Du benötigst eine PathVariable um die id in der URL zu erhalten. Verwende die von MongoRepository geerbte Methode findById zum Auslesen der Company. Diese Methode gibt ein Optional zurück. Achte darauf, dass du die richtige Library (java.util.Optional und nicht die von Apache). Falls die Company gefunden wurde, musst du diese aus dem Optional extrahieren und zurückgeben. Falls nicht, musst du eine Response mit dem Status-Code NOT_FOUND zurückgeben.

	•	Prüfe mit Postman, ob bei einer gültigen ID das Objekt und bei einer ungültigen ID der Status-Code NOT_FOUND zurückkommt. Committe die Änderung und schliesse das Issue mit der passenden Commit Message.

	•	Merge alle Änderungen aus dem Branch «add-company» in den main-Branch. Prüfe, ob sich nun alle drei Issues im Zustand «Done» befinden.

	•	Gib zum Schluss die URL deines Repos erneut auf Moodle ab. Great Job 😊!
