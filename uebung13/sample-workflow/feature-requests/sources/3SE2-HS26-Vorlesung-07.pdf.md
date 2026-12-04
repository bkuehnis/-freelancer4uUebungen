# 3SE2-HS26-Vorlesung-07

[Originaldatei](../../doc/3SE2-HS26-Vorlesung-07.pdf)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

School of
Management and Law
Software Engineering 2 – Vorlesung 7
Backend Tests: Testing mit JUnit
Adrian Moser
adrian.moser@zhaw.ch, HS2026
Inhalte: Software Testing & DevOps
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 2
DevOps Testing
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 3
DevOps Testing
„Wer testet, hat Vertrauen.
Wer nicht testet, hat Hoffnung.“
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 4
Testing Practices
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 5
Testbegriffe
Repetition aus Requirements Engineering
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 6
Funktion richtig?
Functional Testing
Funktioniert Kaffee auswählen, zahlen und fertig?
Blackbox Testing
Kommt der richtige Kaffee raus, ohne den Code zu kennen?
Acceptance Testing
Entspricht der Bestellablauf dem, was der Kunde wollte?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 7
Qualität gut?
Non-Functional Testing
Wie fühlt sich die App insgesamt an?
Usability Testing
Findet man den Bestellen-Button sofort?
Accessibility Testing
Kann man mit Screenreader problemlos Kaffee bestellen?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 8
Stabil bei Änderungen?
Regression Testing
Nach Login-Änderungen: Funktionieren Rabattcodes noch?
Continuous Testing
DevOps-Pipeline mit Continuous Integration/Delivery (CI/CD): Fällt ein Fehler sofort auf?
Smoke Testing
Startet nach einem Update die neu installierte App fehlerfrei?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 9
Robust gegen Fehler & Belastung?
Destructive Testing
Was passiert bei 99999 Kaffee-Bestellungen eines einzelnen Benutzers?
Security Testing
Kann man sich als jemand anderes ausgeben?
Performance Testing
Hält die App stand, wenn morgens alle fast gleichzeitig bestellen?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 10
Reif für echte Nutzung?
Alpha Testing
Funktioniert es intern halbwegs?
Beta Testing
Wie kommen echte Nutzer zurecht?
End-to-End Testing (E2E)
Funktioniert ein vollständiger Bestellablauf?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 11
Code korrekt & sauber?
Statischer Test
Sieht man Fehler im Code ohne Ausführen?
Whitebox Testing
Sind alle Code-Pfade getestet? Code Coverage?
Dynamischer Test
Was passiert wirklich beim Bestellen?
Unit Test
Funktioniert eine Funktion, z.B. Rabattberechnung,
isoliert?
Code-Analyse
Erkennt ein Arbeitskollege falsche Preislogik? Erkennt
eine Software inkonsistente Variablennamen?
Integrationstest
Arbeiten Module zusammen?
Code-Review
Findet eine Programmier-Kollegin den Fehler?
Systemtest
Funktioniert das ganze System
(Frontend/Backend/DB)?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 12
Testpyramide
Pyramide
Definition eines Tests
JUnit Hello World
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 13
Testpyramide
Software Engineering: Automatisierte Tests als Versicherung
Quelle: https://getmason.io/blog/post/test-pyramid
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 14
Testpyramide
Eigenschaften der verschiedenen Tests:
- Kosten?
- Wartung?
- Versicherung?
Quelle: https://getmason.io/blog/post/test-pyramid
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 15
Testcases für die dynamische Analyse
Für die dynamische Analyse werden Testcases bestehend aus Input-Daten und den zu erwartenden Output-
Daten sowie dem Verhalten festgelegt. Bei den Daten kann es sich um «echte» Daten handeln, oder auch
um Benutzerinteraktionien wie Maus-Clicks, Tastatureingaben oder den ausgegebenen Bildschirminhalt.
Testcase
Input Erwarteter Output, Verhalten
Software
Test Report
Auswertung
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 16
JUnit: Hello World (vorgefertigt)
Ziel:
− Mit Visual Studio Code…
− ein Spring Boot Projekt erstellen…
− und einen ersten JUnit Test ausführen.
Aufgabe:
- JUnit Projekt erstellen und vorgefertigte Klasse DemoApplicationTests ausführen
Vorgehen (detaillierte Beschreibung siehe Übung 1 der ersten Woche):
− Visual Studio Code: New Window
− Ctrl-Shift-P: Spring Initializr: Create Maven Project
− Parameter: Version / Java / com.example.demo / demo / Jar / 25 / 0 Dependencies
− Open / Yes, trust the Authors
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 17
JUnit: Hello World (vorgefertigt)
Tests
befinden sich
in src/test
Starten von
Tests
Erster Test
Test View
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 18
JUnit Basics
@Test
Assertions
@BeforeEach
@BeforeClass
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 19
@Test Annotationen
Maven gibt den Ort für Tests vor (src/test).
JUnit verwendet die Annotation @Test, um Tests zu konfigurieren.
Ein Testrunner findet die Tests und führt sie aus.
import org.junit.jupiter.api.Test;
public class FoobarTest {
@Test
public void oneThing() {
// Code that tests one thing
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 20
Assertions
Assertions stellt Methoden zur Prüfung zur Verfügung.
Kann mit statischem Import verwendet werden, so werden die Tests lesbarer.
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;
public class HelloWorldTest {
@Test
public void testHelloWorld() {
String trimmed = " Hello World ".trim();
assertEquals("Hello World", trimmed);
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 21
JUnit 5 Jupiter Assertions (kleine Auswahl)
Wahr / Falsch
assertTrue(boolean condition)
assertFalse(boolean condition)
Gleichheit von Strings (Objekt)
assertEquals(Object expected, Object actual)
Numerische Gleichheit
Bei double bzw. float muss ein Delta angegeben
werden, innerhalb des Deltas ist Gleichheit
assertEquals(int expected, int actual)
assertEquals(double expected, double actual, double delta)
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 22
JUnit: Hello World (selber erstellen)
Ziel:
- Tests selber erstellen
- Verwendung von Assertions
- Ausführen von Tests die fehlschlagen
Aufgabe:
− Zwei Unit Tests erstellen und ausführen, die Strings trimmen und das Resultat testen.
− Test 1: Erfolgreich.
− Test 2: Schlägt fehl.
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 23
@BeforeEach, @BeforeClass
Mit @BeforeEach usw. kann Code vor oder nach Tests (@After…) ausgeführt werden
public class BeforeEachTest {
private String text;
@BeforeEach
public void setup() {
text = " Hello World ";
}
@Test
public void testTrim() {
text = text.trim();
assertEquals("Hello World", text);
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 24
@Before… und @After… - Annotationen erkunden
Ziel:
- Unterschied zwischen @BeforeEach und @BeforeAll verstehen
Aufgabe:
− Analysieren Sie die Unterschiede zwischen den zwei nachfolgenden Code-Fragmenten
− Kopieren Sie beide Klassen nach Visual Studio Code und führen die Tests aus
− Welche Tests sind erfolgreich?
− Welche Tests schlagen fehl, warum?
− Besprechen Sie das Resultat mit Ihrem Banknachbarn
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 25
Before und After-Annotationen erkunden
package com.example.demo.demo;
package com.example.demo.demo;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
public class BeforeEachTest {
public class BeforeAllTest {
private String text;
private static String text;
@BeforeEach
@BeforeAll
public void setup() {
text = " Hello World ";
public static void setup() {
text = " Hello World ";
}
@Test
public void testTrim() {
text = text.trim();
assertEquals("Hello World", text);
}
@Test
public void testLength() {
assertEquals(17, text.length());
}
}
@Test
public void testTrim() {
text = text.trim();
assertEquals("Hello World", text);
}
@Test
public void testLength() {
assertEquals(17, text.length());
}
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 26
JUnit Advanced
Code und Test Locations
@ParametrizedTest
@ValueSource
@CsvSource
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 27
Code und Test
Unsere Tests sollen Code testen! Tests gehören immer zu Code, der getestet wird.
Konventionen:
- Name der Testklasse: Klasse + Test
- Gleiches Package, aber in main (Code) bzw. test (Test)
public class MathLib {
import static
org.junit.jupiter.api.Assertions.assertTrue;
import org.junit.jupiter.api.Test;
public static boolean isEven(int value) {
return value % 2 == 0;
}
public class MathLibTest {
}
@Test
public void testEven1() {
assertTrue(MathLib.isEven(2));
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 28
MathLib erweitern
Ziel:
- Unit Tests zu Code schreiben
Aufgabe:
− Erstellen Sie MathLib und MathLibTest gemäss vorherigem Beispiel
− Erstellen Sie Unit Tests für isEven() mit verschiedenen geraden und ungeraden Zahlen
− Erstellen Sie eine Methode isMultipleOf mit Unit Tests nach folgender Spezifikation:
− Die Methode gibt true zurück, wenn value ein Vielfaches von multiple ist, ansonsten falsch
− Beispielsweise ergibt der Aufruf isMultipleOf(7, 14) true, der Aufruf isMultipleOf(3, 10) false
public class MathLib {
public static boolean isMultipleOf(int multiple, int value) {
// TODO
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 29
Erkenntnisse
Es kann sinnvoll sein, den gleichen Test mit unterschiedlichen Parametern auszuführen.
Beispiel
isMultipleOf(7, 14) == true
isMultipleOf(3, 10) == false
isMultipleOf(1, 1) == true
Lösungen – Best Practice?
− Mehrere Tests schreiben
− Mehrere Assertions in einem Test
− Testcode in Methode auslagern und diese aus jedem Test aufrufen
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 30
Lösung – Mehrere Tests
@Test
public void testIsMultipleOf1() {
assertTrue(MathLib.isMultipleOf(7, 14));
}
@Test
public void testIsMultipleOf2() {
assertFalse(MathLib.isMultipleOf(3, 10));
}
@Test
public void testIsMultipleOf3() {
assertTrue(MathLib.isMultipleOf(1, 1));
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 31
Lösung – Mehrere Assertions
@Test
public void testIsMultipleOfCombined() {
assertTrue(MathLib.isMultipleOf(7, 14));
assertFalse(MathLib.isMultipleOf(3, 10));
assertTrue(MathLib.isMultipleOf(1, 1));
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 32
Lösung – Code in Methode auslagern
@Test
public void testIsMultipleOfMethod() {
testInternal(true, 7, 14);
testInternal(false, 3, 10);
testInternal(true, 1, 1);
}
private void testInternal(boolean expected, int value, int multiple) {
assertEquals(expected, MathLib.isMultipleOf(value, multiple));
}
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 33
JUnit Lösung: @Parametrized
Der Test kann mit @ParametrizedTest statt mit @Test annotiert werden.
Mit @ValueSource werden die Parameter übergeben. Für jeden Parameter wird der Test ausgeführt und der
Wert als Methoden-Parameter übergeben. Für die Methode isEven(int value):
@ParameterizedTest
@ValueSource(ints = { 2, 4, 10, 999999990, Integer.MAX_VALUE - 1 })
public void testEven2(int value) {
assertTrue(MathLib.isEven(value));
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 34
Erstes Fazit @Parametrized
… es kann nur ein Wert pro Test übergeben werden.
Könnte ich den Wert, mehrere Werte oder sogar das erwartete Resultat übergeben?
z.B.
7,14  true
3,10  false
1,1  true
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 35
JUnit Lösung: @Parametrized (mit @CsvSource)
Alternativ können mit @CsvSource mehrere Parameter übergeben werden. Diese sind allerdings alle Strings
und müssen – falls kein String – geparst werden.
@ParameterizedTest
@CsvSource(value = {"true,7,14", "false,3,10", "true,1,1"})
public void test(String expectedString, String valueString, String multipleString)
{
var expected = Boolean.parseBoolean(expectedString);
var value = Integer.parseInt(valueString);
var multiple = Integer.parseInt(multipleString);
assertEquals(expected, MathLib.isMultipleOf(value, multiple));
}
Parsen ist nicht so toll – geht es komfortabler?
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 36
JUnit: Argument Accessor (mit @CsvSource und ArgumentAccessor)
Der Junit ArgumentsAccessor vereinfacht das Lesen und Parsen der Testdaten.
@ParameterizedTest
@CsvSource(value = {"true,7,14", "false,3,10", "true,1,1"})
public void testIsMultipleOfParametrizedCsv2(ArgumentsAccessor accessor) {
var expected = accessor.getBoolean(0);
var value = accessor.getInteger(1);
var multiple = accessor.getInteger(2);
assertEquals(expected, MathLib.isMultipleOf(value, multiple));
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 37
MathLib erweitern: Prime Checker
Ziel:
- Parametrized JUnit Tests für die
unten vorgegebene Methode
isPrime(int number) erstellen
Aufgabe:
− Erstellen Sie je einen Unit Test für
mehrere Primzahlen und mehrere Nicht-
Primzahlen mit @ValueSource
− Advanced: Erstellen Sie einen Unit Test
mit Hilfe von @CsvSource
public static boolean isPrime(int number) {
if (number <= 1) {
return false;
}
for (int i = 2; i <= number / 2; i++) {
if ((number % i) == 0)
return false;
}
return true;
}
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 38
Ende
Adrian Moser – Institut für Wirtschaftsinformatik
HS2026 39
