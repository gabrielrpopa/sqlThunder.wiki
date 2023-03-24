Welcome to the sqlThunder wiki!


SQL Thunder QUICK start.


Landing area
 
![image](https://user-images.githubusercontent.com/80181538/227527853-a0743adc-b59a-4eb2-9203-9a9d88c22206.png)

Login page 
 

![image](https://user-images.githubusercontent.com/80181538/227527872-ea4c9b4d-8f30-405c-aaf6-d7305722c114.png)





Main page, after login
 
![image](https://user-images.githubusercontent.com/80181538/227527902-8c4894a6-6c2e-440b-addf-32eb3ae5b97f.png)

User Management. Simple add/remove users
 
![image](https://user-images.githubusercontent.com/80181538/227527911-a1bb3c40-c38f-4e28-8e9d-f2430dc546ae.png)


Click on User Management to add/approve/delete user. Add job titles and departments
 
![image](https://user-images.githubusercontent.com/80181538/227527935-3c4eb33f-37ec-456f-9cb9-07664cc25d6b.png)


Internal Settings. Variables used throughout the application. Also, a simple firewall to reduce security exposure.
 
![image](https://user-images.githubusercontent.com/80181538/227527949-bedbbdb0-6636-47f8-a7ca-ac5af7be8a5b.png)


Internal File Storage and Data Exchanges. A user can share files with other users (internal users via Internal File Storage), or with external users via Data Exchange, when 2 or more Sql Thunder instances can collaborate and exchange information.
 
![image](https://user-images.githubusercontent.com/80181538/227527999-60ab2fc9-69f2-4d81-b86b-cdb66355d0b2.png)

Data Exchange can be setup here. Two Sql Thunder instances can collaborate, for instance two different teams in the same company, can exchange files, one team representing up-stream data provider for the second one
 

![image](https://user-images.githubusercontent.com/80181538/227528021-526e0cd7-3a17-4c52-986e-ece0ed753292.png)





Internal File Storage, where we can store personal files or exchange them with another user from same Sql Thunder instance
 

![image](https://user-images.githubusercontent.com/80181538/227528044-d7c57a54-bb7c-42ae-ab65-e045e2cd799d.png)






Cluster Management. We can add multiple Sql Thunder instances in a cluster so we can execute statements or scripts in a cluster and compound them.
 
![image](https://user-images.githubusercontent.com/80181538/227528081-2899fc64-28c2-41ba-b012-02a6edfca473.png)

Add, remove cluster nodes to either be used as GATE (an entry point from user interface), or as SHARD ( execution node )
 

![image](https://user-images.githubusercontent.com/80181538/227528106-244e3681-1ab5-4af5-a5a1-c7962b7a3285.png)






Elasticsearch Management (second tile, First menu option). By default Sql Thunder has the settings for a local installed Elasticsearch (localhost on port 9200), but you can remove it and add a new one
 
![image](https://user-images.githubusercontent.com/80181538/227528137-b6e1b510-79e2-4b8d-8ab3-3f2b647fca20.png)






Elastic Query Management, Save, store and manage SQL statements for later use

 
![image](https://user-images.githubusercontent.com/80181538/227528159-8d1fd915-a193-458f-91ae-e674469d974f.png)













Elasticsearch queries, Index Management, Adhoc queries, Adhoc Compound queries, Repo queries, Saved Snapshots and Imports. 
NOTE: The UI displays in both JSON format and table format any output. 

Below, Index management tab is shown
  
![image](https://user-images.githubusercontent.com/80181538/227528199-7984f1ce-cbb4-4b04-8057-8b649ec51ae4.png)
![image](https://user-images.githubusercontent.com/80181538/227528217-273ec53b-6c72-4990-a083-0c306ccc9a6a.png)

Adhoc queries (both in JSON and TABLE format). We can also export data to any connected RDBMS database, Elasticsearch or Mongodb, we can even store in memory the result set, later on querying it with SQL
  
![image](https://user-images.githubusercontent.com/80181538/227528240-bc4e74ef-5472-44bc-aea1-5de914a5b95d.png)
![image](https://user-images.githubusercontent.com/80181538/227528281-72bfb5a9-c06b-4129-ba13-1e36d0a6eaba.png)

Example of exporting Elasticsearch to Postgres database
 
![image](https://user-images.githubusercontent.com/80181538/227528310-596c4b6b-004a-4188-9cee-8a304a63727c.png)



Elasticsearch Adhoc compounded queries. Yes, you can query multiple clusters and multiple indexes, compound them with plain SQL
 
![image](https://user-images.githubusercontent.com/80181538/227528353-fbaca846-f996-4564-b8a3-547170dc7947.png)


Repo query. We can use parameterized queries, initially stored in the repository. 
We can also store the result in memory, so we can later query in plain SQL,  export the result to any RDBMS database connected database or another elastic or Mongodb.
![image](https://user-images.githubusercontent.com/80181538/227528387-dde78f60-486c-4761-b52d-8f37c9e9e8cf.png)


Import data from CSV into Elasticsearch
 
![image](https://user-images.githubusercontent.com/80181538/227528409-dc5c9573-8fd1-4a6b-848c-5196de5e45db.png)

Mongo DB and RDBMS screen related functionality is similar to Elasticsearch. We can add new clusters in management screen, then we can query, import export  store in mem for query data in SQL.







						SCRIPTING


For both adhoc and repo you can run a script on multiple nodes, in parallel. We can demo adhoc, but repo works in the same way.  First set-up environment for the script, then add the script code and run

  
![image](https://user-images.githubusercontent.com/80181538/227528488-60b3d4d9-f629-4ce6-a8ad-8fa46b072c80.png)

![image](https://user-images.githubusercontent.com/80181538/227528507-d9487d9d-5e87-4d90-886e-212c81650557.png)




The results, both stdin/err and push notification can be selected to be viewed. Push results in table format, then, second logs in raw data
  
![image](https://user-images.githubusercontent.com/80181538/227528528-2cbaf1df-6477-4f2b-84f1-e8a480b17eab.png)
![image](https://user-images.githubusercontent.com/80181538/227528541-5f14bad6-5cab-4460-b0b0-32f1ef127efd.png)

Like the sql statements, executed scripts can be retrieved from history, they are reconciled based on their SHA 512 hash values. Click on History button to pop up search screen. Once selected, click on download button to bring them into the editor
 
![image](https://user-images.githubusercontent.com/80181538/227528562-dc9c8e79-de3f-4686-bd4b-41dfbdfc01bf.png)


The script, requires some decoration so that the engine can interpolate them.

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

























