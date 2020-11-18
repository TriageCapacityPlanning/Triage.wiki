# Design Document
### Project:  Triage Capacity Planning System

### Version 1.0

**Last revised:** November 18th, 2020

### Team Members

Sam Cymbaluk - 400138646

Shawn Esseltine - 400145888

Daniel Rubinstein - 400111892

Nikhail Singh - 400069771

Kristie Tom - 400018028

# **TODO**:
remove errors
add links 
figure out layout 
clean up
update Table of contents

# Table of Contents
- [**TODO**:](#todo)
- [Errors](#errors)
- [Modules and Module Interfaces:](#modules-and-module-interfaces)
  - [UI Modules](#ui-modules)
    - [Prediction Module](#prediction-module)
      - [Depends on](#depends-on)
      - [Interface](#interface)
        - [function getPrediction(): void](#function-getprediction-void)
        - [function getPredictionService(url: string): Object](#function-getpredictionserviceurl-string-object)
      - [Secrets (Implementation Details)](#secrets-implementation-details)
    - [Admin Module](#admin-module)
      - [Depends on](#depends-on-1)
      - [Interface](#interface-1)
        - [function updateCurrentWaitlist(): void](#function-updatecurrentwaitlist-void)
      - [Secrets (Implementation Details)](#secrets-implementation-details-1)
  - [Backend Modules](#backend-modules)
    - [Rest API Spec Version v1](#rest-api-spec-version-v1)
      - [Depends on](#depends-on-2)
      - [Interface](#interface-2)
        - [GET v1/predict](#get-v1predict)
          - [Query Parameters](#query-parameters)
          - [Response](#response)
          - [Secrets (Implementation Details)](#secrets-implementation-details-2)
        - [PUT v1/upload/waitlist](#put-v1uploadwaitlist)
          - [Query Parameters](#query-parameters-1)
          - [Body Parameters](#body-parameters)
          - [Headers](#headers)
          - [Response](#response-1)
          - [Secrets (Implementation Details)](#secrets-implementation-details-3)
        - [PUT v1/upload/past-appointments](#put-v1uploadpast-appointments)
          - [Query Parameters](#query-parameters-2)
          - [Body Parameters](#body-parameters-1)
          - [Headers](#headers-1)
          - [Response](#response-2)
          - [Secrets (Implementation Details)](#secrets-implementation-details-4)
        - [GET v1/models](#get-v1models)
          - [Query Parameters](#query-parameters-3)
          - [Headers](#headers-2)
          - [Response](#response-3)
        - [PATCH v1/models/use](#patch-v1modelsuse)
          - [Query Parameters](#query-parameters-4)
          - [Headers](#headers-3)
          - [Response](#response-4)
      - [Secrets (Implementation Details)](#secrets-implementation-details-5)
    - [Database Module](#database-module)
      - [Depends on](#depends-on-3)
      - [Interface](#interface-3)
        - [Clinic](#clinic)
        - [Users](#users)
        - [TriageClasses](#triageclasses)
        - [Models](#models)
        - [Schedules](#schedules)
      - [Secrets (Implementation Details)](#secrets-implementation-details-6)
    - [Triage Controller](#triage-controller)
      - [Depends on](#depends-on-4)
      - [Interface](#interface-4)
        - [TriageController(): TriageController](#triagecontroller-triagecontroller)
        - [function predict(clinic_id, parameters): Schedule](#function-predictclinic_id-parameters-schedule)
        - [function getDataManager(clinic_id): DataManager](#function-getdatamanagerclinic_id-datamanager)
        - [function getModelManager(clinic_id): ModelManager](#function-getmodelmanagerclinic_id-modelmanager)
      - [Secrets (Implementation Details)](#secrets-implementation-details-7)
    - [ML Training Module](#ml-training-module)
      - [Depends on](#depends-on-5)
      - [Interface](#interface-5)
      - [Secrets (Implementation Details)](#secrets-implementation-details-8)
    - [Simulation Module](#simulation-module)
      - [Depends on](#depends-on-6)
      - [Interface](#interface-6)
        - [Simulation(clinic_id, parameters, wait_list): Simulation](#simulationclinic_id-parameters-wait_list-simulation)
        - [function simulate(duration): Schedule](#function-simulateduration-schedule)
      - [Secrets (Implementation Details)](#secrets-implementation-details-9)
- [Likely Changes](#likely-changes)
  - [Data](#data)
  - [Behaviour](#behaviour)
    - [UI](#ui)
    - [API](#api)
    - [Triage Controller / Simulation Module](#triage-controller--simulation-module)
    - [ML Module](#ml-module)
  - [Hardware Specifics](#hardware-specifics)
  - [Security Requirements](#security-requirements) 

# Errors

there are links to errors as in this section
ERROR:
undefined internal link to this URL: "#heading=h.nwune7wtv6us".link text: above
?Did you generate a TOC?


ERROR:
undefined internal link to this URL: "#heading=h.vsz4k78nyvib".link text: Secrets (Implementation Details) section
?Did you generate a TOC?

* Tables are currently converted to HTML tables.

ERROR:
undefined internal link to this URL: "#heading=h.3cn6cu69jfpf".link text: Prediction models
?Did you generate a TOC?

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 3; WARNINGs: 0; ALERTS: 3.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>

# Modules and Module Interfaces: 


## UI Modules


### Prediction Module

_A page that creates predictions for the optimal safe schedule given the clinic constraints._


#### Depends on



*   REST API
*   Angular


#### Interface

The UI interface for the prediction module is defined graphically as a form that when inputted the following constraint parameters:



*   _Prediction duration: int_
*   _Daily slots available: int_
*   _Target service % for patient **α<sub>i</sub>**_: _int, for each triage category denoted as **α<sub>i</sub>**_

It returns the number of expected patients for each triage category (i.e. urgent patient, semi-urgent patient, etc.); the number of slots needed for each respective patient category; and the percentage of patients that are able to be seen within the respective prediction duration.

Below are the major UI methods used to get the predictions:


##### function getPrediction(): void

Gets the user input which are stored as private state variables and generates a URL and invokes the _getPredictionService_ method.

**Returns**



*   void


##### function getPredictionService(url: string): Object

Makes an http request to the REST API to get the prediction given the url.

**Parameters**



*   url &lt;string> - the request url

**Returns**



*   Object - the http request response body


#### Secrets (Implementation Details)



*   The user input updates the state of the angular component (which is used to create the prediction module). Once all the fields are validated, for their correct type
*   The user inputs must be type validated using REGEX matching
*   Dynamic reloading is done via angular observables


### Admin Module

_Allows any technical or administrative staff to upload new data, and change any default behaviours._


#### Depends on



*   REST API
*   Angular
*   angular-file-uploader


#### Interface

The UI interface for the admin module is defined graphically in 2 parts:

**i) Data uploading**

More up-to-date data can be uploaded to keep the predictions relevant. Therefore the following can be uploaded in a dropbox:



*   Most recent patient waitlist
*   Past patient visitation patterns

**ii) Configuration settings**

Changing any default values can be done via a form that intake the following parameters:



*   The default prediction constraint values (mentioned 

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "above"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[above](#heading=h.nwune7wtv6us))


##### function updateCurrentWaitlist(): void

The file stored in the module state as a private variable is sent in the post body to the REST API

**Returns**



*   void


#### Secrets (Implementation Details)



*   Dynamic reloading is done via angular observables


## Backend Modules


### Rest API Spec Version v1

_Some description_


#### Depends on



*   Triage Controller
*   Flask
*   api.resources.predict
*   json
*   math
*   model.load_and_predict
*   scipy


#### Interface

The flask API interface can be defined via a REST schema


##### GET v1/predict

Given the following prediction constraint parameters, fetch the current wait list, get the patient arrival distribution, and then calculate the number of slots to allocate per triage class that maximizes the number of patients seen while satisfying the prediction/query parameters constraints. See the 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Secrets (Implementation Details) section"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Secrets (Implementation Details) section](#heading=h.vsz4k78nyvib) for details.


###### Query Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Type
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>prediction-length-days</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The time period of the prediction. The prediction window is <em>the current date</em> + <em>predictionLengthDays</em>. <strong>Required.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>daily-slots-available</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The clinic’s daily clinic slots. <strong>Required.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>min-rate-by-patients-class</strong>
   </td>
   <td><em>str</em>
   </td>
   <td>A stringified JSON of the minimum rate (percentage as an float or positive int) of patients seen within a deadline per triage class (provided in <em>deadlineInWeeksByPatientClass</em>). <strong>Required.</strong>
<p>
For example consider the following triage classes:
<ul>

<li>high - at least 95.1% of patients must be seen within x<sub>1</sub> weeks

<li>medium - at least 90% of patients must be seen within x<sub>2</sub> weeks

<li>low-priority - at least 0% of patients must be seen within x<sub>3</sub> weeks

<p>
Some corresponding valid query values are:
<ul>

<li>"{\n  \"high\": 95.1,\n  \"medium\": 90,\n  \"low-priority\": 0\n}"

<li>"{\"urgent\": 95,\"semi-urgent\": 90,\"standard\": 0}"
</li>
</ul>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>deadline-in-weeks-by-triage-class</strong>
   </td>
   <td><em>str</em>
   </td>
   <td>A stringified JSON of seen-patient deadlines for each triage class (in weeks) as strictly positive numbers. <strong>Required.</strong>
<p>
For example consider the following triage classes:
<ul>

<li>high - at least y<sub>1</sub>% patients must be seen within 2 weeks

<li>medium - at least y<sub>2</sub>% patients must be seen within 4 weeks

<li>low-priority - at least y<sub>3</sub>% patients must be seen within 3.5 weeks

<p>
A corresponding valid query value is: "{\"high\": 2,\"medium\": 4,\"low-priority\": 3.5}"
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>clinic-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of a clinic. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Response


<table>
  <tr>
   <td>Code
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>200</strong>
   </td>
   <td>Request is successful. Returns a JSON object in the form of  <code>Prediction</code>
   </td>
  </tr>
  <tr>
   <td><strong>400</strong>
   </td>
   <td>Bad request. Parameter types are invalid
   </td>
  </tr>
</table>


Below is some JS pseudocode for type defining


```javascript
type Number_By_Triage_Class = {
	urgent: number
	'semi-urgent': number
	standard: number
}

type Prediction: = {
	totalPatients: number;
	totalSlots: number;
	expectedPatients: Number_By_Triage_Class;
	slots: Number_By_Triage_Class;
	patientsSeenRate: Number_By_Triage_Class;
}
```



###### Secrets (Implementation Details)



*   When the endpoint is invoked, `load_and_predict_patient_total `is invoked as a subroutine and returns the total number of patients predicted. From this, scipy linear optimization is used to find the maximum number of patients that can be seen within the rate of each patient seen given as a lower bound (>=) or exact bound (=) and within the appointment deadlines. If no solution is found, a greedy algorithm for the number of slots is implemented, favouring patients by triage class priority. The slot distribution result is returned.


##### PUT v1/upload/waitlist

Send the most current clinic waitlist to base predictions off of. Restricted to privileged users.


###### Query Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Type
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>clinic-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of the clinic. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Body Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>files</strong>
   </td>
   <td>File containing the current waitlist. .txt, .docx, and .csv are accepted. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Headers


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>user-pass</strong>
   </td>
   <td>The hashed user’s password. <strong>Required</strong>
   </td>
  </tr>
</table>



###### Response


<table>
  <tr>
   <td>Code
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>200</strong>
   </td>
   <td>Request succeeded
   </td>
  </tr>
  <tr>
   <td><strong>400</strong>
   </td>
   <td>Bad request. Invalid file type, or no file was given.
   </td>
  </tr>
  <tr>
   <td><strong>401</strong>
   </td>
   <td>Unauthorized
   </td>
  </tr>
</table>



###### Secrets (Implementation Details)



*   Contents of the file are validated


##### PUT v1/upload/past-appointments

Send the past appointment history by triage class data to base predictions off the most recent data history. Restricted to privileged users.


###### Query Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Type
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>clinic-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of the clinic. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Body Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>files</strong>
   </td>
   <td>File containing the current waitlist. .txt, .docx, and .csv are accepted. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Headers


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>user-pass</strong>
   </td>
   <td>The hashed user’s password. <strong>Required</strong>
   </td>
  </tr>
</table>



###### Response


<table>
  <tr>
   <td>Code
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>200</strong>
   </td>
   <td>Request succeeded
   </td>
  </tr>
  <tr>
   <td><strong>400</strong>
   </td>
   <td>Bad request. Invalid file type, or no file was given.
   </td>
  </tr>
  <tr>
   <td><strong>401</strong>
   </td>
   <td>Unauthorized
   </td>
  </tr>
</table>



###### Secrets (Implementation Details)



*   Contents of the file are validated


##### GET v1/models

Get a list of all the prediction models for a particular clinic. Restricted to privileged users.


###### Query Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Type
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>clinic-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of the clinic. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Headers


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>user-pass</strong>
   </td>
   <td>The hashed user’s password. <strong>Required</strong>
   </td>
  </tr>
</table>



###### Response


<table>
  <tr>
   <td>Code
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>200</strong>
   </td>
   <td>Request succeeded
   </td>
  </tr>
  <tr>
   <td><strong>400</strong>
   </td>
   <td>Bad request. Invalid file type, or no file was given.
   </td>
  </tr>
  <tr>
   <td><strong>401</strong>
   </td>
   <td>Unauthorized
   </td>
  </tr>
</table>



##### PATCH v1/models/use

Update a clinic’s prediction simulator to use a particular model. Restricted to privileged users.


###### Query Parameters


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Type
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>clinic-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of the clinic. <strong>Required.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>model-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of the pre-existing prediction model to currently use. <strong>Required.</strong>
   </td>
  </tr>
</table>



###### Headers


<table>
  <tr>
   <td>Parameter
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>user-pass</strong>
   </td>
   <td>The hashed user’s password. <strong>Required</strong>
   </td>
  </tr>
</table>



###### Response


<table>
  <tr>
   <td>Code
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>200</strong>
   </td>
   <td>Request succeeded
   </td>
  </tr>
  <tr>
   <td><strong>400</strong>
   </td>
   <td>Bad request.
   </td>
  </tr>
  <tr>
   <td><strong>401</strong>
   </td>
   <td>Unauthorized
   </td>
  </tr>
</table>



#### Secrets (Implementation Details)



*   

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Prediction models"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Prediction models](#heading=h.3cn6cu69jfpf) have a creation date. Using this date, a cron job removes models that exceed a configurable retention time. This way, the list of models does not grow infinitely.


### Database Module

_A Postgres database that stored all the persistent data for Triage_


#### Depends on



*   Postgres


#### Interface

The database interface consists of the tables and views.


##### Clinic


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><span style="text-decoration:underline;">id</span>
   </td>
   <td>int
   </td>
   <td>Unique clinic identifier 
   </td>
  </tr>
  <tr>
   <td>name
   </td>
   <td>string
   </td>
   <td>Human friendly name for the clinic
   </td>
  </tr>
</table>



##### Users


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><span style="text-decoration:underline;">id</span>
   </td>
   <td>int
   </td>
   <td>Unique user identifier 
   </td>
  </tr>
  <tr>
   <td>clinic_id
   </td>
   <td>int
   </td>
   <td>Clinic the user is associated with
   </td>
  </tr>
  <tr>
   <td>username
   </td>
   <td>string
   </td>
   <td>Unique username
   </td>
  </tr>
  <tr>
   <td>password
   </td>
   <td>string
   </td>
   <td>Password hash
   </td>
  </tr>
  <tr>
   <td>salt
   </td>
   <td>string
   </td>
   <td>Salt for protection against rainbow tables
   </td>
  </tr>
  <tr>
   <td>admin
   </td>
   <td>boolean
   </td>
   <td>Whether the user is an admin
   </td>
  </tr>
</table>



##### TriageClasses


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><span style="text-decoration:underline;">id</span>
   </td>
   <td>int
   </td>
   <td>Unique triage class identifier 
   </td>
  </tr>
  <tr>
   <td>clinic_id
   </td>
   <td>int
   </td>
   <td>Clinic the triage class is associated with
   </td>
  </tr>
  <tr>
   <td>severity
   </td>
   <td>int
   </td>
   <td>Used to order clinic triage classes. Lower is more severe
   </td>
  </tr>
  <tr>
   <td>name
   </td>
   <td>string
   </td>
   <td>Human friendly name for the triage class
   </td>
  </tr>
  <tr>
   <td>duration
   </td>
   <td>TimeInterval
   </td>
   <td>The target wait time duration
   </td>
  </tr>
  <tr>
   <td>proportion
   </td>
   <td>float
   </td>
   <td>The target proportion of patients to see within the above duration
   </td>
  </tr>
</table>



##### Models


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><span style="text-decoration:underline;">id</span>
   </td>
   <td>int
   </td>
   <td>Unique model identifier 
   </td>
  </tr>
  <tr>
   <td>data
   </td>
   <td>blob
   </td>
   <td>The trained model weights
   </td>
  </tr>
  <tr>
   <td>clinic_id
   </td>
   <td>int
   </td>
   <td>Clinic the model is associated with
   </td>
  </tr>
  <tr>
   <td>accuracy
   </td>
   <td>float
   </td>
   <td>Measure of the successfulness of training. May be broken into more metrics in the future.
   </td>
  </tr>
  <tr>
   <td>created
   </td>
   <td>Timestamp
   </td>
   <td>The time the model training finished
   </td>
  </tr>
  <tr>
   <td>in_use
   </td>
   <td>boolean
   </td>
   <td>Whether the model is the active prediction model for the associated clinic
   </td>
  </tr>
</table>



##### Schedules


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><span style="text-decoration:underline;">id</span>
   </td>
   <td>int
   </td>
   <td>Unique schedule identifier 
   </td>
  </tr>
  <tr>
   <td>data
   </td>
   <td>json
   </td>
   <td>The schedule information
   </td>
  </tr>
  <tr>
   <td>clinic_id
   </td>
   <td>int
   </td>
   <td>Clinic the schedule is associated with
   </td>
  </tr>
</table>



#### Secrets (Implementation Details)



*   There is an index on User.username for faster user lookups
*   There is an index on Schedules.clinic_id to more efficiently find cached schedules
*   There is an index on Models.clinic_id to more efficiently get the model for a clinic
*   There is an index on TriageClasses.clinic_id to more efficiently get clinic triage classes


### Triage Controller

_The controller that provides the functionality exposed by the REST API_


#### Depends on



*   Simulation Module
*   ML Training
*   Database


#### Interface


##### TriageController(): TriageController

Construct a new Triage Controller

**Returns**



*   A TriageController object


##### function predict(clinic_id, parameters): Schedule

Construct a new Simulation

**Parameters**



*   clinic_id &lt;int> - The clinic to run the prediction on 
*   parameters &lt;Dict> - The prediction parameters (all the triage class durations and proportions)

**Returns**



*   A Schedule object that contains the recommended number of slots for each triage class


##### function getDataManager(clinic_id): DataManager

Get a clinic’s DataManager

**Parameters**



*   clinic_id &lt;int> - The clinic to get the DataManager of

**Returns**



*   A DataManager object with the following functions
    *   getWaitlist
    *   updateWaitlist
    *   getPastAppointments(start, end)
    *   addAppointments(appointments)


##### function getModelManager(clinic_id): ModelManager

Get a clinic’s ModelManager

**Parameters**



*   clinic_id &lt;int> - The clinic to get the ModelManager of

**Returns**



*   A ModelManager object with the following functions
    *   listModels
    *   getModel
    *   getModel(id)
    *   trainNewModel(hyperparams)


#### Secrets (Implementation Details)



*   The controller schedules recurring training sessions on the updated data for each clinic
*   The predict function uses the database to cache prediction results


### ML Training Module

_A transient module that performs a training session_


#### Depends on



*   Database


#### Interface

This module initialized with the following details



*   Clinic ID
*   Training hyperparameters

It then performs the training session and writes the model to the database module.


#### Secrets (Implementation Details)



*   Uses a GPU for training
*   Preprocesses the training data
*   Calls database to get training data


### Simulation Module

_Performs simulation using predicted data to produce a schedule_


#### Depends on



*   Database


#### Interface


##### Simulation(clinic_id, parameters, wait_list): Simulation

Construct a new Simulation

**Parameters**



*   clinic_id &lt;int> - The clinic the simulation is for
*   parameters &lt;dict> - The simulation parameters: triage class durations and proportions.
*   wait_list &lt;tuple> - The number of patients waiting in each triage class

**Returns**



*   A Simulation object


##### function simulate(duration): Schedule

Construct a new Simulation

**Parameters**



*   duration &lt;TimeInterval> - How long (in simulated time) to simulate for

**Returns**



*   A Schedule object that contains the recommended number of slots for each triage class


#### Secrets (Implementation Details)



*   Uses a ML model loaded from the database to predict future patient volumes
*   Loads historical data from the database
# Likely Changes


## Data


<table>
  <tr>
   <td><strong>LC-DATA-1: Additional Patient Referral Data</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the data used for training / validation of the model contains the following values for each individual patient referral (See [Prediction Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#323-prediction-module)):
<ul>

<li>Referral Date 

<li>Triage Classification

<li>Date Seen (if available)
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the schema of this data may change in order to add values that can be used to ensure the prediction of accurate schedules.<strong> </strong>
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> This data largely focuses on a singular patients referral without taking into account the state of the clinic at the given time. For example it may be helpful to understand the wait queue at the time the patient was triaged in order to compare how the predicted schedules perform under varying circumstances compared to the hospital’s current solution. (Also see [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints))
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-DATA-2: Clinic Data Collection / Format / Delivery Changes</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the patient referral data used for training / validation of the model is manually collected, anonymized, and stored in a CSV format. This data is then manually sent to the team to be used for improving the model’s accuracy. (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints))
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the schema of this data may change in order to add values that can be used to ensure the prediction of accurate schedules. It is also possible that the collection / delivery method may be altered to remove manual work done by hospital staff.<strong> </strong>
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It is likely that the project will be utilized by numerous clinics (and possibly hospitals). Manual data collection and delivery is simply not a scalable process. Given that patient referral data is already logged within ERB systems, it is possible that with the permission of the hospital, the application may be able to query data directly from a database (in non CSV format), removing the need for members of a clinic to manually collect, anonymize, and deliver the data to the team. The goal is to ultimately automate the process found within the [Prediction Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#323-prediction-module). (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints))
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-DATA-3: Multiple Clinic Data</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the patient referral data used for training / validation is solely provided by the nephrology clinic at the McMaster Children’s Hospital. (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints))
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the application will be utilized by multiple clinics and hospitals.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> The McMaster Children’s Hospital (and possibly other hospitals in the Hamilton area) are currently standardizing the triage process across all clinics. This includes developing consistent definitions for triage classifications across clinics as well as formalizing the data collection process and standards. As such, there has been interest in this application from McMaster Children’s Hospital specialists outside of the nephrology clinic. Ultimately this will require the [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) to provide enough flexibility to handle acquiring, storing, and delivering data from multiple clinics to other modules of the project.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-DATA-4: Hospital / Region Wide Data</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the patient referral data used for training / validation is solely provided by the nephrology clinic at the McMaster Children’s Hospital. (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints)))
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that utilizing hospital and region data may aid in the overall goal of providing shorter wait times to patients.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> The McMaster Children’s Hospital conducted an audit, the results of which suggest a series of data points that may have an effect on patient waiting times. Some of these proposed data points can only be found in hospital or region wide datasets. For example, it may be beneficial to understand for any given patient referral to a clinic whether there exists a number of alternative clinics that may be able to provide a shorter wait time. (See information about the [Hospital Audit](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#411-hospital-audit), as well as the need for more data in [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints))
   </td>
  </tr>
</table>



## Behaviour


### UI


<table>
  <tr>
   <td><strong>LC-UI-1: User Experience</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the design uses a series of tables and charts to display scheduling predictions to the user. (See [Prediction Interface](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#prediction-page))
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is likely that the format of these tables and charts will change over the course of development.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Ideally the application provides similar user experiences to that of other applications used by hospital staff. Given this goal, the team will work with various customers to develop a clear understanding of their technical capabilities and preferences. (See [Stakeholders - Doctors and Hospital Administrators](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#241-doctors-and-hospital-administrators) for more information about the customers)
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-UI-2: Additional Functionality</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the UI offers pages for predicting a schedule, altering settings / user profiles, and reading help documentation. (See all pages in [External Interfaces - Software Components](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3111-software-components))
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is likely that with the addition of new customers (link), data formats / content / visualization formats (link), that users will require new pages to interact with the various features of the project.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: It’s not unlikely to believe that different customers may desire slightly different interface functionalities. Given that different clinics / hospitals may find importance in varying pieces of information, it's not unlikely that the project will need to provide various interfaces with flexibility that will evolve over time in order to fit the needs of the user.</strong> 
   </td>
  </tr>
</table>



### API


<table>
  <tr>
   <td><strong>LC-API-1: New API Endpoints</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the design offers a series of endpoints for managing the data used to predict scheduling as well as a single prediction endpoint. (See [HTTP API Backend Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3211-http-backend-api-module))
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that given the future expectations of providing the product to new clinics and hospitals (link), along with changes to data (link), as well as the need for new UI functionality (link), may result in a need for new API endpoints.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It’s not unlikely to believe that different customers may find varying pieces of information useful to them. There may also be various methodologies and rulesets by which clinics prefer to schedule patients which may require varying approaches to the prediction of patient scheduling. In order to satisfy the needs of all customers, it is likely that we will require multiple similar endpoints, each tailored towards the goals of a given group of users. (Note that these changes may also come up due to [Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints))
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-API-2: API Endpoint Inputs / Outputs</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the input and output structure and typing is defined as seen in this design documentation (link).
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that with possible data changes (link), new functionality requirements (link), and new customers storing information in unique ways (link), that the application will be required to handle / return different inputs and outputs (both in structure and type).
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It is understandable that if the functionality changes, there is a high likelihood that new or different datapoints will be required from the user to predict schedules. Similarly, if the process of data collection / retrieval is automated (link), it is highly likely that varying clinics / hospitals will store information in unique ways and the project will require some form of adapter to remain usable in all customer use cases. (Note that these changes may also come up due to [Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints))
   </td>
  </tr>
</table>



### Triage Controller / Simulation Module


<table>
  <tr>
   <td><strong>LC-TCSM-1: API / Data Changes affecting Triage Controller / Simulation</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the triage controller works with the [simulation module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#226-simulation-module) (and the [ML / Prediction module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#225-prediction-model)) to create a prediction given a set of parameters.
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>As described above, the parameters may change (See [Likely API Changes](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#api)) thus altering the behaviour of the triage controller and simulation module.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Changes in input and output data would require the triage controller / simulation module to handle inputs and format outputs in new ways (See currenty data type expectations link). Further, changes in requirements that alter the contents of the inputs / outputs will require the triage controller and simulation module to operate under new assumptions and generate different data.
   </td>
  </tr>
</table>



### ML Module


<table>
  <tr>
   <td><strong>LC-ML-1: ML Module Structure Changes</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: Currently the ML module is a neural network operating under the assumptions that it is provided a very specific schema of data for training / validation / prediction. (See [Prediction Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#323-prediction-module)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the data used for training and validation may change in order to improve the accuracy of predicted schedules. (See LC-DATA-1)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Changes in this data would have to be reflected in the training / validation / prediction functionalities offered by the ML Module. (See more about the importance of having [formalized data formats / content](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#354-reusability))
   </td>
  </tr>
</table>



## Hardware Specifics


<table>
  <tr>
   <td><strong>LC-HS-1: Hosting Hardware Changes</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: Currently the project is planned to be hosted on McMaster Children’s Hospital servers. (See [Project Assumptions - Hosting](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#251-assumptions))</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that this project may expand to servicing customers from other hospitals (See: LC-DATA-3) and will therefore be hosted on multiple different types of hardware.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Given that the team is unaware of the hardware architecture that is utilized by possible future customers, it is possible that different hospitals may have different hardware architectures available. With this fact in mind, the technologies used by the project must be easily portable to a variety of different types of hardware (See [Portability](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#355-portability)).
   </td>
  </tr>
</table>



## Security Requirements


<table>
  <tr>
   <td><strong>LC-SR-1: Hosting Hardware Security Changes</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: Currently the project is planned to be hosted on McMaster Children’s Hospital servers and will conform to their current security standards. (See [Product Constraints - Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints))</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that this project may expand to servicing customers from other hospitals (See: LC-DATA-3) and will therefore be hosted on multiple networks at different locations with varying security standards. Similarly, it is possible that the McMaster Children’s Hospital IT staff will release new standards for hosting software on their networks.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It is essential that the software conforms to the security standards of the systems it is being hosted on in order to continue running. Modifications to these standards will naturally result in a change to the security requirements of the project. (See [Security Requirements](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security))
   </td>
  </tr>
</table>

| **LC-SR-2: Data Usage / Storage Security** |
| :--- |
| **Current Design:** Currently the project must conform to the patient data usage guidelines set forth by the government of Canada as well as the McMaster Children’s Hospital. (See [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints) and [Product Constraints - Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints)) |
| **Possible Change:** It is possible that this project may expand to servicing customers from other hospitals (See: LC-DATA-3) and will therefore need to conform to the data usage / storage specifications of these establishments. Further, the government of Canada may revise the guidelines it currently has in place over time. |
| **Rationale:** Given the complexity of legal challenges related to utilizing patient data, it is likely that different hospitals with varying types of patient data may have different rules that the project must follow in order to receive the necessary data to predict schedules. Further, it is not uncommon for the government of Canada to reevaluate and revise their legislation with regards to utilizing medical records in software projects. (See [Security Requirements](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security)) |

# Unlikely Changes

## Data

| **UC-DATA-1: Patient Data Dependencies** |
| :--- |
| **Current Design:** Clinic data is required to train and verify the model as well as to predict future requirements. See [Product Scope](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#12-product-scope) |
| **Rationale:** This data is required to make accurate and dynamic predictions and is the foundation of the project. |

| **UC-DATA-2: Machine Learning Data Storage** |
| :--- |
| **Current Design:** Machine learning models and results stored in the PostgreSQL database. See [ID: DAT-5](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3223-data-storing) from the data storing requirements. |
| **Rationale:** These results may be helpful for users in the future and should remain accessible. Even in the event that the model's predictions were to change, there should be no need to change the results storage method. |

## Behaviour

### UI

| **UC-UI-1: Application Type (Web Application)** |
| :--- |
| **Current Design:** The application is currently designed as a web application. See: [Web Application Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3211-web-application-module), [Design and Implementation](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#35-design-and-implementation), [Installation](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#351-installation), [Distribution](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#352-distribution) |
| **Rationale:** This ensures the application is highly portable and can be deployed to various customers (clinics) as necessary. See: [Portability](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#355-portability) |

| **UC-UI-2: Frontend Technology (Angular)** |
| :--- |
| **Current Design:** The frontend of the application is currently implemented using Angular. See [Web Client Host](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3133-web-client-host-angular-latest-version) |
| **Rationale:** It would require large sums of work to change this implementation choice and would likely offer little overall benefit. |

###


### API

| **UC-API-1: API Technology (Flask/Python)** |
| :--- |
| **Current Design:** The API of the application is currently implemented using Flask, a Python library. See [HTTP Server Host](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3131-http-server-host-flask-latest-version) |
| **Rationale:** It would require large sums of work to change this implementation choice and would likely offer little overall benefit. Flask has direct libraries that allow for an extension to any foreseeable use case including authentication and routing. |

| **UC-API-2: Data Input** |
| :--- |
| **Current Design:** The API currently receives application input using both URL parameters and body parameters. See [Backend API Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3211-http-backend-api-module) |
| **Rationale:** The dual input types allow for complex data-rich requests such as file transfers to be handled by the body of the request and less data-rich requests to be handled by URL input parameters. |

| **UC-API-3: Data Serving** |
| :--- |
| **Current Design:** The API currently serves data to the application frontend using JSON web objects. See [Backend API Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3211-http-backend-api-module) |
| **Rationale:** JSON objects offer a data-rich, standardized format that can easily be extended based on use case. |

### Triage Controller / Simulation Module

| **UC-TCSM-1: Simulation Technology (Python)** |
| :--- |
| **Current Design:** The triage controller and simulation module are currently implemented in Python. See [Simulation Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#324-simulation-module) |
| **Rationale:** It would require large sums of work to change this implementation choice and would likely offer little overall benefit. |

### ML Module

| **UC-ML-1: Machine Learning Model Technology (Keras/TensorFlow/Python)** |
| :--- |
| **Current Design:** The machine learning module is currently implemented in Python using Keras for TensorFlow. See [Predictive Model Training](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3132-predictive-model-training) |
| **Rationale:** Keras is easy to work with and boasts easy to modify code to interact with the library. It is also an ideal choice when working with time series analysis.  |

## Hardware Specifics

| **UC-HS-1: Customer Provided Hardware** |
| :--- |
| **Current Design:** The application is expected to run on the customer's provided hardware and with no requirement of external resources such as cloud hosting. See [IT Infrastructure and Service Costs](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3562-it-infrastructure-and-services-costs) |
| **Rationale:** This aids in security, decreases project costs, and limits host tailoring requirements. |

## Security Requirements

### UI Authentication

| **UC-SRUI-1: Protected Pages** |
| :--- |
| **Current Design:** Sensitive pages that contain user's information or user data will be authentication protected. See [ID: SEC-3](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security) |
| **Rationale:** User's need their personal and uploaded data to remain confidential and protected. |

### API Authentication

| **UC-SRAPI-1: Protected Endpoints** |
| :--- |
| **Current Design:** Sensitive endpoints that contain user information, user data or some data based off of user input will be authentication protected. See [ID: SEC-4](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security) |
| **Rationale:** User's need their personal, uploaded, and prediction data to remain confidential and protected. |

### Data Usage Security

| **UC-DUS-1: Authenticated Access Only** |
| :--- |
| **Current Design:** The application will restrict data usage to designated authenticated users.  See [Security](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security) |
| **Rationale:** Data is user-specific and should be protected from other users using the data for their own purposes. |

### Data Storage Security

| **UC-DSS-1: Anonymized Patient Data** |
| :--- |
| **Current Design:** The data provided to the application is anonymized. See [Assumptions](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#251-assumptions), [Data Storage](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3223-data-storing) |
| **Rationale:** This significantly reduces the burden of authentication as a breach is significantly less compromising. This will also aid with our ability to adhere to government guidelines and standards. |

| **UC-DSS-2: Authenticated Access Only** |
| :--- |
| **Current Design:** The application will restrict data access to designated authenticated users. See [Security](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security) |
| **Rationale:** Data is user-specific and should be protected while it is stored. No user that does not have the authorization of the uploading user or is an administrator should be able to access this data. |
