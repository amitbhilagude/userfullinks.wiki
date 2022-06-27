1. Azure Data Factory(ADF) -> Data Pipeline in AWS
   1. Cost
       1. Cost is decided based on Data Unit Activity costs.
   2. Main componenets
       1. Linked Service
            1. Linked services are much like connection strings, which define the connection information needed for Data Factory to connect to external resources
       2. Data Set
            1. the dataset represents the structure of the data within the linked data stores, and the linked service defines the connection to the data source
       3. Pipeline
            1. A data factory can have one or more pipelines. A pipeline is a logical grouping of activities that together perform a task. For example, a pipeline could contain a set of activities that ingest and clean log data, and then kick off a mapping data flow to analyze the log data. The pipeline allows you to manage the activities as a set instead of each one individually. You deploy and schedule the pipeline instead of the activities independently.
         
            2. The activities in a pipeline define actions to perform on your data. For example, you may use a copy activity to copy data from SQL Server to an Azure Blob Storage. Then, use a data flow activity or a Databricks Notebook activity to process and transform data from the blob storage to an Azure Synapse Analytics pool on top of which business intelligence reporting solutions are built.
      4. Integration Runtime
            1. Computing infrastructure to ingest data from the source. It is the bridge between source data and linked service.
            2. Type
                1. Azure
                    1. This is used for the public network. E.g. Connect to the Azure DB
                2. Self-Hosted
                    1. This is created and used for private network. e.g. Connect to the on-Prem SQL DB. When we create Self-hosted run time. It will provide you installer which needs to be installed on Sql server. Any linked service uses this Integration runtime can be connected to on-prem SQL server.
                3. SSIS
                    1. Run Sql Server Integration Services(SSRS) package into Data factory. It has configuration to create new IR and point to the SSIS sever in Azure.
   3. Scenerio
       1. Here is a sample scenario. To copy data from Blob storage to a SQL Database, you create two linked services: Azure Storage and Azure SQL Database. Then, create two datasets: Azure Blob dataset (which refers to the Azure Storage linked service) and Azure SQL Table dataset (which refers to the Azure SQL Database linked service). The Azure Storage and Azure SQL Database linked services contain connection strings that Data Factory uses at runtime to connect to your Azure Storage and Azure SQL Database, respectively. The Azure Blob dataset specifies the blob container and blob folder that contains the input blobs in your Blob storage. The Azure SQL Table dataset specifies the SQL table in your SQL Database to which the data is to be copied.
3. Data Factory UI
    1. Datafactory UI gets opened using Author and Monitor Options. Left navigation has below options.
        1. DataFactory:
            1. Shortcuts to create pipeline
                 1. Create Pipline Shortcut to create it from scratch
                 2. Create pipeline from template: Use of predefined templates
                 3. Copy Data: Wizard based UI to configure copy data
                 4. Configure SSIS integration
                 5. Integration with GIT Repository for CI-CD
        2. Author
            1. Pipeline: Create new pipeline
            2. DataSet: Create new Data Set. It is data structure. It will point to the Data source or reference it.
            3. Dataflow: Dataflow is used for transformation logic. 
            4. Connections: Create linked Service
            5. Triggers: Create trigger
        3. Monitor
            1. Dashboard: Overview of Pipeline Status
            2. Pipeline Runs: Overview of last run
            3. Trigger run: Pipeline executation run automatically
            4. Integration runtime: List of integration runtime is available. By default it has one Azure type integration runtime.
            5. Alert and Metrics: Monitor pipeline proactively.
3. Pipeline
    1. Pipeline will be created by selecting different activities. E.g. Lookup activity is used to get datasources.
    2. Lookup Activity 
        1. Configure DataSet
        2. Dataset will have linkedService and Integration Runtime configuration
        3. Linkedservice will have connectionstring and query which require to run.
    3. Copy Data vs Copy Activity
        1. Copy data is a tool that gives wizard-based approach. Copy activity is an activity. Both have similar functionality. The tool will have steps
 and configuration. Activity will have properties.
    4. Filter Activity
        1. Used to filter data.
    5. Pipeline and Data Set Parameters
        1. Used to pass dynamic parameters in the pipeline or Dataset to create reusable components .e.g. Create parameter for Source and target storage.
    6. ForEach Activity
        1. Used for creating multiple sub-pipeline to run activities in parallel. Clicking on ForEach should be able to see sub pipeline and validate it.
    7. Web Activity
        1. Used for calling Rest API endpoints
    8. Delete Activity
        1. Delete files from source
3. Scenario : Migrate On-Prem to Data Server
    1. Use of Data Studio tool: This tool is similar to SQL Server Management Studio(SSMS) to connect and database and run query however Data Studio is cross-platform.
    2. Sql Server Migration Assistance: This tool is used to run to the Source database and find out any compatibility and Feature support issue with Azure SQL database. Also, It will support the migration.
    3. Second Option is use of Azure Data Factory.
       1. Create lookup activity, Create dataset and Linked service with query to fetch data.
4. Integration with Databaricks
     1. All the transformation will be done into Databricks by hosting notebook and taking input parameter dynamically from Pipeline
     2. Databricks activity into ADF pipeline is used to connect to data bricks using access token and pass all required parameters.
5. Dataflow
     1. Dataflow is used for Data transformation. You can select the source and sink and do the transformation in data flow at the UI layer. It also has an expression builder and data flow script to manage the transformation.
6. Creating Azure Data factory Programmatically
     1. Supported Languages: C#, Python, Rest API, Powershell, and ARM Templates
7. Real-Time data ingestion
      1. Receive data from clients and process them will be done using Event Hubs.
      2. Stream analytics can be used to processed data from Eventhub and create an output job of Power BI. Advantage of stream analytics is it has a connector with Power Bi and it will create a dataset in PowerBI and auto-refresh it.
      3. Power BI uses this dataset and will have auto refresh when data set changes,
      4. Note: Azure Data Factory is not used for real-time processing.
8. Security
      1. ADF encrypts data at rest using Microsoft managed key. There is also an option to use the customer-managed key which is maintained by the Customer. It requires key vaults, Active directory principal, Key vault policy implementation to allow the Data factory to decrypt and encrypt data using that key. This option will get when you create Azure Data Factory in Advanced Tab.
      2. To copy data from Source to the Sink securely Private Endpoints are used.
           1. Go to Integration runtime in ADF and enable Virtual Private Network so that this available within Vnet only.
           2. To allow Source and Target to create Private Endpoints. Go to ADF settings and select manage private endpoint. Create a new endpoint for the source e.g. enters the storage account name. The new private endpoint will be created and will send it for approval. Need to go to the storage account and approve the endpoint to create a connection.
      3. Security Baseline document https://docs.microsoft.com/en-us/azure/data-factory/security-baseline
9. Roles and Contribution
      1. Admin
      2. Data Factory Contributor.
      3. You have the option to create custom roles as well e.g. Reader.
10. ADF Github integration
       1. https://docs.microsoft.com/en-us/azure/data-factory/source-control
11. Monitoring
       1. ADF Monitor option to see pipeline run as well each activity run and detailed log.
       2. Azure Monitor with help of log analytics and ADF Log analytics solution from Market place.
12. Pricing
      1. Cost is divided into multiple parts.
      2. Cost for Integration runtime
          1. Azure IR: Pricing is calculated based on Activity run, Data integration unit hours and pipeline runs 
          2. Azure IR with Vnet: Activity run, Data Movement unit hours, and pipeline runs 
          3. Self-hosted: Activity run, Data Movement unit hours, and pipeline runs
      3. Cost for Dataflow in Cores
      4. Entity Units
           1. Cost for all operations in data factory.
           2. The most important thing to be aware of is Entity Unit Activity costs. This is the main charge applied to each individual activity in a pipeline and is rounded up to the nearest minute. It is then multiplied by the number of Data Unit Instances that are executing the task - the default value is four. This means that each individual activity in a pipeline will be charged for at least four minutes. 
For most pipelines, this won't matter. Running five activities will still cost a minimum of $0.08. However, if you run hundreds of activities within a loop - e.g. running a query against every database - then it can really add up. Our early POCs ended up being much more expensive than we originally planned as a couple of tasks were costing us more than $10 for each execution.
13. Custom Activity is created using json file and will be hosted in Azure Batch.
14. ADF name should be globally unique.
15. Scenarios
    1. Copy Blob to Blob
        1. Simple scenarios where you will have to create linked service for source blob and sink blob.
        2. Two Datasets will have these linked services associated.
        3. Copy Activity used tool to copy data
     2. Copy on-prem SQL to Blob
         1. In this scenario you will have to create self-hosted integration runtime.
         2. It will provide you installer which needs to be installed on SQL Server.
         3. Both linked services need to have this Integration runtime associated. Not sure why do we need this for blob-linked services. I think we can have Azure-hosted runtime here
         4. Copy Activity used tool to copy data.
      3. Copy Bulk Data. Multiple Table scenarios
          1. Get multiple tables and run them into the pipeline will be done using lookup Activity.
          2. Lookup activity will have SQL query to get sys table information and metadata.
          3. Foreach activity will take input as a parameter from lookup and run a pipeline.
          4. Staging activity is used to store temp data. You can use the polybase feature for the same. the second option is the use of an SQL server.
16. Incremental copy data
      1. Option 1: Use of watermark.
          1. Maintain another table with the latest id and modified date.
          2. Every pipeline run will check the watermark table and decide new or modified row
      2. Option 2: Change tracking Technology
          1. Lightweight solution for SQL server.
          2. Get new and last sys change version
      3. Option 3: Last Modified date
          1. ADF scan all tables using the last modified date.
          2. This is expensive as the pipeline still need to scan all tables,
       4. Option 4: Time partitioned folder and filename
           1. Good option for blob storage and file can be stored in  /yyyy/mm/dd/file.csv.
           2. Most performant approach.
17. Data Transformation
      1. DataFlow
         1. Create new Dataflow.
         2. Add source
         3. Use the filter and different transformation steps.
         4. Use sink to copy the transformed result.
      2. Data wrangling
         1. This is similar to the Data flow functionality in Power BI.
         2. It uses power query and similar UI experience as Power BI UI for transformation steps.
      3. Using External Services
         1. HD Insight Spark (To be added)
         2. Databrick Automation
            1. This allows to connect to data brick and run a transformation in the cluster.
            2. Option to add external sources connection
            3. Use Data bricks activity and use this connection and give the input
         3. Hive Transformation (To be added)
18. Control Flow
       1. Decide a flow based on the result.
       2. Each activity has 3 flows. Success, Failure, and Completion.
19. Run SSIS package in azure. (To be added)
20. Lineage
       1. Lineage using Azure Purview which will give the end-to-end map and data flow.
       2. Create an external connection to the Azure purview account.
       3. No additional changes are required. Azure purview will take care of capture pipeline information and date flow
21. Data Redundancy
      1. Microsoft takes care of the failover mechanism and creates ADF in the paired region.
      2. Use Git integration to store all activities, dataset, and pipeline metadata in JSON format. Useful providing them into another environment.
22. Security (Important: To be added)
      1. https://docs.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations
 

   



    