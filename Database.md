# Important information for Deadline 2

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:

<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: _The table can have the following structure_

## 1- SHIPMENT model

This is the main entity in the system. It represents one transport trip and holds all the key details like the cargo name, route, and the allowed temperature range. Everything else (readings, alerts) is linked to a shipment.

| **Name**          | **Type** | **Restrictions** | **Description** | **Characteristics** | **Relations** |
| :---------------- | :------- | :--------------- | :-------------- | :------------------ | :------------ |
| `id`              | Integer  | -                | Shipment ID     | Primary Key         | -             |
| `name`            | String   | Max 100 chars    | Name of cargo   | Not Null            | -             |
| `origin`          | String   | Max 50 chars     | Start location  | Not Null            | -             |
| `destination`     | String   | Max 50 chars     | End location    | Not Null            | -             |
| `status`          | String   | Max 20 chars     | Current state   | Default: 'active'   | -             |
| `min_temperature` | Float    | -                | Min safe temp   | Default: -25.0      | -             |
| `max_temperature` | Float    | -                | Max safe temp   | Default: -18.0      | -             |
| `created_at`      | DateTime | -                | Creation time   | Default: Now        | -             |

## 2- READING model

A single data point sent by the sensor on a truck. It gets the temperature and humidity at a specific time during a shipment.

| **Name**      | **Type** | **Restrictions** | **Description** | **Characteristics** | **Relations**             |
| :------------ | :------- | :--------------- | :-------------- | :------------------ | :------------------------ |
| `id`          | Integer  | -                | Reading ID      | Primary Key         | -                         |
| `temp`        | Float    | -                | Temperature     | Not Null            | -                         |
| `humidity`    | Float    | -                | Humidity %      | Nullable            | -                         |
| `shipment_id` | Integer  | -                | Shipment ID     | Nullable            | FK to Shipment (SET NULL) |
| `ts`          | DateTime | -                | Time recorded   | Default: Now        | -                         |

## 3- ALERT model

It is created automatically when a reading goes outside the shipment's restricted temperature range. It tracks the severity and whether it is resolved yet.

| **Name**      | **Type** | **Restrictions** | **Description** | **Characteristics** | **Relations**             |
| :------------ | :------- | :--------------- | :-------------- | :------------------ | :------------------------ |
| `id`          | Integer  | -                | Alert ID        | Primary Key         | -                         |
| `msg`         | String   | Max 200 chars    | Error message   | Nullable            | -                         |
| `severity`    | String   | Max 20 chars     | Urgency         | Default: 'warning'  | -                         |
| `is_resolved` | Boolean  | True/False       | Status          | Default: False      | -                         |
| `shipment_id` | Integer  | -                | Shipment ID     | Nullable            | FK to Shipment (SET NULL) |
| `reading_id`  | Integer  | Unique           | Reading ID      | Nullable            | FK to Reading (SET NULL)  |
| `created_at`  | DateTime | -                | Time created    | Default: Now        | -                         |

## 4. AUDITLOG model

Keeps a record of important actions in the system, like changing safety thresholds or resolving an alert. Useful for knowing what happened and when.

| **Name**  | **Type** | **Restrictions** | **Description** | **Characteristics** | **Relations** |
| :-------- | :------- | :--------------- | :-------------- | :------------------ | :------------ |
| `id`      | Integer  | -                | AuditLog ID     | Primary Key         | -             |
| `action`  | String   | Max 50 chars     | Action type     | Nullable            | -             |
| `details` | String   | Max 200 chars    | Event details   | Nullable            | -             |
| `ts`      | DateTime | -                | Time recorded   | Default: Now        | -             |

```mermaid
erDiagram
    Shipment ||--o{ Reading : "has many"
    Shipment ||--o{ Alert : "has many"
    Reading ||--o| Alert : "triggers (1-to-1)"

    Shipment {
        int id PK
        string name
        string status
        float min_temperature
        float max_temperature
        datetime created_at
    }

    Reading {
        int id PK
        float temp
        float humidity
        int shipment_id FK
        datetime ts
    }

    Alert {
        int id PK
        string msg
        string severity
        boolean is_resolved
        int shipment_id FK "Code says: SET NULL"
        int reading_id FK "Code says: SET NULL"
        datetime created_at
    }

    AuditLog {
        int id PK
        string action
        string details
        datetime ts
    }
```

:pencil2: _Do not forget to include a diagram presenting the relations_

---

## Database implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

# Use of AI

---

- Copilot was used to ensure that [initdb.sh](https://github.com/bitwisesajjad/ChillSense/blob/main/postgres/init/initdb.sh) is compatible with [models.py](https://github.com/bitwisesajjad/ChillSense/blob/main/src/models.py), and for debugging (e.g. Update id sequences to prevent conflicts with future inserts)
- AI was used to proofread and correct typos

---

# Resources allocation

|                        **Task**                         |            **Student**             | **Estimated time** |
| :-----------------------------------------------------: | :--------------------------------: | :----------------: |
|                       Discussion                        | Hieu Nguyen and Sajjad Ghaeminejad |      2 hours       |
| Research: SQL constraints and relationships (NULL, FKs) |         Sajjad Ghamienjad          |     3.5 hours      |
|            Wiki Documentation (model tables)            |         Sajjad Ghamienjad          |     1.5 hours      |
|                       Review code                       |            Hieu Nguyen             |      3 hours       |
|        Review knowledge, then code and fix bugs         |            Hieu Nguyen             |     4.5 hours      |
|             Review and Update Deliverable 2             |            Hieu Nguyen             |     1.5 hours      |
