# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client application is a React + TypeScript web frontend for the Flight Management System API.  
Its main goal is to provide a usable interface for end users to complete the full booking lifecycle without interacting with raw API requests.  

The client is designed for two user groups:
- **Passengers/regular users**, who can search flights, create bookings, inspect booking details, pay reservations, and manage profile data.
- **Administrators**, who can access operational tools (with API key) to manage flights, inspect users, and monitor auxiliary notification logs.

Why users would use this client:
- It turns low-level REST operations into guided workflows (search -> booking wizard -> payment).
- It validates inputs before sending requests, reducing user errors.
- It provides clear feedback for both success and failure cases.
- It centralizes account, booking, and payment operations in one interface.

RESTful API functionality consumed by the client:
- **Users API**: issue token by user id, fetch/update own profile, list users (admin).
- **Flights API**: list airports, search flights, fetch flight details, create/update/delete flights (admin).
- **Bookings API**: create bookings with multiple passengers, list own bookings, view booking details, cancel bookings, check seat availability.
- **Payments API**: submit payment for an unpaid booking.
- **Auxiliary logs API**: fetch notification delivery logs through the main API admin endpoint.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

![Use case diagram](uploads/Use_case_diagram.png)

---


**Use case discussion (mapped to API resources)**

1. **Search available flights**
   - Actor: Passenger
   - API resources: `GET /api/flights/airports`, `GET /api/flights/search`

2. **Create booking for one or more passengers**
   - Actor: Passenger
   - API resources: `GET /api/bookings/availability`, `POST /api/bookings/`

3. **View own bookings and booking details**
   - Actor: Authenticated Passenger
   - API resources: `GET /api/bookings/`, `GET /api/bookings/{booking_id}`

4. **Pay for booking**
   - Actor: Authenticated Passenger
   - API resources: `POST /api/payments/`

5. **Cancel booking**
   - Actor: Authenticated Passenger or Admin
   - API resources: `DELETE /api/bookings/{booking_id}`

6. **Access and update own profile**
   - Actor: Authenticated Passenger
   - API resources: `GET /api/users/me`, `PATCH /api/users/me`

7. **Issue user token (account access flow)**
   - Actor: Passenger
   - API resources: `GET /api/users/{user_id}/token`

8. **Admin flight management**
   - Actor: Admin
   - API resources: `POST /api/flights/`, `PUT /api/flights/{flight_id}`, `DELETE /api/flights/{flight_id}`, `GET /api/flights/search`

9. **Admin user overview**
   - Actor: Admin
   - API resources: `GET /api/users/`

10. **Admin auxiliary notification monitoring**
    - Actor: Admin
    - API resources: `GET /api/aux/notifications`

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

**GUI layout description (diagram placeholder + implementation mapping)**

Recommended diagram blocks:
- **Top navigation / app shell**: route links, auth state, logout.
- **Main content area**:
  - Flight Search page (filters + result cards)
  - Booking Wizard page (stepper: flight -> passengers -> review)
  - Bookings page (list + detail dialog + actions)
  - Payment page (booking summary + payment form)
  - Profile page (user information update form)
  - Admin panel (user list, flight CRUD tools, auxiliary logs)

Current implemented screen groups:
- Public screens: `Flights`, `Book New`, `Access Account`
- Protected user screens: `Bookings`, `Payment`, `Profile`
- Admin operations screen: `Admin`

> Add final GUI screenshot(s) and/or wireframe image below this paragraph when available.

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

**Screen workflow description (hierarchy and transitions)**

- **Start -> Flights page**
  - Search flights and select a result -> **Booking Wizard**
- **Booking Wizard**
  - Step 1 Flight confirmation -> Step 2 Passenger details -> Step 3 Review -> Create booking
  - On success -> **Bookings page**
- **Access Account page**
  - Issue token by user id -> authenticated session
  - Navigate to **Bookings** / **Profile**
- **Bookings page**
  - Open booking details dialog
  - `Pay` action -> **Payment page**
  - `Cancel` action -> stays in **Bookings** with updated status
- **Payment page**
  - Submit payment -> return to **Bookings** with success state
- **Profile page**
  - Update personal data -> remain on **Profile**
- **Admin page**
  - Enter admin API key -> unlock users/flights/auxiliary logs tools

![Client layout diagram](uploads/Client_layout_diagram.png)

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

Client implementation has been completed in the repository folder `flight-client-app` using React, Vite, TypeScript, Material UI, React Query, React Hook Form, Zod, and Axios.

Implemented features demonstrated by the running client:
- User account access through token issuance endpoint.
- Flight search with filters and airport list.
- Multi-passenger booking wizard with seat availability checks.
- Booking list and booking detail inspection.
- Booking payment flow and booking cancellation.
- User profile viewing and updates.
- Admin panel with user listing, flight CRUD operations, and auxiliary notification log monitoring.

Run and build scripts are provided via `npm` in the client project (`npm run dev`, `npm run build`, `npm run lint`, `npm run preview`).

1) Flight search screen

![Flight search screen](uploads/Client_screenshot_1.png)

2) Booking wizard screen

![Booking wizard screen](uploads/Client_screenshot_2.png)

3) Bookings/payment screen

![Bookings/payment screen](uploads/Client_screenshot_3.png)

4) Profile screen

![Profile screen](uploads/Client_screenshot_4.png)

5) Admin panel screen

![Admin panel screen](uploads/Client_screenshot_5.png)

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

The auxiliary service is a separate Flask-based microservice that supports the main API by handling booking-related notification events and periodic operational cleanup tasks.

Main goals of the service:
- Receive booking lifecycle events from the main API (booking created, paid, cancelled).
- Store event/notification records in a lightweight SQLite database.
- Simulate notification delivery (mock email channel) for observability and traceability.
- Optionally run a scheduler that checks past flights and cancels unpaid bookings via admin endpoints.

How it interacts with the API/client ecosystem:
- **Main API -> Auxiliary service**: the main API publishes booking events to the auxiliary `/api/events` endpoint.
- **Auxiliary service -> Main API**: the optional sweep job calls main API admin endpoints to mark past flights inactive and cancel overdue unpaid bookings.
- **Client (admin panel) -> Main API**: admin users retrieve auxiliary notification logs through `GET /api/aux/notifications` (proxied by the main API).

This architecture keeps non-core tasks (notification logging and sweep automation) outside the primary request path of booking/payment endpoints, reducing coupling and keeping the main API focused on core domain logic.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

**Service communication diagram description (to draw)**

Use the following communication flow in the diagram:

1. **Client app** sends booking/payment actions to **Main API**.
2. **Main API** processes domain logic and persists core data in **PostgreSQL**.
3. After booking/payment/cancel actions, **Main API** sends event payloads to **Auxiliary Service** (`POST /api/events`).
4. **Auxiliary Service** stores notification records in **SQLite**.
5. **Admin client** requests auxiliary logs via **Main API** (`GET /api/aux/notifications`), which proxies data from auxiliary service.
6. Optional scheduler in **Auxiliary Service** calls **Main API** admin endpoints for unpaid booking sweep and flight status updates.

> Add final architecture image under this paragraph.

---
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

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

:pencil: AI-assisted development tools were used during this deliverable:
- **Cursor AI assistant** was used to accelerate implementation of parts of the React client and auxiliary service scaffolding, and to speed up refactoring iterations.
- **ChatGPT/GPT models** were used as support for debugging, API integration checks, and clarifying library usage patterns.

All generated suggestions were manually reviewed, adapted, and validated against project requirements before being committed.

---

# Resources allocation
|**Task** |                      **Student**                       | **Estimated time** |
|:------: |:------------------------------------------------------:|:------------------:|
| Client routing, auth context and protected navigation |                      Can Baturlar                      |         6h         | 
| Flight search and booking wizard implementation |                      Can Baturlar                      |         4h         | 
| Payment flow, bookings page improvements and API integration fixes |                            Can Baturlar                            |         3h         | 
| Auxiliary service event logging and SQLite persistence |                      Can Baturlar                      |         5h         | 
| Refactoring API booking resource    | Shane Dalumura Hettige   | 2h  |
| Refactoring API User resource (deprecate login based authentication)  | Shane Dalumura Hettige | 5h|
| Sweep scheduler integration, testing and wiki writing | Can Baturlar, Shane Dalumura Hettige, Tuukka Palovaara |         6h         | 