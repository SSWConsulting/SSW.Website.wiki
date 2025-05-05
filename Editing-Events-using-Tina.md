We've moved all of the events from our SharePoint list into Tina. Therefore, the editing workflow for adding new events and editing old ones looks a little bit different now.

## How to video (🕛2m:24s)

[![Video Title](https://img.youtube.com/vi/bhrzB2xGxb8/hqdefault.jpg)](https://www.youtube.com/watch?v=bhrzB2xGxb8)



## Instructions for adding new events
1. go to **ssw.com.au/admin | Events - Calendar**

![image](https://github.com/SSWConsulting/SSW.Website/assets/65635198/c33ad917-1a69-4086-96c3-9aec127d6102)


2. Click on the folder matching the year that you would like to add an event, then click "Add Files". 

**Note**: For new events the folder name will match the current year.
![image](https://github.com/SSWConsulting/SSW.Website/assets/65635198/96d61321-c63d-4455-ac49-a05038b2a573)


3. Fill out all of the relevant fields for the event. Once you've finished editing the event click "Save". There's a lot of fields so feel free to use the [table below](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-Events-using-Tina#event-field-dictionary) for reference 🙂.

**Note**: If the event needs to be live streamed let the SSW TV team know you've added the event to the website. They will fill out the livestream URL for the event on the website, you don't need to do it yourself.

![image](https://github.com/user-attachments/assets/a9f54b1b-0a01-43e1-857b-985961516a31)


4. Once you've filled everything out, click the **save** button on the bottom right of the screen. You'll need to fill out a name for your save. This name should roughly describe the changes you're making, It's not an exact science so don't worry too much about it 🙂.

**Note**: The name of your save cannot contain spaces, so use dashes ("-") whenever you need a space.
![adding new event](https://github.com/user-attachments/assets/e4cf2688-378f-434f-97bc-3eb797ed2092)

4. Go to [github.com/SSWConsulting/SSW.Website/pulls](https://github.com/SSWConsulting/SSW.Website/pulls). You should see a pull request matching the branch name you entered in step 4. 

![image](https://github.com/user-attachments/assets/05162fba-a42b-472a-a6dc-d35a357307b7)

5. Once you're happy with the changes you've made, get your pull request merged and the new event should go live.

### Event Field Dictionary

| Field          | Description                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Title          | what will appear on the events page                                                                                             |
| URL            | where people can go to find out more information about events. (e.g. meetup, ssw.com.au/netug/sydney for user groups in sydney) |
| Thumbnail      | The thumbnail that will be shown on ssw.com.au/events                                                                           |
| Presenter Name       | The name of the main presenter for the event                                                                              |
| Presenter profile URL| 
| Start Date/Time      | The start time for the event as shown in the banner at the top of the page                                                |
| End Date/Time        | When the event finishes, usually later the same day                                                                       |
| Website - Show livestream banner start time | The time when the livestream banner will show
| Website - Show livestream banner end time   | When the live stream banner will disappear                                                         |
| Event type                                  | The type of event. Can be used to filter the event on ssw.com.au/events                            |
| City                                        | Where the event is being hosted                                                                    |
| Category                                    | The main topic of the event                                                                        |
| Abstract                                    | A short description of the event that will be shown on the user group page |
| Description                                 | A brief description of the event. Will appear on ssw.com.au/events                                 |
| Presenters                                  | a list of presenters for the event, including the main presenter. To add more presenters that aren't in the list go **Events - Presenters \| Add Files**. Please note that for user groups the presenter must have the Torso Image filled out in Tina.|
| Youtube ID                                  |The ID of the Youtube livestream. Leave this blank if the event is not a livestream. This is filled out by the TV Team close to the event starting|
| Delayed Livestream Start | whether or not the livestream starts immediately at the scheduled time. Will affet how the livestream banner shows the start time |
| Live Stream Delay  | How long the TV team will play the user group prommo trailer before the livestream. |
| Trailer Video - URL |  A link to the promo video for the event. This is mostly used for User Groups. |
| Hosted at SSW | Determines how the event will appear on the events page. If this is ticked the location link on events will appear as "SSW Chapel [City]" |
| Show on SSW Website | Determines whether the event will be shown on the website |
| Internal Note | A note that will only be read in the Tina view. |