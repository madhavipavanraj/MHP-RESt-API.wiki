# MHP-RESt-API wiki!

## I. Architecture:
Copied from

CenturyLink Cloud Services, Managed Hosting Portal.  July 26, 2017  v1.0   Chase Ufkes

 ![](![](C:\Users\AB91552\Desktop\MHP))
 

1. The session is validated against the authorization service and subsequently against SSO. The user’s profile is included in the response allowing the coordinator to build a payload to be sent to the sync service with provider information.
1. Servers coordination service pulls available records for the user and instructs the Sync Service to reconcile Mongo data with associated provider information.
1. Sync service pulls the list of known server records from Mongo.
1. Gets the available records from the various driver applications based on the provider information. It will then compare the data returned against the Mongo data. If changes are required, the Sync service will add / remove records as necessary
 

## II. Design Notes:
### ## **Items to Consider:**
1. Each Provider (CLC, CAM, etc) will have a different Customer/Account DB.  Details for how to obtain the providers associated with a company, and information with how to access each provider will be contained in the Authorization Service.
1. The Authorization service should be able to determine the providers from Vantive.
1. The unique VM identifier will consist of two parts = the provider + the provider's unique Key.  For example, for DCC, S601307VDC3L012 is unique, so for MHP API an identifier such as DCCS601307DC3L012 will be used.
 

## Design Flow details (for getServers):
### ##Service Coordinator <-> Authorization Service Interaction
1. The service coordinator will be receive a token to represent the company to retrieve servers for.:
1. The service coordinator will obtain the companyId associated from the token from the authorization service
1. The service coordinator will also obtain the list of Cloud Providers from the Authorization service.
 

## Service Coordinator <-> Mongo CRUD Microservice Interaction
1. The service coordinator will obtain the list of servers for the company Id from the Mongo CRUD Microservice
1. The service coordinator will trigger the Sync microservice to update the service list.
Note:  The first time this service is run for a companyId, the list of servers from Mongo will be empty, and a complete refresh from Sync will populate Mongo.

 

## Sync <-> Mongo CRUD Microservice  AND Provider Drivers interactions
1. After being triggered to begin an update from Service Coordinator, Sync will first check to see if the Company Lock record is available for that company Id.  If no CompanyLock, Sync will ensure it gets locked..
1. For each Provider:
* 1. Sync will obtain the server list from Mongo
* 1. Sync will obtain the complete server list from the Provider Driver
* 1. Sync will build a change list to Add/Delete/Modify Server records in Mongo.
* 1. Sync will execute the change list.
1. Sync will release the Sync Lock.

## Mongo CRUD Microservice <-> Mongo DB
1. The CRUD Microservice is responsible for all queries directed to Mongo
1. Responsible for managing the Company based Lock
1. Executes the add/delete/change queries required to process the Server Change List.
Note: The contents of the Server Documents in Mongo will always be available to the user, even during a Sync.  Service Coordinator will always be returned the current server list, even in the midst of changes.

# III. Component Decomposition
 

## General team project activities
* Develop a spring boot project that team members can check out and use as their spring boot starting point
* Create a private gitHub repository for our effort
* Add our project to a shared jenkins instance   (if shared not available yet, create private instance)
* Obtain Unmanaged laptops for development effort
## Service coordinator
* Implement getServers REST API endpoint skeleton. 
* Need to create a REST client skeleton.
* Extract token from HTTP Header of incoming request
* Use token to obtain companyId from Authorization Service
* * Initially, stub out this endpoint to be able to develop before Authorization service ready.  Stub takes in the token, and returns a useful companyId for test purposes.
* Use either token or companyId to obtain list cloud providers from Authorization service
* * Again - stubbed out until Authorization Service ready
* Send REST request to the Mongo CRUD Microservice to obtain list of servers
* * Initially stubbed out
* Send REST request to Sync to trigger a Mongo refresh
## Authentication service (Part of Scott's SSO effort)
create REST endpoint for 
getCompanyId (token)
## Authorization service
* create REST skeleton for:
* * getCloudProvider List
## Sync service
1. Implement a triggerSync(Company) REST API skeleton endpoint
1. Implement the REST endpoint that will extract the companyId from the incoming payload and call the Mongo MicroService getCompanyLock;
1. Add business logic to process the return status of trying to get the CompanyLock:
* 1. If Lock not obtained, return with no further activity
* 1. If Lock obtained: spawn off a skeleton sync handling thread for the company passed in.
1. Add business logic to the Sync Handling thread so that for each Provider:
* 1. Obtain the server list from Mongo
* 1. Obtain the complete server list from the Provider Driver
* 1. Build a change list to Add/Delete/Modify Server records in Mongo.
* 1. Send the change list the Mongo MicroService for execution.
1. Sync will release the Sync Lock

## Mongo CRUD Microservice
* Maintain the company Lock record
**  creates or updates lock record
* * returns status of company lock
* Queries/returnist of servers for a given companyId
* Executes CRUD services to Mongo
## Mongo DB
* Create Server schema

## Manage Server drivrs
* Do provider specific work for getServers
 
