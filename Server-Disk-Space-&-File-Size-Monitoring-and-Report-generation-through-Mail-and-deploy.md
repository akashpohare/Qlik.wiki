It is often required that we have to keep checking the server disk space and file size where Qlik Sense is running making sure that the disk has enough space so that Qlik Sense is up and running and also data storage is available to store new QVD's or files.

I have created a simple solution to extract this data from required drives from the server and analyze the data in Qlik Sense dashboard and send reports over the email using Mail and Deploy.

I have used simple Power Shell commands to extract the file details from the given network path and storing the output in .CSV files. This script gets executed as per the schedule created in the windows job scheduler.

The Power Shell script "FileShareMonitoring.ps1" and config files "InputFilePathsForFileSizeMonitoring_Conf_Prod.csv" are added in the Code section.
The output file "FileSizeMonitoring.csv" is also added for reference.


