# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<blockquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</blockquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<blockquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</blockquote>

</details>

---

# Analysis and reflection

## Student name

Shane Dalumura Hettige

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</blockquote>

</details>

---
:pencil2: *Write here your text*
---
The current version of the ticket management API is simply restricted to ticket management. API could be extended to other business use cases, such as crew management and resource procurement. Additionally, features such as encryption of data (both in transit and at rest) should be implemented in a real-world scenario. The current version of the authentication and authorization uses a simple token-based approach to demonstrate the resource-oriented architecture. However, in a real-world scenario, this should be accompanied by additional security checks to ensure the tokens cannot be hijacked.  

Considering this is deployed as a single AWS EC2 instance, the current version of the API would not be able to handle traffic in a real-world scenario. The current architecture would need to be adjusted to provide a scalable solution. This could be achieved using an option like AWS autoscaling, which would dynamically adjust the number of instances running depending on the traffic the service is facing. 

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</blockquote>

</details>

---


:pencil2: *Write here your text*
---
If I had to start over this project from scratch, I would initially define the scope properly. This is due to the fact that the original scope proposed for this project had to be severely restricted in order to realistically complete the project within the given time-frame. Additionally, I would also pay more attention to the underlying architecture of the API before actually implementing the logic. This additional time spent on designing the project better would have saved a lot of time during the implementation phase, as we had to go through a major rewrite on critical parts of the API, which was really time-consuming. This impacted the code quality as well, since some aspects of the implementation had to be rushed to conform to the architecture required, which left little time for improvements such as data encryption. Also, I would have gone with a much simpler database solution, as looking back, PostgreSQL seems a bit overkill for the scope of this project demonstration. This would have saved more time to pay attention to the software architecture of the api, and would make it easier to keep the project on track for the deadlines.


## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</blockquote>

</details>

---

:pencil2: *Write here your text*

---
The most difficult part of the project was deploying the application to the cloud. During which there were several security considerations that needed to be addressed, such as securely sharing the API keys among the project members and restricting access to the project based on the "least required privilege" principle. Docker container setup also took some trial-and-error, as sometimes even if the project was running perfectly fine in the local development setup, it was failing to run in the deployed cloud environment. This was overcome through paying more attention to the Dockerfile and the docker-compose YAML file.

The easiest part of the project was translating the business logic into Python code, and the team spent the least amount of time actually coding the project. In hindsight, spending more time in the design phase would have saved time spent refactoring code.  

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<blockquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</blockquote>

</details>

---

:pencil2: *Write here your text*

---
This course was paced at a much more manageable pace. This enabled me to actually take the time to spend some time learning on parts that I was struggling to understand/implement in the project. Guidance from the staff and having meetings for each deliverable helped us to understand what was expected from the project better and enabled us to deliver the final deliverable on time. 

# Use of AI

**AI is forbidden in this section**
