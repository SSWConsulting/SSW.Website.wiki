**TODO - Harry: Complete this page as per https://github.com/SSWConsulting/SSW.Website/issues/2249**

# Background

Currently, while most of the data on the site is sourced TinaCMS, there are still some parts using data from SharePoint. 

Here are the places where SharePoint data is currently used:

1. Homepage - [`/`](https://www.ssw.com.au/events)
    
    ![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/685038e5-0d2a-44a9-a828-3262a61f22bc)
    **Figure: The events panel with upcoming events sourced from SharePoint**

    This data is fetched when the user loads the page, so when data is updated in SharePoint, it will instantly be reflected.

2. Events Index Page - [`/events`](https://www.ssw.com.au/events)
    ![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/685038e5-0d2a-44a9-a828-3262a61f22bc)
    **Figure: The events list with data sourced from SharePoint**

    This data is fetched when the user loads the page, so when data is updated in SharePoint, it will instantly be reflected.


# How To Edit SharePoint events 