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
