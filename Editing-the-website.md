# Creating/Editing content on the website

See the demo - https://youtu.be/zrQ07-a-BwY

## Getting Access

1. Request access by following this [SugarLearning item](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems)
2. Accept invite once system admins have approved

## Workflow

1. Log into Tina
   - Online
     1. Navigate to [https://ssw.com.au/admin](https://ssw.com.au/admin)
     1. Authenticate with your Tina credentials
     1. Create a new branch using the branch selector in the top left corner
   - Locally
     1. Pull latest code from `main`
     1. Follow `README` to get site up and running
     1. Use git to make a new branch (and push changes when done)
     1. Navigate to [localhost:3000/admin](http://localhost:3000/admin)
1. Using the left side-panel, press the hamburger menu  
![Screenshot 2023-02-23 at 07 58 31](https://user-images.githubusercontent.com/25432120/220769262-d7db7cf9-dee0-4b9c-b05e-e064377b0f7e.png)
1. Select the desired collection  
![Screenshot 2023-02-23 at 08 00 08](https://user-images.githubusercontent.com/25432120/220769521-e507eb99-1b6f-4aeb-9730-e0d217d00c9f.png)
1. Create or edit content as required (see below)
1. Go to GitHub and raise a PR (this will deploy a preview environment for you to get your changes checked)
1. Get PR reviewed and merge
1. Wait for changes to go live

## Creating Content

1. Press the "Create New" button within the collection
![Screenshot 2023-02-23 at 08 09 05](https://user-images.githubusercontent.com/25432120/220771093-6560d9e8-5589-4b79-9a7d-81c81b4c6677.png)
1. Fill in the appropriate details for the new content you wish to make.
![Screenshot 2023-02-23 at 08 10 19](https://user-images.githubusercontent.com/25432120/220771299-63c0b924-1b48-474a-a9f4-12f7a4d81721.png)
1. Press the "Save" button once you've made your desired edits to create the new page.

## Editing Content

1. Select the desired page to edit
![Screenshot 2023-02-23 at 08 02 46](https://user-images.githubusercontent.com/25432120/220770130-fac8897a-a172-449e-8bb0-ecc1b3ae1999.png)
1. From there, simple make the changes you want via the left admin side-panel. Make sure to press the "Save" button once you've made your desired edits.
![Screenshot 2023-02-23 at 08 05 38](https://user-images.githubusercontent.com/25432120/220770595-dd7f9dfc-7686-4ab5-98e1-1f6ac37bb94d.png)

# Editing and creating employment opportunities
Demo video: https://youtu.be/yyw82EXodcI

## Getting Access

1. Request access by following this [SugarLearning item](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems)
2. Accept invite once system admins have approved

## Workflow 
### Creating the employment opportunity 
1. Navigate to https://ssw.com.au/admin.
2. Create a new branch by opening the branch menu in the top left corner. Then, enter the name of your new branch at the bottom of the dialogue.

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/97c2e796-050a-419e-85c9-f13fcb675908)

**Figure:** Opening the branch menu

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/aa8b532e-616e-4b78-935c-d8eda9ac1fca)

**Figure:** The branch menu

3. Then navigate to "Opportunities" on the sidebar
4. Click "Create New" on the right hand side of the screen

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/6e245af8-a95d-4d87-b97a-e867699ae4b6)

**Figure: Employment Opportunities list**

5. Fill out the form with the required information. 

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/f0ae4cb3-d67e-4350-8c70-76c479523671)

**Figure: Employment Opportunity input form**

### Adding the employment opportunity to the `/employment` page
1. Click on "Employment Pages" in the sidebar
2. Open the "index" page 

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/a37fd70a-7eae-492a-95c7-97cba947c27b)

**Figure: The "Employment Pages" list page**

3. On the sidebar on the left hand side of the screen, scroll down to the "Opportunities" section
 
![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/43877304-1507-4361-b7b9-ef6730c5e152)

**Figure: Opportunities section on the edit pane of the employment page**

4. Next, click the blue plus icon to the right of "Opportunities"
5. This will create a "New Opportunity" object, click the edit button on the "New Opportunity" item on the list:

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/9f11d97a-e635-4b10-ad9a-d6976032c9a9)

**Figure: The "New Opportunity" object**

6. This will open a separate panel, editing the object. You can now select the opportunity you created in the first part. 

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/9d79a318-b279-45db-9c61-8420d5bcd606)

**Figure: Selection of the previously created opportunity in a list**

7. Click "Save", and then [create a pull request](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-the-website#create-a-pull-request)

**NOTE:** If the status of an opportunity is changed to filled, it will remain in the available positions section until you manually remove it from the opportunities list on `/employment`. 

# Adding new newsletters
## Demo Video
https://youtu.be/lrgF3T7Y0Qs

## Workflow 
1. Navigate to https://ssw.com.au/admin.

2. Navigate to "Newsletters" in the sidebar.

3. Select the current year from the list of newsletters. 

4. Click the plus button in the top right of the "Newsletters" section.

5. Select the "New newsletter" item in the list. 

6. Enter the month number, and then upload the HTML file. 

7. Upload any corresponding images into the "Newsletters" folder and fill out the description field. 

8. Click "Save", and then [create a pull request](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-the-website#create-a-pull-request)

9. Done - your changes will then be reflected on the site!

# Create a pull request 
1. Navigate to https://github.com/SSWConsulting/SSW.Website/pulls.

2. Now, click "New Pull Request"

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/eb62497b-1954-4638-8bb9-7a70fb093d85)

**Figure: Create a new pull request**

3. Select the "compare: main" button on the right hand side of the arrow. Then, select the branch you created using TinaCMS.

![image](https://github.com/SSWConsulting/SSW.Website/assets/20507092/8b0dc88c-ad37-493a-8a85-79c156f44c50)

**Figure: Select your branch from the list and create the PR**

4. Now, select "Create pull request", and request a reviewer for the PR. Once the PR has been approved, it will be merged into the GitHub repo, and your changes should show up on the website.