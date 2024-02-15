This page provides an overview of the different types of visualizations available on the dashboard. Please follow the index below for finding relevant content on this page:

1. [Dashboard as a web application](#1-dashboard-as-a-web-application)
1. [Where does the dashboard get the data from?](#2-where-does-the-dashboard-get-the-data-from)
1. [The visualization dashboard](#3-the-visualization-dashboard)  

   a. [The Dashboard tab](#31-the-dashboard-tab)

   b. [The Settings tab](#32-the-settings-tab)

1. [Further development?](#4-further-development)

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

The dashboard offers a tabbed view to provide an intuitive navigation across different types of visualization components and configurations. The diagram below shows the landing page.

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/32299681-26c2-4185-a159-0c7f3260a1f8" width="780" height="450">

As can be seen from the diagram. There are three main tabs: Dashboard [1], Settings [2], and About [3]. *Settings* provides details about database connection and currently connected user. More details about this on a separate [section]. 

The *About* tab provides details like the version number and the link to the development repository on GitHub. Below is a sample screenshot from this tab.

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/442f1b19-8a22-435b-b361-72012897e274" width="250" height="170">

Perhaps, the most important tab, which shows the visualization components, is the dashboard tab. The details about this are in the following section. 

#### 3.1. The Dashboard tab
The Dashboard tab provides an interactive environment where users are able to visualize various diagrams for the selected entity. It has the following visualization components:

#### 3.1.1. Folder selection combo box.

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/958e7b5e-06af-4125-9a21-3ebbcd9bb9e0" width="300" height="130">

The combo box lists all processed folders from the database. Users can select the desired folder to view processed files within them. By default, the most recently processed folder is selected.  

#### 3.1.2. File-level and Folder-level views.

The selection of a folder populates file-level [5] and folder-level views [6] in two separate tabs.

##### 3.1.2.1. File-level view: 

The file-level view incorporates all the diagrams that are generated per-file level, along with a file list grid-view [7]. Below is a brief descripton of various components available in the file-level view:

###### File-list grid view:
The file-list grid view shows all files within the selected folder with their metadata. The file-list grid view has the following columns:
  1. *Fileid*: A unique id generated for each file during data discovery by the data analysis tool. 
  2. *File name*: Name of the file
  3. *Created date*: File created date
  4. *Modified date*: File modified date
  5. *File size*: Filesize in KB
  6. *Similarity count*: Counts the number of log files within the selected folder that are more than 95% similar to the current file.

Users can select a single file at a time to view its related diagrams. The purpose of the grid is to also incorporate other quality metrics related to each file. 

###### Run-time view:
Upon selection of a file from the grid, a run-time view is generated below the grid. This view shows interaction among various components within the system captured by the selected log file in the form of a sequence diagram. 

For instance, the figure below shows the run-time view of a Knuth elevator operation captured by the selected log file. 
<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/aaee4b36-580e-4808-9268-b4e5645619e9" width="650" height="550">

The diagram is created using a Javascript-based tool called [mermaid](https://mermaid.js.org/).

###### State coverage heatmap:
The state coverage heatmap shows a matrix of state transitions taken place within a particular run of a state machine. The diagram is generated using [Plotly](https://plotly.com/)   

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/3421cbb1-20c0-4227-a4fd-2c740d6e65f4" width="500" height="280">

##### 3.1.2.2. Folder-level view:
Folder-level views contain diagrams that are not related to an individual file but instead, the diagrams encapsulate information provided by all files within the selected folder. Currently, this view only contains the Heatmap similarity matrix which shows the similarity score between each file within the folder via a heatmap.

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/af1f1376-5203-470f-a9ba-800bbc1348a6" width="500" height="280">

In the above diagram, each element of the matrix depicts the degree of similarity between two files. The more the values are close to one, the more the files are similar. Completely different files have 0 similarity.

##### 3.1.2.3. Events-flow diagram: 

This view illustrates the relationship among state machines based on the shared events. Users can drag and drop multiple ceps files into the input widget in the UI. These input files are then processed to derive both outgoing and incoming events associated with the state machines defined by each ceps file. The resulting diagram displays state machines as nodes and uses event connections as edges. 


![figure4_event_flow_diagram](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/52e0c741-811f-4a07-b5c0-643707b883aa)


The diagram is interactive, each of the files can be clicked to generate a state machine diagram.

<img src= "[_img/workflow.png](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/409601d6-da3d-4bbe-9656-3ca3b8033296)" width="450" height="450">

Each of these diagrams are helpful in visualizing the runtime behavior of a machine and aid in fault diagnosis. For example, when a fault occurs, the corresponding log file can be analyzed, allowing users to observe the sequence of events graphically via the sequence diagram. Additionally, the similarity matrix facilitates the identification of similar heatmaps from previous occurrences, aiding in the discovery of similar faults. The state coverage heatmap then enables a detailed comparison of these similar files, individually assessing which states were more frequently visited during problematic runs. As a result, these diagrams provide valuable insights for initial quality control, effectively localizing faults and supporting the diagnostic process.

#### 3.2. The Settings tab
Contains **User Settings** and **Database Settings**

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/fed083eb-b27e-4725-9f49-8cd141d2df91" width="350" height="450">


The current version does not allow to change any setting. However, the plan to include features to switch data sources and users. For instance, the current datastore is MySQL which cannot be altered; however, we plan to extend the app to also accept other data sources like JSON files or other databases as well. This tab would then be used to control the data source for the dashboard.

Similarly, the current dashboard does not have a concept of individual users. However, we will include a feature to have personalized dashboards for registered users. 
 
### 4. Further Development
This dashboard is still under active development. New features and architectural views will be added over time.