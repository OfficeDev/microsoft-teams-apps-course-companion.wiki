## Assumptions

The estimate below assumes:
- Tenant with 1000 daily active students.
- Tenant with 100 daily active educators.

## SKU recommendations
The recommended SKU for a production environment is:

 - App Service: Standard (S1)
 - Azure SQL Database: Standard (S3)

## [](/wiki/Cost-estimate#estimated-load)Estimated load

**Data storage**: up to 1 TB storage.

**SQL data operations (monthly)**:
- Transactions to add/update new resource
	- 1 user adds/updates 3 resources per day = 90 resources per month = 90 write calls to storage
	- Total number of write calls for Resources table = 100 users * 90 resources = 9000 transactions.

- Transactions to add/update new learning module
	- 1 user adds/updates 2 learning modules per day = 60 learning modules per month = 60 write calls to storage
	- Total number of write calls for LearningModule table = 100 users * 60 learning modules = 6000 transactions.

- Transactions to read resources
	- 1 user accesses 5 resources per day = 150 resources per month = 150 read calls to storage
	- Total number of read calls for Resources table = 1000 users * 150 resources = 150,000 transactions

- Transactions to read learning modules
	- 1 user accesses 3 learning modules per day = 90 learning modules per month = 90 read calls to storage
	- Total number of read calls for LearningModule table = 1000 users * 90 learning modules = 90,000 transactions

- Transactions to delete resources
	- 1 user deletes 1 resource per day = 30 resources per month = 30 delete calls to storage
	- Total number of write calls for Resource table = 100 users * 30 resources = 3000 transactions

- Transactions to delete learning module
	- 1 user deletes 1 learning module per day = 30 learning modules per month = 30 delete calls to storage
	- Total number of write calls for LearningModule table = 100 users * 30 learning modules = 3000 transactions

- Transactions to read user's filter settings
	- 1 user views filter list 10 times per day = 300 times per month = 300 read calls to storage
	- Total number of read calls for UserSettings table = 1000 users * 300 = 300,000 transactions

- Transactions to add/update user's filter settings
	- 1 user adds/updates 2 filter settings per day = 60 times per month = 60 write calls to storage
	- Total number of write calls for UserSettings table = 1000 users * 60 = 60,000 transactions

- Total estimated read calls: 540,000
- Total estimated write calls: 81,000
- Total transactions: 621,000

## Estimated cost
**IMPORTANT:**  This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the  [Pricing](https://azure.microsoft.com/en-us/pricing/)  on 21 December 2020, for the West US 2 region.

Use the  [Azure Pricing Calculator](https://azure.com/e/<TODO>)  to model different service tiers and usage patterns.

|**Resource**|**Tier**|**Load**|**Monthly price**|
|--------------------------|-----------------|-------------------------|--------------------------------------
|Bot Channels Registration|F0|N/A|Free|
|App Service Plan|S1 |744 hours|$74.40|
|Application Insights (Bot)|||(free up to 5 GB)|
|Azure SQL Database|Single Database, DTU Purchase Model, Standard Tier, S3: 100 DTUs, 250 GB included storage per DB, 1 Database(s) x 744 Hours, 5 GB Retention||$150
|Storage account (Blob)| Standard_LRS| 2000GB data, 100,000 Write, 100,000 List and Create & 100,000 Read operations| $36.80 + $0.50 + $0.50 +$0.04 +$0.01 = $37.84 |
|Bing Search|S1 |250 TPS, $7 per 25,000 transactions|$7|
|Total|||**$269.24**|