# Grazioso Salvare Animal Rescue Dashboard
### Michael Olson
Southern New Hampshire University
CS 340 – Client/Server Development
Project Two
## Project Overview
The Grazioso Salvare Animal Rescue Dashboard was developed to help an international rescue animal training organization identify dogs that are suitable candidates for search-and-rescue training. The application uses data from the Austin Animal Center to identify potential candidates based on breed, sex, and age.
The dashboard provides a user-friendly interface that allows users to interact with a MongoDB database without needing to understand database queries or programming. Users can select a rescue category and view matching animals through an interactive data table, a breed distribution pie chart, and a geolocation map.
The application follows the Model-View-Controller (MVC) design pattern, separating database operations, the user interface, and the logic that connects them.
## Required Functionality
The dashboard provides four interactive filtering options:
•	Water Rescue: Identifies preferred breeds that are intact females between 26 and 156 weeks old.
•	Mountain or Wilderness Rescue: Identifies preferred breeds that are intact males between 26 and 156 weeks old.
•	Disaster or Individual Tracking: Identifies preferred breeds that are intact males between 20 and 300 weeks old.
•	Reset: Returns the dashboard to its original, unfiltered state.
The interactive data table allows users to sort, filter, paginate, and select individual animal records. The pie chart displays the distribution of animal breeds represented in the data table, while the geolocation map displays the location of the selected animal. The map also provides the animal’s breed and name through an interactive marker.
The dashboard includes the Grazioso Salvare logo, which links to the Southern New Hampshire University website, and a unique identifier containing the developer’s name. 
## Demonstration of Functionality
### Initial Dashboard
When the dashboard is initially launched, the Reset option is selected, and the data table displays the unfiltered Austin Animal Center dataset. The pie chart represents the available animal breeds, and the geolocation map displays the location of the initially selected animal. 
 

### Water Rescue
Selecting Water Rescue executes a MongoDB query that retrieves animals matching the preferred breeds, sex, and age requirements for water rescue training. The data table, pie chart, and geolocation map update to reflect the matching records.
 

### Mountain or Wilderness Rescue
Selecting Mountain or Wilderness Rescue retrieves animals that meet the client’s requirements for mountain and wilderness rescue training. All dashboard widgets dynamically update to reflect the query results.
 

### Disaster or Individual Tracking
Selecting Disaster or Individual Tracking retrieves animals that meet the preferred breed, sex, and age requirements for disaster rescue and individual tracking. The dashboard displays the corresponding records and visualizations.
 

### Reset
Selecting Reset removes the rescue-type filter and restores the dashboard to its original, unfiltered state.
 

## Tools and Technologies
### MongoDB
MongoDB was selected as the database and model component of the application because it provides a flexible, document-oriented approach to storing and retrieving data. Its BSON document structure works well with Python dictionaries, making it straightforward to construct queries and process returned records.
MongoDB also provides query operators such as $in,$gte, and $lte, which were used to identify animals based on multiple rescue training requirements. These operators allow the database to perform the filtering before returning the matching records to the application.
### Python and PyMongo
Python was used as the primary programming language because of its readability and extensive library support. PyMongo provides the interface between Python and MongoDB.
The reusable AnimalShelter CRUD module developed during Project One was incorporated into this project. This module separates database functionality to be reused in future applications. 
### Dash and JupyterDash
Dash was used to develop the client-facing dashboard because it allows interactive web applications to be created using Python without requiring extensive JavaScript development. 
Dash provides both the view and controller components of the MVC design pattern. The view consists of the dashboard’s radio buttons, data table, charts, and branding elements. The controller consists of callback functions that respond to user interactions, execute database queries, and update the dashboard widgets. 
JupyterDash was used to develop and execute the application within the Jupyter Notebook environment provided by Codio.
### Pandas
Pandas was used to convert MongoDB query results into DataFrames. This simplified the organization and manipulation of animal records before displaying them in the dashboard.
### Plotly Express
Plotly Express was used to create the interactive breed distribution pie chart. It provides a straightforward method of generating visualizations from Pandas DataFrames and allows users to interact with the chart to view additional information.
### Dash Leaflet
Dash Leaflet was used to create the interactive geolocation map. It allows geographic coordinates from the animal records to be displayed as markers and provides interactive tooltips and popups containing animal information.
## Model-View-Controller Architecture
The application was developed using the MVC design pattern.
COMPONENT	Implementation
Model
	MongoDB database containing Austin Animal Center records
View
	Das radio buttons, interactive data table, pie chart, and geolocation map
Controller
	Python callback functions and AnimalShelter CRUD module

When a user selects a rescue category, a Dash callback determines which MongoDB query should be executed. The CRUD module retrieves the matching records, which are converted into a Pandas DataFrame and displayed in the interactive data table. Additional callbacks use the updated data table to refresh the pie chart and geolocation map.
This separation of responsibilities makes the application easier to maintain, troubleshoot, and expand.
## Steps to Reproduce the Project
1.	Install MongoDB and configure the database environment.
2.	Import the Austin Animal Center Outcomes dataset into the animals collection within the aac database.
3.	Create a MongoDB user named aacuser with read and write permissions for the aac database.
4.	Install the required Python libraries, including PyMongo, Dash, JupyterDash, Pandas, Plotly, Dash Leaflet, NumPy, and Matplotlib.
5.	Place the CRUD_Python_Module.py file, ProjectTwoDashboard.ipynb notebook, and Grazioso Salvare logo in the appropriate working directory.
6.	Open the ProjectTwoDashboard.ipynb notebook in Jupyter Notebook or JupyterLab.
7.	Configure the database connection settings and provide the appropriate MongoDB username and password.
8.	Execute the notebook to launch the dashboard. 
9.	Test each rescue category and Reset option to verify that the data table and both charts update correctly. 
For security purposes, the MongoDB password has been replaced with a placeholder in the submitted source code. To reproduce the project, replace the placeholder with the password configured for the aacuser account.
## Challenges and Solutions
One of the primary challenges encountered during this project was integrating multiple dashboard components while ensuring that each component responded correctly to user interactions. To address this challenge, I developed and tested the dashboard incrementally rather than attempting to implement the entire application at once. Each component was verified before moving on to the next stage of development.
Another challenge involved constructing accurate MongoDB queries. Since MongoDB matches breed names exactly when using the $in operator, spelling errors could prevent eligible animals from appearing in the results. I reviewed the queries against the dashboard specifications and corrected the breed names and age requirements.
Python indentation also presented a challenge during the implementation of the filtering callback. An incorrectly indented statement caused a variable to be accessed outside the function in which it was defined. Correcting the indentation resolved the error and allowed the callback to execute properly.
The geolocation chart required additional attention to ensure that it displayed the correct animal after the data table was filtered. This was addressed by using named DataFrame columns, automatically selecting the first matching record when a rescue filter was applied, and centering the map on the selected animal’s coordinates.
Finally, a case-sensitive Dash property caused an error when configuring the side-by-side chart layout. Correcting the property from classname to className resolved the issue.
Developing and testing each component independently made troubleshooting more manageable and helped ensure that the completed dashboard met the client’s requirements.
## Conclusion
The Grazioso Salvare Animal Rescue Dashboard successfully integrates a MongoDB database with an interactive Python-based web application. The completed dashboard allows users to identify potential rescue training candidates, explore animal records, visualize breed distributions, and view geographic locations. 
This project demonstrated the practical application of database management, reusable CRUD operations, client/server development, interactive data visualization, and the MVC design pattern. It also reinforced the importance of incremental development, testing, and maintaining a clear separation between application components.
## Resources
•	MongoDB Documentation: https://www.mongodb.com/docs/
•	PyMongo Documentation: https://pymongo.readthedocs.io/
•	Python Documentation: https://docs.python.org/3/
•	Dash Documentation: https://dash.plotly.com/
•	JupyterDash: https://github.com/plotly/jupyter-dash
•	Pandas Documentation: https://pandas.pydata.org/docs/
•	Plotly Python Documentation: https://plotly.com/python/
•	Dash Leaflet Documentation: https://www.dash-leaflet.com/
•	Jupyter Documentation: https://docs.jupyter.org/
•	Southern New Hampshire University. CS 340 Project Two Guidelines and Rubric.
•	Southern New Hampshire University. CS 340 Dashboard Specifications Document.
