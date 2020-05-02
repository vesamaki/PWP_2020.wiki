# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

There's plenty of future work ideas todo. Starting with for example the fact that while the current API implementation checks all the boxes for course requirements, it cannot perform the core purpose I had in mind in the design. Adding functionality for the Ride resources and actual calculation of accumulated hours used per component is the obvious todo to the API. There's also optimization to do with the date and time format for equipment and component resources. Currently all the date_added and date_retired fields need to be in format YYYY-MM-DD hh:mm:ss, but is such precision really necessary for all these? Maybe for the database it could be even microsecond precise, but the client should not need that in their input or display.

There's no pagination functionality in the API or the client. It would be useful and quite required if an equipment start to have tens of components associated.

Todays obvious requirements are encrypted connections and authentication. This is completely lacking from the API and client. ATM, anyone can modify any user's equipment and component data. Not a desirable condition to say the least.

If I had the time, I'd remake the whole client to some graphical UI design. The usability of the CLI tool is not what I'd like to work with on the long run.

One additional functionality could be to allow addition of used components. In the request the client could specify the current hours accumulated for a component, while adding it.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

This course again brought forth my age old problem of over specifying things and "hoarding" of work. I know I do it because I get (and want to get) excited about the work to pump up motivation. And when I get excited about anything, I do meticulous work and often end up spending too much time optimizing things. In the course of this project, I should have eased off with the db and API design from the start to save me a lot of work hours.

The best part of this course has been to understand what RESTful means and idea of "Hypermedia driven API". However, on the practical side, the most useful knowledge and skill I gained were Python skills. Also, especially with unit-testing. I have a concrete understanding what an "API" is.

From the perspective of my API's design and programmable web, I'm not sure I can tell what I should have done differently. This was my first project into the topic, and while I spent four months with it, I feel there's so much more to learn. I would need many more projects to develop the maturity in knowledge and skills to figure out the "best practices" of the trade.


## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

I think the most difficult parts to understand in the course were things actually related to the project layout parts of the API application (and I know it was extra). Dividing the app to multiple modules within a package. With this I spent a lot of time. Also the testing part was hard to understand first and the fixtures and "yielding of the app". Gladly, Mika had all the patience in explaining what all that meant over Mattermost. In addition, the Flask Blueprints -part and it's workings are still a bit of a fuzzball to me. I couldn't necessarily explain to a friend of the top of my head how that works. Ah, and the MOST difficult part of the project was to understand Flask and SQLAlchemy documentation. It is very generic and not all that friendly to noobs.

Easiest part. Definitely communication with course staff. You were wonderful and helped me a lot with all my questions along the way.

## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your text*

Maybe I'm feeling the study exhaustion by now, but I'm not all that convinced, that the JS and JQuery stuff was that necessary. I spent so much energy in learning the Python of this course, and then you throw yet another language at me right at the end. I must admit it felt rather frustrating. Would it be possible to instead include some exercise with a python GUI library?

I think you should much more strongly emphasize in the beginning of the course and in the course description, that people should take the Python Elementary programming course first or at the same time. It really helped me and without that material, I don't think I could have done this project.

Also, maybe it's the fact that was not that skilled with python in the beginning and that I did this course fully remotely, but the work load for me was much much greater than 5 points. I estimate I spent close to 300 hours, if not more.

I must say, that the Mattermost concept of having one of the staff to chat with (at best) in real time is a wonderful feature of this course and Oulu University in general. I haven't come across this good service for remote students in other universities. I understand it takes a lot from you, but keep it up, if you can! Generally, the Lovelace platform is also very nice.

During the course I've had other things in mind as feedback, but I've written many of those to the exercise feedbacks of Lovelace.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||||
||||
||||
||||
||||
