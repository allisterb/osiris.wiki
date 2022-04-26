### CLI and Jupyter
1. Create a Python venv e.g `python -m venv osiris` and activate it.
2. Clone the repo and its submodules: `git clone https://github.com/allisterb/osiris --recurse-submodules`.
3. Run the install scripts: `install` on Windows or `./install` on Linux/macOS. This will install all the Python dependencies.
4. Run `osi --help` or `./osi --help` to see the list of osiris CLI commands. 
5. Set the `OSIRIS_GRAPH_SERVER_USER` and `OSIRIS_GRAPH_SERVER_PASS` with the admin user and pass to your TigerGraph server instance.
6. Run `osi graph https://osiris-dev.i.tgcloud.io _ query --file gsql/ddl_graph_GDELT_Events.gsql` to create the *GDELT_Events* graph
````
                                                                                                                                     
(osiris) root@alexander:~/Projects/osiris# osi graph https://osiris-dev.i.tgcloud.io _ query --file gsql/ddl_graph_GDELT_Events.gsql 
               __        __                                                                                                          
.-----.-----.|__|.----.|__|.-----.                                                                                                   
|  _  |__ --||  ||   _||  ||__ --|                                                                                                   
|_____|_____||__||__|  |__||_____|                                                                                                   
                                                                                                                                     
                                                                                                                                     
0.1.0                                                                                                                                
                                                                                                                                     
                                                                                                                                     
11:58:01 AM INFO     Using user tigergraph and password xxxM3 for graph server https://osiris-dev.i.tgcloud.io...                    
            INFO     Using file gsql/ddl_graph_GDELT_Events.gsql as query source.                                                    
            INFO     Executing query on graph ...                                                                                    
11:59:44 AM INFO     Executing query on graph  completed in 103.17 s.                                                                
Dropping all, about 1 minute ...                                                                                                     
Abort all active loading jobs                                                                                                        
Resetting GPE...                                                                                                                     
Successfully reset GPE and GSE                                                                                                       
Stopping GPE GSE                                                                                                                     
Successfully stopped GPE GSE in 0.005 seconds                                                                                        
Clearing graph store...                                                                                                              
Successfully cleared graph store                                                                                                     
Starting GPE GSE RESTPP                                                                                                              
Successfully started GPE GSE RESTPP in 0.072 seconds                                                                                 
Everything is dropped.                                                                                                               
Successfully created vertex types: [Event].                                                                                          
Successfully created vertex types: [Actor].                                                                                          
Successfully created edge types: [Acted].                                                                                            
Successfully created reverse edge types: [Action_Source].                                                                            
Successfully created edge types: [Action_Target].                                                                                    
Successfully created reverse edge types: [Acted_on].                                                                                 
Successfully created vertex types: [Story].                                                                                          
Successfully created edge types: [Mention].                                                                                          
Successfully created reverse edge types: [Mentioned_By].                                                                             
Stopping GPE GSE RESTPP                                                                                                              
Successfully stopped GPE GSE RESTPP in 30.310 seconds                                                                                
Starting GPE GSE RESTPP                                                                                                              
Successfully started GPE GSE RESTPP in 0.072 seconds                                                                                 
````
7. Create a secret for the REST++ API of your graph: `osi graph mytgserverurl mytgdb create-secret mysecret` e.g. `osi graph https://osiris-dev.i.tgcloud.io GDELT_Events create-secret s1`. Set the `OSIRIS_GRAPH_SERVER_SECRET` env var to the secret value.
8. Create a token for the REST++ API of your graph: `osi graph mytgserverurl mytgdb get-token` e.g. `osi graph https://osiris-dev.i.tgcloud.io GDELT_Events create-token` This command looks for the API secret needed in the  `OSIRIS_GRAPH_SERVER_SECRET` env var. Set the `OSIRIS_GRAPH_SERVER_TOKEN` env var to the token value.
9. Once your GSQL and REST++ auth env variables are set you can do `osi graph mytgserver mytgdb ping` to check connectivity to your graph server e.g. `osi graph https://osiris-dev.i.tgcloud.io GDELT_Events ping`.
10. Create the data load jobs for your graph `osi graph https://osiris-dev.i.tgcloud.io _ query --file gsql/ddl_jobs_GDELT_Events.gsql`.
11. Do a test data load using sample data e.g. `osi graph https://osiris-dev.i.tgcloud.io GDELT_Events load file actions_data file1 sample_data\actions_sample.csv`. Small osiris datasets as CSV files will be available on the osiris GitHub [releases](https://github.com/allisterb/osiris/releases) page.
12. To load data from the osiris datasets on Google BigQuery you'll need to have a [Google Cloud](https://cloud.google.com/) project and a service account and credentials to access BigQuery data. See the [Google docs](https://cloud.google.com/bigquery/docs/bigquery-storage-python-pandas) on how to create credentials to access BigQuery datasets and tables. You should set the `GOOGLE_APPLICATION_CREDENTIALS` env var to the location of your Google Cloud project credentials. With you credentials set you can say:
`osi graph https://osiris-dev.i.tgcloud.io GDELT_Events load bigquery actors_data file1 --table osiris-347701.gdelt_snapshots.events_actors_20200400_ --bs 100000 --maxrows 300000` To load 300000 *Actor* vertices using the `actors_data` job.
10. To start Jupyter server with the osiris notebooks you can say `jupyter notebook notebooks` in the osiris project root.