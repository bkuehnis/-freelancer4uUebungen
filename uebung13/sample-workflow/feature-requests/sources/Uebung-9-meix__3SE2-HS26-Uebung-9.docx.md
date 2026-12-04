# 3SE2-HS26-Uebung-9

[Originaldatei](../../doc/Uebung-9-meix/3SE2-HS26-Uebung-9.docx)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

3SE2 – Übung 9
Themen: Frontend Erweiterungen mit SvelteKit: Pagination, Berücksichtigung von User-Rollen, Jobzuweisung

Die Übung darf alternativ im Einzelprojekt umgesetzt werden.
Folgendes wird erwartet.
	•	Pagination wird verwendet, um Daten zu laden und anzuzeigen.
	•	Gewisse Teile des Frontends und zugehörige Endpoints im Backend können nur von einer bestimmten Rolle verwendet werden (falls noch nicht in der letzten Übung umgesetzt).

In dieser Übung erweiterst du das Projekt Freelancer4u um zusätzliche Möglichkeiten zur Datenverwaltung. Dies geschieht hauptsächlich im Frontend, aber auch im Backend sind einige Anpassungen notwendig.

Hinweis: Ein grosser Teil dieser Übung - die Erweiterung des SvelteKit-Frontends - besteht aus der Anwendung bereits bekannter Inhalte aus dem Modul Prototyping. Daher sind die Erklärungen zum Code recht kurzgehalten. Benutze die Unterlagen aus Prototyping und die Svelte-Dokumentation und -Tutorials (z.B. https://svelte.dev/tutorial/svelte/welcome-to-svelte) für Details.

Als Ausgangslage dient der letzte Stand des Freelancer4u-Projekts. Starte entweder mit deiner eigenen Lösung oder mit der Musterlösung von Übung 8 (siehe Moodle).

Denke daran, dass du wie bereits in der letzten Übung die .env-Dateien im Frontend und Backend anpassen musst, wenn du die Musterlösung verwendest:

(Details siehe frühere Übungen.)


	•

1. Pagination

	•	In einem ersten Schritt soll das Frontend angepasst werden, damit nicht alle Jobs angezeigt werden, sondern nur einzelne Pages. Die Tabelle soll (mit 20 Elementen pro Page) am Ende ungefähr so aussehen:


Dazu musst du sowohl im Frontend als auch im Backend Anpassungen vornehmen.

Wir beginnen mit dem Backend. Das Ziel ist es, den Endpoint /api/job so umzubauen, dass er zwei optionale Query-Parameter pageNumber und pageSize verarbeiten kann.


Beispiele
Request:
GET /api/job?pageNumber=1&pageSize=2

Response:
[
        {
            "id": "670e7654a3dc598f8398db15",
            "description": "Build a RESTful API for a blog application",
            "jobType": "REVIEW",
            "earnings": 788.5,
            "jobState": "NEW",
            "companyId": "28",
            "freelancerId": null
        },
        {
            "id": "670e7654a3dc598f8398db22",
            "description": "Write unit tests for a shopping cart functionality",
            "jobType": "IMPLEMENT",
            "earnings": 960.6,
            "jobState": "NEW",
            "companyId": "38",
            "freelancerId": null
        }
]

Request:
GET /api/job?pageNumber=2&pageSize=2

Response:
[
        {
            "id": "670e7654a3dc598f8398db06",
            "description": "Design a database schema for an ...",
            "jobType": "REVIEW",
            "earnings": 305.5,
            "jobState": "NEW",
            "companyId": "96",
            "freelancerId": null
        },
        {
            "id": "670e7654a3dc598f8398db1a",
            "description": "Implement a sorting algorithm",
            "jobType": "REVIEW",
            "earnings": 423.3,
            "jobState": "NEW",
            "companyId": "18",
            "freelancerId": null
        }
]

Hinweis: Die oben aufgelisteten Responses zeigen nur die eigentlichen Jobs. Die Responses, wie wir sie in den folgenden Schritten implementieren, enthalten zusätzliche Metadaten (pageSize, pageNumber, totalElements usw.).

Zusätzlich benötigte import statements.
Zusätzlich benötigte import statements.
...
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Page;
...
public interface JobRepository extends MongoRepository<Job,String>{
    Page<Job> findByEarningsGreaterThan(Double earnings, Pageable pageable);
    Page<Job> findByJobType(JobType jobType, Pageable pageable);
    Page<Job> findByJobTypeAndEarningsGreaterThan(JobType jobType, Double earnings, Pageable pageable);
Deklariere die zusätzlich benötigten Query-Methoden.
Deklariere die zusätzlich benötigten Query-Methoden.
}

Details zu Pageable in Kombination mit MongoDB Queries findest du bei Interesse hier:
https://docs.spring.io/spring-data/mongodb/reference/repositories/query-methods-details.html#repositories.special-parameters
https://docs.spring.io/spring-data/mongodb/reference/repositories/query-methods-details.html#repositories.query-methods.query-creation

Return Value ist neu vom Typ Page
Return Value ist neu vom Typ Page
@GetMapping
public ResponseEntity<Page<Job>> getAllJobs(
Neue Query-Parameter für die PageNumber und PageSize
Neue Query-Parameter für die PageNumber und PageSize
        @RequestParam(required = false) JobType type,
        @RequestParam(required = false) Integer pageNumber,
        @RequestParam(required = false) Integer pageSize) {
Neu wird statt einer List eine Page erstellt und zurückgegeben.
Neu wird statt einer List eine Page erstellt und zurückgegeben.
    Page<Job> allJobs;

    if (min == null && type == null) {
        allJobs = jobRepository.findAll(PageRequest.of(pageNumber - 1, pageSize));
    } else {
        if (min != null && type != null) {
            allJobs = jobRepository.findByJobTypeAndEarningsGreaterThan(type, min,
                    PageRequest.of(pageNumber - 1, pageSize));
        } else if (min != null) {
            allJobs = jobRepository.findByEarningsGreaterThan(min,
                    PageRequest.of(pageNumber - 1, pageSize));
        } else {
            allJobs = jobRepository.findByJobType(type, PageRequest.of(pageNumber - 1,
                    pageSize));
Die jobRepository-Funktionsaufrufe müssen angepasst werden.
Die jobRepository-Funktionsaufrufe müssen angepasst werden.
    }

    return new ResponseEntity<>(allJobs, HttpStatus.OK);
}

Hinweise:
	•	Importiere org.springframework.data.domain.Page und org.springframework.data.domain.PageRequest per Quickfix.
	•	Erläuterungen zu diesem Code findest du in den Vorlesungsunterlagen.


Starte anschliessend die Spring Boot Anwendung neu und teste mit Postman, ob die Endpoints wie gewünscht funktionieren, zum Beispiel:
	•	http://localhost:8080/api/job?pageNumber=1&pageSize=2
Sollte die ersten zwei Jobs zurückgegen
	•	http://localhost:8080/api/job?pageNumber=2&pageSize=2
Sollte die Jobs 3 und 4 zurückgegeben.
	•	http://localhost:8080/api/job?min=139&pageNumber=1&pageSize=2
Sollte die ersten zwei Jobs mit earnings > 139 zurückgeben
	•	http://localhost:8080/api/job?type=TEST&pageNumber=1&pageSize=2
Sollte die ersten zwei Jobs vom Typ TEST zurückgeben.

Hinweis: Möglicherweise musst du die Werte für die Query-Parameter anpassen, damit sie mit den Daten in deiner Datenbank funktionieren.








Etwas unschön ist noch, dass der Server eine Fehlermeldung zurückgibt, wenn die Parameter pageNumber oder pageSize fehlen. Dies kannst du verbessern, indem du Default Values angibst:
@GetMapping("/job")
public ResponseEntity<Page<Job>> getAllJobs(
        @RequestParam(required = false) Double min,
        @RequestParam(required = false) JobType type,
        @RequestParam(required = false, defaultValue = "1") Integer pageNumber,
        @RequestParam(required = false, defaultValue = "4") Integer pageSize) {
Wenn pageNumber oder pageSize fehlen, sollen Standardwerte verwendet werden.
Wenn pageNumber oder pageSize fehlen, sollen Standardwerte verwendet werden.
    Page<Job> allJobs;
    ...

Hinweis: Du könntest auch alle Jobs zurückgeben, wenn der Parameter page nicht vorhanden ist. Dies könnte allerdings später zu Problemen führen, wenn du sehr viele Jobs in deiner Datenbank hast.

Teste auch dies mit Postman, z.B.:




	•	Der Backend-Teil ist erledigt, es folgt das Frontend, das jetzt leider nicht mehr funktioniert, weil sich das Format der Response geändert hat. Das Array mit den Jobs ist neu in der Property content gespeichert. (Nebst dem Content enthält eine Page-Response Metadaten wie beispielsweise Gesamtzahl der Elemente oder aktuelle Page.)


Du musst also im Frontend in src/routes/jobs/+page.server.js die load-Funktion anpassen, damit diese Property aus der Response gelesen wird:
export async function load({ locals }) {

    // ...

    try {
        // Could be done in parallel with Promise.all(...)
        const jobsResponse = await axios({
            method: "get",
            url: `${API_BASE_URL}/api/job`,
            headers: { Authorization: "Bearer " + jwt_token },
        })
Zugriff auf die Property content
Zugriff auf die Property content
        // ...

        return {
            jobs: jobsResponse.data.content,
            companies: companiesResponse.data
        };

    } catch (axiosError) {
        console.log('Error loading companies:', axiosError);
    }
}

Danach sollten in der Tabelle nur noch 4 Jobs angezeigt werden (weil der defaultValue für die pageSize = 4 ist):




	•	Jetzt, da die Pagination für die Liste der Jobs im Backend fertig implementiert ist, kann diese im Frontend verwendet werden. Dazu verwenden wir die entsprechende Bootstrap-Komponente: https://getbootstrap.com/docs/5.3/components/pagination/
Nach den folgenden Anpassungen wird die Liste der Jobs so angezeigt:



Wir müssen hier $derived(...) verwenden, sonst wird die Tabelle nicht korrekt aktualisiert.
Siehe auch https://svelte.dev/docs/svelte/$derived
Wir müssen hier $derived(...) verwenden, sonst wird die Tabelle nicht korrekt aktualisiert.
Siehe auch https://svelte.dev/docs/svelte/$derived

<script>
  import { enhance } from "$app/forms";

  let { data, form } = $props();
  let { user, isAuthenticated, companies, jobs, currentPage, nrOfPages } = $derived(data);

  const pageSize = 4; // change this value if you want more elements per page
</script>
In den Variablen currentPage, nrOfPages und pageSize merken wir uns, welche Page aktuell angezeigt wird, wie viele Pages es insgesamt gibt und wie viele Einträge standardmässig pro Page angezeigt werden sollen.
In den Variablen currentPage, nrOfPages und pageSize merken wir uns, welche Page aktuell angezeigt wird, wie viele Pages es insgesamt gibt und wie viele Einträge standardmässig pro Page angezeigt werden sollen.


Dann fügst du ganz am Ende der Datei src/routes/jobs/+page.svelte die Pagination von Bootstrap hinzu:

...

<h1>All Jobs</h1>
<table class="table">
  <thead>
    <tr>
      <th scope="col">Title</th>
      <th scope="col">Description</th>
      <th scope="col">Type</th>
      <th scope="col">Earnings</th>
      <th scope="col">State</th>
      <th scope="col">CompanyId</th>
    </tr>
In each-Blöcken kann man nur über Arrays iterieren. Wir wissen aber nur, wie viele Page-Links hinzugefügt werden sollen (nrOfPages).  Der Trick ist, erst ein Array mit nrOfPages Elementen zu erstellen. Diese Elemente sind leer und interessieren uns auch nicht, darum bezeichnen wir sie mit _. Aber wir können den Index i im each-Block verwenden, um beispielsweise die Pagination-Elemente zu beschriften.
In each-Blöcken kann man nur über Arrays iterieren. Wir wissen aber nur, wie viele Page-Links hinzugefügt werden sollen (nrOfPages).  Der Trick ist, erst ein Array mit nrOfPages Elementen zu erstellen. Diese Elemente sind leer und interessieren uns auch nicht, darum bezeichnen wir sie mit _. Aber wir können den Index i im each-Block verwenden, um beispielsweise die Pagination-Elemente zu beschriften.
  <tbody>
    {#each jobs as job}
      <tr>
        <td>{job.title}</td>
        <td>{job.description}</td>
        <td>{job.jobType}</td>
        <td>{job.earnings}</td>
        <td>{job.jobState}</td>
        <td>{job.companyId}</td>
      </tr>
    {/each}
  </tbody>
</table>

Pagination-Element wird blau (active) angezeigt, wenn die aktuelle Page mit dem index (+1) übereinstimmt.
Pagination-Element wird blau (active) angezeigt, wenn die aktuelle Page mit dem index (+1) übereinstimmt.
  <ul class="pagination">
    {#each Array(nrOfPages) as _, i}
      <li class="page-item">
        <a
          class="page-link"
          class:active={currentPage == i + 1}
          href="/jobs?pageNumber={i + 1}&pageSize={pageSize}"
          >{i + 1}
Bei Klick auf das Pagination-Element soll via URL-Aufruf die Page gewechselt werden
Bei Klick auf das Pagination-Element soll via URL-Aufruf die Page gewechselt werden
      </li>
    {/each}
  </ul>
</nav>

[Optional] Mit dieser CSS-Regel wird verhindert, dass die Pagination-Element einen Schatten bekommen, wenn auf sie geklickt wird.
[Optional] Mit dieser CSS-Regel wird verhindert, dass die Pagination-Element einen Schatten bekommen, wenn auf sie geklickt wird.
  .page-link:focus {
    box-shadow: none;
  }
</style>




Ausserdem muss die load-Funktion in src/routes/jobs/+page.server.js wie folgt angepasst werden:

export async function load({ url, locals }) {
Um URL-Parameter (z.B. pageNumber) auslesen zu können, muss hier ‘url’ ergänzt werden.
Um URL-Parameter (z.B. pageNumber) auslesen zu können, muss hier ‘url’ ergänzt werden.
    const jwt_token = locals.jwt_token;
    const user_info = locals.user;

    if (!jwt_token) {
        return {
            jobs: [],
Hier werden die Query-Parameter aus der Browser-URL ausgelesen. Anschliessend wird die Query für den Request ans Backend erstellt.
Hier werden die Query-Parameter aus der Browser-URL ausgelesen. Anschliessend wird die Query für den Request ans Backend erstellt.
        };
    }

    try {
        // Get URL parameters for pagination
        const currentPage = parseInt(url.searchParams.get('pageNumber') || '1');
        const pageSize = parseInt(url.searchParams.get('pageSize') || '4');

        // Build query string
        let query = `?pageSize=${pageSize}&pageNumber=${currentPage}`;

        // Could be done in parallel with Promise.all(...)
        const jobsResponse = await axios({
            method: "get",
            url: `${API_BASE_URL}/api/job` + query,
            headers: { Authorization: "Bearer " + jwt_token },
Komplette URL für den Request erstellen, z.B: http://localhost:8080/api/job?pageSize=5&pageNumber=1
Komplette URL für den Request erstellen, z.B: http://localhost:8080/api/job?pageSize=5&pageNumber=1

        var companiesResponse = null
        if (user_info.user_roles.includes('admin')) {
            companiesResponse = await axios({
                method: "get",
                url: `${API_BASE_URL}/api/company`,
                headers: { Authorization: "Bearer " + jwt_token },
            })
        } else {
            companiesResponse = { data: [] };
Nach jedem Request wird die Anzahl Pages aktualisiert. Das Backend schickt diese in der Property totalPages in der Response.
Nach jedem Request wird die Anzahl Pages aktualisiert. Das Backend schickt diese in der Property totalPages in der Response.

        return {
            jobs: jobsResponse.data.content,
            companies: companiesResponse.data,
            nrOfPages: jobsResponse.data.totalPages || 0,
            currentPage: currentPage,
        };

    } catch (axiosError) {
        console.log('Error loading companies:', axiosError);
    }
}

Teste anschliessend die Pagination. (Es werden die Jobs aus deiner eigenen Datenbank verwendet. Das heisst, du musst gegebenenfalls zuerst einige Jobs erfassen, damit diese auf mehrere Pages aufgeteilt werden.)


	•	Ergänze die Pagination auf der Companies-Page. Dazu kannst du einen grossen Teil des Codes aus src/routes/jobs/+page.svelte wiederverwenden. Kopiere die benötigten Teile und passe sie entsprechend an. Du musst du ausserdem im Backend den CompanyController anpassen, wie du es schon für den JobController gemacht hast.

2. Jobzuweisung

	•	Um einen Job zu übernehmen, gibt es bisher den Endpoint PUT /api/service/assignjob. Dieser erlaubt es einen Job einem beliebigen registrierten Freelancer zuzuordnen. Zukünftig sollen nur noch User mit der Rolle Admin diese machen können. Das gleiche gilt für den completeJob-Endpoint. Passe beide Endpoints in JobServiceController.java entsprechend an:
// ...

import ch.zhaw.freelancer4u.service.UserService;

@RestController
@RequestMapping("/api/service")
public class JobServiceController {
    private final JobService jobService;
    private final JobRepository jobRepository;
    private final UserService userService;

    @PutMapping("/assignjob")
    public ResponseEntity<Job> assignJob(@RequestBody JobStateChangeDTO changeS) {
        if (!userService.userHasRole("admin")) {
            return new ResponseEntity<>(HttpStatus.FORBIDDEN);
        }
        String freelancerId = changeS.getFreelancerId();
        String jobId = changeS.getJobId();
        Optional<Job> job = jobService.assignJob(jobId, freelancerId);
        if (job.isPresent()) {
            return new ResponseEntity<>(job.get(), HttpStatus.OK);
        }
        return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
    }

    @PutMapping("/completejob")
    public ResponseEntity<Job> completeJob(@RequestBody JobStateChangeDTO changeS) {
        if (!userService.userHasRole("admin")) {
            return new ResponseEntity<>(HttpStatus.FORBIDDEN);
        }
        String freelancerId = changeS.getFreelancerId();
        String jobId = changeS.getJobId();
        Optional<Job> job = jobService.completeJob(jobId, freelancerId);
        if (job.isPresent()) {
            return new ResponseEntity<>(job.get(), HttpStatus.OK);
        }
        return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
    }

// ...

}




	•	Für die Freelancer erstellen wir zwei neue Endpoints. Diese sollen es erlauben, Jobs sich selbst zuzuordnen respektive eigene Jobs abzuschliessen. Um dies zu gewährleisten, verwenden wir als Freelancer-ID das E-Mail aus dem JWT, das nicht gefälscht werden kann.  Dazu erstellen wir erst einen Service, um an die E-Mail-Adresse des angemeldeten Users zu gelangen, und erstellen dann den entsprechenden Endpoint.

Ergänze UserService.java im Ordner service:
// ...

@Service
public class UserService {

  public boolean userHasRole(String role) {
     Jwt jwt = (Jwt) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
     List<String> userRoles = jwt.getClaimAsStringList("user_roles");
     if (userRoles.contains(role)) {
        return true;
     }
     return false;
  }

  public String getEmail() {
     Jwt jwt = (Jwt) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
     return jwt.getClaimAsString("email");
  }

}

Ergänze dann JobServiceController.java mit dem folgenden Endpoint:
    @PutMapping("/me/assignjob")
    public ResponseEntity<Job> assignToMe(@RequestParam String jobId) {
        String userEmail = userService.getEmail();
        Optional<Job> job = jobService.assignJob(jobId, userEmail);
        if (job.isPresent()) {
            return new ResponseEntity<>(job.get(), HttpStatus.OK);
        }
        return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
    }

Die E-Mail des Freelancers wird somit direkt aus dem JWT extrahiert. Dank des bereits existierenden JobService hält sich der Aufwand in Grenzen. Die ganze Logik, die hinter jobService.assignJob verborgen ist, lässt sich ohne Anpassung auch für den neuen Endpoint nutzten.

	•	Implementiere einen Endpoint /me/completejob analog zu /me/assignjob, um einen Job abzuschliessen.









	•	Im Frontend kann der Endpoint PUT /api/service/me/assignjob nun genutzt werden, um dem aktuell angemeldeten User einen Job zuzuweisen. Dies kann zum Beispiel realisiert werden, indem in der Tabelle bei jedem Job eine zusätzliche Spalte «Actions» eingefügt wird. Wenn der Job noch nicht zugewiesen ist, soll dort der Button «Asssign to me» angezeigt werden.


Nach einem Klick auf den Button wird der Job automatisch zugewiesen und es wird ein Badge mit dem Text «assigned» angezeigt.


Dazu muss der Code in src/routes/jobs/+page.svelte und src/routes/jobs/+page.server.js angepasst werden. Zunächst benötigst du die Action assignToMe, die aufgerufen wird, wenn auf den Button geklickt wird:
export const actions = {
    createJob: async ({ request, locals }) => {
        ...
    },
    assignToMe: async ({ request, locals }) => {
        const jwt_token = locals.jwt_token;

        if (!jwt_token) {
            throw error(401, 'Authentication required');
        }

        const data = await request.formData();
        const jobId = data.get('jobId');

        try {
            await axios({
                method: "put",
                url: `${API_BASE_URL}/api/service/me/assignjob?jobId=${jobId}`,
                headers: { Authorization: "Bearer " + jwt_token },
            });
        } catch (error) {
            console.log('Error assigning job:', error);
        }
    },
}



Anschliessend muss noch die Tabelle in src/routes/jobs/+page.svelte angepasst werden:
<h1>All Jobs</h1>
<table class="table">
  <thead>
    <tr>
      <th scope="col">Title</th>
Zusätzliche Spalten «FreelancerId» und «Actions»
Zusätzliche Spalten «FreelancerId» und «Actions»
      <th scope="col">Type</th>
      <th scope="col">Earnings</th>
      <th scope="col">State</th>
      <th scope="col">CompanyId</th>
      <th scope="col">FreelancerId</th>
      <th scope="col">Actions</th>
    </tr>
  </thead>
  <tbody>
    {#each jobs as job}
      <tr>
        <td>{job.title}</td>
«FreelancerId» (E-Mail) anzeigen
«FreelancerId» (E-Mail) anzeigen
        <td>{job.jobType}</td>
        <td>{job.earnings}</td>
        <td>{job.jobState}</td>
        <td>{job.companyId}</td>
        <td>{job.freelancerId}</td>

        <td>
          {#if job.jobState === "ASSIGNED"}
            <span class="badge bg-secondary">Assigned</span>
          {:else if job.freelancerId === null}
            <form
              method="POST"
              action="?/assignToMe"
              use:enhance
              style="display: inline;"
            >
              <input type="hidden" name="jobId" value={job.id} />
              <button type="submit" class="btn btn-primary btn-sm">
                Assign to me
Wenn der Job den Zustand «ASSIGNED» hat, wird ein Badge mit dem Text «Assigned» angezeigt.
Wenn dem Job noch kein Freelancer zugewiesen ist (freelancerId ist null), wird der Button «Assign To Me» angezeigt.
Wenn der Job den Zustand «ASSIGNED» hat, wird ein Badge mit dem Text «Assigned» angezeigt.
Wenn dem Job noch kein Freelancer zugewiesen ist (freelancerId ist null), wird der Button «Assign To Me» angezeigt.
            </form>
          {/if}
        </td>
      </tr>
    {/each}
  </tbody>
</table>

Teste nun, ob der «Assign to me»-Button wie gewünscht funktioniert.


	•	Implementiere analog einen Button «Complete Job», mit dem eigene Jobs als abgeschlossen markiert werden können. Verwende dazu den vorher in dieser Übung erstellten Endpoint /api/me/completejob.

Gehe dazu wie folgt vor:
	•	Teste den Endpoint /api/me/completejob mit Postman, falls du dies noch nicht getan hast.
	•	Implementiere in src/routes/jobs/+page.server.js die Action completeMyJob.
Hinweis: Diese Action ist sehr ähnlich wie assignToMe.
	•	Angemeldeter User ist meix@zhaw.ch. Jobs von anderen Usern können nicht als «completed» markiert werden.
Angemeldeter User ist meix@zhaw.ch. Jobs von anderen Usern können nicht als «completed» markiert werden.
	•	Wenn der Status des Jobs «DONE» ist, soll ein Badge «Done» angezeigt werden:


       Teste mit verschiedenen Benutzern, ob sich die Anwendung wie gewünscht verhält.
Abgabe

Pushe deine Änderungen in deine GitHub-Repositories (Frontend und Backend). Gib anschliessend nochmals die URLs der Repos auf Moodle ab, um zu bestätigen, dass du die Übung abgeschlossen hast.
