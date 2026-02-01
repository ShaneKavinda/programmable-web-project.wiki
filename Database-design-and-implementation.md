# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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

:pencil2: *The table can have the following structure*

### Users Table
|       **Name**        |    **Type**    |       **Restrictions**        |        **Description**        |  **Characteristics**  |       **Links**       |
|:---------------------:|:--------------:|:-----------------------------:|:-----------------------------:|:---------------------:|:---------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute  | Uniquenes, default... | keys and foreign keys |
|          id           |      UUID      |               -               | Unique idenifier for the user |      Primary key      |           -           | 
|       firstName       |    varchar     |           Not Null            |       User's first name       |           -           |           -           | 
|       lastName        |    varchar     |           Not Null            |       User's last name        |           -           |           -           | 
|         email         |    varchar     |           Not Null            |     User's email address      |        Unique         |           -           | 
|     password_hash     |    varchar     |           Not Null            |    Hashed password string     |           -           |           -           | 
|         role          |    varchar     |      'admin', 'customer'      |    User's permission level    |           -           |           -           | 
|      created_at       |   timestamp    |               -               |     Account creation date     |           -           |           -           | 
|      updated_at       |   timestamp    |               -               |     Account updated date      |           -           |           -           | 

### Cities Table
|       **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |       **Links**       |
|:---------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:---------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... | keys and foreign keys |
|          id           |      UUID      |               -               |    Unique city identifier    |      Primary key      |           -           | 
|         name          |    varchar     |               -               |       Name of the city       |           -           |           -           | 
|        country        |    varchar     |               -               |         Country name         |           -           |           -           | 
|      created_at       |   timestamp    |               -               |      City creation date      |           -           |           -           | 
|      updated_at       |   timestamp    |               -               |      City updated date       |           -           |           -           | 

### Bookings Table
|       **Name**        |    **Type**    |           **Restrictions**           |       **Description**        |  **Characteristics**  |         **Links**         |
|:---------------------:|:--------------:|:------------------------------------:|:----------------------------:|:---------------------:|:-------------------------:|
| Name of the attribute | Attribute type |    Values that the type can take     | Description of the attribute | Uniquenes, default... |   keys and foreign keys   |
|          id           |      UUID      |                  -                   |  Unique booking identifier   |      Primary key      |             -             | 
|        user_id        |      UUID      |                  -                   |    User who made booking     |           -           |  Foreign Key to users.id  | 
|       flight_id       |      UUID      |                  -                   |      The flight booked       |           -           | Foreign Key to flights.id | 
|        status         |    varchar     | 'RESERVED', 'CONFIRMED', 'CANCELLED' |  Payment/Reservation status  |           -           |             -             | 
|      created_at       |   timestamp    |                  -                   |    Booking creation date     |           -           |             -             | 
|      updated_at       |   timestamp    |                  -                   |     Booking updated date     |           -           |             -             | 

### Airports Table
|       **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |        **Links**         |
|:---------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:------------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... |  keys and foreign keys   |
|          id           |      UUID      |               -               |  Unique airport identifier   |      Primary key      |            -             | 
|         name          |    varchar     |               -               |   Full name of the airport   |           -           |            -             | 
|         code          |   varchar(3)   |      3 letters (Ex: HEL)      |      IATA airport code       |           -           |            -             | 
|        city_id        |      UUID      |               -               |   ID of the city location    |           -           | Foreign Key to cities.id | 
|      created_at       |   timestamp    |               -               |    Airport creation date     |           -           |            -             | 
|      updated_at       |   timestamp    |               -               |     Airport updated date     |           -           |            -             | 

### Tickets Table
|        **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |         **Links**          |
|:----------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:--------------------------:|
| Name of the attribute  | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... |   keys and foreign keys    |
|           id           |      UUID      |               -               |   Unique ticket identifier   |      Primary key      |             -              | 
|       booking_id       |      UUID      |               -               |   Parent booking reference   |           -           | Foreign Key to bookings.id | 
|     passenger_name     |    varchar     |               -               |      Name on the ticket      |           -           |             -              | 
| passenger_passport_num |    varchar     |               -               |    Passenger ID document     |           -           |             -              | 
|      seat_number       |    varchar     |               -               |   Assigned seat (Ex: 12A)    |           -           |             -              | 
|        class_id        |      UUID      |               -               |   Class tier for a ticket    |           -           |      plane_classes.id      | 
|         price          |    decimal     |               -               |     Price of the ticket      |           -           |             -              | 
|       created_at       |   timestamp    |               -               |     Ticket creation date     |           -           |             -              | 
|       updated_at       |   timestamp    |               -               |     Ticket updated date      |           -           |             -              | 

### Flights Table
|        **Name**        |    **Type**    |          **Restrictions**           |       **Description**        |  **Characteristics**  |         **Links**          |
|:----------------------:|:--------------:|:-----------------------------------:|:----------------------------:|:---------------------:|:--------------------------:|
| Name of the attribute  | Attribute type |    Values that the type can take    | Description of the attribute | Uniquenes, default... |   keys and foreign keys    |
|           id           |      UUID      |                  -                  |   Unique flight identifier   |      Primary key      |             -              | 
|      flight_code       |    varchar     |                  -                  |       Code (Ex: AY123)       |           -           |             -              | 
|   origin_airport_id    |      UUID      |                  -                  |      Departure location      |           -           | Foreign Key to airports.id | 
| destination_airport_id |      UUID      |                  -                  |       Arrival location       |           -           | Foreign Key to airports.id | 
|        plane_id        |      UUID      |                  -                  |   Aircraft used for flight   |           -           |  Foreign Key to planes.id  | 
|       base_price       |    decimal     |                  -                  |  Starting price for ticket   |           -           |             -              | 
|         status         |    varchar     | 'scheduled', 'delayed', 'cancelled' |    Current flight status     |           -           |             -              | 
|       created_at       |   timestamp    |                  -                  |  Flight data creation date   |           -           |             -              | 
|       updated_at       |   timestamp    |                  -                  |   Flight data updated date   |           -           |             -              | 


### Plane_classes Table
|       **Name**        |    **Type**    |       **Restrictions**        |         **Description**         |  **Characteristics**  |        **Links**         |
|:---------------------:|:--------------:|:-----------------------------:|:-------------------------------:|:---------------------:|:------------------------:|
| Name of the attribute | Attribute type | Values that the type can take |  Description of the attribute   | Uniquenes, default... |  keys and foreign keys   |
|          id           |      UUID      |               -               |     Unique class config ID      |      Primary key      |            -             | 
|       plane_id        |      UUID      |               -               | The plane this class belongs to |           -           | Foreign Key to planes.id | 
|      class_name       |    varchar     |     'Economy', 'Business'     |     Name of the class tier      |           -           |            -             | 
|   price_multiplier    |    decimal     |               -               |    Multiplier for base price    |           -           |            -             | 
| baggage_allowance_kg  |    integer     |               -               |    Max weight per passenger     |           -           |            -             | 
|      seat_config      |      enum      |               -               |       Grid layout for UI        |           -           |            -             | 
|      created_at       |   timestamp    |               -               |  Plane class data created date  |           -           |            -             | 
|      updated_at       |   timestamp    |               -               |  Plane class data updated date  |           -           |            -             | 

### Planes Table
|       **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |       **Links**       |
|:---------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:---------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... | keys and foreign keys |
|          id           |      UUID      |               -               |   Unique plane identifier    |      Primary Key      |           -           | 
|         model         |    varchar     |               -               |    Model of the aircraft     |           -           |           -           | 
|     manufacturer      |    varchar     |               -               | Company that built the plane |           -           |           -           | 
|      total_seats      |    integer     |               -               |   Total passenger capacity   |           -           |           -           | 
|      created_at       |   timestamp    |               -               |   Plane data creation date   |           -           |           -           | 
|      updated_at       |   timestamp    |               -               |   Plane data updated date    |           -           |           -           | 


### Crew Table
|       **Name**        |    **Type**    |           **Restrictions**            |       **Description**        |  **Characteristics**  |       **Links**       |
|:---------------------:|:--------------:|:-------------------------------------:|:----------------------------:|:---------------------:|:---------------------:|
| Name of the attribute | Attribute type |     Values that the type can take     | Description of the attribute | Uniquenes, default... | keys and foreign keys |
|          id           |      UUID      |                   -                   | Unique table data identifier |      Primary key      |           -           | 
|         name          |    varchar     |                   -                   | Full name of the crew member |           -           |           -           | 
|         role          |    varchar     |   'Pilot', 'Co-Pilot', 'Attendant'    |          Job title           |           -           |           -           | 
|    license_number     |    varchar     |                   -                   |       Certification ID       |        Unique         |           -           | 
|      created_at       |   timestamp    |               -               |   Crew data creation date    |           -           |           -           | 
|      updated_at       |   timestamp    |               -               |    Crew data updated date    |           -           |           -           | 

### Flight_crew_assignments Table (junction table)
|       **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |         **Links**         |
|:---------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:-------------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... |   keys and foreign keys   |
|       flight_id       |      UUID      |               -               |     The assigned flight      |           -           | Foreign Key to flights.id | 
|        crew_id        |      UUID      |               -               |   The assigned crew member   |           -           |  Foreign Key to crew.id   |
## Database Diagram
![Flight System Database Diagram](uploads/flight_system_db_final.png)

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

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|         **Task**          |  **Student**   | **Estimated time** |
|:-------------------------:|:--------------:|:------------------:|
| Database Design Wiki Page |  Can Baturlar  |      4 hours       | 
|  Database Design Diagram  | Can Baturlar, Shane Dalumura, Tuukka Palovaara  |      3 hours       | 
|                           |                |                    | 
|                           |                |                    | 
|                           |                |                    | 