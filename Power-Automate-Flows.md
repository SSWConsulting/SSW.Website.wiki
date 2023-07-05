To effectively work with Power Automate flows, whether for new development or modifying existing flows, it is important to follow these essential steps:

### 1. Get the SSW Website's Power Apps Access from the SysAdmins for the following environments:

  - `SSW Development` ( Where we develop or modify existing flows )
  - `SSW UAT` ( Where we deploy our flows through the pipeline to test them before deploying them to production )
  - `SSW Production`  

<img width="956" alt="Environment" src="https://github.com/SSWConsulting/SSW.Website/assets/71385247/a9686a0a-2c89-480e-a62a-edbe66b2073b">

**Figure: Accessible environments on Power Apps**

### 2. Choose the right solution:
We use the following solution for our flows: 
- `SSW Website` 


<img width="957" alt="Solution" src="https://github.com/SSWConsulting/SSW.Website/assets/113034339/391896d4-c6b4-4cf1-b064-53b621d8071e">


**Figure: Steps to get on to `SSW Website` solution** 

### 3. Flows 
Currently, we are using the following two flows for our website:
 - `HTTP Trigger To Add Lead And Send Email` (Booking form)
 - `HTTP request : Sign adding contact to Marketing List` - Newsletter (Newsletters subscription)

<img width="956" alt="Flows" src="https://github.com/SSWConsulting/SSW.Website/assets/113034339/f814744f-b1a7-47c9-9ffd-f8c9f9a2c7a2">

**Figure: Flows in the solutions**

### 4. Deployment 
We are using CRM pipeline to deploy the `SSW Website` solution, Please follow the steps mentioned on - https://dev.azure.com/ssw2/SSW.CRM