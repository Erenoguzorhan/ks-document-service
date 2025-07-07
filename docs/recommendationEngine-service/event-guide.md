# EVENT GUIDE
## ks-recommendationengine-service

Generates and delivers personalized product recommendations for customers using browsing/purchase history, provides APIs to retrieve recommendations, allows admin to control/refine recommendation rules and audit changes.

## Architectural Design Credit and Contact Information

The architectural design of this microservice is credited to . For inquiries, feedback, or further information regarding the architecture, please direct your communication to:

Email: 

We encourage open communication and welcome any questions or discussions related to the architectural aspects of this microservice.

# Documentation Scope

Welcome to the official documentation for the `RecommendationEngine` Service Event descriptions. This guide is dedicated to detailing how to subscribe to and listen for state changes within the `RecommendationEngine` Service, offering an exclusive focus on event subscription mechanisms.

**Intended Audience**

This documentation is aimed at developers and integrators looking to monitor `RecommendationEngine` Service state changes. It is especially relevant for those wishing to implement or enhance business logic based on interactions with `RecommendationEngine` objects.

**Overview**

This section provides detailed instructions on monitoring service events, covering payload structures and demonstrating typical use cases through examples.

# Authentication and Authorization

Access to the `RecommendationEngine` service's events is facilitated through the project's Kafka server, which is not accessible to the public. Subscription to a Kafka topic requires being on the same network and possessing valid Kafka user credentials.  This document presupposes that readers have existing access to the Kafka server.

Additionally, the service offers a public subscription option via REST for real-time data management in frontend applications, secured through REST API authentication and authorization mechanisms. To subscribe to service events via the REST API, please consult the Realtime REST API Guide.

# Database Events

Database events are triggered at the database layer, automatically and atomically, in response to any modifications at the data level. These events serve to notify subscribers about the creation, update, or deletion of objects within the database, distinct from any overarching business logic. 

Listening to database events is particularly beneficial for those focused on tracking changes at the database level. A typical use case for subscribing to database events is to replicate the data store of one service within another service's scope, ensuring data consistency and syncronization across services.

For example, while a business operation such as "approve membership" might generate a high-level business event like `membership-approved`, the underlying database changes could involve multiple state updates to different entities. These might be published as separate events, such as `dbevent-member-updated` and `dbevent-user-updated`, reflecting the granular changes at the database level.

Such detailed eventing provides a robust foundation for building responsive, data-driven applications, enabling fine-grained observability and reaction to the dynamics of the data landscape. It also facilitates the architectural pattern of event sourcing, where state changes are captured as a sequence of events, allowing for high-fidelity data replication and history replay for analytical or auditing purposes.

## DbEvent recommendation-created

**Event topic**: `ks-recommendationengine-service-dbevent-recommendation-created`

This event is triggered upon the creation of a `recommendation` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent recommendation-updated

**Event topic**: `ks-recommendationengine-service-dbevent-recommendation-updated`

Activation of this event follows the update of a `recommendation` data object. The payload contains the updated information under the `recommendation` attribute, along with the original data prior to update, labeled as `old_recommendation`.

**Event payload**: 
```json
{
old_recommendation:{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
recommendation:{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent recommendation-deleted

**Event topic**: `ks-recommendationengine-service-dbevent-recommendation-deleted`

This event announces the deletion of a `recommendation` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":false,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent recommendationRule-created

**Event topic**: `ks-recommendationengine-service-dbevent-recommendationrule-created`

This event is triggered upon the creation of a `recommendationRule` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent recommendationRule-updated

**Event topic**: `ks-recommendationengine-service-dbevent-recommendationrule-updated`

Activation of this event follows the update of a `recommendationRule` data object. The payload contains the updated information under the `recommendationRule` attribute, along with the original data prior to update, labeled as `old_recommendationRule`.

**Event payload**: 
```json
{
old_recommendationRule:{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
recommendationRule:{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent recommendationRule-deleted

**Event topic**: `ks-recommendationengine-service-dbevent-recommendationrule-deleted`

This event announces the deletion of a `recommendationRule` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":false,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent recommendationAuditLog-created

**Event topic**: `ks-recommendationengine-service-dbevent-recommendationauditlog-created`

This event is triggered upon the creation of a `recommendationAuditLog` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent recommendationAuditLog-updated

**Event topic**: `ks-recommendationengine-service-dbevent-recommendationauditlog-updated`

Activation of this event follows the update of a `recommendationAuditLog` data object. The payload contains the updated information under the `recommendationAuditLog` attribute, along with the original data prior to update, labeled as `old_recommendationAuditLog`.

**Event payload**: 
```json
{
old_recommendationAuditLog:{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
recommendationAuditLog:{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent recommendationAuditLog-deleted

**Event topic**: `ks-recommendationengine-service-dbevent-recommendationauditlog-deleted`

This event announces the deletion of a `recommendationAuditLog` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date","isActive":false}
```  


# ElasticSearch Index Events

Within the `RecommendationEngine` service, most data objects are mirrored in ElasticSearch indices, ensuring these indices remain syncronized with their database counterparts through creation, updates, and deletions. These indices serve dual purposes: they act as a data source for external services and furnish aggregated data tailored to enhance frontend user experiences. Consequently, an ElasticSearch index might encapsulate data in its original form or aggregate additional information from other data objects. 

These aggregations can include both one-to-one and one-to-many relationships not only with database objects within the same service but also across different services. This capability allows developers to access comprehensive, aggregated data efficiently. By subscribing to ElasticSearch index events, developers are notified when an index is updated and can directly obtain the aggregated entity within the event payload, bypassing the need for separate ElasticSearch queries.

It's noteworthy that some services may augment another service's index by appending to the entity’s `extends` object. In such scenarios, an `*-extended` event will contain only the newly added data. Should you require the complete dataset, you would need to retrieve the full ElasticSearch index entity using the provided ID.

This approach to indexing and event handling facilitates a modular, interconnected architecture where services can seamlessly integrate and react to changes, enriching the overall data ecosystem and enabling more dynamic, responsive applications.



## Index Event recommendation-created

**Event topic**: `elastic-index-ks_recommendation-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendation-updated

**Event topic**: `elastic-index-ks_recommendation-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendation-deleted

**Event topic**: `elastic-index-ks_recommendation-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","userId":"ID","recommendedProductIds":"ID","ruleId":"ID","scores":"Object","generatedAt":"Date","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendation-extended

**Event topic**: `elastic-index-ks_recommendation-extended`

**Event payload**:
```js
{
  id: id,
  extends: {
    [extendName]: "Object",
    [extendName + "_count"]: "Number",
  },
}
``` 

# Route Events

Route events are emitted following the successful execution of a route. While most routes perform CRUD (Create, Read, Update, Delete) operations on data objects, resulting in route events that closely resemble database events, there are distinctions worth noting. A single route execution might trigger multiple CRUD actions and ElasticSearch indexing operations. However, for those primarily concerned with the overarching business logic and its outcomes, listening to the consolidated route event, published once at the conclusion of the route's execution, is more pertinent.

Moreover, routes often deliver aggregated data beyond the primary database object, catering to specific client needs. For instance, creating a data object via a route might not only return the entity's data but also route-specific metrics, such as the executing user's permissions related to the entity. Alternatively, a route might automatically generate default child entities following the creation of a parent object. Consequently, the route event encapsulates a unified dataset encompassing both the parent and its children, in contrast to individual events triggered for each entity created. Therefore, subscribing to route events can offer a richer, more contextually relevant set of information aligned with business logic.

The payload of a route event mirrors the REST response JSON of the route, providing a direct and comprehensive reflection of the data and metadata communicated to the client. This ensures that subscribers to route events receive a payload that encapsulates both the primary data involved and any additional information deemed significant at the business level, facilitating a deeper understanding and integration of the service's functional outcomes.

## Route Event recommendation-created

**Event topic** : `ks-recommendationengine-service-recommendation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendation","action":"create","appVersion":"Version","rowCount":1,"recommendation":{"id":"ID","isActive":true}}
```  
## Route Event recommendation-updated

**Event topic** : `ks-recommendationengine-service-recommendation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendation","action":"update","appVersion":"Version","rowCount":1,"recommendation":{"id":"ID","isActive":true}}
```  
## Route Event recommendationrule-created

**Event topic** : `ks-recommendationengine-service-recommendationrule-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationRule` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationRule`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationRule","action":"create","appVersion":"Version","rowCount":1,"recommendationRule":{"id":"ID","isActive":true}}
```  
## Route Event recommendationrule-updated

**Event topic** : `ks-recommendationengine-service-recommendationrule-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationRule` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationRule`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationRule","action":"update","appVersion":"Version","rowCount":1,"recommendationRule":{"id":"ID","isActive":true}}
```  
## Route Event auditlogentry-created

**Event topic** : `ks-recommendationengine-service-auditlogentry-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationAuditLog` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationAuditLog`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationAuditLog","action":"create","appVersion":"Version","rowCount":1,"recommendationAuditLog":{"id":"ID","isActive":true}}
```  



## Index Event recommendationrule-created

**Event topic**: `elastic-index-ks_recommendationrule-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendationrule-updated

**Event topic**: `elastic-index-ks_recommendationrule-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendationrule-deleted

**Event topic**: `elastic-index-ks_recommendationrule-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","name":"String","type":"Enum","type_":"String","parameters":"Object","enabled":"Boolean","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendationrule-extended

**Event topic**: `elastic-index-ks_recommendationrule-extended`

**Event payload**:
```js
{
  id: id,
  extends: {
    [extendName]: "Object",
    [extendName + "_count"]: "Number",
  },
}
``` 

# Route Events

Route events are emitted following the successful execution of a route. While most routes perform CRUD (Create, Read, Update, Delete) operations on data objects, resulting in route events that closely resemble database events, there are distinctions worth noting. A single route execution might trigger multiple CRUD actions and ElasticSearch indexing operations. However, for those primarily concerned with the overarching business logic and its outcomes, listening to the consolidated route event, published once at the conclusion of the route's execution, is more pertinent.

Moreover, routes often deliver aggregated data beyond the primary database object, catering to specific client needs. For instance, creating a data object via a route might not only return the entity's data but also route-specific metrics, such as the executing user's permissions related to the entity. Alternatively, a route might automatically generate default child entities following the creation of a parent object. Consequently, the route event encapsulates a unified dataset encompassing both the parent and its children, in contrast to individual events triggered for each entity created. Therefore, subscribing to route events can offer a richer, more contextually relevant set of information aligned with business logic.

The payload of a route event mirrors the REST response JSON of the route, providing a direct and comprehensive reflection of the data and metadata communicated to the client. This ensures that subscribers to route events receive a payload that encapsulates both the primary data involved and any additional information deemed significant at the business level, facilitating a deeper understanding and integration of the service's functional outcomes.

## Route Event recommendation-created

**Event topic** : `ks-recommendationengine-service-recommendation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendation","action":"create","appVersion":"Version","rowCount":1,"recommendation":{"id":"ID","isActive":true}}
```  
## Route Event recommendation-updated

**Event topic** : `ks-recommendationengine-service-recommendation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendation","action":"update","appVersion":"Version","rowCount":1,"recommendation":{"id":"ID","isActive":true}}
```  
## Route Event recommendationrule-created

**Event topic** : `ks-recommendationengine-service-recommendationrule-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationRule` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationRule`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationRule","action":"create","appVersion":"Version","rowCount":1,"recommendationRule":{"id":"ID","isActive":true}}
```  
## Route Event recommendationrule-updated

**Event topic** : `ks-recommendationengine-service-recommendationrule-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationRule` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationRule`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationRule","action":"update","appVersion":"Version","rowCount":1,"recommendationRule":{"id":"ID","isActive":true}}
```  
## Route Event auditlogentry-created

**Event topic** : `ks-recommendationengine-service-auditlogentry-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationAuditLog` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationAuditLog`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationAuditLog","action":"create","appVersion":"Version","rowCount":1,"recommendationAuditLog":{"id":"ID","isActive":true}}
```  



## Index Event recommendationauditlog-created

**Event topic**: `elastic-index-ks_recommendationauditlog-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendationauditlog-updated

**Event topic**: `elastic-index-ks_recommendationauditlog-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendationauditlog-deleted

**Event topic**: `elastic-index-ks_recommendationauditlog-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","ruleId":"ID","action":"Enum","action_":"String","actedByUserId":"ID","oldValue":"Object","newValue":"Object","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event recommendationauditlog-extended

**Event topic**: `elastic-index-ks_recommendationauditlog-extended`

**Event payload**:
```js
{
  id: id,
  extends: {
    [extendName]: "Object",
    [extendName + "_count"]: "Number",
  },
}
``` 

# Route Events

Route events are emitted following the successful execution of a route. While most routes perform CRUD (Create, Read, Update, Delete) operations on data objects, resulting in route events that closely resemble database events, there are distinctions worth noting. A single route execution might trigger multiple CRUD actions and ElasticSearch indexing operations. However, for those primarily concerned with the overarching business logic and its outcomes, listening to the consolidated route event, published once at the conclusion of the route's execution, is more pertinent.

Moreover, routes often deliver aggregated data beyond the primary database object, catering to specific client needs. For instance, creating a data object via a route might not only return the entity's data but also route-specific metrics, such as the executing user's permissions related to the entity. Alternatively, a route might automatically generate default child entities following the creation of a parent object. Consequently, the route event encapsulates a unified dataset encompassing both the parent and its children, in contrast to individual events triggered for each entity created. Therefore, subscribing to route events can offer a richer, more contextually relevant set of information aligned with business logic.

The payload of a route event mirrors the REST response JSON of the route, providing a direct and comprehensive reflection of the data and metadata communicated to the client. This ensures that subscribers to route events receive a payload that encapsulates both the primary data involved and any additional information deemed significant at the business level, facilitating a deeper understanding and integration of the service's functional outcomes.

## Route Event recommendation-created

**Event topic** : `ks-recommendationengine-service-recommendation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendation","action":"create","appVersion":"Version","rowCount":1,"recommendation":{"id":"ID","isActive":true}}
```  
## Route Event recommendation-updated

**Event topic** : `ks-recommendationengine-service-recommendation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendation","action":"update","appVersion":"Version","rowCount":1,"recommendation":{"id":"ID","isActive":true}}
```  
## Route Event recommendationrule-created

**Event topic** : `ks-recommendationengine-service-recommendationrule-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationRule` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationRule`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationRule","action":"create","appVersion":"Version","rowCount":1,"recommendationRule":{"id":"ID","isActive":true}}
```  
## Route Event recommendationrule-updated

**Event topic** : `ks-recommendationengine-service-recommendationrule-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationRule` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationRule`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationRule","action":"update","appVersion":"Version","rowCount":1,"recommendationRule":{"id":"ID","isActive":true}}
```  
## Route Event auditlogentry-created

**Event topic** : `ks-recommendationengine-service-auditlogentry-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `recommendationAuditLog` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`recommendationAuditLog`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"recommendationAuditLog","action":"create","appVersion":"Version","rowCount":1,"recommendationAuditLog":{"id":"ID","isActive":true}}
```  




# Copyright
All sources, documents and other digital materials are copyright of .

# About Us
For more information please visit our website: .

.
.
