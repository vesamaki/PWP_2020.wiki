# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<li>A simple testing showing that your ORM works as expected</li>

<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
<li>Write tests</li>
</ol>
</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 9 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# Database design and implementation

## Database design
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.75</strong> points after completing this section.
<ul>
<li>Design of database is coherent: <strong>1.0</strong></li>
<li>Each model and its attributes are named: <strong>0.5</strong></li>
<li>Details for attributes are provided (datatype, default value, characteristics etc.): <strong>0.5</strong></li>
<li>Foreign keys follow the relationship diagram from deadline 1: <strong>0.75</strong>
	<ul></li>
		if necessary, you can update your diagram
	</li></ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

Model: **User**  
Table for storing user info, keeping it simple.  
uri is formed by name + id in the API.  

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|	id	|	Integer	|	Positive values	|		|	Unique	|	PK	|
|	uri	|	String(128)	|	Positive values	|		|	Unique	|		|
|	name	|	String(64)	|		|		|	Not Nullable, Unique	|		|


Model: **Equipment**  
Table for storing equipment information.  
uri is formed by name + id in the API.  
Category for type of riding so this could be "road bike", "mountain-bike" or something else. However, structure not restricted to bikes, so "Helmet-light" could work just as well.  
Equipment must be uniquely named. Category, brand, model and date_added are also compulsory.  
Equipment name and owner form a unique constraint.  
Equipment considered as "retired", if date_retired is given.  
Equipment tied to owner with foreign key of User.id. Thus a user can have more than one equipment.  

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|	id	|	Integer	|	Positive values	|		|	Unique	|	PK	|
|	uri	|	String(128)	|	Positive values	|		|	Unique	|		|
|	name	|	String(64)	|		|		|	Not Nullable, Unique	|		|
|	category	|	String(64)	|		|	Road-bike, MTB, Helmet-light, etc. bike or top class	|	Not Nullable	|		|
|	brand	|	String(64)	|		|		|	Not Nullable	|		|
|	model	|	String(128)	|		|		|	Not Nullable	|		|
|	date_added	|	DateTime	|	Format: YYYY-MM-DD HH:MI:SS. 	|	When equipment was taken to use	|	Not Nullable	|		|
|	date_retired	|	DateTime	|	Must be greater than date_added. Format: YYYY-MM-DD HH:MI:SS. 	|	When the equipment was taken out of use	|	Nullable	|		|
|	owner	|	Integer	|	Positive values	|	Id of user	|	Set to null, if user deleted	|	FK	|

Model: **Component**  
Table for components. Similar to equipment.  
uri is formed by name + id in the API.  
Component can be optionally named. Category, brand, model and date_added are compulsory.  
Category for type of component in the associated equipment. However, structure not restricted to biking, so a "battery" could be a component of a Helmet-light.  
Component category and date_retired form a unique constraint.  
Component considered "retired", if date_retired is given.  
A component will be retired if the associated equipment is retired. Implemented in API code.  

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|	id	|	Integer	|	Positive values	|		|	Unique	|	PK	|
|	uri	|	String(128)	|	Positive values	|		|	Unique	|		|
|	name	|	String(64)	|		|		|	Not Nullable	|		|
|	category	|	String(64)	|		|	Front-tire, rear-derailleur, battery, etc. component or subclass	|	Not Nullable	|		|
|	brand	|	String(64)	|		|		|	Not Nullable	|		|
|	model	|	String(128)	|		|		|	Not Nullable	|		|
|	date_added	|	DateTime	|	Format: YYYY-MM-DD HH:MI:SS. 	|	When component was installed	|	Not Nullable	|		|
|	date_retired	|	DateTime	|	Must be greater than date_added. Format: YYYY-MM-DD HH:MI:SS. 	|	When component was removed	|	Nullable	|		|
|	equipment_id	|	Integer	|	Positive values	|	Associated equipment id	|	Unique	|	FK	|

Model: **Ride**  
Table for storing rides.  
uri is formed by name + id in the API.  
Ride must be given a name.  
Ride name and equipment_id form a unique constraint.  
Duration must be greater than zero.  
Each ride is associated with only one equipment, which was used in it.  
Each ride is associated with a user (or users in the case of tandem-bikes), who rode it.  

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|	id	|	Integer	|	Positive values	|		|	Unique	|	PK	|
|	uri	|	String(128)	|	Positive values	|		|	Unique	|		|
|	name	|	String(64)	|		|		|	Not Nullable, Unique	|		|
|	duration	|	integer	|	Greater than zero	|	Duration of ride in seconds	|	Not Nullable	|		|
|	datetime	|	DateTime	|	Format: YYYY-MM-DD HH:MI:SS. 	|	UTC-time	|	Not Nullable	|		|
|	equipment_id	|	Integer	|	Positive values	|	Id of equipment	|	Unique	|	FK	|
|	rider	|	Integer	|	Positive values	|	Id of user	|		|	FK	|

:pencil2: *Do not forget to include a diagram presenting the relations*

![ER Diagram](https://github.com/vesamaki/PWP_2020/blob/master/imgWiki/PWP_DL2_ER_Diagram.png)

[ER Diagram with LucidChart](https://www.lucidchart.com/invitations/accept/8b056755-578b-41f5-bf48-20b70ff5d87a)


**Just notes**

For User  
Count of rides available through query.  
Accumulated ride duration available through query.  
For Equipment  
Retiring of equipment retires all associated components  
Requesting equipment data will query all components and subquery each components duration. (See below function description and run it for all components associated with equipment)  
For Component  
Accumulated duration for a component is queried upon request. Make a query, which will return the sum of all rides duration done with equipment using this component from date_added to date_retired. ...probably going to need some help with this....

## Database implementation
---
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
		<li>Instruction on how to run the tests of your database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

<strong>NOTE</strong>: Your code MUST be clearly documented.  Check Exercise 1 for examples on how to document the code.

<strong> In addition, it should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Instructions to set up the database and run the tests are provided in the README.md file: <strong>0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>Table in the previous section covers all implemented models: <strong>0.5</strong></li>
	<li>All properties of the table in the previous section are implemented correctly in the model (using correct types...): <strong>0.75</strong></li>
	<li>All Relations are correctly implemented (<i>0.25</i> if 1 or 2 minor errors, <i>0</i> otherwise): <strong>0.5</strong></li>
	<li>The code has clear structure and naming for variables and methods: <strong>0.75</strong></li>
	<li>Methods inside models (if any) are correctly documented in the code (functionality, input, output): <strong>0.25</strong></li></ul>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

### Database testing
---
<details>
<summary>
:computer:&nbsp;&nbsp;<strong>Software that must be included in the section</strong>
</summary>

<bloquote>
<p>
In this course, showing that your code works is primarily your responsibility. Therefore we expect test cases that show that all of your methods work not just with correct parameters, but that they also handle error situations correctly. Tests should always cover the most common error scenarios that are easy to predict (e.g. trying to edit something that doesn't exist, trying to create duplicate primary keys etc.) Each test case has to clearly show what it tests, what test parameters it uses and finally to show that result was as expected.
</p>
<p>You should follow the testing methodologies shown in Exercise 1.</p>
<p>Some guidelines for the testing:</p>
<ul>
		<li>The code of the test MUST be commented indicating what are you testing in each case.</li>
		<li>For each model the test script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model from the database</li>
                                <li>Test possible errors conditions (e.g. Integrity Errors)</li>
			</ul>
		</li>
</ul>

<li>We recommend to include a set of scripts to setup your database and run your test.</li>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>3.0</strong> points.
<ul>
<li>Methods in the test are correctly documented (functionality of each method): <strong>0.5</strong>(<i>0.25</i> if not all covered / <i>0</i> if just a few are covered)</li>
<li>The test case cover all models in the database: <strong>1.0</strong> (<i>0.5</i> if not all methods covered (~90% coverage) / <i>0</i> if just a few methods covered).
	<ul>
		<li>In order to get full points, all CRUD methods should be tested for each model. For each model the script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model instance from the database</li>
			</ul>
		</li>
		<li>You should try to force errors (for instance, try to break foreign keys relations)</li>
	</ul>
</li>
<li>Test cases cover also errors scenarios: <strong>0.5</strong></li>
<li>The model implementation do not have errors : <strong>1.0</strong></li>
</ul>

</bloquote>

</details>

:pencil2: *You do not need to write anything here. Just complete the implementation*

---
## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||||
||||
||||
||||
||||
