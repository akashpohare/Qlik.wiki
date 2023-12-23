### Qlik Sense Dashboard - Unpublished Apps Monitoring

This dashboard collects the data of unpublished apps that have not been modified or reloaded in the last 2 months.
It maps the app owner to their email which we are going to use as recipients in the Mail and Deploy. 

### Mail and Deploy Reporting

[What is Mail and Deploy](https://help.mail-and-deploy.com/)

### How to create reports using Mail and Deploy

### Create a Workspace and activate it

       This is used to separate your projects or development work from production

       
![image](https://github.com/akashpohare/Qlik/assets/63837561/74b67cd3-988c-43b5-9d94-60d1c02bc9bc)

### Create a data source connection to the Qlik Sense application

       This will load the metadata and objects from Qlik Sense app

![image](https://github.com/akashpohare/Qlik/assets/63837561/b25f08fe-8d07-4218-bfa9-cc15f7b57203)


### Create reports to send over email
    Create a HTML report to embed it as e-mail body and once report is created from console, open it in designer and follow below steps.

    Create a new template and give the name "Unpublished Apps Email HTML Template"

        
![image](https://github.com/akashpohare/Qlik/assets/63837561/e1b17db9-9897-44a4-b496-598471200ff1)
###
   Go to Data Source browser and expand the data source connection created earlier. Right click on the required objects and add them as elements.
   These added elements will be appeared under "Elements" section from "Reports" tab from where you can drag and drop them in the report template.
 
![image](https://github.com/akashpohare/Qlik/assets/63837561/4f1fe956-7168-46bd-ae56-9706446cd41c)

   The HTML report template is added in the files section.

   Create another excel report to attach to the email which includes details of the apps and modified date. In this excel report table from Qlik Sense  
   can be added.

### Create a value table to fetch the list of email ID's so that recipients can be added dynamically. Once created synch the value table.

    
![image](https://github.com/akashpohare/Qlik/assets/63837561/a54377a0-38a4-416f-a96d-896df61fbd99)

### Create task to trigger the emails with report.

    Here, since we want to send emails dynamically to different users with content restricted to them only, we have to create a loop over the "Email" 
    address field.

    The task action trigger flow is shown below.
    
    
![image](https://github.com/akashpohare/Qlik/assets/63837561/2266e23d-4850-49f7-95a1-0a13a6ceddf6)

    One of the action to create a cycle through "Email" address is shown below.

![image](https://github.com/akashpohare/Qlik/assets/63837561/ed8b840d-18c4-47cc-8ae0-b6f6c87c6ede)


