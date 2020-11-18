#Design Document
### Project:  Triage Capacity Planning System

### Version 1.0

**Last revised:** November 18th, 2020

### Team Members

Sam Cymbaluk - 400138646

Shawn Esseltine - 400145888

Daniel Rubinstein - 400111892

Nikhail Singh - 400069771

Kristie Tom - 400018028

# Likely Changes


## Data


<table>
  <tr>
   <td><strong>LC-DATA-1: Additional Patient Referral Data</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the data used for training / validation of the model contains the following values for each individual patient referral:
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
   <td><strong>Rationale:</strong> This data largely focuses on a singular patients referral without taking into account the state of the clinic at the given time. For example it may be helpful to understand the wait queue at the time the patient was triaged in order to compare how the predicted schedules perform under varying circumstances compared to the hospital’s current solution.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-DATA-2: Clinic Data Collection / Format / Delivery Changes</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the patient referral data used for training / validation of the model is manually collected, anonymized, and stored in a CSV format. This data is then manually sent to the team to be used for improving the model’s accuracy.
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the schema of this data may change in order to add values that can be used to ensure the prediction of accurate schedules.<strong> </strong>
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It is likely that the project will be utilized by numerous clinics (and possibly hospitals). Manual data collection and delivery is simply not a scalable process. Given that patient referral data is already logged within ERB systems, it is possible that with the permission of the hospital, the application may be able to query data directly from a database (in non CSV format), removing the need for members of a clinic to manually collect, anonymize, and deliver the data to the team.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-DATA-3: Multiple Clinic Data</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the patient referral data used for training / validation is solely provided by the nephrology clinic at the McMaster Children’s Hospital.
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the application will be utilized by multiple clinics and hospitals.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> The McMaster Children’s Hospital (and possibly other hospitals in the Hamilton area) are currently standardizing the triage process across all clinics. This includes developing consistent definitions for triage classifications across clinics as well as formalizing the data collection process and standards. As such, there has been interest in this application from McMaster Children’s Hospital specialists outside of the nephrology clinic.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-DATA-4: Hospital / Region Wide Data</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the patient referral data used for training / validation is solely provided by the nephrology clinic at the McMaster Children’s Hospital.
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that utilizing hospital and region data may aid in the overall goal of providing shorter wait times to patients.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> The McMaster Children’s Hospital conducted an audit, the results of which suggest a series of data points that may have an effect on patient waiting times. Some of these proposed data points can only be found in hospital or region wide datasets. For example, it may be beneficial to understand for any given patient referral to a clinic whether there exists a number of alternative clinics that may be able to provide a shorter wait time.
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
   <td><strong>Current Design: </strong>Currently the design uses a series of tables and charts to display scheduling predictions to the user.
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is likely that the format of these tables and charts will change over the course of development.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Ideally the application provides similar user experiences to that of other applications used by hospital staff. Given this goal, the team will work with various customers to develop a clear understanding of their technical capabilities and preferences.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>LC-UI-2: Additional Functionality</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: </strong>Currently the 
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is likely that the format of these tables and charts will change over the course of development.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> 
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
   <td><strong>Current Design: </strong>Currently the design offers a series of endpoints for managing the data used to predict scheduling as well as a single prediction endpoint. (link)
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that given the future expectations of providing the product to new clinics and hospitals (link), along with changes to data (link), as well as the need for new UI functionality (link), may result in a need for new API endpoints.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It’s not unlikely to believe that different customers may find varying pieces of information useful to them. There may also be various methodologies and rulesets by which clinics prefer to schedule patients which may require varying approaches to the prediction of patient scheduling. In order to satisfy the needs of all customers, it is likely that we will require multiple similar endpoints, each tailored towards the goals of a given group of users.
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
   <td><strong>Rationale:</strong> It is understandable that if the functionality changes, there is a high likelihood that new or different datapoints will be required from the user to predict schedules. Similarly, if the process of data collection / retrieval is automated (link), it is highly likely that varying clinics / hospitals will store information in unique ways and the project will require some form of adapter to remain usable in all customer use cases.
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
   <td><strong>Current Design: </strong>Currently the triage controller works with the simulation module (and the ML module) to create a prediction given a set of parameters.
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>As described above, the parameters may change (see. LC-API-1 and LC-API-2) thus altering the behaviour of the triage controller and simulation module.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Changes in input and output data would require the triage controller / simulation module to handle inputs and format outputs in new ways. Further, changes in requirements that alter the contents of the inputs / outputs will require the triage controller and simulation module to operate under new assumptions and generate different data.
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
   <td><strong>Current Design: Currently the ML module is a neural network operating under the assumptions that it is provided a very specific schema of data for training / validation / prediction.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that the data used for training and validation may change in order to improve the accuracy of predicted schedules. (See LC-DATA-1)
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Changes in this data would have to be reflected in the training / validation / prediction functionalities offered by the ML Module.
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
   <td><strong>Current Design: Currently the project is planned to be hosted on McMaster Children’s Hospital servers.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that this project may expand to servicing customers from other hospitals (See: LC-DATA-3) and will therefore be hosted on multiple different types of hardware.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Given that the team is unaware of the hardware architecture that is utilized by possible future customers, it is possible that different hospitals may have different hardware architectures available. With this fact in mind, the technologies used by the project must be easily portable to a variety of different types of hardware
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
   <td><strong>Current Design: Currently the project is planned to be hosted on McMaster Children’s Hospital servers and will conform to their current security standards.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that this project may expand to servicing customers from other hospitals (See: LC-DATA-3) and will therefore be hosted on multiple networks at different locations with varying security standards. Similarly, it is possible that the McMaster Children’s Hospital IT staff will release new standards for hosting software on their networks.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> It is essential that the software conforms to the security standards of the systems it is being hosted on in order to continue running. Modifications to these standards will naturally result in a change to the security requirements of the project.
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>LC-SR-2: Data Usage / Storage Security</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Current Design: Currently the project must conform to the patient data usage guidelines set forth by the government of Canada as well as the McMaster Children’s Hospital.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Possible Change: </strong>It is possible that this project may expand to servicing customers from other hospitals (See: LC-DATA-3) and will therefore need to conform to the data usage / storage specifications of these establishments. Further, the government of Canada may revise the guidelines it currently has in place over time.
   </td>
  </tr>
  <tr>
   <td><strong>Rationale:</strong> Given the complexity of legal challenges related to utilizing patient data, it is likely that different hospitals with varying types of patient data may have different rules that the project must follow in order to receive the necessary data to predict schedules. Further, it is not uncommon for the government of Canada to reevaluate and revise their legislation with regards to utilizing medical records in software projects.
   </td>
  </tr>
</table>

