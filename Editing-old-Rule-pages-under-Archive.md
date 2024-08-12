## Context
When the old SSW Website V1 was migrated to new SSW Website, a lot of old Rules pages have been stored under [www.ssw.com.au/archive](https://www.ssw.com.au/archive) as static HTML. The content of some of these pages might still be relevant.  
If some Rules are migrated from [www.ssw.com.au/archive](https://www.ssw.com.au/archive) to [www.ssw.com.au/rules](https://www.ssw.com.au/rules), we need a way to keep track of it. This can be done by adding a note with an emoji in the relevant Rule HTML file.

## Emojis 
The emojis that can be used are the following:
- ✅: This content has been migrated to [www.ssw.com.au/rules](https://www.ssw.com.au/rules)
- 🗒️: This content has been archived to [www.ssw.com.au/rules](https://www.ssw.com.au/rules)
- ⌛: This content is pending review
- ❌: This content will not be migrated

The emojis should be paired with an informative message:
- ✅ **Migrated** to {{ LINK TO RULE }}
- 🗒️ **Archived** to {{ LINK TO RULE }}
- ⌛ **Pending Review** from {{ REVIEWER NAME }}
- ❌ **Not Migrated** because {{ REASON }}

## Add emojis to an old static HTML Rule
 To add an emoji to an old static HTML Rule stored under [www.ssw.com.au/archive](https://www.ssw.com.au/archive), do the following:

1. Go to the repo where the archived rule is stored: [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress)
2. Navigate to the Rule that needs to be edited.  
💡 Tip: use the page URL to navigate more easily.  
✏️ Example: if the Rule is under [www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html](https://www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html)  
then navigate to [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress) | archive | standards | rules | rules-to-better-sql-reporting-services.html
3. Click the "✏️ Edit this file" button in the top-right corner
4. Make changes on the page e.g. add some emojis ✅⌛❌ next to the Rule name
5. Click "Commit changes" in the top-right corner
6. Write a commit message
7. If your changes are small, commit directly to main  
If your changes are big, create a new branch, create a pull request and get it checked by another Dev
8. Click on "Squash and Merge"

You should see your changes in a couple minutes.

## Screenshot

Below is an example of some rules that have been updated with an emoji

![image](https://github.com/user-attachments/assets/f5132a69-2670-4f50-a6f5-3ff92b2735d8)
**Figure: Old rules with emojis added next to their name**