**TODO - Harry: Complete this page as per https://github.com/SSWConsulting/SSW.Website/issues/2249**

# Background

Currently, while most of the data on the site is sourced TinaCMS, there are still some parts using data from SharePoint. 

Here are the places where SharePoint data is currently used:

1. Homepage - [`/`](https://www.ssw.com.au/events)
    
    
    ![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/4d39cbee-5891-41c4-a4ab-a7a3029046f0)
    **Figure: The homepage events list with labelled SharePoint fields**

    This data is fetched when the user loads the page, so when data is updated in SharePoint, it will instantly be reflected.

2. Events Index Page - [`/events`](https://www.ssw.com.au/events)
    ![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/9a96042e-3a31-4226-b302-ee82ee8f0a1c)
    **Figure: The events list with fields from SharePoint labelled**

    This data is fetched when the user loads the page - but is cached. Data loaded here can last ~1 hour. 

3. .NET UG Pages - [`/netug/sydney`](https://www.ssw.com.au/netug/sydney), [`/netug/melbourne`](https://www.ssw.com.au/netug/melbourne), [`/netug/brisbane`](https://www.ssw.com.au/netug/brisbane), etc.

    ![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/539862c2-18b0-4a62-80ab-04a366b60559)
    **Figure: .NET UG page at https://www.ssw.com.au/netug/sydney with labelled SharePoint fields**

# How To Edit SharePoint events 

1. Navigate to the Events Calendar on the SSW Events SharePoint site, which can be found here: https://sswcom.sharepoint.com/sites/Events/Lists/Events/Events%20Calendar.

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/3cf0a39d-849c-492e-8cb8-3dc28c0556f9)
**Figure: SSW Events Calendar on SharePoint - https://sswcom.sharepoint.com/sites/Events/Lists/Events/Events%20Calendar**

2. If you don't have access, request access by following the steps in the SugarLearning item: https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems.

3. After you have access, any edits you make on events showing in the calendar will show up on the pages mentioned above. 

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/ec417fbe-8faa-4ec9-9510-30aa5fdb040c)
**Figure: Editing experience on SharePoint - you can see what fields correspond to which elements on pages above**