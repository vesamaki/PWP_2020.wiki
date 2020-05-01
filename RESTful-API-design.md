# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must design the RESTful API.The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand REST principles</li>
<li>Understand connectedness and/or hypermedia</li>
<li>Design a small API</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 2. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

<strong>The recommended step-by-step process &nbsp;is:</strong>
<ol>
<li><strong>Identify all the resources</strong>&nbsp;to be exposed by the Web API. To that end, students should make an abstraction of the concepts defined in section 1. Be aware that a one-to-one mapping between the resources and the concepts defined in section 1 is not usually the best option. Sometimes it is better to pack several concepts in the same resource.</li>
<li><strong>Establish the resource hierarchy and assign a URI to each resource.</strong></li>
<li>Establish relations and possible actions among resources.&nbsp;<strong>Create the state diagram of your API.</strong></li>
<li><strong>Expose</strong>&nbsp;each one of the resources&nbsp;<strong>to the uniform interface</strong>.</li>
<li><strong>Design the resource representation using adequate format. </strong><br />
<ol>
<li>Define the media type and its extension (if any)</li>
<li>Define the profiles (if you are using an hypermedia format). Try to reuse existing profiles as much as possible. For instance, utilize schemas defined in <a href="http://schema.org/docs/schemas.html">schemas.org</a>.
<li>Do not forget to include the format of the requests. If you are using hypermedia format and the media type does not define the format of the requests, they must be defined in the profile. Otherwise, the request formats must be defined in the documentation.</li>
<ul>
</ul>
</li></ol></li>
<li><strong>Define protocol attributes</strong>: headers, possible response codes ... must be clearly specified both for requests and responses.</li>
<li>Define the&nbsp;<strong>error conditions</strong>. When errors are triggered?
<ul>
<li>Define the format of each HTTP error response, including message body, status code and headers.&nbsp;</li>
<li>It is recommended to use a hypermedia type for the response. <a href="http://soabits.blogspot.no/2013/05/error-handling-considerations-and-best.html">This blog post</a> contains some good recommendations.</li></ul></li></ol>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API design

## Resources and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<ol>
<li>Fill the table below with a description of the API resources</li>
<li>Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image</li>
</ol>
<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.5 points after completing this section.

<ul>
	<li>Resource table with URLs and short descriptions is provided: <strong>0.5</strong></li>
	<li>State diagram with transitions exists (see below): <strong>0.5</strong></li>
	<li>State diagram follows relationships from DL1: <strong>0.5</strong></li>
	<li>State diagram is correct, states make sense, transitions are clear and all possible transitions documented: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *This table might serve you as a guide*

**NOTES**
<ul>
<li>
Notes for the Client design (WAS NOT IMPLEMENTED): Our goal is to find out what is the cumulative duration of each individual component. This information can be calculated by first sending a GET-request for Equipment item. In addition to equipment item data, this will also list all components associated with the equipment. Second, we send a GET-request for Rides by equipment, which will return a list of rides with durations. Then for each component of the equipment, we set date_added as a filter condition and go through the list of rides. Ride datetime must be greater than or equal to date_added. From the resulting ride list we sum up all duration values.

On the other hand, could this be an automatically triggered function in the backend? Component-model could have a column "hours", which is updated by the function. The function could be auto-triggered, when specific data (such as new rides) is added or updated in the database, or maybe more simply, commanded by the client through the API.

The backend function could be triggered with a POST-request to Ride item -resource. The request body must have a unique item telling, which equipment the ride was ridden with. Thus, we can use this as a parameter in our function to update the hours data of all components associated with the equipment. This must, of course, be done after inserting the new ride to the database.

This way the client program could be at least that much simpler.
</li>
<li><strike>Need help with datetime ISO 8601 formats in client input and output from db.
User to input "2019-11-21 10:20:30", but API to see "2019-11-21T10:20:30"  
API to output "2019-11-21T10:20:30"</strike>Solved, although, maybe not an optimal design. Client inputs as "2019-11-21 10:20:30" and API outputs as "2019-11-21T10:20:30".
</li>
</ul>



|  Resource name      		| Resource url 												| Resource description				|
|:-------------------		|:------------												|:--------------------				|
|User collection      		|/api/users/												|All users of our API.				|
|User item					|/api/users/{user}/											|Single user representation. Incorporates ride collection.	|
|Equipment by user			|/api/users/{user}/all_equipment/							|All equipment owned by a user.		|
|Equipment item				|/api/users/{user}/all_equipment/{equipment}/				|Single equipment representation. Incorporates component collection.	|
|Component item				|/api/users/{user}/all_equipment/{equipment}/{component}/	|Single component representation.	|
|Rides by user				|/api/users/{user}/rides/									|All rides ridden by a user.	|
|Rides by equipment			|/api/users/{user}/all_equipment/{equipment}/rides/			|All rides ridden with an equipment. This is needed to sum up duration, while using component date_added as filter condition. 	|
|Ride item					|/api/users/{user}/rides/{ride}/							|Single ride representation.	|
|All equipment collection	|/api/all_equipment/										|All equipment of our API. Eg. for statistics.	|
|All components collection	|/api/components/											|All components of our API. Eg. for statistics.	|
|All rides collection		|/api/rides/												|All rides of our API. Eg. for statistics.	|



:pencil2: *Draw here your state machine diagram*

![API State diagram](https://github.com/vesamaki/PWP_2020/blob/master/imgWiki/PWP_DL3_API_State_diagram.png)

## Uniform interface

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Fill the following table with a description of how your resources are exposed to the uniform interface (GET, PUT/PATCH, POST and DELETE methods). You must describe the action executed in each request.  For example, a GET request to the URL /messages/{message_id} "gets the body and the title of a specific message".

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 0.75 point)</strong>
</summary>

<bloquote>
You can get a maximum of 0.75 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>0.75</strong></li>
</ul>
</bloquote>

</details>

___

:pencil2: *This table might serve you as a guide*

### Resource action table ###  

|Resource Name				|	GET		|	POST	|	PUT		|	DELETE	|  
|:--------------------------|:---------:|:---------:|:---------:|:---------:|  
|User collection			|	__X__	|	__X__	|	-		|	-		|  
|User item					|	__X__	|	-		|	__X__	|	-		|  
|Equipment by User			|	__X__	|	__X__	|	-		|	-		|  
|Equipment item				|	__X__	|	__X__	|	__X__	|	__X__	|  
|Component item				|	__X__	|	-		|	__X__	|	__X__	|  
|Rides by user				|	__X__	|	__X__	|	-		|	-		|  
|Rides by equipment			|	__X__	|	-		|	-		|	-		|  
|Ride item					|	__X__	|	-		|	__X__	|	__X__	|  
|All equipment collection	|	__X__	|	-		|	-		|	-		|  
|All components collection	|	__X__	|	-		|	-		|	-		|    
|All rides collection		|	__X__	|	-		|	-		|	-		|   

#### Resource action descriptions ####  
|User collection|/api/users/|  
|:--------------|:----------|  
|GET|Gets a list of all users|  
|POST|Adds a new user|  

|User item		|/api/users/{user}/|
|:--------------|:----------|  
|GET|Gets user's data|  
|PUT|Updates user's data|  

|Equipment by User|/api/users/{user}/all_equipment/|  
|:--------------|:----------|  
|GET|Gets a list of equipment owned by a user	|  
|POST|Adds a new equipment	|  

|Equipment item|/api/users/{user}/all_equipment/{equipment}/|  
|:--------------|:----------|  
|GET|Gets equipment's data. Includes collection of associated components 	|  
|POST|Adds a new component to equipment	|  
|PUT|Updates equipment's data	|  
|DELETE|Deletes equipment		|  

|Component item|/api/users/{user}/all_equipment/{equipment}/{component}/|  
|:--------------|:----------|  
|GET|Gets component's data	|  
|PUT|Updates component's data	|  
|DELETE|Deletes component		|  

|Rides by user|/api/users/{user}/rides/|  
|:--------------|:----------|  
|GET|Gets a list of rides ridden by a user	|  
|POST|Adds a new ride	|  

|Rides by equipment|/api/users/{user}/all_equipment/{equipment}/rides/|  
|:--------------|:----------|  
|GET|Gets a list of rides ridden with an equipment	|  

|Ride item|/api/users/{user}/rides/{ride}/|  
|:--------------|:----------|  
|GET|Gets ride's data	|  
|PUT|Updates ride's data	|  
|DELETE|Deletes ride		|  

|All equipment collection|/api/all_equipment/|  
|:--------------|:----------|  
|GET|Gets a list of all equipment	|  

|All components collection|/api/components/|  
|:--------------|:----------|  
|GET|Gets a list of all components	|  

|All rides collection|/api/rides/|  
|:--------------|:----------|  
|GET|Gets a list of all rides	|  


## API design

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 2 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="http://docs.tvflix.apiary.io/">TVflix service REST API</a> or <a href="https://cryptotrading.docs.apiary.io/#">Cryptotrading API</a>(created by previous year students) as a model.


For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including.
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of 13.75 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong></li>
<li>Each request has the correct media type: <strong>0.5</strong></li>
<li>The media type is used according to its specification: <strong>1.0</strong></li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a></li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong></li>
<li>Examples are provided for each request: <strong>0.5</strong></li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong></li>
<li>Examples are provided for each response: <strong>0.75</strong></li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong></li>
<li>Examples includes error responses <strong>0.25</strong></li>
<li>Examples provided in error responses do not contain errors <strong>0.5</strong></li>
<li>Examples provide all possible/reasonable error responses for each method <strong>0.5</strong></li>
<li>Examples have correct headers: <strong>0.5</strong></li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong></li>
<li>Examples use correct status codes: <strong>1.25</strong></li>
<li>Design is coherent: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

__NOTE!__  
Above I've defined eleven resources. However, because of time constraints, for the API design and implementation I will only select the following resources:  
|Resource name		|Resource	|  
|:--------------	|:----------|  
|User collection	|/api/users/|  
|User item			|/api/users/{user}/|  
|Equipment by user	|/api/users/{user}/all_equipment/|  
|Equipment item		|/api/users/{user}/all_equipment/{equipment}/|  
|Component item		|/api/users/{user}/all_equipment/{equipment}/{component}/|  

The reduced state diagram for the design and implementation:  
![API State diagram short](https://github.com/vesamaki/PWP_2020/blob/master/imgWiki/API_Design_diag_short.png)  

__NOTE__  
May need to think about component uniqueness constraints to enable history of components for each category. Maybe cannot have the name optional, or combine category with date added. Maybe force uniqueness in the API logic so, that only one component per equipment and per category can have date_retired != null. **Solved with UniqueContraint on category and date_retired. When adding a component, the first component of a category gets it's date_retired set to "9999-12-31 23:59:59" if user does not specify any date_retired, and this is considered the "active service" component.**  
<strike>Modify UniqueConstraint for Component-model to include category and date_retired. Thus no row can have the same category and dare_retired set to null.</strike>



:pencil2: <strong>Include here the link to the hypermedia API documentation </strong>

[Apiary API documentation](https://cyclistequipmentusageapipwpcourse.docs.apiary.io/#)

## REST conformance

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in the four principles: <strong>Addressability, Uniform interface, Connectedness, Statelessness</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8.0 points in this section:
<ul>
	<li>The justification is clear and coherent, and shows an understanding of REST principles: <strong>2.0</strong></li>
	<li>The Api is addressable (no errors regarding addressability): <strong>1.0</strong></li>
	<li>The Api uses correctly the uniform interface: <strong>1.0</strong></li>
	<li>The Api does not hold state in the server: <strong>0.5</strong></li>
	<li>The different resources of the API are connected, that is there are not isolated resources: <strong>2.0</strong>
		<ul>
			<li>isolated resource is a resource that either is not linked to from anywhere, or doesn't contain links itself</li>
		</ul>
	</li>
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*


The API meets REST principles. It is resource oriented and each resource is identified by a URI. In example, each user is a resource identified by the <user> in the URL route or address. The API returns the same data representation for the resource, when it's URL accessed regardless of client. Same goes for equipment and component resources. Therefore, the API is addressable. The API will respond with error messages if access to a resource unknown to the API is attempted.  

With this API the clients do not need to hold the state of the resources, since all state related information is stored in the API and passed on in the response data. Each HTTP request is independent. In this sense it is stateless.  

The API conforms with use of Uniform Interface with HTTP methods. Meaning, that every use of an HTTP method (i.e POST) performs equal type of action for each resource of the API. This API uses HTTP methods GET, POST, PUT and DELETE.  

Lastly, the API uses hypermedia to connect each resource to others according to the API state diagram. The client does not need to know the structure of the API resource hierarchy beforehand, but can follow the links provided with the response data of each resource. This allows for generality in client design. In this API, responses to requests of resource data includes link relations to other resources through the "\@controls" -tagged structure. These links include the related resources address within the API, uniform interface method to use, a title for the resource/action and the possible JSON schema by which to construct the request (if required by the method). There are no isolated resources in the API.  



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||||
||||
||||
||||
