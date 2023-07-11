This page provides an overview of the different types of visualizations available on the dashboard. Please follow the index below for finding relevant content on this page:

1. [Dashboard as a web application](#1-dashboard-as-a-web-application)
1. [Where does the dashboard get the data from?](#2-where-does-the-dashboard-get-the-data-from)
1. [The visualization dashboard](#3-the-visualization-dashboard)  

   a. [The Dashboard tab](#a-the-dashboard-tab)

   b. [The Settings tab](#a-the-dashboard-tab)

1. Further development?

### 1. Dashboard as a web application
***

The dashboard is available as a web application, making it accessible to a wide range of users without additional setup. Further, any updates to the data can be immediately visualized. 

The repo provides two options for deployment: 

  a. Within a container ([docker file](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/blob/master/Visualization_dashboard/Dockerfile)), and

  b. as a Streamlit application.</li>  
Please follow the [readme]() for more details.

The dashboard is built using Streamlit, a Python API for building web apps. Streamlit offers seamless integration for a wide range of visualization elements, such as bar charts, line charts, plots, pie charts, and histograms. Additionally, it supports popular Python visualization libraries including Plotly, Vega-lite, and Pyplot among others. More details are available at: https://streamlit.io/

### 2. Where does the dashboard get the data from?
***

The dashboard attaches to a MySQL db with a pre-defined [schema](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/wiki/Database-Schema). When the application runs, each component queries the relevant tables to pull the data. The database settings are defined via a [configuration file]() in yaml format. To switch the database or change database authentication or host details, please refer to this file. 

One of the properties of Streamlit is that whenever anything changes in the UI, the entire Python code is run from top to bottom. This is very undesirable for code segments that establish database connections. Thus, the application caches the database connections on each run. This prevents Streamlit from establishing a database connection with each change in the UI. However, the queries are allowed to re-execute and are not cached to ensure that the data fetched by each component is up-to-date. Thus, *The application will require a restart once any database details are changed.*

### 3. The visualization dashboard
***

The dashboard offers a tabbed view to provide more user-friendly and intuitive navigation across different types of visualization components and configurations. The diagram below shows the landing page.


![main_ui_mock](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/209d55d6-7d29-41bf-b8c4-6eec14efa96f)

As can be seen from the diagram. There are three main tabs [1, 2, 3]: Dashboard [1], Settings [2], and About [3]. *Settings* provides details about database connection and currently connected user. More details about this on a separate [section]. 

The *About* tab provides details like the version number and the link to the development repository on GitHub. Below is a sample screenshot from this tab.

![about](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/442f1b19-8a22-435b-b361-72012897e274)

Perhaps, the most important tab, which shows the visualization components, is the dashboard tab. The details about this are in the following section. 

#### a. The Dashboard tab
The Dashboard tab provides various components that can be used to select processed data (files and folders) to display the corresponding views. The diagrams are rendered once the user selects desired file or folder.

![combobox_folders](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/958e7b5e-06af-4125-9a21-3ebbcd9bb9e0)
