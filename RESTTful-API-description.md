# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API. test

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The **Flight Booking System Web API** is a RESTful interface designed to manage the core business logic of a commercial airline or travel agency. It serves as the central engine for managing flight inventories, processing reservations, and handling passenger ticketing.

The main functionality of this API is to expose endpoints that allow users to search for flights between cities or specific airports, view real-time seat availability across different travel classes (Economy, Business), and manage the lifecycle of a booking from initial reservation to final confirmation or cancellation. Additionally, the API provides administrative capabilities for managing the fleet (planes), scheduling flights, and assigning crew members.

### The Larger Ecosystem
This API is designed to operate as the backend component of a larger, distributed **Travel Management Architecture**. While this project focuses specifically on the **Booking and Inventory API**, in a real-world production environment, this API would interact with several other imaginary components:

* **Client Applications:** Web Frontends (e.g., React) and Mobile Apps that would consume this API to present a user interface to customers.
* **Payment Gateway Service:** An external system (like MobilePay or PayPal) responsible for processing credit card transactions. Our API delegates the actual payment processing and listens only for transaction success/failure callbacks.
* **Notification Service:** A dedicated component responsible for sending booking confirmations via Email or SMS.
* **Global Distribution System (GDS):** An external interface that allows third-party travel aggregators (like Skyscanner or Expedia) to query our flight availability.

### API Responsibilities
Within this larger ecosystem, the Flight Booking API is solely responsible for **data consistency and domain logic**. It acts as the "Source of Truth" for:

* **Inventory Management:** Ensuring that the number of tickets sold never exceeds the physical capacity of the specific plane model assigned to a flight.
* **Booking Lifecycle:** Enforcing rules such as the "1-hour free reservation" window and the "48-hour cancellation policy" prior to departure.
* **Resource Access:** Managing authentication and authorization, ensuring that only Administrators can modify flight schedules or assign crew, while Customers are restricted to managing their own bookings.
* **Flight Search Engine:** Providing query capabilities that allow users to discover flights by **City** or **Airport**, filtering results by date and real-time seat availability.

By abstracting these complex business rules behind a clean RESTful interface, the API allows any authorized client application to build flight booking features without needing to understand the underlying complexities of fleet management or capacity calculations.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The Flight Booking API manages a set of real-world concepts related to commercial air travel. These concepts define the interactions between people, physical locations, aircraft, and the schedule.

**Users and Roles**
The system interacts with **Users**. A User represents a person with an account in the system. Users are categorized into two types: **Customers**, who search for and book flights, and **Admins**, who manage the system's inventory.

**Locations and Routes**
The world is organized into **Cities**. Each City contains one or more **Airports** (for example, a major city might have multiple terminals). These Airports serve as the fixed points for travel.

**Fleet and Configuration**
The airline operates a fleet of physical **Planes**. Each Plane is a unique physical asset identified by its registration and model. Crucially, a Plane is configured with specific **Plane Classes** (such as Economy or Business). A Plane Class defines the "static" limits of the aircraft, such as the total capacity (number of seats), row numbers, and baggage allowance for that specific tier.

**The Schedule**
A **Flight** represents a scheduled event. It links a specific **Plane** to a specific **Origin Airport** and **Destination Airport** for a set departure and arrival time. A Flight essentially "activates" a Plane for a specific journey.
* A City may have 0 or more Airports.
* An Airport may be the origin or destination for 0 or more Flights.
* A Plane may be assigned to 0 or more Flights over time.

**Bookings and Transactions**
A User can create a **Booking** to secure their travel. A Booking acts as a "transaction folder" that tracks the payment status (`RESERVED` vs `CONFIRMED`) and the total price.
A Booking contains one or more **Tickets**. A Ticket represents the right of a single specific passenger to fly. Each Ticket is linked to a specific Flight and occupies exactly one seat in a specific **Plane Class**.
* A User can have 0 or more Bookings.
* A Booking must contain at least 1 Ticket.
* The number of confirmed Tickets for a specific Plane Class cannot exceed that Class's capacity.

**Crew Management**
The system also tracks **Crew** members (Pilots, Flight Attendants). Crew members are distinct from Users and are assigned to work on Flights.
* A Flight may have multiple Crew members assigned to it.
* A Crew member may be assigned to 0 or more Flights.

### Conceptual Diagram

The following diagram illustrates the relationships between these entities.

![Flight System Diagram](uploads/flight-system-diagram-relations.png)

---

## API uses

Clients:

A web application is provided to passengers, allowing them to browse available flights, view real-time ticket prices, and reserve seats with personalized meal preferences. This frontend client directly consumes the airline’s API to retrieve current pricing, seat availability, and meal options, enabling users to make informed booking decisions in real time.

Services:

An internal analytics service leverages the same API to collect revenue data, route profitability, and seat utilization metrics. Using this information, the service performs automated analysis to identify high-performing routes and capacity constraints, supporting financial planning and operational decisions. This is a machine-to-machine service that operates behind the scenes to drive data-driven decision-making.

Additionally, an internal procurement service uses the API to access flight-specific demand forecasts and seat occupancy trends, enabling predictive fuel ordering based on actual and projected passenger volumes. This service also operates as a machine-to-machine component, using API data to optimize supply chain operations.

---

:pencil2: *Write your text here*



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: Tuukka's part

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 