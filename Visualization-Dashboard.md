This page provides an overview of the different types of visualizations available on the dashboard. Please follow the following index for finding relevant content on this page:

1. [Dashboard as a web application](#1-dashboard-as-a-web-application)
1. [Where does the dashboard get the data from?](#where-does-the-dashboard-get-the-data-from)
1. Current visualization components.  

   a. Folder-selection  

   b. File list grid-view  

   c. File-level visualizations  

   d. Folder-level visualizations 

1. The Settings tab
1. Further development?

### [1. Dashboard as a web application](#dashboard-app)

The dashboard is available as a web application, making it accessible to a wide range of users without additional setup. Further, any updates to the data can be immediately visualized. 

The repo provides two options for deployment: 

  a. Within a container ([docker file](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/blob/master/Visualization_dashboard/Dockerfile)), and

  b. as a Streamlit application.</li>  
Please follow the [readme]() for more details.

The dashboard is built using Streamlit, a Python API for building web apps. Streamlit offers seamless integration for a wide range of visualization elements, such as bar charts, line charts, plots, pie charts, and histograms. Additionally, it supports popular Python visualization libraries including Plotly, Vega-lite, and Pyplot among others. More details are available at: https://streamlit.io/

### [2. Where does the dashboard get the data from?](#database-connection)
The dashboard attaches to a MySQL db with a pre-defined [schema](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/wiki/Database-Schema). When the application runs, each component queries the relevant tables to pull the data. The database settings are defined via a [configuration file]() in yaml format. To switch the database or change database authentication or host details, please refer to this file. 

One of the properties of Streamlit is that whenever anything changes in the UI, the entire Python code is run from top to bottom. This is very undesirable for code segments that establish database connections. Thus, the application caches the database connections on each run. This prevents Streamlit from establishing a database connection with each change in the UI. However, the queries are allowed to re-execute and are not cached to ensure that the data fetched by each component is up-to-date. Thus, *The application will require a restart once any database details are changed.*

