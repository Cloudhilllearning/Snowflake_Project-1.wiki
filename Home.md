Project Assignment:
 
Assignment 1 with Structure Data:
Step1 : Pick csv loaded files from zip files attached.
Day 1: Process files from WebUI data loading method/Bulk loading using any cloud (AWS S3,GCS BUCKET,AZURE BLOB STORAGE) and load data into Snowflake landing tables (Stage area).
Note : process only covid_jhu_covid_19_DAY1 file first time.
Validate error records in the file fix those error before processing in to landing table (use Validation mode options)
Step2: Load data from Staging table to Datawarehouse layer JHU_COVID_19_DWH with Transformations applied.
Note: use mapping document name Mapping_sheet.xls for Transformation rules for each column and process data accordingly into final Target table.
Create Stored procedure using Javascript handle insert/update records through the merge statement
Note : Use Streams and Tasks to execute procedure automatically run 1 hour frequency.
Implement SCD type-1 (Maintain active data) logic to process records in to the target table.
Create secure view on top of Snowflake table which data got loaded with Type 1 logic.
Step3: Create share on secure view and access data from neighbour account and consume database from shared object
Step4: Connect to PowerBI tool from Snowflake visualisation tools access data from shared secure view and create your own charts.
Day2 : Repeat step1 for covid_jhu_covid_19_DAY2 file and verify data after 1 hour in the  final view created and see the changes in the powerBI dash board.
Day3 : Repeat step1 for covid_jhu_covid_19_DAY3 file and verify data after 1 hour in the  final view created and see the changes in the powerBI dash board.
Expectation : All the new changes should reflect in the final dash boards in powerBI
No records rejected from source file in the final output. Please capture screenshots and share as single word document with SQL statements used in the assignment step wise.


