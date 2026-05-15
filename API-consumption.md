# Important information for Deadline 5

# RESTful Client

## Client application description

### Overview

The ChillSense client is a static web dashboard built for logistics managers
who oversee cold-chain shipments. The trucks transporting temperature-sensitive
goods (vaccines, frozen food, fresh produce) carry IoT sensors that report
temperature and humidity readings. When a reading drifts outside the safe
range defined for a shipment, the cargo is at risk and someone needs to act
on it.

The client gives a manager three things in one place: a high-level dashboard
that shows how many shipments are running and how many have unresolved alerts,
a map view that color-codes routes by alert status so problems are visible at
a glance, and a per-shipment detail page with a temperature chart, full
reading history, alert log, and a sensor simulator for demoing what happens
when a violation occurs.

The client is a pure HTML + ES module JavaScript application. There is no
build step, no framework, and no server-side rendering. All HTML is served
statically and every piece of dynamic behavior is implemented in the browser
using `fetch()` calls against the ChillSense REST API.

#### API resources and methods used by the client

| Resource                               | Method | Used by                        | Purpose                                                                                                        |
| -------------------------------------- | ------ | ------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `/api/shipments`                       | GET    | Dashboard, Map                 | List all shipments for the summary bar, table, and map polylines                                               |
| `/api/shipments`                       | POST   | Dashboard                      | Create a new shipment from the inline form                                                                     |
| `/api/shipments/{id}`                  | GET    | Detail page                    | Load one shipment's metadata for the overview card                                                             |
| `/api/shipments/{id}/readings`         | GET    | Detail page, Map               | Load the readings for the chart, the readings table, and to find the latest temperature shown on the map popup |
| `/api/shipments/{id}/readings`         | POST   | Detail page (sensor simulator) | Send a safe / violation reading on demand for the demo                                                         |
| `/api/shipments/{id}/alerts`           | GET    | Dashboard, Map, Detail page    | Count unresolved alerts per shipment and list them on the detail page                                          |
| `/api/shipments/{id}/alerts/{alertId}` | PUT    | Detail page                    | Resolve an alert from the alerts table                                                                         |

DELETE on shipments is not used by the client. The DELETE endpoint requires
the admin API key, and we deliberately do not handle credentials in the
browser. Admin operations are out of scope for the manager-facing UI.

### Functional requirements

The client supports seven use cases. The diagram below shows the actors and
the use cases each one participates in. The "Logistics manager" actor
covers everything done from the browser. The "Sensor (IoT)" actor represents
the mock-sensor service that pushes readings into the API independently of
the client. The simulator on the detail page is a manual stand-in for the
sensor.

![Use case diagram](client/diagrams/use_case.svg)

| Use case             | API resource(s) used                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| View shipments       | `GET /api/shipments`, `GET /api/shipments/{id}/alerts` (per shipment, to count unresolved alerts) |
| Create shipment      | `POST /api/shipments`                                                                             |
| View map             | `GET /api/shipments`, `GET /api/shipments/{id}/alerts`, `GET /api/shipments/{id}/readings`        |
| View shipment detail | `GET /api/shipments/{id}`, `GET /api/shipments/{id}/readings`, `GET /api/shipments/{id}/alerts`   |
| Resolve alert        | `PUT /api/shipments/{id}/alerts/{alertId}` with `is_resolved: true`                               |
| Simulate reading     | `POST /api/shipments/{id}/readings` (the API auto-creates an alert if the temp is out of range)   |
| Send sensor reading  | `POST /api/shipments/{id}/readings` (this is what the mock-sensor actor does, same endpoint)      |

## Client design

### GUI layout

The client has three pages, all sharing a common top navigation bar. The
diagram below shows the main layout zones for each page in wireframe form.

![GUI layout](client/diagrams/gui_layout.svg)

**Dashboard (`index.html`)**: a summary bar with four stat cards (total
shipments, active, unresolved alerts, latest alert message), followed by a
shipments table with status badges and an alert-count pill, followed by a
collapsible "New shipment" form.

**Map (`map.html`)**: a full-page Leaflet map. Each shipment is drawn as a
polyline between its origin and destination, colored green when safe and
red when there are unresolved alerts. Clicking a route or its endpoint
markers opens a popup with the shipment name, route, status, latest
temperature, and a link to the detail page. A legend in the bottom right
explains the color coding.

**Shipment detail (`shipment.html?id=N`)**: a breadcrumb back to the
dashboard, an overview card with the shipment metadata, a Chart.js line
chart of the temperature history with horizontal threshold lines for the
min/max range, a readings table (newest first), an alerts table with a
"Resolve" button per row, and a sensor simulator card with three buttons
that send a safe reading, a violation reading, or a custom value.

The visual style is light and minimal, inspired by Vercel's design language.
Borders are `#eaeaea`, the single accent color is `#009966`, and typography
uses Geist (sans) and Geist Mono (numbers and timestamps).

### Screen workflow

The diagram below shows how a user navigates between the three pages and
what in-page actions are available on each. Solid arrows mean navigation,
dashed lines mean an action panel belongs to the page above it.

![Screen workflow](client/diagrams/screen_workflow.svg)

The expected flow during a normal session: the user lands on the dashboard,
spots a shipment with unresolved alerts in the summary bar, clicks the
shipment row to open the detail page, reviews the temperature chart and
alerts list, clicks "Resolve" on the alert, and either goes back to the
dashboard via the breadcrumb or jumps to the map via the top nav. The
"Map" view is also useful as a starting point because it makes problem
shipments visible at a glance through the red routes.

Inside a page, two kinds of in-page actions are supported. On the
dashboard, the user can toggle the "New shipment" form and submit it,
which posts to the API and refreshes the table. On the detail page, the
user can resolve alerts and send simulated readings, both of which trigger
an immediate refresh of the affected tables and chart.

## Client implementation

The client lives in the `client/` folder of the project repository. It is
a static site, so deployment is just hosting the folder behind any HTTP
server. For development we use `python -m http.server`, for production it
will be served from the same NGINX instance that fronts the API on the
Google Cloud VM.

The folder is structured one HTML file per page, one matching JS module
per page, plus a single shared `api.js` module that every page imports.
Render functions and pure helpers (URL parsing, color picking, summary
counting) are exported separately from the page bootstrap code so they
can be unit-tested. The `tests/` folder contains four browser-based
test pages with 63 tests in total, covering URL construction, error
handling on every fetch call, data shaping for the chart and summary bar,
and the render output of every table, badge, and popup.

Set up, run, and configuration instructions are in
[client/client-README.md](https://github.com/bitwisesajjad/ChillSense/blob/main/client/client_README.md).
The same file documents the single line in `client/api.js` that needs changing when pointing the
client at the production VM rather than localhost.

### Screenshots

**Dashboard**: summary bar showing 3 total shipments, 3 active, 1
unresolved alert, and the latest alert message. The shipments table
shows status badges and an alert count pill on the row that has the
unresolved alert.

![Screen workflow](client/dashboard.png)

**Map view**: routes drawn between origin/destination cities, colored
green when safe and red when there are unresolved alerts, with a popup
opened on the Pfizer shipment showing latest temp and alert count.

![Screen workflow](client/map.png)

**Shipment detail**: full detail page for shipment #1 (Truck-001 /
Pfizer). The temperature chart shows the readings with the min/max
threshold lines, the readings table is sorted newest first, the alerts
table has a resolved and an unresolved alert with the Resolve button, and
the sensor simulator card sits at the bottom.

![Screen workflow](client/shipment_details.png)

## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: **Attribution for auxiliary service implementation**

Related auxiliary-service documentation (for VScode):

- [Alert Dispatcher README](../ChillSense/ALERT_DISPATCHER_README.md)
- [Alert Dispatcher Operations Guide](../ChillSense/ALERT_DISPATCHER_OPERATIONS.md)

Related auxiliary-service documentation (for browsers):

- [Alert Dispatcher README](https://github.com/bitwisesajjad/ChillSense/blob/main/ALERT_DISPATCHER_README.md)
- [Alert Dispatcher Operations Guide](https://github.com/bitwisesajjad/ChillSense/blob/main/ALERT_DISPATCHER_OPERATIONS.md)

"Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI":

---

# Use of AI

- I collaborated with GitHub Copilot in all tasks for the auxiliary service.
- I used Copilot as a partner to discuss ideas and cross-check work from service design, database work, implementation, testing, and reporting.
- For examples:
  - For design phase, Copilot double-checks the architecture and database e.g., reminding me of the existence of the `Alert.is_resolved` field in models/tables.
  - For testing and `openapi.yaml`, Copilot mainly generates code, I'm mainly a reviewer during this phase.
  - For CI/CD: Copilot makes code based on my outline, I'm mainly a reviewer at this phase.
  - For report: correct typos, make my ideas clearer and smoother

Claude ai was used as a coding assistant when doing the client work. To be specific about what that covered:

- **JavaScript**: Claude helped draft and refactor parts of `api.js`,
  `index.js`, `map.js` and `shipment.js`. The overall structure (one
  fetch helper per endpoint, page scripts that import from `api.js`,
  render functions kept separate from fetch logic) was decided first,
  then Claude was used to fill in implementations and suggest cleaner
  versions of code I had already written. Every change was read,
  adjusted, and tested before being kept.
- **Test design**: tests were written first using TDD. Claude helped
  shape the browser-based test harness (the green/red row UI, how to
  stub `window.fetch`) and was used as a sounding board for which
  cases to cover per module. The actual assertions and the list of
  what each test checks were decided based on the API contract and
  the rubric, not generated wholesale.
- **Diagrams**: the three SVGs in `diagrams/` (use case, GUI layout,
  screen workflow) were generated with Claude and then fixed
  by describing visual issues (overlapping labels, line routing,
  spacing) until the layout looked right. Typical prompts were things like
  "fix the label overlap in this SVG".
  ***

# Resources allocation

|                                                    **Task**                                                     | **Student** | **Estimated time** |
| :-------------------------------------------------------------------------------------------------------------: | :---------: | :----------------: |
|          Client dashboard (`index.html`, `index.js`, summary bar, shipments table, new-shipment form)           |   Sajjad    |         4h         |
|                  Map view (`map.html`, `map.js`, Leaflet integration, route coloring, popups)                   |   Sajjad    |         3h         |
| Shipment detail page (`shipment.html`, `shipment.js`, Chart.js chart, readings/alerts tables, sensor simulator) |   Sajjad    |         5h         |
|                     Shared `api.js` module (one fetch helper per endpoint, error handling)                      |   Sajjad    |         1h         |
|       Client browser test suite (4 test pages, 63 tests covering API calls, render functions, edge cases)       |   Sajjad    |         3h         |
|                             Wiki diagrams, Client `README.md` and DL5 wiki content                              |   Sajjad    |         4h         |
|                                        Auxiliary service implementation                                         |    Hieu     |  ~2 working days   |
|                                         Review, and support client side                                         |    Hieu     |        ~4h         |
|                                                     Report                                                      |    Hieu     |        ~2h         |
