# io.nats.service
## EndpointResponse

**EndpointResponse**

The `EndpointResponse` class is a public class that implements the `JsonSerializable` interface. It is a part of a service that is an experimental API subject to change.
### @Override
public String toJson() 
```java
@Override
public String toJson() {
    StringBuilder sb = beginJson();
    JsonUtils.addField(sb, NAME, name);
    JsonUtils.addField(sb, SUBJECT, subject);
    JsonUtils.addFieldWhenGtZero(sb, NUM_REQUESTS, numRequests);
    JsonUtils.addFieldWhenGtZero(sb, NUM_ERRORS, numErrors);
    JsonUtils.addFieldWhenGtZero(sb, PROCESSING_TIME, processingTime);
    JsonUtils.addFieldWhenGtZero(sb, AVERAGE_PROCESSING_TIME, averageProcessingTime);
    JsonUtils.addField(sb, LAST_ERROR, lastError);
    JsonUtils.addField(sb, DATA, data);
    JsonUtils.addField(sb, STARTED, started);
    return endJson(sb).toString();
}
```
The `toJson` method in the `EndpointResponse` class is responsible for converting the object's properties into a JSON string format. 

Here is a step-by-step description of what the method is doing:

1. Create a new `StringBuilder` object named `sb` to construct the JSON string.

2. Use the `beginJson` method (not provided in the code snippet) to append the opening brace of the JSON object to the `sb` StringBuilder.

3. Use the `JsonUtils.addField` method (not provided in the code snippet) to add the value of the `name` property to the JSON object.

4. Use the `JsonUtils.addField` method to add the value of the `subject` property to the JSON object.

5. Use the `JsonUtils.addFieldWhenGtZero` method (not provided in the code snippet) to add the value of the `numRequests` property to the JSON object only if it is greater than zero.

6. Use the `JsonUtils.addFieldWhenGtZero` method to add the value of the `numErrors` property to the JSON object only if it is greater than zero.

7. Use the `JsonUtils.addFieldWhenGtZero` method to add the value of the `processingTime` property to the JSON object only if it is greater than zero.

8. Use the `JsonUtils.addFieldWhenGtZero` method to add the value of the `averageProcessingTime` property to the JSON object only if it is greater than zero.

9. Use the `JsonUtils.addField` method to add the value of the `lastError` property to the JSON object.

10. Use the `JsonUtils.addField` method to add the value of the `data` property to the JSON object.

11. Use the `JsonUtils.addField` method to add the value of the `started` property to the JSON object.

12. Use the `endJson` method (not provided in the code snippet) to append the closing brace of the JSON object to the `sb` StringBuilder.

13. Convert the `sb` StringBuilder to a `String` using the `toString` method and return it as the JSON representation of the `EndpointResponse` object.

The `toJson` method in the `io.nats.service.EndpointResponse` class is used to convert an instance of `EndpointResponse` to its JSON representation. 

It begins by creating a `StringBuilder` object to build the JSON string. Then, it adds various fields to the JSON string using the `JsonUtils.addField` method. These fields include `name`, `subject`, `numRequests`, `numErrors`, `processingTime`, `averageProcessingTime`, `lastError`, `data`, and `started`. 

Finally, it finishes building the JSON string by calling the `endJson` method on the `StringBuilder` object and returns the JSON string representation as a `String`.

![sequence diagram](./images/io_nats_service_EndpointResponse_toJson.png)

## ServiceMessage

**ServiceMessage**

The `ServiceMessage` class is an implementation of the `Message` interface. It is part of an experimental API that is still being developed and may undergo changes in the future.
## ServiceBuilder

**ServiceBuilder**

The `ServiceBuilder` class is a public class that is designed to assist software engineers in building services. It provides essential functionality and tools for constructing and managing services effectively.
### public Service build() 
```java
public Service build() {
    required(conn, "Connection");
    required(name, "Name");
    required(version, "Version");
    required(serviceEndpoints, "Service Endpoints");
    return new Service(this);
}
```
The `build()` method defined in the `io.nats.service.ServiceBuilder` class is responsible for building and returning an instance of the `Service` class. Below is a step-by-step description of what this method does:

1. Calls the `required()` method, passing the `conn` variable and the string "Connection" as arguments. This method ensures that the `conn` variable is not null, and if it is null, it throws an exception indicating that the "Connection" is a required field.

2. Calls the `required()` method again, passing the `name` variable and the string "Name" as arguments. This ensures that the `name` variable is not null.

3. Calls the `required()` method again, passing the `version` variable and the string "Version" as arguments. This ensures that the `version` variable is not null.

4. Calls the `required()` method again, passing the `serviceEndpoints` variable and the string "Service Endpoints" as arguments. This ensures that the `serviceEndpoints` variable is not null.

5. If all the required fields are not null, it creates a new instance of the `Service` class and passes `this` (referring to the current instance of the `ServiceBuilder` class) as an argument.

6. Returns the newly created `Service` instance.

Note: The `required()` method is not defined in the provided code snippet, but based on its usage, it seems to be a custom method that checks if a value is null and throws an exception if it is.

The `build` method in the `ServiceBuilder` class from the `io.nats.service` package is responsible for constructing an instance of the `Service` class. 

The method performs the following validation checks:
- It ensures that the `conn` parameter is provided and not null, otherwise it throws an exception with the message "Connection is required".
- It ensures that the `name` parameter is provided and not null, otherwise it throws an exception with the message "Name is required".
- It ensures that the `version` parameter is provided and not null, otherwise it throws an exception with the message "Version is required".
- It ensures that the `serviceEndpoints` parameter is provided and not null, otherwise it throws an exception with the message "Service Endpoints is required".

If all the required parameters are provided, the method creates a new instance of the `Service` class using the current instance of `ServiceBuilder` as the constructor argument, and returns it.

![sequence diagram](./images/io_nats_service_ServiceBuilder_build.png)

## Group

**Group**

The `Group` class is a public class that represents a service in an experimental API that is subject to change.
### public Group appendGroup(Group group) 
```java
public Group appendGroup(Group group) {
    Group last = this;
    while (last.next != null) {
        last = last.next;
    }
    last.next = group;
    return this;
}
```
## Method: appendGroup(Group group)

This method is defined in the `io.nats.service.Group` class and is used to append a new `Group` object to the end of the current group.

### Steps:

1. Declare a variable `last` and initialize it with the current `Group` object (`this`).
2. Enter a while loop that continues until the `next` attribute of `last` is `null`.
3. Inside the while loop:
    - Update the value of `last` to be the next `Group` object in the current group.
4. Outside the while loop:
    - Set the `next` attribute of `last` to the `group` parameter passed to the method.
    - This effectively appends the `group` object to the end of the current group.
5. Return the current `Group` object (`this`) as the result of the method.

Note: It is assumed that the `next` attribute of `Group` objects represents a link to the next group in the sequence.

The `appendGroup` method in the `io.nats.service.Group` class is used to append a new group to the end of an existing group. 

The method takes a `Group` object as a parameter and iterates through the existing group until it reaches the last node. It then assigns the `next` reference of the last node to the new group, effectively appending the new group to the end of the existing group.

Finally, it returns a reference to the modified group.

This method is useful for adding new groups to an existing list of groups, maintaining the order and structure of the group hierarchy.

![sequence diagram](./images/io_nats_service_Group_appendGroup.png)

## ServiceEndpoint

**ServiceEndpoint**

The `ServiceEndpoint` class is an experimental API that is subject to change. It represents a service endpoint.
## EndpointContext

**EndpointContext**

The `EndpointContext` class is an experimental API that is subject to change.
### public void onMessage(Message msg) throws InterruptedException 
```java
public void onMessage(Message msg) throws InterruptedException {
    long start = System.nanoTime();
    ServiceMessage smsg = new ServiceMessage(msg);
    try {
        if (recordStats) {
            numRequests.incrementAndGet();
        }
        handler.onMessage(smsg);
    } catch (Throwable t) {
        if (recordStats) {
            numErrors.incrementAndGet();
            lastError = t.toString();
        }
        try {
            smsg.respondStandardError(conn, lastError, 500);
        } catch (RuntimeException ignore) {
        }
    } finally {
        if (recordStats) {
            processingTime.addAndGet(System.nanoTime() - start);
        }
    }
}
```
The `onMessage` method in class `io.nats.service.EndpointContext` is responsible for handling an incoming message. 

Here is a step-by-step description of what this method does based on its BODY:

1. Start a timer to measure the processing time of the message.
2. Create a `ServiceMessage` object using the received `Message` object.
3. Check if `recordStats` flag is set to true.
  a. If true, increment the counter for the number of requests.
4. Call the `onMessage` method of the `handler` object, passing the `ServiceMessage` as a parameter.
5. If an exception is thrown during the execution of the `handler.onMessage` method, do the following:
  a. If `recordStats` flag is set to true, increment the counter for the number of errors and store the string representation of the exception as the last error.
  b. Try to respond to the original message with a standard error message using the connection (`conn`), passing the last error and a response code of 500.
  c. If an exception occurs while responding to the message, ignore it.
6. Regardless of whether an exception was thrown or not, calculate the processing time by subtracting the start time from the current time (measured in nanoseconds) and add it to the `processingTime` counter.
7. End the method.

This method essentially wraps the execution of the `handler.onMessage` method in error handling code and measures the processing time of the message.

### Method Description

The `onMessage` method in class `io.nats.service.EndpointContext` is responsible for handling incoming messages. It takes a `Message` object as a parameter and throws an `InterruptedException`. 

Here's a breakdown of what it does:

1. It starts by capturing the current time using `System.nanoTime()`.
2. It creates a `ServiceMessage` object using the `Message` parameter.
3. If `recordStats` is enabled, it increments the count of `numRequests`.
4. It then invokes the `onMessage` method of the `handler` object, passing the `ServiceMessage` object.
5. If any exception is thrown during the execution of `handler.onMessage()`, it captures the exception, increments the count of `numErrors`, and stores the exception message in `lastError`.
6. It attempts to respond to the original message with an error message using `smsg.respondStandardError()`. If any exception occurs during this process, it is ignored.
7. Finally, if `recordStats` is enabled, it calculates the processing time by subtracting the start time from the current time, and updates the `processingTime` counter using `processingTime.addAndGet()`.

![sequence diagram](./images/io_nats_service_EndpointContext_onMessage.png)

### void reset() 
```java
void reset() {
    numRequests.set(0);
    numErrors.set(0);
    processingTime.set(0);
    lastError = null;
    started = DateTimeUtils.gmtNow();
}
```
The `reset` method in class `io.nats.service.EndpointContext` is used to reset the state of the endpoint context. This method performs the following steps:

1. Set the `numRequests` variable to 0. This variable keeps track of the number of requests made.
2. Set the `numErrors` variable to 0. This variable keeps track of the number of errors that occurred.
3. Set the `processingTime` variable to 0. This variable keeps track of the total processing time of requests.
4. Set the `lastError` variable to null. This variable stores the last error that occurred.
5. Set the `started` variable to the current GMT time using the `DateTimeUtils.gmtNow()` method. This variable stores the time at which the reset method was called.

The `reset` method in the `io.nats.service.EndpointContext` class is used to initialize or reset the state of the endpoint context. It sets various metrics and variables to their initial values. 

- `numRequests`: This variable is set to 0 indicating that no requests have been made.
- `numErrors`: This variable is also set to 0 indicating that no errors have occurred.
- `processingTime`: This variable is set to 0, indicating that no processing time has been recorded.
- `lastError`: This variable is set to `null` indicating that no error has occurred recently.
- `started`: This variable is set to the current GMT time using the `DateTimeUtils.gmtNow()` method.

By calling the `reset` method, the endpoint context can be reset to its initial state, allowing for accurate measurement and tracking of requests, errors, and processing time in subsequent operations.

![sequence diagram](./images/io_nats_service_EndpointContext_reset.png)

## InfoResponse

**InfoResponse**

The `InfoResponse` class is a subclass of `ServiceResponse` that is part of an experimental API subject to change.
## Discovery

**Discovery**

The `Discovery` class is an experimental API that is subject to change. It is a public class that provides a service for conducting experiments and discovery.
### // ----------------------------------------------------------------------------------------------------
// ping
// ----------------------------------------------------------------------------------------------------
public List<PingResponse> ping() 
```java
// ----------------------------------------------------------------------------------------------------
// ping
// ----------------------------------------------------------------------------------------------------
public List<PingResponse> ping() {
    return ping(null);
}
```
## ping()

The `ping()` method is defined in the `io.nats.service.Discovery` class. This method is responsible for sending a ping request and receiving a list of `PingResponse` objects.

### Step-by-Step Description

1. The `ping()` method is called with no arguments.
2. Inside the method, another `ping()` method is called with `null` as the argument.
3. The second `ping()` method is responsible for sending the actual ping request.
4. It returns a List of `PingResponse` objects.
5. The first `ping()` method then returns this list back to the caller.

Please note that the code snippet provided does not reveal the implementation details of the `ping()` method. Therefore, further information about the inner workings of this method is not available.

The `ping` method in the `Discovery` class is a part of the `io.nats.service` package. It returns a list of `PingResponse` objects. This method does not take any arguments. 

The body of the method is a single line, which calls the `ping` method with a `null` argument.

![sequence diagram](./images/io_nats_service_Discovery_ping.png)

### // ----------------------------------------------------------------------------------------------------
// info
// ----------------------------------------------------------------------------------------------------
public List<InfoResponse> info() 
```java
// ----------------------------------------------------------------------------------------------------
// info
// ----------------------------------------------------------------------------------------------------
public List<InfoResponse> info() {
    return info(null);
}
```
The `info` method in the `io.nats.service.Discovery` class is a public method that returns a list of `InfoResponse` objects. It has an overloaded version where you can pass a parameter, but if no parameter is provided, it will use a default value of `null`.

Here is a step-by-step description of what the `info` method does:

1. The `info` method is called with or without a parameter.
2. If a parameter is provided, it will be saved in a variable. If no parameter is provided, the default `null` value will be used.
3. The method then proceeds to the next step.
4. The method calls another overloaded version of the `info` method passing the saved parameter value.
5. The overloaded method does the actual work of retrieving the information.
6. The retrieved information is returned as a list of `InfoResponse` objects.
7. The method execution completes and the list of `InfoResponse` objects is returned to the caller.

Note: Without more information about the implementation of the `info` method or the purpose of the `InfoResponse` class, it is difficult to provide further details.

The `info` method in the `io.nats.service.Discovery` class retrieves information about the service. It returns a list of `InfoResponse` objects. 

This method has an overloaded version that accepts an optional parameter, but in this case, the method is called without providing any arguments, which means it will use the default behavior.

![sequence diagram](./images/io_nats_service_Discovery_info.png)

### // ----------------------------------------------------------------------------------------------------
// stats
// ----------------------------------------------------------------------------------------------------
public List<StatsResponse> stats() 
```java
// ----------------------------------------------------------------------------------------------------
// stats
// ----------------------------------------------------------------------------------------------------
public List<StatsResponse> stats() {
    return stats(null);
}
```
## Method: stats()

### Description:
This method in the `io.nats.service.Discovery` class is used to retrieve statistics by invoking the `stats()` method with no parameters.

### Parameters:
None.

### Return Type:
`List<StatsResponse>` - A list containing the statistics responses.

### Steps:
1.Invoke the `stats()` method without passing any parameters.
2. 
3. Return the obtained list of `StatsResponse` objects.

### Method Description

The `stats` method in the `io.nats.service.Discovery` class is used to fetch statistics related to the NATS service discovery. This method returns a list of `StatsResponse` objects which provide information about the current status of the NATS service. 

If no specific parameters are provided, the `stats` method calls the overloaded `stats` method with a `null` parameter.

![sequence diagram](./images/io_nats_service_Discovery_stats.png)

### // ----------------------------------------------------------------------------------------------------
// workers
// ----------------------------------------------------------------------------------------------------
private byte[] discoverOne(String action, String serviceName, String serviceId) 
```java
// ----------------------------------------------------------------------------------------------------
// workers
// ----------------------------------------------------------------------------------------------------
private byte[] discoverOne(String action, String serviceName, String serviceId) {
    String subject = Service.toDiscoverySubject(action, serviceName, serviceId);
    try {
        Message m = conn.request(subject, null, Duration.ofMillis(maxTimeMillis));
        if (m != null) {
            return m.getData();
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
    return null;
}
```
## Method: discoverOne

#### Description:
This method is responsible for retrieving a specific discovery message from the NATS server. It takes in three parameters: `action`, `serviceName`, and `serviceId`. 

#### Steps:

1. Create a subject for the discovery message by invoking the `Service.toDiscoverySubject` method with the `action`, `serviceName`, and `serviceId` parameters.
2. Try to send a request to the NATS server with the created subject and a null message payload.
3. Specify a maximum time duration for waiting for a response from the server, using the `maxTimeMillis` variable.
4. Store the returned message in a variable `m`.
5. Check if the message `m` is not null.
   - If not null, return the message data.
6. Catch the `InterruptedException` that can be thrown during the request and interrupt the current thread.
7. If any exception occurs, return null.

The `discoverOne` method in the `io.nats.service.Discovery` class is responsible for sending a request to discover a single instance of a service.

The method takes three parameters: `action`, `serviceName`, and `serviceId`. These parameters are used to create a discovery subject using the `Service.toDiscoverySubject` method.

Once the subject is created, the method tries to send a request to the NATS server by calling the `conn.request` method with the subject and a `null` message. It sets a maximum timeout duration for the request using the `maxTimeMillis` variable.

If a response is received from the NATS server within the specified timeout, the method returns the byte array of the response message's data. Otherwise, it returns `null`.

In case the method is interrupted by an `InterruptedException`, it interrupts the current thread.

Overall, the `discoverOne` method facilitates the discovery of a single service instance by sending a request and returning the response data.

![sequence diagram](./images/io_nats_service_Discovery_discoverOne.png)

### private void discoverMany(String action, String serviceName, Consumer<byte[]> dataConsumer) 
```java
private void discoverMany(String action, String serviceName, Consumer<byte[]> dataConsumer) {
    Subscription sub = null;
    try {
        String replyTo = inboxSupplier.get();
        sub = conn.subscribe(replyTo);
        String subject = toDiscoverySubject(action, serviceName, null);
        conn.publish(subject, replyTo, null);
        int resultsLeft = maxResults;
        long start = System.currentTimeMillis();
        long timeLeft = maxTimeMillis;
        while (resultsLeft > 0 && timeLeft > 0) {
            Message msg = sub.nextMessage(timeLeft);
            if (msg == null) {
                return;
            }
            dataConsumer.accept(msg.getData());
            resultsLeft--;
            // try again while we have time
            timeLeft = maxTimeMillis - (System.currentTimeMillis() - start);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    } finally {
        try {
            //noinspection DataFlowIssue
            sub.unsubscribe();
        } catch (Exception ignore) {
        }
    }
}
```
The `discoverMany` method in the `io.nats.service.Discovery` class is used to perform a discovery action based on a specified `action` and `serviceName`. The method takes a `Consumer<byte[]>` parameter named `dataConsumer` which is used to process the data received as a result of the discovery action.

Here's a step-by-step explanation of what the `discoverMany` method does:

1. Declare a `Subscription` variable named `sub` and set it to `null`. This variable will be used to subscribe to the reply messages.
2. Generate a unique inbox reply subject using the `inboxSupplier` function and store it in the `replyTo` variable.
3. Subscribe to the `replyTo` subject using the NATS connection `conn` and assign the returned `Subscription` to the `sub` variable.
4. Create a discovery subject string based on the `action` and `serviceName` using the `toDiscoverySubject` function and store it in the `subject` variable.
5. Publish a message to the `subject` with the `replyTo` as the reply subject and an empty payload. This triggers the discovery action on the server.
6. Initialize a counter variable named `resultsLeft` with the maximum number of results to receive.
7. Get the current timestamp and store it in the `start` variable.
8. Calculate the maximum time left for discovery by subtracting the elapsed time from the `start` time from the `maxTimeMillis` value and store it in the `timeLeft` variable.
9. Enter a while loop that runs as long as there are results left to receive and there is still time left for discovery.
10. Retrieve the next message from the `sub` subscription with a maximum waiting time of `timeLeft` milliseconds. If no message is received within the given time, return from the method.
11. Pass the data of the received message to the `dataConsumer` for processing using the `accept` method of the `dataConsumer` function.
12. Decrement the `resultsLeft` counter.
13. Calculate the remaining time for discovery by subtracting the elapsed time from the `start` time from the `maxTimeMillis` value and store it in the `timeLeft` variable.
14. If the while loop completes or is interrupted by an exception, catch the `InterruptedException` and interrupt the current thread.
15. Finally, unsubscribe from the `sub` subscription, ignoring any exceptions that may occur during the unsubscribe process.

This method performs the discovery action, subscribes to the reply subject, publishes the discovery request, receives and processes the results until the maximum number of results or the maximum time is reached.

The `discoverMany` method in the `io.nats.service.Discovery` class is responsible for discovering multiple services using the NATS messaging system. 

Here's an overview of what the method does:

1. It takes three parameters: `action` (the type of action to perform), `serviceName` (the name of the service to discover), and `dataConsumer` (a consumer that accepts the discovered data).
2. It generates a unique `replyTo` subject for receiving replies from the discovered services.
3. It subscribes to the `replyTo` subject to start listening for replies.
4. It constructs a discovery subject based on the `action` and `serviceName`, and publishes a message to request discovery.
5. It maintains a loop to receive and process the replies from the discovered services until the specified maximum number of results (`maxResults`) or maximum time (`maxTimeMillis`) is reached.
6. Inside the loop, it waits for the next message from the subscribed subject within the remaining time.
7. If a message is received, it calls the `dataConsumer` to accept and process the data payload of the message.
8. It decrements the `resultsLeft` counter and calculates the remaining `timeLeft` based on the initial start time and the current time.
9. If no message is received within the remaining time, the method returns.
10. If an interruption occurs, the method interrupts the current thread.
11. Finally, it unsubscribes from the subscribed subject, ignoring any exceptions that may occur during the unsubscribe process.
## Service

**Service**

The `Service` class is an experimental API that is subject to change.
### private void addDiscoveryContexts(String discoveryName, Dispatcher dUser, Dispatcher dInternal, ServiceMessageHandler handler) 
```java
private void addDiscoveryContexts(String discoveryName, Dispatcher dUser, Dispatcher dInternal, ServiceMessageHandler handler) {
    Endpoint[] endpoints = new Endpoint[] { internalEndpoint(discoveryName, null, null), internalEndpoint(discoveryName, pingResponse.getName(), null), internalEndpoint(discoveryName, pingResponse.getName(), pingResponse.getId()) };
    for (Endpoint endpoint : endpoints) {
        discoveryContexts.add(new EndpointContext(conn, dInternal, false, new ServiceEndpoint(endpoint, handler, dUser)));
    }
}
```
The `addDiscoveryContexts` method is defined in the `io.nats.service.Service` class and takes four parameters: `discoveryName`, `dUser`, `dInternal`, and `handler`. 

Here is a step-by-step description of what this method does based on its body:

1. Create an array `endpoints` of type `Endpoint[]`. The array contains three elements, each representing an `Endpoint` object. The first element is created using the `internalEndpoint` method with `discoveryName` as the first parameter, and `null` for the second and third parameters. The second element is created using the `internalEndpoint` method with `discoveryName` as the first parameter, `pingResponse.getName()` as the second parameter, and `null` as the third parameter. The third element is created using the `internalEndpoint` method with `discoveryName` as the first parameter, `pingResponse.getName()` as the second parameter, and `pingResponse.getId()` as the third parameter.

2. Iterate over each `Endpoint` object in the `endpoints` array using a for-each loop.

3. Inside the loop, create a new `EndpointContext` object and add it to the `discoveryContexts` list. The `EndpointContext` constructor takes several parameters: `conn` (presumably a connection object), `dInternal` (representing a Dispatcher object), `false` (a boolean value), and a new `ServiceEndpoint` object. The `ServiceEndpoint` constructor takes the current `Endpoint` object from the loop, the `handler` parameter, and `dUser` (also representing a Dispatcher object).

4. Repeat the above steps for each `Endpoint` object in the `endpoints` array.

Overall, the `addDiscoveryContexts` method creates three `Endpoint` objects, creates a new `EndpointContext` object for each `Endpoint`, and adds it to the `discoveryContexts` list. This method is used to add discovery contexts based on the provided parameters.

The `addDiscoveryContexts` method in the `io.nats.service.Service` class is used to add discovery contexts to the service. 

The method takes in four parameters: `discoveryName` specifying the name of the discovery, `dUser` and `dInternal` representing Dispatchers, and `handler` which is a ServiceMessageHandler. 

Inside the method, an array of Endpoint objects is created, with each Endpoint corresponding to a specific internal endpoint related to the discovery. Then, using a loop, a new `EndpointContext` is created for each Endpoint and added to the `discoveryContexts` list. The EndpointContext is constructed with the `conn` (connection), `dInternal` (internal Dispatcher), `false` indicating it is not a public endpoint, and a new `ServiceEndpoint` object which consists of the Endpoint, the ServiceMessageHandler, and the `dUser` (user Dispatcher). 

In summary, this method is responsible for creating and adding discovery contexts to the service, allowing for handling of the specified discovery endpoints.

![sequence diagram](./images/io_nats_service_Service_addDiscoveryContexts.png)

### static String toDiscoverySubject(String discoveryName, String optionalServiceNameSegment, String optionalServiceIdSegment) 
```java
static String toDiscoverySubject(String discoveryName, String optionalServiceNameSegment, String optionalServiceIdSegment) {
    if (nullOrEmpty(optionalServiceIdSegment)) {
        if (nullOrEmpty(optionalServiceNameSegment)) {
            return DEFAULT_SERVICE_PREFIX + discoveryName;
        }
        return DEFAULT_SERVICE_PREFIX + discoveryName + "." + optionalServiceNameSegment;
    }
    return DEFAULT_SERVICE_PREFIX + discoveryName + "." + optionalServiceNameSegment + "." + optionalServiceIdSegment;
}
```
## Method toDiscoverySubject

This method is defined in the `io.nats.service.Service` class and takes three parameters: `discoveryName`, `optionalServiceNameSegment`, and `optionalServiceIdSegment`. It returns a string representing the discovery subject based on the provided parameters.

### Step 1:
Check if `optionalServiceIdSegment` is null or empty using the `nullOrEmpty()` method.

- If `optionalServiceIdSegment` is null or empty, proceed to Step 2.
- If `optionalServiceIdSegment` is not null or empty, proceed to Step 3.

### Step 2:
Check if `optionalServiceNameSegment` is null or empty using the `nullOrEmpty()` method.

- If `optionalServiceNameSegment` is null or empty, return `DEFAULT_SERVICE_PREFIX + discoveryName`.
- If `optionalServiceNameSegment` is not null or empty, return `DEFAULT_SERVICE_PREFIX + discoveryName + "." + optionalServiceNameSegment`.

### Step 3:
Return `DEFAULT_SERVICE_PREFIX + discoveryName + "." + optionalServiceNameSegment + "." + optionalServiceIdSegment`.

In this method, `DEFAULT_SERVICE_PREFIX` is a constant that represents a prefix for the service discovery. The method appends the provided parameters to this prefix to form the final discovery subject.

The `toDiscoverySubject` method in the `io.nats.service.Service` class is used to generate a discovery subject string based on the provided parameters. 

The method accepts three parameters: 
1. `discoveryName` is a required string representing the name of the discovery.
2. `optionalServiceNameSegment` is an optional string representing an additional segment in the discovery subject.
3. `optionalServiceIdSegment` is another optional string representing another segment in the discovery subject.

The method checks if the `optionalServiceIdSegment` is null or empty. If it is, it then checks if the `optionalServiceNameSegment` is also null or empty. If both are null or empty, it returns the discovery subject string with just the `discoveryName` appended to the default service prefix. If only the `optionalServiceNameSegment` is provided, it appends it along with the `discoveryName` to the default service prefix. 

If the `optionalServiceIdSegment` is not null or empty, it appends it to the discovery subject string along with the `optionalServiceNameSegment` and `discoveryName`, all preceded by the default service prefix.

Overall, the `toDiscoverySubject` method generates a discovery subject string by concatenating the provided parameters with the default service prefix.

![sequence diagram](./images/io_nats_service_Service_toDiscoverySubject.png)

### public CompletableFuture<Boolean> startService() 
```java
public CompletableFuture<Boolean> startService() {
    synchronized (startStopLock) {
        if (runningIndicator == null) {
            runningIndicator = new CompletableFuture<>();
            for (EndpointContext ctx : serviceContexts.values()) {
                ctx.start();
            }
            for (EndpointContext ctx : discoveryContexts) {
                ctx.start();
            }
            started = DateTimeUtils.gmtNow();
        }
        return runningIndicator;
    }
}
```
The `startService` method is performing the following steps:

1. Acquires a lock on the `startStopLock` object to ensure that the method execution is synchronized.

2. Checks if the `runningIndicator` object is null. If it is null, it means that the service has not yet started.

3. Creates a new instance of `CompletableFuture<Boolean>` and assigns it to the `runningIndicator` variable. This future will be completed when the service has fully started.

4. Iterates over each `EndpointContext` object in the `serviceContexts` collection and calls the `start()` method on each context. This allows each endpoint associated with the service to start.

5. Iterates over each `EndpointContext` object in the `discoveryContexts` collection and calls the `start()` method on each context. This allows for any discovery-related processes to start.

6. Sets the `started` instance variable to the current GMT time. This represents the time when the service was started.

7. Returns the `runningIndicator` object. This allows the caller to asynchronously wait for the service to start by either checking the completion status or attaching a callback to be executed when the future is completed.

The `startService` method in the `io.nats.service.Service` class is used to start a service asynchronously. 

The method first acquires a lock on the `startStopLock` object to ensure thread safety. It then checks if the `runningIndicator` is null, which indicates that the service has not been started yet. If it is null, the method proceeds to initialize the `runningIndicator` as a new `CompletableFuture`. 

Next, the method iterates over all the `EndpointContext` objects stored in the `serviceContexts` map and calls the `start` method on each of them. Similarly, it calls the `start` method on each `EndpointContext` object in the `discoveryContexts` list.

Finally, the method sets the `started` variable to the current GMT time using the `DateTimeUtils.gmtNow()` method. It then returns the `runningIndicator` CompletableFuture, which allows callers to wait for the service to start and get notified when it is ready.

Overall, this method starts the service by initializing the necessary objects, starting the associated endpoint and discovery contexts, and returning a CompletableFuture that indicates when the service has been successfully started.

![sequence diagram](./images/io_nats_service_Service_startService.png)

### public void stop(boolean drain, Throwable t) 
```java
public void stop(boolean drain, Throwable t) {
    synchronized (startStopLock) {
        if (runningIndicator != null) {
            if (drain) {
                List<CompletableFuture<Boolean>> futures = new ArrayList<>();
                for (Dispatcher d : dInternals) {
                    try {
                        futures.add(d.drain(drainTimeout));
                    } catch (Exception e) {
                        /* nothing I can really do, we are stopping anyway */
                    }
                }
                for (EndpointContext c : serviceContexts.values()) {
                    if (c.isNotInternalDispatcher()) {
                        try {
                            futures.add(c.getSub().drain(drainTimeout));
                        } catch (Exception e) {
                            /* nothing I can really do, we are stopping anyway */
                        }
                    }
                }
                for (EndpointContext c : discoveryContexts) {
                    if (c.isNotInternalDispatcher()) {
                        try {
                            futures.add(c.getSub().drain(drainTimeout));
                        } catch (Exception e) {
                            /* nothing I can really do, we are stopping anyway */
                        }
                    }
                }
                // make sure drain is done before closing dispatcher
                long drainTimeoutMillis = drainTimeout.toMillis();
                for (CompletableFuture<Boolean> f : futures) {
                    try {
                        f.get(drainTimeoutMillis, TimeUnit.MILLISECONDS);
                    } catch (Exception ignore) {
                        // don't care if it completes successfully or not, just that it's done.
                    }
                }
            }
            // close internal dispatchers
            for (Dispatcher d : dInternals) {
                conn.closeDispatcher(d);
            }
            // ok we are done
            if (t == null) {
                runningIndicator.complete(true);
            } else {
                runningIndicator.completeExceptionally(t);
            }
            // we don't need a copy anymore
            runningIndicator = null;
        }
    }
}
```
The `stop` method in the `io.nats.service.Service` class is used to stop the service. Here's a step-by-step description of what the method does:

1. The method starts by acquiring a lock on the `startStopLock` object to perform the stop operation safely in a multi-threaded environment.

2. It checks if the `runningIndicator` object is not null, which indicates that the service is running.

3. If the `drain` parameter is true, the method performs a drain operation to ensure that all messages in transit are processed before stopping.

4. It creates an empty list of `CompletableFuture<Boolean>` objects, which will be used to track the drain operation's completion.

5. It iterates over each `Dispatcher` object in the `dInternals` list and calls the `drain` method on it to initiate the drain operation. Any exceptions thrown during this process are caught but not handled.

6. It iterates over each `EndpointContext` object in the `serviceContexts` map and `discoveryContexts` list. For each `EndpointContext` object, if it is not an internal dispatcher, it calls the `drain` method on its subscription to initiate the drain operation. Any exceptions thrown during this process are caught but not handled.

7. It sets the `drainTimeoutMillis` variable to the value of `drainTimeout` converted to milliseconds.

8. It iterates over each `CompletableFuture<Boolean>` object in the `futures` list and waits for its completion. The waiting time is limited to `drainTimeoutMillis` milliseconds. Any exceptions thrown during the waiting process are caught but not handled.

9. If the drain operation is completed successfully (i.e., none of the `CompletableFuture<Boolean>` objects in the `futures` list threw an exception), the method proceeds to close the internal dispatchers in the `dInternals` list using the `closeDispatcher` method of the `conn` object.

10. After closing the internal dispatchers, it completes the `runningIndicator` CompletableFuture to indicate that the service has stopped. If the `t` parameter is null, it completes the `runningIndicator` CompletableFuture with a value of `true`. Otherwise, it completes it exceptionally with the provided `Throwable` object `t`.

11. Finally, it sets the `runningIndicator` object to null, indicating that it is no longer needed.

That's a summary of what the `stop` method in the `io.nats.service.Service` class does based on its body.

The `stop` method in the `io.nats.service.Service` class is responsible for stopping the service. 

It takes two parameters: `drain` and `t`. 

If `drain` is `true`, the method will attempt to drain all dispatchers and subscribers associated with the service. It does this by iterating over the internal dispatchers, service contexts, and discovery contexts, and calling the `drain` method on each of them. Any exceptions that occur during the draining process are ignored. After draining all dispatchers and subscribers, the method waits for the draining to complete by checking the status of the corresponding `CompletableFuture` objects.

Once the draining is complete, the method proceeds to close all internal dispatchers by calling the `closeDispatcher` method on each of them. Finally, it completes the `runningIndicator` `CompletableFuture` object, indicating that the service is now stopped. If a `Throwable` object `t` is provided, the `runningIndicator` is completed exceptionally with that `Throwable`.

Overall, the `stop` method stops the service by draining all dispatchers and subscribers, closing all internal dispatchers, and completing the `runningIndicator` `CompletableFuture` object.

![sequence diagram](./images/io_nats_service_Service_stop.png)

### public void reset() 
```java
public void reset() {
    started = DateTimeUtils.gmtNow();
    for (EndpointContext c : discoveryContexts) {
        c.reset();
    }
    for (EndpointContext c : serviceContexts.values()) {
        c.reset();
    }
}
```
The `reset()` method, defined in the `io.nats.service.Service` class, is responsible for resetting the state of the service. Here is a step-by-step description of what this method does based on its body:

1. Set the `started` variable to the current GMT time using the `DateTimeUtils.gmtNow()` method.
2. Iterate through the `discoveryContexts` list, which contains instances of `EndpointContext`, and call the `reset()` method on each `EndpointContext` object. This step is performed to reset the state of the discovery contexts.
3. Iterate through the values of the `serviceContexts` map, which stores instances of `EndpointContext` objects as values, and call the `reset()` method on each `EndpointContext` object. This step is performed to reset the state of the service contexts.

By calling the `reset()` method on both the discovery and service contexts, the `reset()` method ensures that all the relevant state within these contexts is reset, allowing the service to start fresh.

The `reset` method in the `Service` class within the `io.nats.service` package is used to reset the service by updating the `started` time and resetting the state of all the endpoint and service contexts associated with it.

Specifically, the method:
- Updates the `started` variable with the current GMT time using the `DateTimeUtils.gmtNow()` method.
- Iterates over each `EndpointContext` object in the `discoveryContexts` list and calls its `reset()` method to reset its state.
- Iterates over each value in the `serviceContexts` map, which contains an identifier as the key and an associated `EndpointContext` object as the value. For each `EndpointContext`, the method calls its `reset()` method to reset its state.

In summary, the `reset` method in the `Service` class resets the state of the service by updating the `started` time and resetting the state of all associated endpoint and service contexts.

![sequence diagram](./images/io_nats_service_Service_reset.png)

## ServiceResponse

**ServiceResponse**

The `ServiceResponse` class is an abstract class that implements the `JsonSerializable` interface. This class represents a service response and is part of an experimental API that is subject to change.
### protected static JsonValue parseMessage(byte[] bytes) 
```java
protected static JsonValue parseMessage(byte[] bytes) {
    try {
        return JsonParser.parse(bytes);
    } catch (JsonParseException e) {
        return JsonValue.EMPTY_MAP;
    }
}
```
# Method: parseMessage

**Description:** This method is used to parse a byte array into a JSON value using the `JsonParser` class. If the parsing is successful, the parsed JSON value is returned. If there is a `JsonParseException` during the parsing process, an empty JSON map (`JsonValue.EMPTY_MAP`) is returned.

## Parameters:
- `bytes` (byte[]): The byte array to be parsed.

## Return Value:
- `JsonValue`: The parsed JSON value.

## Steps:
1. Inside the method, a `try-catch` block is used to handle any `JsonParseException` that may occur during the parsing process.
2. The `JsonParser.parse(bytes)` method is called with the `bytes` parameter to parse the byte array into a JSON value.
3. If the parsing is successful and no exception is thrown, the parsed JSON value is returned.
4. If a `JsonParseException` occurs during the parsing process, the catch block is executed.
5. In the catch block, an empty JSON map (`JsonValue.EMPTY_MAP`) is returned.
6. The method execution ends.

The `parseMessage` method in the `ServiceResponse` class, located in the `io.nats.service` package, takes in a byte array as input and attempts to parse it as JSON. 

If the parsing is successful, the method returns the parsed JSON value. However, if the input bytes cannot be successfully parsed as JSON, a `JsonParseException` is caught and the method returns an empty JSON map (`JsonValue.EMPTY_MAP`).

![sequence diagram](./images/io_nats_service_ServiceResponse_parseMessage.png)

### @Override
public String toJson() 
```java
@Override
public String toJson() {
    StringBuilder sb = JsonUtils.beginJson();
    JsonUtils.addField(sb, ID, id);
    JsonUtils.addField(sb, NAME, name);
    JsonUtils.addField(sb, VERSION, version);
    subToJson(sb);
    JsonUtils.addField(sb, TYPE, type);
    JsonUtils.addField(sb, METADATA, metadata);
    return endJson(sb).toString();
}
```
The `toJson` method in the `ServiceResponse` class is responsible for converting the object to a JSON string representation. Here is a step-by-step description of what the method is doing based on its body:

1. Create a new `StringBuilder` object called `sb` using the `JsonUtils.beginJson()` method. This method initializes the `StringBuilder` to start building a JSON string.

2. Add the values of the `ID`, `NAME`, and `VERSION` fields to the `sb` string builder using the `JsonUtils.addField` method. This method adds a field to the JSON string with the specified key-value pair.

3. Call the `subToJson` method, passing the `sb` string builder as an argument. This method is not defined in the provided code snippet, so its functionality is unknown.

4. Add the values of the `TYPE` and `METADATA` fields to the `sb` string builder using the `JsonUtils.addField` method.

5. Call the `JsonUtils.endJson` method, passing the `sb` string builder as an argument. This method finalizes the JSON string by appending any necessary closing characters or brackets.

6. Convert the `sb` string builder to a string representation using the `toString` method.

7. Return the JSON string representation of the object.

It is important to note that the functionality of the `subToJson` method is not specified in the provided code snippet. The details of this method would determine additional steps and modifications to the JSON string representation.

The `toJson()` method in the `io.nats.service.ServiceResponse` class is used to convert the ServiceResponse object into a JSON string representation. 

It creates a StringBuilder `sb` to build the JSON string. It calls the `JsonUtils.beginJson()` method to begin the JSON string. 

Then, it adds the ID, name, version, and other relevant fields of the ServiceResponse object to the JSON string using the `JsonUtils.addField()` method.

Next, it calls the `subToJson()` method, which is not defined in the provided code snippet, but presumably adds additional sub-fields to the JSON string.

After that, it adds the type and metadata fields to the JSON string.

Finally, it calls the `JsonUtils.endJson()` method to finalize the JSON string and returns it as a string.

In summary, this method serializes a ServiceResponse object into a JSON string representation by adding its fields to a StringBuilder in a specific format.

![sequence diagram](./images/io_nats_service_ServiceResponse_toJson.png)

## Endpoint

**Endpoint**

The `Endpoint` class is a public class that implements the `JsonSerializable` interface. This class represents a service endpoint and is part of an experimental API that is subject to change.
### @Override
public String toJson() 
```java
@Override
public String toJson() {
    StringBuilder sb = JsonUtils.beginJson();
    JsonUtils.addField(sb, NAME, name);
    JsonUtils.addField(sb, SUBJECT, subject);
    JsonUtils.addField(sb, METADATA, metadata);
    return endJson(sb).toString();
}
```
The `toJson` method defined in the `io.nats.service.Endpoint` class is responsible for converting the object's properties into a JSON string format. Here is a step-by-step description of what the method does based on its body:

1. Create a new `StringBuilder` object named `sb` to build the JSON string.
2. Call the `beginJson` method of the `JsonUtils` class to add the opening curly brace `{` to the `sb` string.
3. Call the `addField` method of the `JsonUtils` class to add the `name` field to the `sb` string. The value of the `name` field is obtained from the `name` property of the `Endpoint` object.
4. Call the `addField` method of the `JsonUtils` class to add the `subject` field to the `sb` string. The value of the `subject` field is obtained from the `subject` property of the `Endpoint` object.
5. Call the `addField` method of the `JsonUtils` class to add the `metadata` field to the `sb` string. The value of the `metadata` field is obtained from the `metadata` property of the `Endpoint` object.
6. Call the `endJson` method of the `JsonUtils` class to add the closing curly brace `}` to the `sb` string.
7. Convert the `sb` string to a `String` object and return it as the result of the `toJson` method.

In summary, the `toJson` method in the `Endpoint` class converts the properties `name`, `subject`, and `metadata` of the `Endpoint` object into a JSON string format.

The `toJson` method in the `io.nats.service.Endpoint` class is used to convert an `Endpoint` object into its JSON representation. 

The method creates a `StringBuilder` object to build the JSON string. It adds the values of three fields (`name`, `subject`, and `metadata`) using the `JsonUtils.addField` method, which appends the key-value pair to the `StringBuilder`. 

Finally, the `endJson` method is called to close the JSON syntax and convert the `StringBuilder` to a `String`. This JSON string represents the `Endpoint` object in a serialized format.

![sequence diagram](./images/io_nats_service_Endpoint_toJson.png)

## StatsResponse

**StatsResponse**

The `StatsResponse` class is an experimental API that extends the `ServiceResponse` class. It is designed to provide statistical response data and is subject to change.
## PingResponse

**PingResponse**

The `PingResponse` class is a subclass of `ServiceResponse`. It is part of an experimental API and may undergo changes.
