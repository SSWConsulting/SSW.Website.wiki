## Context
When we migrated the old SSW Website to the current one, a lot of old pages have been stored under [www.ssw.com.au/archive](https://www.ssw.com.au/archive) as static html. The content of some of these pages might still be relevant e.g. old rules. If content is migrated from the /archive route to somewhere else, we need a way to keep track of it. This can be done by adding an emoji in the /archive page that is being worked on.

## Add emojis on old static pages
 To add an emoji to an old html static page stored under [www.ssw.com.au/archive](https://www.ssw.com.au/archive), do the following:

1. Go to the repo where the archived pages are stored: [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress)
2. Navigate to the page that needs to be edited.  
💡 Tip: use the page URL to navigate more easily.  
✏️ Example: if the /archive page is uner [www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html](https://www.ssw.com.au/archive/standards/rules/rules-to-better-sql-reporting-services.html)  
then navigate to [SSW.Website-v1-Progress](https://github.com/SSWConsulting/SSW.Website-v1-Progress) | archive | standards | rules | rules-to-better-sql-reporting-services.html
3. Click the "✏️ Edit this file" button in the top-right corner
4. Make changes on the page e.g. add emojis ✅⌛❌ on some rules
5. Click "Commit changes" in the top-right corner
6. Write a commit message
7. If your changes are small, commit to main  
If your changes are big, commit to a new branch and get it checked by another Dev
8. Merge the branch to main