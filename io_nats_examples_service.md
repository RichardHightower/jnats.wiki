# io.nats.examples.service
![class diagram](./images/io_nats_examples_service.png)
## ServiceExample

**ServiceExample**

The `ServiceExample` class is an experimental API subject to change.
### public static void main(String[] args) throws IOException 
```java
public static void main(String[] args) throws IOException {
    Options options = new Options.Builder().server("nats://localhost:4222").errorListener(new ErrorListener() {
    }).build();
    try (Connection nc = Nats.connect(options)) {
        // endpoints can be created ahead of time
        // or created directly by the ServiceEndpoint builder.
        Endpoint epEcho = Endpoint.builder().name("EchoEndpoint").subject("echo").build();
        // Sort is going to be grouped. This will affect the actual subject
        Group sortGroup = new Group("sort");
        // 4 service endpoints. 3 in service 1, 1 in service 2
        // - We will reuse an endpoint definition, so we make it ahead of time
        // - For echo, we could have reused a handler as well, if we wanted to.
        ServiceEndpoint seEcho1 = ServiceEndpoint.builder().endpoint(epEcho).handler(// see below: handleEchoMessage below
        msg -> handleEchoMessage(nc, msg, "S1E")).statsDataSupplier(// see below: ExampleStatsDataSupplier
        new ExampleStatsDataSupplier()).build();
        ServiceEndpoint seEcho2 = ServiceEndpoint.builder().endpoint(epEcho).handler(msg -> handleEchoMessage(nc, msg, "S2E")).build();
        // you can make the Endpoint directly on the Service Endpoint Builder
        ServiceEndpoint seSort1A = ServiceEndpoint.builder().group(sortGroup).endpointName("SortEndpointAscending").endpointSubject("ascending").handler(msg -> handleSortAscending(nc, msg, "S1A")).build();
        // you can also make an endpoint with a constructor instead of a builder.
        Endpoint endSortD = new Endpoint("SortEndpointDescending", "descending");
        ServiceEndpoint seSort1D = ServiceEndpoint.builder().group(sortGroup).endpoint(endSortD).handler(msg -> handlerSortDescending(nc, msg, "S1D")).build();
        // Create the service from service endpoints.
        Service service1 = new ServiceBuilder().connection(nc).name("Service1").description(// optional
        "Service1 Description").version("0.0.1").addServiceEndpoint(seEcho1).addServiceEndpoint(seSort1A).addServiceEndpoint(seSort1D).build();
        Service service2 = new ServiceBuilder().connection(nc).name("Service2").version("0.0.1").addServiceEndpoint(// another of the echo type
        seEcho2).build();
        System.out.println("\n" + service1);
        System.out.println("\n" + service2);
        // ----------------------------------------------------------------------------------------------------
        // Start the services
        // ----------------------------------------------------------------------------------------------------
        CompletableFuture<Boolean> serviceStoppedFuture1 = service1.startService();
        CompletableFuture<Boolean> serviceStoppedFuture2 = service2.startService();
        // ----------------------------------------------------------------------------------------------------
        // Call the services
        // ----------------------------------------------------------------------------------------------------
        System.out.println();
        String request = null;
        for (int x = 1; x <= 9; x++) {
            // run ping a few times to see it hit different services
            request = randomText();
            String subject = "echo";
            CompletableFuture<Message> reply = nc.request(subject, request.getBytes());
            String response = new String(reply.get().getData());
            System.out.println(x + ". Called " + subject + " with [" + request + "] Received " + response);
        }
        // sort subjects are formed this way because the endpoints have groups
        String subject = "sort.ascending";
        CompletableFuture<Message> reply = nc.request(subject, request.getBytes());
        String response = new String(reply.get().getData());
        System.out.println("1. Called " + subject + " with [" + request + "] Received " + response);
        subject = "sort.descending";
        reply = nc.request(subject, request.getBytes());
        response = new String(reply.get().getData());
        System.out.println("1. Called " + subject + " with [" + request + "] Received " + response);
        // ----------------------------------------------------------------------------------------------------
        // discovery
        // ----------------------------------------------------------------------------------------------------
        Discovery discovery = new Discovery(nc, 1000, 3);
        // ----------------------------------------------------------------------------------------------------
        // ping discover variations
        // ----------------------------------------------------------------------------------------------------
        List<PingResponse> pingResponses = discovery.ping();
        printDiscovery("Ping", "[All]", pingResponses);
        pingResponses = discovery.ping("Service1");
        printDiscovery("Ping", "Service1", pingResponses);
        pingResponses = discovery.ping("Service2");
        printDiscovery("Ping", "Service2", pingResponses);
        // ----------------------------------------------------------------------------------------------------
        // info discover variations
        // ----------------------------------------------------------------------------------------------------
        List<InfoResponse> infoResponses = discovery.info();
        printDiscovery("Info", "[All]", infoResponses);
        infoResponses = discovery.info("Service1");
        printDiscovery("Info", "Service1", infoResponses);
        infoResponses = discovery.info("Service2");
        printDiscovery("Info", "Service2", infoResponses);
        // ----------------------------------------------------------------------------------------------------
        // stats discover variations
        // ----------------------------------------------------------------------------------------------------
        List<StatsResponse> statsResponseList = discovery.stats();
        printDiscovery("Stats", "[All]", statsResponseList);
        statsResponseList = discovery.stats("Service1");
        // will show echo without data decoder
        printDiscovery("Stats", "Service1", statsResponseList);
        statsResponseList = discovery.stats("Service2");
        printDiscovery("Stats", "Service2", statsResponseList);
        // ----------------------------------------------------------------------------------------------------
        // stop the service
        // ----------------------------------------------------------------------------------------------------
        service1.stop();
        service2.stop();
        // stopping the service will complete the futures received when starting the service
        System.out.println("\nService 1 stopped ? " + serviceStoppedFuture1.get(1, TimeUnit.SECONDS));
        System.out.println("Service 2 stopped ? " + serviceStoppedFuture2.get(2, TimeUnit.SECONDS));
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `ServiceExample` class performs the following steps:

1. Create an instance of the `Options` class with the server URL and an empty `ErrorListener`.
2. Establish a connection to the NATS server using the options.
3. Create an endpoint called "EchoEndpoint" with the subject "echo".
4. Create a group called "sort".
5. Create two service endpoints: `seEcho1` and `seEcho2`. Both endpoints use the "EchoEndpoint" and have different message handlers.
6. Create two more service endpoints: `seSort1A` and `seSort1D`. They belong to the "sort" group and handle messages with specific subjects.
7. Create two `Service` instances, `service1` and `service2`, with their respective service endpoints.
8. Print the information of the created services.
9. Start the services asynchronously and store the futures in `serviceStoppedFuture1` and `serviceStoppedFuture2`.
10. Make several requests to the "echo" subject and print the responses.
11. Make requests to the "sort.ascending" and "sort.descending" subjects and print the responses.
12. Create a `Discovery` instance using the NATS connection and set the timeout and number of attempts.
13. Perform discovery actions (`ping`, `info`, and `stats`) on the services and print the responses.
14. Stop the services.
15. Print whether each service has stopped or not based on the futures' results.

The `main` method in the `ServiceExample` class is responsible for setting up and running a service using NATS messaging. 

Here's a breakdown of what the method does:

1. It creates an options object for connecting to the NATS server.
2. It establishes a connection to the NATS server.
3. It creates service endpoints and groups for handling different types of requests.
4. It builds the services using the service endpoints.
5. It starts the services.
6. It calls the services multiple times with different requests and prints the responses.
7. It performs service discovery operations, such as pinging and retrieving service information and statistics.
8. It stops the services.

The method handles exceptions and prints any stack traces if an error occurs.

![sequence diagram](./images/io_nats_examples_service_ServiceExample_main.png)

### private static void handlerSortDescending(Connection nc, ServiceMessage smsg, String handlerId) 
```java
private static void handlerSortDescending(Connection nc, ServiceMessage smsg, String handlerId) {
    byte[] data = smsg.getData();
    Arrays.sort(data);
    int len = data.length;
    byte[] descending = new byte[len];
    for (int x = 0; x < len; x++) {
        descending[x] = data[len - x - 1];
    }
    smsg.respond(nc, replyBody("sort_descending", descending, handlerId));
}
```
The `handlerSortDescending` method is a private static method defined in the `io.nats.examples.service.ServiceExample` class. It takes three parameters: `Connection nc`, `ServiceMessage smsg`, and `String handlerId`. 

Here is a step-by-step description of what the `handlerSortDescending` method is doing based on its body:

1. Obtain the data from the `ServiceMessage` object by calling the `getData()` method. This data is assumed to be an array of bytes.
2. Sort the data in ascending order using the `Arrays.sort()` method.
3. Determine the length of the sorted data array by calling the `length` property on the `data` array.
4. Declare a new byte array called `descending` with the same length as the sorted data array.
5. Iterate over each element in the sorted data array using a for loop. Inside the loop:
    - Calculate the index of the corresponding element in the descending array by subtracting the current index from the length of the data array and subtracting 1.
    - Assign the value of the current element in the sorted data array to the corresponding index in the descending array.
6. Call the `respond()` method on the `smsg` object, passing the `Connection` object `nc`, the reply body created using the `replyBody()` method with the arguments "sort_descending", the descending data, and the `handlerId` string.

Overall, the `handlerSortDescending` method receives a data array in the `ServiceMessage` object, sorts it in ascending order, creates a new array with the same length, but with the elements in descending order, and then responds to the message with the sorted descending data.

The `handlerSortDescending` method is a private static method defined in the `ServiceExample` class. Its purpose is to sort the data contained in the `ServiceMessage` object in descending order and send a response using the provided NATS connection (`nc`) and the specified `handlerId`.

Here is a breakdown of the steps performed by the method:

1. The method starts by retrieving the data from the `ServiceMessage` object.
2. It then sorts the data using the `Arrays.sort()` method, arranging it in ascending order.
3. Next, the method creates a new byte array called `descending` with the same length as the data array.
4. It iterates through the sorted data array and assigns the values to the `descending` array in reverse order, effectively sorting the data in descending order.
5. Finally, the method responds to the message using the `respond()` method of the `ServiceMessage` object, passing in the NATS connection, a reply body containing the sorted data, and the `handlerId`.

Overall, the `handlerSortDescending` method takes in a message, sorts its data in descending order, and sends a response with the sorted data.

![sequence diagram](./images/io_nats_examples_service_ServiceExample_handlerSortDescending.png)

### @SuppressWarnings("rawtypes")
private static void printDiscovery(String action, String label, List objects) 
```java
@SuppressWarnings("rawtypes")
private static void printDiscovery(String action, String label, List objects) {
    System.out.println("\n" + action + " " + label);
    for (Object o : objects) {
        System.out.println("  " + o);
    }
}
```
The `printDiscovery` method is defined in the `ServiceExample` class in the `io.nats.examples.service` package. It is a private method that takes three parameters: `action`, `label`, and `objects`. The body of the method is as follows:

```java
@SuppressWarnings("rawtypes")
private static void printDiscovery(String action, String label, List objects) {
    System.out.println("
" + action + " " + label);
    for (Object o : objects) {
        System.out.println("  " + o);
    }
}
```

Here is a step-by-step description of what this method does:

1. Declares a private method called `printDiscovery` with a return type of `void`.
2. The method is annotated with `@SuppressWarnings("rawtypes")`, which indicates that unchecked type operations will be suppressed within this method.
3. The method takes three parameters: `action`, `label`, and `objects`. The `action` parameter represents the action being performed, the `label` parameter represents a label for the action, and the `objects` parameter is a list of objects.
4. Prints a new line character to the console.
5. Prints the `action` and `label` variables to the console.
6. Starts a for-each loop that iterates over each object in the `objects` list.
7. Prints each object in the `objects` list preceded by two spaces to the console.
8. The method execution ends.

The method `printDiscovery` in the `ServiceExample` class is a private method that takes three parameters: `action` (a String), `label` (a String), and `objects` (a List of type Object). 

This method is used to print a formatted output on the console, displaying the values of `action` and `label` followed by the elements in the `objects` list. The `@SuppressWarnings("rawtypes")` annotation suppresses unchecked warnings for the generic type in the method signature.

The method first prints a new line, followed by the values of `action` and `label` concatenated as a string. Then, using a for-each loop, it iterates over each element in the `objects` list and prints them on a new line, prefixed with two spaces for indentation.

![sequence diagram](./images/io_nats_examples_service_ServiceExample_printDiscovery.png)

