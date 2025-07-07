 

# REST API GUIDE 
## ks-ordermanagement-service

Handles end-to-end order processing including creation, tracking, payment (integrated via Stripe), order status workflow, and audit trail. Interfaces with catalog for inventory and exposes secure endpoints for both customer and admin management.

## Architectural Design Credit and Contact Information

The architectural design of this microservice is credited to . 
For inquiries, feedback, or further information regarding the architecture, please direct your communication to:

Email: 

We encourage open communication and welcome any questions or discussions related to the architectural aspects of this microservice.

## Documentation Scope

Welcome to the official documentation for the OrderManagement Service's REST API. This document is designed to provide a comprehensive guide to interfacing with our OrderManagement Service exclusively through RESTful API endpoints.

**Intended Audience**

This documentation is intended for developers and integrators who are looking to interact with the OrderManagement Service via HTTP requests for purposes such as creating, updating, deleting and querying OrderManagement objects.

**Overview**

Within these pages, you will find detailed information on how to effectively utilize the REST API, including authentication methods, request and response formats, endpoint descriptions, and examples of common use cases.

Beyond REST
It's important to note that the OrderManagement Service also supports alternative methods of interaction, such as gRPC and messaging via a Message Broker. These communication methods are beyond the scope of this document. For information regarding these protocols, please refer to their respective documentation.

## Authentication And Authorization

To ensure secure access to the OrderManagement service's protected endpoints, a project-wide access token is required. This token serves as the primary method for authenticating requests to our service. However, it's important to note that access control varies across different routes:

**Protected Routes**: 
Certain routes require specific authorization levels. Access to these routes is contingent upon the possession of a valid access token that meets the route-specific authorization criteria. Unauthorized requests to these routes will be rejected.

**Public Routes**: 
The service also includes routes that are accessible without authentication. These public endpoints are designed for open access and do not require an access token.

### Token Locations
When including your access token in a request, ensure it is placed in one of the following specified locations. The service will sequentially search these locations for the token, utilizing the first one it encounters.

| Location               | Token Name / Param Name      |
| ---------------------- | ---------------------------- |
| Query                  | access_token                 |
| Authorization Header   | Bearer                       |
| Header                 | ks-access-token|
| Cookie                 | ks-access-token|


Please ensure the token is correctly placed in one of these locations, using the appropriate label as indicated. The service prioritizes these locations in the order listed, processing the first token it successfully identifies.


## Api Definitions
This section outlines the API endpoints available within the OrderManagement service. Each endpoint can receive parameters through various methods, meticulously described in the following definitions. It's important to understand the flexibility in how parameters can be included in requests to effectively interact with the OrderManagement service.

This service is configured to listen for HTTP requests on port `3002`, 
serving both the main API interface and default administrative endpoints.

The following routes are available by default:

* **API Test Interface (API Face):** `/`
* **Swagger Documentation:** `/swagger`
* **Postman Collection Download:** `/getPostmanCollection`
* **Health Checks:** `/health` and `/admin/health`
* **Current Session Info:** `/currentuser`
* **Favicon:** `/favicon.ico`

This service is accessible via the following environment-specific URLs:

* **Preview:** `https://orderManagement-api-ks.prw.mindbricks.com`
* **Staging:** `https://orderManagement-api-ks.staging.mindbricks.com`
* **Production:** `https://orderManagement-api-ks.prod.mindbricks.com`


**Parameter Inclusion Methods:**
Parameters can be incorporated into API requests in several ways, each with its designated location. Understanding these methods is crucial for correctly constructing your requests:

**Query Parameters:** Included directly in the URL's query string.

**Path Parameters:** Embedded within the URL's path.

**Body Parameters:** Sent within the JSON body of the request.

**Session Parameters:** Automatically read from the session object. This method is used for parameters that are intrinsic to the user's session, such as userId. When using an API that involves session parameters, you can omit these from your request. The service will automatically bind them to the route, provided that a session is associated with your request.

**Note on Session Parameters:**
Session parameters represent a unique method of parameter inclusion, relying on the context of the user's session. A common example of a session parameter is userId, which the service automatically associates with your request when a session exists. This feature ensures seamless integration of user-specific data without manual input for each request.

By adhering to the specified parameter inclusion methods, you can effectively utilize the OrderManagement service's API endpoints. For detailed information on each endpoint, including required parameters and their accepted locations, refer to the individual API definitions below.

### Common Parameters

The `OrderManagement` service's routes support several common parameters designed to modify and enhance the behavior of API requests. These parameters are not individually listed in the API route definitions to avoid repetition. Instead, refer to this section to understand how to leverage these common behaviors across different routes. Note that all common parameters should be included in the query part of the URL.

### Supported Common Parameters:

- **getJoins (BOOLEAN)**: Controls whether to retrieve associated objects along with the main object. By default, `getJoins` is assumed to be `true`. Set it to `false` if you prefer to receive only the main fields of an object, excluding its associations.

- **excludeCQRS (BOOLEAN)**: Applicable only when `getJoins` is `true`. By default, `excludeCQRS` is set to `false`. Enabling this parameter (`true`) omits non-local associations, which are typically more resource-intensive as they require querying external services like ElasticSearch for additional information. Use this to optimize response times and resource usage.

- **requestId (String)**: Identifies a request to enable tracking through the service's log chain. A random hex string of 32 characters is assigned by default. If you wish to use a custom `requestId`, simply include it in your query parameters.

- **caching (BOOLEAN)**: Determines the use of caching for query routes. By default, caching is enabled (`true`). To ensure the freshest data directly from the database, set this parameter to `false`, bypassing the cache.

- **cacheTTL (Integer)**: Specifies the Time-To-Live (TTL) for query caching, in seconds. This is particularly useful for adjusting the default caching duration (5 minutes) for `get list` queries. Setting a custom `cacheTTL` allows you to fine-tune the cache lifespan to meet your needs.

- **pageNumber (Integer)**: For paginated `get list` routes, this parameter selects which page of results to retrieve. The default is `1`, indicating the first page. To disable pagination and retrieve all results, set `pageNumber` to `0`.

- **pageRowCount (Integer)**: In conjunction with paginated routes, this parameter defines the number of records per page. The default value is `25`. Adjusting `pageRowCount` allows you to control the volume of data returned in a single request.

By utilizing these common parameters, you can tailor the behavior of API requests to suit your specific requirements, ensuring optimal performance and usability of the `OrderManagement` service.


### Error Response

If a request encounters an issue, whether due to a logical fault or a technical problem, the service responds with a standardized JSON error structure. The HTTP status code within this response indicates the nature of the error, utilizing commonly recognized codes for clarity:

- **400 Bad Request**: The request was improperly formatted or contained invalid parameters, preventing the server from processing it.
- **401 Unauthorized**: The request lacked valid authentication credentials or the credentials provided do not grant access to the requested resource.
- **404 Not Found**: The requested resource was not found on the server.
- **500 Internal Server Error**: The server encountered an unexpected condition that prevented it from fulfilling the request.

Each error response is structured to provide meaningful insight into the problem, assisting in diagnosing and resolving issues efficiently.

```js
{
  "result": "ERR",
  "status": 400,
  "message": "errMsg_organizationIdisNotAValidID",
  "errCode": 400,
  "date": "2024-03-19T12:13:54.124Z",
  "detail": "String"
}
``` 

### Object Structure of a Successfull Response

When the `OrderManagement` service processes requests successfully, it wraps the requested resource(s) within a JSON envelope. This envelope not only contains the data but also includes essential metadata, such as configuration details and pagination information, to enrich the response and provide context to the client.

**Key Characteristics of the Response Envelope:**

- **Data Presentation**: Depending on the nature of the request, the service returns either a single data object or an array of objects encapsulated within the JSON envelope.
  - **Creation and Update Routes**: These routes return the unmodified (pure) form of the data object(s), without any associations to other data objects.
  - **Delete Routes**: Even though the data is removed from the database, the last known state of the data object(s) is returned in its pure form.
  - **Get Requests**: A single data object is returned in JSON format.
  - **Get List Requests**: An array of data objects is provided, reflecting a collection of resources.

- **Data Structure and Joins**: The complexity of the data structure in the response can vary based on the route's architectural design and the join options specified in the request. The architecture might inherently limit join operations, or they might be dynamically controlled through query parameters.
  - **Pure Data Forms**: In some cases, the response mirrors the exact structure found in the primary data table, without extensions.
  - **Extended Data Forms**: Alternatively, responses might include data extended through joins with tables within the same service or aggregated from external sources, such as ElasticSearch indices related to other services.
  - **Join Varieties**: The extensions might involve one-to-one joins, resulting in single object associations, or one-to-many joins, leading to an array of objects. In certain instances, the data might even feature nested inclusions from other data objects.

**Design Considerations**: The structure of a route's response data is meticulously crafted during the service's architectural planning. This design ensures that responses adequately reflect the intended data relationships and service logic, providing clients with rich and meaningful information.

**Brief Data**: Certain routes return a condensed version of the object data, intentionally selecting only specific fields deemed useful for that request. In such instances, the route documentation will detail the properties included in the response, guiding developers on what to expect.

### API Response Structure

The API utilizes a standardized JSON envelope to encapsulate responses. This envelope is designed to consistently deliver both the requested data and essential metadata, ensuring that clients can efficiently interpret and utilize the response.

**HTTP Status Codes:**

- **200 OK**: This status code is returned for successful GET, GETLIST, UPDATE, or DELETE operations, indicating that the request has been processed successfully.
- **201 Created**: This status code is specific to CREATE operations, signifying that the requested resource has been successfully created.

**Success Response Format:**

For successful operations, the response includes a `"status": "OK"` property, signaling the successful execution of the request. The structure of a successful response is outlined below:

```json
{
  "status":"OK",
  "statusCode": 200,   
  "elapsedMs":126,
  "ssoTime":120,
  "source": "db",
  "cacheKey": "hexCode",
  "userId": "ID",
  "sessionId": "ID",
  "requestId": "ID",
  "dataName":"products",
  "method":"GET",
  "action":"getList",
  "appVersion":"Version",
  "rowCount":3
  "products":[{},{},{}],
  "paging": {
    "pageNumber":1, 
    "pageRowCount":25, 
    "totalRowCount":3,
    "pageCount":1
  },
  "filters": [],
  "uiPermissions": []
}
```

- **`products`**: In this example, this key contains the actual response content, which may be a single object or an array of objects depending on the operation performed.

**Handling Errors:**

For details on handling error scenarios and understanding the structure of error responses, please refer to the "Error Response" section provided earlier in this documentation. It outlines how error conditions are communicated, including the use of HTTP status codes and standardized JSON structures for error messages.

**Route Validation Layers:**

Route Validations may be executed in 4 different layers. The layer is a kind of time definition in the route life cycle. Note that while conditional check times are defined by layers, the fetch actions are defined by access times.

`layer1`: "The first layer of route life cycle which is just after the request parameters are validated and the request is in controller. Any script, validation or data operation in this layer can access the route parameters only. The beforeInstance data is not ready yet."

`layer2`: "The second layer of route life cycle which is just after beforeInstance data is collected before the main operation of the route and the main operation is not started yet. In this layer the collected supplementary data is accessable with the route parameters."

`layer3`: "The third layer of route life cycle which is just after the main operation of the route is completed. In this layer the main operation result is accessable with the beforeInstance data and route parameters. Note that the afterInstance data is not ready yet."

`layer4`: "The last layer of route life cycle which is just after afterInstance supplementary data is collected. In this layer the afterInstance data is accessable with the main operation result, beforeInstance data and route parameters."

## Resources 
OrderManagement service provides the following resources which are stored in its own database as a data object. Note that a resource for an api access is a data object for the service.

### Order resource

*Resource Definition* : Represents a customer&#39;s placed order, including user link, payment info, order/status audit details, and shipping. Stripe integration active.
*Order Resource Properties* 
| Name | Type | Required | Default | Definition | 
| ---- | ---- | -------- | ------- | ---------- |
| **userId** | ID |  |  | *The customer user ID placing the order.* |
| **cartId** | ID |  |  | *Optional: The shopping cart ID leading to this order for traceability.* |
| **total** | Double |  |  | *Order&#39;s total pre-tax and pre-shipping cost (if separate from amount charged).* |
| **amount** | Double |  |  | *Final amount charged (should equal total unless discounts/fees apply). Used for Stripe payment integration.* |
| **currency** | String |  |  | *Currency used (e.g., &#39;usd&#39;). Required for Stripe.* |
| **paymentStatus** | String |  |  | *Status of the order in Stripe/payment workflow: pending, successful, failed, canceled.* |
| **paymentStatusUpdateDate** | Date |  |  | *When payment status was last updated (per Stripe transaction step).* |
| **orderStatus** | String |  |  | *Order processing status (internal): placed, processed, shipped, completed, canceled.* |
| **orderStatusUpdateDate** | Date |  |  | *Last time the orderStatus changed (for audit/timeline purposes).* |
| **shippingAddress** | Object |  |  | *JSON object for delivery address details.* |
#### Enum Properties
Enum properties are represented as Small Integer values (0-255) in the database. The values are mapped to their corresponding names in the application layer.
##### paymentStatus Enum Property
*Enum Options*
| Name | Value | Index | 
| ---- | ----- | ----- |
| **pending** | `"pending""` | 0 | 
| **successful** | `"successful""` | 1 | 
| **failed** | `"failed""` | 2 | 
| **canceled** | `"canceled""` | 3 | 
##### orderStatus Enum Property
*Enum Options*
| Name | Value | Index | 
| ---- | ----- | ----- |
| **placed** | `"placed""` | 0 | 
| **processed** | `"processed""` | 1 | 
| **shipped** | `"shipped""` | 2 | 
| **completed** | `"completed""` | 3 | 
| **canceled** | `"canceled""` | 4 | 
### OrderItem resource

*Resource Definition* : Line item in an order (single product, variant, and quantity). References order and product.
*OrderItem Resource Properties* 
| Name | Type | Required | Default | Definition | 
| ---- | ---- | -------- | ------- | ---------- |
| **orderId** | ID |  |  | *Parent order for this item.* |
| **productId** | ID |  |  | *Product ordered (links to productCatalog.product).* |
| **size** | String |  |  | *Size of the product ordered.* |
| **color** | String |  |  | *Color ordered.* |
| **quantity** | Integer |  |  | *How many units of the product/variant are in this line item.* |
### OrderStatusHistory resource

*Resource Definition* : Captures each admin-initiated change of an order&#39;s status for audit trail and historical review.
*OrderStatusHistory Resource Properties* 
| Name | Type | Required | Default | Definition | 
| ---- | ---- | -------- | ------- | ---------- |
| **orderId** | ID |  |  | *Order to which this history record belongs.* |
| **changedByUserId** | ID |  |  | *Who performed the status change.* |
| **oldStatus** | String |  |  | *Status before the change.* |
| **newStatus** | String |  |  | *Status after the change.* |
#### Enum Properties
Enum properties are represented as Small Integer values (0-255) in the database. The values are mapped to their corresponding names in the application layer.
##### oldStatus Enum Property
*Enum Options*
| Name | Value | Index | 
| ---- | ----- | ----- |
| **placed** | `"placed""` | 0 | 
| **processed** | `"processed""` | 1 | 
| **shipped** | `"shipped""` | 2 | 
| **completed** | `"completed""` | 3 | 
| **canceled** | `"canceled""` | 4 | 
##### newStatus Enum Property
*Enum Options*
| Name | Value | Index | 
| ---- | ----- | ----- |
| **placed** | `"placed""` | 0 | 
| **processed** | `"processed""` | 1 | 
| **shipped** | `"shipped""` | 2 | 
| **completed** | `"completed""` | 3 | 
| **canceled** | `"canceled""` | 4 | 
### OrderPayment resource

*Resource Definition* : A payment storage object to store the payment life cyle of orders based on order object. It is autocreated based on the source object&#39;s checkout config
*OrderPayment Resource Properties* 
| Name | Type | Required | Default | Definition | 
| ---- | ---- | -------- | ------- | ---------- |
| **ownerId** | ID |  |  | * An ID value to represent owner user who created the order* |
| **orderId** | ID |  |  | *an ID value to represent the orderId which is the ID parameter of the source order object* |
| **paymentId** | String |  |  | *A String value to represent the paymentId which is generated on the Stripe gateway. This id may represent different objects due to the payment gateway and the chosen flow type* |
| **paymentStatus** | String |  |  | *A string value to represent the payment status which belongs to the lifecyle of a Stripe payment.* |
| **statusLiteral** | String |  |  | *A string value to represent the logical payment status which belongs to the application lifecycle itself.* |
| **redirectUrl** | String |  |  | *A string value to represent return page of the frontend to show the result of the payment, this is used when the callback is made to server not the client.* |
### PaymentCustomer resource

*Resource Definition* : A payment storage object to store the customer values of the payment platform
*PaymentCustomer Resource Properties* 
| Name | Type | Required | Default | Definition | 
| ---- | ---- | -------- | ------- | ---------- |
| **userId** | ID |  |  | * An ID value to represent the user who is created as a stripe customer* |
| **customerId** | String |  |  | *A string value to represent the customer id which is generated on the Stripe gateway. This id is used to represent the customer in the Stripe gateway* |
| **platform** | String |  |  | *A String value to represent payment platform which is used to make the payment. It is stripe as default. It will be used to distinguesh the payment gateways in the future.* |
### PaymentMethod resource

*Resource Definition* : A payment storage object to store the payment methods of the platform customers
*PaymentMethod Resource Properties* 
| Name | Type | Required | Default | Definition | 
| ---- | ---- | -------- | ------- | ---------- |
| **paymentMethodId** | String |  |  | *A string value to represent the id of the payment method on the payment platform.* |
| **userId** | ID |  |  | * An ID value to represent the user who owns the payment method* |
| **customerId** | String |  |  | *A string value to represent the customer id which is generated on the payment gateway.* |
| **cardHolderName** | String |  |  | *A string value to represent the name of the card holder. It can be different than the registered customer.* |
| **cardHolderZip** | String |  |  | *A string value to represent the zip code of the card holder. It is used for address verification in specific countries.* |
| **platform** | String |  |  | *A String value to represent payment platform which teh paymentMethod belongs. It is stripe as default. It will be used to distinguesh the payment gateways in the future.* |
| **cardInfo** | Object |  |  | *A Json value to store the card details of the payment method.* |
## Crud Routes
### Route: getOrder
*Route Definition* : Get order details by ID. Customer can view their own, Admin can view any.

*Route Type* : get

*Default access route* : *GET* `/orders/:orderId`

####  Parameters
The getOrder api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderId  | ID  | true | request.params?.orderId |

  

  



To access the api you can use the **REST** controller with the path **GET  /orders/:orderId**
```js
  axios({
    method: 'GET',
    url: `/orders/${orderId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`order`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"order","action":"get","appVersion":"Version","rowCount":1,"order":{"id":"ID","isActive":true}}
```  


  

### Route: createOrder
*Route Definition* : Create a new order and initialize Stripe payment process. Validates stock before creation.

*Route Type* : create

*Default access route* : *POST* `/orders`

####  Parameters
The createOrder api has got 9 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| cartId  | ID  |  | request.body?.cartId |
| total  | Double  |  | request.body?.total |
| amount  | Double  |  | request.body?.amount |
| paymentStatus  | String  |  | request.body?.paymentStatus |
| paymentStatusUpdateDate  | Date  |  | request.body?.paymentStatusUpdateDate |
| orderStatus  | String  |  | request.body?.orderStatus |
| orderStatusUpdateDate  | Date  |  | request.body?.orderStatusUpdateDate |
| shippingAddress  | Object  |  | request.body?.shippingAddress |
| orderItems  |   | false | request.body?.orderItems |

  

  



To access the api you can use the **REST** controller with the path **POST  /orders**
```js
  axios({
    method: 'POST',
    url: '/orders',
    data: {
            cartId:"ID",  
            total:"Double",  
            amount:"Double",  
            paymentStatus:"String",  
            paymentStatusUpdateDate:"Date",  
            orderStatus:"String",  
            orderStatusUpdateDate:"Date",  
            shippingAddress:"Object",  
            orderItems:"null",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`order`** object in the respones. However, some properties may be omitted based on the object's internal logic.


  Given that this create route features shortcuts for creating or updating child objects, the response will also encompass the outcomes of these child operations. It's important to note, though, that this includes only newly created or updated children. For a comprehensive list of all child objects, please utilize a corresponding GET route.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"order","action":"create","appVersion":"Version","rowCount":1,"order":{"id":"ID","isActive":true}}
```  


  

### Route: adminUpdateOrderStatus
*Route Definition* : Admin can update the processing status of an order (orderStatus: processed, shipped, completed, canceled, etc.). Status changes tracked in audit trail.

*Route Type* : update

*Default access route* : *PATCH* `/orders/:id/status`

####  Parameters
The adminUpdateOrderStatus api has got 5 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| paymentStatus  | String  | false | request.body?.paymentStatus |
| paymentStatusUpdateDate  | Date  | false | request.body?.paymentStatusUpdateDate |
| orderStatus  | String  | false | request.body?.orderStatus |
| orderStatusUpdateDate  | Date  | false | request.body?.orderStatusUpdateDate |
| id  | String  | true | request.params?.id |

  

  

To access the route the session should validated across these validations.





```js
/* 
Validation Check: Check if the logged in user has [admin] roles
This validation will be executed on layer1
*/
  if (!this.userHasRole(this.ROLES.admin)) {
  throw (new ForbiddenError("errMsg_userShoudlHave[admin]RoleToAccessRoute"))
};

``` 



To access the api you can use the **REST** controller with the path **PATCH  /orders/:id/status**
```js
  axios({
    method: 'PATCH',
    url: `/orders/${id}/status`,
    data: {
            paymentStatus:"String",  
            paymentStatusUpdateDate:"Date",  
            orderStatus:"String",  
            orderStatusUpdateDate:"Date",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`order`** object in the respones. However, some properties may be omitted based on the object's internal logic.


  Given that this update route features shortcuts for creating or updating child objects, the response will also encompass the outcomes of these child operations. It's important to note, though, that this includes only newly created or updated children. For a comprehensive list of all child objects, please utilize a corresponding GET route.

```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"order","action":"update","appVersion":"Version","rowCount":1,"order":{"id":"ID","isActive":true}}
```  


  

### Route: listOrders
*Route Definition* : List orders by user (customer) or all orders (admin). Filter by order status or payment status allowed.

*Route Type* : getList

*Default access route* : *GET* `/orders`

The listOrders api has got no parameters.    

  

  



To access the api you can use the **REST** controller with the path **GET  /orders**
```js
  axios({
    method: 'GET',
    url: '/orders',
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orders`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orders","action":"getList","appVersion":"Version","rowCount":"\"Number\"","orders":[{"id":"ID","isActive":true},{},{}],"paging":{"pageNumber":"Number","pageRowCount":"NUmber","totalRowCount":"Number","pageCount":"Number"},"filters":[],"uiPermissions":[]}
```  


  

### Route: CheckoutstartOrder


*Route Type* : update

*Default access route* : *PATCH* `/startcheckout/order/:orderId`

####  Parameters
The CheckoutstartOrder api has got 5 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| paymentStatus  | String  | false | request.body?.paymentStatus |
| paymentStatusUpdateDate  | Date  | false | request.body?.paymentStatusUpdateDate |
| orderStatus  | String  | false | request.body?.orderStatus |
| orderStatusUpdateDate  | Date  | false | request.body?.orderStatusUpdateDate |
| orderId  | ID  | true | request.params?.orderId |

  

  



To access the api you can use the **REST** controller with the path **PATCH  /startcheckout/order/:orderId**
```js
  axios({
    method: 'PATCH',
    url: `/startcheckout/order/${orderId}`,
    data: {
            paymentStatus:"String",  
            paymentStatusUpdateDate:"Date",  
            orderStatus:"String",  
            orderStatusUpdateDate:"Date",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`order`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"order","action":"update","appVersion":"Version","rowCount":1,"order":{"id":"ID","isActive":true}}
```  


  

### Route: CheckoutcompleteOrder


*Route Type* : update

*Default access route* : *PATCH* `/completecheckout/order/:orderId`

####  Parameters
The CheckoutcompleteOrder api has got 5 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| paymentStatus  | String  | false | request.body?.paymentStatus |
| paymentStatusUpdateDate  | Date  | false | request.body?.paymentStatusUpdateDate |
| orderStatus  | String  | false | request.body?.orderStatus |
| orderStatusUpdateDate  | Date  | false | request.body?.orderStatusUpdateDate |
| orderId  | ID  | true | request.params?.orderId |

  

  



To access the api you can use the **REST** controller with the path **PATCH  /completecheckout/order/:orderId**
```js
  axios({
    method: 'PATCH',
    url: `/completecheckout/order/${orderId}`,
    data: {
            paymentStatus:"String",  
            paymentStatusUpdateDate:"Date",  
            orderStatus:"String",  
            orderStatusUpdateDate:"Date",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`order`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"order","action":"update","appVersion":"Version","rowCount":1,"order":{"id":"ID","isActive":true}}
```  


  

### Route: CheckoutrefreshOrder


*Route Type* : update

*Default access route* : *PATCH* `/refreshcheckout/order/:orderId`

####  Parameters
The CheckoutrefreshOrder api has got 5 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| paymentStatus  | String  | false | request.body?.paymentStatus |
| paymentStatusUpdateDate  | Date  | false | request.body?.paymentStatusUpdateDate |
| orderStatus  | String  | false | request.body?.orderStatus |
| orderStatusUpdateDate  | Date  | false | request.body?.orderStatusUpdateDate |
| orderId  | ID  | true | request.params?.orderId |

  

  



To access the api you can use the **REST** controller with the path **PATCH  /refreshcheckout/order/:orderId**
```js
  axios({
    method: 'PATCH',
    url: `/refreshcheckout/order/${orderId}`,
    data: {
            paymentStatus:"String",  
            paymentStatusUpdateDate:"Date",  
            orderStatus:"String",  
            orderStatusUpdateDate:"Date",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`order`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"order","action":"update","appVersion":"Version","rowCount":1,"order":{"id":"ID","isActive":true}}
```  


  

### Route: getOrderItem
*Route Definition* : Get details of a single order item (admin only).

*Route Type* : get

*Default access route* : *GET* `/orderitems/:orderItemId`

####  Parameters
The getOrderItem api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderItemId  | ID  | true | request.params?.orderItemId |

  

  



To access the api you can use the **REST** controller with the path **GET  /orderitems/:orderItemId**
```js
  axios({
    method: 'GET',
    url: `/orderitems/${orderItemId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderItem`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderItem","action":"get","appVersion":"Version","rowCount":1,"orderItem":{"id":"ID","isActive":true}}
```  


  

### Route: listOrderItems
*Route Definition* : List all items of an order. Admin only or customer for their own order.

*Route Type* : getList

*Default access route* : *GET* `/orderitems`

The listOrderItems api has got no parameters.    

  

  



To access the api you can use the **REST** controller with the path **GET  /orderitems**
```js
  axios({
    method: 'GET',
    url: '/orderitems',
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderItems`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderItems","action":"getList","appVersion":"Version","rowCount":"\"Number\"","orderItems":[{"id":"ID","isActive":true},{},{}],"paging":{"pageNumber":"Number","pageRowCount":"NUmber","totalRowCount":"Number","pageCount":"Number"},"filters":[],"uiPermissions":[]}
```  


  

### Route: listOrderStatusHistory
*Route Definition* : Admin can list status change history for given order.

*Route Type* : getList

*Default access route* : *GET* `/orderstatushistory`

The listOrderStatusHistory api has got no parameters.    

  

  

To access the route the session should validated across these validations.





```js
/* 
Validation Check: Check if the logged in user has [admin] roles
This validation will be executed on layer1
*/
  if (!this.userHasRole(this.ROLES.admin)) {
  throw (new ForbiddenError("errMsg_userShoudlHave[admin]RoleToAccessRoute"))
};

``` 



To access the api you can use the **REST** controller with the path **GET  /orderstatushistory**
```js
  axios({
    method: 'GET',
    url: '/orderstatushistory',
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderStatusHistories`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderStatusHistories","action":"getList","appVersion":"Version","rowCount":"\"Number\"","orderStatusHistories":[{"id":"ID","isActive":true},{},{}],"paging":{"pageNumber":"Number","pageRowCount":"NUmber","totalRowCount":"Number","pageCount":"Number"},"filters":[],"uiPermissions":[]}
```  


  

### Route: getPayment


*Route Type* : get

*Default access route* : *GET* `/payment/:orderPaymentId`

####  Parameters
The getPayment api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderPaymentId  | ID  | true | request.params?.orderPaymentId |

  

  



To access the api you can use the **REST** controller with the path **GET  /payment/:orderPaymentId**
```js
  axios({
    method: 'GET',
    url: `/payment/${orderPaymentId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayment`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayment","action":"get","appVersion":"Version","rowCount":1,"orderPayment":{"id":"ID","isActive":true}}
```  


  

### Route: getPaymentByOrderId


*Route Type* : get

*Default access route* : *GET* `/paymentbyorderid/:orderPaymentId`

####  Parameters
The getPaymentByOrderId api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderPaymentId  | ID  | true | request.params?.orderPaymentId |

  

  



To access the api you can use the **REST** controller with the path **GET  /paymentbyorderid/:orderPaymentId**
```js
  axios({
    method: 'GET',
    url: `/paymentbyorderid/${orderPaymentId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayment`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayment","action":"get","appVersion":"Version","rowCount":1,"orderPayment":{"id":"ID","isActive":true}}
```  


  

### Route: getPaymentByPaymentId


*Route Type* : get

*Default access route* : *GET* `/paymentbypaymentid/:orderPaymentId`

####  Parameters
The getPaymentByPaymentId api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderPaymentId  | ID  | true | request.params?.orderPaymentId |

  

  



To access the api you can use the **REST** controller with the path **GET  /paymentbypaymentid/:orderPaymentId**
```js
  axios({
    method: 'GET',
    url: `/paymentbypaymentid/${orderPaymentId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayment`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayment","action":"get","appVersion":"Version","rowCount":1,"orderPayment":{"id":"ID","isActive":true}}
```  


  

### Route: createPayment


*Route Type* : create

*Default access route* : *POST* `/payment`

####  Parameters
The createPayment api has got 5 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderId  | ID  |  | request.body?.orderId |
| paymentId  | String  |  | request.body?.paymentId |
| paymentStatus  | String  |  | request.body?.paymentStatus |
| statusLiteral  | String  |  | request.body?.statusLiteral |
| redirectUrl  | String  |  | request.body?.redirectUrl |

  

  



To access the api you can use the **REST** controller with the path **POST  /payment**
```js
  axios({
    method: 'POST',
    url: '/payment',
    data: {
            orderId:"ID",  
            paymentId:"String",  
            paymentStatus:"String",  
            statusLiteral:"String",  
            redirectUrl:"String",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayment`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayment","action":"create","appVersion":"Version","rowCount":1,"orderPayment":{"id":"ID","isActive":true}}
```  


  

### Route: updatePayment


*Route Type* : update

*Default access route* : *PATCH* `/payment/:orderPaymentId`

####  Parameters
The updatePayment api has got 5 parameters  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| paymentId  | String  | false | request.body?.paymentId |
| paymentStatus  | String  | false | request.body?.paymentStatus |
| statusLiteral  | String  | false | request.body?.statusLiteral |
| redirectUrl  | String  | false | request.body?.redirectUrl |
| orderPaymentId  | ID  | true | request.params?.orderPaymentId |

  

  



To access the api you can use the **REST** controller with the path **PATCH  /payment/:orderPaymentId**
```js
  axios({
    method: 'PATCH',
    url: `/payment/${orderPaymentId}`,
    data: {
            paymentId:"String",  
            paymentStatus:"String",  
            statusLiteral:"String",  
            redirectUrl:"String",  
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayment`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayment","action":"update","appVersion":"Version","rowCount":1,"orderPayment":{"id":"ID","isActive":true}}
```  


  

### Route: listPayments


*Route Type* : getList

*Default access route* : *GET* `/payments`

The listPayments api has got no parameters.    

  

  



To access the api you can use the **REST** controller with the path **GET  /payments**
```js
  axios({
    method: 'GET',
    url: '/payments',
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayments`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayments","action":"getList","appVersion":"Version","rowCount":"\"Number\"","orderPayments":[{"id":"ID","isActive":true},{},{}],"paging":{"pageNumber":"Number","pageRowCount":"NUmber","totalRowCount":"Number","pageCount":"Number"},"filters":[],"uiPermissions":[]}
```  


  

### Route: deletePayment


*Route Type* : delete

*Default access route* : *DELETE* `/payment/:orderPaymentId`

####  Parameters
The deletePayment api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| orderPaymentId  | ID  | true | request.params?.orderPaymentId |

  

  



To access the api you can use the **REST** controller with the path **DELETE  /payment/:orderPaymentId**
```js
  axios({
    method: 'DELETE',
    url: `/payment/${orderPaymentId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`orderPayment`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"orderPayment","action":"delete","appVersion":"Version","rowCount":1,"orderPayment":{"id":"ID","isActive":false}}
```  


  

### Route: getCustomerByUserId


*Route Type* : get

*Default access route* : *GET* `/paymentcustomers/:userId`

####  Parameters
The getCustomerByUserId api has got 1 parameter  

| Parameter              | Type                   | Required | Population                   |
| ---------------------- | ---------------------- | -------- | ---------------------------- |
| userId  | ID  | true | request.params?.userId |

  

  



To access the api you can use the **REST** controller with the path **GET  /paymentcustomers/:userId**
```js
  axios({
    method: 'GET',
    url: `/paymentcustomers/${userId}`,
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`paymentCustomer`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"paymentCustomer","action":"get","appVersion":"Version","rowCount":1,"paymentCustomer":{"id":"ID","isActive":true}}
```  


  

### Route: listCustomers


*Route Type* : getList

*Default access route* : *GET* `/customers`

The listCustomers api has got no parameters.    

  

  



To access the api you can use the **REST** controller with the path **GET  /customers**
```js
  axios({
    method: 'GET',
    url: '/customers',
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`paymentCustomers`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"paymentCustomers","action":"getList","appVersion":"Version","rowCount":"\"Number\"","paymentCustomers":[{"id":"ID","isActive":true},{},{}],"paging":{"pageNumber":"Number","pageRowCount":"NUmber","totalRowCount":"Number","pageCount":"Number"},"filters":[],"uiPermissions":[]}
```  


  

### Route: listethods


*Route Type* : getList

*Default access route* : *GET* `/listethods`

The listethods api has got no parameters.    

  

  



To access the api you can use the **REST** controller with the path **GET  /listethods**
```js
  axios({
    method: 'GET',
    url: '/listethods',
    data: {
    
    },
    params: {
    
    }
  });
```     
The API response is encapsulated within a JSON envelope. Successful operations return an HTTP status code of 200 for get, getlist, update, or delete requests, and 201 for create requests. Each successful response includes a `"status": "OK"` property. For error handling, refer to the "Error Response" section.

Following JSON represents the most comprehensive form of the **`paymentMethods`** object in the respones. However, some properties may be omitted based on the object's internal logic.



```json
{"status":"OK","statusCode":"200","elapsedMs":126,"ssoTime":120,"source":"db","cacheKey":"hexCode","userId":"ID","sessionId":"ID","requestId":"ID","dataName":"paymentMethods","action":"getList","appVersion":"Version","rowCount":"\"Number\"","paymentMethods":[{"id":"ID","isActive":true},{},{}],"paging":{"pageNumber":"Number","pageRowCount":"NUmber","totalRowCount":"Number","pageCount":"Number"},"filters":[],"uiPermissions":[]}
```  


  



### Authentication Specific Routes



### Common Routes

### Route: currentuser

*Route Definition*: Retrieves the currently authenticated user's session information.

*Route Type*: sessionInfo

*Access Route*: `GET /currentuser`

#### Parameters

This route does **not** require any request parameters.

#### Behavior

- Returns the authenticated session object associated with the current access token.
- If no valid session exists, responds with a 401 Unauthorized.

```js
// Sample GET /currentuser call
axios.get("/currentuser", {
  headers: {
    "Authorization": "Bearer your-jwt-token"
  }
});
```
**Success Response**
Returns the session object, including user-related data and token information.
```
{
  "sessionId": "9cf23fa8-07d4-4e7c-80a6-ec6d6ac96bb9",
  "userId": "d92b9d4c-9b1e-4e95-842e-3fb9c8c1df38",
  "email": "user@example.com",
  "fullname": "John Doe",
  "roleId": "user",
  "tenantId": "abc123",
  "accessToken": "jwt-token-string",
  ...
}
```
**Error Response**
**401 Unauthorized:** No active session found.
```
{
  "status": "ERR",
  "message": "No login found"
}
```

**Notes**
* This route is typically used by frontend or mobile applications to fetch the current session state after login.
* The returned session includes key user identity fields, tenant information (if applicable), and the access token for further authenticated requests.
* Always ensure a valid access token is provided in the request to retrieve the session.

### Route: permissions

`*Route Definition*`: Retrieves all effective permission records assigned to the currently authenticated user.

`*Route Type*`: permissionFetch

*Access Route*: `GET /permissions`

#### Parameters

This route does **not** require any request parameters.

#### Behavior

- Fetches all active permission records (`givenPermissions` entries) associated with the current user session.
- Returns a full array of permission objects.
- Requires a valid session (`access token`) to be available.

```js
// Sample GET /permissions call
axios.get("/permissions", {
  headers: {
    "Authorization": "Bearer your-jwt-token"
  }
});
```
**Success Response**

Returns an array of permission objects.
```json
[
  {
    "id": "perm1",
    "permissionName": "adminPanel.access",
    "roleId": "admin",
    "subjectUserId": "d92b9d4c-9b1e-4e95-842e-3fb9c8c1df38",
    "subjectUserGroupId": null,
    "objectId": null,
    "canDo": true,
    "tenantCodename": "store123"
  },
  {
    "id": "perm2",
    "permissionName": "orders.manage",
    "roleId": null,
    "subjectUserId": "d92b9d4c-9b1e-4e95-842e-3fb9c8c1df38",
    "subjectUserGroupId": null,
    "objectId": null,
    "canDo": true,
    "tenantCodename": "store123"
  }
]
```
Each object reflects a single permission grant, aligned with the givenPermissions model:

- `**permissionName**`: The permission the user has.
- `**roleId**`: If the permission was granted through a role.
-` **subjectUserId**`: If directly granted to the user.
- `**subjectUserGroupId**`: If granted through a group.
- `**objectId**`: If tied to a specific object (OBAC).
- `**canDo**`: True or false flag to represent if permission is active or restricted.

**Error Responses**
* **401 Unauthorized**: No active session found.
```json
{
  "status": "ERR",
  "message": "No login found"
}
```
* **500 Internal Server Error**: Unexpected error fetching permissions.

**Notes**
* The /permissions route is available across all backend services generated by Mindbricks, not just the auth service.
* Auth service: Fetches permissions freshly from the live database (givenPermissions table).
* Other services: Typically use a cached or projected view of permissions stored in a common ElasticSearch store, optimized for faster authorization checks.

> **Tip**:
> Applications can cache permission results client-side or server-side, but should occasionally refresh by calling this endpoint, especially after login or permission-changing operations.

### Route: permissions/:permissionName

*Route Definition*: Checks whether the current user has access to a specific permission, and provides a list of scoped object exceptions or inclusions.

*Route Type*: permissionScopeCheck

*Access Route*: `GET /permissions/:permissionName`

#### Parameters

| Parameter         | Type   | Required | Population             |
|------------------|--------|----------|------------------------|
| permissionName   | String | Yes      | `request.params.permissionName` |

#### Behavior

- Evaluates whether the current user **has access** to the given `permissionName`.
- Returns a structured object indicating:
  - Whether the permission is generally granted (`canDo`)
  - Which object IDs are explicitly included or excluded from access (`exceptions`)
- Requires a valid session (`access token`).

```js
// Sample GET /permissions/orders.manage
axios.get("/permissions/orders.manage", {
  headers: {
    "Authorization": "Bearer your-jwt-token"
  }
});
```

**Success Response**

```json
{
  "canDo": true,
  "exceptions": [
    "a1f2e3d4-xxxx-yyyy-zzzz-object1",
    "b2c3d4e5-xxxx-yyyy-zzzz-object2"
  ]
}
```

* If `canDo` is `true`, the user generally has the permission, but not for the objects listed in `exceptions` (i.e., restrictions).
* If `canDo` is `false`, the user does not have the permission by default — but only for the objects in `exceptions`, they do have permission (i.e., selective overrides).
* The exceptions array contains valid **UUID strings**, each corresponding to an object ID (typically from the data model targeted by the permission).

## Copyright
All sources, documents and other digital materials are copyright of .

## About Us
For more information please visit our website: .

.
.
