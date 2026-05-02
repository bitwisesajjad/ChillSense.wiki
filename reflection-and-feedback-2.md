# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
:pencil2: Hieu Nguyen

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

**RESTful API**
- I would add pagination, filtering, and sorting to list endpoints such as shipments, readings, and alerts (GET method). These endpoints would work better with those features because the API would not need to return all data at once, which makes it faster and easier to use when the database grows.
- I would improve validation in the backend by using Pydantic instead of only manual checks. This would be better because the API could reject invalid temperature ranges, missing fields, and wrong values in a more consistent way before saving them to the database. It would also make the code cleaner and easier to maintain when the project grows.
- I would improve security and logging. This would be better because sensitive actions should be protected more carefully, and good logs make it easier to find and fix problems in production.
- I would improve security by applying API-key protection to more sensitive endpoints. This would be better because important actions should not be open to everyone, and it would make the API safer in real use.
- I would also keep better logs for these requests so problems can be found and fixed more easily.

**Client application** I am really happy that our team worked effectively. Even though the member handling the client side is not a real front-end developer, he was hardworking and always willing to implement the UI changes we discussed, but I believe we can still improve further in the future:

- I would rewrite the client in React instead of using separate HTML and plain JavaScript pages. React would be better because it makes the UI easier to organize, reuse, test and extend as the project grows. With ReactJS (it's better if I refactoring with ReactJS, before doing the future work below):

  - I would update the UI with React state instead of re-fetching all related data after each action. This would be better because the user sees faster updates, the app makes fewer requests, and the frontend logic may become cleaner as the project grows.
  - I can also reduce repeated API calls by improving data fetching strategy if needed.

  - I would add real-time updates for shipment data, especially readings and alerts, by using polling or WebSocket on dashboard and detail pages. This is needed because users should see new alerts quickly without manually refreshing the page.

  - I would improve form UX with popup/modal forms for creating shipments and simulating readings. This would be better because the UI save space and stays cleaner.

  - Finally, I would use popup forms for create shipment/simulate reading to save screen space and keep the UI easier to manage. I would validate inputs on the client side first, so users can fix mistakes immediately instead of waiting for server 400 errors.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2:

I would plan the architecture more carefully from the beginning. I would first agree on a clearer API structure and divide responsibilities between services earlier, because this reduces redesign work later.

If all team member already had enough experience from scratch, I would try to build a more advanced system with real-time communication and more complete user management. For examples:
  - I would consider using MQTT or Kafka for sensor mock service. WebSockets for real-time updates between server, client, and auxiliary services. However, in this course, polling was a good choice because it was simpler and helped us focus on understanding RESTful APIs first.
  - I would add user login beside API keys, because in a real system multiple users may need to manage shipments, not just one user.
  - I would add a data statistics service or a local LLM for alert analysis, because it could help find the root cause of issues and predict alerts earlier, e.g., when the vehicle or its cooling system is failing.
  - I would use Prometheus and Grafana for monitoring, because they would help me see API health and find problems faster.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2:

The easiest part was implementing basic CRUD operations and swagger UI, because they follow standard patterns that are well documented in lectures.

A small difficulty was the API review period. We had to review code and make sure the team followed the API structure correctly. However, teamwork was very good overall, everyone listened well and adapted when needed.

The most difficult parts were planning the system architecture and designing the database, because we have to balance the requirements with simplicity for a learning project.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2:

- With the AI development, it could be beneficial if some tasks could be handled (partly) by AI (e.g. testing, generating the OpenAPI/Swagger). This would let students focus on API design, pagination, and caching (e.g. Redis) and so on.
- Even student could use AI to generate code. But teachers could ask some more questions to make sure students understand APIs and core concepts.
- The final meeting schedule should be provided earlier.
- Assignment descriptions should be released sooner so students have more time to prepare and refine their ideas.

---

# Use of AI

**AI is forbidden in this section**
