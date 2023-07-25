:construction: The page is under development and may not contain all information.

The data analysis module takes a folder containing one or more log files as input. The log files contain data from state machine executions as input i.e. they consist of a sequence of state transitions, along with the events that cause them. 

Currently, for prototyping, we are using logs from Knuth Elevator operations and simple calculator operations as mock data. You can find sample log files [here](https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/tree/master/Data_analysis_tool/dualstackLogs).

Each of these files are analyzed individually. The folder information is then stored in the database in the *tbl_ex_folderinfo* table, while the file level information which contains the metadata of the file is stored in *tbl_ex_fileinfo*  table.

From the parsed information, three distinct views are computed: 

#### 1. Run-time view 
The run-time view shows interaction among various components captured by a log file in the form of a sequence diagram. The diagram is computed as a sequence of Mermaid Statements. [Mermaid](https://mermaid.js.org/intro/) is a java-script-based tool that converts textual descriptions into UML diagrams. A sample mermaid statement, along with the corresponding diagram is as below:

<img src="https://github.com/SmartDeltaFraunhoferFOKUS/Architecture_Visualization_Tool/assets/33551684/b5593466-8ae2-4619-8a1b-5d7e7211a5b2" width="600" height="350">

Storing these diagrams in textual form provides the flexibility of storing them in any medium and producing graphical representation when necessary. Currently, the mermaid statements are stored in the db in the *tbl_viz_seqdiagram* table

#### 2. State-Coverage matrix
The state coverage heatmap counts the number of times each state was visited during a particular run. Based on this, a pandas dataframe is constructed which is then stored in *tbl_viz_heatmaps*. These matrices can later be used to draw visualizations like heatmaps. This is done for each file in the input folder.

#### 3. Similarity matrix of heatmaps

Each matrix generated in 2. is then subjected to a pair-wise comparison. We compute the cosine similarity between each of the matrices to compute another matrix whose each element represents the similarity between any given two heatmaps. This is done for all files in a folder. Thus, a single similarity matrix of heatmaps is computed from the given input folder. The pandas dataframe is then stored in *tbl_viz_simheatmaps* table.