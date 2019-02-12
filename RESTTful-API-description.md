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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points after completing this Chapter. More detailed evaluation is provided after each heading.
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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>1.0</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: Limping Data of Patients API is a web API that serves the purpose of storing medical records for limping patients. The user inputs raw data in a specific format, then the API analyses it and shows the end results which are stored systematically and can be compared to each other. The results are shown and organized in diagrams for specific details or shown in a bar for simplified comparison to the threshold.   
Client using this service may implement applications similar to Google Fit.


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



:pencil2: The API allows users to register. The user profile contains basic information such as: name, surname, age and gender. The profile will be populated with diagrams displaying tests that the user has taken and for each of these, a numerical value which can be compared to a predefined threshold associated with a description that shows the severity. 
After storing different data, the user can check his progress by comparing previous results through the API in order to find out if there is been an improvement. The comparison will show in details how the results differ by displaying limping specific data in the form of the graphs. The progress can be filtered by specific timelines or by comparing specific selected tests to each other. The user can check through the API if there is a need to go to the doctor.
The personal information of the user can be edited at any point and the user can also edit or delete previous tests in case of inaccuracies.
The user inputs tests as a list of tuples and the API executes analytic functions in order to transform the data into a simplified form.


![Concept Diagram](https://raw.githubusercontent.com/Jonada1/PWP/master/Untitled%20Diagram.png)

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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.5</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>1.0</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: Two clients that can use the web API are an android application which will be used to measure the data of limping and one application which gets the graphs of the test and visualizes them (frontend). The client wants to register a user profile or update it. Considering the endpoint is /register. For HTTP header GET and POST the endpoint is /register. In case of GET, the endpoint returns list of patient profiles and using POST the a new profile can be added. So, GET register/1 will return details for patient profile number 1, PUT /register/1 will update the patient profile number 1 and DELETE register/1 will delete the patient profile number 1. Individual patients can also register and update their profile using POST, PUT and DELETE. The data that will be exchanged can be patientid, name, surname, age, gender, testname, value, updateDateTime etc.
The client wants to compare the test values of a particular patient based on dates. Considering the endpoint convention is /patient. So in such case, for patient 1, a query string with appropiate values can be used. For example, http://limpingdata.com/patient?patientid=1&testid=1&updateDateTime=20190101T1500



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



:pencil2: The Care Connect FHIR API (https://nhsconnect.github.io/CareConnectAPI/index.html) provides a RESTful interface that supports the delivery of healthcare services. The API returns information of patients like medications, allergies etc and also provides information of location and medical organization from which the data has been fetched. In one word, this API support delivery of health care by fetching information and data accross different medical care settings through nationally defined INTEROPen FHIR® resources. This is a UK based health care support solution.
It is already mentioned in the documentation that the architectural style of the API is REST as it is inoperable by clients, supported request format is URI Query String because the search string for all types of records refer to URL element using GET method and supported response format is JSON, XML because the "Accept" header mentioned for the response is either application/json+fhir or application/xml+fhir and is not hypermedia driven becasue the API does not provide hyperlinks of expressing the resources of the API to submit request and get response. One of the example of client using this API is www.interopen.org



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Api Overview|Jonada Ferracaku|2 hours| 
|Main concepts and relations|Jonada Ferracaku|1 hour| 
|UML Diagram|Jonada Ferracaku|1 hour| 
|API Uses|Parsa Sharmila|1 hour| 
|Similar Api Studies|Parsa Sharmila|2 hours| 
|Mobile app implementation|Ciprian Florea|3 hours| 