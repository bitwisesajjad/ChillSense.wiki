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

## Lessons learnt

One of the things that i would do differently is writing tests earlier, much sooner than DL3. I feel we should have written the tests while bulding the APIs, not after most of its structure was actually built.
Also, i would spend much more time on exercises because they were actually really useful. I think I udnerestimated their value in the first two exercises.

---

:pencil2: _Write here your text_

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

:pencil2: _Write here your text_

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

:pencil2: _Write here your text_

---

# Use of AI

**AI is forbidden in this section**
