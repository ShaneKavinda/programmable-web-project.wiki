# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<blockquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure, interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</blockquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<blockquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</blockquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later.

A really short version of an overview for the RESTful Web API could be:

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</blockquote>

</details>

---

The **Flight Management System Web API** is a RESTful interface designed to manage the core business logic of a flight ticket management system. It serves as the central backend for managing users, flight search data, bookings, tickets, and payment status.

The main functionality of this API is to expose endpoints that allow users to obtain a scoped access token for an existing account, search for available flights between airports, view seat availability, create bookings for one or more passengers, pay for reservations, cancel bookings, and update their own profile information. Additionally, the API provides administrative capabilities for managing flights, viewing registered users, and accessing auxiliary notification logs.

### The Larger Ecosystem
This API is designed to operate as the backend component of a larger, distributed **Travel Management Architecture**. While this project focuses specifically on the **Flight Booking and Ticket Management API**, in a real-world production environment, this API would interact with several other components:

* **Client Applications:** Web frontends, such as the implemented React client, and possible mobile apps that consume this API to provide a user interface for passengers and administrators.
* **Payment Service:** A payment component responsible for recording the payment status of bookings. In this project it is implemented as a mock payment endpoint rather than a real external payment gateway.
* **Auxiliary Notification Service:** A separate service that receives booking lifecycle events, stores notification records, exposes logs for administrators, and runs a scheduled sweep every 10 minutes for operational cleanup tasks.
* **External Travel Consumers:** Possible third-party travel applications or aggregators that could search available flights and consume booking-related data through the API.

### API Responsibilities
Within this larger ecosystem, the Flight Management API is responsible for **data consistency and domain logic**. It acts as the "Source of Truth" for:

* **Flight and Seat Availability:** Providing searchable flight data and checking available seats before bookings are created.
* **Booking Lifecycle:** Managing booking creation, passenger tickets, payment status, booking updates, and cancellation.
* **Resource Access:** Managing authentication and authorization, ensuring that only administrators can perform administrative operations while regular users are restricted to their own profile, bookings, and payments.
* **Operational Events and Cleanup:** Publishing booking-related events to the auxiliary service so that notification logs and operational records can be maintained outside the main API. The auxiliary service also runs a scheduled sweep every 10 minutes to handle cleanup actions such as checking overdue unpaid bookings or past flight states through admin-level API calls.

By abstracting these business rules behind a clean RESTful interface, the API allows any authorized client application to build flight booking features without needing direct access to the underlying database or internal service logic.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Identify and define the main concepts and describe the relations among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.
A description of the main concepts for the Forum API could be:

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</blockquote>

</details>

---

The Flight Management API manages a set of real-world concepts related to commercial air travel and ticket reservations. These concepts define the interactions between users, airports, flights, bookings, tickets, payments, and auxiliary notification records.

**Users and Roles**
The system interacts with **Users**. A User represents a person with an account in the system. Users are categorized into two roles: **Customers**, who search for flights and manage their own bookings, and **Admins**, who can manage flights, inspect users, and access operational notification logs.

**Locations and Routes**
The system uses **Airports** as the fixed origin and destination points for travel. Flight search is based on these airports and the requested departure date.

**Flights and Availability**
A **Flight** represents a scheduled travel option between an origin airport and a destination airport. Each flight has timing information, a base price, and a status such as active, delayed, started, landed, cancelled, or inactive. Seat availability is checked before bookings are created so that users can reserve valid seats for a flight.

**The Schedule**
A **Flight** connects an origin airport and a destination airport for a specific departure and arrival time. Flights can be searched and filtered by route and date.
* An Airport may be the origin or destination for 0 or more Flights.
* A Flight may have 0 or more Bookings.
* A Flight can be created, updated, or deleted by an administrator.

**Bookings and Transactions**
A User can create a **Booking** to secure travel for one or more passengers. A Booking tracks the reservation status, payment state, associated user, associated flight, and total price.
A Booking contains one or more **Tickets**. A Ticket represents the right of a single passenger to fly and stores passenger details, seat information, ticket class, and price.
* A User can have 0 or more Bookings.
* A Booking must contain at least 1 Ticket.
* A Payment operation can confirm or update the payment status of a Booking.

**Auxiliary Notifications**
The system also uses an **Auxiliary Notification Service**. This service receives booking lifecycle events from the main API, stores notification records in its own database, runs a scheduled sweep every 10 minutes, and allows administrators to inspect these logs through the client and API.
* A Booking event may generate 0 or more notification records.
* The auxiliary service stores logs separately from the main flight management database.
* The scheduled sweep can call protected main API endpoints for operational cleanup tasks.

### Conceptual Diagram

The following diagram illustrates the relationships between these entities.

![Flight System Diagram](uploads/Conceptual_diagram.png)

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</blockquote>

</details>

---

Clients:

A web application is provided to passengers, allowing them to search available flights, check seat availability, create bookings, pay reservations, cancel bookings, and manage their profile. This frontend client directly consumes the API to retrieve airport data, search results, booking information, payment status, and user account information.

Services:

An auxiliary notification service uses the same ecosystem to receive booking lifecycle events from the main API. It stores event and notification records, simulates notification delivery, provides operational visibility for administrators through notification logs, and runs a scheduled sweep every 10 minutes to perform cleanup checks through the main API.

Additionally, a future analytics service could use the API to access booking, payment, and flight utilization data. This would allow the organization to analyze popular routes, booking demand, and operational trends without changing the main API responsibilities.

---



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API.
Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</blockquote>

</details>

---

A similarly functioning API to our Flight Management System would be Amadeus for Developers Travel API. This travel API allows applications to access travel-related data such as flight offers, airports, airline information, hotels, and activities. The information accessed through the API can be used to develop a variety of travel-related applications.

Similarly to our Flight Management System Web API, Amadeus API offers functionality to search flight offerings by locations, dates, passengers, and travel class. This resembles the search and availability part of our system, where users search flights by airport and date before creating a booking.

Amadeus API also supports booking and transaction-related functionality. Through Amadeus, reservations can be priced, created, tracked, and cancelled depending on the selected API product. Our project implements a smaller version of this idea by supporting bookings, tickets, cancellation, and a mock payment endpoint for confirming booking payment status.

Amadeus APIs are classified as REST APIs and use JSON (JavaScript Object Notation) as data format. This information is provided as part of the API descriptions. Amadeus REST APIs can also be classified as CRUD-style, due to operating with HTTP methods such as POST, GET and DELETE. These methods can be seen through examples given in the Amadeus for Developers GitHub page (Source: [amadeus4dev/amadeus-python: Python library for the Amadeus Self-Service travel APIs](https://github.com/amadeus4dev/amadeus-python/tree/master)).

Travogram could be used as a great example client who is using Amadeus APIs (Site: [Travogram - Social Travel Planning & Sharing App](https://www.travogram.com/)). On its website, Travogram describes itself as “AI-powered super app where travelers discover, plan, book and post epic trips”. Its core function is allowing people to share and be inspired by real life trips that have been logged into Travogram. Shared trips can be used as templates for future trip bookings by users of the service.

Travogram's use of Amadeus APIs has been documented in a case study made by Amadeus (source: [Travel Share App: Trip Itinerary and Experiences, Travogram | Amadeus for Developers](https://developers.amadeus.com/blog/travel-experience-sharing-travogram)). This case study states Travogram uses both the Enterprise Flights and Enterprise Hotel APIs. Travogram uses these two APIs to achieve an efficient booking engine, which allows people to share the content of their trip, including flight and hotel data, with others.

---

## Use of AI
No AI was used at this section of the project


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Overall system architecture document part | Can Baturlar | 3 hours |
| Main concepts and relations document part | Can Baturlar | 5 hours |
| Meeting 1 - About discussing project ideas| Can Baturlar, Shane Dalumura, Tuukka Palovaara | 2 hours |
| System Relational Diagram | Can Baturlar, Shane Dalumura, Tuukka Palovaara | 10 hours |
| Related Work document part| Tuukka Palovaara | 5 hours |
| API Uses document part| Shane Dalumura | 3 hours |