# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<blockquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</blockquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<blockquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</blockquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
A list of all resources. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</blockquote>

</details>

---

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
| root | `/` | Provides API information and links to main endpoint groups | GET | Blueprint: root (root_bp) |
| health | `/health` | Provides service health check information | GET | Blueprint: root (root_bp) |
| users | `/api/users/<uuid:user_id>/token` | Issues a scoped token for an existing user ID | GET | Blueprint: users (user_bp) |
| users | `/api/users/me` | Gets the profile of the current token user | GET | Blueprint: users (user_bp) |
| users | `/api/users/me` | Updates the profile of the current token user | PATCH | Blueprint: users (user_bp) |
| users | `/api/users/` | Gets paginated information about all users. Administrative privileges are needed for this function | GET | Blueprint: users (user_bp) |
| flights | `/api/flights/airports` | Gets information about available airports | GET | Blueprint: flights (flight_bp) |
| flights | `/api/flights/search` | Searches for available flights using filters such as airport, date, status and pagination | GET | Blueprint: flights (flight_bp) |
| flights | `/api/flights/` | Adds a new flight to the system. Administrative privileges are needed for this function | POST | Blueprint: flights (flight_bp) |
| flights | `/api/flights/<uuid:flight_id>` | Gets information about a single flight | GET | Blueprint: flights (flight_bp) |
| flights | `/api/flights/<uuid:flight_id>` | Updates a flight. Administrative privileges are needed for this function | PUT | Blueprint: flights (flight_bp) |
| flights | `/api/flights/<uuid:flight_id>` | Deletes a flight from the system. Administrative privileges are needed for this function | DELETE | Blueprint: flights (flight_bp) |
| bookings | `/api/bookings/` | Creates a new booking | POST | Blueprint: bookings (booking_bp) |
| bookings | `/api/bookings/` | Lists bookings owned by the current token user | GET | Blueprint: bookings (booking_bp) |
| bookings | `/api/bookings/<uuid:booking_id>` | Gets information about a particular booking owned by the current token user | GET | Blueprint: bookings (booking_bp) |
| bookings | `/api/bookings/<uuid:booking_id>` | Updates a previously made booking | PUT | Blueprint: bookings (booking_bp) |
| bookings | `/api/bookings/<uuid:booking_id>` | Cancels a booking. Owners use a bearer token and admins can use the admin API key | DELETE | Blueprint: bookings (booking_bp) |
| bookings | `/api/bookings/availability` | Gets information about seat availability for a particular flight | GET | Blueprint: bookings (booking_bp) |
| payments | `/api/payments/` | Handles a mock payment transaction and confirms a booking payment | POST | Blueprint: payments (payment_bp) |
| auxiliary notifications | `/api/aux/notifications` | Fetches notification logs from the auxiliary service. Administrative privileges are needed for this function | GET | Blueprint: notification_logs (notification_logs_bp) |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<blockquote>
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
</blockquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<blockquote>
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
</blockquote>

</details>

---
### Main Errors Detected and Solved Through Functional Testing

The functional testing suite (pytest-based unit tests and manual API testing) revealed several critical issues that were subsequently resolved:

#### 1. **Request Validation and Error Handling**
- **Issue Found**: When endpoints received `None`, empty JSON bodies, or malformed requests, the API crashed with HTTP 500 Internal Server Error instead of returning appropriate 400 Bad Request errors.
- **Solution**: Implemented comprehensive request validation using Marshmallow schemas and try-catch blocks to handle empty/invalid JSON gracefully.
- **Impact**: All endpoints now return proper 400 errors with clear error messages when validation fails.

#### 2. **Date Format Matching Issues**
- **Issue Found**: Flight search was returning empty results despite valid flights existing in the database. The issue was date format mismatch - requests used `YYYY-MM-DD` format while database stored full timestamps `YYYY-MM-DD HH:MM:SS.mmmmmm`.
- **Solution**: Modified search logic to convert date strings into datetime ranges covering the entire day (00:00:00 to 23:59:59).
- **Impact**: Flight search now correctly matches flights regardless of time component.

#### 3. **Authorization and Ownership Validation**
- **Issue Found**: Users could perform operations on resources they didn't own (e.g., paying for another user's booking, updating other users' bookings).
- **Solution**: Added ownership verification checks in all endpoints that modify user-specific resources.
- **Impact**: Enhanced security - users can only access and modify their own resources.

#### 4. **Database Session Management**
- **Issue Found**: When errors occurred during multi-step operations (e.g., creating booking with tickets), database transactions remained uncommitted, causing subsequent requests to hang.
- **Solution**: Implemented proper rollback handling using try-except-finally blocks with `db.session.rollback()` on errors.
- **Impact**: Database remains in consistent state even when operations fail.

#### 5. **Pagination Boundary Conditions**
- **Issue Found**: Invalid pagination parameters (negative values, zero, extremely large numbers) caused database errors or unexpected behavior.
- **Solution**: Added validation to ensure `page >= 1`, `per_page >= 1`, and `per_page <= 100` using `max()` and `min()` functions.
- **Impact**: API handles edge cases gracefully without crashes.

#### 6. **Business Logic Violations**
- **Issue Found**: System allowed bookings for cancelled/inactive flights and didn't validate flight status before accepting bookings.
- **Solution**: Implemented `BOOKABLE_STATUSES` whitelist and validation checks in booking service.
- **Impact**: Only active, delayed, or started flights can be booked, enforcing business rules.

#### 7. **Token Expiration Handling**
- **Issue Found**: Expired JWT tokens returned generic "Invalid token" errors without distinguishing between expired and malformed tokens.
- **Solution**: Enhanced token verification to catch `jwt.ExpiredSignatureError` separately and return specific error messages.
- **Impact**: Users receive clear feedback when their session expires versus when token is invalid.

#### 8. **Duplicate Resource Prevention**
- **Issue Found**: Creating flights with duplicate flight codes caused database constraint violations with cryptic error messages.
- **Solution**: Added pre-validation checks to verify flight code uniqueness before attempting database insertion.
- **Impact**: Clear 409 Conflict responses with meaningful error messages for duplicate resources.

### Testing Methodology
- **Unit Tests**: 96%+ code coverage using pytest with mocked database
- **Integration Tests**: Full API endpoint testing with SQLite in-memory database
- **Manual Testing**: Postman collections with automated token management
- **Edge Case Testing**: Invalid inputs, boundary conditions, empty requests
- **Security Testing**: Authorization checks, token validation, ownership verification

### Test Results
- **Total Test Cases**: 150+ automated tests
- **Success Rate**: 100% after fixes
- **Code Quality**: Improved from PyLint 7.25/10 to 9.92/10
- **Coverage**: 96%+ on service and route layers

The comprehensive testing approach ensured robust error handling, proper validation, and secure resource access throughout the API.


## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</blockquote>

</details>

---

The API app includes several resources that are exposed to the user by URIs. These URIs are unique for each resource and they aim to provide consumers a consistent way to access and manipulate the resources. This aims to provide addressability and a uniform interface for the API clients. Such URIs handle resource manipulations for example for users, flights, bookings and payments in the system.

The endpoints use standard GET, POST, PUT and DELETE methods. GET method is used for example for fetching flight or user information. POST is used in the app for creating resources such as users or flights. For updating for example user or booking info, PUT and PATCH methods are used. DELETE method is also used to delete bookings and flights from the system.

The system aims for statelessness by having each request contain all necessary information. Authentication is also included in each request in the authorization header. The design also follows typical HTTP status code specifications. Use of codes such as 200 for OK, 201 for created, 400 for bad request and 401 for unauthorized have been added.

Using predictable URLs for the resources, standard HTTP semantics and JSON format also aim to provide an intuitive system that is connective.

Connectedness is also supported with hypermedia-style `_links` fields in flight and booking responses. For example, a booking response includes links to itself, its related flight, the payment endpoint, update action and cancel action. A flight response includes links to itself, flight search, booking creation and seat availability check. This helps clients discover related resources and possible next actions from the response.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<blockquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</blockquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<blockquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</blockquote>
</details>

---

URL converters were only used for IDs in the URL path.

- `/api/flights/<uuid:flight_id>`
- `/api/bookings/<uuid:booking_id>` (GET, PUT, DELETE)

Here `uuid` converter means Flask checks and converts the ID to UUID type before the function runs.

Other parameters (like `page`, `per_page`, `origin_airport`, `departure_date`, `all`, etc.) are query params, so they are handled by `request.args` / Marshmallow validation, not Flask URL converters.

Trade-off: converters make path IDs cleaner and safer, but query filters still require additional validation logic.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<blockquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</blockquote>
</details>

---

For booking and ticket creation, JSON schemas were defined in the booking schema file.

| **Field** | **type** | **Rationale behind choosing that format** |
|:---------:|:--------:|:-----------------------------------------:|
|user_id|string/UUID| User ID is optional and links the booking to an existing user when provided |
|flight_id|string/UUID| Flight ID identifies which flight the booking is created for |
|booking_status|string| Booking status is limited to `booked`, `paid`, `cancelled`, or `refunded` |
|passenger_fname| string | Passenger first name is validated as a short text field |
|passenger_lname| string | Passenger last name is validated as a short text field |
|passenger_passport_num| string | A passport number can be represented as an alphanumeric string e.g. N77366218 |
|email| string | First passenger email is required for booking ownership and receipt information |
|seat_num | string | A seat number can be an alphanumeric string e.g. 37F |
|seat_class | string | The passenger can belong to `economy`, `business`, or `first`; these values are represented as strings |

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<blockquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</blockquote>
</details>

---

For caching, flask_caching library was used. To demonstrate caching, GET /api/flights/airports route was chosen as API responses from other routes would constantly change depending on which user is requesting. Since the users are interacting with the system and their data constantly changes, master data that will not change as often was deemed more suitable to demonstrate caching. The cache expiration time was chosen as 50 seconds for demonstration purposes. In a real-world scenario, the cache expiration could be set to a much higher value since such information do not change that often. 

performance comparison (response times are compared for the route /api/flights/airports):
- without caching: 15-20ms
- with caching: 7-8ms

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<blockquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</blockquote>
</details>

---

The system issues scoped tokens for existing users through the `/api/users/<uuid:user_id>/token` endpoint. Users can then use the token to access their own profile, bookings and payments. Administrative operations are protected separately with an admin API key.

Token scopes dictate which functions users can invoke via API endpoints. These scope verifications are done via a token_required function. JWT authorization tokens are used to enforce the access requirements. These tokens are created and passed as authorization headers. Tokens are verified to ensure the user is trying to access a function covered by the token scope.

A separate function called admin_required also exists. This function is used to check that a request trying to access admin functionality provides the configured admin API key.

Functions requiring the admin API key are the following:

Add flight, update flight, delete flight, get all users, get auxiliary notification logs, and cancel any user's booking as an administrator.

Functions requiring a bearer token are the following:

List own bookings, get own booking details, update own booking, cancel own booking, process payment, get current user, and update current user.

Public functions are the following:

Root API information, health check, issue token by user id, get airports, search flights, get a single flight, create booking, and get seat availability.

---

## Use of AI
- GPT-5 was used to write the dockerfile and the docker-compose.yml file.
- ChatGPT was used to generate a structure for the payments resource. The code was then built around that structure to match other resources.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Payment endpoint and WIKI writing | Tuukka Palovaara | 5h | 
| Booking resource | Shane Dalumura Hettige| 8h | 
| Flight resource| Can Baturlar| 6h | 
| User resource and authentication| Can Baturlar | 5h | 
| Refactoring dockerfiles | Shane Dalumura Hettige | 2h |
| Pylint fixes to the codebase | Can Baturlar | 3h |


