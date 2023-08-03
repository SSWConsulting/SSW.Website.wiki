On production, we are using Azure Key Vault to access our secrets using **process.env.VARIABLE_NAME**, but to run it locally, we need to set up the following things. 

1. Create a file named '.env' in the root directory of your project.

![image](https://github.com/SSWConsulting/SSW.Website/assets/52522913/5b5fe138-3ef5-4320-9fd4-b019c6560adf)

_Figure: The file in the root directory of our project_

2. Add the variable [NEWSLETTERS_ENDPOINT = 'URL'] and [CREATE_LEADS = 'URL'] to the file.

![image](https://github.com/SSWConsulting/SSW.Website/assets/52522913/fefd2a56-1ce5-4c78-99e6-eaaf8947a039)

_Figure: Variable in the file_

3. The variables can be found in our Keeper: Client Secrets | SSW | SSW.Website-v3 | Power Automate - Environment variables

![image](https://github.com/SSWConsulting/SSW.Website/assets/52522913/701065fa-9688-46a2-a602-95bbf1ec3bc8)

_Figure: The save path of the variables in Keeper_

The third-party APIs we're using now: 
* Newsletters
* Create Lead