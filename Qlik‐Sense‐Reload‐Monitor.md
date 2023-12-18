### This is a customized dashboard providing insights in the task status of Qlik Sense jobs for last 1 month and daily.

The overview of sheets have been added in the word document in Code section. Here below is the breakdown of the script from data load editor sections.

**Binary Load** : I have done a Binary reload from the Qlik Reloads monitor dashboard from monitoring streams, here i have kept only required tables and fields and dropped the remaining data.

-------------------------------------------------------------------------------------------------------------
Binary 'lib://ServiceCluster_Apps/cad9194c-acdb-4663-98c3-944a9c3b16c9'; 

Drop Fields Id,log_sequence from  [LogContent];
Drop Fields Weekday,Hour,[Week Beginning],hour_sort,[Minute of Hour],[Hour Timeline],[Ten-Minute Timeline],[One-Minute Timeline],last24hours from date_time;

Drop Tables UDC,Task,TaskTrigger,Hour_Table,Last,node_list,Intermediate_States,Weekdays,[Reload Color Sort],TaskTree;

FOR vCount = 0 to NoOfTables()-1

     LET vTableName = TableName($(vCount));

     STORE $(vTableName) INTO 'lib://APP_QlikSense_User_Extract/Task Monitoring New/Task Monitoring Prod/$(vTableName).qvd'(qvd);

NEXT vCount

Drop Tables date_time,LogContent,task_name_type,TaskHierarchy,Reload_Status_Duration,maxTaskDepth;

----------------------------------------------------------------------------------------------------------------------------------------------

**Main** : Here along with default variables, i have defined few date variables which are used in the later part of the script and charts.

-------------------------------------

SET ThousandSep=',';
SET DecimalSep='.';
SET MoneyThousandSep=',';
SET MoneyDecimalSep='.';
SET MoneyFormat='$#,##0.00;-$#,##0.00';
SET TimeFormat='h:mm:ss TT';
SET DateFormat='YYYY-MM-DD';
SET TimestampFormat='M/D/YYYY h:mm:ss[.fff] TT';
SET FirstWeekDay=6;
SET BrokenWeeks=1;
SET ReferenceDay=0;
SET FirstMonthOfYear=1;
SET CollationLocale='en-US';
SET CreateSearchIndexOnReload=1;
SET MonthNames='Jan;Feb;Mar;Apr;May;Jun;Jul;Aug;Sep;Oct;Nov;Dec';
SET LongMonthNames='January;February;March;April;May;June;July;August;September;October;November;December';
SET DayNames='Mon;Tue;Wed;Thu;Fri;Sat;Sun';
SET LongDayNames='Monday;Tuesday;Wednesday;Thursday;Friday;Saturday;Sunday';
SET NumericalAbbreviation='3:k;6:M;9:G;12:T;15:P;18:E;21:Z;24:Y;-3:m;-6:μ;-9:n;-12:p;-15:f;-18:a;-21:z;-24:y';

LET TimeNow = Time(TimeStamp(Now()));  
Let vToday = Date(Today(),'YYYY-MM-DD');
Trace 'Time Now : $(TimeNow)';
Trace 'Todays Date : $(vToday)';

----------------------------------------------------------------