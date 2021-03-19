# Design Document
### Project:  Triage Capacity Planning System

### Version 2.0

**Last revised:** March 18, 2021

**[Revision History:](https://github.com/TriageCapacityPlanning/Triage/wiki/Design/_history)**

### Team Members

Sam Cymbaluk - 400138646

Shawn Esseltine - 400145888

Daniel Rubinstein - 400111892

Nikhail Singh - 400069771

Kristie Tom - 400018028


# Table of Contents
- [Modules and Module Interfaces:](#modules-and-module-interfaces)
  - [UI Modules](#ui-modules)
    - [Prediction Module](#prediction-module)
    - [Admin Module](#admin-module)
  - [Backend Modules](#backend-modules)
    - [Rest API Spec Version v1](#rest-api-spec-version-v1)
    - [Database Module](#database-module)
    - [Triage Controller](#triage-controller)
    - [ML Training Module](#ml-training-module)
    - [Simulation Module](#simulation-module)
- [Dependency Diagram](#dependency-diagram)
- [Likely Changes](#likely-changes)
  - [Data](#data)
  - [Behaviour](#behaviour)
    - [UI](#ui)
    - [API](#api)
    - [Triage Controller / Simulation Module](#triage-controller--simulation-module)
    - [ML Module](#ml-module)
  - [Hardware Specifics](#hardware-specifics)
  - [Security Requirements](#security-requirements)
- [Unlikely Changes](#unlikely-changes)
  - [Data](#data-1)
  - [Behaviour](#behaviour-1)
    - [UI](#ui-1)
    - [API](#api-1)
    - [Triage Controller / Simulation Module](#triage-controller--simulation-module-1)
    - [ML Module](#ml-module-1)
  - [Hardware Specifics](#hardware-specifics-1)
  - [Security Requirements](#security-requirements-1)
    - [UI Authentication](#ui-authentication)
    - [API Authentication](#api-authentication)
    - [Data Usage Security](#data-usage-security)
    - [Data Storage Security](#data-storage-security)
- [Problems Related to Problem Domain](#problems-related-to-problem-domain)
- [List of Changes to SRS](#list-of-changes-to-srs)
- [Removed Requirements](#removed-requirements)

# Modules and Module Interfaces: 


## UI Modules


### Prediction Module

_A page that creates predictions for the optimal safe schedule given the clinic constraints._


#### Depends on



*   REST API
*   Angular


#### Interface

The UI interface for the prediction module is defined graphically as a form that when inputted the following constraint parameters:



*   _Prediction range: int_
*   _confidence level_
*   _interval date ranges (intervals within prediction can be of different length)_
*   _Target service % for patient **α<sub>i</sub>**_: _int, for each triage category denoted as **α<sub>i</sub>**_
*   _target time window for patient **α<sub>i</sub>**:int for each triage category denoted as **α<sub>i</sub>**_
*   _(optionally) a file with the initial patient backlog_

It returns the minimum number of required slots for all triage categories (i.e. urgent patient, semi-urgent patient, etc.) needed to see the expected number of patients in each category within their category's respective timeframe; the confidence interval around that number; and a breakdown of the expected slots per class; 

Below are the major UI methods used to get the predictions:


##### function setPredictionResults(predictionResults: <API response body format>): void

From the HTTP response, store the data in a "global" service to allow inter-component communication.

**Returns**


*   void


##### function getPredictionService(url: string, body: Object): Object

Makes an http request to the REST API to get the prediction given the url.

**Parameters**



*   url &lt;string> - the request url

*   body &lt;string> - the POST request body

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



*   The default prediction constraint values (mentioned [above](#interface))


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

Given the following prediction constraint parameters, fetch the current wait list, get the patient arrival distribution, and then calculate the number of slots to allocate per triage class that maximizes the number of patients seen while satisfying the prediction/query parameters constraints. See the [Secrets (Implementation Details) section](#interface-2) for details.


###### Query Parameters
<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td> <strong>Type </strong>
   </td>
   <td> <strong> Description </strong>
   </td>
  </tr>
  <tr>
   <td> <strong> start-date </strong>
   </td>
   <td>string
   </td>
   <td>ISO date of the start of the user’s prediction results <strong>Required</strong>
   </td>
  </tr>
  <tr>
   <td><strong> end-date </strong>
   </td>
   <td>string
   </td>
   <td>ISO date of the end of the user’s prediction results <strong>Required</strong>
   </td>
  </tr>
   <td>intervals
   </td>
   <td>list&lt;string>
   </td>
   <td>A list of iso dates on how to partition the prediction. This way some seasonality may be captured. I.e. (<code>2020-10-01T04:00:00.000,2020-11-01T04:00:00.000Z)</code>
<p>
Which translates to
<p>
(start-date - Oct 2020, Oct 2020 - Nov 2020, Nov-2020 - end-date).
<p>
Therefore make predictions for each of the three intervals.
<p>
Default is (start-date, end-date)
   </td>
  </tr>
  <tr>
   <td><strong>confidence </strong>
   </td>
   <td>float
   </td>
   <td> (1-α) of the overall prediction. Number [0,1]. Default is 0.95. Admin adjustable
   </td>
  </tr>
  <tr>
   <td><strong>num-sim-runs </strong>
   </td>
   <td>int
   </td>
   <td>The number of times to run the simulation. Default is 1000
   </td>
   </td>
  </tr>
  <tr>
   <td><strong>waitlist.csv</strong>
   </td>
   <td>csv file
   </td>
   <td>The current patients that have yet to be seen
<p>
(triage_class, arrival_date). Default: empty wait list
   </td>
  </tr>
    <tr>
   <td><strong>clinic-id</strong>
   </td>
   <td><em>int</em>
   </td>
   <td>The ID of a clinic. <strong>Required</strong>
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



*   When the endpoint is invoked, `load_and_predict_patient_total `is invoked as a subroutine and returns the total number of patients predicted. From this, scipy linear optimization is used to find the minimum number of slots needed so that patients can be seen within the appointment deadlines. If no solution is found, a greedy algorithm for the number of slots is implemented, favouring patients by triage class priority. The slot distribution result is returned.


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



##### PATCH v1/models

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



* [Prediction models](#models) have a creation date. Using this date, a cron job removes models that exceed a configurable retention time. This way, the list of models does not grow infinitely.

##### GET v1/classes

Display triage classes for a given clinic.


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
   <td>ID of the clinic. <strong>Required.</strong>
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
   <td>Request is successful. Returns a JSON object containing list of triage classes.
   </td>
  </tr>
  <tr>
   <td><strong>400</strong>
   </td>
   <td>Bad request. Could not update triage class.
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

*   DataBase module used to access data.

##### PUT v1/classes

Update a triage class for a given clinic.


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
   <td><strong>triage-class</strong>
   </td>
   <td><em>dict (keys: str, values: int / str)</em>
   </td>
   <td>Class information to update. Requires triage class severity (int), name (str), duration (int), and proportion (float). <strong>Required.</strong>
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
   <td>Bad request. Could not update triage class.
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


*   DataBase module used to access data.
*   Triage class changes are validated.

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

#### HistoricData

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
   <td><span style="text-decoration:underline;">id</span></td>
   <td>int
   </td>
   <td>Unique clinic identifier 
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
   <td>date_received
   </td>
   <td>date
   </td>
   <td>The date the referral arrived at the hospital
   </td>
  </tr>
  <tr>
   <td>date seen
   </td>
   <td>date
   </td>
   <td>The date the patient was seen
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

Construct a Simulation

**Parameters**



*   clinic_id &lt;int> - The clinic to run the prediction on 
*   parameters &lt;Dict> - The prediction parameters (all the triage class durations and proportions, and the number of times to run the simulation)

**Returns**



*   A Schedule object that contains the required number of slots for each triage class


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



*   Controller


#### Interface


##### simulate(data: DataFrame, ratio: float, window: int, tc: int, intervals: [int], confidence: float, num_sim_runs: int): Simulation_Results

Simulates the expected "minimum" number of slots needed to see the ratio% of patients within their time window.

**Parameters**

*   data &lt;DataFrame> - The data generator that produces a stochastic sample of a series of arrivals.
*   ratio &lt;float> - The ratio of patients that must be seen within their corresponding time window.
*   window &lt;float> - The window of time in which a patient must be seen by for its corresponding ratio
*   tc &lt;int> - The triage class id
*   intervals &lt;[int]> - The intervals which are relevant. The index defines the interval number, the value defines the interval duration.
*   confidence &lt;float> - The level of confidence in which to calculate the error bound mean.
*   num_sim_runs &lt;int> - The number of times to run the simulation. Default is 1000

**Returns**



*   A Simulation object


##### class Simulation_Results

The results of the simulation

**Properties**

*   marginError &lt;float> - The CI range of the expected slots. i.e. CI = (mean - marginError, mean + marginError)
*   confidence &lt;float> - The 1-**α** value used to create the margin of error
*   expected_slots &lt;float> - The stochastic expected number of slots
*   remainder &lt;float> - The number of slots needed that fall outside the prediction range, but are for patients who arrived during the simulation


#### Secrets (Implementation Details)



*   Uses a ML model loaded from the database to predict future patient volumes

# Dependency Diagram
![alt text](https://github.com/TriageCapacityPlanning/Triage/blob/main/docs/images/Module%20Dependancy%20Diagram.png "Dependency Diagram")


# Likely Changes


## Data


| **LC-DATA-1: Additional Patient Referral Data** |
| :--- |
| **Current Design:** Currently the data used for training/validation of the model contains the following values for each individual patient referral (See [Prediction Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#323-prediction-module)): Referral Date, Triage Classification, Date Seen (if available) |
| **Possible Change:** It is possible that the schema of this data may change in order to add values that can be used to ensure the prediction of accurate schedules. |
| **Rationale:**  This data largely focuses on a singular patients referral without taking into account the state of the clinic at the given time. For example, it may be helpful to understand the wait queue at the time the patient was triaged in order to compare how the predicted schedules perform under varying circumstances compared to the hospital’s current solution. (Also see [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints)) |



| **LC-DATA-2: Clinic Data Collection / Format / Delivery Changes** |
| :--- |
| **Current Design:** Currently the patient referral data used for training/validation of the model is manually collected, anonymized, and stored in a CSV format. This data is then manually sent to the team to be used for improving the model’s accuracy. (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints)) |
| **Possible Change:** It is possible that the schema of this data may change in order to add values that can be used to ensure the prediction of accurate schedules. It is also possible that the collection/delivery method may be altered to remove manual work done by hospital staff.|
| **Rationale:**  It is likely that the project will be utilized by numerous clinics (and possibly hospitals). Manual data collection and delivery is simply not a scalable process. Given that patient referral data is already logged within ERB systems, it is possible that with the permission of the hospital, the application may be able to query data directly from a database (in non-CSV format), removing the need for members of a clinic to manually collect, anonymize, and deliver the data to the team. The goal is to ultimately automate the process found within the [Prediction Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#323-prediction-module). (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints)) |

| **LC-DATA-3: Multiple Clinic Data** |
| :--- |
| **Current Design:** Currently the patient referral data used for training/validation is solely provided by the nephrology clinic at the McMaster Children’s Hospital. (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints)) |
| **Possible Change:** It is possible that the application will be utilized by multiple clinics and hospitals. |
| **Rationale:**  The McMaster Children’s Hospital (and possibly other hospitals in the Hamilton area) are currently standardizing the triage process across all clinics. This includes developing consistent definitions for triage classifications across clinics as well as formalizing the data collection process and standards. As such, there has been interest in this application from McMaster Children’s Hospital specialists outside of the nephrology clinic. Ultimately this will require the [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) to provide enough flexibility to handle acquiring, storing, and delivering data from multiple clinics to other modules of the project. |

| **LC-DATA-4: Hospital / Region Wide Data** |
| :--- |
| **Current Design:** Currently the patient referral data used for training / validation is solely provided by the nephrology clinic at the McMaster Children’s Hospital. (See [Datastore Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#322-datastore-module) and [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints))) |
| **Possible Change:** It is possible that utilizing hospital and region data may aid in the overall goal of providing shorter wait times to patients. |
| **Rationale:**  The McMaster Children’s Hospital conducted an audit, the results of which suggest a series of data points that may have an effect on patient waiting times. Some of these proposed data points can only be found in a hospital or region-wide datasets. For example, it may be beneficial to understand for any given patient referral to a clinic whether there exists a number of alternative clinics that may be able to provide a shorter wait time. (See information about the [Hospital Audit](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#411-hospital-audit), as well as the need for more data in [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints)) |

## Behaviour

### UI


| **LC-UI-1: User Experience** |
| :--- |
| **Current Design:** Currently the design uses a series of tables and charts to display scheduling predictions to the user. (See [Prediction Interface](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#prediction-page)) |
| **Possible Change:** It is likely that the format of these tables and charts will change over the course of development. |
| **Rationale:**  Ideally the application provides similar user experiences to that of other applications used by hospital staff. Given this goal, the team will work with various customers to develop a clear understanding of their technical capabilities and preferences. (See [Stakeholders - Doctors and Hospital Administrators](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#241-doctors-and-hospital-administrators) for more information about the customers) |


| **LC-UI-2: Additional Functionality** |
| :--- |
| **Current Design:** Currently the UI offers pages for predicting a schedule, altering settings/user profiles, and reading help documentation. (See all pages in [External Interfaces - Software Components](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3111-software-components)) |
| **Possible Change:** It is likely that with the addition of new customers (See [LC-DATA-3](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)), data formats/content / visualization formats (See [LC-UI-1](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#ui)), that users will require new pages to interact with the various features of the project. |
| **Rationale:** Rationale: It’s not unlikely to believe that different customers may desire slightly different interface functionalities. Given that different clinics/hospitals may find importance in varying pieces of information, it's not unlikely that the project will need to provide various interfaces with flexibility that will evolve over time in order to fit the needs of the user. (Note that these changes may also come up due to [Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints)) |

### API


| **LC-API-1: New API Endpoints** |
| :--- |
| **Current Design:** Currently the design offers a series of endpoints for managing the data used to predict scheduling as well as a single prediction endpoint. (See [HTTP API Backend Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3211-http-backend-api-module)) |
| **Possible Change:** It is possible that given the future expectations of providing the product to new clinics and hospitals (See [LC-DATA-3](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)), along with changes to data (See [LC-DATA-1 and LC-DATA-2](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)), as well as the need for new UI functionality (See [LC-UI-2](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#ui)), may result in a need for new API endpoints. |
| **Rationale:**  It’s not unlikely to believe that different customers may find varying pieces of information useful to them. There may also be various methodologies and rulesets by which clinics prefer to schedule patients which may require varying approaches to the prediction of patient scheduling. In order to satisfy the needs of all customers, it is likely that we will require multiple similar endpoints, each tailored towards the goals of a given group of users. (Note that these changes may also come up due to [Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints)) |

| **LC-API-2: API Endpoint Inputs / Outputs** |
| :--- |
| **Current Design:** Currently the input and output structure and typing is defined as seen in this design documentation (See [Rest API Spec Version 1](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#rest-api-spec-version-v1)). |
| **Possible Change:** It is possible that with possible data changes (See [LC-DATA-1 and LC-DATA-2](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)), new functionality requirements (See [LC-UI-2](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#ui)), and new customers storing information in unique ways (See [LC-DATA-3](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)), that the application will be required to handle / return different inputs and outputs (both in structure and type). |
| **Rationale:**  It is understandable that if the functionality changes, there is a high likelihood that new or different datapoints will be required from the user to predict schedules. Similarly, if the process of data collection / retrieval is automated (See [LC-DATA-2](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)), it is highly likely that varying clinics / hospitals will store information in unique ways and the project will require some form of adapter to remain usable in all customer use cases. (Note that these changes may also come up due to [Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints)) |

### Triage Controller / Simulation Module


| **LC-TCSM-1: API / Data Changes affecting Triage Controller / Simulation** |
| :--- |
| **Current Design:** Currently the triage controller works with the [simulation module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#226-simulation-module) (and the [ML / Prediction module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#225-prediction-model)) to create a prediction given a set of parameters. |
| **Possible Change:** As described above, the parameters may change (See [Likely API Changes](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#api)) thus altering the behaviour of the triage controller and simulation module. |
| **Rationale:**  Changes in input and output data would require the triage controller / simulation module to handle inputs and format outputs in new ways (See [Rest API Spec Version 1](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#rest-api-spec-version-v1)). Further, changes in requirements that alter the contents of the inputs / outputs will require the triage controller and simulation module to operate under new assumptions and generate different data. |

### ML Module


| **LC-ML-1: ML Module Structure Changes** |
| :--- |
| **Current Design:** Currently the ML module is a neural network operating under the assumptions that it is provided a very specific schema of data for training / validation / prediction. (See [Prediction Module](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#323-prediction-module) |
| **Possible Change:** It is possible that the data used for training and validation may change in order to improve the accuracy of predicted schedules. (See [LC-DATA-1](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)) |
| **Rationale:**  Changes in this data would have to be reflected in the training / validation / prediction functionalities offered by the ML Module. (See more about the importance of having [formalized data formats / content](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#354-reusability))

## Hardware Specifics


| **LC-HS-1: Hosting Hardware Changes** |
| :--- |
| **Current Design:** Currently the project is planned to be hosted on McMaster Children’s Hospital servers. (See [Project Assumptions - Hosting](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#251-assumptions)) |
| **Possible Change:** It is possible that this project may expand to servicing customers from other hospitals (See [LC-DATA-3](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)) and will therefore be hosted on multiple different types of hardware. |
| **Rationale:**  Given that the team is unaware of the hardware architecture that is utilized by possible future customers, it is possible that different hospitals may have different hardware architectures available. With this fact in mind, the technologies used by the project must be easily portable to a variety of different types of hardware (See [Portability](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#355-portability)). |

## Security Requirements


| **LC-SR-1: Hosting Hardware Security Changes** |
| :--- |
| **Current Design:** Currently the project is planned to be hosted on McMaster Children’s Hospital servers and will conform to their current security standards. (See [Product Constraints - Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints)) |
| **Possible Change:** It is possible that this project may expand to servicing customers from other hospitals (See [LC-DATA-3](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)) and will therefore be hosted on multiple networks at different locations with varying security standards. Similarly, it is possible that the McMaster Children’s Hospital IT staff will release new standards for hosting software on their networks. |
| **Rationale:**  It is essential that the software conforms to the security standards of the systems it is being hosted on in order to continue running. Modifications to these standards will naturally result in a change to the security requirements of the project. (See [Security Requirements](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#332-security)) |

| **LC-SR-2: Data Usage / Storage Security** |
| :--- |
| **Current Design:** Currently the project must conform to the patient data usage guidelines set forth by the government of Canada as well as the McMaster Children’s Hospital. (See [Data Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints) and [Product Constraints - Standards Compliance Constraints](https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints)) |
| **Possible Change:** It is possible that this project may expand to servicing customers from other hospitals (See [LC-DATA-3](https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data)) and will therefore need to conform to the data usage / storage specifications of these establishments. Further, the government of Canada may revise the guidelines it currently has in place over time. |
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

# Problems Related to Problem Domain


### Data Processing


<table>
  <tr>
   <td><strong>Definition: </strong>The process of collecting raw data, transforming this data into a usable form and then storing this data. This process occurs in six stages: 1. <strong>Data collection</strong>: the pulling or generating raw data from relevant sources. 2. <strong>Data preprocessing:</strong> Cleaning and organizing the data. 3. <strong>Data Input: </strong>cleaned data is entered into its destination system. 4. <strong>Processing: </strong>the inputted data is analyzed using statistical models or machine learning algorithms. 5. <strong>Data output: </strong>The results of the data processing are outputted in a usable form. 6. <strong>Data storage: </strong>the data is stored for future use.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:  </strong>This is the central concept of our entire application. Every other concept listed is either one of the phases of or is related to one of the phases of data processing.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Both. Currently, data collection does not appear in any module and is done manually so it only appears in our design and not in our code. Data preprocessing appears in the ML Training module. Data input appears in the ML Training and Simulation modules. Data output appears in the Prediction module. Data storage appears in the Database module.
   </td>
  </tr>
</table>


 ### Data Collection:


<table>
  <tr>
   <td><strong>Definition: </strong>The pulling or generating of raw data (uncleaned and unedited data) from relevant sources.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:  </strong>In order to generate accurate and reliable predictions, our application needs relevant up-to-date data. Collecting this data in a timely fashion so that it is still up-to-date is therefore a very important step.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Design time. Current data collection is done manually where one of the doctors pulls data from the hospital systems and preprocesses and anonymizes it before sending the massaged data to us. So data collection does not appear in any module. However, this may change. See <a href="https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data"> LC-DATA-2 </a>
   </td>
  </tr>
</table>



### Machine Learning


<table>
  <tr>
   <td><strong>Definition: </strong>Machine learning is the use of computer systems that are able to learn and adapt without explicit human intervention by using algorithms and statistical models to analyze and draw inferences from patterns in data provided to the system.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Machine learning is central to our application. If the system needs frequent human instructions to provide accurate modelling that both costs time and money and makes the system not much better than their current solution. Machine learning is also related to other concepts in our domain such as time series analysis.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Run time. The data that we feed the model, which algorithms we use to train the model, how we use the model to generate predictions are all concepts that are present in both the ML Training module and the Simulation module
   </td>
  </tr>
</table>



### Time Series Analysis


<table>
  <tr>
   <td><strong>Definition: </strong>Time series analysis is the examination of time series in order to be able to create a forecast for the future. Time series analysis looks at several aspects of time series such as seasonality (trends in the series that follow time periods) and autocorrelation (how similar events are as a function of the time difference between the events). Time series are a series of data points ordered by time. Typically for time series time is the independent variable.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Time series analysis is the main type of analysis that our machine learning model will have to perform. This is because our goal is to be able to create a forecast based on historical data and because our early data indicates that there are seasonal trends in the number of patient arrivals.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Run time. The aspects of time series we look at, our approach to modelling time series and the functions we use to model the time series, and how we generate our forecast based on the time series will all be present in our code in both the ML Training module and the simulation module. We’ll also be allowing the user (doctors and hospital administrators) to specify the amount of time they want to forecast for in the Prediction module.
   </td>
  </tr>
</table>



### Data Output


<table>
  <tr>
   <td><strong>Definition:  </strong>Data output is the translation of processed data into a usable form that is readable by the user, typically in the form of graphs, or images.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Users being able to visualize the results of the data analysis is key to them being able to understand why they are using the system and why it gave them the predictions or results that it did. Good data output increases the trust our users will have in our system.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Run time. How we display data and what we will display appear in the Prediction module.
   </td>
  </tr>
</table>


 
### Interface usability


<table>
  <tr>
   <td><strong>Definition: </strong>The interface is the part of the application that a user would directly interact with. The usability of an interface measures a variety of factors such as learnability (how easy it is to learn to use the system), functionality (the range of functions the interface can support), retention (how easy is it to remember how to use a system if a user has not used the system in a while), error rates (how often the user makes an error and how easily are these errors caught and corrected), trustability (how much users trust the system) and subjective satisfaction (how pleasing is the interface to use).
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Designing a highly usable interface is a key aspect of our project. No matter how good our model or how accurate our predictions, if the doctors, and hospital administrators cannot use our interface that reduces the impact of all of our other work. Our interface needs to be easily learnable and give them good functionality. (in this case the ability to customize prediction parameters)This concept is highly related to data output as the main thing users will be viewing will be the data output.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Design time. The user and how they will use the system is a very important factor in our design affecting not only which specific design goals we’ll target for the front-end but also the features and how they are implemented in the back-end. However, the user will never appear in our code.
   </td>
  </tr>
</table>


 


### Data Storage


<table>
  <tr>
   <td><strong>Definition:  </strong>Data storage is the process of storing data for future use. This includes both determining the schema for how the data is stored and the actual storing of data. Data is typically stored in some type of database but can also be stored in files or using other methods.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:  </strong>Our application needs to store data in order for us to easily retrieve and use this data later. This allows us to retrain the model with recent data while also taking historical trends into account.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Run time. The exact schema we use for storing the data needed for our system will explicitly show up in the Database module
   </td>
  </tr>
</table>



### Data Protection


<table>
  <tr>
   <td><strong>Definition:  </strong>Data protection is the process of safeguarding data from corruption (the data is changed or modified unintentionally), compromise (an unauthorized person/persons gain access to the data), or loss (the data becomes irretrievable).
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Because we are storing data and especially because we are working with patient data which even when anonymized can be highly sensitive, it is necessary to protect the data that we store to ensure that it is not compromised. Almost as important, because the system uses this data to make predictions, data loss or corruption make the entire system less accurate and reliable, so we need to minimize the possibility of this happening.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Run time. How we plan to protect data such as data verification, user verification, and data encryption all appear in the Interface module and the Database module.
   </td>
  </tr>
</table>


 


### Data Privacy and Anonymization


<table>
  <tr>
   <td><strong>Definition:  </strong>Data privacy
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:  </strong>Because our application is working with patient data which is highly sensitive and heavily regulated by <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#231-data-constraints>PIPEDA</a> it is very important that all data we use and store is anonymized and that patient privacy is protected.
   </td>
  </tr>
  <tr>
   <td><strong>Design/Run Time Concept: </strong>Design time. Exactly what data we need and if we could get that data in an anonymized form is a very important to design considerations for us. The data we do request has all been anonymized and we ensured in our design not to request any non-anonymized data. Because currently our data collection is done manually, and all the data we receive is already anonymized there is no reference to anonymization in our modules. However, this may change. See <a href="https://github.com/TriageCapacityPlanning/Triage/wiki/Design#data">LC-DATA-2</a>
   </td>
  </tr>
</table>

# List of Changes to SRS


<table>
  <tr>
   <td><strong>Change: </strong>Adding Dr. Carette and 4ZP6 TAs as stakeholders in the stakeholders section (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#244-dr-jacques-carette>Dr. Jacques Carette</a> and <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#245-4zp6-teaching-assistants>4ZP6-Teaching-Assistants</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>They are stakeholders in this project as administrators of the course.
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Added new stakeholders
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Change: </strong>Adding patients as stakeholders in the stakeholders section (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#243-hospital-patients>Hospital Patients</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>They are stakeholders in this because they will be affected by its outcome.
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Added new stakeholders
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Change: </strong>Expanded explanation of why triage is important. (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#12-product-scope>Product Scope</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Feedback from TAs indicated that they would like a more detailed description of why this problem is important
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Added more detail on the importance of triage
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Change: </strong>Clarified and expanded on Product Constraints (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#23-product-constraints>Product Constraints</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Some constraints were not clear or detailed enough and did not show the true complexity and importance of the constraint.
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>clarified product constraints
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Change: </strong>Added new assumptions and dependencies (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#25-assumptions-and-dependencies>Assumptions and Dependencies </a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>The initial SRS was missing assumptions about data validity and dependencies on the software we are using to develop this project.
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Added new assumptions and dependencies
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Change: </strong>Added course compliance to the Compliance section (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#232-standards-compliance-constraints>Standards Compliance </a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>The initial SRS was missing the fact that our project must comply with all course expectations and requirements
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Added course compliance to the Compliance section
   </td>
  </tr>
</table>


<table>
  <tr>
   <td><strong>Change: </strong>Combined the simulation and prediction modules (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#225-simulation-module>Simulation Module</a> 
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>Both modules had tightly coupled responsibilities, making it more sensible to include them both in a single module
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Combine the Simulation and Prediction modules
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Change: </strong>Fleshed out utility service into Triage Controller (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#224-triage-controller>Triage Controller</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>The Triage Controller now handles the responsibilities of the utility service as well as the scheduling of ML training sessions
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Add functionality to the Triage Controller (previously Utility Service)
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Change: </strong>Added a transient ML Training module (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#227-ml-training-module>ML Training Module</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale: </strong>The ML Training module is spun up periodically by the Triage Controller to train new ML models
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>Add ML Training module
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Change: </strong>Added an admin panel (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#admin-page>Admin-page</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> it is ideal to have a graphical user interface to upload new training data, and a more recent wait list to the backend/database, and also a place to update default configurations
   </td>
  </tr>
  <tr>
   <td><strong>Commit: </strong>backend and UI: added optimization requirement to the backend. Added admin panel
   </td>
  </tr>
</table>


<table>
  <tr>
   <td><strong>Change: </strong>Specified optimization algorithm for the backend (See <a href=https://github.com/TriageCapacityPlanning/Triage/wiki/SRS#3211-http-backend-api-module>Backend API Module</a>)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> the number of slots returned and their distribution should favour the urgent patients over the standard patients. Also it should try to maximize the number of patients seen under the number of slots available and the minimum % of patients seen for each triage class.
   </td>
  </tr>
  <tr>
   <td><strong>Commit:</strong>
<ol>

<li>backend and UI: added optimization requirement to the backend. Added admin panel

<li>3.2.1.1: added optimization constraint to the backend API
</li>
</ol>
   </td>
  </tr>
</table>

# Removed Requirements

## Backend Modules

##### PUT v1/upload/waitlist

Send the most current clinic waitlist to base predictions off of. Restricted to privileged users.

###### Reason for Removal

Originally determined that the client could upload a waitlist but the client has chosen not to give us a waitlist and to base predictions off of only seen patients.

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

