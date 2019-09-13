In Fintech industry, it's very common for reporting systems to consume raw data (often snapshotted) from several sources and provide consistent refined data (reports) to other systems and end consumers. Managing dependencies while generating refined data and at the same time guaranteeing data consistency at times becomes quite complex. With in a single enterprise, it's quite common to observe several pointed solutions to address this. Here, is one way to solve that problem in an event driven manner with dependencies explicitly declared. 

## Problem Statement

In finance tech context, highly simplified illustration. 
A reporting system (data warehouse) receives following data from external sources / OLTP systems.
* Accounts data (frequency: daily once, source: external / firmwide system)
* Products data (frequency: daily once, source: external / firmwide system)
* Transactions data ( frequency: 4 times a day, source: OLTP system )
    * The data is custom partitioned in several buckets (say P1, P2.. Px) . The partition criteria is hard and consistent meaning a customer will always be in a particular partition.
*  Positions data ( frequency: 4 times a day, source: OLTP system )
    *  The data is custom partitioned in several buckets  (say P1, P2.. Px). Note that a customer's 


Following are the rules to process each of the data set.
*  Accounts (dimension) data doesn't have dependencies with any other data set.
    *  But you can't process the data out of order. i.e.,  5-Jun data has to be processed successfully before 6-Jun data.
*  Products  (dimension) data doesn't have dependencies with other data set.
    *  In order processing criteria applies
*  Transaction (fact) data processing has dependency on processed Accounts data (today) & Products data (today) along with incoming data transaction data (today). Following dependency criteria applies
    *  In order processing (previous transaction data load should be completed before processing new data set)
    *  To process Transaction data of 6-Jun, Account data of 6 Jun and Products data of 6 Jun should have been processed. It's okay even if Accounts data of 7-Jun is processed.
*  Positions (fact) data has dependency on processed Accounts (today), Products (today) , Transaction data (today) and Positions data (yesterday). Following dependency criteria applies.
    *  In order processing (until previous data is processed for a partition, latest data can't be processed).
    *  To process Positions data of `6-Jun Update 3` data of a partition `P4`, following conditions should be met.
      * Account data should have been processed at least up to `6-Jun`
      * Product data should have been processed at least up to `6-Jun`
      * Transaction data of partition `P4` should have been processed exactly up to `6-Jun Update 3`
      * Positions data of Partition `P4` should have been processed exactly up to `6-Jun Update 2`


## Handling dependencies ? 

Using **DMC**. _**Data Movement controller**_ is an event driven system providing 
  * ability to declare dependencies among events using a builder (plain string is supported hence can also viewed as a very simple DSL)
  * ability to notify when a dependency condition is met.

`DMC` will acts as a central hub around which the entire data pipeline can be build. Being a central system, it can very easily provide sufficient operational visibility and monitoring.

### Data Consistency from Consumption view point
**DMC** alone can't guarantee data-consistency with respect to consumers. The data-sets are processed incrementally and hence newer tuples of some data set could be exposed to the consumers with some other data-sets are still holding older tuples. Data consistency will be guaranteed only at a data-set level by DMC.  You would need a service like `data-readiness` which captures versioning information of each data-sets, marks it to latest once all the datasets are loaded for today. DMC could notify `data-readiness` when such a condition is met but DMC won't do this by itself.  More on this, will follow.

### Event data model
Event typically contains a 
  * name (String)
  * headers (Map) 
     * This typically has details like date, snapshot version etc.,
  * data (character data).
     * This typically has details like absolution location of the data set, identifier, other required context information.
     * DMC system never tries to understand this
     * name and headers are used to express dependency.

### Expectation from the data processing system
	1. An event is published whenever a new data set is received
	2. An event is published whenever a data set processing is completed.
	3. Data processing can be triggered by listening to a web-hook notifications.
 

### Dependency expression
Dependencies can be expressed using `event.name`, `event.headers` and `operators` like equal, lesser_than, greater_than  are available. Advanced options like matchAny and expire events in context of a particular rule are also available.

(All Options can be found here https://github.com/mageshwaranr/dmc/blob/master/dmc-spec/src/main/java/com/thoongatechies/dmc/spec/def/SpecBuilder.java)

Sample dependency expression can be found in the following test case https://github.com/mageshwaranr/dmc/blob/master/dmc-spec/src/test/java/com/thoongatechies/dmc/spec/service/SpecServiceImplTest.java 

(_TODO_: Write more documentation on this)


***

Let's see how we can leverage this for illustration describe above.

Whenever the ingest/collector system receives
*  Accounts data, it posts an event  RAW_ACCOUNT( header:business_day=2018-06-02, header:src_system:firmwide_accounts_sys, data:blob1) and once it's processed one more event ACCOUNT with similar metadata is published.
* Products data, it posts an event  RAW_PRODUCTS( header:business_day=2018-06-02, header:src_system:firmwide_accounts_sys, data:blob2) and post processing PRODUCT event is published.
* Transactions data, it posts an event  RAW_TRANSACTIONS( header:business_day=2018-06-02, header:partition_p4, header:update=3 , data:blob3) and post processing TRANSACTIONS event is published.
* Positions data, it posts an event RAW_POSITIONS( header:business_day=2018-06-02, header:partition_p4, header:update=2, data:blob3)  and post processing POSITIONS event is published.

The Processor would have set following dependency for each of the data set.
* Accounts data processor & Products data processor are simple with only in-order processing dependency.
    * ```
                 event(RAW_ACCOUNTS)
			.set("currentDay").fromHeader("CURRENT_BUSINESS_DATE") // create an alias
		.notify("webhook-URL")```
		
* Transactions data processor dependency can be expressed as following
    * ```
                event(ACCOUNTS)
		.and()
		.event(PRODUCTS)
		.and()
		.event(RAW_TRANSACTIONS)
		.and()
		.is(ACCOUNTS, currentDay).gte(RAW_TRANSACTIONS, currentDay)
		.and()
		.is(PRODUCTS, currentDay).gte(RAW_TRANSACTIONS, currentDay)
		.notify("webhook-URL-transaction-processor")```
		
* Positions data processor dependency can be expressed as following
    * ```
                 event(ACCOUNTS)
		.and()
		.event(PRODUCTS)
		.and()
		.event(TRANSACTIONS)
		.and()
		.event(RAW_POSITIONS)
		.and()
		.is(ACCOUNTS, currentDay).gte(RAW_POSITIONS, currentDay)
		.and()
		.is(PRODUCTS, currentDay).gte(RAW_POSITIONS, currentDay)
		.and()
		.is(TRANSACTIONS, currentDay).eq(RAW_POSITIONS, currentDay)
		.and()
		.groupBy(partition, snaphotVersion)
		.notify("webhook-URL-positions-processor")```
		
		

### Rules Configured Snapshot
![Illustration Rules](https://github.com/mageshwaranr/dmc/blob/master/docs/IllustrationRules.png)

### Event Flow
![System Behavior on Events Flow](https://github.com/mageshwaranr/dmc/blob/master/docs/Event_Illustration.gif)
