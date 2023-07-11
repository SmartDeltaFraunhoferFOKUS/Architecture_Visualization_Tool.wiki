Currently, the application uses mysql db to store data. The [data_analysis_tool](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/tree/master/Data_analysis_tool) analyses each file in the input folder and inserts data into the db.

The database schema is as below:

<img src= "<img src= "https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/blob/master/_img/database_schema.png" width="900" height="350">" width="900" height="350">

There is a [script](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/blob/master/Data_analysis_tool/db_scripts/CREATE_schema_tables.sql) in the repo that can be used to create the database and the corresponding table. 

Further, the demo data can be populated using the [smartdelta__pcd_restore_all.sql](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/blob/master/Data_analysis_tool/db_scripts/complete_data_backup/smartdelta__pcd_restore_all.sql) script. This allows a quick browsing of the visualization dashboard without having to run the data analysis application. This dataset is created by processing the log files in the [/Data_analysis_tool/dualstacklogs](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/tree/master/Data_analysis_tool/dualstackLogs).