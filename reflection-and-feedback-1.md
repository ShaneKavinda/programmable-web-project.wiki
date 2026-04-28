# Important information for final deadline

:bangbang:  **This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---

:bookmark_tabs:  **Chapter summary**

> In this section we would like that you reflect about the work you have done during the course.
>
> ### SECTION GOALS:
>
> - Reflect about own learning
> - Feedback on course instruction
>
>  Reflection is individual, so each student must fill his/her own reflection section.





---

:heavy_check_mark:     **Chapter evaluation (max 5 points)**

> You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.



---

# Analysis and reflection

## Student name

---

Can Baturlar

---

## Future Work

:bookmark_tabs:  **Content that must be included in the section**

> Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed





---

There are many things that could be added to this project in the future to make it closer to a real flight booking system. One important improvement would be a proper seat assignment system. At the moment, seats are assigned with a random number and letter, but a real system should know the actual seat layout of each flight and prevent invalid or duplicate seat assignments.

Another useful future improvement would be crew management. In the first idea of the project, we also planned to include pilots, flight attendants and their schedules. This was removed from the final scope, but it would make the system more realistic because flights are not only about tickets and bookings.

The payment and notification parts could also be improved. The current payment flow is a mock payment implementation, so a future version could integrate a real payment provider. The auxiliary service could also send real email or SMS notifications instead of only storing logs.

In addition, the admin side could be improved with better tools for managing flights, users, bookings and operational logs. Monitoring, deployment automation and better production configuration would also make the application more ready for real use.

---

## Lessons learnt

:bookmark_tabs:  **Content that must be included in the section**

> Discuss in this section the things that you would have done differently if you started the project after this course ends.





---

If I started this project again, I would plan the coding part in more detail before starting implementation. At first, we divided resources and extracted TODOs by using Trello, but after some time nobody really kept track of it. We still had weekly meetings to discuss who was working on which part, but our decisions and task ownership could have been documented better.

Our initial plan and system architecture were also more detailed and complex than the final implementation. The lecturers did not want us to focus on too many different logics in the system, so we reduced the scope and focused mainly on the booking and ticket system. This was understandable, but because the course lasted for two periods, I think we could have included a few more features to make the app more production ready.

In the Deliverable 5, I mostly worked on the client part with React, so my React knowledge improved a lot during the project. I also learned more about connecting a frontend application to a real backend API, handling user flows, and showing errors and success states in the UI.

Before this course, I had not used generative AI much in my coding projects. During this project I wanted to see how it works in a full-stack system. I noticed that it can be useful especially for writing unit tests, debugging and quickly checking documentation, but the suggestions still need to be reviewed carefully.

My main tech stack is Java and Spring, but other team members were more comfortable with Python. Because of that, I also learned how backend systems can be built with Python Flask and FastAPI style approaches.

---

## Comments about the project

:bookmark_tabs:  **Content that must be included in the section**

> Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.





---

The most difficult part of the project was keeping the scope and implementation plan clear. In the beginning, we had ideas for a larger system, but later we had to simplify it and focus on the most important parts. This made sense, but it also meant that some design ideas had to be changed during the course.

Another difficulty was coordination. We had weekly meetings, which helped, but sometimes it was still hard to know exactly what each person had changed or what still needed to be done. Better task tracking would have helped us avoid confusion.

For me, the easiest and most enjoyable part was working on the React client. I could see the API features becoming usable through the interface, and it was motivating to connect the frontend flows with the backend endpoints. The harder part was deploying the project to AWS. First, I tried to deploy it using Elastic Beanstalk because it seemed easier and it can be done from the command line, but because the environments and restrictions were different, I was not able to deploy it that way. Then I switched to EC2 and manually deployed the project by connecting to the instance with SSH.

Overall, the project was useful because it forced us to think about the whole system, not only single endpoints. We had to consider the API, client, database, tests, deployment and auxiliary service together.

---

## Comments about the course

:bookmark_tabs:  **Content that must be included in the section**

> Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?





---

I think the course was well designed. The homework tasks were interactive and helped to understand the topics step by step. Lovelace was also very helpful because most of the sessions were onsite at the university, and I live in Tampere, so I could not attend many lectures in person. Because the Lovelace material was clear, I did not feel like I was falling behind the course schedule.

One suggestion is that because the course is quite long, lecturers could ask teams for a short progress update every week or every two weeks. This would help both lecturers and teams understand the current state of the project better. It would also make it easier to see who is doing what and whether the team is moving in the right direction.

I think the project format is good because it gives students experience with a realistic full-stack system. I would keep the practical project work and interactive exercises, but add a little more regular project follow-up during the course.

---

# Use of AI

**AI is forbidden in this section**