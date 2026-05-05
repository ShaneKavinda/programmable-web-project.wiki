# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<blockquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</blockquote>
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

<blockquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</blockquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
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

</blockquote>

</details>

---

### Users Table

Users table includes the necessary data for storing user identity information. First name, last name and email are required from the user. A unique ID is assigned to each user. Created_at and updated_at are system generated timestamps of given events.

|       **Name**        |    **Type**    |       **Restrictions**        |        **Description**        |  **Characteristics**  |       **Links**       |
|:---------------------:|:--------------:|:-----------------------------:|:-----------------------------:|:---------------------:|:---------------------:|
| Name of the attribute | Attribute type | Values that the type can take | Description of the attribute  | Uniqueness, default... | keys and foreign keys |
|          id           |      UUID      |               -               | Unique identifier for the user |      Primary key      |           -           | 
|       firstname       |    varchar     |           Not Null            |       User's first name       |           -           |           -           | 
|       lastname        |    varchar     |           Not Null            |       User's last name        |           -           |           -           | 
|         email         |    varchar     |           Not Null            |     User's email address      |        Unique         |           -           | 
|      created_at       |   timestamp    |               -               |     Account creation date     |           -           |           -           | 
|      updated_at       |   timestamp    |               -               |     Account updated date      |           -           |           -           | 

### Bookings Table

Bookings table includes the data that is linked to a specific flight booking that the user has made. A unique id is generated for each booking. Created_at and updated_at are system generated timestamps. User_id is linked to a single user defined in the Users table. Flight_id is similarly linked to a certain flight assigned to a booking. Total_price and booking_status are informative fields displayed to the user. Note that a single booking can include multiple tickets.

|       **Name**        |    **Type**    |           **Restrictions**           |       **Description**        |  **Characteristics**  |         **Links**         |
|:---------------------:|:--------------:|:------------------------------------:|:----------------------------:|:---------------------:|:-------------------------:|
| Name of the attribute | Attribute type |    Values that the type can take     | Description of the attribute | Uniqueness, default... |   keys and foreign keys   |
|          id           |      UUID      |                  -                   |  Unique booking identifier   |      Primary key      |             -             | 
|        user_id        |      UUID      |                  -                   |    User who made booking     |           -           |  Foreign Key to users.id  | 
|       flight_id       |      UUID      |                  -                   |      The flight booked       |           -           | Foreign Key to flights.id | 
|      total_price      |   decimal      |               Not Null               |    Total price of booking    |           -           |             -             | 
|    booking_status     |    enum        | 'booked', 'paid', 'cancelled', 'refunded' |  Payment/Reservation status  | Default: 'booked'     |             -             | 
|      created_at       |   timestamp    |                  -                   |    Booking creation date     |           -           |             -             | 
|      updated_at       |   timestamp    |                  -                   |     Booking updated date     |           -           |             -             | 

### Tickets Table

Tickets table includes data of a specific ticket. Each ticket is assigned a unique ID and tickets are connected to bookings table via booking_id field. Note that multiple tickets can connect to the same booking id. Passenger first name, passenger last name and passenger_passport_num are required fields from the user when making a new booking. Seat_num and price are generated based on the booking data and selected seat_class option. Created_at and updated_at include timestamps of given events.

|        **Name**        |    **Type**    |       **Restrictions**        |       **Description**        |  **Characteristics**  |         **Links**          |
|:----------------------:|:--------------:|:-----------------------------:|:----------------------------:|:---------------------:|:--------------------------:|
| Name of the attribute  | Attribute type | Values that the type can take | Description of the attribute | Uniqueness, default... |   keys and foreign keys    |
|           id           |      UUID      |               -               |   Unique ticket identifier   |      Primary key      |             -              | 
|       booking_id       |      UUID      |               -               |   Parent booking reference   |           -           | Foreign Key to bookings.id | 
|    passenger_fname     |    varchar     |           Not Null            |  Passenger first name        |           -           |             -              | 
|    passenger_lname     |    varchar     |           Not Null            |  Passenger last name         |           -           |             -              | 
| passenger_passport_num |    varchar     |               -               |    Passenger ID document     |           -           |             -              | 
|        seat_num        |    varchar     |               -               |   Assigned seat (Ex: 12A)    |           -           |             -              | 
|        flight_id       |      UUID      |               -               |   Flight linked to ticket    |           -           | Foreign Key to flights.id  | 
|         price          |    decimal     |               -               |     Price of the ticket      |           -           |             -              | 
|       created_at       |   timestamp    |               -               |     Ticket creation date     |           -           |             -              | 
|       updated_at       |   timestamp    |               -               |     Ticket updated date      |           -           |             -              | 
|       seat_class       |      enum      | 'economy', 'business', 'first' |   Class tier for a ticket    | Default: 'economy'    |             -              | 

### Flights Table

Flights table includes a unique ID assigned to the given flight. The flight code is system generated identifier for the flight. Origin and destination airport as well as departure and arrival time store important flight route data and also affects what kind of flights are available for booking to the user. Base_price showcases the starting price for the ticket and status displays live status data from the given flight. Created_at and updated_at are system generated timestamps.

|        **Name**        |    **Type**    |          **Restrictions**           |       **Description**        |  **Characteristics**  |         **Links**          |
|:----------------------:|:--------------:|:-----------------------------------:|:----------------------------:|:---------------------:|:--------------------------:|
| Name of the attribute  | Attribute type |    Values that the type can take    | Description of the attribute | Uniqueness, default... |   keys and foreign keys    |
|           id           |      UUID      |                  -                  |   Unique flight identifier   |      Primary key      |             -              | 
|      flight_code       |    varchar     |                  -                  |       Code (Ex: AY123)       |           -           |             -              | 
|   origin_airport       |    varchar     |                  -                  |      Departure location      |           -           |             -   			| 
| destination_airport    |    varchar     |                  -                  |       Arrival location       |           -           |             -     			| 
|     departure_time     |   timestamp    |                  -                  |   Predefined departure time  |           -           |             -   			| 
|      arrival_time      |   timestamp    |                  -                  |   Predefined arrival time    |           -           |             -     			| 
|       base_price       |    decimal     |                  -                  |  Starting price for ticket   |           -           |             -              | 
|         status         |    enum        | 'active','inactive','started','en_route','landed', 'cancelled','delayed' |    Current flight status     | Default: 'active'     |    -              | 
|       created_at       |   timestamp    |                  -                  |  Flight data creation date   |           -           |             -              | 
|       updated_at       |   timestamp    |                  -                  |   Flight data updated date   |           -           |             -              | 

## Database Diagram
![Flight System Database Diagram](uploads/db-diagram-final.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<blockquote>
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

</blockquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI
No AI was used at this section of the project

---

## Resources allocation 
|         **Task**          |  **Student**   | **Estimated time** |
|:-------------------------:|:--------------:|:------------------:|
| Database Design Wiki Page |  Can Baturlar  |      4 hours       | 
|  Database Design Diagram  | Can Baturlar, Shane Dalumura, Tuukka Palovaara  |      3 hours       | 
|  Database implementation  | Shane Dalumura, Tuukka Palovaara |    4 hours     | 