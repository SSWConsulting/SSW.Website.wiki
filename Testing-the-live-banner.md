
Because live streams are a time sensitive event there are a number of test cases that are difficult to test manually. Before merging a PR that makes changes to the live stream banner, live stream widget, or either of the `layout.tsx` files, you should test the following edge cases locally to ensure that the live banner works correctly. 

**Hint**: Change the start date/end date for an existing event on your local machine to the current date and time to test these features

**Note**: Because the live stream is fetched at build time you will need to restart your local instance of the website after updating an event to test these cases.

### Test cases

1. Does the live stream banner display when there is an upcoming user group?

2. What does the banner look like when there is no upcoming user group?

_Hint - If there is a user group coming up at the time of testing, try deleting it locally and running the app_


3. Does the live stream banner display at the designated time? 
![image](https://github.com/user-attachments/assets/32eda02d-521c-4125-beeb-3f54b2788feb)
**Figure**: **This field determines the time at which the live stream banner displays**
4. Does the live stream banner show the most recent upcoming user group?

_Hint - If there is no upcoming user group change the date on one of the existing user groups to a future date to mock this behaviour_

5. Does the live stream banner display on the pages router pages as well as the app router pages

_Hint - test the live stream banner on ssw.com.au/products to ensure that the app router template is working correctly_

6. Does the live stream banner time count down timer still decrement itself every minute without refreshing the page?

![image](https://github.com/user-attachments/assets/8632c974-40b1-49a3-9c2b-5bdc88fca718)

**Figure**:**The countdown timer showed in the livestream banner should decrement itself every minute**

7. Does the live stream widget display when the live stream starts?

![image](https://github.com/user-attachments/assets/f5ae3e42-7742-47b5-9d5b-2315c596534d)
**Figure**: **Live stream widget at the top of the page**
8. Does the livestream banner & Widget 