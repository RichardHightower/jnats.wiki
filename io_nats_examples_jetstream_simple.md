# io.nats.examples.jetstream.simple
![class diagram](./images/io_nats_examples_jetstream_simple.png)
## MessageConsumerExample

**MessageConsumerExample**

The `MessageConsumerExample` class is a public class that is used to demonstrate simplified message consumption with a handler. This simplification is experimental and subject to change.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        JetStream js = nc.jetStream();
        createOrReplaceStream(nc.jetStreamManagement(), STREAM, SUBJECT);
        // publishing so there are lots of messages
        System.out.println("Publishing...");
        publish(js, SUBJECT, MESSAGE_TEXT, 2500);
        // get stream context, create consumer and get the consumer context
        StreamContext streamContext;
        ConsumerContext consumerContext;
        try {
            streamContext = nc.streamContext(STREAM);
            streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build());
            consumerContext = streamContext.consumerContext(CONSUMER_NAME);
        } catch (JetStreamApiException | IOException e) {
            // JetStreamApiException:
            //      the stream or consumer did not exist
            // IOException:
            //      likely a connection problem
            return;
        }
        CountDownLatch latch = new CountDownLatch(1);
        AtomicInteger atomicCount = new AtomicInteger();
        long start = System.nanoTime();
        MessageHandler handler = msg -> {
            msg.ack();
            int count = atomicCount.incrementAndGet();
            if (count % REPORT_EVERY == 0) {
                report("Handler", start, count);
            }
            if (count == STOP_COUNT) {
                latch.countDown();
            }
        };
        // create the consumer then use it
        try {
            MessageConsumer consumer = consumerContext.consume(handler);
            latch.await();
            // once the consumer is stopped, the client will drain messages
            System.out.println("Stop the consumer...");
            consumer.stop(1000);
            // enough for messages to drain after stop
            Thread.sleep(1000);
        } catch (JetStreamApiException | IOException e) {
            // JetStreamApiException:
            //      1. the stream or consumer did not exist
            //      2. api calls under the covers theoretically this could fail, but practically it won't.
            // IOException:
            //      likely a connection problem
            System.err.println("Exception should be handled properly, just exiting here.");
            System.exit(-1);
        } catch (Exception e) {
            // this is from the FetchConsumer being AutoCloseable, but should never be called
            // as work inside the close is already guarded by try/catch
            System.err.println("Exception should be handled properly, just exiting here.");
            System.exit(-1);
        }
        report("Final", start, atomicCount.get());
    } catch (IOException | InterruptedException ioe) {
        // IOException:
        //      problem making the connection
        // InterruptedException:
        //      thread interruption in the body of the example
    }
}
```
The `main` method in the `MessageConsumerExample` class follows the following steps:

1. Create an `Options` object specifying the NATS server to connect to.
    ```java
    Options options = Options.builder().server(SERVER).build();
    ```

2. Establish a connection to the NATS server using the specified options.
    ```java
    try (Connection nc = Nats.connect(options)) {
    ```

3. Create a `JetStream` object for interacting with JetStream.
    ```java
    JetStream js = nc.jetStream();
    ```

4. Use the JetStream Management API to create or replace a stream with the specified name and subject.
    ```java
    createOrReplaceStream(nc.jetStreamManagement(), STREAM, SUBJECT);
    ```

5. Publish a large number of messages to the specified subject.
    ```java
    System.out.println("Publishing...");
    publish(js, SUBJECT, MESSAGE_TEXT, 2500);
    ```

6. Get the stream context and create a consumer with the specified durable name.
    ```java
    streamContext = nc.streamContext(STREAM);
    streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build());
    ```

7. Get the consumer context for the created consumer.
    ```java
    consumerContext = streamContext.consumerContext(CONSUMER_NAME);
    ```

8. Initialize a `CountDownLatch` and an `AtomicInteger` counter.
    ```java
    CountDownLatch latch = new CountDownLatch(1);
    AtomicInteger atomicCount = new AtomicInteger();
    ```

9. Capture the start time and define a `MessageHandler` to handle received messages.
    ```java
    long start = System.nanoTime();
    MessageHandler handler = msg -> {
        // Acknowledge the message
        msg.ack();

        // Increment the counter and report progress at regular intervals
        int count = atomicCount.incrementAndGet();
        if (count % REPORT_EVERY == 0) {
            report("Handler", start, count);
        }

        // If the desired number of messages is received, release the latch
        if (count == STOP_COUNT) {
            latch.countDown();
        }
    };
    ```

10. Consume messages from the consumer using the defined message handler.
    ```java
    MessageConsumer consumer = consumerContext.consume(handler);
    ```

11. Wait for the latch to be released, indicating that the desired number of messages has been received.
    ```java
    latch.await();
    ```

12. Stop the consumer, allowing for any remaining messages to drain.
    ```java
    consumer.stop(1000);
    Thread.sleep(1000);
    ```

13. Handle any exceptions that may occur during consumer creation or usage. Print an error message and exit the application.
    ```java
    } catch (JetStreamApiException | IOException e) {
        System.err.println("Exception should be handled properly, just exiting here.");
        System.exit(-1);
    } catch (Exception e) {
        System.err.println("Exception should be handled properly, just exiting here.");
        System.exit(-1);
    }
    ```

14. Report the final count of received messages.
    ```java
    report("Final", start, atomicCount.get());
    ```

15. Handle any exceptions that may occur during the connection establishment or thread interruption. Print an error message.
    ```java
    } catch (IOException | InterruptedException ioe) {
        System.err.println("Exception should be handled properly, just exiting here.");
    }
    ```

The `main` method in the `MessageConsumerExample` class is a starting point for executing the example code. 

This method performs the following steps:

1. Establishes a connection to the NATS server using the provided options.
2. Retrieves the JetStream instance from the connection.
3. Creates or replaces a stream and its subject using the JetStream management API.
4. Publishes a specified number of messages to the subject.
5. Retrieves the stream context and creates a consumer with the specified consumer configuration.
6. Retrieves the consumer context for the created consumer.
7. Sets up a message handler to process incoming messages from the consumer.
8. Calls the consume method on the consumer context to start consuming messages.
9. Waits for a predetermined number of messages to be processed before stopping the consumer.
10. Stops the consumer and waits for messages to drain after stopping.
11. Prints a final report showing the start time, number of messages processed, and elapsed time.
12. Handles potential exceptions related to JetStream API, IO operations, and unexpected situations.

Overall, this method demonstrates how to consume messages from a JetStream stream using NATS.
## FetchBytesExample

**FetchBytesExample**

The `FetchBytesExample` class demonstrates simplified fetch functionality. It shows an experimental and subject-to-change approach to fetch bytes.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        // bytes don't work before server v2.9.1
        if (nc.getServerInfo().isOlderThanVersion("2.9.1")) {
            return;
        }
        JetStreamManagement jsm = nc.jetStreamManagement();
        JetStream js = nc.jetStream();
        // set's up the stream and publish data
        createOrReplaceStream(jsm, STREAM, SUBJECT);
        publish(js, SUBJECT, MESSAGE_TEXT, MESSAGES);
        // Different max bytes sizes demonstrate expiration behavior
        // A. max bytes is reached before message count
        //    Each test message consumeByteCount is 138
        simpleFetch(nc, js, "A", 0, 1000);
        // B. fetch max messages is reached before byte count
        //    Each test message consumeByteCount is 131 or 134
        simpleFetch(nc, js, "B", 10, 2000);
        // C. fewer bytes available than the byte count
        //    Each test message consumeByteCount is 138, 140 or 141
        simpleFetch(nc, js, "C", 0, 4000);
    } catch (IOException ioe) {
        // problem making the connection or
    } catch (InterruptedException e) {
        // thread interruption in the body of the example
    }
}
```
The `main` method in the `FetchBytesExample` class is performing the following steps:

1. It creates an `Options` object with the NATS server address specified.
2. It establishes a connection to the NATS server using the `Nats.connect()` method, using the options created in step 1.
3. It checks the server version of the connected NATS server using `nc.getServerInfo().isOlderThanVersion("2.9.1")`. If the server version is older than "2.9.1", the method returns without performing any further actions.
4. It retrieves the JetStream management object and the JetStream object from the connection using `nc.jetStreamManagement()` and `nc.jetStream()` methods respectively.
5. It calls the `createOrReplaceStream` method to set up the stream and publish data to it, passing the JetStreamManagement object, stream name, and subject as parameters.
6. It calls the `publish` method to publish a message to the specified subject on the stream, passing the JetStream object, subject, message text, and number of messages as parameters.
7. It calls the `simpleFetch` method three times with different parameters to perform fetch operations on the stream. The `simpleFetch` method takes the NATS connection, JetStream, a fetch ID, max messages, and max bytes as parameters.
   - The first `simpleFetch` call is labeled as "A" and sets max messages to 0 and max bytes to 1000.
   - The second `simpleFetch` call is labeled as "B" and sets max messages to 10 and max bytes to 2000.
   - The third `simpleFetch` call is labeled as "C" and sets max messages to 0 and max bytes to 4000.
8. It handles potential exceptions that may occur during the process of establishing the connection or due to thread interruption within the example.

Please note that some details of the implementation, such as the definitions of the `createOrReplaceStream`, `publish`, and `simpleFetch` methods, are not provided in the original code snippet. However, based on the usage within the `main` method, it can be inferred that these methods are responsible for setting up the stream, publishing messages to it, and performing fetch operations, respectively.

The `main` method in the `FetchBytesExample` class is a Java entry point for a program that demonstrates fetching messages of different sizes using NATS JetStream. 

The method establishes a connection to a NATS server, checks the server version, and then initializes the JetStream management and JetStream objects. It sets up a stream and publishes data to it.

The method then performs three types of fetch operations:
1. Fetching messages until a maximum byte size is reached before the message count. Each test message consumes 138 bytes.
2. Fetching messages until a maximum message count is reached before the byte count. Each test message consumes 131 or 134 bytes.
3. Fetching messages when there are fewer bytes available than the specified byte count. Each test message consumes 138, 140, or 141 bytes.

Any exceptions that occur during the execution of the method are caught and handled accordingly.
### private static void simpleFetch(Connection nc, JetStream js, String label, int maxMessages, int maxBytes) 
```java
private static void simpleFetch(Connection nc, JetStream js, String label, int maxMessages, int maxBytes) {
    String consumerName = generateConsumerName(maxMessages, maxBytes);
    // get stream context, create consumer and get the consumer context
    StreamContext streamContext;
    ConsumerContext consumerContext;
    try {
        streamContext = nc.streamContext(STREAM);
        consumerContext = streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(consumerName).build());
    } catch (JetStreamApiException | IOException e) {
        // JetStreamApiException:
        //      the stream or consumer did not exist
        // IOException:
        //      likely a connection problem
        return;
    }
    // Custom FetchConsumeOptions
    FetchConsumeOptions.Builder builder = FetchConsumeOptions.builder().expiresIn(EXPIRES_SECONDS * 1000);
    if (maxMessages == 0) {
        builder.maxBytes(maxBytes);
    } else {
        builder.max(maxBytes, maxMessages);
    }
    FetchConsumeOptions fetchConsumeOptions = builder.build();
    printExplanation(label, consumerName, maxMessages, maxBytes);
    // create the consumer then use it
    int receivedMessages = 0;
    long receivedBytes = 0;
    long start = System.currentTimeMillis();
    try (FetchConsumer consumer = consumerContext.fetch(fetchConsumeOptions)) {
        Message msg = consumer.nextMessage();
        while (msg != null) {
            msg.ack();
            receivedMessages++;
            receivedBytes += msg.consumeByteCount();
            if (receivedBytes >= maxBytes || receivedMessages == maxMessages) {
                msg = null;
            } else {
                msg = consumer.nextMessage();
            }
        }
    } catch (JetStreamApiException | JetStreamStatusCheckedException | IOException | InterruptedException e) {
        // JetStreamApiException:
        //      api calls under the covers theoretically this could fail, but practically it won't.
        // JetStreamStatusCheckedException:
        //      Either the consumer was deleted in the middle
        //      of the pull or there is a new status from the
        //      server that this client is not aware of
        // IOException:
        //      likely a connection problem
        // InterruptedException:
        //      developer interrupted this thread?
        System.err.println("Exception should be handled properly, just exiting here.");
        System.exit(-1);
    } catch (Exception e) {
        // this is from the FetchConsumer being AutoCloseable, but should never be called
        // as work inside the close is already guarded by try/catch
        System.err.println("Exception should be handled properly, just exiting here.");
        System.exit(-1);
    }
    long elapsed = System.currentTimeMillis() - start;
    printSummary(receivedMessages, receivedBytes, elapsed);
}
```
# Method: simpleFetch

This method is defined in the `io.nats.examples.jetstream.simple.FetchBytesExample` class and is used to fetch messages from a JetStream stream.

## Parameters
- `nc`: A connection to the NATS server.
- `js`: The JetStream instance.
- `label`: A label used for printing information.
- `maxMessages`: The maximum number of messages to fetch.
- `maxBytes`: The maximum number of bytes to fetch.

## Steps

1. Generate a unique consumer name based on the `maxMessages` and `maxBytes` values.
2. Get the stream context using the NATS connection.
3. Create or update a consumer using the generated consumer name.
4. If there is an exception during the stream context or consumer creation, handle the exception (e.g., if the stream or consumer does not exist or there is a connection problem) and return.
5. Create a `FetchConsumeOptions` builder with an expiration time.
6. Based on the `maxMessages` value, set either the maximum bytes or both the maximum bytes and maximum messages in the builder.
7. Build the `FetchConsumeOptions`.
8. Print an explanation of the label, consumer name, maxMessages, and maxBytes.
9. Initialize variables for tracking the received messages and bytes, and start the timer.
10. Inside a try-with-resources block, create a fetch consumer using the consumer context and the fetch consume options.
11. Fetch the next message from the consumer and iterate until there are no more messages, or the maximum bytes or maximum messages have been reached.
12. Acknowledge each message received.
13. Update the counters for received messages and bytes.
14. If the maximum bytes or maximum messages criteria have been met, set the message to null to exit the loop. Otherwise, fetch the next message.
15. Handle exceptions that may occur during message fetching (e.g., JetStreamApiException, JetStreamStatusCheckedException, IOException, InterruptedException). Print an error message and exit the application if an exception occurs.
16. Calculate the elapsed time.
17. Print a summary of the received messages, received bytes, and elapsed time.

Note: The method assumes that appropriate error handling and logging mechanisms are in place. The printing and exiting code inside the catch blocks is for illustrative purposes only and may not be suitable for a production environment.

The `simpleFetch` method is used to fetch messages from a given JetStream consumer. It first generates a unique consumer name, then it gets the stream context and creates or updates the consumer. 

The method then builds custom options for fetching and consuming the messages, based on the maximum number of messages and maximum bytes specified. It prints an explanation of the fetch operation, including the consumer name, maximum messages, and maximum bytes.

Next, it creates a fetch consumer and retrieves the first message using the `nextMessage` method. It iterates through the messages, acknowledging each one, and keeping track of the number of received messages and consumed bytes. The iteration continues until the maximum bytes or maximum messages limit is reached.

If any exceptions occur during the fetch and consume process, such as a connection problem or interruptions, the method prints an error message and exits. Finally, it calculates and prints the summary of received messages, consumed bytes, and elapsed time.

![sequence diagram](./images/io_nats_examples_jetstream_simple_FetchBytesExample_simpleFetch.png)

### private static String generateConsumerName(int maxMessages, int maxBytes) 
```java
private static String generateConsumerName(int maxMessages, int maxBytes) {
    if (maxMessages == 0) {
        return CONSUMER_NAME_PREFIX + "-" + maxBytes + "-bytes-unlimited-messages";
    }
    return CONSUMER_NAME_PREFIX + "-" + maxBytes + "-bytes-" + maxMessages + "-messages";
}
```
The method `generateConsumerName` in the `FetchBytesExample` class is responsible for generating a consumer name based on the given `maxMessages` and `maxBytes` parameters.

Here is a step-by-step description of what this method does:

1. It takes two parameters as input: `maxMessages` (an integer representing the maximum number of messages) and `maxBytes` (an integer representing the maximum number of bytes).

2. It checks if the value of `maxMessages` is equal to 0. If it is, it means that there is no limit on the number of messages.

3. If `maxMessages` is equal to 0, the method returns a string concatenation of three substrings:
   - The constant `CONSUMER_NAME_PREFIX` (a specific prefix defined elsewhere in the code).
   - The `maxBytes` parameter (converted to a string).
   - The string `-bytes-unlimited-messages`.

4. If `maxMessages` is not equal to 0, it means that there is a limit on the number of messages.

5. In this case, the method returns a string concatenation of four substrings:
   - The constant `CONSUMER_NAME_PREFIX`.
   - The `maxBytes` parameter (converted to a string).
   - The string `-bytes`.
   - The `maxMessages` parameter (converted to a string) followed by the string `-messages`.

This method essentially generates a consumer name by combining the `CONSUMER_NAME_PREFIX` with the provided `maxMessages` and `maxBytes` parameters, indicating the limits on messages and bytes.

The method `generateConsumerName` is a private static method defined in the class `FetchBytesExample` in the package `io.nats.examples.jetstream.simple`. 

This method takes two parameters: `maxMessages` and `maxBytes`. 

The purpose of this method is to generate a consumer name based on the provided parameters. 

If the `maxMessages` parameter is 0, the method will return a consumer name in the format of `<CONSUMER_NAME_PREFIX>-<maxBytes>-bytes-unlimited-messages`. 

If the `maxMessages` parameter is not 0, the method will return a consumer name in the format of `<CONSUMER_NAME_PREFIX>-<maxBytes>-bytes-<maxMessages>-messages`.

![sequence diagram](./images/io_nats_examples_jetstream_simple_FetchBytesExample_generateConsumerName.png)

### private static void printExplanation(String label, String name, int maxMessages, int maxBytes) 
```java
private static void printExplanation(String label, String name, int maxMessages, int maxBytes) {
    System.out.println("--------------------------------------------------------------------------------");
    System.out.println(label + ". " + name);
    switch(label) {
        case "A":
            System.out.println("=== Max bytes (" + maxBytes + ") threshold will be met since the next message would put the byte count over " + maxBytes + " bytes");
            System.out.println("=== nextMessage() will return null when consume is done.");
            break;
        case "B":
            System.out.println("=== Fetch max messages (" + maxMessages + ") will be reached before max bytes (" + maxBytes + ")");
            System.out.println("=== nextMessage() will return null when consume is done");
            break;
        case "C":
            System.out.println("=== Max bytes (" + maxBytes + ") is larger than available bytes (about 2700).");
            System.out.println("=== FetchConsumeOption \"expires in\" is " + EXPIRES_SECONDS + " seconds.");
            System.out.println("=== nextMessage() blocks until expiration when there are no messages available, then returns null.");
            break;
    }
}
```## NextExample

**NextExample**

The **NextExample** class is a public class that demonstrates simplified next functionality. This example showcases how to use the simplified next feature, which is experimental and subject to change.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        JetStream js = nc.jetStream();
        createOrReplaceStream(nc.jetStreamManagement(), STREAM, SUBJECT);
        // get stream context, create consumer and get the consumer context
        StreamContext streamContext;
        ConsumerContext consumerContext;
        try {
            streamContext = nc.streamContext(STREAM);
            consumerContext = streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build());
        } catch (JetStreamApiException | IOException e) {
            // JetStreamApiException:
            //      the stream or consumer did not exist
            // IOException:
            //      likely a connection problem
            return;
        }
        int count = 20;
        // Simulate messages coming in
        Thread t = new Thread(() -> {
            int sleep = 2000;
            boolean down = true;
            for (int x = 1; x <= count; x++) {
                try {
                    Thread.sleep(sleep);
                    if (down) {
                        sleep -= 200;
                        down = sleep > 0;
                    } else {
                        sleep += 200;
                    }
                    js.publish(SUBJECT, ("message-" + x).getBytes());
                } catch (JetStreamApiException | IOException | InterruptedException e) {
                    // JetStreamApiException:
                    //      The "publish" somehow was rejected by the server.
                    //      Unlikely w/o publish option expectations.
                    // IOException:
                    //      likely a connection problem
                    // InterruptedException:
                    //      developer interrupted this thread?
                    throw new RuntimeException(e);
                }
            }
        });
        t.start();
        int received = 0;
        while (received < count) {
            try {
                long start = System.currentTimeMillis();
                Message m = consumerContext.next(1000);
                long elapsed = System.currentTimeMillis() - start;
                if (m == null) {
                    System.out.println("Waited " + elapsed + "ms for message, got null");
                } else {
                    ++received;
                    m.ack();
                    System.out.println("Waited " + elapsed + "ms for message, got " + new String(m.getData()));
                }
            } catch (JetStreamApiException | JetStreamStatusCheckedException | IOException | InterruptedException e) {
                // JetStreamApiException:
                //      api calls under the covers theoretically this could fail, but practically it won't.
                // JetStreamStatusCheckedException:
                //      Either the consumer was deleted in the middle
                //      of the pull or there is a new status from the
                //      server that this client is not aware of
                // IOException:
                //      likely a connection problem
                // InterruptedException:
                //      developer interrupted this thread?
                return;
            }
        }
        t.join();
    } catch (IOException | InterruptedException ioe) {
        // IOException:
        //      problem making the connection
        // InterruptedException:
        //      thread interruption in the body of the example
    }
}
```
The `main` method in class `io.nats.examples.jetstream.simple.NextExample` performs the following steps:

1. Create an `Options` object and set the NATS server address.
2. Connect to the NATS server using the options from step 1.
3. Get the `JetStream` object from the connection.
4. Call the `createOrReplaceStream` method to create or replace a stream with the specified name and subject.
5. Get the stream context and create or update a consumer with the specified name.
6. Start a new thread to simulate incoming messages. This thread will publish messages to the specified subject with a sleep interval that varies.
7. Initialize a variable `received` to keep track of the number of received messages.
8. Enter a loop to receive messages until the desired count is reached.
   a. Get the next message from the consumer context with a timeout of 1 second.
   b. If no message is received (`m == null`), print a message indicating that no message was received.
   c. If a message is received, increment the `received` count, acknowledge the message, and print the message content.
   d. Handle exceptions related to the JetStream API, JetStream status, I/O, or interruption by returning from the method.
9. Wait for the message simulation thread to complete.
10. Handle exceptions related to I/O or interruption by returning from the method.

The `main` method in the class `NextExample` is a program that demonstrates how to use NATS JetStream to publish and consume messages from a stream. 

- It starts by creating a connection to the NATS server using the provided options.
- It then creates or replaces a stream and sets up a consumer for that stream.
- It simulates incoming messages by publishing 20 messages to the stream at varying intervals.
- It creates a thread that consumes messages from the stream.
- The program continues to consume messages until it has received a total of 20 messages.
- Each consumed message is acknowledged and printed to the console.
- Finally, the program waits for the consuming thread to finish and closes the connection to the NATS server.

![sequence diagram](./images/io_nats_examples_jetstream_simple_NextExample_main.png)

## Utils

**Utils**

Utils class is a public class that provides utility methods and functions for general use. It encapsulates commonly used operations and functionalities, making them easily accessible and reusable throughout the application. By using the Utils class, software engineers can streamline their development process and avoid writing redundant code. This class serves as a central hub for various utility methods, enhancing code organization and helping to promote best practices in software engineering.
### public static void createOrReplaceStream(JetStreamManagement jsm, String stream, String subject) 
```java
public static void createOrReplaceStream(JetStreamManagement jsm, String stream, String subject) {
    // in case the stream was here before, we want a completely new one
    try {
        jsm.deleteStream(stream);
    } catch (Exception ignore) {
    }
    try {
        jsm.addStream(StreamConfiguration.builder().name(stream).storageType(StorageType.Memory).subjects(subject).build());
    } catch (Exception e) {
        System.err.println("Fatal error, cannot create stream.");
        System.exit(-1);
    }
}
```
The method `createOrReplaceStream` is used to create or replace a JetStream stream using the provided parameters.

1. Start by deleting the stream if it already exists. This is done to ensure that a completely new stream is created. If the stream deletion fails (due to an exception), it is ignored and the method continues.

2. Then, attempt to add a new stream with the specified name, storage type, and subjects. The stream is configured using a `StreamConfiguration` object, which is built using the provided parameters.

   - The `name` parameter specifies the name of the stream.
   - The `storageType` parameter indicates the type of storage to be used for the stream. In this case, it is set to `StorageType.Memory`, meaning that the stream will be stored in memory.
   - The `subjects` parameter defines the subject that the stream will subscribe to.

   If an exception occurs while adding the stream, a "Fatal error, cannot create stream" error message is printed to the standard error stream, and the program exits with a status code of -1. This indicates that the stream creation failed.

Overall, the `createOrReplaceStream` method ensures that a new JetStream stream is created with the specified name, storage type, and subjects. If a stream with the same name already exists, it is deleted before creating the new stream.

The `createOrReplaceStream` method is a utility method in the `io.nats.examples.jetstream.simple.Utils` class that is used to create or replace a stream in JetStream. 

Here's a breakdown of what the method does:

1. It takes in three parameters: `jsm` (JetStreamManagement), `stream` (String), and `subject` (String).
2. If a stream with the same name as `stream` already exists, it is deleted using the `jsm.deleteStream` method. If an exception occurs during the deletion, it is ignored.
3. A new stream is then created using the `jsm.addStream` method. The stream is configured with the provided `stream` name, storage type as `Memory`, and the `subject` that the stream will subscribe to.
4. If an exception occurs during the stream creation, a fatal error message is printed to the standard error output, and the program exits with a non-zero status code (-1).

![sequence diagram](./images/io_nats_examples_jetstream_simple_Utils_createOrReplaceStream.png)

### public static void publish(JetStream js, String subject, String messageText, int count) 
```java
public static void publish(JetStream js, String subject, String messageText, int count) {
    try {
        for (int x = 1; x <= count; x++) {
            js.publish(subject, (messageText + "-" + x).getBytes());
        }
    } catch (Exception e) {
        System.err.println("Fatal error, publish failure.");
        System.exit(-1);
    }
}
```
The `publish` method in the `Utils` class, which is a static method, takes in four parameters: `js` (of type `JetStream`), `subject` (of type `String`), `messageText` (of type `String`), and `count` (of type `int`).

The purpose of the `publish` method is to publish a given message to a specific subject on the JetStream server multiple times, based on the value of `count`.

Here is a step-by-step description of what the method does:

1. Start a for loop that will iterate from `1` to `count`.
2. Inside the loop, concatenate the `messageText` with a hyphen (`-`) and the current value of `x`. This creates a unique message text for each iteration.
3. Convert the newly created message text to bytes using the `getBytes()` method.
4. Call the `js.publish(subject, messageBytes)` method, passing in the `subject` and the message bytes as arguments. This method publishes the message to the JetStream server.
5. Repeat steps 2-4 for each iteration of the loop, thus publishing `count` number of messages to the specified subject.
6. Catch any exceptions that may occur during the publishing process.
7. If an exception is caught, print an error message stating "Fatal error, publish failure."
8. Exit the program with a status code of `-1`.

The method `publish` in the `Utils` class is responsible for publishing messages to a specified subject using JetStream. 

The method takes the following parameters:
- `JetStream js`: an instance of the `JetStream` object that provides the functionality for publishing messages.
- `String subject`: the subject to which the messages should be published.
- `String messageText`: the text of the message to be published.
- `int count`: the number of times the message should be published.

The method uses a `for` loop to iterate `count` times. In each iteration, it publishes a message to the specified subject by calling the `publish` method of the `JetStream` object, passing the concatenated message text and the iteration number as the message payload.

If an exception occurs during the publishing process, the method catches the exception and prints a "Fatal error, publish failure" message to the standard error. It then calls `System.exit(-1)` to terminate the program.

![sequence diagram](./images/io_nats_examples_jetstream_simple_Utils_publish.png)

## FetchMessagesExample

**FetchMessagesExample**

The `FetchMessagesExample` class is a public class that demonstrates simplified fetch of messages. This simplification feature is still experimental and subject to change. By using this example, software engineers can learn how to fetch messages in a simplified manner.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        JetStreamManagement jsm = nc.jetStreamManagement();
        JetStream js = nc.jetStream();
        // set's up the stream and publish data
        createOrReplaceStream(jsm, STREAM, SUBJECT);
        publish(js, SUBJECT, MESSAGE_TEXT, MESSAGES);
        // Different fetch max messages demonstrate expiration behavior
        // A. equal number of messages to the fetch max messages
        simpleFetch(nc, js, "A", 20);
        // B. more messages than the fetch max messages
        simpleFetch(nc, js, "B", 10);
        // C. fewer messages than the fetch max messages
        simpleFetch(nc, js, "C", 40);
        // D. "fetch-consumer-40-messages" was created in 1C and has no messages available
        simpleFetch(nc, js, "D", 40);
    } catch (IOException ioe) {
        // problem making the connection or
    } catch (InterruptedException e) {
        // thread interruption in the body of the example
    }
}
```
The `main` method is defined in the `FetchMessagesExample` class in the package `io.nats.examples.jetstream.simple`. This method executes the following steps:

1. Create an `Options` object with the `SERVER` value and build it.
2. Establish a connection to the NATS server using the `Options` object.
3. Retrieve the JetStream management interface from the connection.
4. Retrieve the JetStream interface from the connection.
5. Call the `createOrReplaceStream` method to set up the stream and publish data to it.
6. Call the `publish` method to publish messages to the specified subject on the stream.
7. Call the `simpleFetch` method with different parameters to demonstrate different behaviors of the message fetching process:
   - Call the `simpleFetch` method with arguments "A" and 20 to fetch 20 messages from the stream (equal to the `fetch max` setting).
   - Call the `simpleFetch` method with arguments "B" and 10 to fetch 10 messages from the stream (more than the `fetch max` setting).
   - Call the `simpleFetch` method with arguments "C" and 40 to fetch 40 messages from the stream (fewer than the `fetch max` setting).
   - Call the `simpleFetch` method with arguments "D" and 40 to fetch 40 messages from the stream, where a specific consumer "fetch-consumer-40-messages" was created and has no messages available.
8. If an `IOException` occurs during the execution, handle it by catching the exception and executing the corresponding code.
9. If an `InterruptedException` occurs during the execution, handle it by catching the exception and executing the corresponding code.

The `main` method in the `FetchMessagesExample` class is a software function that demonstrates how to fetch messages from a JetStream in a NATS server. 

Here's a breakdown of what the method does:

1. Establishes a connection to the NATS server using the provided server options.
2. Retrieves the JetStream management and JetStream instances from the connection.
3. Sets up a stream and publishes some data to it.
4. Performs four different fetch operations to demonstrate different behaviors:
   - A. Fetches a maximum of 20 messages from the stream and prints them.
   - B. Fetches a maximum of 10 messages from the stream (less than the available messages).
   - C. Fetches a maximum of 40 messages from the stream (more than the available messages).
   - D. Attempts to fetch a maximum of 40 messages using a consumer that has no messages available.
5. Handles any IOException or InterruptedException that may occur during the execution of the code.

Note that the specific implementation details of the `createOrReplaceStream`, `publish`, and `simpleFetch` methods are not provided in the given code snippet.

![sequence diagram](./images/io_nats_examples_jetstream_simple_FetchMessagesExample_main.png)

### private static void simpleFetch(Connection nc, JetStream js, String label, int maxMessages) 
```java
private static void simpleFetch(Connection nc, JetStream js, String label, int maxMessages) {
    String consumerName = CONSUMER_NAME_PREFIX + "-" + maxMessages + "-messages";
    // get stream context, create consumer and get the consumer context
    StreamContext streamContext;
    ConsumerContext consumerContext;
    try {
        streamContext = nc.streamContext(STREAM);
        consumerContext = streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(consumerName).build());
    } catch (JetStreamApiException | IOException e) {
        // JetStreamApiException:
        //      the stream or consumer did not exist
        // IOException:
        //      likely a connection problem
        return;
    }
    // Custom FetchConsumeOptions
    FetchConsumeOptions fetchConsumeOptions = FetchConsumeOptions.builder().maxMessages(maxMessages).expiresIn(EXPIRES_SECONDS * 1000).build();
    printExplanation(label, consumerName, maxMessages);
    // create the consumer then use it
    int receivedMessages = 0;
    long start = System.currentTimeMillis();
    try (FetchConsumer consumer = consumerContext.fetch(fetchConsumeOptions)) {
        Message msg = consumer.nextMessage();
        while (msg != null) {
            msg.ack();
            if (++receivedMessages == maxMessages) {
                msg = null;
            } else {
                msg = consumer.nextMessage();
            }
        }
    } catch (JetStreamApiException | JetStreamStatusCheckedException | IOException | InterruptedException e) {
        // JetStreamApiException:
        //      api calls under the covers theoretically this could fail, but practically it won't.
        // JetStreamStatusCheckedException:
        //      Either the consumer was deleted in the middle
        //      of the pull or there is a new status from the
        //      server that this client is not aware of
        // IOException:
        //      likely a connection problem
        // InterruptedException:
        //      developer interrupted this thread?
        System.err.println("Exception should be handled properly, just exiting here.");
        System.exit(-1);
    } catch (Exception e) {
        // this is from the FetchConsumer being AutoCloseable, but should never be called
        // as work inside the close is already guarded by try/catch
        System.err.println("Exception should be handled properly, just exiting here.");
        System.exit(-1);
    }
    long elapsed = System.currentTimeMillis() - start;
    printSummary(receivedMessages, elapsed);
}
```
# Method Description - simpleFetch

The method `simpleFetch` is a static method defined in the `io.nats.examples.jetstream.simple.FetchMessagesExample` class. It takes four parameters: `nc` (Connection), `js` (JetStream), `label` (String), and `maxMessages` (int). 

### Steps:

1. Concatenate `maxMessages` with the string "-messages" to generate the `consumerName` variable.
2. Begin a try-catch block to handle potential exceptions.
3. Get the stream context using `nc.streamContext(STREAM)`.
4. Create or update a consumer using `streamContext.createOrUpdateConsumer()` with a durable consumer configuration that has the `consumerName`.
5. If any JetStreamApiException or IOException occurs during step 4, return from the method.
6. Create a custom `FetchConsumeOptions` object, specifying the `maxMessages` and an expiration time for the messages.
7. Print an explanation using `printExplanation` method, providing the `label`, `consumerName`, and `maxMessages`.
8. Initialize `receivedMessages` to 0 and `start` to the current system time (in milliseconds).
9. Use a try-with-resources block to instantiate a `FetchConsumer` by calling `consumerContext.fetch(fetchConsumeOptions)`.
10. Retrieve the next message from the `FetchConsumer` using `consumer.nextMessage()`.
11. Within a while loop, ack the message using `msg.ack()` and increment `receivedMessages`.
12. If `receivedMessages` reaches `maxMessages`, set `msg` to null to exit the loop.
13. Otherwise, call `consumer.nextMessage()` again to retrieve the next message.
14. Handle any JetStreamApiException, JetStreamStatusCheckedException, IOException, or InterruptedException that may occur during the message consumption. Print an error message and exit, if necessary.
15. Handle any other exception that may occur, print an error message and exit.
16. Calculate the time elapsed since `start` and assign it to the `elapsed` variable.
17. Print a summary using the `printSummary` method, providing `receivedMessages` and `elapsed`.

The `simpleFetch` method is responsible for fetching a specified number of messages from a JetStream stream using a consumer. 

Here are the steps performed by this method:
1. It constructs a consumer name based on the number of messages to be fetched.
2. It obtains the stream context and creates or updates a consumer within that context.
3. If any of the above steps fail due to exceptions, it outputs an error message and returns.
4. It constructs `FetchConsumeOptions` with the specified maximum number of messages to fetch and the expiration time for the consumer.
5. It creates a `FetchConsumer` using the consumer context and the fetch options.
6. It iteratively retrieves messages from the consumer and acknowledges them until the maximum number of messages is reached.
7. If any exceptions occur during these steps, it outputs an error message and exits the program.
8. It calculates the elapsed time and prints a summary of the received messages and the elapsed time.

Please note that this method assumes an active connection to a NATS server and requires the necessary dependencies for JetStream functionality.

![sequence diagram](./images/io_nats_examples_jetstream_simple_FetchMessagesExample_simpleFetch.png)

### private static void printExplanation(String label, String name, int maxMessages) 
```java
private static void printExplanation(String label, String name, int maxMessages) {
    System.out.println("--------------------------------------------------------------------------------");
    System.out.println(label + ". " + name);
    switch(label) {
        case "A":
        case "B":
            System.out.println("=== Fetch (" + maxMessages + ") is less than or equal to available messages (" + MESSAGES + ")");
            System.out.println("=== nextMessage() will return null when consume is done");
            break;
        case "C":
            System.out.println("=== Fetch (" + maxMessages + ") is larger than available messages (" + MESSAGES + ")");
            System.out.println("=== FetchConsumeOption \"expires in\" is " + EXPIRES_SECONDS + " seconds.");
            System.out.println("=== nextMessage() blocks until expiration when there are no messages available, then returns null.");
            break;
        case "D":
            System.out.println("=== Fetch (" + maxMessages + ") is larger than available messages (0)");
            System.out.println("=== FetchConsumeOption \"expires in\" is " + EXPIRES_SECONDS + " seconds.");
            System.out.println("=== nextMessage() blocks until expiration when there are no messages available, then returns null.");
            break;
    }
}
```## ContextExample

**ContextExample**

The `ContextExample` class is designed to provide a demonstration of simplified contexts. It should be noted that the simplification feature is experimental and may be subject to change in future versions.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        JetStream js = nc.jetStream();
        createOrReplaceStream(nc.jetStreamManagement(), STREAM, SUBJECT);
        // get a stream context from the connection
        StreamContext streamContext = nc.streamContext(STREAM);
        System.out.println("S1. " + streamContext.getStreamInfo());
        // get a stream context from the connection, supplying custom JetStreamOptions
        streamContext = nc.streamContext(STREAM, JetStreamOptions.builder().build());
        System.out.println("S2. " + streamContext.getStreamInfo());
        // get a stream context from the JetStream context
        streamContext = js.streamContext(STREAM);
        System.out.println("S3. " + streamContext.getStreamInfo());
        // when you create a consumer from the stream context you get a ConsumerContext in return
        ConsumerContext consumerContext = streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build());
        System.out.println("C1. " + consumerContext.getCachedConsumerInfo());
        // get a ConsumerContext from the connection for a pre-existing consumer
        consumerContext = nc.consumerContext(STREAM, CONSUMER_NAME);
        System.out.println("C2. " + consumerContext.getCachedConsumerInfo());
        // get a ConsumerContext from the connection for a pre-existing consumer, supplying custom JetStreamOptions
        consumerContext = nc.consumerContext(STREAM, CONSUMER_NAME, JetStreamOptions.builder().build());
        System.out.println("C3. " + consumerContext.getCachedConsumerInfo());
        // get a ConsumerContext from the stream context for a pre-existing consumer
        consumerContext = streamContext.consumerContext(CONSUMER_NAME);
        System.out.println("C4. " + consumerContext.getCachedConsumerInfo());
    } catch (JetStreamApiException | IOException | InterruptedException ioe) {
        // JetStreamApiException:
        //      the stream or consumer did not exist
        // IOException:
        //      problem making the connection
        // InterruptedException:
        //      thread interruption in the body of the example
    }
}
```
The `main` method in the `ContextExample` class is doing the following:

1. It creates an `Options` object with the server information.
2. It establishes a connection to the NATS server using the `Nats.connect(options)` method. The connection is automatically closed when the try block ends.
3. It retrieves the `JetStream` object from the connection.
4. It calls the `createOrReplaceStream` method on the `jetStreamManagement` object to create or replace a stream with the specified name and subject.
5. It gets a stream context from the connection using the `nc.streamContext(STREAM)` method. This allows access to information about the stream, such as its configuration and state.
6. It prints the stream information using `System.out.println("S1. " + streamContext.getStreamInfo())`.
7. It gets a stream context from the connection again, but this time it supplies custom `JetStreamOptions`.
8. It prints the stream information using `System.out.println("S2. " + streamContext.getStreamInfo())`.
9. It gets a stream context from the `JetStream` object using `js.streamContext(STREAM)`.
10. It prints the stream information using `System.out.println("S3. " + streamContext.getStreamInfo())`.
11. It creates or updates a consumer with the specified configuration using `streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build())`. It returns a `ConsumerContext` that allows access to information about the consumer.
12. It prints the consumer information using `System.out.println("C1. " + consumerContext.getCachedConsumerInfo())`.
13. It gets a `ConsumerContext` from the connection for a pre-existing consumer using `nc.consumerContext(STREAM, CONSUMER_NAME)`.
14. It prints the consumer information using `System.out.println("C2. " + consumerContext.getCachedConsumerInfo())`.
15. It gets a `ConsumerContext` from the connection for a pre-existing consumer, supplying custom `JetStreamOptions`.
16. It prints the consumer information using `System.out.println("C3. " + consumerContext.getCachedConsumerInfo())`.
17. It gets a `ConsumerContext` from the stream context for a pre-existing consumer using `streamContext.consumerContext(CONSUMER_NAME)`.
18. It prints the consumer information using `System.out.println("C4. " + consumerContext.getCachedConsumerInfo())`.
19. It catches any `JetStreamApiException`, `IOException`, or `InterruptedException` that may occur during the execution of the code block. These exceptions correspond to possible errors during the interaction with the JetStream API or the connection to the server.

The `main` method in the `ContextExample` class is demonstrating various ways of creating and accessing stream and consumer contexts using the NATS Java library for JetStream. 

Here is a breakdown of what this method does:

1. It creates a NATS Connection object with the specified server options.
2. It initializes a JetStream object from the NATS Connection.
3. It creates or replaces a stream using the JetStream Management API.
4. It retrieves a stream context from the NATS Connection and prints the stream information (S1).
5. It retrieves a stream context from the NATS Connection with custom JetStream options and prints the stream information (S2).
6. It retrieves a stream context from the JetStream object and prints the stream information (S3).
7. It creates or updates a consumer from the stream context and prints the consumer information (C1).
8. It retrieves a consumer context from the NATS Connection for a pre-existing consumer and prints the consumer information (C2).
9. It retrieves a consumer context from the NATS Connection for a pre-existing consumer with custom JetStream options and prints the consumer information (C3).
10. It retrieves a consumer context from the stream context for a pre-existing consumer and prints the consumer information (C4).

Any exceptions that occur during the execution of the method are caught and handled accordingly, providing descriptive comments on what could have caused the exception.

![sequence diagram](./images/io_nats_examples_jetstream_simple_ContextExample_main.png)

## IterableConsumerExample

**IterableConsumerExample**

The `IterableConsumerExample` class is an example that demonstrates a simplified version of the `IterableConsumer`. It allows developers to call the `nextMessage` method to iterate through a collection of messages. Please note that this simplification is experimental and may change in the future.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        JetStream js = nc.jetStream();
        createOrReplaceStream(nc.jetStreamManagement(), STREAM, SUBJECT);
        // get stream context, create consumer, get the consumer context, get an IterableConsumer
        StreamContext streamContext;
        ConsumerContext consumerContext;
        try {
            streamContext = nc.streamContext(STREAM);
            consumerContext = streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build());
        } catch (JetStreamApiException | IOException e) {
            // JetStreamApiException:
            //      1. the stream or consumer did not exist
            //      2. api calls under the covers theoretically this could fail, but practically it won't.
            // IOException:
            //      likely a connection problem
            return;
        }
        Thread consumeThread = new Thread(() -> {
            int count = 0;
            long start = System.currentTimeMillis();
            try (IterableConsumer consumer = consumerContext.consume()) {
                System.out.println("Starting main loop.");
                while (count < STOP_COUNT) {
                    Message msg = consumer.nextMessage(1000);
                    if (msg != null) {
                        msg.ack();
                        if (++count % REPORT_EVERY == 0) {
                            report("Main Loop Running", System.currentTimeMillis() - start, count);
                        }
                    }
                }
                report("Main Loop Stopped", System.currentTimeMillis() - start, count);
                System.out.println("Pausing for effect...allow more messages come across.");
                // allows more messages to come across
                Thread.sleep(JITTER * 2);
                consumer.stop(1000);
                System.out.println("Starting post-stop loop.");
                Message msg = consumer.nextMessage(1000);
                while (msg != null) {
                    msg.ack();
                    report("Post-stop loop running", System.currentTimeMillis() - start, ++count);
                    msg = consumer.nextMessage(1000);
                }
            } catch (JetStreamStatusCheckedException | InterruptedException | IOException | JetStreamApiException e) {
                // JetStreamStatusCheckedException:
                //      Either the consumer was deleted in the middle
                //      of the pull or there is a new status from the
                //      server that this client is not aware of
                // InterruptedException:
                //      developer interrupted this thread?
                System.err.println("Exception should be handled properly, just exiting here.");
                System.exit(-1);
            } catch (Exception e) {
                // this is from the FetchConsumer being AutoCloseable, but should never be called
                // as work inside the close is already guarded by try/catch
                System.err.println("Exception should be handled properly, just exiting here.");
                System.exit(-1);
            }
            report("Done", System.currentTimeMillis() - start, count);
        });
        consumeThread.start();
        Publisher publisher = new Publisher(js, SUBJECT, MESSAGE_TEXT, JITTER);
        Thread pubThread = new Thread(publisher);
        pubThread.start();
        consumeThread.join();
        publisher.stopPublishing();
        pubThread.join();
    } catch (IOException | InterruptedException ioe) {
        // IOException:
        //      problem making the connection
        // InterruptedException:
        //      thread interruption in the body of the example
    }
}
```
The `main` method in the `IterableConsumerExample` class performs the following steps:

1. Constructs an `Options` object with the NATS server URL and builds a connection with the server using `Nats.connect(options)`.

2. Retrieves the `JetStream` instance from the connection to interact with JetStream messaging.

3. Calls the `createOrReplaceStream` method to create or replace the JetStream stream using the provided stream name and subject.

4. Gets the stream context and creates a durable consumer using the provided consumer name.

5. Initializes a consumer thread to consume messages from the stream.
   - It initializes a counter and starts the timer for measuring loop execution time.
   - Enters a while loop until the count reaches the `STOP_COUNT` limit.
   -   - Calls `consumer.nextMessage(1000)` to get the next message from the stream.
   -   - If a message is received, acknowledges it and increments the count.
   -   - If the count reaches `REPORT_EVERY`, calls the `report` method to log the execution time and count.
   - Exits the loop and calls the `report` method to log the final execution time and count.
   - Pauses for a while to allow more messages to come across.
   - Calls `consumer.stop(1000)` to stop the consumer gracefully.
   - Enters another loop to consume any remaining messages in the stream after stopping the consumer.
   -   - Calls `consumer.nextMessage(1000)` to get the next message from the stream.
   -   - If a message is received, acknowledges it and increments the count.
   - Catches any exceptions that may occur during the consumer execution and logs an error message.

6. Initializes a `Publisher` object to publish messages to the specified subject using the provided JetStream instance and message content.

7. Starts the consumer thread and the publisher thread.

8. Calls `consumeThread.join()` to wait for the consumer thread to finish.

9. Stops the publisher from publishing messages by calling `publisher.stopPublishing()`.

10. Calls `pubThread.join()` to wait for the publisher thread to finish.

11. Catches any exceptions that may occur during the connection or thread execution and logs an error message.

Overall, the `main` method sets up a NATS connection, creates a JetStream stream and consumer, consumes messages from the stream, and publishes messages to the stream using separate threads.

The `main` method in the `IterableConsumerExample` class is an entry point of the program. It sets up a connection to a NATS server and creates a JetStream context. It also creates or replaces a stream and creates a consumer for that stream. 

The method then starts a consumer loop that pulls messages from the stream and acknowledges them. It also periodically reports the progress of the loop. After reaching a predefined stop count, the method pauses for a while to allow more messages to come across, and then stops the consumer.

The method then starts a publisher and runs it in a separate thread. The publisher publishes messages to the same JetStream subject. After the consumer finishes processing all messages, the method stops the publisher and waits for both threads to finish.

The method also handles potential exceptions related to JetStream operations and thread interruption, and prints error messages accordingly.

![sequence diagram](./images/io_nats_examples_jetstream_simple_IterableConsumerExample_main.png)

## QueueExample

**QueueExample**

The `QueueExample` class is a public class that serves as an example to demonstrate a simplified implementation of a queue. This example aims to illustrate the concept of a queue and its basic functionalities. The simplification used in this example is experimental and subject to change.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Options options = Options.builder().server(SERVER).build();
    try (Connection nc = Nats.connect(options)) {
        JetStream js = nc.jetStream();
        createOrReplaceStream(nc.jetStreamManagement(), STREAM, SUBJECT);
        // get stream context and create a durable consumer
        // NOTE: It does not necessarily have to be a durable consumer,
        // it could be a named consumer with a long enough inactive threshold
        // to allow ConsumerContexts to be created from the name.
        StreamContext streamContext;
        try {
            streamContext = nc.streamContext(STREAM);
            streamContext.createOrUpdateConsumer(ConsumerConfiguration.builder().durable(CONSUMER_NAME).build());
        } catch (JetStreamApiException | IOException e) {
            // JetStreamApiException:
            //      the stream or consumer did not exist
            // IOException:
            //      likely a connection problem
            return;
        }
        // publish messages for the queue consumers to read
        for (int x = 1; x <= MESSAGE_COUNT; x++) {
            try {
                js.publish(SUBJECT, ("message-" + x).getBytes());
            } catch (JetStreamApiException | IOException e) {
                // JetStreamApiException:
                //      The "publish" somehow was rejected by the server.
                //      Unlikely w/o publish option expectations.
                // IOException:
                //      likely a connection problem
                // InterruptedException:
                //      developer interrupted this thread?
                throw new RuntimeException(e);
            }
        }
        int readCount = MESSAGE_COUNT / CONSUMER_COUNT;
        System.out.println("Each of the " + MESSAGE_COUNT + " queue subscriptions will read about " + readCount + " messages.");
        CountDownLatch latch = new CountDownLatch(MESSAGE_COUNT);
        List<ConsumerHolder> holders = new ArrayList<>();
        for (int id = 1; id <= CONSUMER_COUNT; id++) {
            try {
                if (id % 2 == 0) {
                    holders.add(new HandlerConsumerHolder(id, streamContext, latch));
                } else {
                    holders.add(new IterableConsumerHolder(id, streamContext, latch));
                }
            } catch (JetStreamApiException e) {
                // the stream or consumer did not exist
                throw new RuntimeException(e);
            }
        }
        // wait for all messages to be received
        latch.await(20, TimeUnit.SECONDS);
        // report
        for (ConsumerHolder holder : holders) {
            holder.stop();
            holder.report();
        }
        System.out.println();
        // delete the stream since we are done with it.
        nc.jetStreamManagement().deleteStream(STREAM);
    } catch (IOException | InterruptedException | JetStreamApiException e) {
        // IOException:
        //      problem making the connection
        // InterruptedException:
        //      thread interruption in the body of the example
        // JetStreamApiException:
        //      the stream did not exist on delete
    }
}
```
The `main` method in the `QueueExample` class is responsible for simulating a queue-like behavior using JetStream in the NATS messaging system. Here's a step-by-step description of what the method is doing:

1. Create connection options with the NATS server address.
2. Establish a connection to the NATS server using the options.
3. Retrieve the JetStream object from the connection.
4. Create or replace a stream with the specified name and subject. This stream will act as the queue for the consumers.
5. Try to retrieve the stream context and create a durable consumer using the `ConsumerConfiguration` with the specified name.
6. If an exception is caught during step 5, handle the exception and return.
7. Iterate through a loop to publish a certain number of messages (defined by `MESSAGE_COUNT`) to the specified subject.
8. If there is an exception during the publish operation, throw a `RuntimeException` with the caught exception as the cause.
9. Calculate the number of messages each consumer will read based on the `MESSAGE_COUNT` and `CONSUMER_COUNT`.
10. Print a message indicating how many messages each consumer will read.
11. Create a `CountDownLatch` with the total number of messages.
12. Create a list of `ConsumerHolder` objects to hold the consumers.
13. Iterate through a loop to create either a `HandlerConsumerHolder` or `IterableConsumerHolder` depending on the consumer ID.
14. If an exception is caught during the creation of a consumer holder, throw a `RuntimeException` with the caught exception as the cause.
15. Wait for all messages to be received by the consumers, with a maximum waiting time of 20 seconds.
16. Iterate through the list of consumer holders, stopping each consumer and reporting their messages received.
17. Print an empty line for formatting.
18. Delete the stream from JetStream using the JetStream management object.

If any exceptions are caught during the execution of the method, they are handled and logged accordingly.

The `main` method in the class `io.nats.examples.jetstream.simple.QueueExample` is responsible for demonstrating the usage of a JetStream consumer queue. Here is a breakdown of what the method does:

1. It initializes the NATS `Options` object with the server configuration.
2. It establishes a connection to the NATS server using the `Options`.
3. It retrieves the `JetStream` instance from the connection.
4. It creates or replaces the stream and subject used for the queue.
5. It retrieves the stream context and creates a durable consumer for the stream.
6. It publishes a specified number of messages to the subject for the queue consumers to read.
7. It calculates the expected number of messages each queue subscription will read.
8. It creates a `CountDownLatch` to track the number of messages received by the consumers.
9. It creates and initializes `ConsumerHolder` objects based on the number of consumers.
10. It waits for all messages to be received by the consumers.
11. It stops and reports the statistics for each consumer.
12. It deletes the stream once the demonstration is finished.

The method handles exceptions that may occur during the execution, including connection problems, JetStream API exceptions, and thread interruption.

![sequence diagram](./images/io_nats_examples_jetstream_simple_QueueExample_main.png)

