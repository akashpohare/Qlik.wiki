### 1. File Size monitoring on Qlik servers

It is often required that we have to keep checking the server disk space and file size where Qlik Sense is running making sure that the disk has enough space so that Qlik Sense is up and running and also data storage is available to store new QVD's or files.

I have created a simple solution to extract this data from required drives from the server and analyze the data in Qlik Sense dashboard and send reports over the email using Mail and Deploy.

I have used simple Power Shell commands to extract the file details from the given network path and storing the output in .CSV files. This script gets executed as per the schedule created in the windows job scheduler.

The Power Shell script "FileShareMonitoring.ps1" and config files "InputFilePathsForFileSizeMonitoring_Conf_Prod.csv" are added in the Code section.
The output file "FileSizeMonitoring.csv" is also added for reference.

### How to create jobs in windows scheduler

1. RDP to the server from where this PS script needs to be executed. Make sure that the network paths are accessible from this server.
2. From windows search, search and open "Task Scheduler" application.
3. Click on create a task from right side of the panel and configure as shown below.
    
   
![image](https://github.com/akashpohare/Qlik/assets/63837561/c04c978c-4cf9-434e-be41-5393e082cad9)

   Create a new action from "Action" tab and provide the details as shown below. In Program/script provide the path to the PowerShell exe file.
 
   C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
![image](https://github.com/akashpohare/Qlik/assets/63837561/b02b23ed-05d7-4956-9b79-a76bebd996d7)

   In Add arguments, provide the path to the PowerShell script

   -Command "& '\\nodew8306\DiskSpace\FileShareMonitoring.ps1'"

   In Start in, provide path to the folder where Power Shell script is located.

   \\nodew8306\DiskSpace\FileShare

4. Create a execution task.

### Analyzing the data and generating the reports

The above PowerShell script takes multiple network folder as input and generates different CSV files as output. The Qlik Sense application loads all these files with mapping created to analyze all these files with different data structure.

All the Qlik Sense files are uploaded in the Code section.

### 2. Disk space monitoring and reporting on Qlik Servers
