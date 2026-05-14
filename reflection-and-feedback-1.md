# Important information for final deadline

:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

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

---

Sajjad Ghaeminejad

---

## Future Work

If I had to do it all again, I would definitely make some changes to improve the project.

For the APIs, I think the most useful change would be to add hypermedia controls. Right now, we have hardcoded the url paths in `api.js` which means if we change anything in the route structure, we have to update both sides.
Another thing that should be added is pagination. Now, `GET /api/shipments` and `GET /api/shipments/{id}/readings` give us long shipments and readings lists that keeps growing. FInally, at some point the resonse will be too heavy. We can add `?page=` to easily solve this issue without breaking the clients much.

Authentication on more endpoints is also a good improvement. In our implementation only `DELETE /shipments/{id}` needs `Shipmenthub-Api-Key` the header. To create shipments and readings no autherntication is needed. While it really made testing and developing much easier, it is not realistic.
As for the client, right now the charts and alerts are updated every few seconds and this is too wasteful and causes too much latency. if instead of this polling on shipment detail page a server-sent events or webhooks are implemented, it can get rid of this unwanted latency.

On the client side, the charts and alerts refresh every few seconds. This is something that can add latency and therefore is wasteful. Using server sent events could get rid of this.
Also, a nice addition, that i actually was thinking to implement in the last week, was to add a proper dropdown mentue for selecting shipment, cities, temperatures, etc. Of course for this course and the requirements, our system works fine.
Finally, if we find a real cold chain dataset, then we can train a small model to creat believable sample data to generate more realistic shipments and readings. Then for example the temperature drift would be more natural and the charts and alerts would be more interesting to demo.

## Lessons learnt

One of the things that i would do differently is writing tests earlier, much sooner than DL3. I feel we should have written the tests while bulding the APIs, not after most of its structure was actually built.
Also, i would spend much more time on exercises because they were actually really useful. I think I udnerestimated their value in the first two exercises. By the time I started taking them seriously a lot of the patterns like resource classes and schema validation were things I was reinventing in the project instead of just using things from what I had already practiced.

## Comments about the project

One of the difficult parts for me was the API design phase before any code was written. Deciding how the resource hierarchy (shipments, readings, alerts), should be and also figuring out which methods belong where felt confusing. On top of that, I felt writing the OpenAPI spec wqas slow because every small decision had consequences. Of course when the design was settled, the implementation itself was much easier.

The easiest part was the client, surprisingly. By the time I got to DL5 I had a clear idea of what the API could do, so building the three pages (index, shipment detail, map) was just about deciding what the user should see.
Overall I think the project structure we ended up with (separate src/, services/, client/, tests/) is something I am happy with. I might probably reuse them in future projects.

## Comments about the course

This course covered tons of useful materials and the project-based structure was the best way to offer those concepts. I understood REST much better than any single lecture or exercise about it. Having five deliverables and making sure we were on the right track was also the right call for this course.
Howev er, one thing that i really wished to have and I think would make this course much more interesting is having some even short videos about some of the more technical and delicate concepts of lovelace. I think reading long pages to implement something is sometimes discouraging for many students and videos can actually kepp them focused and more engaged with the material.

Also, I think if there were some sessions that students could present what they were doing, they could learn from eachother and it would be also be great for practicing presenting technical materials at such deep levels.

# Use of AI

**AI is forbidden in this section**
