This branch consists of the QVF and N-Printing report template which is used to monitor Qlik Sense jobs failures from specific stream and send a report through an email to the recipients.

1. Qlik Sense dashboard has only one sheet that has a table containing stream, app name , task name and the status of the task. This table will be sent out to users in case of any failure happens.

![image](https://github.com/akashpohare/Qlik/assets/63837561/32e389ed-c8a0-4c07-8371-d3dd30c54afb)

2. The N-Printing template "Qlik Sense Jobs Failure Alerts N-Printing Report" is a report which will capture the table mentioned above and will be sent out over email on the task execution in N-Printing. There is a condition to send this report on N-Printing task execution.

The reason why condition is set is because even if there are no failures, the N-Printing would have captured the empty table and sent the report. Hence a condition is applied in N-printing task execution.

![image](https://github.com/akashpohare/Qlik/assets/63837561/e4984992-da89-4c96-9432-72b7c2ba715d)

Here, I have used value type  as variable where i have passed a variable which is created in the Qlik Sense application which changes the value to 1 when there is a failure happened and table is populated with the details.
