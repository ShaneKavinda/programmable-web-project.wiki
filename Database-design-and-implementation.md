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

### Users Table

Users table includes the necessary data for storing the users information. First and last name, email and password are required from the user. A unique Id will be assigned to the user. User will also be assigned a role (user/admin) that affects given users permissions on the system. Created_at and updated_at are system generated timestamps of given events.

|       **Name**        |    **Type**    |       **Restrictions**        |        **Description**        |  **Characteristics**  |       **Links**       |
|:---------------------:|:--------------:|:-----------------------------:|:-----------------------------:|:---------------------:|:---------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute  | Uniquenes, default... | keys and foreign keys |
|          id           |      UUID      |               -               | Unique idenifier for the user |      Primary key      |           -           | 
|       firstName       |    varchar     |           Not Null            |       User's first name       |           -           |           -           | 
|       lastName        |    varchar     |           Not Null            |       User's last name        |           -           |           -           | 
|         email         |    varchar     |           Not Null            |     User's email address      |        Unique         |           -           | 
|     password_hash     |    varchar     |           Not Null            |    Hashed password string     |           -           |           -           | 
|         role          |     enum       |      'admin', 'customer'      |    User's permission level    |           -           |           -           | 
|      created_at       |   timestamp    |               -               |     Account creation date     |           -           |           -           | 
|      updated_at       |   timestamp    |               -               |     Account updated date      |           -           |           -           | 

### Bookings Table

Bookings table includes the data that is linked to a specific flight booking that the user has made. A unique id is generated for each booking. Created_at and updated_at are system generated timestamps. User_id is linked to a single user defined in the Users table. Flight_id similarly linked to a certain flight assigned to a booking. Total_price and booking_status are informative fields displayed to the user. Note that a single booking that include multiple tickets.

|       **Name**        |    **Type**    |           **Restrictions**           |       **Description**        |  **Characteristics**  |         **Links**         |
|:---------------------:|:--------------:|:------------------------------------:|:----------------------------:|:---------------------:|:-------------------------:|
| Name of the attribute | Attribute type |    Values that the type can take     | Description of the attribute | Uniquenes, default... |   keys and foreign keys   |
|          id           |      UUID      |                  -                   |  Unique booking identifier   |      Primary key      |             -             | 
|        user_id        |      UUID      |                  -                   |    User who made booking     |           -           |  Foreign Key to users.id  | 
|       flight_id       |      UUID      |                  -                   |      The flight booked       |           -           | Foreign Key to flights.id | 
|        status         |    enum        | 'RESERVED', 'CONFIRMED', 'CANCELLED' |  Payment/Reservation status  |           -           |             -             | 
|      created_at       |   timestamp    |                  -                   |    Booking creation date     |           -           |             -             | 
|      updated_at       |   timestamp    |                  -                   |     Booking updated date     |           -           |             -             | 

### Tickets Table

Tickets table includes data of specific ticket. Each ticket is assigned a unique ID and tickets are connected to bookings table via booking_id field. Note that multiple tickets can connect to the same booking id. Passenger_name and passenger_passport_num are required fields from the user when making a new booking. Seat_number and price will be system generated based on the seat_class fields option. Created_at and updated_at include timestamps of given events.

|        **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |         **Links**          |
|:----------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:--------------------------:|
| Name of the attribute  | Attribute type | Values that the type can take | Description of the attribute | Uniquenes, default... |   keys and foreign keys    |
|           id           |      UUID      |               -               |   Unique ticket identifier   |      Primary key      |             -              | 
|       booking_id       |      UUID      |               -               |   Parent booking reference   |           -           | Foreign Key to bookings.id | 
|     passenger_name     |    varchar     |               -               |      Name on the ticket      |           -           |             -              | 
| passenger_passport_num |    varchar     |               -               |    Passenger ID document     |           -           |             -              | 
|      seat_number       |    varchar     |               -               |   Assigned seat (Ex: 12A)    |           -           |             -              | 
|        ticket_class    |      enum      |'ECONOMY', 'BUSINESS', 'FIRST' |   Class tier for a ticket    |           -           |             -          	  | 
|         price          |    decimal     |               -               |     Price of the ticket      |           -           |             -              | 
|       created_at       |   timestamp    |               -               |     Ticket creation date     |           -           |             -              | 
|       updated_at       |   timestamp    |               -               |     Ticket updated date      |           -           |             -              | 

### Flights Table

Fligts table includes a unique ID assigned to the given flight. The flight code is system generated identifier for the flight. Origin and destination airport as well as departure and arrival time store important flight route data and also affects what kind of flights are available for booking to the user. Base_price showcases the starting price for the ticket and flight_status displays live status data from the given flight. Created_at and updated_at are system generated timestamps.

|        **Name**        |    **Type**    |          **Restrictions**           |       **Description**        |  **Characteristics**  |         **Links**          |
|:----------------------:|:--------------:|:-----------------------------------:|:----------------------------:|:---------------------:|:--------------------------:|
| Name of the attribute  | Attribute type |    Values that the type can take    | Description of the attribute | Uniquenes, default... |   keys and foreign keys    |
|           id           |      UUID      |                  -                  |   Unique flight identifier   |      Primary key      |             -              | 
|      flight_code       |    varchar     |                  -                  |       Code (Ex: AY123)       |           -           |             -              | 
|   origin_airport       |    varchar     |                  -                  |      Departure location      |           -           |             -   			| 
| destination_airport    |    varchar     |                  -                  |       Arrival location       |           -           |             -     			| 
|       base_price       |    decimal     |                  -                  |  Starting price for ticket   |           -           |             -              | 
|       flight_status    |    enum        | 'active','inactive','started','en_route','landed', 'cancelled','delayed' |    Current flight status     |           -           |    -              | 
|       created_at       |   timestamp    |                  -                  |  Flight data creation date   |           -           |             -              | 
|       updated_at       |   timestamp    |                  -                  |   Flight data updated date   |           -           |             -              | 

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
|  Database implementation  | Shane Dalumura, Tuukka Palovaara |    4 hours     | 
|                           |                |                    | 
|                           |                |                    | 

## Use of AI
No AI was used at this section of the project