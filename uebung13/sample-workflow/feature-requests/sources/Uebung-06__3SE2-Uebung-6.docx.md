# 3SE2-Uebung-6

[Originaldatei](../../doc/Uebung-06/3SE2-Uebung-6.docx)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

3SE2 – Übung 6
Themen: Benutzerverwaltung, Login, Registrierung, Pull-Requests
Die Übung darf alternativ im Einzelprojekt umgesetzt werden.
Folgendes wird erwartet.
	•	Das Projekt enthält einen Login mit Signup welcher Auth0 verwendet
	•	Teile des Frontends werden nur mit Login angezeigt. Die entsprechenden Seiten laden Daten aus dem Backend.
	•	Das Backend ist mit Login abgesichert.
	•	Gewisse Teile des Frontends und zugehörige Endpoints im Backend können nur von einer bestimmten Rolle verwendet werden.
	•	Das SCRUM-Board enthält Issues von Frontend und Backend.

In dieser Übung machen wir weiter mit dem Freelancer-Jobportal und erweitern dieses mit einem Login und einer rollenbasierten Benutzerverwaltung. Im ersten Teil implementieren die Funktion, um eingeloggte und nicht eingeloggte User zu unterscheiden. Im zweiten Teil werden wir Rollen mit unterschiedlichen Berechtigungen umsetzen
1. App in Auth0 erstellen und konfigurieren
	•	Erstelle auf https://auth0.com/ einen Account.

	•	Erstelle eine neue Single Page Applikation


	•	Kopiere die Domain und die Client-ID und speichere diese in einer Textdatei.
	•	Konfiguriere die «Application URIs» sowie «Cross-Origin Authentication»:


Anmerkung: http://localhost:5173/ ist die Adresse des Frontends in unserer Entwicklungsumgebung.

	•	Passe unter «Advanced Settings» die «Grant Types» an und speichere am Schluss alle Änderungen.
Anmerkung: Dies ist nötig, damit wir uns später im Frontend direkt via Username und Passwort einloggen können (ohne das Login-Popup von Auth0).



Setze bei den allgemeinen Settings unter «API Authorization Settings» den Wert für «Default Directory» auf «Username-Password-Authentication» (ohne Anführungszeichen). Drücke auch hier den Save-Button.



2. Gemeinsames SCRUM-Board für Frontend und Backend
Bisher haben wir nur Issues im Backend erstellt. Auch die Entwicklung des Frontends soll nun mit Issues und in GitHub Projects verwaltet werden. Wichtig: wir wollen nicht zwei separate SCRUM-Boards. Alle Issues sollen im gleichen Board verwaltet werden. Es gibt verschiedene Möglichkeiten das umzusetzen. Wir wählen die Lösung mit Sub-Issues: Wir erstellen separate Issues in Frontend und Backend und ein Übergeordnetes Issue, welches die beiden anderen als Sub-Issues enthält.
	•	Erstelle im Frontend-Repo ein Issue «add login to frontend
**Requirements**
Add basic login functionality:
- add login, logout and signup pages
- show login and signup buttons on main page if not logged in
- show login and signup buttons in navbar when not logged in
- show username and logout button in navbar when logged in
- hide company and jobs pages when not logged in

**Test**
1. Start frontend
2. Verify that tabs "Companies" and "Jobs" are hidden
3. Verify that login and signup Buttons are shown in navbar
4. Verfiy that "Get started" message with login and signup is shown on main page
5. Verfiy that signup works
6. Verfiy that user is automatically logged in after signup
7. Verify that "Get started" message on main page is not shown any more after signup
8. Verify that username and logout button are shown in navbar after signup
9. Verify that tabs "Companies" and "Jobs" are shown after signup
10. Verify that pages Companies and Jobs both work
10. Verfiy that logout works

Repeat steps for existing user without sign up

	•	Erstelle im Backend-Repo ein Issue «add login to backend»
**Requirements**
Add basic login functionality: request authentication for all /api endpoints

**Test**
- Verify that all request to /api return 401 if bearer token is missing
- Verify that all request to /api work when bearer token is included

	•	Erstell im «Freelancer4u SCRUM Planning» Projekt ein neues Issue «add login».

Gib dem Issue die Labels «backend» und «frontend» und den Typ «Feature». Erstelle die Labels, falls sie noch nicht existieren. Füge beide existierenden Issues von Frontend und Backend als Sub-Issues hinzu.

Für das Frontend-Issue musst du vor dem Auswählen das Repo wechseln:

So sollte das Ergebnis aussehen:


	•	Plane das Issue für den aktuellen Sprint und gib im dem Zustand «Ready»
3. Login bei Frontend ergänzen
	•	Wir starten mit den Anpassungen des Frontends. Gib dem Frontend Issue den Zustand «In progress». Das kannst du auch für das Sub-Issues direkt im SCRUM-Board machen:

	•	Mache für die anstehenden Änderungen einen Branch. Das vereinfacht dir auch das Zurückwechseln auf den letzten Stand vor dem Login, falls etwas schief läuft.

	•	Kopiere die Datei hooks.server.js in den Ordner src und auth.service.js in den Ordner src/lib/server (der Ordner server existiert noch nicht und muss erstellt werden). Beide Dateien können von Moodle heruntergeladen werden.


Erklärungen zu den eingefügten Dateien:
	•	auth.service.js benötigt keine Anpassungen. Diese Datei enthält die Funktionen zum Registrieren, Einloggen und Ausloggen sowie eine Funktion, um Informationen zum eingeloggten User von Auth0 abzufragen.
Das beim Einloggen von Auth0 erhaltene JWT wird in einem Cookie gespeichert. Auf diese Weise sind alle benötigten Informationen zum eingeloggten User bei jedem Request verfügbar.
	•	hooks.server.js muss ebenfalls nicht geändert werden. Dieser Code wird bei jedem Request ausgeführt und sorgt dafür, dass die Userinformationen (JWT, Username, etc.) auch im serverseitigen Teil der SvelteKit-App verfügbar sind. Somit kann beispielsweise in einer load-Funktion auf das JWT zugegriffen werden, das dann ans Java-Backend weitergeleitet wird.
Anmerkung: Diese Konzepte (Speichern von Daten in Cookies, Weiterleitung von JWTs, usw.) sowie die entsprechende die Architektur der SvelteKit-App werden in der Vorlesung in Woche 9 detaillierter behandelt. Du musst den Code noch nicht vollständig verstehen.
	•	Ergänze die Datei .env wie unten gezeigt und füge die in Schritt c) kopierte Domain und Client-ID von Auth0 ein (ohne Anführungszeichen!)
# Backend API URL
API_BASE_URL=http://localhost:8080

# Auth0 Configuration
AUTH0_DOMAIN=...
AUTH0_CLIENT_ID=...

Füge die neuen Variablen auch in src/env.js hinzu:
import { defineEnvVars } from '@sveltejs/kit/env';

export const variables = defineEnvVars({
    API_BASE_URL: {},
    AUTH0_DOMAIN: {},
    AUTH0_CLIENT_ID: {},
});

	•	Kopiere die Datei +layout.server.js von Moodle in den Ordner src/routes




	•	Mache die folgenden Änderung an der Navbar in routes/+layout.svelte.
<script>
  import favicon from "$lib/assets/favicon.svg";
  import "./styles.css";
Daten aus der load-Funktion (+layout.server.js)
Daten aus der load-Funktion (+layout.server.js)
  let { user, isAuthenticated } = data;
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<nav class="navbar navbar-expand-lg bg-light">
  <div class="container-fluid">
    <a class="navbar-brand" href="/">Freelancer4U</a>
    <button
      class="navbar-toggler"
      type="button"
      data-bs-toggle="collapse"
      data-bs-target="#navbarNav"
Klassen angepasst, damit der Logout Button rechts ausgerichtet ist
Klassen angepasst, damit der Logout Button rechts ausgerichtet ist
      aria-expanded="false"
      aria-label="Toggle navigation"
    >
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
isAuthenticated überprüfen (User eingeloggt?)
isAuthenticated überprüfen (User eingeloggt?)
        {#if isAuthenticated}
          <li class="nav-item">
            <a class="nav-link" aria-current="page" href="/companies"
              >Companies</a
            >
          </li>
        {/if}
        {#if isAuthenticated}
        <li class="nav-item">
Logout/Login-Buttons und anzeigen des Usernamens
Logout/Login-Buttons und anzeigen des Usernamens
        </li>
        {/if}
      </ul>
      <div class="d-flex">
        {#if isAuthenticated}
          <span class="navbar-text me-2">{user.name}</span>
          <form method="POST" action="/logout" style="display: inline;">
            <button type="submit" class="btn btn-primary">Log Out</button>
          </form>
        {:else}
          <a href="/login" class="btn btn-primary me-2">Login</a>
          <a href="/signup" class="btn btn-outline-primary">Sign Up</a>
        {/if}
      </div>
    </div>
  </div>
</nav>

<div class="container mt-3">
  {@render children()}
</div>



	•	Nun fehlen nur noch die Formulare für Registrierung und An-/Abmeldung. Kopiere die 3 benötigten Ordner mit den entsprechenden Dateien von Moodle in dein Projekt:


Passe ausserdem die Hauptseite src/routes/+page.svelte wie folgt an:
Daten aus der load-Funktion (+layout.server.js)
Daten aus der load-Funktion (+layout.server.js)
isAuthenticated überprüfen (User eingeloggt?)
isAuthenticated überprüfen (User eingeloggt?)
    let { isAuthenticated } = data;
</script>

{#if isAuthenticated}
    <h1>Welcome to Freelancer4U!</h1>
    <!-- Beispiel für die Verwendung von Bildern im Ordner 'static/images' -->
    <img src="/images/vite.svg" alt="Vite Logo" />
{:else}
    <div class="container mt-5">
        <div class="row justify-content-center">
            <div class="col-md-6">
                <div class="card">
                    <div class="card-header">Welcome to Freelancer4U</div>
                    <div class="card-body text-center">
                        <h5 class="card-title">Get Started</h5>
                        <p class="card-text">
                            Please log in to access your account or sign up to
                            create a new one.
                        </p>
                        <a href="/login" class="btn btn-primary me-2">Login</a>
                        <a href="/signup" class="btn btn-outline-primary"
                            >Sign Up</a
                        >
                    </div>
                </div>
            </div>
        </div>
    </div>
{/if}

	•	Starte das Java-Backend und das SvelteKit-Frontend (mit npm run dev). Teste die Änderungen. Wird die Applikation aufgerufen, sollten die Tabs «Companies» und «Jobs» nicht mehr angezeigt werden. Stattdessen solltest du folgende Page sehen.


Klicke auf «Sign up» und erstelle einen Account. Du kannst eine beliebige E-Mail-Adresse verwenden, beachte aber, dass Auth0 nach erfolgter Registrierung eine Nachricht an diese Adresse schickt. Verwende nicht das E-Mail deines Auth0-Accounts. Merke dir das Passwort 😉.



Falls das Sign-up nicht erfolgreich war, kann dies verschiedene Gründe haben. Prüfe zunächst, ob der Request korrekt geschickt werden konnte. Fehlermeldungen werden im Terminal von VS Code angezeigt. Die genaue Fehlerursache ist in den Logs von Auth0 ersichtlich. Öffne die Logs wie unten gezeigt und schau dir die Description beim Fehler an. Typische Fehler sind «Password is too weak» und «The user already exists».



Falls das Sign-up erfolgreich war, sollte sich das UI wie unten gezeigt geändert haben. Eventuell musst du beim ersten Mal die Seite neu laden, damit die Änderungen sichtbar werden.



	•	Committe deine Änderungen (Commit-Message: «added login to frontend») auf GitHub. Bestätige das Erstellen des Remote-Branchs, falls du danach gefragt wirst. Schliesse das Issue noch nicht ab. Es braucht noch Anpassungen am Frontend nach dem das Backend mit Login ausgestattet wurde.

	•	Als nächstes wollen wir uns das JWT genauer anschauen. In auth.service.js wird dieses zu Testzwecken auf die Konsole geschrieben. Kopiere dein JWT aus dem Terminal von VS Code. Falls das Token noch nicht erscheint, musst du dich aus- und wieder einloggen.


Rufe die Seite https://jwt.io/ auf und ersetze das vorhandene Token im Bereich «Encoded» mit deinem kopierten JWT. Prüfe was passiert, wenn du ein Zeichen im JWT änderst.




3. Login bei Backend ergänzen
Wir haben nun das Frontend so geändert, dass z.B. der Tab «Jobs» nur für eingeloggte User sichtbar ist. Das allein bietet jedoch keinen Schutz davor, dass Unberechtigte auf die Jobs zugreifen können. Das Backend erlaubt nach wie vor unautorisierten Zugriff, was sich mit Postman leicht prüfen lässt. Teste es bei deiner Applikation!


	•	Gib dem Backend Issue den Zustand «In progress» und erstelle auch hier einen Branch.

	•	Füge zuerst mit «Maven: Add dependency» die dependency zu «spring-boot-starter-oauth2-resource-server» hinzu.

Entferne anschliessend die Versionsnummer aus dem POM-File:
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>

Vergiss nicht anschliessend das POM zu speichern und den Classpath zu synchronisieren.

	•	Ergänze .env mit der Auth0-Domain:
MONGODB_URI="..."
AUTH0_DOMAIN="..."

und ergänze folgende Zeile in application.properties:
spring.application.name=freelancer4u

spring.data.mongodb.uri=${MONGODB_URI}
spring.data.mongodb.database=Freelancer

spring.security.oauth2.resourceserver.jwt.issuer-uri=https://${AUTH0_DOMAIN}/

	•	Erstelle den Unterordner «security» und kopiere die Datei SecurityConfig.java hinein (Dateien als Download auf Moodle).



Erklärungen zur Datei SecurityConfig: Mit der Annotation @EnableWebSecurity wird spring-security aktiviert. In der filterChain wir festgelegt, welche Endpoints mit Authentisierung geschützt werden. Im Beispiel unten wird für alle Endpoints, die mit /api beginnen, Authentisierung verlangt.
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/*").permitAll()
            .requestMatchers("/api/**").authenticated()
            .requestMatchers("/**").permitAll()
        )
        .oauth2ResourceServer((oauth2) -> oauth2.jwt(Customizer.withDefaults()));

    return http.build();
}

	•	Nun haben wir die api-Endpoints abgesichert. Mache einen Restart des Springboot-Projekts und prüfen mit Postman (oder im Browser mit http://localhost:8080/api/job), ob uns der direkte Zugriff nun verwehrt bleibt (Status Code 401).





	•	Ein Zugriff ist nun nur noch mit dem JWT möglich. Kopiere nochmal das JWT aus der Konsole des Browsers und füge dies wie unten gezeigt in Postman ein. Nun sollte der Request wieder funktionieren.

Das JWT hat nur eine beschränkte Gültigkeitsdauer. Damit wir das JWT nicht manuell bei allen Request aktualisieren müssen, speichern wir dieses in einer globalen Variable. Vergiss den Save-Button nicht.


Prüfe, ob der Request immer noch funktioniert.

	•	Weil die Ressourcen jetzt abgesichert sind, können im Frontend weder Jobs noch Companies angezeigt werden. Wenn du z.B. die Seite mit den Companies neu aufrufst, gibt es in der Konsole eine Fehlermeldung und die Tabelle bleibt leer.

	•	Damit das Frontend wieder funktioniert, muss das JWT bei jedem Request auf geschützte Ressourcen mitgeschickt werden. Das folgende Beispiel zeigt die erforderlichen Anpassungen für einen Request aus routes/companies/+page.server.js.

import { error, fail } from '@sveltejs/kit';

In der load-Funktion muss auf die in hooks.server.js gesetzten locals zugegriffen werden. Klammern {..} nicht vergessen
In der load-Funktion muss auf die in hooks.server.js gesetzten locals zugegriffen werden. Klammern {..} nicht vergessen

export async function load({ locals }) {

    const jwt_token = locals.jwt_token;

JWT auslesen
JWT auslesen
        return {
            companies: []
        };
    }
    try {
JWT im Request mitschicken.
JWT im Request mitschicken.
            method: "get",
            url: `${API_BASE_URL}/api/company`,
            headers: { Authorization: "Bearer " + jwt_token },
        });
        return {
            companies: response.data
        };
    } catch (axiosError) {
        console.log('Error loading companies:', axiosError);
    }
}
In der Action muss auf die in hooks.server.js gesetzten locals zugegriffen werden.
In der Action muss auf die in hooks.server.js gesetzten locals zugegriffen werden.
export const actions = {
    createCompany: async ({ request, locals }) => {

        const jwt_token = locals.jwt_token;
JWT auslesen
JWT auslesen
        if (!jwt_token) {
            throw error(401, 'Authentication required');
        }

        const data = await request.formData();
        const company = {
            name: data.get('name'),
            email: data.get('email')
        };
        try {
            await axios({
                method: "post",
JWT im Request mitschicken.
JWT im Request mitschicken.
                headers: {
                    "Content-Type": "application/json",
                    Authorization: "Bearer " + jwt_token,
                },
                data: company,
            });
            return { success: true };
        } catch (error) {
            console.log('Error creating company:', error);
            return { success: false, error: 'Could not create company' };
        }
    }
};

Teste, ob die Seite «Company» im Frontend wieder wie gewünscht funktioniert. Eventuell muss die Seite neue geladen werden (Ctrl-Shift-R unter Windows). Möglicherweise musst du dich auch aus- und wieder einloggen.

	•	Die Requests für Companies funktionieren jetzt. Passe alle restlichen Requests für die Jobs (GET und POST) auf /api/… im Frontend so an, dass das JWT mitgeschickt wird. Prüfe, ob das Frontend wieder wie gewünscht funktioniert.

	•	Committe alle Änderungen die Änderungen von Frontend und Backend. Schliesse die jeweiligen Issues mit einem entsprechenden Kommentar ab. Merge die Branches nach Main und prüfe, ob die Sub-Issues wie gewünscht geschlossen werden. Schliesse das Parent-Issue manuell.
4. Admin-Page
	•	Erstelle im Frontend-Repo ein Issue «add admin page» und plane dieses für den aktuelle Sprint.

	•	Ergänze die Applikation mit einer Page, welche die Details des Accounts anzeigt.

Folgende Schritte sind dafür notwendig:
	•	Füge eine neue Page unter routes/account/+page.svelte  hinzu mit folgendem Inhalt:
<script>
  let { data } = $props();
  let { user, isAuthenticated } = data;
</script>

<h1>Account Details</h1>

{#if isAuthenticated}
  <p><img src={user.picture} alt="" /></p>
  <p><b>Name:</b> {user.name}</p>
  <p><b>Nickname:</b> {user.nickname}</p>
  <p><b>First Name:</b> {user.given_name}</p>
  <p><b>Last Name:</b> {user.family_name}</p>
  <p><b>Email:</b> {user.email}</p>
{:else}
  <p>Not logged in</p>
{/if}

	•	Ergänze routes/+layout.svelte mit einem nav-item Eintrag für die neue Page. Dieser soll nur angezeigt werden, wenn der User eingeloggt ist.
5. Rollenbasierter Zugriff
Bisher unterscheidet die App nur zwischen eingeloggten und nicht eingeloggten BenutzerInnen. Gewisse Aktionen sollen jedoch nur von Mitarbeitern (Admins) ausgeführt werden können. Wir machen folgende Vereinfachung: Alle User ohne Rolle betrachten wir als Freelancer und allen Mitarbeitern geben wir die Rolle Admin.
	•	Wir verwenden Auth0, um die Rollen der BenutzerInnen zu verwalten. Erstelle als erstes eine Rolle für den Admin.




	•	Erstelle einen neuen User, um die Admin Rolle zu testen.




Ordne anschliessend dem neu erstellten User die Admin-Rolle zu
Neu erstellter User
Neu erstellter User
	•	Damit die Rolle mit dem JWT mitgegeben wird, muss eine entsprechende Action erstellt werden.




exports.onExecutePostLogin = async (event, api) => {
  if (event.authorization) {
    api.idToken.setCustomClaim(`user_roles`, event.authorization.roles);
    api.accessToken.setCustomClaim(`user_roles`,event.authorization.roles);
  }
}

exports.onExecutePostLogin = async (event, api) => {
  if (event.authorization) {
    api.idToken.setCustomClaim(`user_roles`, event.authorization.roles);
    api.accessToken.setCustomClaim(`user_roles`,event.authorization.roles);
  }
}

Passe die Funktion wie oben gezeigt an. Ja, das kann man kopieren 😊. Klicke am Schluss auf «Deploy», um die Action zu aktivieren.

Damit die Action automatisch beim Einloggen ausgeführt wird, muss du sie einem post-login Trigger hinzufügen.


Füge die Action via Drag and Drop ein:


Klicke auf «Apply». Logge dich danach neu ein bei der Freelancer-Applikation, verwende den Benutzer mit der Admin-Rolle und kopiere das JWT aus der Konsole. Prüfe auf https://jwt.io/, ob die Rolle nun im JWT enthalten ist.





	•	Erstelle für das Hinzufügen der Rollen wiederum je ein Issue bei Frontend und Backend. Diesmal verzichten wir auf ein separates Parent-Issue und erfassen das Frontend-Issue direkt als Sub-Issue beim zugehörigen Backend-Issue. Pflege die Issues gleich wie beim Login.


	•	Das Menu-Item «Company» soll nur noch angezeigt werden, wenn User die Rolle «admin» haben.

Navigation Bar ohne die Rolle «admin»:

Navigation Bar mit der Rolle «admin»:

Dazu muss die folgende Bedingung in routes/+layout.svelte angepasst werden:
Überprüfen, ob User die Rolle admin haben.
Überprüfen, ob User die Rolle admin haben.
Überprüfen, ob die Property user_roles überhaupt existiert.
Überprüfen, ob die Property user_roles überhaupt existiert.



{#if isAuthenticated && user.user_roles  && user.user_roles.includes("admin") }
    <li class="nav-item">
        <a class="nav-link" href="/companies">Companies</a>
    </li>
{/if}


	•	Auch auf der Page «Account» sollen die Rollen angezeigt werden, sofern diese vorhanden sind:
Überprüfen, ob Rollen vorhanden sind und diese anzeigen.
Überprüfen, ob Rollen vorhanden sind und diese anzeigen.

    <!-- other parts of account page -->

    <!-- Show roles only if user has at least one role -->
    {#if user.user_roles && user.user_roles.length > 0}
        <p><b>Roles:</b> {user.user_roles}</p>
    {/if}
{:else}
    <p>Not logged in</p>
{/if}



	•	User ohne Admin-Rolle
User ohne Admin-Rolle

Create Job wird nicht angezeigt
Create Job wird nicht angezeigt
	•	Nun muss auch noch das Backend geschützt werden, so dass User ohne Admin-Rolle keine Jobs erstellen können. Weil Rollen an verschiedenen Orten geprüft werden müssen, erstellen wir einen Service. Füge dem Backend im Ordner «Service» die unten abgebildete Klasse UserService.java hinzu. Die Datei ist auch im Download von Moodle enthalten.
package ch.zhaw.freelancer4u.service;

import java.util.List;
import org.springframework.stereotype.Service;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.oauth2.jwt.Jwt;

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
}

Erklärung: Im SecurityContextHolder speichert Spring Security die Details darüber, wer authentifiziert ist. In der Methode «hasRole» wird aus dem JWT das Feld «user_roles» ausgelesen und mit dem Input-Parameter «role» verglichen. Immer wenn die gewünschte Rolle enthalten ist, wird true zurückgegeben, sonst false. Dieser Service kann nun im JobController verwendet werden.
package ch.zhaw.freelancer4u.controller;
Zusätzlicher Import
Zusätzlicher Import
import java.util.List;
import org.springframework.http.HttpStatus;
import ...
import ch.zhaw.freelancer4u.service.UserService;

@RestController
@RequestMapping("/api/job")
@RequiredArgsConstructor
public class JobController {
Service einbinden
Service einbinden
    private final JobRepository jobRepository;
    private final CompanyService companyService;
    private final UserService userService;

    @PostMapping
    public ResponseEntity<Job> createJob(@RequestBody JobCreateDTO cDTO) {
        if (!userService.userHasRole("admin")) {
            return new ResponseEntity<>(HttpStatus.FORBIDDEN);
        }

Nur die Rolle Admin darf einen POST-Request auf job ausführen
Nur die Rolle Admin darf einen POST-Request auf job ausführen
            return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
        }
        //...
    }

    //...
}


	•	Nun müssen auch noch alle GET und POST Endpoints im CompanyController abgesichert werden, so dass diese nur noch mit der Rolle «admin» aufgerufen werden können. Teste nochmal mit Postman, ob alles wie gewünscht funktioniert.



	•	Die Seite mit den Jobs funktioniert nun leider nicht mehr für normal User. Grund: sowohl für Admin wie auf normale User werden die Companies geladen. Benötigt werden diese aber nur im Admin-Formular zum Erfassern neuer Jobs. Passe die Load-Methode für Jobs in routes/jobs/+page.server.js so an, dass Companies nur noch für Admin User geladen werden. Tipp: Die Rolle lässt sich gleich wie das Token aus den locals lesen.
const user_info = locals.user;
if (user_info.user_roles.includes('admin')) {
  // ...
}

	•	Committe alle Änderungen und schliesse die Frontend- und die Backend-Issues ab..


Uff. Das war eine lange Übung 😉. Gib wiederum die URL deines Repos auf Moodle ab.
