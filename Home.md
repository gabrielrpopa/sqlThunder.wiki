Welcome to the sqlThunder wiki!


SQL Thunder QUICK start.


Landing area
 
![image](https://user-images.githubusercontent.com/80181538/227527853-a0743adc-b59a-4eb2-9203-9a9d88c22206.png)

Login page 
 
![image](https://user-images.githubusercontent.com/80181538/227726192-967fcbd9-fba5-4156-8ca6-9aa305e90a22.png)

The main page, after login
 
![image](https://user-images.githubusercontent.com/80181538/227726238-2fbf9002-f223-47a0-85fc-2909a6fefef2.png)


User Management. Simple add/remove users
 
![image](https://user-images.githubusercontent.com/80181538/227726816-0782de91-e2bf-415b-b909-e4bcbe6a7911.png)




Click on User Management to add/approve/delete users. Add job titles and departments
 
![image](https://user-images.githubusercontent.com/80181538/227726290-bc1bc413-2135-4dd5-8731-8603bf5b123a.png)




Internal Settings. Variables used throughout the application. Also, a simple firewall to reduce security exposure.
 
![image](https://user-images.githubusercontent.com/80181538/227726315-ee5b8b1b-aef9-49ca-8f10-ec69cbc39dc1.png)



Internal File Storage and Data Exchanges. A user can share files with other users (internal users via Internal File Storage), or with external users via Data Exchange when 2 or more Sql Thunder instances can collaborate and exchange information.
 
![image](https://user-images.githubusercontent.com/80181538/227726323-b1172f28-727f-4f86-883f-2f1b19e1ad8e.png)


Data Exchange can be set up here. Two Sql Thunder instances can collaborate, for instance, two different teams in the same company, can exchange files, one team representing the up-stream data provider for the second one
 

![image](https://user-images.githubusercontent.com/80181538/227726330-7af2c627-0f68-4aeb-985f-08b8efe28bbc.png)



Internal File Storage, where we can store personal files or exchange them with another user from the same Sql Thunder instance
![image](https://user-images.githubusercontent.com/80181538/227726398-7ea56053-1b2e-4d9e-bb2a-c103a3f18b30.png)

Cluster Management. We can add multiple Sql Thunder instances in a cluster so we can execute statements or scripts in a cluster and compound them.
![image](https://user-images.githubusercontent.com/80181538/227726387-16c1e479-9f53-4f19-936f-a7a3a12dfaf4.png)


Add, and remove cluster nodes to either be used as GATE (an entry point from the user interface), or as SHARD ( execution node )

![image](https://user-images.githubusercontent.com/80181538/227726420-8f641ed9-71c0-4983-a6b5-a4422c44692a.png)






Elasticsearch Management (second tile, First menu option). By default, SQL Thunder has the settings for a locally installed Elasticsearch (localhost on port 9200), but you can remove it and add a new one
 






Elastic Query Management, Save, store, and manage SQL statements for later use
![image](https://user-images.githubusercontent.com/80181538/227726489-e82daf35-49fb-4bf3-a6eb-0a77fb0412e0.png)



Elasticsearch queries, Index Management, Adhoc queries, Adhoc Compound queries, Repo queries, Saved Snapshots and Imports. 
NOTE: The UI displays both JSON format and table format any output. 

Below, the Index management tab is shown
  
![image](https://user-images.githubusercontent.com/80181538/227726506-87cdf670-b0c8-45dc-94b9-e404f2902488.png)
![image](https://user-images.githubusercontent.com/80181538/227726511-4466f15e-6460-4d2c-aecb-63a92b8704e5.png)


Adhoc queries (both in JSON and TABLE format). We can also export data to any connected RDBMS database, Elasticsearch or MongoDB, we can even store in memory the result set, later on querying it with SQL
  
![image](https://user-images.githubusercontent.com/80181538/227726522-fc050d25-7b90-484c-a5c8-b4ebc9e79e60.png)
![image](https://user-images.githubusercontent.com/80181538/227726529-1a07a826-b0e6-40a1-a9f8-04d03556d2e1.png)



Example of exporting Elasticsearch to Postgres database
 ![image](https://user-images.githubusercontent.com/80181538/227726547-9523a50a-54f8-4c94-a451-9bd5d60ee1b2.png)




Elasticsearch Adhoc compounded queries. Yes, you can query multiple clusters and multiple indexes, and compound them with plain SQL
 
![image](https://user-images.githubusercontent.com/80181538/227726562-111e4f7a-4791-4c22-94eb-3e0a7d07e323.png)




Repo query. We can use parameterized queries, initially stored in the repository. 
We can also store the result in memory, so we can later query in plain SQL, and export the result to any RDBMS database connected database or another elastic or Mongodb.
![image](https://user-images.githubusercontent.com/80181538/227726586-74161188-be03-4970-88bc-de5fe4f7d773.png)



Import data from CSV into Elasticsearch
 ![image](https://user-images.githubusercontent.com/80181538/227726601-15e167f4-f6d1-40c8-a778-8b7798bfb847.png)


Mongo DB and RDBMS screen-related functionality are similar to Elasticsearch. We can add new clusters in the management screen, then we can query, import export store in mem for query data in SQL.







						SCRIPTING


For both ad-hoc and repo you can run a script on multiple nodes, in parallel. We can demo ad-hoc, but the repo works in the same way.  First set up environment for the script, then add the script code and run
 
![image](https://user-images.githubusercontent.com/80181538/227726625-a37beb54-8ae7-444e-8a8b-cd2f13833968.png)
![image](https://user-images.githubusercontent.com/80181538/227726631-689a8639-257a-464e-86f9-0f3461913aa7.png)




The results, both stdin/err and push notification can be selected to be viewed. Push results in table format, then, second logs in raw data
  
![image](https://user-images.githubusercontent.com/80181538/227726640-a9274dc3-9677-4c35-ae6a-660a9362df31.png)
![image](https://user-images.githubusercontent.com/80181538/227726646-02d2aab2-8037-41c7-a665-12ec37f7919d.png)



Like the SQL statements, executed scripts can be retrieved from history, and they are reconciled based on their SHA 512 hash values. Click on the History button to pop up the search screen. Once selected, click on the download button to bring them into the editor
 
![image](https://user-images.githubusercontent.com/80181538/227726655-a4c0ef46-cc1c-4d5f-90fb-d7e42d6f6167.png)



The script requires some decoration so that the engine can interpolate them.

user = '@user@'
password = '@session@'
session = "@session@"
request="@request@"

from sqlThunderRestClientLib import sqlThunderRestClient as c
metadata = [c.ColumnDefinition("Name", "STRING", 100, 0), c.ColumnDefinition("Age", "INTEGER", 0, 0)]
tableDefinition = c.TableDefinition( "", "", "", metadata )
response = c.loopbackScriptDataHeader(user, session, request, tableDefinition)
print("loopbackScriptDataHeader response: ", response )
rowValue = c.RowValue( [c.CellValue("Name", "John Doe"), c.CellValue("Age", 54)])
response = c.loopbackScriptDataDetail(user, session, request, rowValue)
print("loopbackScriptDataDetail response: ", response )
rowValue = c.RowValue( [c.CellValue("Name", "Total"), c.CellValue("Age", 54)])
response = c.loopbackScriptDataFooter(user, session, request, rowValue)
print("loopbackScriptDataFooter response: ", response )

























