There are lot of architecture styles out there and not single one is silver bullet. Architecture used in this framework is based on simplified domain-driven-development style and REST principles in mind. When looking at relation among entities we usually see that we have "main" entity and codetables around it. If we set our mindset to look at system that way, we can easily skip too many layers and at the same time provide enough abstraction in order to provide way for us to change underlying implementation. Also, crucial part in this architecture style is that we always use objects for communication instead of parameters in method. This allows us to extend functionality without breaking signatures whenever some functionality is used.
At API level there are few components:
* Model
 * Contains our entities and aggregations which are used by services to communicate internally and with outside world. We will se how easily avoid additional models on API level and on DB level. EF and MongoDb provides cool features to support this. Instead of having DB context like when you generate EDMX file, we will connect entities only when we find it suitable. For example, Customer can contain CustomerType entity but not the other way around. It's meaningless to have all customers by customer type mainly because of performance reasons. Imagine building Graph database or REST api with subresources.
 * Model also contains search objects. For example CustomerSearch which includes all filters that we can apply to our query. Search object also contains information regarding sub-resources loading and therefore we can effectively implement "lazy loading" from client side. For example, one service only needs Customer info, but another one also needs CustomerType info. In order not to create 2 endpoints or to return always everything, we will provide client with means of telling us what they need.
 * Insert / Update requests are also here. For example we usually can't update every field. That's why we need separated object that will tell end-user what can be updated instead of always sending same as underlying entity. For example, we can insert customer info, but we don't allow nationalIDNumber to be updated. We will see how T4 can help us here to have more user friendly API in this scenario.
* Interfaces
 * Contains interfaces that components and upper layer use for communication. For example, we can have ICustomerService, ICustomerType service etc. Components are only allowed to communicate through interfaces. This allows us to replace implementation even in realtime
* Services
 * This is heart of our application. It contains state machines, CRUD operations, manipulation communication with tools like EF or MongoDb. We will see why we don't need additional layers.
 * Services also contains mapping files for EF. This allows us to replace mapping file when we need to switch from SQL Server to Oracle.## 
* WebAPI
 * Simple abstraction layer for our services. It doesn't contain anything more than that. Interface contain attributes that explains WebAPI what Http attributes should be used etc.
* WCF, MSMQ Etc
 * Since we have heart of our app in Services part, with T4 we generate these parts same as WebAPI

***

This is how it looks:
![Architecture](https://cdn.infoq.com/statics_s2_20161025-0357u4/resource/articles/T4-Rest-Code-Generation/en/resources/21.jpg)
