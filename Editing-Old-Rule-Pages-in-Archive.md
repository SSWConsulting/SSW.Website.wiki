## Context
When the old SSW Website V1 was migrated to the new SSW Website, many of the old Rules pages were archived as static HTML at [www.ssw.com.au/archive](https://www.ssw.com.au/archive). Some of this content might still be relevant.  
To keep track of which Rules are migrated from [www.ssw.com.au/archive](https://www.ssw.com.au/archive) to [www.ssw.com.au/rules](https://www.ssw.com.au/rules), we should add a note with an emoji in the relevant Rule's HTML file.

## Available Emojis 
The emojis - and corresponding text - that can be used are the following:
- ✅ **Migrated** to {{ LINK TO RULE }}
- 🗒️ **Archived** to {{ LINK TO RULE }}
- ⌛ **Pending Review** from {{ REVIEWER NAME }}
- ❌ **Not Migrated** because {{ REASON }}

## Steps to Edit an Old Static HTML Rule
### 1. Access the Repository
Go to the repository where the archived rules are stored: [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress)
### 2. Locate the Rule
Navigate to the specific Rule that needs editing.   
💡 **Tip:** Use the page URL for easier navigation e.g. if the Rule is at  
`https://www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html`  
then navigate to  
`SSW.Website-v1-Progress/archive/standards/rules/rules-to-better-sql-reporting-services.html`.   
### 3. Edit the File
In the top-right corner, click "✏️ Edit this file".  
Make your changes, including adding emojis ✅🗒️⌛❌ and relevant details.
### 4. Commit Changes
In the top-right corner, click "Commit changes".  
Write a commit message detailing your changes:
- For small changes, commit directly to the main branch.  
- For larger changes, create a new branch, open a pull request, and have another developer review it.
### 5. Merge Changes
Click "Squash and Merge."  

Congratulations 🥳 Your changes should appear in a couple minutes.

## Acknowledgment
Thank you to Jeoffrey Fischer for creating this page and Brady Strout for reviewing it.

## Screenshot
Below is an example of updated rules with emojis to help with tracking.  
Link: https://www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html

![image](https://github.com/user-attachments/assets/32f17d60-a2b9-42bc-b13b-31e7915a2107)
**Figure: Example of old rules stored as HTML under `/archive` with added tracking notes**