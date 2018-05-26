# Document Db Data Access

## Introduction
Document Db Data Access is a library which provides data store strategy for accessing document db. It provides common implementation to support any types of documents. Library also implements best practices to work with document db.

## Architecture
Document Db Deployment Manager has two components.
* Common Library for document db data access.
* Test Project

## Common Library
Document Db Manager has common library that communicates with document db. It provides functionality to
* Support different types of documents
* Supports setting TTL for documents
* ETAG usage while working with documents
* Provides data store strategy for 
* Querying Documents
* Creating/Insert/Upsert Documents
* Work with Stored Procedures
* Issue Document Db Queries

The Library uses Common Interface _IDocument_ which has common properties for document. Below is the interface definition

The components of library are as shown below:

**Document Db Context**
The recommendation is to use one Document Client per App Domain with appropriate settings of preferred locations and consistency Level. To support this, library provides document db context. It is recommended to register the context as singleton in appropriate dependency containers. Below are the methods in Document Db Context.

| Method                                                                                       | Description   |
| -------------------------------------------------------------------------------------------- |:-------------:|
| Task InitializeAsync(DocumentDbConfig documentDbConfig, bool disasterRecoverySupported)      | Initializes Document cient using config. Disaster Recovery Supported is used to indicate whether multiple regions are configured for document db account. |
| CloudTableClient GetCloudTableClient()                                                       | Gets the document client. Throws error if initialization is done.|
| CloudTable GetTable()                                                                        | Gets the document client. Throws error if initialization is done.|

During _InitializeAsync_, below are the configurations used by default
1. Direct TCP Connection Protocol
2. Session as default Consistency Level in client
3. Retry Options as specified in Document Db Config
4. Opens the client to avoid delay in first operation

## Document Db Config
Specifies the configuration to initialize document client. Following are properties.

| Property                                                                                       | Description   |
| --------------------------------------------------------------------------------------------   |:-------------:|
| MediaRequestTimeOutInSeconds                                                                   | Specifies Media Request Time out for document client |
| RequestTimeoutInSeconds                                                                        | Specifies request timeout |
| MaxConnectionLimit                                                                             | Specifies maximum number of concurrent connections allowed for the target service endpoint in the Azure Cosmos Db database service. |
| ConnectionString                                                                               | Specifies Connection String |
| RetryCountOnThrottling                                                                         | Specifies Retry Count if a request is throttled |
| RetryIntervalInSeconds                                                                         | Specifies Retry Interval if a request is throttled |
| Database                                                                                       | Specifies database |
| TableName                                                                                      | Specifies the table name|

## Data Store Strategy
Library provides IDataStoreStrategy and DocumentDbDataStoreStrategyBase implementation to support any types of documents. DocumentDbDataStoreStrategy provides implementation to support any documents of type IDocument. It automatically generates Id and updates Created By, Created Date and Modified By for tracking purposes. It also promotes certain document properties like _ts as Last Modified Date once retrieved from document db. Data Store Strategy supports both Partitioned and Non-Partitioned collections. Query to document db depends on type of request. Below are the request options provided.

| Method                                                                                       | Description   |
| -------------------------------------------------------------------------------------------- |:-------------:|
| Task<int> InsertTableEntityAsync(T tableEntity)                                              | Initializes Document cient using config. Disaster Recovery Supported is used to indicate whether multiple regions are configured for document db account. |
| Task InsertTableEntitiesBatchAsync(List<T> tableEntities)                                    | Gets the document client. Throws error if initialization is done.|
| Task<IEnumerable<T>> GetTableEntitiesByPartitionKeyAsync(string partitionKey)                | Gets the document client. Throws error if initialization is done.|
| Task<IEnumerable<T>> GetTableEntitiesRangeInPartitionAsync(string partitionKey, string rowKey)| Gets the document client. Throws error if initialization is done.|
| Task<T> GetTableEntityAsync(string partitionKey, string rowKey)                              | Gets the document client. Throws error if initialization is done.|
| Task<IEnumerable<T>> GetTableEntityAsyncByRowKey(string rowKey)                              | Gets the document client. Throws error if initialization is done.|
| Task RetrieveAndReplaceTableEntityAsync(string partitionKey, string rowKey, T updatedEntity) | Gets the document client. Throws error if initialization is done.|
| Task<int> InsertOrReplaceTableEntityAsync(T updatedEntity)                                   | Gets the document client. Throws error if initialization is done.|
| Task<IEnumerable<T>> GetTableEntitiesByQueryAsync(TableQuery<T> tableQuery)                  | Gets the document client. Throws error if initialization is done.|
| Task<IEnumerable<T>> GetAllTableEntitiesAsync()                                              | Gets the document client. Throws error if initialization is done.|
| Task<int> DeleteTableEntityAsync(string rowKey, string partitionKey)                         | Gets the document client. Throws error if initialization is done.|
| Task<bool> DeleteTableAsync()                                                                | Gets the document client. Throws error if initialization is done.| 

## Consistency Level
Library Provides Specifying Consistency Level at
* Client Level: Using Document Db Config
* Request Level: With help of ConsistencyLevel property in Document Db Options

## Test Project
Test Project has reference implementation of using library. The project
Provides approach of defining custom document entities. Test Entity is defined that inherits from IDocument
* Creates document context using config
* Invokes Create/Update/Retrieve Operations from document db
* Reference implementation to retrieve page of documents using cross partition query
