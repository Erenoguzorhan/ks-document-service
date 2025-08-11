# EVENT API GUIDE

## BFF SERVICE

The BFF service is a microservice that acts as a bridge between the client and backend services. It provides a unified API for the client to interact with multiple backend services, simplifying the communication process and improving performance.

## Architectural Design Credit and Contact Information

The architectural design of this microservice is credited to.  
For inquiries, feedback, or further information regarding the architecture, please direct your communication to:

**Email**:

We encourage open communication and welcome any questions or discussions related to the architectural aspects of this microservice.

## Documentation Scope

Welcome to the official documentation for the BFF Service Event Listeners. This guide details the Kafka-based event listeners responsible for reacting to ElasticSearch index events. It describes listener responsibilities, the topics they subscribe to, and expected payloads.

**Intended Audience**  
This documentation is intended for developers, architects, and system administrators involved in the design, implementation, and maintenance of the BFF Service. It assumes familiarity with microservices architecture, the Kafka messaging system, and ElasticSearch.

**Overview**  
Each ElasticSearch index operation (create, update, delete) emits a corresponding event to Kafka. These events are consumed by listeners responsible for executing aggregate functions to ensure index- and system-level consistency.

## Kafka Event Listeners

  
  
  

### Kafka Event Listener: weeklySummary-created

**Event Topic**: `elastic-index-weeklySummary-created`

When a `weeklySummary` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `weeklySummaryViewAggregateData` function to enrich and store the final document in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: weeklySummary-updated

**Event Topic**: `elastic-index-weeklySummary-updated`

When a `weeklySummary` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `weeklySummaryViewAggregateData` function to update the enriched document in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: weeklySummary-deleted

**Event Topic**: `elastic-index-weeklySummary-deleted`

When a `weeklySummary` is deleted in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `weeklySummaryViewAggregateData` function to handle removal or cleanup in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```


### Kafka Event Listener: userLanguagePreference-created

**Event Topic**: `elastic-index-userLanguagePreference-created`

When a `userLanguagePreference` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `userLanguageReWeeklySummaryView` function to update dependent documents in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: userLanguagePreference-updated

**Event Topic**: `elastic-index-userLanguagePreference-updated`

When a `userLanguagePreference` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `userLanguageReWeeklySummaryView` function to re-enrich dependent data in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: userLanguagePreference-deleted

**Event Topic**: `elastic-index-userLanguagePreference-deleted`

When a `userLanguagePreference` is deleted from the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `userLanguageReWeeklySummaryView` function to handle dependent data cleanup or updates.

**Expected Payload**:
```json
{
  "id": "String"
}
```



  
  

### Kafka Event Listener: user-created

**Event Topic**: `elastic-index-user-created`

When a `user` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `adminUserListWithStatsViewAggregateData` function to enrich and store the final document in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: user-updated

**Event Topic**: `elastic-index-user-updated`

When a `user` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `adminUserListWithStatsViewAggregateData` function to update the enriched document in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: user-deleted

**Event Topic**: `elastic-index-user-deleted`

When a `user` is deleted in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `adminUserListWithStatsViewAggregateData` function to handle removal or cleanup in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```


### Kafka Event Listener: userLanguagePreference-created

**Event Topic**: `elastic-index-userLanguagePreference-created`

When a `userLanguagePreference` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `userLanguageReAdminUserListWithStatsView` function to update dependent documents in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: userLanguagePreference-updated

**Event Topic**: `elastic-index-userLanguagePreference-updated`

When a `userLanguagePreference` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `userLanguageReAdminUserListWithStatsView` function to re-enrich dependent data in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: userLanguagePreference-deleted

**Event Topic**: `elastic-index-userLanguagePreference-deleted`

When a `userLanguagePreference` is deleted from the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `userLanguageReAdminUserListWithStatsView` function to handle dependent data cleanup or updates.

**Expected Payload**:
```json
{
  "id": "String"
}
```


### Kafka Event Listener: goal-created

**Event Topic**: `elastic-index-goal-created`

When a `goal` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `goalsReAdminUserListWithStatsView` function to update dependent documents in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: goal-updated

**Event Topic**: `elastic-index-goal-updated`

When a `goal` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `goalsReAdminUserListWithStatsView` function to re-enrich dependent data in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: goal-deleted

**Event Topic**: `elastic-index-goal-deleted`

When a `goal` is deleted from the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `goalsReAdminUserListWithStatsView` function to handle dependent data cleanup or updates.

**Expected Payload**:
```json
{
  "id": "String"
}
```


### Kafka Event Listener: reminder-created

**Event Topic**: `elastic-index-reminder-created`

When a `reminder` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `remindersReAdminUserListWithStatsView` function to update dependent documents in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: reminder-updated

**Event Topic**: `elastic-index-reminder-updated`

When a `reminder` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `remindersReAdminUserListWithStatsView` function to re-enrich dependent data in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: reminder-deleted

**Event Topic**: `elastic-index-reminder-deleted`

When a `reminder` is deleted from the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `remindersReAdminUserListWithStatsView` function to handle dependent data cleanup or updates.

**Expected Payload**:
```json
{
  "id": "String"
}
```


### Kafka Event Listener: userRateLimit-created

**Event Topic**: `elastic-index-userRateLimit-created`

When a `userRateLimit` is created in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `rateLimitReAdminUserListWithStatsView` function to update dependent documents in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: userRateLimit-updated

**Event Topic**: `elastic-index-userRateLimit-updated`

When a `userRateLimit` is updated in the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `rateLimitReAdminUserListWithStatsView` function to re-enrich dependent data in the related index.

**Expected Payload**:
```json
{
  "id": "String"
}
```

### Kafka Event Listener: userRateLimit-deleted

**Event Topic**: `elastic-index-userRateLimit-deleted`

When a `userRateLimit` is deleted from the ElasticSearch index, this listener is triggered. It parses the event payload, extracts the entity ID, and invokes the `rateLimitReAdminUserListWithStatsView` function to handle dependent data cleanup or updates.

**Expected Payload**:
```json
{
  "id": "String"
}
```



  
  


