# EVENT GUIDE
## ks-admin-service

Provides admin-only endpoints for registration policy, invitation workflow, user rate limits, platform compliance auditing, and user management triggers. Excludes direct access to business data or user PII.

## Architectural Design Credit and Contact Information

The architectural design of this microservice is credited to . For inquiries, feedback, or further information regarding the architecture, please direct your communication to:

Email: 

We encourage open communication and welcome any questions or discussions related to the architectural aspects of this microservice.

# Documentation Scope

Welcome to the official documentation for the `Admin` Service Event descriptions. This guide is dedicated to detailing how to subscribe to and listen for state changes within the `Admin` Service, offering an exclusive focus on event subscription mechanisms.

**Intended Audience**

This documentation is aimed at developers and integrators looking to monitor `Admin` Service state changes. It is especially relevant for those wishing to implement or enhance business logic based on interactions with `Admin` objects.

**Overview**

This section provides detailed instructions on monitoring service events, covering payload structures and demonstrating typical use cases through examples.

# Authentication and Authorization

Access to the `Admin` service's events is facilitated through the project's Kafka server, which is not accessible to the public. Subscription to a Kafka topic requires being on the same network and possessing valid Kafka user credentials.  This document presupposes that readers have existing access to the Kafka server.

Additionally, the service offers a public subscription option via REST for real-time data management in frontend applications, secured through REST API authentication and authorization mechanisms. To subscribe to service events via the REST API, please consult the Realtime REST API Guide.

# Database Events

Database events are triggered at the database layer, automatically and atomically, in response to any modifications at the data level. These events serve to notify subscribers about the creation, update, or deletion of objects within the database, distinct from any overarching business logic. 

Listening to database events is particularly beneficial for those focused on tracking changes at the database level. A typical use case for subscribing to database events is to replicate the data store of one service within another service's scope, ensuring data consistency and syncronization across services.

For example, while a business operation such as "approve membership" might generate a high-level business event like `membership-approved`, the underlying database changes could involve multiple state updates to different entities. These might be published as separate events, such as `dbevent-member-updated` and `dbevent-user-updated`, reflecting the granular changes at the database level.

Such detailed eventing provides a robust foundation for building responsive, data-driven applications, enabling fine-grained observability and reaction to the dynamics of the data landscape. It also facilitates the architectural pattern of event sourcing, where state changes are captured as a sequence of events, allowing for high-fidelity data replication and history replay for analytical or auditing purposes.

## DbEvent registrationPolicy-created

**Event topic**: `ks-admin-service-dbevent-registrationpolicy-created`

This event is triggered upon the creation of a `registrationPolicy` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent registrationPolicy-updated

**Event topic**: `ks-admin-service-dbevent-registrationpolicy-updated`

Activation of this event follows the update of a `registrationPolicy` data object. The payload contains the updated information under the `registrationPolicy` attribute, along with the original data prior to update, labeled as `old_registrationPolicy`.

**Event payload**: 
```json
{
old_registrationPolicy:{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
registrationPolicy:{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent registrationPolicy-deleted

**Event topic**: `ks-admin-service-dbevent-registrationpolicy-deleted`

This event announces the deletion of a `registrationPolicy` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date","isActive":false}
```  
## DbEvent invitation-created

**Event topic**: `ks-admin-service-dbevent-invitation-created`

This event is triggered upon the creation of a `invitation` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent invitation-updated

**Event topic**: `ks-admin-service-dbevent-invitation-updated`

Activation of this event follows the update of a `invitation` data object. The payload contains the updated information under the `invitation` attribute, along with the original data prior to update, labeled as `old_invitation`.

**Event payload**: 
```json
{
old_invitation:{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
invitation:{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent invitation-deleted

**Event topic**: `ks-admin-service-dbevent-invitation-deleted`

This event announces the deletion of a `invitation` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":false,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent userRateLimit-created

**Event topic**: `ks-admin-service-dbevent-userratelimit-created`

This event is triggered upon the creation of a `userRateLimit` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent userRateLimit-updated

**Event topic**: `ks-admin-service-dbevent-userratelimit-updated`

Activation of this event follows the update of a `userRateLimit` data object. The payload contains the updated information under the `userRateLimit` attribute, along with the original data prior to update, labeled as `old_userRateLimit`.

**Event payload**: 
```json
{
old_userRateLimit:{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
userRateLimit:{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent userRateLimit-deleted

**Event topic**: `ks-admin-service-dbevent-userratelimit-deleted`

This event announces the deletion of a `userRateLimit` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":false,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent complianceAudit-created

**Event topic**: `ks-admin-service-dbevent-complianceaudit-created`

This event is triggered upon the creation of a `complianceAudit` data object in the database. The event payload encompasses the newly created data, encapsulated within the root of the paylod.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  
## DbEvent complianceAudit-updated

**Event topic**: `ks-admin-service-dbevent-complianceaudit-updated`

Activation of this event follows the update of a `complianceAudit` data object. The payload contains the updated information under the `complianceAudit` attribute, along with the original data prior to update, labeled as `old_complianceAudit`.

**Event payload**: 
```json
{
old_complianceAudit:{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
complianceAudit:{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"},
}
``` 
## DbEvent complianceAudit-deleted

**Event topic**: `ks-admin-service-dbevent-complianceaudit-deleted`

This event announces the deletion of a `complianceAudit` data object, covering both hard deletions (permanent removal) and soft deletions (where the `isActive` attribute is set to false). Regardless of the deletion type, the event payload will present the data as it was immediately before deletion, highlighting an `isActive` status of false for soft deletions.

**Event payload**: 
```json
{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":false,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  


# ElasticSearch Index Events

Within the `Admin` service, most data objects are mirrored in ElasticSearch indices, ensuring these indices remain syncronized with their database counterparts through creation, updates, and deletions. These indices serve dual purposes: they act as a data source for external services and furnish aggregated data tailored to enhance frontend user experiences. Consequently, an ElasticSearch index might encapsulate data in its original form or aggregate additional information from other data objects. 

These aggregations can include both one-to-one and one-to-many relationships not only with database objects within the same service but also across different services. This capability allows developers to access comprehensive, aggregated data efficiently. By subscribing to ElasticSearch index events, developers are notified when an index is updated and can directly obtain the aggregated entity within the event payload, bypassing the need for separate ElasticSearch queries.

It's noteworthy that some services may augment another service's index by appending to the entity’s `extends` object. In such scenarios, an `*-extended` event will contain only the newly added data. Should you require the complete dataset, you would need to retrieve the full ElasticSearch index entity using the provided ID.

This approach to indexing and event handling facilitates a modular, interconnected architecture where services can seamlessly integrate and react to changes, enriching the overall data ecosystem and enabling more dynamic, responsive applications.



## Index Event registrationpolicy-created

**Event topic**: `elastic-index-ks_registrationpolicy-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event registrationpolicy-updated

**Event topic**: `elastic-index-ks_registrationpolicy-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event registrationpolicy-deleted

**Event topic**: `elastic-index-ks_registrationpolicy-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","mode":"Enum","mode_":"String","setByUserId":"ID","updatedAtPolicy":"Date","note":"String","recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event registrationpolicy-extended

**Event topic**: `elastic-index-ks_registrationpolicy-extended`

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

## Route Event registrationpolicy-created

**Event topic** : `ks-admin-service-registrationpolicy-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"create","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-updated

**Event topic** : `ks-admin-service-registrationpolicy-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"update","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-deleted

**Event topic** : `ks-admin-service-registrationpolicy-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"delete","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":false}}
```  
## Route Event invitation-created

**Event topic** : `ks-admin-service-invitation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"create","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-updated

**Event topic** : `ks-admin-service-invitation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"update","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-deleted

**Event topic** : `ks-admin-service-invitation-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"delete","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":false}}
```  
## Route Event userratelimit-created

**Event topic** : `ks-admin-service-userratelimit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"create","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-updated

**Event topic** : `ks-admin-service-userratelimit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"update","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-deleted

**Event topic** : `ks-admin-service-userratelimit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"delete","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":false}}
```  
## Route Event complianceaudit-created

**Event topic** : `ks-admin-service-complianceaudit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"create","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-updated

**Event topic** : `ks-admin-service-complianceaudit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"update","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-deleted

**Event topic** : `ks-admin-service-complianceaudit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"delete","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":false}}
```  



## Index Event invitation-created

**Event topic**: `elastic-index-ks_invitation-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event invitation-updated

**Event topic**: `elastic-index-ks_invitation-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event invitation-deleted

**Event topic**: `elastic-index-ks_invitation-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","inviteCode":"String","email":"String","invitedByUserId":"ID","claimedByUserId":"ID","createdAtInvite":"Date","expiresAt":"Date","status":"Enum","status_":"String","usedAt":"Date","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event invitation-extended

**Event topic**: `elastic-index-ks_invitation-extended`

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

## Route Event registrationpolicy-created

**Event topic** : `ks-admin-service-registrationpolicy-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"create","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-updated

**Event topic** : `ks-admin-service-registrationpolicy-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"update","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-deleted

**Event topic** : `ks-admin-service-registrationpolicy-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"delete","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":false}}
```  
## Route Event invitation-created

**Event topic** : `ks-admin-service-invitation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"create","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-updated

**Event topic** : `ks-admin-service-invitation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"update","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-deleted

**Event topic** : `ks-admin-service-invitation-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"delete","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":false}}
```  
## Route Event userratelimit-created

**Event topic** : `ks-admin-service-userratelimit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"create","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-updated

**Event topic** : `ks-admin-service-userratelimit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"update","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-deleted

**Event topic** : `ks-admin-service-userratelimit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"delete","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":false}}
```  
## Route Event complianceaudit-created

**Event topic** : `ks-admin-service-complianceaudit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"create","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-updated

**Event topic** : `ks-admin-service-complianceaudit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"update","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-deleted

**Event topic** : `ks-admin-service-complianceaudit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"delete","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":false}}
```  



## Index Event userratelimit-created

**Event topic**: `elastic-index-ks_userratelimit-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event userratelimit-updated

**Event topic**: `elastic-index-ks_userratelimit-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event userratelimit-deleted

**Event topic**: `elastic-index-ks_userratelimit-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","userId":"ID","rateLimitPerMinute":"Integer","rateLimitPerHour":"Integer","rateLimitPerDay":"Integer","enforceCustomRateLimits":"Boolean","lastModifiedByUserId":"ID","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event userratelimit-extended

**Event topic**: `elastic-index-ks_userratelimit-extended`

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

## Route Event registrationpolicy-created

**Event topic** : `ks-admin-service-registrationpolicy-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"create","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-updated

**Event topic** : `ks-admin-service-registrationpolicy-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"update","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-deleted

**Event topic** : `ks-admin-service-registrationpolicy-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"delete","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":false}}
```  
## Route Event invitation-created

**Event topic** : `ks-admin-service-invitation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"create","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-updated

**Event topic** : `ks-admin-service-invitation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"update","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-deleted

**Event topic** : `ks-admin-service-invitation-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"delete","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":false}}
```  
## Route Event userratelimit-created

**Event topic** : `ks-admin-service-userratelimit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"create","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-updated

**Event topic** : `ks-admin-service-userratelimit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"update","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-deleted

**Event topic** : `ks-admin-service-userratelimit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"delete","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":false}}
```  
## Route Event complianceaudit-created

**Event topic** : `ks-admin-service-complianceaudit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"create","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-updated

**Event topic** : `ks-admin-service-complianceaudit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"update","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-deleted

**Event topic** : `ks-admin-service-complianceaudit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"delete","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":false}}
```  



## Index Event complianceaudit-created

**Event topic**: `elastic-index-ks_complianceaudit-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event complianceaudit-updated

**Event topic**: `elastic-index-ks_complianceaudit-created`

**Event payload**:
```json
{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event complianceaudit-deleted

**Event topic**: `elastic-index-ks_complianceaudit-deleted`

**Event payload**:
```json
{"id":"ID","_owner":"ID","auditType":"Enum","auditType_":"String","actorUserId":"ID","targetService":"String","status":"Enum","status_":"String","findings":"Object","note":"String","isActive":true,"recordVersion":"Integer","createdAt":"Date","updatedAt":"Date"}
```  

## Index Event complianceaudit-extended

**Event topic**: `elastic-index-ks_complianceaudit-extended`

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

## Route Event registrationpolicy-created

**Event topic** : `ks-admin-service-registrationpolicy-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"create","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-updated

**Event topic** : `ks-admin-service-registrationpolicy-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"update","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":true}}
```  
## Route Event registrationpolicy-deleted

**Event topic** : `ks-admin-service-registrationpolicy-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `registrationPolicy` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`registrationPolicy`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"registrationPolicy","action":"delete","appVersion":"Version","rowCount":1,"registrationPolicy":{"id":"ID","isActive":false}}
```  
## Route Event invitation-created

**Event topic** : `ks-admin-service-invitation-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"create","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-updated

**Event topic** : `ks-admin-service-invitation-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"update","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":true}}
```  
## Route Event invitation-deleted

**Event topic** : `ks-admin-service-invitation-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `invitation` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`invitation`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"invitation","action":"delete","appVersion":"Version","rowCount":1,"invitation":{"id":"ID","isActive":false}}
```  
## Route Event userratelimit-created

**Event topic** : `ks-admin-service-userratelimit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"create","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-updated

**Event topic** : `ks-admin-service-userratelimit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"update","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":true}}
```  
## Route Event userratelimit-deleted

**Event topic** : `ks-admin-service-userratelimit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `userRateLimit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`userRateLimit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"userRateLimit","action":"delete","appVersion":"Version","rowCount":1,"userRateLimit":{"id":"ID","isActive":false}}
```  
## Route Event complianceaudit-created

**Event topic** : `ks-admin-service-complianceaudit-created`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"create","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-updated

**Event topic** : `ks-admin-service-complianceaudit-updated`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"update","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":true}}
```  
## Route Event complianceaudit-deleted

**Event topic** : `ks-admin-service-complianceaudit-deleted`

**Event payload**:

The event payload, mirroring the REST API response, is structured as an encapsulated JSON. It includes metadata related to the API as well as the `complianceAudit` data object itself. 

The following JSON included in the payload illustrates the fullest representation of the **`complianceAudit`** object. Note, however, that certain properties might be excluded in accordance with the object's inherent logic.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"complianceAudit","action":"delete","appVersion":"Version","rowCount":1,"complianceAudit":{"id":"ID","isActive":false}}
```  




# Copyright
All sources, documents and other digital materials are copyright of .

# About Us
For more information please visit our website: .

.
.
