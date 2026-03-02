# Important information for Deadline 3

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment.

</bloquote>

</details>

---

:pencil2: _List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning_

|    Resource name     |       Resource url        |              Resource description               | Supported Methods | Implemented |
| :------------------: | :-----------------------: | :---------------------------------------------: | :---------------: | :---------: |
| API Root (Blueprint) |           /api            | API entry point (prefix for all REST resources) |         -         |     Yes     |
|     Health Check     |          /health          |           Basic service health check            |        GET        |     Yes     |
| Shipments Collection |      /api/shipments       |   List all shipments / Create a new shipment    |     GET, POST     |     Yes     |
|    Shipment Item     | /api/shipments/<shipment> | Retrieve / Update / Delete a specific shipment  | GET, PUT, DELETE  |     Yes     |
| Readings Collection  | /api/shipments//readings  |       List/Create readings for a shipment       |     GET, POST     |     Yes     |
|     Reading Item     | /api/shipments//readings  |      Retrieve / Update a specific reading       |     GET, PUT      |     Yes     |

---

## Basic implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

### RESTful API testing

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>  
<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

:pencil2: _Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests._

### Functional Testing Reflection

We implemented a functional ing script using **pytest** and Flask’s test client to verify that all of our methods of Shipments and Readings resources work correctly.

The tests simulate real HTTP requests to the API endpoints and validate the following cases:

- Correct HTTP status codes
- Correct JSON response structure
- Presence of the `Location` header for `201 Created`
- Proper handling of invalid requests

Both successful and failing scenarios were tested.

#### Main issues detected thanks to functional testing

1. **Error handler signature problem**

   During testing, a `TypeError` was detected in the custom 404 error handler.  
   Flask automatically passes the error object to error handlers, but the function did not accept any parameters. After modifying the handler to accept the error argument, the issue was resolved.

2. **Application factory test configuration**

   Initially, the application factory did not allow a separate configuration for testing.  
   This made it difficult to run tests without Docker and PostgreSQL.  
   We updated `create_app()` to accept a test configuration so that tests can run using an in-memory SQLite database.

3. **Validation of error responses**

   Functional tests verified that the API correctly handles invalid requests:
   - `415 Unsupported Media Type` is returned when JSON is missing.
   - `400 Bad Request` is returned when schema validation fails.
   - `404 Not Found` is returned for non-existing resources.
   - `403 Forbidden` is returned when deleting a shipment without a valid API key.

4. **Delete operation verification**

   Our tests confirmed that after deleting a shipment, subsequent GET requests return `404 Not Found`, ensuring that the resource was properly removed from the database.

---

The functional tests help us check whether:

- All supported HTTP methods work as expected.
- Error handling behaves consistently.
- The API respects REST principles in terms of response codes and behavior.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

The ChillSense API follows REST architectural principles as described below.

---

## 1. Addressability

Each resource is uniquely identified by a URI. The API exposes the following resource URIs:

- `/api/shipments`
- `/api/shipments/<shipment>`
- `/api/shipments/<shipment>/readings`
- `/api/shipments/<shipment>/readings/<reading>`

Shipments and readings are treated as separate resources. Readings are nested under shipments to reflect the logical relationship between them. Each individual resource can be directly accessed using its URI.

---

## 2. Uniform Interface

The API uses HTTP methods consistently and according to REST principles.

### Shipments Collection

- `GET /api/shipments` Retrieve all shipments
- `POST /api/shipments` Create a new shipment

### Shipment Item

- `GET /api/shipments/<shipment>` Retrieve a specific shipment
- `PUT /api/shipments/<shipment>` Update a shipment
- `DELETE /api/shipments/<shipment>` Delete a shipment

### Readings Collection

- `GET /api/shipments/<shipment>/readings` Retrieve readings of a shipment
- `POST /api/shipments/<shipment>/readings`Create a reading for a shipment

### Reading Item

- `GET /api/shipments/<shipment>/readings/<reading>` Retrieve a reading
- `PUT /api/shipments/<shipment>/readings/<reading>` Update a reading

Each HTTP method has a clear and consistent responsibility across resources.

---

## 3. Statelessness

The API is stateless:

- Each request contains all the information needed to process it.
- The server does not store session data between requests.
- Resource identification is handled through URL parameters.
- Authentication (for DELETE operations) is handled using a request header (`Shipmenthub-Api-Key`) without maintaining server-side sessions.

---

## 4. Connectedness

When new resources are created using `POST`, the API returns:

- `201 Created`
- A `Location` header pointing to the URI of the newly created resource.

---

## 5. Proper Use of HTTP Status Codes

The API returns appropriate HTTP status codes:

- `200 OK` → Successful retrieval or update
- `201 Created` → Successful creation
- `204 No Content` → Successful deletion
- `400 Bad Request` → Invalid input (e.g., schema validation errors)
- `403 Forbidden` → Missing or invalid API key
- `404 Not Found` → Resource does not exist
- `415 Unsupported Media Type` → Missing or invalid JSON body

---

## 6. JSON Representation

All resources are represented using JSON.

- Request bodies must be valid JSON.
- Responses return JSON objects or arrays.
- Input data is validated using JSON schema validation before being stored.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: _Write your text here_

- 2 converters have been defined:
  - `ShipmentConverter`: converts `shipment_id` on the URL into a `Shipment object`.
  - `ReadingConverter`: converts `reading_id` on URL into `Reading object`.
- URLs using converters:
  - /shipments/shipment:shipment: converts `shipment_id` to a `Shipment object`.
  - /shipments/shipment:shipment/readings: converts `shipment_id` to a `Shipment object`.
  - /shipments/shipment:shipment/readings/reading:reading: both shipment and reading use converters. It converts `shipment_id` and `reading_id` to `objects`.
- Benefits: helps to make code shorter, reduces duplication of methods. Reduces manual error handling.
- Trade-off: can make the code harder to read for new developers

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: _Write your text here_

- The APIs use JSON Schema to validate input data for the resources: Shipment and Reading. Each model has a static `json_schema()` function that returns the schema for validation.
- The required fields are clearly specified:
  - Shipment: name, origin, and destination are mandatory.
  - Reading: temp and shipment_id are mandatory.
- And the data types of each field are clearly defined as string, number etc.
- Reasons for choosing validation: ensures data is valid before adding to the database, facilitates debugging with detailed error codes for both developers and clients.
- Comment: Pydantic maybe a good alternative to consider.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: _Write your text here_

- The system uses Flask-Caching with FileSystemCache to store server-side cache. The cache is configured in `src/__init__.py`:
  - CACHE_TYPE = "FileSystemCache"
  - CACHE_DIR = instance/cache
- This helps increase performance for GET endpoints, reducing database query load.
- `GET /api/shipments` uses cache. Because the shipment list is frequently queried and doesn't require constant updates from the sensors, caching helps reduce the load on the database.
- Manual Cache Clearing: when data changes occur (POST, PUT, DELETE), the cache will be manually cleared using the _clear_cache() function.
---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: _Write your text here_

- Each API Key can be associated with a specific shipment or as an admin key (full privileges). We are currently focusing on endpoints requiring changes to database data:
  - Deleting a shipment: Only allowed with the admin API Key.
  - API Key is sent via header (Shipmenthub-Api-Key: <API_KEY>) for authentication.
- Reasons for choosing API Keys: simple, easy to deploy for small systems, and easy to manage access rights.
- API Key Distribution Plan:
  - API Keys will be generated and stored in the database upon system initialization
  - Users will receive API Keys via email, SMS, or the management UI (not implemented yet).

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how.

---
We used AI as a proofreading tool to correct typos.
And to fix something in cache. Because our project structure differs from exercise 2, so it needs something else like `cache.init_app(app)`; and does not need `page` in cache key, since our project currently get all `shipments` from db instead of pagination.

# Resources allocation

|                                                         **Task**                                                          |            **Student**            | **Estimated time** |
| :-----------------------------------------------------------------------------------------------------------------------: | :-------------------------------: | :----------------: |
|                                                           ....                                                            | Sajjad Ghaminejad and Hieu Nguyen |       2 hours      |
| Improved code quality and refactored duplicate logic (pylint fixes, docstrings, removed unused imports, reduced warnings) |         Sajjad Ghaminejad         |       2 hours      |
|                       Implemented Readings API (GET, POST, PUT) with validation and DB integration                        |        Sajjad Ghaeminejad         |       5 hours      |
|                    Implemented Shipment API (GET, POST, PUT, DELETE) with full CRUD and error handling                    |        Sajjad Ghaeminejad         |       7 hours      |
|                  Dockerized API application and configured PostgreSQL integration and DB initialization                   |        Sajjad Ghaeminejad         |     2.5 hours      |
|                Implemented functional tests for Shipments and Readings APIs with full error-case coverage                 |        Sajjad Ghaeminejad         |      10 hours      |
|                              Review code, improve code, support tasks plan to keep on track                               |            Hieu Nguyen            |    10.5 hours      |
|                              Updated db_init, and do extras task in this phase, improve code                              |            Hieu Nguyen            |      11 hours      |
