To ensure the preservation of important data and maintain the history of SSW.Website project, remaining ASPX pages have been moved to an
[Archived folder](https://www.ssw.com.au/archive) within the new solution. 

This strategic relocation is part of our transition plan as we prepare to shut down the old server. By archiving these pages, we guarantee that no data is lost during the migration. This document serves as a guide for accessing and making any necessary changes to these archived pages.

1. As per [📖 How to Request Access to Various Systems](https://my.sugarlearning.com/SSW/items/14302/how-to-request-access-to-various-systems), request the “Contributor” role from Sysadmins for the following Blob Storage account:
[stsswwebsitezjkojq27uhqb Storage Account](https://portal.azure.com/#@sswcom.onmicrosoft.com/resource/subscriptions/b8b18dcf-d83b-47e2-9886-00c2e983629e/resourceGroups/ssw.com.au/providers/Microsoft.Storage/storageAccounts/stsswwebsitezjkojq27uhqb/overview)
2. Check you can access the Blob Storage container storing the HTML files by selecting: **Containers | $web**.   
If you can see an “Upload” button on the utility bar and no error messages relating to access control, then you have the correct access to the Blob Storage account. 

   ![Picture1](https://github.com/SSWConsulting/SSW.Website/assets/106663901/8e7fadd9-dfe4-455e-b9fb-d0788c789cdc)  
   **Figure: Containers view of the “$web” container on the archive Azure Storage Account**

3. [Download Azure Storage Explorer](https://azure.microsoft.com/en-au/products/storage/storage-explorer)
4. Once installed, launch Azure Storage Explorer and select “Sign in with Azure”, which will then prompt you to choose which Azure environment. Select Azure | Next, and sign in with your SSW credentials 

   ![Picture2](https://github.com/SSWConsulting/SSW.Website/assets/106663901/8dbf0142-e189-4184-bc9e-765006db619b)  
   **Figure: Azure Storage Explorer splash screen**

5. Select the hamburger menu at the top of the sidebar. 

   ![Picture3](https://github.com/SSWConsulting/SSW.Website/assets/106663901/a1513222-106e-44e0-a7b6-1ce4a5e521c6)  
   **Figure: Hamburger menu**

6. Search for the Azure Storage account starting with “stsswwebsite” in the explorer, and double click the “$web” container   
   ![Picture4](https://github.com/SSWConsulting/SSW.Website/assets/106663901/a0fa3859-e583-4025-9700-08eb694af716)

7. You should be able to **view**, **upload** and **delete** files stored on [ssw.com.au/archive](https://ssw.com.au/archive) using Azure Storage Explorer  

---

⚠️ If you are having any problems with this, you can let me (Harry R) know and I’ll help you out. 😊
