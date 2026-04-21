# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
| bookings | /api/bookings | Resource handles creating new bookings as well as viewing a list of users own bookings | POST, GET | Blueprint: bookings (booking_bp) |
| bookings | /api/bookings/<uuid:booking_id> | Updates a previously made booking | PUT | Blueprint: bookings (booking_bp) |
| bookings | /api/bookings/<uuid:booking_id> | Cancels a previously made booking | DELETE | Blueprint: bookings (booking_bp) |
| bookings | /api/bookings/<uuid:booking_id> | Gets information of a particular booking a user has made | GET | Blueprint: bookings (booking_bp) |
| bookings | /api/bookings/availability | Gets information of seat availability in a particular flight | GET | Blueprint: bookings (booking_bp) |
| flights | /api/flights/airports | Gets information of available airports | GET | Blueprint: flights (flight_bp) |
| flights | /api/flights/search | Searches for available flights | GET | Blueprint: flights (flight_bp) |
| flights | /api/flights | Adds a new flight to the system. Adminstrative privileges are needed for this function | POST | Blueprint: flights (flight_bp) |
| flights | /api/flights/<uuid:flight_id> | Deletes a flight previously added to the system. Adminstrative privileges are needed for this function | DELETE | Blueprint: flights (flight_bp) |
| payments | /api/payments | Handles a mockup payment transaction | POST | Blueprint: payments (payment_bp) |
| users | /api/users/register | Registers a new user to the system | POST | Blueprint: users (user_bp) |
| users | /api/users/login | Allows pre-registered users to login to the system | POST | Blueprint: users (user_bp) |
| users | /api/users/me | Gets user information of the currently logged in user | GET | Blueprint: users (user_bp) |
| users | /api/users/me | Updates user information of currently logged in user | PATCH | Blueprint: users (user_bp) |
| users | /api/users/ | Gets information of all users who have registered in to the system. Adminstrative privileges are needed for this function | GET | Blueprint: users (user_bp) |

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
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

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
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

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

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

The API app includes several resources that are exposed to the user by URIs. Such URIs exist for example for users, flights, bookings, tickets and payments. These URIs are unique for each resource.

The endpoints use GET, POST, PUT and DELETE methods. GET method is used for example for fetching flight or user information. POST is used in the app for creating resources such as users or flights. For updating for example user or booking info, PUT and PATCH methods are used. DELETE method is also used to delete bookings and flights from the system.

The system aims for statelessness by having each request contain all necessary information. Authentication is also included in each request in the authorization header.

System is also designed to follow typical HTTP status codes. Use of codes such as 200 for OK, 201 for created, 400 for bad request and 401 for unauthorized have been added.

The API interface is designed to be uniformal. This is achieved by utilizing predictable URLs for the resources, using standard HTTP semantics and JSON format.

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
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

For Tickets model, JSON schema was defined for validation in models.py file.

| **Field** | **type** | **Rationale behind choosing that format** |
|:---------:|:--------:|:-----------------------------------------:|
|booking_id|string| a booking ID could be an alpha-numeric string e.g. GZ8873B|
|passenger_name| string | A name of a passenger can be represented as a string e.g. J.Doe or John Doe |
|passenger_passport_num| string | A passport number can be an alpha-numeric string e.g. N77366218 |
|seat_num | string | A seat number can be an alphanumeric string e.g. 37F |
|seat_class | string | The passenger could belong to "business", "first class" or "economy". These values are represented as strings |
|flight_id| string | The flight identification number can be an alphanumeric string e.g. AY1254 |
|price | number | The price of the ticket is represented as a number. For this project it is assumed that all prices are in Euros |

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

For caching, flask_caching library was used. To demonstrate caching, GET /api/flights/airports route was chosen. The cache expiration time was chosen as 50 seconds for demonstration purposes. In a real world scenario, the cache expiration could be set to a much higher value since such information do not change that often. 

performance comparison (response times are compared for the route /api/flights/airports):
- without caching : 15-20ms
- with caching: 7-8ms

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

System allows users to register and afterwards login to their account. Upon creation, users are also assigned a role. Users can either be regular users or admin users.

Roles dictate which functions users can invoke via API endpoints. These role verifications are done via a token_required function. JWT authorization tokens are used to enforce the role requirements. These tokens are created and passed as authorization headers. Tokens are verified to ensure user is trying to access the function with a proper role assigned.

A separate function called admin_required also exists. This function is used to check that a user trying to access admin functionality is assigned admin role.

Functions requiring adminstrative role are the following:

Add flight, delete flight, get all users

Functions requiring being logged in are the following:

Create booking, list bookings, update booking, cancel booking, get booking, get seat availability, get airports, search flights, add flight (logged in as admin), delete flight (logged in as admin), process payment, get current user, update current user, get all users (logged in as admin)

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


