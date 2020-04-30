# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be:

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your description*

**Cyclist equipment usage API**

The purpose of this API is to help enthusiastic cyclist who are interested in the condition of their equipment (mainly bikes) to keep track of ridden hours per bike and per component.
Especially in mountain biking, the suspension parts found in modern bikes have recommended service intervals given by the manufacturer in hours. Yet, for many people, myself included, it's hard to commit to consistent manual logging. However, many of us cyclists like to record GPS-tracks of our rides, which is an excellent source for ride duration data. So, as long as one keeps track of which parts are put in to the bikes and when they are replaced, we can put a computer to do the tracking for us, provided that we upload our GPS-track to the system.

The main idea is, that using this API, it's possible to set up accounts and input information on equipment and subcomponents. Also, instances of individual rides can be input per account including duration and the system will calculate accumulated hours for each component. This information can be retrieved through the API to help make decisions about maintenance and replacement of component.

Basic functions of the API are to
<li>Create user accounts</li>
<li>Store equipment and component information of a user</li>
<li>Modify or delete equipment and component info of a user</li>
<li>Store ride duration information of a user</li>
<li>Modify or delete ride info of user</li>
<li>Retrieve equipment and component information of a user</li>
<li>Retrieve ride information of a user</li>

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be:

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it.


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text and draw the diagram*

The API keeps track of USERS, who can own EQUIPMENT (bikes and components)

API allows creation of USERS, with ID, COUNT of rides and ACCUMULATED DURATION.  
User can add equipment.
User add components to equipment.
User can modify equipment component details, retire existing parts and adding new ones.
* Equipment includes information on NAME, BRAND, MODEL, DATE, DATE RETIRED.
* Sub-components include information on ID (autogenerated), CATEGORY (fork/shock/front-wheel/front-tyre...), BRAND, MODEL, DATE INSTALLED, ACCUMULATED DURATION, DATE RETIRED.
    * While adding equipment, user may to also add components. For a component, if no date_installed is given, then equipment date is used.
    * A component can be retired, and thus will no longer accumulate duration.
    * New components can be added, and accumulate usage duration individually.
    * Data input for components is not mandatory.

Users can request listing of all their equipment.
* Will show table for each equipment with rows for each sub-component and associated information.

User can delete equipment by NAME.  
User can delete a specific component of an added equipment by ID.  
Users can record RIDES.
* Rides include information on activity ID (autogenerated), DATE and TIME (started), DURATION and used equipment.
* Server side keeps track of cumulated statistics for count of rides, accumulated duration of all rides and per equipment for each user.

Users can request listing of all their rides.
* Will return table with rows for each ride and associated information.

Users can request listing of a specific ride by ID.  
Users can update data of a specific ride by ID.  
Users can delete a ride specified by ID.
* _HOW TO UPDATE ACCUMULATED STATISTICS IN BACKEND? EVERYTIME when adding/updating/modifying? PERIODICALLY once in 10min / one hour/ a day?_

![Concepts & Relations Diagram](https://github.com/vesamaki/PWP_2020/blob/master/imgWiki/MainConcepts%26Relations.PNG)

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*

Fitness clubs with indoor spinning bikes! A fitness club chain could use this API to setup tracking of their indoor spinning bikes maintenance across all their clubs. They could create a client, which could manage the addition of users (each club), addition, modification and deletion of equipment (spinning bikes) and the addition, modification, deletion and retiring of components. Then, if the bikes had the appropriate "smartness" they could be setup to use this API directly to store their usage (ride) data. The fitness club chain management can the do regular checks over the API on which bikes are due to maintenance according to their usage accumulation.

A bicycle shop could create a client, which could send notifications to past customers. For this they would use this sort of API to access client and equipment information. Then at certain intervals, or times of slow business (i.e during off season, like every October or January) they can query their customers info. The client could check each active component duration against known service intervals. Using this info the bike shop could advertise to their customers that "Hey, did you know your component x is close to next round of maintenance? How about bringing it to service again soon?". This would of course require, that the service running the API is also used by the customers on a regular basis, storing their ride information as public data. In real life, this could be i.e Strava. The bike shop would also need to know the customers account name in order to make the queries.

For this course project work, I will limit the functionality in the client program to only accept manual duration data input. Further development would be to include .gpx-file uploading and parsing.  
Also, finally, we could integrate with an API of a fitness service like Strava or Suunto Movescount, where our devices automatically upload recordings and automate the system, further removing manual input from the user.


## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

Laita tähän Strava API kuvaus
[Swagger Strava API V3 Playground](https://developers.strava.com/playground/#/)

Strava API V3 is an API provided by the social-fitness network Strava. It uses RESTful calls and it's responses are formatted in JSON. The idea behind my project API rose from me personally using this service, and that it lacks (or at least lacked last time I checked) one certain functionality.  
The core purpose of the API is to keep track of Athletes workout data. Users can record activities and the site displays statistics and traversed route on map etc. Many social-networking features are also implemented, such as kudoing, adding photos, tagging companions etc. Where my idea specifically rose from is the ability to add gear that users use during workouts, such as bikes. For bikes users can also include components and the service tracks the cumulative distance for each bike and individual components. But it doesn't give you the cumulative usage time, which would be important for the home-mechanic wanting to adhere their components service intervals.

Strava provides a "playground" for getting familiar with the API at [Strava API V3 Playground](https://developers.strava.com/playground/#/). Another for documentation of API is at [Strava Developers](https://developers.strava.com/docs/reference/).  
The API is a RESTful service, but not Hypermedia driven if I'm interpreting the calls and responses right. The sites show example responses for each resource's HTTP call. The response data is in JSON, and basically for each resource it provides an 'id' (the resource URI) for associated resources. No hypermedia features present.

As an example, Strava's own Mobile app uses the API, as well as many 3rd party services. For example, Elevate for Strava, which provides additional data and statistics based on users data, which it accesses through Strava API. Also, a great number of companies manufacturing fitness tech, such as Garmin and Suunto, provide services that synch data recorded with their devices directly to Strava via the API.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||||
||||
||||
||||
||||
