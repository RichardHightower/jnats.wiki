# io.nats.client
## NUIDBenchmarks

**NUIDBenchmarks**

The `NUIDBenchmarks` class is a public class that is responsible for performing benchmark tests related to NUID (Nifty Unique Identifiers). It provides methods and functionalities to measure and analyze the performance of NUID generation and validation processes. This class serves as a valuable tool for software engineers to evaluate the efficiency and effectiveness of NUID implementation in their respective projects.
### public static void benchmarkNUIDSpeed() 
```java
public static void benchmarkNUIDSpeed() {
    long count = 10_000_000;
    NUID nuid = new NUID();
    long start = System.nanoTime();
    for (int i = 0; i < count; i++) {
        nuid.next();
    }
    long elapsedNsec = System.nanoTime() - start;
    System.out.printf("Average generation time for %s NUIDs was %f ns\n", NumberFormat.getNumberInstance().format(count), (double) elapsedNsec / count);
}
```
## Method Description - benchmarkNUIDSpeed

The `benchmarkNUIDSpeed` method is defined in the `io.nats.client.NUIDBenchmarks` class. This method measures the average generation time of NUIDs by executing the following steps:

1. Set the value of the `count` variable to 10,000,000. This variable represents the number of NUIDs to be generated.
2. Create a new instance of the `NUID` class and assign it to the `nuid` variable. The `NUID` class provides a method for generating unique identifiers.
3. Get the current system time in nanoseconds and assign it to the `start` variable. This will be used to measure the elapsed time for generating the NUIDs.
4. Enter a `for` loop that iterates `count` number of times.
   - Inside the loop, call the `next()` method on the `nuid` object to generate a new NUID.
5. Get the elapsed time in nanoseconds by subtracting the value of `start` from the current system time in nanoseconds. Assign this value to the `elapsedNsec` variable.
6. Print a formatted message to the console, displaying the average generation time for the NUIDs. The message includes the value of `count` formatted with commas using the `NumberFormat.getNumberInstance().format(count)` method, and the average generation time calculated as `(double) elapsedNsec / count`.
  
The format of the output message is:
```
Average generation time for <count> NUIDs was <average generation time> ns
```

The `benchmarkNUIDSpeed` method in the `NUIDBenchmarks` class is used to measure the speed of generating NUIDs using the NUID library. 

This method takes no arguments and performs the following steps:
1. It defines a `count` variable which represents the number of NUIDs to generate.
2. It creates an instance of the `NUID` class, which is used for generating unique identifiers.
3. It records the start time using `System.nanoTime()`.
4. It iterates `count` times and generates a new NUID using the `nuid.next()` method on each iteration.
5. It calculates the elapsed time in nanoseconds by subtracting the start time from the current time using `System.nanoTime() - start`.
6. It prints the average generation time for the NUIDs in nanoseconds, formatted as a string.

The purpose of this method is to measure the performance of generating NUIDs by calculating the average generation time for a given number of NUIDs.

![sequence diagram](./images/io_nats_client_NUIDBenchmarks_benchmarkNUIDSpeed.png)

### public static void benchmarkGlobalNUIDSpeed() 
```java
public static void benchmarkGlobalNUIDSpeed() {
    long count = 10_000_000;
    long start = System.nanoTime();
    for (int i = 0; i < count; i++) {
        NUID.nextGlobal();
    }
    long elapsedNsec = System.nanoTime() - start;
    System.out.printf("Average generation time for %s global NUIDs was %f ns\n", NumberFormat.getNumberInstance().format(count), (double) elapsedNsec / count);
}
```
The `benchmarkGlobalNUIDSpeed` method in the `NUIDBenchmarks` class is used to measure the speed of generating global NUIDs using the `NUID.nextGlobal()` method. Below is a step-by-step description of what the method is doing based on its body:

1. Initialize the variable `count` to a value of 10,000,000, which represents the number of global NUIDs to generate.
2. Get the current time in nanoseconds using `System.nanoTime()` and store it in the variable `start`. This will be used to measure the elapsed time.
3. Start a loop that will iterate `count` number of times.
4. Inside the loop, call the `NUID.nextGlobal()` method to generate a new global NUID.
5. After the loop, calculate the elapsed time in nanoseconds by subtracting the `start` time from the current time using `System.nanoTime()`.
6. Calculate the average generation time for the global NUIDs by dividing the elapsed time by `count`.
7. Use `NumberFormat.getNumberInstance().format(count)` to format the `count` value with commas for improved readability.
8. Print the average generation time in nanoseconds using `System.out.printf()`. The output will include the formatted `count` value and the calculated average generation time.

The purpose of this method is to benchmark the speed of generating a large number of global NUIDs using the `NUID.nextGlobal()` method and provide the average generation time as the result.

![sequence diagram](./images/io_nats_client_NUIDBenchmarks_benchmarkGlobalNUIDSpeed.png)

## NatsTestServer

**NatsTestServer**

## NatsTestServer Class

The `NatsTestServer` class is a public class that extends the `NatsServerRunner` class. It is used to implement a test server for the NATS messaging system. This class provides functionality to start and stop the NATS server for testing purposes.
## PublishBenchmarkWithStats

**PublishBenchmarkWithStats**

The `PublishBenchmarkWithStats` class is a public class that is used for publishing benchmarks along with statistical data. This class allows software engineers to record and analyze performance benchmarks, and then publish the results with accompanying statistical information. It provides functionality to collect and store benchmark data, as well as generate reports and publish them for further analysis and comparison.
### public static void main(String[] args) throws InterruptedException 
```java
public static void main(String[] args) throws InterruptedException {
    int threads = 1;
    int msgsPerThread = 5_000_000;
    int messageSize = 256;
    long totalMessages = threads * msgsPerThread;
    CountDownLatch latch = new CountDownLatch(threads);
    CompletableFuture<Boolean> starter = new CompletableFuture<>();
    System.out.println("###");
    System.out.printf("### Running publish benchmark with %s %s byte messages across %s threads.\n", NumberFormat.getInstance().format(totalMessages), NumberFormat.getInstance().format(messageSize), NumberFormat.getInstance().format(threads));
    System.out.println("###");
    byte[] body = new byte[messageSize];
    for (int i = 0; i < messageSize; i++) {
        body[i] = 1;
    }
    try {
        Options options = new Options.Builder().server(Options.DEFAULT_URL).turnOnAdvancedStats().build();
        Connection nc = Nats.connect(options);
        for (int k = 0; k < threads; k++) {
            Thread t = new Thread(() -> {
                try {
                    starter.get();
                } catch (Exception e) {
                }
                for (int i = 0; i < msgsPerThread; i++) {
                    nc.publish("bench", body);
                }
                try {
                    nc.flush(Duration.ZERO);
                } catch (Exception e) {
                }
                latch.countDown();
            });
            t.start();
        }
        long start = System.nanoTime();
        starter.complete(Boolean.TRUE);
        latch.await();
        long end = System.nanoTime();
        nc.close();
        System.out.printf("### Total time to perform %s operations was %s ms, %f ns/op\n", NumberFormat.getInstance().format(totalMessages), NumberFormat.getInstance().format((end - start) / 1_000_000L), ((double) (end - start)) / ((double) (totalMessages)));
        System.out.printf("### This is equivalent to %s msg/sec.\n", NumberFormat.getInstance().format(1_000_000_000L * totalMessages / (end - start)));
        System.out.printf("### Each operation consists of a publish of a msg of size %s.\n", NumberFormat.getInstance().format(messageSize));
        System.out.printf("### %s thread(s) were used.\n", NumberFormat.getInstance().format(threads));
        System.out.println("###");
        System.out.println("### Overall Statistics");
        System.out.println();
        System.out.print(nc.getStatistics().toString());
    } catch (Exception ex) {
        System.out.println("Exception running benchmark.");
        ex.printStackTrace();
    }
}
```
## Step-by-Step Description of the `main` Method

1. The `main` method is declared as a static method with a `void` return type and takes a `String` array `args` as the input parameter. It also throws an `InterruptedException`.

2. Two integer variables, `threads` and `msgsPerThread`, are initialized with the values 1 and 5,000,000 respectively. 

3. An integer variable, `messageSize`, is initialized with the value 256.

4. A long variable, `totalMessages`, is calculated by multiplying `threads` and `msgsPerThread`.

5. A `CountDownLatch` variable, `latch`, is initialized with the number of threads.

6. A `CompletableFuture` variable, `starter`, is initialized with a new instance of `CompletableFuture`.

7. A message is printed to the console, indicating that the publish benchmark is being run with the number of total messages, the size of each message, and the number of threads.

8. A byte array variable, `body`, is initialized with a size equal to `messageSize`.

9. A for loop is executed to fill each element of the `body` array with the value 1.

10. An instance of `Options` class, named `options`, is created using the `Options.Builder`. The server URL is set to the default URL, and advanced stats are turned on.

11. A connection to the NATS server is established using `Nats.connect(options)` and assigned to the `nc` variable.

12. Another for loop is executed to create and start a new thread for each `threads`.

13. Each thread waits until the `starter` is completed.

14. Inside each thread, another for loop is executed to publish `msgsPerThread` number of messages to the "bench" subject using the `nc.publish("bench", body)` method.

15. After publishing all the messages, the `nc.flush(Duration.ZERO)` method is called to ensure that all published messages are flushed to the server.

16. The `latch` count is decremented to indicate that the current thread has completed.

17. The time at the start of the benchmark is recorded in the `start` variable using `System.nanoTime()`.

18. The `starter` is completed with a value of `Boolean.TRUE` to signal all threads to start simultaneously.

19. The `latch.await()` method is called to wait for all threads to complete.

20. The time at the end of the benchmark is recorded in the `end` variable using `System.nanoTime()`.

21. The NATS connection is closed using `nc.close()`.

22. Several message strings containing the benchmark results are printed to the console using `System.out.printf()`.

23. The `nc.getStatistics().toString()` method is called to retrieve the statistics of the NATS connection, and the result is printed to the console.

24. If any exception occurs during the benchmark, an error message is printed to the console along with the stack trace of the exception.

The `main` method in the `PublishBenchmarkWithStats` class of `io.nats.client` package is responsible for running a publish benchmark. 

Here's a brief overview of what this method does:

1. Initializes the variables for the number of threads, number of messages per thread, and message size.
2. Calculates the total number of messages by multiplying the number of threads and messages per thread.
3. Creates a `CountDownLatch` to track the completion of threads, and a `CompletableFuture` for synchronization.
4. Prints some information about the benchmark.
5. Creates an array of bytes with the specified message size and initializes each byte to 1.
6. Sets up the NATS connection using the default options.
7. Starts the specified number of threads, where each thread waits for the synchronization signal before executing its publish operations.
8. Measures the start time.
9. Signals all the threads to start publishing messages.
10. Waits for all the threads to finish.
11. Measures the end time.
12. Closes the NATS connection.
13. Prints the total time taken to perform the operations, operations per second, message size, and number of threads.
14. Prints the overall statistics of the connection.
15. Catches and handles any exceptions that occurred during the benchmark.

![sequence diagram](./images/io_nats_client_PublishBenchmarkWithStats_main.png)

## ReconnectCheck

**ReconnectCheck**

The `ReconnectCheck` class is a program designed to reproduce issue number 231. This class serves the purpose of implementing a reconnection check functionality.
### public static void main(String[] args) throws IOException, InterruptedException 
```java
public static void main(String[] args) throws IOException, InterruptedException {
    Connection natsIn = Nats.connect(buildOptions("IN"));
    Connection natsOut = Nats.connect(buildOptions("OUT"));
    Dispatcher natsDispatcher = natsIn.createDispatcher(m -> {
        long receivedId = Long.parseLong(new String(m.getData()));
        if (receivedId < lastReceivedId) {
            System.out.println(String.format("##### Tid: %d, Received stale data: got %d, last received %d", Thread.currentThread().getId(), receivedId, lastReceivedId));
        }
        lastReceivedId = receivedId;
        if (received++ % 1_000_000 == 0) {
            System.out.println(String.format("Tid: %d, Received %d messages", Thread.currentThread().getId(), received));
        }
    });
    natsDispatcher.subscribe("foo");
    long id = 0;
    while (true) {
        for (int i = 0; i < 100_000; i++) {
            natsOut.publish("foo", ("" + id++).getBytes());
            if (published++ % 1_000_000 == 0) {
                System.out.println(String.format("Tid: %d, Published %d messages.", Thread.currentThread().getId(), published));
            }
        }
        Thread.sleep(1);
    }
}
```
## Method `main` in class `io.nats.client.ReconnectCheck`

The `main` method is the entry point of the program. It takes an array of `String` arguments (`args`) and throws `IOException` and `InterruptedException`.

1. Connect to the NATS server with the label "IN" using the `Nats.connect()` method. Store the connection in the variable `natsIn`.
2. Connect to the NATS server with the label "OUT" using the `Nats.connect()` method. Store the connection in the variable `natsOut`.
3. Create a dispatcher for the `natsIn` connection using the `natsIn.createDispatcher()` method. The dispatcher listens for incoming messages.
4. Define the message handler for the dispatcher using a lambda expression. The lambda expression parses the received message data as a `long` value and checks if it is less than `lastReceivedId`. If it is, it prints a message indicating stale data. It then updates `lastReceivedId` with the received value. If the total number of received messages is a multiple of 1 million, it prints the total number of received messages.
5. Subscribe the dispatcher to the topic "foo" using the `natsDispatcher.subscribe()` method.
6. Initialize a variable `id` with the value 0.
7. Enter an infinite loop.
8. Within the loop, execute the following steps 100,000 times:
    - Publish a message to the topic "foo" on the `natsOut` connection, using the `natsOut.publish()` method. The message data is the string representation of `id` converted to bytes.
    - If the total number of published messages is a multiple of 1 million, it prints the total number of published messages.
    - Increment `id` by 1.
9. Sleep for 1 millisecond using the `Thread.sleep()` method.
10. Repeat the loop from step 8.

The `main` method in the `io.nats.client.ReconnectCheck` class is responsible for establishing connections to the NATS server, creating a dispatcher to handle incoming messages, subscribing to a specified subject, and continuously publishing messages to the "foo" subject.

Here is a breakdown of what the method does:

1. Establishes a connection to the NATS server using the `buildOptions` method, with the argument "IN". This represents the input connection.

2. Establishes another connection to the NATS server using the `buildOptions` method, with the argument "OUT". This represents the output connection.

3. Creates a dispatcher for the input connection (`natsIn`) to handle incoming messages. The dispatcher is defined using a lambda expression that checks the received message against the previously received message ID (`lastReceivedId`). If the received ID is less than the `lastReceivedId`, it prints a message indicating stale data. It then updates the `lastReceivedId` with the new received ID and prints the current number of messages received if it is a multiple of 1,000,000.

4. Subscribes the dispatcher to the "foo" subject.

5. Initiates a loop that continuously publishes messages to the "foo" subject. Within this loop, it publishes a batch of 100,000 messages with increasing IDs. It prints the current number of messages published if it is a multiple of 1,000,000.

6. Sleeps for 1 millisecond before repeating the loop.

This code represents a basic implementation of message handling and publishing using the NATS client library.

![sequence diagram](./images/io_nats_client_ReconnectCheck_main.png)

### private static Options buildOptions(String name) 
```java
private static Options buildOptions(String name) {
    Options.Builder natsOptions = new Options.Builder().servers(new String[] { "nats://127.0.0.1:4222" }).connectionName(name);
    natsOptions.maxReconnects(-1).reconnectWait(Duration.ofSeconds(1)).connectionTimeout(Duration.ofSeconds(5));
    natsOptions.pingInterval(Duration.ofMillis(100));
    natsOptions.connectionListener((conn, e) -> System.out.println(String.format("Tid: %d, %s, NATS: connection event - %s, connected url: %s. servers: %s ", Thread.currentThread().getId(), name, e, conn.getConnectedUrl(), conn.getServers())));
    natsOptions.errorListener(new ErrorListener() {

        @Override
        public void slowConsumerDetected(Connection conn, Consumer consumer) {
            System.out.println(String.format("Tid: %d, %s, %s: Slow Consumer", Thread.currentThread().getId(), name, conn.getConnectedUrl()));
        }

        @Override
        public void exceptionOccurred(Connection conn, Exception exp) {
            System.out.println(String.format("Tid: %d, %s, Nats '%s' exception: %s", Thread.currentThread().getId(), name, conn.getConnectedUrl(), exp.toString()));
        }

        @Override
        public void errorOccurred(Connection conn, String error) {
            System.out.println(String.format("Tid: %d, %s, Nats '%s': Error %s", Thread.currentThread().getId(), name, conn.getConnectedUrl(), error.toString()));
        }
    });
    // Do not cache any messages when Nats connection is down.
    natsOptions.reconnectBufferSize(-1);
    return natsOptions.build();
}
```
The `buildOptions` method in the `io.nats.client.ReconnectCheck` class is responsible for creating and configuring options for a NATS connection. Here is a step-by-step description of what the method is doing:

1. Create a new `Options.Builder` object and assign it to the variable `natsOptions`.
2. Set the NATS server address to "nats://127.0.0.1:4222" using the `servers` method of the `Options.Builder`.
3. Set the connection name to the given `name` parameter using the `connectionName` method of the `Options.Builder`.
4. Set the maximum number of reconnect attempts to -1 (unlimited) using the `maxReconnects` method of the `Options.Builder`.
5. Set the amount of time to wait before attempting a reconnect to 1 second using the `reconnectWait` method of the `Options.Builder`.
6. Set the connection timeout to 5 seconds using the `connectionTimeout` method of the `Options.Builder`.
7. Set the ping interval to 100 milliseconds using the `pingInterval` method of the `Options.Builder`.
8. Configure a connection listener using the `connectionListener` method of the `Options.Builder`. The listener will print connection-related events, including the connected URL and servers.
9. Configure an error listener using the `errorListener` method of the `Options.Builder`. The listener will handle slow consumer detection, exceptions, and general errors, and will print relevant information.
10. Set the size of the reconnect buffer to -1, indicating that messages should not be cached when the NATS connection is down, using the `reconnectBufferSize` method of the `Options.Builder`.
11. Build the `Options` object by calling the `build` method on the `Options.Builder`.
12. Return the `Options` object.

The `buildOptions` method in the `ReconnectCheck` class is used to build and return a set of options for configuring a NATS connection. 

The method takes a `name` parameter and constructs an `Options.Builder` object. It sets the NATS server address to `nats://127.0.0.1:4222` and the connection name to the provided `name`.

Various properties are then set on the builder object, including setting the maximum number of reconnection attempts to -1 (unlimited), the wait time between reconnection attempts to 1 second, the connection timeout to 5 seconds, and the ping interval to 100 milliseconds.

The method also sets up connection and error listeners using lambda expressions and anonymous classes. The connection listener prints information about connection events, such as the connected URL and the list of servers. The error listener handles slow consumer detection, exceptions, and errors that occur during the connection.

Lastly, the method sets the reconnect buffer size to -1, indicating that messages should not be cached when the NATS connection is down.

Overall, the `buildOptions` method provides a convenient way to configure and customize the options for a NATS connection.
## FlushBenchmark

**FlushBenchmark**

The `FlushBenchmark` class is a public class that is used for benchmarking the performance of flushing operations. It provides functionality for measuring the time taken to perform flush operations, which is crucial for optimizing the efficiency of software systems.
### public static void main(String[] args) throws InterruptedException 
```java
public static void main(String[] args) throws InterruptedException {
    int flushes = 100_000;
    System.out.println("###");
    System.out.printf("### Running benchmark with %s flushes.\n", NumberFormat.getInstance().format(flushes));
    System.out.println("###");
    try {
        Options options = new Options.Builder().turnOnAdvancedStats().build();
        Connection nc = Nats.connect(options);
        long start = System.nanoTime();
        for (int i = 0; i < flushes; i++) {
            nc.flush(null);
        }
        long end = System.nanoTime();
        nc.close();
        System.out.printf("### Total time to perform %s flushes was %s ms, %f ns/op\n", NumberFormat.getInstance().format(flushes), NumberFormat.getInstance().format((end - start) / 1_000_000L), ((double) (end - start)) / ((double) (flushes)));
        System.out.printf("### This is equivalent to %s flushes/sec.\n", NumberFormat.getInstance().format(1_000_000_000L * flushes / (end - start)));
        System.out.println("###");
        System.out.println("### Flush connection stats ####");
        System.out.println();
        System.out.print(nc.getStatistics().toString());
    } catch (Exception ex) {
        System.out.println("Exception running benchmark.");
        ex.printStackTrace();
    }
}
```
The `main` method in the `io.nats.client.FlushBenchmark` class is a benchmarking method used to measure the performance of the `flush` method in the NATS client library. 

Here is a step-by-step description of what this method is doing:

1. Declare and initialize a variable `flushes` with the value 100,000.
2. Print the heading "###" to the console.
3. Print the message "### Running benchmark with [number of flushes] flushes." where `[number of flushes]` is the value of `flushes` formatted with commas.
4. Print the heading "###" to the console.
5. Create an instance of `Options` by calling the `Builder` class and enabling Advanced Stats.
6. Connect to the NATS server using the `connect` method from the `Nats` class, passing in the `options`.
7. Get the current system time in nanoseconds and assign it to the variable `start`.
8. Enter a loop that iterates `flushes` number of times.
9. Inside the loop, call the `flush` method on the `nc` connection, passing `null` as the argument. This method blocks until all pending messages are flushed to the server.
10. Get the current system time in nanoseconds and assign it to the variable `end`.
11. Close the NATS connection.
12. Calculate the time taken to perform `flushes` flushes by subtracting `start` from `end` and dividing by 1,000,000 to convert from nanoseconds to milliseconds.
13. Calculate the average time per flush operation by dividing the difference between `end` and `start` by the value of `flushes`.
14. Print the message "### Total time to perform [number of flushes] flushes was [time] ms, [average time per flush] ns/op" where `[number of flushes]` is the value of `flushes` formatted with commas, `[time]` is the total time taken in milliseconds formatted with commas, and `[average time per flush]` is the average time per flush operation formatted as a floating-point number.
15. Calculate the number of flushes per second by multiplying 1,000,000,000 (nanoseconds in a second) by `flushes` and dividing by the difference between `end` and `start`.
16. Print the message "### This is equivalent to [number of flushes/sec] flushes/sec" where `[number of flushes/sec]` is the value calculated in the previous step formatted with commas.
17. Print the heading "###" to the console.
18. Print the heading "### Flush connection stats ####" to the console.
19. Print a newline character to the console.
20. Print the statistics of the NATS connection by calling the `getStatistics` method on `nc` and converting it to a string representation.
21. Catch any exception that occurs during the benchmark and print an error message along with the stack trace.

This method benchmarks the performance of the `flush` method by measuring the time taken to perform a large number of flush operations and calculating the average time per operation and the number of operations per second. It also prints statistics about the NATS connection.

The `main` method in the class `FlushBenchmark` is a benchmarking method for measuring the performance of the `flush` method in the `Connection` class of the NATS client library. 

The method starts by declaring a variable `flushes` which represents the number of times the `flush` method will be called. It then prints a message indicating the start of the benchmarking process.

Inside a try-catch block, the `Options` object is created with advanced statistics turned on, and a `Connection` object is obtained by connecting to the NATS server. The method then records the current time using `System.nanoTime()` as the benchmark starts.

A loop is executed `flushes` times, where each iteration calls the `flush` method of the `Connection` object with a null object as the first parameter. This ensures that any buffered data is sent to the server immediately.

After the loop, the end time is recorded using `System.nanoTime()`. The `Connection` object is closed, and the method prints various statistics about the benchmark, including the total time taken, time per operation, and operations per second.

Finally, the method outputs connection statistics and catches any exceptions that may occur during the benchmark.

Overall, this method measures the time it takes to perform a specified number of `flushes` using the NATS client library and provides benchmark results and connection statistics.

![sequence diagram](./images/io_nats_client_FlushBenchmark_main.png)

## BadHandler

**BadHandler**

The `BadHandler` class implements the `ErrorListener` and `ConnectionListener` interfaces, allowing it to handle errors and manage connections.
## RequestBenchmarkWithStats

**RequestBenchmarkWithStats**

The `RequestBenchmarkWithStats` class is a public class that is used for benchmarking requests with statistical analysis.
### public static void main(String[] args) throws InterruptedException 
```java
public static void main(String[] args) throws InterruptedException {
    int threads = 1;
    int msgsPerThread = 5_000_000;
    int messageSize = 256;
    long totalMessages = threads * msgsPerThread;
    CountDownLatch latch = new CountDownLatch(threads);
    CompletableFuture<Boolean> starter = new CompletableFuture<>();
    AtomicLong msgsHandled = new AtomicLong();
    AtomicLong futureExceptions = new AtomicLong();
    System.out.println("###");
    System.out.printf("### Running request benchmark with %s %s byte messages across %s threads.\n", NumberFormat.getInstance().format(totalMessages), NumberFormat.getInstance().format(messageSize), NumberFormat.getInstance().format(threads));
    System.out.println("###");
    byte[] body = new byte[messageSize];
    for (int i = 0; i < messageSize; i++) {
        body[i] = 1;
    }
    try {
        Options o = new Options.Builder().server(Options.DEFAULT_URL).turnOnAdvancedStats().build();
        Connection handlerC = Nats.connect(o);
        Dispatcher d = handlerC.createDispatcher((msg) -> {
            try {
                handlerC.publish(msg.getReplyTo(), msg.getData());
                msgsHandled.incrementAndGet();
            } catch (Exception exp) {
                exp.printStackTrace();
            }
        });
        d.subscribe("req");
        Connection nc = Nats.connect(o);
        for (int k = 0; k < threads; k++) {
            Thread t = new Thread(() -> {
                try {
                    starter.get();
                } catch (Exception e) {
                }
                ArrayList<Future<Message>> msgs = new ArrayList<>();
                for (int i = 0; i < msgsPerThread; i++) {
                    Future<Message> msg = nc.request("req", body);
                    msgs.add(msg);
                    if (i != 0 && i % 1_000 == 0) {
                        for (Future<Message> m : msgs) {
                            try {
                                m.get(100, TimeUnit.MILLISECONDS);
                            } catch (Exception e) {
                                futureExceptions.incrementAndGet();
                            }
                        }
                        msgs.clear();
                    }
                }
                try {
                    nc.flush(null);
                    handlerC.flush(null);
                } catch (Exception e) {
                    e.printStackTrace();
                }
                for (Future<Message> m : msgs) {
                    try {
                        m.get(100, TimeUnit.MILLISECONDS);
                    } catch (Exception e) {
                        futureExceptions.incrementAndGet();
                    }
                }
                msgs.clear();
                latch.countDown();
            });
            t.start();
        }
        long start = System.nanoTime();
        starter.complete(Boolean.TRUE);
        latch.await();
        long end = System.nanoTime();
        nc.close();
        handlerC.close();
        System.out.printf("### Total time to perform %s request-replies was %s ms, %f ns/op\n", NumberFormat.getInstance().format(totalMessages), NumberFormat.getInstance().format((end - start) / 1_000_000L), ((double) (end - start)) / ((double) (totalMessages)));
        System.out.printf("### This is equivalent to %s request-replies/sec.\n", NumberFormat.getInstance().format(1_000_000_000L * totalMessages / (end - start)));
        System.out.printf("### Messages were of size %s.\n", NumberFormat.getInstance().format(messageSize));
        System.out.printf("### %s thread(s) were used. A single dispatcher handles all messages.\n", NumberFormat.getInstance().format(threads));
        System.out.printf("### Dispatcher handled %s messages.\n", NumberFormat.getInstance().format(msgsHandled.get()));
        System.out.printf("### %s exceptions waiting on futures.\n", NumberFormat.getInstance().format(futureExceptions.get()));
        System.out.println("#################################");
        System.out.println("### Request connection stats ####");
        System.out.println("#################################");
        System.out.println();
        System.out.print(nc.getStatistics().toString());
        System.out.println();
        System.out.println("####################################");
        System.out.println("### Dispatcher connection stats ####");
        System.out.println("####################################");
        System.out.println("");
        System.out.print(handlerC.getStatistics().toString());
    } catch (Exception ex) {
        System.out.println("Exception running benchmark.");
        ex.printStackTrace();
    }
}
```
The `main` method described in the `RequestBenchmarkWithStats` class is performing the following steps:

1. Initialize variables:
   - `threads` to 1 - representing the number of threads
   - `msgsPerThread` to 5,000,000 - representing the number of messages per thread
   - `messageSize` to 256 - representing the size of each message in bytes
   - `totalMessages` to the product of `threads` and `msgsPerThread` - representing the total number of messages to be sent
   - `latch` as a `CountDownLatch` object to synchronize the threads
   - `starter` as a `CompletableFuture` object to signal the threads to start
   - `msgsHandled` and `futureExceptions` as `AtomicLong` objects to keep track of the number of messages handled and exceptions encountered

2. Print the initial information about the benchmark:
   - Print the number of messages, size per message, and number of threads

3. Create a byte array `body` with length `messageSize` and set its values to 1.

4. Create a connection `handlerC` to the NATS server with advanced stats turned on.

5. Create a dispatcher `d` on `handlerC` with a callback function that publishes the message back to the client and increments `msgsHandled`.

6. Subscribe the dispatcher to the "req" subject.

7. Create a separate connection `nc` to the NATS server with the same options as `handlerC`.

8. Start `threads` number of threads:
   - Each thread:
     - Waits for the `starter` future to complete.
     - Creates an `ArrayList` of `Future<Message>` objects to store the completed requests.
     - Sends `msgsPerThread` number of requests to the NATS server using the `request` method and adds the returned `Future<Message>` to the `msgs` list.
     - After every 1,000 messages, it checks and waits for all the futures in `msgs` to complete within 100 milliseconds, and increments `futureExceptions` if any exceptions occur during this process.
     - Flushes the `nc` and `handlerC` connections.
     - Waits for all the remaining futures in `msgs` to complete within 100 milliseconds, and increments `futureExceptions` if any exceptions occur during this process.
     - Decrements `latch` count.

9. Measure the time taken to complete all requests and replies:
   - Get the start time using `System.nanoTime()`.
   - Signal the threads to start by completing the `starter` future.
   - Wait for all the threads to finish using `latch.await()`.
   - Get the end time using `System.nanoTime()`.
   - Close the connections `nc` and `handlerC`.

10. Print the results of the benchmark:
    - Print the total time taken to complete all request-replies in milliseconds and nanoseconds per operation.
    - Print the throughput in request-replies per second.
    - Print the message size, number of threads used, messages handled by the dispatcher, and exceptions encountered.

11. Print the statistics for the request connection.

12. Print the statistics for the dispatcher connection.

13. Handle any exceptions that occur during the benchmark.

The `main` method in the `io.nats.client.RequestBenchmarkWithStats` class is a program that runs a request-reply benchmark using the NATS messaging system. 

The method performs the following steps:
1. Initializes the benchmark parameters such as the number of threads, number of messages per thread, and message size.
2. Sets up a latch and a completable future to synchronize the benchmark execution across multiple threads.
3. Prints a header with information about the benchmark configuration.
4. Creates a byte array representing the message body.
5. Connects to a NATS server and sets up a message handler.
6. Subscribes to the "req" subject to receive reply messages.
7. Creates a NATS connection to send request messages.
8. Spawns multiple threads that simulate request-reply interactions.
    - Each thread starts by waiting for the completable future to be completed.
    - Within the thread, it sends the specified number of requests (messages) using the NATS connection and stores the resulting futures in a list.
    - After every 1,000 messages, it checks the status of the futures and increments a counter for any exceptions encountered.
    - Finally, it flushes the connection and waits for the remaining futures to complete.
9. Measures the total time taken to perform the benchmark and displays it in milliseconds and nanoseconds per operation.
10. Closes the NATS connections.
11. Prints statistics about the request connection and the dispatcher connection.
12. Catches any exceptions that occur during the benchmark execution and prints an error message.

Note that the main purpose of this method is to demonstrate how to use NATS for request-reply messaging and to measure its performance. It does not have any specific business logic beyond that.
## JetStreamStatusException

**JetStreamStatusException**

The `JetStreamStatusException` class is a child class of the `IllegalStateException` class. It is used to indicate an unknown status message was received in the context of JetStream operations.
## PushSubscribeOptions

**PushSubscribeOptions**

The `PushSubscribeOptions` class is a subclass of `SubscribeOptions` that provides the options for subscribing with JetStream enabled servers. These options can be set using the `PushSubscribeOptions.Builder` or through static helper methods.
## PullSubscribeOptions

**PullSubscribeOptions**

The PullSubscribeOptions class is a subclass of SubscribeOptions and is used to specify the options for subscribing with JetStream enabled servers. It provides a set of options that can be configured using the PullSubscribeOptions.Builder or static helper methods.
## KeyValueOptions

**KeyValueOptions**

The `KeyValueOptions` class extends the `FeatureOptions` class and is used to specify general options for `KeyValueO`. Options for this class can be created using the `KeyValueOptions.Builder` class.
## Nats

**Nats**

The Nats class is the entry point into the NATS client for Java. It is used to create a connection to the NATS server. The class provides various options for connecting to the server, allowing for more control and configuration when necessary. The class supports simple connections using a URL, and also provides options for configuring a list of servers for connection and reconnection scenarios. TLS connections are also supported, with several options for configuring SSL certificates and trust managers. The class also handles authentication, allowing for the inclusion of user/password or token information in the connection URL. Once a connection is established, the Connection object returned by the class provides methods for sending, receiving, and dispatching messages.
### public static void connectAsynchronously(Options options, boolean reconnectOnConnect) throws InterruptedException 
```java
public static void connectAsynchronously(Options options, boolean reconnectOnConnect) throws InterruptedException {
    if (options.getConnectionListener() == null) {
        throw new IllegalArgumentException("Connection Listener required in connectAsynchronously");
    }
    Thread t = new Thread(() -> {
        try {
            NatsImpl.createConnection(options, reconnectOnConnect);
        } catch (Exception ex) {
            options.getErrorListener().exceptionOccurred(null, ex);
        }
    });
    t.setName("NATS - async connection");
    t.start();
}
```
The `connectAsynchronously` method in the `io.nats.client.Nats` class is used to establish a connection to the NATS server asynchronously. Here is a step-by-step description of what the method does:

1. Check if the provided `Options` object has a connection listener set. If not, throw an `IllegalArgumentException` with an error message indicating that a connection listener is required.

2. Create a new `Thread` object and define its behavior using a lambda expression. Inside the lambda expression, perform the following steps:

    a. Call the `createConnection` method of the `NatsImpl` class, passing the `Options` object and the `reconnectOnConnect` boolean value as parameters. This method is responsible for creating the actual connection and handling any exceptions that may occur during the process.
    
    b. If an exception occurs during the connection creation process, call the `exceptionOccurred` method of the error listener defined in the `Options` object and pass `null` as the origin of the exception.
    
3. Set the name of the newly created thread to "NATS - async connection".

4. Start the thread by calling its `start` method. This will execute the lambda expression defined earlier in a new thread.

Note: The method throws an `InterruptedException` which needs to be handled outside of the method.

This method enables the application to establish a NATS connection in the background without blocking the current thread. It is useful in scenarios where you don't want the connection process to affect the overall application responsiveness.

The `connectAsynchronously` method is a static method defined in the `Nats` class in the package `io.nats.client`. 

This method is used to create a NATS connection asynchronously. It takes two parameters: `Options` and `reconnectOnConnect`. The `Options` parameter specifies the connection options, and the `reconnectOnConnect` parameter determines whether to enable reconnect behavior on connection. 

Inside the method, it first checks if a connection listener is set in the options. If not, it throws an `IllegalArgumentException` indicating that a connection listener is required.

Then, it creates a new thread to create the NATS connection using the `NatsImpl.createConnection(options, reconnectOnConnect)` method. If any exception occurs during the connection creation, it calls the error listener defined in the options to handle the exception.

The new thread is named "NATS - async connection" and started to establish the connection in the background without blocking the main thread.

This method is useful when you want to create a NATS connection asynchronously, allowing your application to continue processing other tasks while the connection is being established in the background.

![sequence diagram](./images/io_nats_client_Nats_connectAsynchronously.png)

## ObjectStoreOptions

**ObjectStoreOptions**

The ObjectStoreOptions class is a subclass of FeatureOptions and it provides general options for the ObjectStore. These options can be created using the ObjectStoreOptions.Builder class. It is important to note that the implementation of the object store is experimental and may be subject to change.
## PurgeOptions

**PurgeOptions**

The `PurgeOptions` class is used to specify the options for purging a stream.
### @Override
public String toJson() 
```java
@Override
public String toJson() {
    StringBuilder sb = beginJson();
    JsonUtils.addField(sb, FILTER, subject);
    JsonUtils.addField(sb, SEQ, seq);
    JsonUtils.addField(sb, KEEP, keep);
    return endJson(sb).toString();
}
```
The `toJson` method in the `PurgeOptions` class from the `io.nats.client` package is used to convert the `PurgeOptions` object to a JSON string representation.

Here is a step-by-step description of what the `toJson` method is doing based on its body:

1. It overrides the `toJson` method from the superclass.

2. It creates a new `StringBuilder` object named `sb` to build the JSON string representation.

3. It uses a helper method named `beginJson` to add the opening JSON curly brace (`{`) to the `sb` StringBuilder.

4. It calls a static method from the `JsonUtils` class named `addField` to add a JSON field with the name `FILTER` and the value of the `subject` property of the `PurgeOptions` object to the `sb` StringBuilder.

5. It calls the `addField` method again to add a JSON field with the name `SEQ` and the value of the `seq` property of the `PurgeOptions` object to the `sb` StringBuilder.

6. It calls the `addField` method again to add a JSON field with the name `KEEP` and the value of the `keep` property of the `PurgeOptions` object to the `sb` StringBuilder.

7. It calls a helper method named `endJson` to add the closing JSON curly brace (`}`) to the `sb` StringBuilder.

8. It converts the `sb` StringBuilder object to a string representation by calling the `toString` method on it.

9. It returns the JSON string representation of the `PurgeOptions` object.

Overall, the `toJson` method initializes a StringBuilder, adds various JSON fields to it using the `addField` method, and then returns the JSON string representation of the `PurgeOptions` object by converting the StringBuilder to a string.

The `toJson` method, defined in the `PurgeOptions` class in the `io.nats.client` package, creates a JSON representation of the `PurgeOptions` object. 

The method starts by initializing a `StringBuilder` named `sb` and begins building the JSON string. It then adds three fields to the JSON string using the `JsonUtils` class: `FILTER`, `SEQ`, and `KEEP`. 

The `FILTER` field corresponds to the `subject` attribute of the `PurgeOptions` object. The `SEQ` field corresponds to the `seq` attribute, and the `KEEP` field corresponds to the `keep` attribute. 

Finally, the method returns the completed JSON string by calling `endJson` on the `sb` `StringBuilder` and converting it to a `String`.

![sequence diagram](./images/io_nats_client_PurgeOptions_toJson.png)

## SubscribeOptions

**SubscribeOptions**

The `SubscribeOptions` class is an abstract class that serves as the base class for `PushSubscribeOptions` and `PullSubscribeOptions`. It provides common functionality and attributes for subscribing to events in a software application.
## JetStreamOptions

**JetStreamOptions**

The `JetStreamOptions` class is used to specify the general options for JetStream. It provides a way to create options using the `JetStreamOptions.Builder`.
## BaseConsumeOptions

**BaseConsumeOptions**

The `BaseConsumeOptions` class is used to customize the behavior of the consume and fetch operations. This class serves as the base class for `ConsumeOptions` and `FetchConsumeOptions`. Please note that the simplification feature is experimental and may change in the future.
## DecodedSeed

**DecodedSeed**

The `DecodedSeed` class represents a decoded seed. It is used to decode a seed and provide access to the decoded information. This class provides methods to get the decoded values from the seed. The decoded values can be used for further processing or analysis. It encapsulates the seed decoding logic and allows for easy access to the decoded seed.
## NKey

**NKey**

The `NKey` class is a part of the NATS ecosystem and is used for identity, authentication, and authorization for entities such as Accounts, Users, Servers, and Clusters. It is based on the Ed25519 standard, which provides a signing algorithm using public and private keys to sign and verify data. NKeys are designed to formulate keys in a more friendly fashion, similar to the approach used in cryptocurrencies like Stellar. Each NKey is generated from a 32-byte seed which can be used to create the Ed25519 public/private key pair. The NKey libraries encode public keys using Base32 and a CRC16 checksum. The NKey class does not store or have access to any private keys or seeds, and authentication is done using a challenge-response mechanism based on a nonce.
### static int crc16(byte[] bytes) 
```java
static int crc16(byte[] bytes) {
    int crc = 0;
    for (byte b : bytes) {
        crc = ((crc << 8) & 0xffff) ^ crc16table[((crc >> 8) ^ (b & 0xFF)) & 0x00FF];
    }
    return crc;
}
```
The `crc16` method in the `io.nats.client.NKey` class is a static method that calculates the CRC-16 (Cyclic Redundancy Check) value for a given byte array. 

It starts with an initial `crc` value of 0 and iterates through each byte in the input array. For each byte, it performs a series of bitwise operations to update the `crc` value according to a lookup table named `crc16table`. 

The updated `crc` value is obtained by shifting the current `crc` value 8 bits to the left, bitwise XOR-ing it with the result of performing a series of bitwise operations on the high (leftmost) and low (rightmost) 8 bits of the current `crc` and the current byte. 

Once all the bytes in the input array have been processed, the final `crc` value is returned.

![sequence diagram](./images/io_nats_client_NKey_crc16.png)

### private static boolean checkValidPublicPrefixByte(int prefix) 
```java
private static boolean checkValidPublicPrefixByte(int prefix) {
    switch(prefix) {
        case PREFIX_BYTE_SERVER:
        case PREFIX_BYTE_CLUSTER:
        case PREFIX_BYTE_OPERATOR:
        case PREFIX_BYTE_ACCOUNT:
        case PREFIX_BYTE_USER:
            return true;
    }
    return false;
}
```
### Method: checkValidPublicPrefixByte

This method is defined in the `io.nats.client.NKey` class and is used to check the validity of a given prefix byte. It takes an integer `prefix` as a parameter and returns a boolean value indicating whether the prefix is valid or not.

#### Code

```java
private static boolean checkValidPublicPrefixByte(int prefix) {
    switch(prefix) {
        case PREFIX_BYTE_SERVER:
        case PREFIX_BYTE_CLUSTER:
        case PREFIX_BYTE_OPERATOR:
        case PREFIX_BYTE_ACCOUNT:
        case PREFIX_BYTE_USER:
            return true;
    }
    return false;
} 
```

#### Steps

1. The method takes an integer `prefix` as a parameter.
2. Inside the method, a switch statement is used to check the value of the `prefix` parameter against a set of predefined constants `PREFIX_BYTE_SERVER`, `PREFIX_BYTE_CLUSTER`, `PREFIX_BYTE_OPERATOR`, `PREFIX_BYTE_ACCOUNT`, and `PREFIX_BYTE_USER`.
3. If the value of `prefix` matches any of the constants, the method returns `true`, indicating that the prefix is valid.
4. If none of the cases match, the method returns `false`, indicating that the prefix is invalid.

The `checkValidPublicPrefixByte` method in the `io.nats.client.NKey` class is a private static method that checks whether a given prefix byte is valid. 

The method takes an integer `prefix` as input and uses a switch statement to compare it with several predefined constant values (`PREFIX_BYTE_SERVER`, `PREFIX_BYTE_CLUSTER`, `PREFIX_BYTE_OPERATOR`, `PREFIX_BYTE_ACCOUNT`, and `PREFIX_BYTE_USER`). 

If the `prefix` matches any of the predefined values, the method returns `true`, indicating that the prefix byte is valid. Otherwise, it returns `false`.

This method is useful for validating prefix bytes in a specific context, potentially within the implementation of a larger functionality.

![sequence diagram](./images/io_nats_client_NKey_checkValidPublicPrefixByte.png)

### static char[] removePaddingAndClear(char[] withPad) 
```java
static char[] removePaddingAndClear(char[] withPad) {
    int i;
    for (i = withPad.length - 1; i >= 0; i--) {
        if (withPad[i] != '=') {
            break;
        }
    }
    char[] withoutPad = new char[i + 1];
    System.arraycopy(withPad, 0, withoutPad, 0, withoutPad.length);
    for (int j = 0; j < withPad.length; j++) {
        withPad[j] = '\0';
    }
    return withoutPad;
}
```### static char[] encode(Type type, byte[] src) throws IOException 
```java
static char[] encode(Type type, byte[] src) throws IOException {
    ByteArrayOutputStream bytes = new ByteArrayOutputStream();
    bytes.write(type.prefix);
    bytes.write(src);
    int crc = crc16(bytes.toByteArray());
    byte[] littleEndian = ByteBuffer.allocate(2).order(ByteOrder.LITTLE_ENDIAN).putShort((short) crc).array();
    bytes.write(littleEndian);
    char[] withPad = base32Encode(bytes.toByteArray());
    return removePaddingAndClear(withPad);
}
```
## Method encode() description

The `encode()` method is a static method defined in the `NKey` class in the `io.nats.client` package. 

The method takes two parameters:
- `Type type`: an enum representing a type.
- `byte[] src`: an array of bytes representing the input data.

The method returns a `char[]` array.

The purpose of the `encode()` method is to encode the input data using a specific encoding method.

Here is a step-by-step description of what the `encode()` method does:

1. Create a new `ByteArrayOutputStream` named `bytes`.
2. Write the byte value of the prefix of the `type` parameter to the `bytes` object.
3. Write the content of the `src` byte array to the `bytes` object.
4. Calculate a cyclic redundancy check (CRC) using the `crc16()` method on the `bytes.toByteArray()`. The result is stored in the `crc` variable.
5. Create a new `byte[]` array named `littleEndian` with a size of 2.
6. Set the byte order of the byte buffer allocated using `ByteBuffer.allocate(2).order(ByteOrder.LITTLE_ENDIAN)`.
7. Put the short value of `crc` into the `littleEndian` byte array using the `putShort()` method.
8. Write the `littleEndian` byte array to the `bytes` object.
9. Convert the `bytes` object to a byte array using `toByteArray()`.
10. Pass the byte array to the `base32Encode()` method to get a `char[]` array representation.
11. Pass the `char[]` array to the `removePaddingAndClear()` method to remove any padding and return the result.

Finally, the `encode()` method returns the resulting `char[]` array.

The `encode` method in the `io.nats.client.NKey` class is responsible for encoding a given byte array using the NKey encoding scheme. 

First, the method creates a `ByteArrayOutputStream` to store the encoded bytes. 
Then, it writes the prefix corresponding to the given type, followed by the source byte array, to the byte output stream.

Next, the method calculates the CRC16 checksum of the byte array using the `crc16` method.
The calculated CRC16 value is then stored in a little-endian byte array using a `ByteBuffer` with a length of 2.

After that, the method writes the little-endian byte array to the byte output stream.

Finally, the byte output stream is converted to a char array using the base32 encoding with padding, and the resulting char array is returned after removing the padding and clearing it.

![sequence diagram](./images/io_nats_client_NKey_encode.png)

### static char[] encodeSeed(Type type, byte[] src) throws IOException 
```java
static char[] encodeSeed(Type type, byte[] src) throws IOException {
    if (src.length != ED25519_PRIVATE_KEYSIZE && src.length != ED25519_SEED_SIZE) {
        throw new IllegalArgumentException("Source is not the correct size for an ED25519 seed");
    }
    // In order to make this human printable for both bytes, we need to do a little
    // bit manipulation to setup for base32 encoding which takes 5 bits at a time.
    int b1 = PREFIX_BYTE_SEED | (type.prefix >> 5);
    // 31 = 00011111
    int b2 = (type.prefix & 31) << 3;
    ByteArrayOutputStream bytes = new ByteArrayOutputStream();
    bytes.write(b1);
    bytes.write(b2);
    bytes.write(src);
    int crc = crc16(bytes.toByteArray());
    byte[] littleEndian = ByteBuffer.allocate(2).order(ByteOrder.LITTLE_ENDIAN).putShort((short) crc).array();
    bytes.write(littleEndian);
    char[] withPad = base32Encode(bytes.toByteArray());
    return removePaddingAndClear(withPad);
}
```
## Method: encodeSeed()

This method takes a `Type` and a `byte[]` as input and returns a `char[]`. The purpose of this method is to encode the given seed based on the provided type using base32 encoding.

### Steps:

1. Check if the length of the source byte array is either `ED25519_PRIVATE_KEYSIZE` or `ED25519_SEED_SIZE`. If it's not, throw an `IllegalArgumentException` indicating that the source is not the correct size for an ED25519 seed.

2. Calculate `b1` by performing a bitwise OR operation between `PREFIX_BYTE_SEED` and the right shift of `type.prefix` by 5.

3. Calculate `b2` by performing a bitwise AND operation between `type.prefix` and 31, and then left shift the result by 3.

4. Create a `ByteArrayOutputStream` named `bytes`.

5. Write `b1`, `b2`, and the contents of `src` into `bytes`.

6. Calculate the CRC-16 checksum of the byte array obtained from `bytes` using the `crc16` method.

7. Create a little-endian byte array of length 2 and store the bytes of the calculated CRC-16 checksum in it.

8. Write the little-endian byte array into `bytes`.

9. Encode the contents of `bytes` using base32 encoding and store the result in a character array named `withPad`.

10. Remove padding characters and clear the character array `withPad` using the `removePaddingAndClear` method.

11. Return the resulting character array.

The `encodeSeed` method in the `io.nats.client.NKey` class is responsible for encoding an ED25519 seed into a human-readable base32 representation. 

The method takes a `Type` parameter and a `byte` array (`src`) as input. It first checks if the size of the source array is correct for an ED25519 seed or private key, and throws an exception if it is not.

Next, the method performs some bit manipulation to set up the values for base32 encoding. It constructs two bytes (`b1` and `b2`) by combining the prefix of the `Type` with some bit shifting. It then writes these bytes to a `ByteArrayOutputStream` along with the source bytes.

The method then calculates a CRC16 checksum of the resulting byte array, and writes it as a little-endian byte array to the `ByteArrayOutputStream` as well.

Finally, the method invokes a `base32Encode` function to convert the byte array into a base32 encoded `char` array. It removes any padding characters and returns the resulting `char` array.

![sequence diagram](./images/io_nats_client_NKey_encodeSeed.png)

### static byte[] decode(char[] src) 
```java
static byte[] decode(char[] src) {
    byte[] raw = base32Decode(src);
    if (raw == null || raw.length < 4) {
        throw new IllegalArgumentException("Invalid encoding for source string");
    }
    byte[] crcBytes = Arrays.copyOfRange(raw, raw.length - 2, raw.length);
    byte[] dataBytes = Arrays.copyOfRange(raw, 0, raw.length - 2);
    int crc = ByteBuffer.wrap(crcBytes).order(ByteOrder.LITTLE_ENDIAN).getShort() & 0xFFFF;
    int actual = crc16(dataBytes);
    if (actual != crc) {
        throw new IllegalArgumentException("CRC is invalid");
    }
    return dataBytes;
}
```
## Method decode description:

The `decode` method in the `io.nats.client.NKey` class is responsible for decoding a character array into a byte array. Below is a step-by-step description of what this method does:

1. **Decode the character array:** The method starts by calling the `base32Decode` function, passing in the character array `src`. This function decodes the base32 encoded data in `src` into a byte array, which is stored in the variable `raw`.

2. **Check for valid encoding:** The method then checks if the `raw` byte array is null or if its length is less than 4. If either of these conditions is true, an `IllegalArgumentException` is thrown with the message "Invalid encoding for source string".

3. **Extract CRC bytes:** Next, two bytes are extracted from the end of the `raw` byte array, and are stored in the `crcBytes` array.

4. **Extract data bytes:** The remaining bytes in the `raw` byte array, excluding the CRC bytes, are copied into the `dataBytes` array.

5. **Calculate CRC:** The CRC bytes are converted to an integer using a `ByteBuffer` with little-endian byte order. The resulting integer is bitwise ANDed with `0xFFFF` to ensure that only the least significant 16 bits are retained. This integer represents the expected CRC value.

6. **Calculate actual CRC:** The `crc16` function is called with the `dataBytes` array as argument to calculate the actual CRC value for the data.

7. **Check CRC validity:** If the actual CRC value calculated in the previous step is not equal to the expected CRC value, an `IllegalArgumentException` is thrown with the message "CRC is invalid".

8. **Return data bytes:** If the actual CRC is valid, the method returns the `dataBytes` array, which contains the decoded data.

In summary, the `decode` method decodes a base32 encoded character array into a byte array, performs CRC validation, and returns the decoded data. It ensures that the encoded string is properly encoded and the data integrity is maintained through CRC validation.

The `decode` method in the `io.nats.client.NKey` class is used to decode a character array representing an encoded source string. 

The method first decodes the given character array using the `base32Decode` method. If the decoded bytes are null or have a length less than 4, an `IllegalArgumentException` is thrown, indicating that the encoding for the source string is invalid.

Next, the method extracts the last two bytes from the decoded array as `crcBytes` and the remaining bytes as `dataBytes`.

The method then converts the `crcBytes` into an integer using `ByteBuffer` with Little Endian byte order, and bitwise ANDs it with `0xFFFF` to ensure a positive value.

After that, the method calculates the CRC-16 value of the `dataBytes` using the `crc16` method.

If the calculated CRC-16 value does not match the extracted CRC value, an `IllegalArgumentException` is thrown, indicating that the CRC is invalid.

Finally, if everything is valid, the method returns the `dataBytes`, which is the decoded representation of the source string.

![sequence diagram](./images/io_nats_client_NKey_decode.png)

### static byte[] decode(Type expectedType, char[] src, boolean safe) 
```java
static byte[] decode(Type expectedType, char[] src, boolean safe) {
    byte[] raw = decode(src);
    byte[] dataBytes = Arrays.copyOfRange(raw, 1, raw.length);
    Type type = NKey.Type.fromPrefix(raw[0] & 0xFF);
    if (type != expectedType) {
        if (safe) {
            return null;
        }
        throw new IllegalArgumentException("Unexpected type");
    }
    return dataBytes;
}
```
The `decode()` method implemented in the `io.nats.client.NKey` class is used to decode a given character array `src` into a byte array, based on the provided `expectedType`.

Here's a step-by-step description of what the `decode()` method does:

1. It first calls another `decode()` method (not provided in the code snippet) to decode the character array `src` into a byte array called `raw`.

2. It then creates a new byte array called `dataBytes`, using the `java.util.Arrays.copyOfRange()` method, to copy a subset of `raw` starting from index 1 to the end.

3. It extracts the type prefix byte from `raw` by performing a bit-wise AND operation with `0xFF` and assigns it to a `Type` variable named `type`. The `Type` class is a nested class within `NKey` and provides enumeration values representing different types.

4. It checks whether the extracted `type` matches the `expectedType` provided as a parameter. If it doesn't match, a conditional check is performed.

5. If the `safe` flag is set to `true`, the method returns `null`, indicating that the decoding process failed but no exception is thrown.

6. If the `safe` flag is set to `false`, an `IllegalArgumentException` is thrown with the message "Unexpected type". This indicates that the `expectedType` and the extracted `type` do not match, and it is considered an error.

7. If the `type` matches the `expectedType`, the `dataBytes` array is returned.

In summary, this `decode()` method takes in a character array, decodes it into a byte array, extracts the type prefix byte, and performs a comparison with the provided `expectedType`. It handles two scenarios: returning `null` if the `safe` flag is set and throwing an exception if the `safe` flag is not set and the types do not match. Finally, it returns the decoded byte array if the types match.

The `decode` method in the `NKey` class of the `io.nats.client` package is a static method that takes three parameters: `expectedType` (of type `Type`), `src` (of type `char[]`), and `safe` (of type `boolean`). 

This method is used to decode a byte array (`src`) into a specific type (`expectedType`) with additional safety checks. 

The method first decodes the byte array `src` and stores the result in the `raw` variable. Then, it extracts the data part of the decoded byte array (`raw`) by creating a new byte array (`dataBytes`) using `Arrays.copyOfRange` function. 

Next, it retrieves the type information from the first byte of the `raw` byte array by calling `NKey.Type.fromPrefix` method. If the retrieved type does not match the `expectedType`, it performs additional checks based on the `safe` flag. If `safe` is true, it returns null; otherwise, it throws an `IllegalArgumentException` with the message "Unexpected type". 

Finally, if the type matches the `expectedType`, it returns the `dataBytes` byte array, which represents the decoded data.

![sequence diagram](./images/io_nats_client_NKey_decode.png)

### static DecodedSeed decodeSeed(char[] seed) 
```java
static DecodedSeed decodeSeed(char[] seed) {
    byte[] raw = decode(seed);
    // Need to do the reverse here to get back to internal representation.
    // 248 = 11111000
    int b1 = raw[0] & 248;
    // 7 = 00000111
    int b2 = (raw[0] & 7) << 5 | ((raw[1] & 248) >> 3);
    if (b1 != PREFIX_BYTE_SEED) {
        throw new IllegalArgumentException("Invalid encoding");
    }
    if (!checkValidPublicPrefixByte(b2)) {
        throw new IllegalArgumentException("Invalid encoded prefix byte");
    }
    byte[] dataBytes = Arrays.copyOfRange(raw, 2, raw.length);
    DecodedSeed retVal = new DecodedSeed();
    retVal.prefix = b2;
    retVal.bytes = dataBytes;
    return retVal;
}
```
The `decodeSeed` method in the `io.nats.client.NKey` class decodes a seed represented by a character array (`char[]`). 

Here is a step-by-step description of what the method is doing:

1. Convert the character array (`seed`) to a byte array (`raw`) by using the `decode` method.
2. Extract the first byte (`raw[0]`) from the `raw` array.
3. Perform a bitwise AND operation on `raw[0]` and `248` (`11111000`). The result is stored in `b1`.
4. Extract the second byte (`raw[1]`) from the `raw` array.
5. Perform a bitwise AND operation on `raw[0]` and `7` (`00000111`), left shift the result by `5`, and OR it with the bitwise AND operation result of `raw[1]` and `248` (`11111000`) right shifted by `3`. The result is stored in `b2`.
6. Check if `b1` is equal to the constant `PREFIX_BYTE_SEED`. If not, throw an `IllegalArgumentException` with the message "Invalid encoding".
7. Check if `b2` is a valid public prefix byte by calling the `checkValidPublicPrefixByte` method. If not, throw an `IllegalArgumentException` with the message "Invalid encoded prefix byte".
8. Create a new byte array (`dataBytes`) by copying elements from the `raw` array starting from index `2` to the end.
9. Create a new `DecodedSeed` object (`retVal`).
10. Set the `prefix` field of `retVal` to `b2`.
11. Set the `bytes` field of `retVal` to `dataBytes`.
12. Return `retVal`.

The `decodeSeed` method in the `io.nats.client.NKey` class takes a char array as input and decodes it to obtain a seed. 

The method first decodes the input char array into a byte array. It then performs bitwise operations on the bytes to extract specific bits. 

The method checks if the first byte (`b1`) matches a predefined prefix byte (`PREFIX_BYTE_SEED`). If it does not match, an `IllegalArgumentException` is thrown, indicating that the encoding is invalid. 

Next, the method checks if the second byte (`b2`) is a valid public prefix byte using the `checkValidPublicPrefixByte` method. If it is not valid, another `IllegalArgumentException` is thrown. 

The remaining bytes in the byte array are considered as the data bytes of the seed. The method creates a `DecodedSeed` object and sets the `prefix` field to `b2` and the `bytes` field to the remaining data bytes. 

Finally, the method returns the `DecodedSeed` object.

![sequence diagram](./images/io_nats_client_NKey_decodeSeed.png)

### private static NKey createPair(Type type, SecureRandom random) throws IOException, NoSuchProviderException, NoSuchAlgorithmException 
```java
private static NKey createPair(Type type, SecureRandom random) throws IOException, NoSuchProviderException, NoSuchAlgorithmException {
    if (random == null) {
        random = SRAND;
    }
    byte[] seed = new byte[NKey.ed25519.getCurve().getField().getb() / 8];
    random.nextBytes(seed);
    return createPair(type, seed);
}
```
The method `createPair` in the `NKey` class is used to generate a pair of cryptographic keys. Here is a step-by-step description of how the method works:

1. The method takes two parameters: `type`, which is the type of the key pair to generate, and `random`, which is an instance of the `SecureRandom` class used for generating random numbers. The method also declares that it may throw `IOException`, `NoSuchProviderException`, and `NoSuchAlgorithmException`.

2. If the `random` parameter is `null`, the method assigns a default `SecureRandom` instance, named `SRAND`, to the `random` variable.

3. The method calculates the number of bytes needed for the key seed, based on the key type `NKey.ed25519`. This is done by dividing the number of bits in the field of the curve by 8 (since 1 byte is equal to 8 bits).

4. The method creates a new byte array, named `seed`, with a length equal to the number of bytes calculated in step 3.

5. The method generates random bytes and fills the `seed` array with them using the `nextBytes` method of the `random` object.

6. The method calls another overloaded version of the `createPair` method, passing the `type` and `seed` as parameters. This is done to generate the actual key pair using the given key type and random seed.

7. The method returns the generated key pair.

Note: The actual implementation of the `createPair` method, which takes the `type` and `seed` parameters, is not provided in the given body of code.

The `createPair` method is a static method defined in the `io.nats.client.NKey` class. This method generates a pair of cryptographic keys using the Edward Curve ed25519 algorithm. 

The method takes two parameters: `type` and `random`. The `type` parameter is of type `Type` and represents the type of key to be generated. The `random` parameter is of type `SecureRandom` and represents the source of random bytes used in the key generation process.

The method first checks if the `random` parameter is null. If it is null, it assigns a default `SecureRandom` instance called `SRAND` to the `random` variable.

Next, the method creates a byte array called `seed` with a size equal to `NKey.ed25519.getCurve().getField().getb() / 8`. This size is based on the key length of the ed25519 curve used. The method then generates random bytes and populates the `seed` array using the `nextBytes` method of the `SecureRandom` class.

Finally, the method calls another overloaded version of the `createPair` method, passing the `type` and `seed` as parameters, and returns the generated `NKey` object.

Overall, the `createPair` method provides a way to generate a pair of cryptographic keys of a specified key type using the ed25519 algorithm and a source of random bytes.

![sequence diagram](./images/io_nats_client_NKey_createPair.png)

### private static NKey createPair(Type type, byte[] seed) throws IOException, NoSuchProviderException, NoSuchAlgorithmException 
```java
private static NKey createPair(Type type, byte[] seed) throws IOException, NoSuchProviderException, NoSuchAlgorithmException {
    EdDSAPrivateKeySpec privKeySpec = new EdDSAPrivateKeySpec(seed, NKey.ed25519);
    EdDSAPrivateKey privKey = new EdDSAPrivateKey(privKeySpec);
    EdDSAPublicKeySpec pubKeySpec = new EdDSAPublicKeySpec(privKey.getA(), NKey.ed25519);
    EdDSAPublicKey pubKey = new EdDSAPublicKey(pubKeySpec);
    byte[] pubBytes = pubKey.getAbyte();
    byte[] bytes = new byte[pubBytes.length + seed.length];
    System.arraycopy(seed, 0, bytes, 0, seed.length);
    System.arraycopy(pubBytes, 0, bytes, seed.length, pubBytes.length);
    char[] encoded = encodeSeed(type, bytes);
    return new NKey(type, null, encoded);
}
```
The `createPair` method in class `io.nats.client.NKey` is used to generate a keypair for a given type and seed. Here's a step-by-step description of what the method is doing based on its body:

1. The method takes two arguments: `Type type` and `byte[] seed`. It also specifies that it may throw `IOException`, `NoSuchProviderException`, and `NoSuchAlgorithmException` exceptions.

2. Firstly, it creates an `EdDSAPrivateKeySpec` object using the `seed` and `NKey.ed25519` as the algorithm. This object represents the specification required to generate a private key for the ed25519 algorithm.

3. It then creates an `EdDSAPrivateKey` object using the previously created `EdDSAPrivateKeySpec`. This object represents the generated private key.

4. Next, it creates an `EdDSAPublicKeySpec` object using the public part of the previously created `EdDSAPrivateKey` and `NKey.ed25519` as the algorithm. This object represents the specification required to generate a public key for the ed25519 algorithm.

5. It then creates an `EdDSAPublicKey` object using the previously created `EdDSAPublicKeySpec`. This object represents the generated public key.

6. The next step is to get the byte representation of the public key by calling `pubKey.getAbyte()`. This returns an array of bytes.

7. A new array called `bytes` is created with a length equal to the combined lengths of `pubBytes` and `seed`.

8. The `seed` array is copied into `bytes` starting at index 0.

9. The `pubBytes` array is copied into `bytes` starting at the index corresponding to the length of `seed`.

10. The method then invokes `encodeSeed` with the `type` and `bytes` as arguments. This method is not shown so its functionality is not specified here.

11. Finally, a new `NKey` object is created using the `type`, `null`, and the `encoded` character array returned from `encodeSeed`. This `NKey` object represents the generated keypair, with the private key set to `null`.

Note: Without the implementation of the `encodeSeed` method and the full context of the `NKey` class, it is not possible to determine the complete functionality and purpose of the `createPair` method.

The `createPair` method in the `io.nats.client.NKey` class is responsible for generating a pair of cryptographic keys. It takes a `Type` parameter and a byte array `seed` as input. 

First, it uses the `EdDSAPrivateKeySpec` class to generate a private key from the `seed` and a specific algorithm `NKey.ed25519`. Then, it uses the private key to derive the corresponding public key using the `EdDSAPublicKeySpec` class.

Next, it retrieves the byte representation of the public key, combines it with the `seed` byte array, and stores it in a new byte array called `bytes` using the `System.arraycopy` method.

After that, it encodes the `bytes` array into a character array called `encoded` using the `encodeSeed` method (which is not shown in the code snippet).

Finally, it creates a new `NKey` object with the input `Type`, passing in `null` as the `seed` parameter and the `encoded` character array. The method then returns this `NKey` object.

In summary, the `createPair` method generates a pair of cryptographic keys (private and public) based on a given `Type` and seed, and creates a new `NKey` object representing this key pair.

![sequence diagram](./images/io_nats_client_NKey_createPair.png)

### public static NKey fromPublicKey(char[] publicKey) 
```java
public static NKey fromPublicKey(char[] publicKey) {
    byte[] raw = decode(publicKey);
    int prefix = raw[0] & 0xFF;
    if (!checkValidPublicPrefixByte(prefix)) {
        throw new IllegalArgumentException("Not a valid public NKey");
    }
    Type type = NKey.Type.fromPrefix(prefix);
    return new NKey(type, publicKey, null);
}
```
### Method Description: fromPublicKey

The `fromPublicKey` method is a static method defined in the `io.nats.client.NKey` class. 

##### Method Signature:
```java
public static NKey fromPublicKey(char[] publicKey)
```

##### Method Parameters:
- `publicKey` : An array of characters representing the public key.

##### Return Type:
- `NKey` : An instance of the `NKey` class.

##### Step-by-Step Description:

1. Convert the `publicKey` parameter, which is an array of characters, to a byte array by calling the `decode` method.
2. Extract the first byte from the `raw` byte array and store it in the `prefix` variable by performing `raw[0] & 0xFF` bitwise operation.
3. Check if the extracted `prefix` is a valid public prefix byte by calling the `checkValidPublicPrefixByte` method. If it is not valid, throw an `IllegalArgumentException` with the message "Not a valid public NKey".
4. Use the extracted `prefix` to determine the type of the `NKey` by calling the `fromPrefix` method of the `NKey.Type` class.
5. Create and return a new instance of the `NKey` class by passing the `Type` obtained in the previous step, the `publicKey` array, and `null` as arguments.

The `fromPublicKey` method in the `io.nats.client.NKey` class is used to create an instance of the `NKey` class from a given public key.

The method takes a `char` array `publicKey` as input and decodes it into a byte array. It then checks the validity of the public key prefix byte and throws an `IllegalArgumentException` if it is not valid.

After that, it determines the `Type` of the `NKey` based on the prefix byte and creates a new instance of `NKey` with the appropriate `Type`, `publicKey`, and `null` for the `seed`.

In summary, this method validates the given public key, determines its type, and creates a new `NKey` instance with the provided public key.

![sequence diagram](./images/io_nats_client_NKey_fromPublicKey.png)

### public static NKey fromSeed(char[] seed) 
```java
public static NKey fromSeed(char[] seed) {
    // Should throw on bad seed
    DecodedSeed decoded = decodeSeed(seed);
    if (decoded.bytes.length == ED25519_PRIVATE_KEYSIZE) {
        return new NKey(Type.fromPrefix(decoded.prefix), null, seed);
    } else {
        try {
            return createPair(Type.fromPrefix(decoded.prefix), decoded.bytes);
        } catch (Exception e) {
            throw new IllegalArgumentException("Bad seed value", e);
        }
    }
}
```
The `fromSeed` method in class `io.nats.client.NKey` is a static method that takes a character array `seed` as its parameter. Here is a step-by-step description of what this method does:

1. The method starts by calling the `decodeSeed` method to decode the provided `seed` value. The `decodeSeed` method returns an instance of the `DecodedSeed` class, which contains information about the decoded seed.

2. The method then checks the length of the decoded seed's bytes. If the length is equal to the constant `ED25519_PRIVATE_KEYSIZE`, it means that the seed is a private key.

3. If the decoded seed's byte length is equal to `ED25519_PRIVATE_KEYSIZE`, the method creates a new instance of the `NKey` class, passing the decoded seed's prefix, `null` for the public key, and the original `seed` value.

4. If the decoded seed's byte length is not equal to `ED25519_PRIVATE_KEYSIZE`, it means that the seed is not a private key.

5. In this case, the method tries to create a key pair using the `createPair` method. The `createPair` method takes the decoded seed's prefix and bytes as parameters and returns a new instance of the `NKey` class.

6. If an exception is thrown during the creation of the key pair, the `fromSeed` method catches the exception and throws a new `IllegalArgumentException` with the message "Bad seed value" and the caught exception as the cause.

7. If the key pair creation is successful, the `fromSeed` method returns the created `NKey` instance.

Note: The detailed implementation of the `decodeSeed` and `createPair` methods are not provided, so the exact behavior of these methods is unknown.

The `fromSeed` method in the `NKey` class is used to generate an `NKey` object from a given seed. It takes a character array `seed` as input and follows the following logic:

1. It decodes the seed using the `decodeSeed` method which returns `DecodedSeed` object.
2. If the length of the decoded seed bytes is equal to `ED25519_PRIVATE_KEYSIZE`, it creates a new `NKey` object with the type extracted from the decoded prefix and sets the seed value to null.
3. If the length of the decoded seed bytes is not equal to `ED25519_PRIVATE_KEYSIZE`, it tries to create a key pair using the type extracted from the decoded prefix and the decoded bytes. If any exception occurs during this creation, it throws an `IllegalArgumentException` with the message "Bad seed value" and the original exception as the cause.

Overall, this method helps in generating an `NKey` object from a seed character array, ensuring the seed is valid and handles errors appropriately.

![sequence diagram](./images/io_nats_client_NKey_fromSeed.png)

### public void clear() 
```java
public void clear() {
    if (privateKeyAsSeed != null) {
        for (int i = 0; i < privateKeyAsSeed.length; i++) {
            privateKeyAsSeed[i] = (char) (PRAND.nextInt(26) + 'a');
        }
        Arrays.fill(privateKeyAsSeed, '\0');
    }
    if (publicKey != null) {
        for (int i = 0; i < publicKey.length; i++) {
            publicKey[i] = (char) (PRAND.nextInt(26) + 'a');
        }
        Arrays.fill(publicKey, '\0');
    }
}
```### public byte[] sign(byte[] input) throws GeneralSecurityException, IOException 
```java
public byte[] sign(byte[] input) throws GeneralSecurityException, IOException {
    Signature sgr = new EdDSAEngine(MessageDigest.getInstance(NKey.ed25519.getHashAlgorithm()));
    PrivateKey sKey = getKeyPair().getPrivate();
    sgr.initSign(sKey);
    sgr.update(input);
    return sgr.sign();
}
```
The `sign` method in the `NKey` class is used to sign a given input byte array using the EdDSA signature algorithm. Here is a step-by-step description of how the method works:

1. Create a new instance of the `EdDSAEngine` class, which is an implementation of the `Signature` interface for the EdDSA algorithm.
2. Get the hash algorithm associated with the `ed25519` enum value of the `NKey` class. This algorithm is used to create the digest of the input for signing.
3. Get the `PrivateKey` from the current `KeyPair` associated with the `NKey` instance. This private key is required for signing the input.
4. Initialize the `EdDSAEngine` with the private key using the `initSign` method. This prepares the engine for signing.
5. Update the `EdDSAEngine` with the input byte array using the `update` method. This includes the input in the data to be signed.
6. Call the `sign` method on the `EdDSAEngine` to perform the signature operation. This returns a byte array representing the signature.
7. Return the signature byte array.

Please note that the method may throw two exceptions: `GeneralSecurityException` if there is a problem with the security algorithm, and `IOException` if there is an error during the signing process, such as reading the key pair.

The `sign` method in class `io.nats.client.NKey` is used to sign a byte array using the Ed25519 digital signature algorithm. 

Here's a breakdown of what the method does:

1. It creates a new instance of the `EdDSAEngine` class, which represents the Ed25519 signature algorithm.
2. It obtains the private key from the key pair associated with the NKey object.
3. It initializes the signature engine with the private key.
4. It updates the signature engine with the input byte array.
5. It generates and returns the signature as a byte array.

The method throws `GeneralSecurityException` and `IOException` indicating potential security and I/O-related exceptions that could occur during the signing process.

![sequence diagram](./images/io_nats_client_NKey_sign.png)

### public boolean verify(byte[] input, byte[] signature) throws GeneralSecurityException, IOException 
```java
public boolean verify(byte[] input, byte[] signature) throws GeneralSecurityException, IOException {
    Signature sgr = new EdDSAEngine(MessageDigest.getInstance(NKey.ed25519.getHashAlgorithm()));
    PublicKey sKey = null;
    if (privateKeyAsSeed != null) {
        sKey = getKeyPair().getPublic();
    } else {
        char[] encodedPublicKey = getPublicKey();
        byte[] decodedPublicKey = decode(this.type, encodedPublicKey, false);
        EdDSAPublicKeySpec pubKeySpec = new EdDSAPublicKeySpec(decodedPublicKey, NKey.ed25519);
        sKey = new EdDSAPublicKey(pubKeySpec);
    }
    sgr.initVerify(sKey);
    sgr.update(input);
    return sgr.verify(signature);
}
```
The `verify` method in the `io.nats.client.NKey` class is used to verify a digital signature using the Ed25519 algorithm. Here is a step-by-step description of what the method does:

1. Create a new instance of `Signature` using the EdDSAEngine and the hash algorithm specified in the `NKey.ed25519` enum.
2. Declare a `PublicKey` variable called `sKey` and set it to `null`.
3. Check if the `privateKeyAsSeed` field is not null. If it is not null, set `sKey` to the public key from the key pair obtained by calling the `getKeyPair()` method.
4. If the `privateKeyAsSeed` field is null, retrieve the encoded public key by calling the `getPublicKey()` method, which returns a character array.
5. Decode the encoded public key using the `decode` method, passing in the `type`, `encodedPublicKey`, and `false` flag.
6. Create an `EdDSAPublicKeySpec` using the decoded public key and the `NKey.ed25519` algorithm.
7. Create a new `EdDSAPublicKey` using the `EdDSAPublicKeySpec` created in the previous step and assign it to `sKey`.
8. Initialize the `Signature` with the `PublicKey` `sKey` by calling the `initVerify` method.
9. Update the content to be verified by calling the `update` method with the `input` byte array.
10. Call the `verify` method of the `Signature` instance passing in the `signature` byte array to verify the digital signature.
11. Return the result of the `verify` method, which will be a boolean indicating whether the signature is valid or not.

![sequence diagram](./images/io_nats_client_NKey_verify.png)

## PublishOptions

**PublishOptions**

The `PublishOptions` class is used to specify the options for publishing with JetStream enabled servers. These options can be created using the `PublishOptions.Builder`.
## FeatureOptions

**FeatureOptions**

The **FeatureOptions** class serves as a general options base class for features. It is an abstract class that provides common functionality and properties for feature options.
## NUID

**NUID**

`NUID` is a final class in Java that serves as a highly performant unique identifier generator. It is designed to generate an inbox for request-replies and allows applications to generate their own subjects using their own instance of `NUID`. Additionally, a shareable Global instance is available through the `nextGlobal()` method.
### public synchronized String next() 
```java
public synchronized String next() {
    // Increment and capture.
    seq += inc;
    if (seq >= maxSeq) {
        randomizePrefix();
        resetSequential();
    }
    // Copy prefix
    char[] b = new char[totalLen];
    System.arraycopy(pre, 0, b, 0, preLen);
    // copy in the seq
    int i = b.length;
    for (long l = seq; i > preLen; l /= base) {
        b[--i] = digits[(int) (l % base)];
    }
    return new String(b);
}
```
The `next()` method in the `io.nats.client.NUID` class is responsible for generating a unique identifier. Below is a step-by-step description of what the method does:

1. Increment and capture the value of `seq` by `inc`.
2. Check if the incremented value of `seq` exceeds or equals `maxSeq`.
   - If it does, call the `randomizePrefix()` method to randomize the prefix and the `resetSequential()` method to reset the sequential part of the identifier.
3. Copy the prefix (`pre`) into a new character array `b` with a length of `totalLen`, preserving the original prefix length as `preLen`.
4. Start a loop from `i` equal to the length of the character array `b`, going down to `preLen`.
   - In each iteration:
     - Divide the value of `seq` by `base` (which is a long value) and assign it to `l`.
     - Assign the character at index `l % base` from the `digits` array to `b[--i]`.
5. Return a new string created from the character array `b`, which represents the generated unique identifier.

The `next` method in the `NUID` class is responsible for generating the next unique identifier (UID). 

Here's how it works:
- It first increments the `seq` variable by the value of `inc`.
- If `seq` exceeds the maximum sequence value `maxSeq`, it randomizes the prefix and resets the sequential portion of the UID.
- It then creates a character array `b` with a length equal to `totalLen`. It copies the prefix characters from the `pre` array to the beginning of `b`.
- Starting from the end of the `b` array, it iterates over the characters and calculates the unique identifier character by character based on the value of `seq` and the number of possible characters `base`. The calculated character is stored in `b` at the current index.
- Finally, it creates a new string from the `b` character array and returns the generated unique identifier.

Therefore, the purpose of this method is to generate a unique identifier with a sequential portion and a random prefix.

![sequence diagram](./images/io_nats_client_NUID_next.png)

### public synchronized String nextSequence() 
```java
public synchronized String nextSequence() {
    // Increment and capture.
    seq += inc;
    if (seq >= maxSeq) {
        randomizePrefix();
        resetSequential();
    }
    char[] b = new char[seqLen];
    // copy in the seq
    int ix = seqLen;
    for (long l = seq; ix > 0; l /= base) {
        b[--ix] = digits[(int) (l % base)];
    }
    return new String(b);
}
```
The `nextSequence()` method in the `io.nats.client.NUID` class is used to generate a unique identifier or sequence. 

Here is a step-by-step description of how the method works based on the provided body:

1. The method is declared as `synchronized`, which means that multiple threads cannot execute this method concurrently. This is done to ensure thread safety when generating unique sequences.

2. First, the `seq` instance variable is incremented by the value of `inc`. The current value of `seq` is updated to be the sum of the previous value and `inc`.

3. The method checks if the updated `seq` value is greater than or equal to the maximum sequence value (`maxSeq`). If it is, two actions are taken:
    - `randomizePrefix()` method is called, which generates a new random prefix for the sequence.
    - `resetSequential()` method is called, which resets the sequence to its initial state.

4. Next, an array of characters `b` is created with a size of `seqLen` (which represents the length of the desired sequence).

5. A loop is executed `seqLen` number of times to populate the `b` array with characters representing the sequence. The loop variable `ix` is initialized with the value of `seqLen`.

6. Within the loop, the `seq` value is divided by the `base` value in order to extract the remainder. This remainder is then used as an index to select a character from the `digits` array.

7. The selected character is assigned to the current index in the `b` array, and then the `ix` value is decremented.

8. The loop continues until all `seqLen` characters have been assigned in the `b` array.

9. Finally, the `b` array is converted into a `String` and returned as the result of the method.

In summary, the `nextSequence()` method generates a unique string sequence by incrementing a sequence value, resetting it if necessary, and converting the sequence into a string representation. The method ensures thread safety by using synchronization.

The method `nextSequence()` in the class `io.nats.client.NUID` is used to generate the next sequence value in a synchronized manner. 

The method starts by incrementing the sequence value `seq` by the value of `inc`. If the incremented sequence value exceeds the maximum sequence value `maxSeq`, the method randomizes the prefix and resets the sequential value.

Next, a char array `b` of length `seqLen` is created. The sequence value `seq` is then copied into this char array, starting from the end. This is done by repeatedly performing a modulus operation on the sequence value and assigning the corresponding character from an array `digits` to the char array `b`.

Finally, the char array `b` is converted to a string using `new String(b)` and returned as the result.

Overall, this method generates the next sequential value based on a sequence value and length, while ensuring that the maximum sequence value is not exceeded and a randomized prefix is applied if needed.

![sequence diagram](./images/io_nats_client_NUID_nextSequence.png)

### /*
     * Generate a new prefix from random. This *can* drain entropy and will be
     * called automatically when we exhaust the sequential range.
     */
final void randomizePrefix() 
```java
/*
     * Generate a new prefix from random. This *can* drain entropy and will be
     * called automatically when we exhaust the sequential range.
     */
final void randomizePrefix() {
    byte[] cb = new byte[preLen];
    // Use SecureRandom for prefix only
    SRAND.nextBytes(cb);
    for (int i = 0; i < preLen; i++) {
        pre[i] = digits[(cb[i] & 0xFF) % base];
    }
}
```
The `randomizePrefix` method in the `io.nats.client.NUID` class is responsible for generating a new prefix using random values. This method is called automatically when the sequential range is exhausted.

Here is a step-by-step description of what this method does:

1. Initialize a byte array, `cb`, with a length equal to the current prefix length (`preLen`).
2. Use the `SRAND.nextBytes(cb)` method to fill the byte array `cb` with random values. The `SRAND` object is an instance of `SecureRandom` and is used to ensure secure random generation.
3. Iterate over each byte in the `cb` array to generate the appropriate prefix character. For each byte, perform the following steps:
   - Apply a bitwise AND operation (`cb[i] & 0xFF`) to ensure that only the least significant 8 bits are used.
   - Take the result of the bitwise AND operation and calculate the remainder when divided by the `base` value.
   - Use the remainder as an index to look up the corresponding character from the `digits` array.
   - Assign the character to the corresponding position in the `pre` array, which represents the prefix.

After executing these steps, the `pre` array will be updated with a new prefix generated from random values.

The `randomizePrefix` method in the `io.nats.client.NUID` class is used to generate a new prefix from a random sequence of bytes. It ensures that the generated prefix does not follow a sequential pattern. This method utilizes the `SecureRandom` class to generate random bytes which are then used to populate the `pre` array in the `NUID` class with characters from the `digits` array. This helps prevent the exhaustion of entropy and aids in maintaining randomness of generated prefixes.

![sequence diagram](./images/io_nats_client_NUID_randomizePrefix.png)

## Options

**Options**

The `Options` class specifies the connection options for a new NATs connection, including the default options. It provides a long list of parameters that can be configured using the `Options.Builder` class. This class allows for easily creating and modifying the options for a NATs connection.
### public CharBuffer buildProtocolConnectOptionsString(String serverURI, boolean includeAuth, byte[] nonce) 
```java
public CharBuffer buildProtocolConnectOptionsString(String serverURI, boolean includeAuth, byte[] nonce) {
    CharBuffer connectString = CharBuffer.allocate(this.maxControlLine);
    connectString.append("{");
    appendOption(connectString, Options.OPTION_LANG, Nats.CLIENT_LANGUAGE, true, false);
    appendOption(connectString, Options.OPTION_VERSION, Nats.CLIENT_VERSION, true, true);
    if (this.connectionName != null) {
        appendOption(connectString, Options.OPTION_NAME, this.connectionName, true, true);
    }
    appendOption(connectString, Options.OPTION_PROTOCOL, "1", false, true);
    appendOption(connectString, Options.OPTION_VERBOSE, String.valueOf(this.isVerbose()), false, true);
    appendOption(connectString, Options.OPTION_PEDANTIC, String.valueOf(this.isPedantic()), false, true);
    appendOption(connectString, Options.OPTION_TLS_REQUIRED, String.valueOf(this.isTLSRequired()), false, true);
    appendOption(connectString, Options.OPTION_ECHO, String.valueOf(!this.isNoEcho()), false, true);
    appendOption(connectString, Options.OPTION_HEADERS, String.valueOf(!this.isNoHeaders()), false, true);
    appendOption(connectString, Options.OPTION_NORESPONDERS, String.valueOf(!this.isNoNoResponders()), false, true);
    if (includeAuth && nonce != null && this.getAuthHandler() != null) {
        char[] nkey = this.getAuthHandler().getID();
        byte[] sig = this.getAuthHandler().sign(nonce);
        char[] jwt = this.getAuthHandler().getJWT();
        if (sig == null) {
            sig = new byte[0];
        }
        if (jwt == null) {
            jwt = new char[0];
        }
        if (nkey == null) {
            nkey = new char[0];
        }
        String encodedSig = Base64.getUrlEncoder().withoutPadding().encodeToString(sig);
        appendOption(connectString, Options.OPTION_NKEY, nkey, true, true);
        appendOption(connectString, Options.OPTION_SIG, encodedSig, true, true);
        appendOption(connectString, Options.OPTION_JWT, jwt, true, true);
    } else if (includeAuth) {
        String uriUser = null;
        String uriPass = null;
        String uriToken = null;
        // Values from URI override options
        try {
            URI uri = this.createURIForServer(serverURI);
            String userInfo = uri.getRawUserInfo();
            if (userInfo != null) {
                int at = userInfo.indexOf(":");
                if (at == -1) {
                    uriToken = uriDecode(userInfo);
                } else {
                    uriUser = uriDecode(userInfo.substring(0, at));
                    uriPass = uriDecode(userInfo.substring(at + 1));
                }
            }
        } catch (URISyntaxException e) {
            // the createURIForServer call is the one that potentially throws this
            // uriUser, uriPass and uriToken will already be null
        }
        if (uriUser != null) {
            appendOption(connectString, Options.OPTION_USER, uriUser, true, true);
        } else if (this.username != null) {
            appendOption(connectString, Options.OPTION_USER, this.username, true, true);
        }
        if (uriPass != null) {
            appendOption(connectString, Options.OPTION_PASSWORD, uriPass, true, true);
        } else if (this.password != null) {
            appendOption(connectString, Options.OPTION_PASSWORD, this.password, true, true);
        }
        if (uriToken != null) {
            appendOption(connectString, Options.OPTION_AUTH_TOKEN, uriToken, true, true);
        } else if (this.token != null) {
            appendOption(connectString, Options.OPTION_AUTH_TOKEN, this.token, true, true);
        }
    }
    connectString.append("}");
    connectString.flip();
    return connectString;
}
```
The `buildProtocolConnectOptionsString` method in the `Options` class is used to build a JSON string containing the connection options for a NATS protocol connection.

The method takes in three parameters:
- `serverURI`: The URI of the NATS server.
- `includeAuth`: A boolean flag indicating whether authentication should be included in the connection options.
- `nonce`: A byte array used for authentication.

The method starts by allocating a `CharBuffer` with a capacity of `maxControlLine` (a property in the `Options` class). This buffer will be used to build the JSON string.

The method then appends the opening brace to the `connectString` buffer.

Next, it appends some fixed options to the `connectString` buffer using the `appendOption` method:
- `Options.OPTION_LANG`: The client language.
- `Options.OPTION_VERSION`: The client version.
- `Options.OPTION_NAME`: The connection name (if not null).
- `Options.OPTION_PROTOCOL`: The NATS protocol version.
- `Options.OPTION_VERBOSE`: The verbose flag.
- `Options.OPTION_PEDANTIC`: The pedantic flag.
- `Options.OPTION_TLS_REQUIRED`: The TLS required flag.
- `Options.OPTION_ECHO`: The echo flag.
- `Options.OPTION_HEADERS`: The headers flag.
- `Options.OPTION_NORESPONDERS`: The no responders flag.

If `includeAuth` is true and both the `nonce` and authentication handler (`getAuthHandler`) are not null, it appends additional authentication options to the `connectString` buffer. It retrieves the authentication information (nkey, signature, and JWT) from the authentication handler and appends them to the buffer.

If `includeAuth` is true but the authentication information is not available, it checks the `serverURI` for authentication information in the form of a username, password, or token. If found, it appends the corresponding options to the `connectString` buffer.

Finally, it appends the closing brace to the `connectString` buffer, flips the buffer, and returns it.

The resulting `CharBuffer` contains the JSON string representation of the connection options for the NATS protocol connection.

The method `buildProtocolConnectOptionsString` in the `Options` class of the NATS client library is used to construct a protocol connect options string for establishing a connection to a NATS server. 

The method takes three parameters: 
- `serverURI`: The URI of the NATS server.
- `includeAuth`: A boolean indicating whether authentication information should be included in the connect options.
- `nonce`: A byte array representing a unique identifier used for authentication.

The method first initializes a character buffer to store the connect options string. It then appends various options to the connect string based on the configuration of the `Options` object. 

The options appended to the connect string include the language and version of the client, the connection name, the protocol version, verbosity level, pedantic mode, TLS requirement, echo suppression, header inclusion, and responder policy. 

If authentication information is requested (`includeAuth` is `true`), and a valid nonce is provided, the method encodes the signature, JSON Web Token (JWT), and NKey public key into the connect options string. 

If authentication information is requested without a valid nonce, the method checks the `URI` provided in the `serverURI` parameter for username, password, and authentication token values. If found, these values are appended to the connect options string. 

Finally, the method appends closing brackets to the connect string, flips the character buffer, and returns it.

![sequence diagram](./images/io_nats_client_Options_buildProtocolConnectOptionsString.png)

### private void _appendStart(CharBuffer builder, String key, boolean quotes, boolean comma) 
```java
private void _appendStart(CharBuffer builder, String key, boolean quotes, boolean comma) {
    if (comma) {
        builder.append(',');
    }
    builder.append('"');
    builder.append(key);
    builder.append('"');
    builder.append(':');
    _appendOptionEnd(builder, quotes);
}
```
The `_appendStart` method, defined in the class `io.nats.client.Options`, appends the start of an option to a `CharBuffer` builder based on the provided arguments. Here is a step-by-step description of what the method does:

1. Check if the `comma` parameter is `true`.
2. If `comma` is `true`, append a comma (`,`) to the `builder` to separate this option from the previous options in the builder.
3. Append a double quotation mark (`"`) to the `builder`.
4. Append the value of the `key` parameter to the `builder`. This value represents the name of the option.
5. Append another double quotation mark (`"`) to the `builder`.
6. Append a colon (`:`) to the `builder` to separate the key from the option's value.
7. Invoke the `_appendOptionEnd` method, passing in the `builder` and `quotes` arguments, to append the option's value and end the option.

Note: The actual behavior of the `_appendOptionEnd` method is not provided in the given code snippet, so its functionality is omitted from this description.

The `_appendStart` method is a private method defined in the `io.nats.client.Options` class. It appends the start of an option to a `CharBuffer` object. 

The method takes four parameters:
- `builder`: The `CharBuffer` object to which the start of the option is appended.
- `key`: The key of the option, which is appended within double quotes.
- `quotes`: A boolean flag indicating whether the key should be enclosed in double quotes.
- `comma`: A boolean flag indicating whether a comma should be appended before the start of the option.

If `comma` is true, then a comma is appended to the `builder`. Then, the method appends the key within double quotes by appending a double quote, the key itself, and another double quote. Finally, the method calls the `_appendOptionEnd` method to append the end of the option to the `builder` object.

![sequence diagram](./images/io_nats_client_Options__appendStart.png)

## AuthenticationException

**AuthenticationException**

The `AuthenticationException` class is a subclass of `IOException` that is used when the connect process fails due to an authentication problem. It is designed to allow the client to distinguish an IO problem from an authentication problem. This exception does not include the authentication tokens.
## JetStreamStatusCheckedException

**JetStreamStatusCheckedException**

This class, `JetStreamStatusCheckedException`, is a public custom exception class that extends the built-in `Exception` class. It is used to represent a checked exception that occurs during the execution of the JetStream system. This exception class can be thrown when there is a status-related error in the JetStream system, and it provides a way for the caller to handle and react to these exceptional conditions gracefully.
## FetchConsumeOptions

**FetchConsumeOptions**

The `FetchConsumeOptions` class extends the `BaseConsumeOptions` class and is used to customize the fetch operation. These options allow for the customization of the fetch operation and simplify the process. It is important to note that the simplification functionality is experimental and subject to change.
## PullRequestOptions

**PullRequestOptions**

The `PullRequestOptions` class is a public class that implements the interface `JsonSerializable`. It represents the options for pull requests.
### @Override
public String toJson() 
```java
@Override
public String toJson() {
    StringBuilder sb = JsonUtils.beginJson();
    JsonUtils.addField(sb, BATCH, batchSize);
    JsonUtils.addField(sb, MAX_BYTES, maxBytes);
    JsonUtils.addFldWhenTrue(sb, NO_WAIT, noWait);
    JsonUtils.addFieldAsNanos(sb, EXPIRES, expiresIn);
    JsonUtils.addFieldAsNanos(sb, IDLE_HEARTBEAT, idleHeartbeat);
    return JsonUtils.endJson(sb).toString();
}
```
The `toJson` method in the `PullRequestOptions` class is responsible for converting the object's attributes into a JSON string representation.

Here is a step-by-step explanation of what the method is doing:

1. Create a `StringBuilder` object named `sb` to build the JSON string.
2. Call the `beginJson` method from the `JsonUtils` class and append the returned JSON opening brace to the `sb` string.
3. Add the `BATCH` field to the JSON string using the `addField` method from the `JsonUtils` class, with the value being the `batchSize` attribute of the `PullRequestOptions` object.
4. Add the `MAX_BYTES` field to the JSON string using the `addField` method, with the value being the `maxBytes` attribute of the `PullRequestOptions` object.
5. Add the `NO_WAIT` field to the JSON string using the `addFldWhenTrue` method from the `JsonUtils` class if the `noWait` attribute of the `PullRequestOptions` object is `true`.
6. Add the `EXPIRES` field to the JSON string using the `addFieldAsNanos` method from the `JsonUtils` class, with the value being the `expiresIn` attribute of the `PullRequestOptions` object converted to nanoseconds.
7. Add the `IDLE_HEARTBEAT` field to the JSON string using the `addFieldAsNanos` method, with the value being the `idleHeartbeat` attribute of the `PullRequestOptions` object converted to nanoseconds.
8. Call the `endJson` method from the `JsonUtils` class, passing the `sb` StringBuilder object, to append the JSON closing brace.
9. Convert the `sb` StringBuilder object to a string by calling the `toString` method on it.
10. Return the JSON string representation.

By following these steps, the `toJson` method converts the attributes of the `PullRequestOptions` object into a JSON string that represents the object's state.

The `toJson` method in the `PullRequestOptions` class is used to convert the object's properties into a JSON format. It creates a `StringBuilder` object and uses the `JsonUtils` class to build the JSON string. It adds the `batchSize`, `maxBytes`, `noWait`, `expiresIn`, and `idleHeartbeat` properties as fields in the JSON string. Finally, it returns the JSON string representation of the object.

![sequence diagram](./images/io_nats_client_PullRequestOptions_toJson.png)

## JetStreamApiException

**JetStreamApiException**

The `JetStreamApiException` class is a custom exception that is used to indicate an error occurred while making a request related to JetStream on the server.
## ConsumeOptions

**ConsumeOptions**

The `ConsumeOptions` class extends the `BaseConsumeOptions` class and provides options for customizing the consume operation. This class allows for simplification of the operation, although the simplification feature is experimental and may be subject to change.
