# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<blockquote>
In this chapter, the students are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastructure to make it available for others to use

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastructure (either Docker or server)</li>
</ul>
</blockquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<blockquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</blockquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</blockquote>

</details>

---


https://github.com/ShaneKavinda/programmable-web-project/blob/main/ticket_management_system/swagger_specs/swagger.yml


---


# Web API deployment

**NOTE: This section might have some changes along the course, please stay tuned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</blockquote>

</details>

---

![Flight System Database Diagram](uploads/System_architecture.png)

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</blockquote>

</details>

---

|**Component** | **Description** | **Purpose** | **Possible alternatives** |
|:-------------------------:|:--------------:|:--------------:|:--------------:|
| Flight Client App | Web client for the Flight Management System API, implemented with React + Vite + TypeScript + MUI. | This component provides users with an intuitive UI and allows for easy testing of the system | Plain HTML/JavaScript, Vue, Angular, or a mobile client |
| Ticket management system | Backend service which handles API communication, flight bookings, tickets, payments, users and notification log proxying | This component provides the main backend logic for the system to function | Django REST Framework, FastAPI, Spring Boot, or Node.js/Express |
| Database | Main database for storing information about flights, bookings, tickets and users | This component provides the data layer for the system | MySQL, MariaDB, SQLite, or another relational database |
| Notification auxiliary service | Auxiliary service for maintaining logs about system events and running scheduled cleanup tasks | This component provides logging functionality accessible with admin API key | Message queue worker, serverless function, Celery worker, or integrated backend module |
| Local database | A local database for storing the logs created by auxiliary service | This component provides a way to store the log data created by the notification auxiliary service | PostgreSQL table, external logging service, file-based logs, or cloud logging storage |


---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<blockquote>
You must deploy the Web API in an environment similar to the one proposed in Exercise 3 and show that it is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web API&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configured</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</blockquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

## Use of AI
Gen AI was used to help write the functional test cases and for debugging purposes (as a tool to find and quickly go through documentation)

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:-------------------------:|:--------------:|:------------------:|
|Updating the wiki and the state diagram | Tuukka Palovaara | 5h |
|Adding functional Tests|Shane Dalumura Hettige|2h|
| AWS Cloud Deployment | Can Baturlar | 8h | 
| SwaggerUI Modification | Can Baturlar | 8h | 
| Unit test coverage improvement | Can Baturlar | 8h | 