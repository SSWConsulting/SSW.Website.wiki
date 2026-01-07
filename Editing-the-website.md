# Creating/Editing content on the website

## Getting Access

1. Request access by following this [[SugarLearning item](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems)](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems)
2. Accept invite once SysAdmins have approved (Tip: Ping them to speed them up)
3. Go to https://app.tina.io/account/settings
4. 🚨 Important - Enable `Enable co-authoring` - this is so your change will have your name associated with it

<img width="817" alt="image" src="https://github.com/SSWConsulting/SSW.Website/assets/38869720/2e884d0c-01b4-4373-bdc4-733a4fdf55d3">

**Figure: Your settings should look like this**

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
     1. Navigate to [[localhost:3000/admin](http://localhost:3000/admin)](http://localhost:3000/admin)
1. Using the left side-panel, press the hamburger menu  

<img src="https://user-images.githubusercontent.com/25432120/220769262-d7db7cf9-dee0-4b9c-b05e-e064377b0f7e.png" alt="Screenshot 2023-02-23 at 07 58 31">

**Figure: Left side panel, hamburger menu location**

1. Select the desired collection  

<img src="https://user-images.githubusercontent.com/25432120/220769521-e507eb99-1b6f-4aeb-9730-e0d217d00c9f.png" alt="Screenshot 2023-02-23 at 08 00 08">

**Figure: Selecting collections**

2. Create or edit content as required (see below)
3. Go to GitHub and raise a PR (this will deploy a preview environment for you to get your changes checked)
4. Get PR reviewed and merge
5. Wait for changes to go live

## Creating Content

1. Press the "Create New" button within the collection

<img src="https://user-images.githubusercontent.com/25432120/220771093-6560d9e8-5589-4b79-9a7d-81c81b4c6677.png" alt="Screenshot 2023-02-23 at 08 09 05">

**Figure: Create New button location**

2. Fill in the appropriate details for the new content you wish to make.

<img src="https://user-images.githubusercontent.com/25432120/220771299-63c0b924-1b48-474a-a9f4-12f7a4d81721.png" alt="Screenshot 2023-02-23 at 08 10 19">

**Figure: Filling in content in the forms**

3. Press the "Save" button once you've made your desired edits to create the new page.

## Editing Content

1. Select the desired page to edit

<img src="https://user-images.githubusercontent.com/25432120/220770130-fac8897a-a172-449e-8bb0-ecc1b3ae1999.png" alt="Screenshot 2023-02-23 at 08 02 46">

**Figure: Clicking on a page to edit**

2. From there, simple make the changes you want via the left admin side-panel. Make sure to press the "Save" button once you've made your desired edits.

<img src="https://user-images.githubusercontent.com/25432120/220770595-dd7f9dfc-7686-4ab5-98e1-1f6ac37bb94d.png" alt="Screenshot 2023-02-23 at 08 05 38">

**Figure: Making content changes and saving**

# Editing and creating employment opportunities

<a href="https://youtu.be/yyw82EXodcI"><img src="https://img.youtube.com/vi/yyw82EXodcI/0.jpg" alt="Watch the video"></a>

**Video: SSW Website - Editing Job Opportunities (5 min)**

## Getting Access

1. Request access by following this [[SugarLearning item](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems)](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems)
2. Accept invite once system admins have approved

## Workflow 
### Creating the employment opportunity 
1. Navigate to https://ssw.com.au/admin.
2. Create a new branch by opening the branch menu in the top left corner. Then, enter the name of your new branch at the bottom of the dialogue.

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/97c2e796-050a-419e-85c9-f13fcb675908" alt="image">

**Figure: Opening the branch menu**

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/aa8b532e-616e-4b78-935c-d8eda9ac1fca" alt="image">

**Figure: The branch menu**

3. Then navigate to "Opportunities" on the sidebar
4. Click "Create New" on the right hand side of the screen

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/6e245af8-a95d-4d87-b97a-e867699ae4b6" alt="image">

**Figure: Employment Opportunities list**

5. Fill out the form with the required information. 

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/aa8673c9-c125-4614-93fd-7d556fd49ce5" alt="image">

**Figure: Employment Opportunity input form**

### Setting the job opportunity to available on the `/employment` page
1. Click on "Employment Pages" in the sidebar
2. Open the "index" page 

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/a37fd70a-7eae-492a-95c7-97cba947c27b" alt="image">

**Figure: The "Employment Pages" list page**

3. On the sidebar on the left hand side of the screen, scroll down to the "Opportunities" section
 
<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/43877304-1507-4361-b7b9-ef6730c5e152" alt="image">

**Figure: Opportunities section on the edit pane of the employment page**

4. Next, click the blue plus icon to the right of "Opportunities"
5. This will create a "New Opportunity" object, click the edit button on the "New Opportunity" item on the list:

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/9f11d97a-e635-4b10-ad9a-d6976032c9a9" alt="image">

**Figure: The "New Opportunity" object**

6. This will open a separate panel, editing the object. You can now select the opportunity you created in the first part. 

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/9d79a318-b279-45db-9c61-8420d5bcd606" alt="image">

**Figure: Selection of the previously created opportunity in a list**

7. Click "Save", and then [[create a pull request](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-the-website#create-a-pull-request)](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-the-website#create-a-pull-request)

# Updating newsletter sign up form
We are using JotForm to render the sign up form and capture form submissions.

These submissions are added to our mailing list by a Power Automate flow.

## Updating the form UI
1. Visit and sign in with credentials from Keeper
2. Select "SSW Newsletter signup form" and "Edit"

- You can make simple changes to text and colors on the Build page:

<img src="https://github.com/SSWConsulting/SSW.Website/assets/87786621/7e7d0643-c3e4-42cc-a60b-49fb6ddb2c0e" alt="image">

**Figure: Build mode of the form**

- More in depth changes + injecting CSS can be done via "Advanced Designer":

<img src="https://github.com/SSWConsulting/SSW.Website/assets/87786621/cb0661ae-5222-4cea-8317-caea26d699a7" alt="image">

**Figure: Advanced Designer mode of the form**

- Changes are automatically saved and affect the live version of this form as you work with it so pay attention whilst making changes. Previous changes are tracked and can be reverted to if required by clicking the circle-arrow next to the save information:

<img src="https://github.com/SSWConsulting/SSW.Website/assets/87786621/c9b217bf-d626-460a-98ca-aefe8f8735ff" alt="image">

**Figure: Revisions being tracked**

- Explore more options using the "Settings" and "Publish" tabs:

<img src="https://github.com/SSWConsulting/SSW.Website/assets/87786621/14fcb662-6d2d-4504-9684-94b02f82de21" alt="image">

**Figure: Various settings of the form**


# Adding new newsletters
## Demo Video

<a href="https://youtu.be/lrgF3T7Y0Qs"><img src="https://img.youtube.com/vi/lrgF3T7Y0Qs/0.jpg" alt="Watch the video"></a>

**Video: SSW Website - Uploading Newsletters (3 min)**

## Workflow 
1. Navigate to https://ssw.com.au/admin.

2. Open the branch selector window in the top-left hand corner.

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/afd95a48-5a00-4a98-92f0-4c583c6a8c5b" alt="image">

**Figure: Open the branch selector**

3. Create a new branch in the branch selector. It may take about 30 seconds to index the new branch after you create it. Once it has completed indexing, select the branch you created from the list. 

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/93b0b916-7d0b-49ef-9520-a538cc594053" alt="image">

**Figure: Creating a new branch in the branch selector**

4. Click the sidebar icon on the left hand side of the screen, then navigate to "Newsletters".

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/3f399b01-8765-409f-8604-a0f33b7d6eeb" alt="image">

**Figure: The "Newsletters" collection on the sidebar list**

5. Select the current year from the list of newsletters. 

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/deafe18a-a5a4-44c6-bec8-f9192af6d56d" alt="image">

**Figure: Selecting the current year from the list**

6. Click the "Create New" button in the top right of the "Newsletters" section.

7. Select the "New newsletter" item in the list. 

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/e31c2d00-4d75-4e54-ba7e-0f08ac24b9c4" alt="image">

**Figure: creating a new newsletter item**

8. Enter the month number, and then upload the HTML file. 

9. Upload any corresponding images in the images field using the TinaCMS Media Manager folder and fill out the description field. 

10. Click "Save", and then [[create a pull request](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-the-website#create-a-pull-request)](https://github.com/SSWConsulting/SSW.Website/wiki/Editing-the-website#create-a-pull-request)

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/5c71ad0f-3bad-489d-addf-ed22e179957b" alt="image">

**Figure: adding the newsletter files + information"**

11. Done - your changes will then be reflected on the site!

# Create a pull request 
1. Navigate to https://github.com/SSWConsulting/SSW.Website/pulls.

2. Now, click "New Pull Request"

<img src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/eb62497b-1954-4638-8bb9-7a70fb093d85" alt="image">

**Figure: Create a new pull request**

3. Select the "compare: main" button on the right hand side of the arrow. Then, select the branch you created using TinaCMS.

<img width="1000" height="600" alt="image" src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/8b0dc88c-ad37-493a-8a85-79c156f44c50">

**Figure: Select your branch from the list and create the PR**

4. Now, select "Create pull request", and request a reviewer for the PR. Once the PR has been approved, it will be merged into the GitHub repo, and your changes should show up on the website.


# Adding New presenters
Data for SSW Employees throughout the website is sourced from Tina. All of this data is stored in the **Events - Presenters** collection on the sidebar panel. This information doesn't need to be manually updated however as data about the employee is periodically fetched from SSW People.

There are a number of important fields for presenters:

1. Presenter name: Used to display the name of the presenter for user groups, or if they create articles

2. Profile Image: used to display an image of the employee if they create an article

3. About: This field will be used to populate the description for the presenter if they host any User Groups

4. Position: Used in the acknowledgement if the employee creates an article

5. Skills: not currently used on the website


# Editing the Megamenu With Visual Editing 

1. Navigate to [[ssw.com.au/admin](https://www.ssw.com.au/admin)](https://www.ssw.com.au/admin) and follow the standard TinaCMS branching workflow stated above (steps underneath Creating/Editing content on the website). 

2. Click the home icon in the upper left corner of the page. 

<img width="1000" height="600" alt="image" src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/187804d1-a5bb-4280-bb85-dc884df64b94">

**Figure: the home icon to navigate to the list of data used on the page**

3. Select `content/megamenu/menu.json` from the list. 

<img width="1000" height="600" alt="image" src="https://github.com/SSWConsulting/SSW.Website/assets/20507092/fe5bb7f2-7797-4c06-aa2c-95096d234747">

**Figure: the list of data that is used on the page** 

4. Now, you can edit items on the menu and see them instantly reflected on the page. 

# Adding New Client Case Study

1. Navigate to https://www.ssw.com.au/admin/index.html#/collections/caseStudy/~ and click `Add File` button

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/f5120e42-f089-4764-ae02-403b5afc1169">

**Figure: Case Studies Page**

2. Fill required fields and click `Save` button

3. Then, navigate to https://www.ssw.com.au/admin/index.html#/~/company/clients and link new case study to `Client List` block

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/326795f6-892b-483e-8634-159f17d62f49">

**Figure: After adding new case study, we need to link it to `Client List` otherwise it will not appear on the website**