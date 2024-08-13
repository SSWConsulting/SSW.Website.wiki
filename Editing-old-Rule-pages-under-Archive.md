## Context
When the old SSW Website V1 was migrated to new SSW Website, a lot of old Rules pages have been stored under [www.ssw.com.au/archive](https://www.ssw.com.au/archive) as static HTML. The content of some of these pages might still be relevant.  
If some Rules are migrated from [www.ssw.com.au/archive](https://www.ssw.com.au/archive) to [www.ssw.com.au/rules](https://www.ssw.com.au/rules), we need a way to keep track of it. This can be done by adding a note with an emoji in the relevant Rule HTML file.

## Emojis 
The emojis that can be used are the following:
- ✅ **Migrated** to {{ LINK TO RULE }}
- 🗒️ **Archived** to {{ LINK TO RULE }}
- ⌛ **Pending Review** from {{ REVIEWER NAME }}
- ❌ **Not Migrated** because {{ REASON }}

## Edit old static HTML Rule
 To edit an old static HTML Rule stored under [www.ssw.com.au/archive](https://www.ssw.com.au/archive), do the following:

1. Go to the repo where the archived rules are stored: [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress)
2. Navigate to the Rule that needs to be edited.  
💡 Tip: use the page URL to navigate more easily.  
✏️ Example: if the Rule is under [www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html](https://www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html)  
then navigate to [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress) | archive | standards | rules | rules-to-better-sql-reporting-services.html
3. Click the "✏️ Edit this file" button in the top-right corner
4. Make changes on the page. This is where you can add emojis ✅🗒️⌛❌ and details as shown in the previous section.
5. Click "Commit changes" in the top-right corner
6. Write a commit message
7. If your changes are small, commit directly to main  
If your changes are big, create a new branch, create a pull request and get it checked by another Dev
8. Click on "Squash and Merge"

You should see your changes in a couple minutes.

## Screenshot

Below is an example of some rules that have been updated with an emoji

![image](https://github.com/user-attachments/assets/aed7593c-2ec2-4992-9424-3eb378e2e007)
**Figure: Old rules stored as HTML under /archive with an added line to help tracking**