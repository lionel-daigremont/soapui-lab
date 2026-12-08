# soapui-lab

![SoapUI tests](https://github.com/lionel-daigremont/soapui-lab/actions/workflows/soapui.yml/badge.svg)

SOAP web service testing with **SoapUI Open Source**: assertions at protocol, business and timing level, chained calls, data-driven tests in Groovy, a MockService to simulate failures, and a CI pipeline that runs the whole suite headless with JUnit reports.

The system under test is the public **CountryInfo** service (`http://webservices.oorsprong.org/websamples.countryinfo/CountryInfoService.wso?WSDL`, SOAP 1.1).

## What it covers

| Topic | Where |
|---|---|
| Project generated from a WSDL contract | `CountryInfo-soapui-project.xml` (the whole project is one XML file) |
| Protocol assertions: SOAP Response, Not SOAP Fault, **Schema Compliance** against the WSDL | `CapitalePerou` |
| Business assertions: XPath Match with declared namespaces, Contains | `CapitalePerou` |
| Timing: Response SLA | `CapitalePerou` |
| Negative test on the real service | `Code ISO inexistant` |
| Chained calls: country name → ISO code → capital, with a Property Transfer | `PaysVersCapitale` |
| Data-driven testing without ReadyAPI: Groovy loop, soft assertions | `PaysVersCapitale - jeu de données` |
| MockService with script dispatch and a simulated SOAP Fault (HTTP 500) | `CapitalePerou - Panne Simulée` |
| Headless execution, environment override, JUnit reports, CI | `.github/workflows/soapui.yml` |

## Test cases

| TestCase | Target | What it checks |
|---|---|---|
| `CapitalePerou` | real service | `CapitalCity(PE)` returns `Lima`; valid SOAP, no Fault, response matches the WSDL schema, under 2 s |
| `Code ISO inexistant` | real service | `CapitalCity(XX)`: documents the current behaviour (see Findings) |
| `PaysVersCapitale` | real service | `CountryISOCode(Peru)` → `PE` → `CapitalCity` → `Lima`; input and expected value both come from properties |
| `PaysVersCapitale - jeu de données` | real service | Same chain for Peru, France, Chile, Japan, Brazil. A Groovy step drives the (disabled) request steps, collects every failure and asserts once at the end |
| `CapitalePerou - Panne Simulée` | MockService | `CapitalCity(ZZ)` on the mock returns a SOAP Fault: asserts the Fault and its `faultstring` |

## Design choices

- **The endpoint is a project property.** Every step that calls the real service uses `${#Project#endpoint}`, so the same suite runs against another environment with `-Pendpoint=...`, without editing the project.
- **Expected values are parameterised like the inputs.** A parameterised input with a hard-coded expected value only works for one case.
- **Data-driven in the free edition.** ReadyAPI's DataSource is not available in SoapUI Open Source: a Groovy step sets the properties and runs the steps with `testRunner.runTestStepByName(...)`. Their assertions do the checking; the script only collects the failures, so one run reports every failing case.
- **The MockService dispatches by script.** It reads the request (`mockRequest`) and returns the name of the response to send: `PE` → `Lima`, `ZZ` → `Panne` (SOAP Fault, HTTP 500), anything else → `Inconnu`. This makes it possible to test an error the real service never produces.

## Running locally (Windows)

Requires SoapUI Open Source 5.10.1 (Java is bundled with the installer).

Start the MockService in a first console and keep it open:

```
cd "C:\Program Files\SmartBear\SoapUI-5.10.1\bin"
mockservicerunner.bat "C:\path\to\soapui-lab\CountryInfo-soapui-project.xml"
```

Run the suite in a second console:

```
testrunner.bat -s"CountryInfo-Suite" -r -j -f"C:\path\to\soapui-lab\reports" "C:\path\to\soapui-lab\CountryInfo-soapui-project.xml"
echo %ERRORLEVEL%
```

Options: `-s` suite, `-r` summary, `-j` JUnit XML reports, `-f` report folder, `-P` project property override. Exit code `0` when everything passes, non-zero otherwise.

Results measured locally:

| Run | Failed TestCases | Exit code |
|---|---|---|
| Nominal, mock running | 0 / 5 | `0` |
| Mock stopped | 1 / 5 (`Panne Simulée`) | `-1` |
| `-Pendpoint=http://localhost:9999` | 4 / 5 (only the mock-based test passes) | non-zero |
| Without `-P` again | 0 / 5: the override did not modify the project | `0` |

## CI pipeline

`.github/workflows/soapui.yml` runs on every push and pull request, weekly on a schedule, and on demand:

1. Installs Java 17 and SoapUI 5.10.1 (cached between runs).
2. Starts the MockService in the background and waits until it serves its WSDL.
3. Runs the suite with `testrunner.sh` and JUnit reports. A manual run can override the endpoint.
4. **Guard step**: runs the suite again with an unreachable endpoint and checks that *every* real-service TestCase fails. A step that kept a hard-coded URL would stay green while testing the wrong environment; this check turns that silent false positive into a red build.
5. Publishes the JUnit results and uploads the reports and logs as artifacts.

The weekly run also watches the public service itself: if its behaviour or contract changes, Schema Compliance and the business assertions will report it.

## Findings

- **Business errors come back as text in a successful response.** `CapitalCity(XX)` returns HTTP 200, no SOAP Fault, a schema-valid response, and `CapitalCityResult` = `Country not found in the database`. A client cannot tell a capital from an error message by structure. The negative test asserts the current behaviour (no Fault, schema-compliant, exact message), so a change of contract will show up as a failure.
- **Technology disclosure.** Response headers expose `Server: Microsoft-IIS/10.0` and `Web-Service: DataFlex 19.1`, a classic finding in a security review.
- **Data normalisation.** The service returns `Brasilia` without the accent: expected values must follow the data as stored.
- **A green test can test the wrong thing.** During the environment-override exercise, the data-driven TestCase stayed green with an unreachable endpoint: its disabled steps are independent copies and still held the hard-coded URL. Only the deliberate negative run revealed it, which is why the pipeline now runs that check on every build.
- **"Failed without assertions" is not the same as a failed assertion.** When the endpoint is unreachable, the summary reports failed TestCases with `Total Failed Assertions: 0`. The exit code carries the verdict.

## SoapUI pitfalls worth knowing

SoapUI references steps, properties, mock responses and MockServices by free-text name, and a wrong name rarely raises a clear error:

- a missing property expands to an empty string;
- a renamed step makes a Groovy script fail with a `NullPointerException` on `getTestStepByName`;
- `mockservicerunner -m` with a wrong MockService name prints `Started 0 runners` and exits after one second.

A naming convention from day one, and a negative run whenever a parameter is introduced, prevent most of these.

## Karate equivalents

| Karate | SoapUI |
|---|---|
| `Scenario` | TestCase |
| `match` | Assertion on a step |
| `def x = response...` | Property Transfer, or `${Step#Response#xpath}` |
| `karate-config.js` + `karate.env` | project properties + `-P` |
| `Scenario Outline` + `Examples` | Groovy loop (Open Source) or DataSource (ReadyAPI) |
| embedded JavaScript | Groovy |
| Karate mock | MockService |

See also [karate-api-lab](https://github.com/lionel-daigremont/karate-api-lab) for REST API chaining with Karate.

## Limitations

- The real-service tests depend on a public third-party service, outside my control: if it is down, those TestCases fail for reasons unrelated to the suite.
- The data-driven list is inline in the Groovy step; a CSV file would be the next step for larger data sets.
