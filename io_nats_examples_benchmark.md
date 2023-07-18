# io.nats.examples.benchmark
![class diagram](./images/io_nats_examples_benchmark.png)
## Sample

**Sample**

The `Sample` class is a public class that represents a software component for providing a generic template or example. It serves as a foundation or starting point for creating other classes or components. This class can be used by software engineers to understand the structure and functionality of similar classes or to create new instances. It may contain different methods, properties, or variables that are essential for achieving specific objectives within a software system.
### public double throughput() 
```java
public double throughput() {
    if (duration() == 0) {
        return 0;
    }
    return (double) msgBytes / (duration() / BILLION);
}
```
The `throughput()` method in class `io.nats.examples.benchmark.Sample` calculates the throughput based on the provided BODY. 

1. Check if the duration of the operation is 0. If it is, return 0 to avoid any division by zero errors.
2. Calculate the throughput by dividing the number of message bytes (`msgBytes`) by the duration of the operation in seconds (`duration() / BILLION`).
3. Return the calculated throughput value as a double.

Please note that the value of `BILLION` appears to be a constant variable defined elsewhere in the code, which is likely used to convert the duration from nanoseconds to seconds.

The `throughput` method, defined in the `io.nats.examples.benchmark.Sample` class, calculates the throughput based on the amount of data sent (`msgBytes`) and the duration of the benchmark (`duration`). 

First, it checks if the duration is zero. If so, it returns 0, indicating that no data was sent during the benchmark period.

If the duration is non-zero, it calculates the throughput by dividing the `msgBytes` by the duration in nanoseconds and then multiplying by a constant factor (`BILLION`). The result is returned as a double value representing the throughput in units per second.

![sequence diagram](./images/io_nats_examples_benchmark_Sample_throughput.png)

### public long rate() 
```java
public long rate() {
    if (duration() == 0) {
        return 0;
    }
    return (long) ((double) jobMsgCnt / (duration() / BILLION));
}
```
The `rate()` method, defined in the `io.nats.examples.benchmark.Sample` class, calculates the rate at which a certain job or task is being processed based on the provided `BODY`. 

Here is a step-by-step description of what the method is doing:

1. Check if the duration of the job is equal to 0.
    - If the duration is indeed 0, it means that no job has been processed yet, so the method returns 0 as the rate.
    - This is done to avoid dividing by 0 later in the method.

2. If the duration is not 0, the method proceeds to calculate the rate.
    - It calculates the rate by dividing the number of job messages (`jobMsgCnt`) by the duration, normalized to a value of 1 billion (`BILLION`).
    - The duration needs to be divided by `BILLION` because it is typically measured in nanoseconds, while the desired rate is commonly represented in operations or job messages per second.

3. The calculated rate is returned as a `long` value.
    - The returned rate represents the number of job messages processed per second.
    - Note that the rate is casted to a `long` type to avoid rounding errors that might occur if the division results in a decimal value.

Overall, the `rate()` method is a convenient way to compute and obtain the rate at which jobs or tasks are being processed based on the provided `BODY`.

The `rate` method in the `io.nats.examples.benchmark.Sample` class calculates the rate at which job messages were processed. It first checks if the duration of processing is zero, in which case it returns 0. Otherwise, it calculates the rate by dividing the number of job messages (`jobMsgCnt`) by the duration of processing in billionths (`duration() / BILLION`). The result is then returned as a `long` value.

![sequence diagram](./images/io_nats_examples_benchmark_Sample_rate.png)

## Utils

**Utils**

The `Utils` class is a final class that provides a set of utility methods. It encapsulates various functionalities which are commonly used in software engineering tasks. This class can be used to perform operations such as data manipulation, file handling, and error handling. It serves as a convenient and reusable toolset for software engineers to enhance code readability and maintainability.
### public static String humanBytes(double bytes) 
```java
public static String humanBytes(double bytes) {
    int base = 1024;
    String[] pre = new String[] { "k", "m", "g", "t", "p", "e" };
    String post = "b";
    if (bytes < (long) base) {
        return String.format("%.2f b", bytes);
    }
    int exp = (int) (Math.log(bytes) / Math.log(base));
    int index = exp - 1;
    String units = pre[index] + post;
    return String.format("%.2f %s", bytes / Math.pow((double) base, (double) exp), units);
}
```
## Method Description: humanBytes

The `humanBytes` method is a utility method defined in the class `io.nats.examples.benchmark.Utils`. It takes a number of bytes as input and returns a human-readable string representation of the byte value.

### Step by Step Description:

1. Initialize a variable `base` with value 1024.
2. Define an array `pre` of strings, containing the abbreviations for kilobyte (k), megabyte (m), gigabyte (g), terabyte (t), petabyte (p), and exabyte (e).
3. Initialize a string variable `post` with the value "b" (to represent bytes).
4. Check if the input `bytes` is less than 1024 (base). If it is, return the String representation of `bytes` with the format "%.2f b", where "%.2f" represents the formatted value with 2 decimal places.
5. Calculate the exponent (`exp`) by dividing the logarithm of `bytes` with the logarithm of `base`. The logarithm calculation is performed using the `Math.log` function.
6. Calculate the index by subtracting 1 from the `exp` value.
7. Get the appropriate unit from the `pre` array using the `index` value. Concatenate it with the `post` string to form the `units`.
8. Calculate the value in the chosen unit by dividing `bytes` by the `base` raised to the power of `exp`. This is done using the `Math.pow` function.
9. Return the String representation of the calculated value with the format "%.2f %s", where "%.2f" represents the formatted value with 2 decimal places and "%s" represents the `units` string.

By following these steps, the `humanBytes` method converts a given number of bytes to a human-readable string representation with suitable abbreviations for larger values.

The `humanBytes` method in the `Utils` class is a utility method to convert a given size in bytes to a human-readable format. 

The method takes a `double` value representing the size in bytes as input. It uses the base value of 1024 and an array of prefixes (k, m, g, t, p, e) to represent different levels of size (e.g., kilobytes, megabytes, gigabytes). The output format is in the form `X.YYZ` where `X.YY` is the size in the appropriate unit and `Z` represents the unit itself (e.g., 3.50 MB).

If the input value is less than 1024, the method simply returns the value in bytes with the unit 'b'. Otherwise, it calculates the appropriate exponent by taking the logarithm of the input value in base 1024 and determines the index of the prefix to use. It then calculates the value in the appropriate unit by dividing the input value by the base raised to the power of the exponent.

Finally, the method returns the formatted size and unit as a string.

![sequence diagram](./images/io_nats_examples_benchmark_Utils_humanBytes.png)

### public static List<Integer> msgsPerClient(int numMsgs, int numClients) 
```java
public static List<Integer> msgsPerClient(int numMsgs, int numClients) {
    List<Integer> counts = new ArrayList<Integer>(numClients);
    if (numClients == 0 || numMsgs == 0) {
        return counts;
    }
    int mc = numMsgs / numClients;
    for (int i = 0; i < numClients; i++) {
        counts.add(mc);
    }
    int extra = numMsgs % numClients;
    for (int i = 0; i < extra; i++) {
        counts.set(i, counts.get(i) + 1);
    }
    return counts;
}
```
The `msgsPerClient` method in the `Utils` class is used to determine the number of messages each client should process in a benchmark scenario. It takes in two parameters: `numMsgs` which represents the total number of messages, and `numClients` which represents the number of clients.

Here is a step by step description of what the method does:

1. Create a new `ArrayList` called `counts` to store the number of messages per client. The initial capacity of the list is set to `numClients`.

2. Check if either `numClients` or `numMsgs` is zero. If either of them is zero, return the empty `counts` list.

3. Calculate the number of messages each client should process by dividing `numMsgs` by `numClients`. Store the result in the variable `mc`.

4. Iterate `numClients` times using a for loop, starting from 0. On each iteration, add `mc` to the `counts` list.

5. Calculate the number of remaining messages after dividing `numMsgs` by `numClients`. Store the result in the variable `extra`.

6. Iterate `extra` times using a for loop, starting from 0. On each iteration, increase the value at index `i` in the `counts` list by 1.

7. Return the `counts` list, which now contains the number of messages each client should process.

The `msgsPerClient` method, defined in the `Utils` class in the `io.nats.examples.benchmark` package, aims to calculate the number of messages per client for a given total number of messages and the number of clients.

The method takes two parameters: `numMsgs` (the total number of messages) and `numClients` (the number of clients). It returns a list of integers representing the number of messages that each client should process.

The method first creates an empty list `counts`, which will store the number of messages for each client.

Next, it checks if either `numClients` or `numMsgs` is zero. If either of them is zero, it returns the empty `counts` list.

Then, it calculates the average number of messages each client should process (`mc`) by dividing `numMsgs` by `numClients`. It adds `mc` to the `counts` list for each client using a loop.

Afterwards, it calculates the remaining number of messages (`extra`) that need to be distributed among the clients. It updates the `counts` list by incrementing the number of messages for the first `extra` clients.

Finally, it returns the `counts` list, which represents the distribution of messages per client.

![sequence diagram](./images/io_nats_examples_benchmark_Utils_msgsPerClient.png)

## NatsBench2

**NatsBench2**

The `NatsBench2` class is a utility class used for measuring the performance of NATS (a messaging system) in a manner similar to its counterparts in other programming languages. This class incorporates various tradeoffs to ensure compatibility with other versions of NATS performance measurement tools, resulting in code that is somewhat complex. For a more minimalistic example, you may refer to the `autobench` class.
### Options prepareOptions(boolean secure) throws NoSuchAlgorithmException 
```java
Options prepareOptions(boolean secure) throws NoSuchAlgorithmException {
    String[] servers = urls.split(",");
    Options.Builder builder = new Options.Builder();
    //builder.noReconnect();
    builder.maxReconnects(-1);
    builder.connectionName("NatsBench");
    builder.servers(servers);
    builder.connectionListener(new ConnectionListener() {

        @Override
        public void connectionEvent(Connection conn, Events type) {
            System.out.println("Connection Event:" + type);
            if (type == Events.DISCOVERED_SERVERS) {
                conn.getServers().forEach(System.out::println);
            }
            if (type == Events.RECONNECTED) {
                System.out.println("Reconnected to:" + conn.getConnectedUrl());
            }
        }
    });
    builder.errorListener(new ErrorListener() {

        @Override
        public void errorOccurred(Connection conn, String error) {
            System.out.printf("An error occurred %s\n", error);
        }

        @Override
        public void exceptionOccurred(Connection conn, Exception exp) {
            System.out.println("An exception occurred...");
            exp.printStackTrace();
        }

        @Override
        public void slowConsumerDetected(Connection conn, Consumer consumer) {
            System.out.println("Slow consumer detected");
        }
    });
    if (stats) {
        builder.turnOnAdvancedStats();
    }
    /**
     * The conscrypt flag is provided for testing with the conscrypt jar. Using it
     * through reflection is deprecated but allows the library to ship without a
     * dependency. Using conscrypt should only require the jar plus the flag. For
     * example, to run after building locally and using the test cert files: java
     * -cp
     * ./build/libs/jnats-2.5.1-SNAPSHOT-examples.jar:./build/libs/jnats-2.5.1-SNAPSHOT-fat.jar:<path
     * to conscrypt.jar> \ -Djavax.net.ssl.keyStore=src/test/resources/keystore.jks
     * -Djavax.net.ssl.keyStorePassword=password \
     * -Djavax.net.ssl.trustStore=src/test/resources/truststore.jks
     * -Djavax.net.ssl.trustStorePassword=password \
     * io.nats.examples.autobench.NatsAutoBench tls://localhost:4443 med conscrypt
     */
    if (conscrypt) {
        try {
            Provider provider = null;
            provider = (Provider) Class.forName("org.conscrypt.OpenSSLProvider").newInstance();
            Security.insertProviderAt(provider, 1);
        } catch (Exception e) {
            e.printStackTrace();
            System.exit(-1);
        }
    }
    if (secure) {
        builder.secure();
    }
    return builder.build();
}
```### public void start() throws Exception 
```java
public void start() throws Exception {
    installShutdownHook();
    System.out.println();
    System.out.printf("Starting benchmark(s) [msgs=%d, msgsize=%d, pubs=%d, subs=%d]\n", numMsgs, size, numPubs, numSubs);
    System.out.printf("Current memory usage is %s / %s / %s free/total/max\n", Utils.humanBytes(Runtime.getRuntime().freeMemory()), Utils.humanBytes(Runtime.getRuntime().totalMemory()), Utils.humanBytes(Runtime.getRuntime().maxMemory()));
    System.out.println("Use ctrl-C to cancel.");
    System.out.println();
    if (this.numPubs > 0 && this.numSubs > 0) {
        //runTest("Pub Only", this.numPubs, 0);
        runTest("Pub/Sub", this.numPubs, this.numSubs);
    } else if (this.numPubs > 0) {
        runTest("Pub Only", this.numPubs, 0);
    } else {
        runTest("Sub Only", 0, this.numSubs);
    }
    System.out.println();
    System.out.println("Successfully Published messages: " + getSuccPubMsgCount());
    System.out.println("Successfully Received messages: " + getSuccResMsgCount());
    System.out.printf("Final memory usage is %s / %s / %s free/total/max\n", Utils.humanBytes(Runtime.getRuntime().freeMemory()), Utils.humanBytes(Runtime.getRuntime().totalMemory()), Utils.humanBytes(Runtime.getRuntime().maxMemory()));
    Runtime.getRuntime().removeShutdownHook(shutdownHook);
}
```
The `start` method is defined in the `NatsBench2` class and is responsible for starting the benchmark(s) based on the provided parameters. Here is a step-by-step description of what the method does:

1. Installs a shutdown hook to gracefully handle termination of the benchmark.
2. Prints an empty line.
3. Prints the benchmark parameters: number of messages (`numMsgs`), message size (`size`), number of publishers (`numPubs`), and number of subscribers (`numSubs`).
4. Prints the current memory usage: amount of free memory, total memory, and maximum memory.
5. Prints a message about how to cancel the benchmark using Ctrl-C.
6. Prints an empty line.
7. Checks if there are both publishers and subscribers:
   - If true, it runs the benchmark for both publishing and subscribing, passing the number of publishers and subscribers as arguments to the `runTest` method.
   - If false, it checks if there are only publishers:
     - If true, it runs the benchmark for publishing only, passing the number of publishers as an argument to the `runTest` method.
     - If false, it runs the benchmark for subscribing only, passing the number of subscribers as an argument to the `runTest` method.
8. Prints an empty line.
9. Prints the number of successfully published messages.
10. Prints the number of successfully received messages.
11. Prints the final memory usage: amount of free memory, total memory, and maximum memory.
12. Removes the shutdown hook.

Note: The `runTest` method that is called within the `start` method is not provided and its functionality is not included in the description above.

The `start` method in the `NatsBench2` class is responsible for starting the benchmarking process. 

First, it installs a shutdown hook to handle when the process is terminated. Then, it prints out the benchmark parameters, such as the number of messages, message size, number of publishers, and number of subscribers. It also displays the current memory usage.

After that, it checks if there are both publishers and subscribers. If so, it runs a test for publishing and subscribing. If there are only publishers, it runs a test for publishing only. If there are only subscribers, it runs a test for subscribing only.

At the end, it prints the number of successfully published and received messages, as well as the final memory usage. Finally, it removes the shutdown hook.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench2_start.png)

### public void runTest(String title, int pubCount, int subCount) throws Exception 
```java
public void runTest(String title, int pubCount, int subCount) throws Exception {
    final Phaser subReady = new Phaser();
    final Phaser finisher = new Phaser();
    final CompletableFuture<Boolean> starter = new CompletableFuture<>();
    subReady.register();
    finisher.register();
    sent.set(0);
    received.set(0);
    bench = new Benchmark(title);
    // Run Subscribers first
    for (int i = 0; i < subCount; i++) {
        subReady.register();
        finisher.register();
        new Thread(new SyncSubWorker(starter, subReady, finisher, this.numMsgs, this.size, secure), "Sub-" + i).start();
    }
    // Wait for subscribers threads to initialize
    subReady.arriveAndAwaitAdvance();
    if (!errorQueue.isEmpty()) {
        Throwable error = errorQueue.take();
        System.err.printf(error.getMessage());
        error.printStackTrace();
        throw new RuntimeException(error);
    }
    // Now publishers
    if (pubCount != 0) {
        // running pub in another app
        int remaining = this.numMsgs;
        int perPubMsgs = this.numMsgs / pubCount;
        for (int i = 0; i < pubCount; i++) {
            finisher.register();
            if (i == numPubs - 1) {
                perPubMsgs = remaining;
            }
            if (subCount == 0) {
                new Thread(new PubWorker(starter, finisher, perPubMsgs, this.size, secure), "Pub-" + i).start();
            } else {
                new Thread(new PubWorker(starter, finisher, perPubMsgs, this.size, secure), "Pub-" + i).start();
            }
            remaining -= perPubMsgs;
        }
    } else {
        System.out.println("Starting subscribers, time to run the publishers somewhere ...");
    }
    // Start everything running
    starter.complete(Boolean.TRUE);
    // Wait for subscribers and publishers to finish
    finisher.arriveAndAwaitAdvance();
    if (!errorQueue.isEmpty()) {
        Throwable error = errorQueue.take();
        System.err.printf("Error running test [%s]\n", error.getMessage());
        System.err.printf("Latest test sent = %d\n", sent.get());
        System.err.printf("Latest test received = %d\n", received.get());
        Runtime.getRuntime().removeShutdownHook(shutdownHook);
        throw new RuntimeException(error);
    }
    if (subCount == 1 && pubCount > 0 && sent.get() != received.get()) {
        System.out.println("#### Error - sent and received are not equal " + sent.get() + " != " + received.get());
    }
    bench.close();
    if (csv) {
        System.out.println(bench.csv());
    } else {
        System.out.println(bench.report());
    }
}
```
The `runTest` method in the `NatsBench2` class is responsible for running a performance benchmark test on a Nats messaging system. Here is a step-by-step description of what the method does:

1. Creates a `Phaser` named `subReady`, which will be used to synchronize the initialization of subscriber threads.
2. Creates a `Phaser` named `finisher`, which will be used to synchronize the completion of subscriber and publisher threads.
3. Creates a `CompletableFuture` named `starter`, which will be used to signal the start of the test to subscriber and publisher threads.
4. Registers `subReady` and `finisher` with one registration each. This is done to compensate for the initial registration made before the method call. This ensures that the `arriveAndAwaitAdvance()` method in step 9 waits for all subscribers to initialize.
5. Resets two counters named `sent` and `received` to zero. These counters will be used to track the number of messages sent and received during the test.
6. Creates a new `Benchmark` instance with the provided `title`.
7. Starts the subscribers by iterating over the `subCount` value. This determines the number of subscriber threads to create.
    a. Registers `subReady` and `finisher` with one registration each. This is done to compensate for the initial registration made before the loop. This ensures that the `arriveAndAwaitAdvance()` method in step 9 waits for all subscribers to initialize.
    b. Creates a new thread for each subscriber by invoking the `SyncSubWorker` class constructor with the appropriate arguments and starts the thread.
8. Waits for all subscriber threads to initialize by invoking `subReady.arriveAndAwaitAdvance()`. This method call blocks until all subscribers reach the registration point.
9. Checks if any errors occurred during subscriber initialization. If errors are present, it prints the error message and stack trace, and throws a `RuntimeException`.
10. Starts the publishers if `pubCount` is not zero.
    a. Calculates the number of messages each publisher should publish based on the total number of messages (`this.numMsgs`) and the number of publishers (`pubCount`).
    b. Iterates over the `pubCount` value and creates a new thread for each publisher by invoking the `PubWorker` class constructor with the appropriate arguments and starts the thread.
11. Signals the start of the test to all subscriber and publisher threads by invoking `starter.complete(Boolean.TRUE)`.
12. Waits for all subscriber and publisher threads to finish by invoking `finisher.arriveAndAwaitAdvance()`. This method call blocks until all threads reach the registration point.
13. Checks if any errors occurred during the test. If errors are present, it prints the error message, the latest number of messages sent and received, removes a shutdown hook, and throws a `RuntimeException`.
14. Checks if there is only one subscriber and at least one publisher, and the number of messages sent does not equal the number of messages received. If this condition is true, it prints an error message.
15. Closes the `Benchmark` instance.
16. Prints the benchmark report in either CSV or regular format based on the `csv` flag. The report contains performance metrics of the test execution.

The `runTest` method in the class `NatsBench2` is a method that runs a performance test with publishers and subscribers. It takes three parameters: `title`, `pubCount`, and `subCount`. 

Here is a brief summary of what it does:

1. Initializes `Phaser` objects and a `CompletableFuture`.
2. Registers the `subReady` and `finisher` `Phaser` objects.
3. Sets the `sent` and `received` counters to zero.
4. Creates a new `Benchmark` object with the given `title`.
5. Starts the subscriber threads using the `SyncSubWorker` class, with each thread registering with the `subReady` and `finisher` objects.
6. Waits for the subscriber threads to initialize.
7. Checks for any errors that occurred during subscriber initialization and throws an exception if there are any.
8. Starts the publisher threads if `pubCount` is not zero. The number of messages per publisher is calculated based on the total number of messages (`numMsgs`) and the number of publishers.
9. Starts the publisher threads using the `PubWorker` class, with each thread registering with the `starter` and `finisher` objects.
10. Waits for the subscriber and publisher threads to finish.
11. Checks for any errors that occurred during the test and throws an exception if there are any.
12. If there is only one subscriber and there are publishers, checks if the number of sent messages is equal to the number of received messages and prints an error if they are not equal.
13. Closes the `Benchmark` object.
14. Prints the benchmark report or the CSV output based on the `csv` flag.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench2_runTest.png)

### void installShutdownHook() 
```java
void installShutdownHook() {
    shutdownHook = new Thread(new Runnable() {

        @Override
        public void run() {
            System.err.println("\nCaught CTRL-C, shutting down gracefully...\n");
            shutdown.set(true);
            System.err.printf("Sent=%d\n", sent.get());
            System.err.printf("Received=%d\n", received.get());
        }
    });
    Runtime.getRuntime().addShutdownHook(shutdownHook);
}
```
**Step by Step Description of the `installShutdownHook` Method**

1. Create a new thread called `shutdownHook`.
2. Assign a new `Runnable` object to the `shutdownHook` thread with the `run` method overridden.
3. Inside the overridden `run` method:
   - Print the message "Caught CTRL-C, shutting down gracefully..." to the error output stream (`System.err`).
   - Set the value of the `shutdown` variable to `true` using the `set` method. (`shutdown` is an instance of an atomic boolean variable)
   - Print the value of the `sent` variable to the error output stream using `printf`. (`sent` is an instance of an atomic integer variable)
   - Print the value of the `received` variable to the error output stream using `printf`. (`received` is an instance of an atomic integer variable)
4. Add the `shutdownHook` thread to the JVM's runtime shutdown hook using the `addShutdownHook` method of the `Runtime.getRuntime()` object.

This method essentially creates a thread that will execute the defined `run` method when the program receives a termination signal (e.g., CTRL-C). The `run` method prints some diagnostic information to the error output stream and sets the `shutdown` flag to true, indicating that the program should shut down gracefully. Finally, the `shutdownHook` thread is added to the JVM's shutdown hooks, ensuring that it will be executed upon termination of the program.

The `installShutdownHook()` method is responsible for setting up a shutdown hook for the program's graceful shutdown. 

Inside the method, a new `Thread` object is created and assigned to the `shutdownHook` variable. This new thread runs an anonymous `Runnable` object's `run()` method.

In the `run()` method, the program will print a message indicating that it has caught a CTRL-C signal and is shutting down gracefully. Then, it sets the `shutdown` variable to `true`, indicating that the program needs to shut down. Additionally, it prints the number of messages sent and received by the program.

Finally, the `shutdownHook` is added to the runtime's shutdown hook list using `Runtime.getRuntime().addShutdownHook(shutdownHook)`, so that the code inside the hook will execute when the program is being terminated.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench2_installShutdownHook.png)

### private void parseArgs(String[] args) 
```java
private void parseArgs(String[] args) {
    List<String> argList = new ArrayList<String>(Arrays.asList(args));
    subject = argList.get(argList.size() - 1);
    argList.remove(argList.size() - 1);
    // Anything left is flags + args
    Iterator<String> it = argList.iterator();
    while (it.hasNext()) {
        String arg = it.next();
        switch(arg) {
            case "-s":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                urls = it.next();
                it.remove();
                continue;
            case "-tls":
                it.remove();
                secure = true;
                continue;
            case "-np":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                numPubs = Integer.parseInt(it.next());
                it.remove();
                continue;
            case "-ns":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                numSubs = Integer.parseInt(it.next());
                it.remove();
                continue;
            case "-n":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                numMsgs = Integer.parseInt(it.next());
                // hashModulo = numMsgs / 100;
                it.remove();
                continue;
            case "-ms":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                size = Integer.parseInt(it.next());
                it.remove();
                continue;
            case "-csv":
                it.remove();
                csv = true;
                continue;
            case "-stats":
                it.remove();
                stats = true;
                continue;
            case "-conscrypt":
                it.remove();
                conscrypt = true;
                continue;
            default:
                System.err.printf("Unexpected token: '%s'\n", arg);
                usage();
                break;
        }
    }
}
```
The `parseArgs` method in the `NatsBench2` class is responsible for parsing the command line arguments provided to the program. It takes an array of strings (`args`) as input.

Here is a step-by-step description of what the method does:

1. Creates a new `ArrayList` called `argList` and adds all elements of the `args` array to it.
2. Retrieves the last element of `argList` and assigns it to the `subject` variable.
3. Removes the last element from `argList`.
4. Initializes an iterator called `it` to iterate over the elements of `argList`.
5. Enters a loop that iterates as long as `it` has a next element.
6. Gets the next element from `it` and assigns it to the `arg` variable.
7. Enters a switch statement based on the value of `arg`.
8. For each case in the switch statement, it performs the following actions:
   - `-s`: If the next element does not exist, calls `usage()`. Otherwise, removes the next element from `it`, assigns it to the `urls` variable, and removes it from `argList`.
   - `-tls`: Removes the current element from `it`, sets the `secure` variable to `true`, and continues to the next iteration of the loop.
   - `-np`: If the next element does not exist, calls `usage()`. Otherwise, removes the next element from `it`, parses it as an integer, assigns it to the `numPubs` variable, and removes it from `argList`.
   - `-ns`: If the next element does not exist, calls `usage()`. Otherwise, removes the next element from `it`, parses it as an integer, assigns it to the `numSubs` variable, and removes it from `argList`.
   - `-n`: If the next element does not exist, calls `usage()`. Otherwise, removes the next element from `it`, parses it as an integer, assigns it to the `numMsgs` variable, and removes it from `argList`. Then, removes the next element from `it`.
   - `-ms`: If the next element does not exist, calls `usage()`. Otherwise, removes the next element from `it`, parses it as an integer, assigns it to the `size` variable, and removes it from `argList`.
   - `-csv`: Removes the current element from `it` and sets the `csv` variable to `true`.
   - `-stats`: Removes the current element from `it` and sets the `stats` variable to `true`.
   - `-conscrypt`: Removes the current element from `it` and sets the `conscrypt` variable to `true`.
   - Default case: Prints an error message to `System.err` indicating an unexpected token, calls `usage()`, and breaks out of the switch statement.
9. Continues to the next iteration of the loop.

In summary, the `parseArgs` method processes the command line arguments and assigns the corresponding values to the variables in the `NatsBench2` class. It also handles error cases by calling the `usage` method to display the usage information.

The `parseArgs` method is used to parse the command line arguments passed to the program. It takes an array of strings as input (`args`) and processes each argument to set the corresponding variables or flags.

The method first creates a new list (`argList`) containing all the arguments. It then extracts the last argument from the list and assigns it to the `subject` variable.

Next, the method iterates over the remaining arguments using an iterator. For each argument, it checks if it matches any of the predefined flags ("-s", "-tls", "-np", "-ns", "-n", "-ms", "-csv", "-stats", "-conscrypt"). 

If a flag is found, the method performs a specific action based on the flag. For example, if the flag is "-s", it checks if there is a next argument (i.e., the URL) and assigns it to the `urls` variable. The flag and its associated argument are then removed from the list.

If a flag is not recognized, the method prints an error message and calls the `usage` method.

Overall, the `parseArgs` method allows the program to process and extract information from the command line arguments in a structured manner.
### private static Properties loadProperties(String configPath) 
```java
private static Properties loadProperties(String configPath) {
    try {
        InputStream is = new FileInputStream(configPath);
        Properties prop = new Properties();
        prop.load(is);
        return prop;
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
}
```
The `loadProperties` method in the `NatsBench2` class is responsible for loading a properties file from the specified `configPath` and returning a `Properties` object containing the loaded properties.

Here is a step-by-step description of what this method is doing based on its body:

1. It declares the method `loadProperties` as private, static, and with a return type of `Properties`.

2. It takes a `String` parameter called `configPath` which represents the path to the properties file.

3. It begins a try-catch block to handle any potential `IOExceptions` that may occur while loading the properties from the file.

4. Within the try block, it creates a new `FileInputStream` object `is` using the `configPath` parameter.

5. It creates a new `Properties` object `prop` to store the loaded properties.

6. It calls the `load` method on the `prop` object passing the `is` object as a parameter. This method reads a property list (key and element pairs) from the input stream.

7. It returns the `prop` object representing the loaded properties.

8. If any `IOException` occurs during the try block, it is caught in the catch block.

9. If an `IOException` occurs, it throws a new `RuntimeException` and passes the caught exception as a parameter.

In summary, the `loadProperties` method loads the properties file specified by the `configPath` parameter, reads the properties from the file, and returns a `Properties` object containing the loaded properties. If any `IOExceptions` occur during the loading process, a `RuntimeException` is thrown.

The `loadProperties` method is a static method that takes a `configPath` parameter of type `String`. This method is responsible for loading and returning a `Properties` object from a file specified by the `configPath`.

Here is a breakdown of how the method works:

1. It attempts to open an input stream to the file specified by the `configPath` using the `FileInputStream` class.
2. It creates a new instance of `Properties`.
3. It loads the properties from the input stream into the `Properties` object using the `load` method.
4. Finally, it returns the loaded `Properties` object.

If any IOException occurs during the process, a `RuntimeException` is thrown, indicating an error while loading the properties from the file.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    Properties properties = null;
    try {
        if (args.length == 1 && args[0].endsWith(".properties")) {
            properties = loadProperties(args[0]);
            new NatsBench2(properties).start();
        } else {
            new NatsBench2(args).start();
        }
    } catch (Exception e) {
        System.err.printf("Exiting due to exception [%s]\n", e.getMessage());
        e.printStackTrace();
        System.exit(-1);
    }
    System.exit(0);
}
```
The `main` method in the `NatsBench2` class is used to execute the benchmarking application. It takes an array of strings (`args`) as input parameters.

1. Create a `properties` object and initialize it to null.
2. Try to check if there is one argument passed (`args.length == 1`) and if that argument ends with ".properties".
3. If the above condition is true, call the `loadProperties` method by passing the argument as a parameter and assign the returned properties object to the `properties` variable.
4. Create a new instance of `NatsBench2` class by passing the `properties` object as a parameter and call the `start` method on it.
5. If the condition in step 2 is false, create a new instance of `NatsBench2` class by passing `args` as a parameter and call the `start` method on it.
6. If any exception occurs, print the exception message to the standard error stream and print the stack trace of the exception. Then exit the program with a status code of -1.
7. Finally, exit the program with a status code of 0.

The `main` method in the class `NatsBench2` is the entry point for the program. It accepts command line arguments and performs the following tasks:

1. It initializes a `Properties` object to `null`.
2. It checks if there is exactly one argument provided and that it ends with ".properties". 
   - If the condition is met, it calls the `loadProperties` method to load the properties from the specified file, 
     initializes a new `NatsBench2` object with the loaded properties, and starts it.
   - If the condition is not met, it initializes a new `NatsBench2` object with the command line arguments directly, and starts it.
3. If any exception occurs during the execution, it prints the exception message, the stack trace, and exits with a status code of -1.
4. Finally, it exits the program with a status code of 0.
## NatsBench

**NatsBench**

The `NatsBench` class is a utility class designed for measuring NATS performance. It serves as a Java version of similar utilities in other programming languages like Go and Node. The class includes various tradeoffs to mimic the behavior of other versions, which may result in more complex code. However, for a simpler example without boilerplate, it is recommended to refer to the `autobench` class.
### Options prepareOptions(boolean secure) throws NoSuchAlgorithmException 
```java
Options prepareOptions(boolean secure) throws NoSuchAlgorithmException {
    String[] servers = urls.split(",");
    Options.Builder builder = new Options.Builder();
    builder.noReconnect();
    builder.connectionName("NatsBench");
    builder.servers(servers);
    builder.errorListener(new ErrorListener() {

        @Override
        public void errorOccurred(Connection conn, String error) {
            System.out.printf("An error occurred %s\n", error);
        }

        @Override
        public void exceptionOccurred(Connection conn, Exception exp) {
            System.out.println("An exception occurred...");
            exp.printStackTrace();
        }

        @Override
        public void slowConsumerDetected(Connection conn, Consumer consumer) {
            System.out.println("Slow consumer detected");
        }
    });
    if (stats) {
        builder.turnOnAdvancedStats();
    }
    /**
     * The conscrypt flag is provided for testing with the conscrypt jar. Using it
     * through reflection is deprecated but allows the library to ship without a
     * dependency. Using conscrypt should only require the jar plus the flag. For
     * example, to run after building locally and using the test cert files: java
     * -cp
     * ./build/libs/jnats-2.5.1-SNAPSHOT-examples.jar:./build/libs/jnats-2.5.1-SNAPSHOT-fat.jar:<path
     * to conscrypt.jar> \ -Djavax.net.ssl.keyStore=src/test/resources/keystore.jks
     * -Djavax.net.ssl.keyStorePassword=password \
     * -Djavax.net.ssl.trustStore=src/test/resources/truststore.jks
     * -Djavax.net.ssl.trustStorePassword=password \
     * io.nats.examples.autobench.NatsAutoBench tls://localhost:4443 med conscrypt
     */
    if (conscrypt) {
        try {
            Provider provider = null;
            provider = (Provider) Class.forName("org.conscrypt.OpenSSLProvider").newInstance();
            Security.insertProviderAt(provider, 1);
        } catch (Exception e) {
            e.printStackTrace();
            System.exit(-1);
        }
    }
    if (secure) {
        builder.secure();
    }
    return builder.build();
}
```### public void start() throws Exception 
```java
public void start() throws Exception {
    installShutdownHook();
    System.out.println();
    System.out.printf("Starting benchmark(s) [msgs=%d, msgsize=%d, pubs=%d, subs=%d]\n", numMsgs, size, numPubs, numSubs);
    System.out.printf("Current memory usage is %s / %s / %s free/total/max\n", Utils.humanBytes(Runtime.getRuntime().freeMemory()), Utils.humanBytes(Runtime.getRuntime().totalMemory()), Utils.humanBytes(Runtime.getRuntime().maxMemory()));
    System.out.println("Use ctrl-C to cancel.");
    System.out.println();
    if (this.numPubs > 0 && this.numSubs > 0) {
        runTest("Pub Only", this.numPubs, 0);
        runTest("Pub/Sub", this.numPubs, this.numSubs);
    } else if (this.numPubs > 0) {
        runTest("Pub Only", this.numPubs, 0);
    } else {
        runTest("Sub Only", 0, this.numSubs);
    }
    System.out.println();
    System.out.printf("Final memory usage is %s / %s / %s free/total/max\n", Utils.humanBytes(Runtime.getRuntime().freeMemory()), Utils.humanBytes(Runtime.getRuntime().totalMemory()), Utils.humanBytes(Runtime.getRuntime().maxMemory()));
    Runtime.getRuntime().removeShutdownHook(shutdownHook);
}
```
The `start()` method is defined in the `io.nats.examples.benchmark.NatsBench` class. Here is a step-by-step description of what this method is doing based on its body:

1. Install a shutdown hook to handle termination of the program.
2. Print an empty line for formatting.
3. Print the benchmark settings, including the number of messages (`numMsgs`), message size (`size`), number of publishers (`numPubs`), and number of subscribers (`numSubs`).
4. Print the current memory usage, showing the amount of free, total, and maximum memory available.
5. Print a message instructing the user to use Ctrl-C to cancel.
6. Print an empty line for formatting.
7. Check if both the number of publishers and subscribers are greater than 0.
   - If true, run a test called "Pub Only" with the specified number of publishers and 0 subscribers.
   - Run a test called "Pub/Sub" with the specified number of publishers and subscribers.
8. If only the number of publishers is greater than 0, run a test called "Pub Only" with the specified number of publishers and 0 subscribers.
9. If only the number of subscribers is greater than 0, run a test called "Sub Only" with 0 publishers and the specified number of subscribers.
10. Print an empty line for formatting.
11. Print the final memory usage, showing the amount of free, total, and maximum memory available.
12. Remove the shutdown hook that was installed in step 1.

The `start()` method is responsible for setting up and running benchmark tests based on the provided benchmark settings.

The `start()` method in the class `NatsBench` is responsible for initiating and executing benchmark tests for NATS messaging. This method performs the following actions:

1. Installs a shutdown hook.
2. Prints information about the benchmark tests, including the number of messages, message size, number of publishers (numPubs), and number of subscribers (numSubs).
3. Prints the current memory usage statistics.
4. Displays instructions on how to cancel the benchmark tests.
5. Checks the number of publishers and subscribers to determine the type of test to run.
   - If both numPubs and numSubs are greater than 0, it runs a benchmark test for both publishing and subscribing.
   - If numPubs is greater than 0 and numSubs is 0, it runs a benchmark test for publishing only.
   - If numPubs is 0 and numSubs is greater than 0, it runs a benchmark test for subscribing only.
6. Prints the final memory usage statistics.
7. Removes the previously installed shutdown hook.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench_start.png)

### public void runTest(String title, int pubCount, int subCount) throws Exception 
```java
public void runTest(String title, int pubCount, int subCount) throws Exception {
    final Phaser subReady = new Phaser();
    final Phaser finisher = new Phaser();
    final CompletableFuture<Boolean> starter = new CompletableFuture<>();
    subReady.register();
    finisher.register();
    sent.set(0);
    received.set(0);
    bench = new Benchmark(title);
    // Run Subscribers first
    for (int i = 0; i < subCount; i++) {
        subReady.register();
        finisher.register();
        new Thread(new SyncSubWorker(starter, subReady, finisher, this.numMsgs, this.size, secure), "Sub-" + i).start();
    }
    // Wait for subscribers threads to initialize
    subReady.arriveAndAwaitAdvance();
    if (!errorQueue.isEmpty()) {
        Throwable error = errorQueue.take();
        System.err.printf(error.getMessage());
        error.printStackTrace();
        throw new RuntimeException(error);
    }
    // Now publishers
    if (pubCount != 0) {
        // running pub in another app
        int remaining = this.numMsgs;
        int perPubMsgs = this.numMsgs / pubCount;
        for (int i = 0; i < pubCount; i++) {
            finisher.register();
            if (i == numPubs - 1) {
                perPubMsgs = remaining;
            }
            if (subCount == 0) {
                new Thread(new PubWorker(starter, finisher, perPubMsgs, this.size, secure), "Pub-" + i).start();
            } else {
                new Thread(new PubWorker(starter, finisher, perPubMsgs, this.size, secure), "Pub-" + i).start();
            }
            remaining -= perPubMsgs;
        }
    } else {
        System.out.println("Starting subscribers, time to run the publishers somewhere ...");
    }
    // Start everything running
    starter.complete(Boolean.TRUE);
    // Wait for subscribers and publishers to finish
    finisher.arriveAndAwaitAdvance();
    if (!errorQueue.isEmpty()) {
        Throwable error = errorQueue.take();
        System.err.printf("Error running test [%s]\n", error.getMessage());
        System.err.printf("Latest test sent = %d\n", sent.get());
        System.err.printf("Latest test received = %d\n", received.get());
        Runtime.getRuntime().removeShutdownHook(shutdownHook);
        throw new RuntimeException(error);
    }
    if (subCount == 1 && pubCount > 0 && sent.get() != received.get()) {
        System.out.println("#### Error - sent and received are not equal " + sent.get() + " != " + received.get());
    }
    bench.close();
    if (csv) {
        System.out.println(bench.csv());
    } else {
        System.out.println(bench.report());
    }
}
```
The `runTest` method is a public method defined in the `io.nats.examples.benchmark.NatsBench` class. It takes three parameters: `title`, `pubCount`, and `subCount`, and it throws an `Exception`.

Here is a step-by-step description of what the `runTest` method is doing:

1. Create a `Phaser` named `subReady` to coordinate the subscribers.
2. Create a `Phaser` named `finisher` to coordinate the completion of the test.
3. Create a `CompletableFuture<Boolean>` named `starter` to signal the start of the test.
4. Register the `subReady` `Phaser` to ensure proper synchronization.
5. Register the `finisher` `Phaser` to ensure proper synchronization.
6. Set the `sent` and `received` values to 0.
7. Create a new `Benchmark` instance with the specified `title`.
8. Run the subscribers first:
    a. Register the `subReady` and `finisher` `Phasers`.
    b. Create a new thread for each subscriber using the `SyncSubWorker` class, passing the `starter`, `subReady`, `finisher`, `numMsgs`, `size`, and `secure` parameters.
9. Wait for the subscribers threads to initialize using `subReady.arriveAndAwaitAdvance()`.
10. Check if there are any errors reported by the subscribers. If so, print the error message, print the stack trace, and throw a `RuntimeException`.
11. If there are publishers:
    a. Calculate the number of messages each publisher is responsible for (`perPubMsgs`) based on the total number of messages (`numMsgs`) and the number of publishers (`pubCount`).
    b. Iterate over the number of publishers:
        i. Register the `finisher` `Phaser`.
        ii. Adjust the number of messages for the last publisher if necessary.
        iii. Create a new thread for each publisher using the `PubWorker` class, passing the `starter`, `finisher`, `perPubMsgs`, `size`, and `secure` parameters.
        iv. Update the remaining number of messages.
12. If there are no publishers, print a message indicating that the subscribers are starting and the publishers should be run somewhere else.
13. Signal the start of the test by completing the `starter` `CompletableFuture` with a value of `Boolean.TRUE`.
14. Wait for the subscribers and publishers to finish using `finisher.arriveAndAwaitAdvance()`.
15. Check if there are any errors reported by the subscribers or publishers. If so, print the error message, print the latest test statistics (sent and received counts), unregister the shutdown hook, and throw a `RuntimeException`.
16. If there is only one subscriber and there are publishers, check if the number of sent messages is equal to the number of received messages. If not, print an error message indicating that they are not equal.
17. Close the benchmark.
18. If the `csv` flag is set, print the benchmark results in CSV format. Otherwise, print the benchmark results in a human-readable format.

The `runTest` method is a public void method defined in the `NatsBench` class. It takes three parameters: `title`, `pubCount`, and `subCount`. 

The method is responsible for running a benchmark test for publishing and subscribing messages using the NATS messaging system. 

Here is a breakdown of what the method does:

1. Initializes variables and objects such as `Phaser` synchronizers, a `CompletableFuture`, and counters for sent and received messages.
2. Creates a new `Benchmark` object with the given `title`.
3. Starts a given number of subscriber threads (`subCount`), each represented by a `SyncSubWorker` object, to subscribe to messages.
4. Waits for the subscriber threads to initialize by invoking `subReady.arriveAndAwaitAdvance()`.
5. If there are any errors in the subscriber threads, an error message is printed, and a `RuntimeException` is thrown.
6. Starts a given number of publisher threads (`pubCount`), each represented by a `PubWorker` object, to publish messages.
7. The publisher threads are started and given a portion of the total number of messages to publish.
8. All threads are simultaneously started by invoking `starter.complete(Boolean.TRUE)`.
9. Waits for all subscriber and publisher threads to finish by invoking `finisher.arriveAndAwaitAdvance()`.
10. If there are any errors in the threads, an error message is printed along with the latest sent and received message counts, and a `RuntimeException` is thrown.
11. Checks if the number of sent and received messages is equal. If `subCount` is 1 and `pubCount` is greater than 0, an error message is printed if they are not equal.
12. Closes the `Benchmark` object.
13. Prints the benchmark report in either CSV or regular format depending on the `csv` flag.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench_runTest.png)

### void installShutdownHook() 
```java
void installShutdownHook() {
    shutdownHook = new Thread(new Runnable() {

        @Override
        public void run() {
            System.err.println("\nCaught CTRL-C, shutting down gracefully...\n");
            shutdown.set(true);
            System.err.printf("Sent=%d\n", sent.get());
            System.err.printf("Received=%d\n", received.get());
        }
    });
    Runtime.getRuntime().addShutdownHook(shutdownHook);
}
```
The `installShutdownHook` method in the `NatsBench` class is responsible for setting up a shutdown hook for graceful shutdown of the application. 

Here is a step-by-step description of what the method does:

1. It declares a `Thread` variable named `shutdownHook`.
2. It instantiates a new `Thread` by creating an anonymous inner class that implements the `Runnable` interface. This inner class overrides the `run` method.
3. Inside the overridden `run` method, it prints a message to standard error indicating that the application is shutting down gracefully.
4. It sets a `boolean` flag named `shutdown` to `true` using the `set` method on an instance of the `AtomicBoolean` class.
5. It prints the value of `sent` by calling the `get` method on an instance of the `AtomicLong` class, and formats it using `System.err.printf` to standard error.
6. It prints the value of `received` by calling the `get` method on another instance of the `AtomicLong` class, and formats it using `System.err.printf` to standard error.
7. It assigns the newly created `Thread` to the `shutdownHook` variable.
8. Finally, it adds the `shutdownHook` thread to the JVM's shutdown hooks list using the `addShutdownHook` method from the `Runtime` class. This ensures that the shutdown hook will be executed when the application receives a termination signal.

By doing this, the method ensures that the application is gracefully shut down when a CTRL-C signal is received. It prints some statistics (sent and received message counts) and sets a flag to initiate the shutdown process.

The `installShutdownHook` method in the `NatsBench` class is responsible for setting up a shutdown hook that runs when the program is terminated. 

In the method, a new Thread is created with a `Runnable` implementation that defines the behavior of the shutdown hook. When the shutdown hook's `run` method is invoked, it prints a message indicating that the program is shutting down gracefully. It also sets a `shutdown` flag to true and prints the number of messages sent and received. 

After setting up the shutdown hook, it is registered with the application's runtime using the `addShutdownHook` method of `Runtime.getRuntime()`. This ensures that the shutdown hook is executed when the program terminates.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench_installShutdownHook.png)

### private void parseArgs(String[] args) 
```java
private void parseArgs(String[] args) {
    List<String> argList = new ArrayList<String>(Arrays.asList(args));
    subject = argList.get(argList.size() - 1);
    argList.remove(argList.size() - 1);
    // Anything left is flags + args
    Iterator<String> it = argList.iterator();
    while (it.hasNext()) {
        String arg = it.next();
        switch(arg) {
            case "-s":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                urls = it.next();
                it.remove();
                continue;
            case "-tls":
                it.remove();
                secure = true;
                continue;
            case "-np":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                numPubs = Integer.parseInt(it.next());
                it.remove();
                continue;
            case "-ns":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                numSubs = Integer.parseInt(it.next());
                it.remove();
                continue;
            case "-n":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                numMsgs = Integer.parseInt(it.next());
                // hashModulo = numMsgs / 100;
                it.remove();
                continue;
            case "-ms":
                if (!it.hasNext()) {
                    usage();
                }
                it.remove();
                size = Integer.parseInt(it.next());
                it.remove();
                continue;
            case "-csv":
                it.remove();
                csv = true;
                continue;
            case "-stats":
                it.remove();
                stats = true;
                continue;
            case "-conscrypt":
                it.remove();
                conscrypt = true;
                continue;
            default:
                System.err.printf("Unexpected token: '%s'\n", arg);
                usage();
                break;
        }
    }
}
```
The `parseArgs` method in the `NatsBench` class is responsible for parsing and processing the command line arguments passed to the program. Here is a step-by-step description of what the method does:

1. Initializes an empty `ArrayList` called `argList` to store the command line arguments.
2. Adds all the arguments passed to the program to the `argList`.
3. Extracts the last argument from the `argList` and assigns it to the `subject` variable. This argument is assumed to be the subject to publish or subscribe to.
4. Removes the last element from the `argList` since it has been assigned to the `subject` variable.
5. Iterates over each argument in the `argList` using an iterator.
6. Checks the value of the current argument using a switch statement.
7. If the argument is `-s`, it checks if there is a next argument available. If not, it calls the `usage` method. If yes, it removes the current argument from the `argList`, assigns the next argument to the `urls` variable, and removes the next argument from the `argList`.
8. If the argument is `-tls`, it removes the argument from the `argList` and sets the `secure` variable to `true`.
9. If the argument is `-np`, it checks if there is a next argument available. If not, it calls the `usage` method. If yes, it removes the current argument from the `argList`, parses the next argument as an integer, assigns it to the `numPubs` variable, and removes the next argument from the `argList`.
10. If the argument is `-ns`, it checks if there is a next argument available. If not, it calls the `usage` method. If yes, it removes the current argument from the `argList`, parses the next argument as an integer, assigns it to the `numSubs` variable, and removes the next argument from the `argList`.
11. If the argument is `-n`, it checks if there is a next argument available. If not, it calls the `usage` method. If yes, it removes the current argument from the `argList`, parses the next argument as an integer, assigns it to the `numMsgs` variable, removes the next argument from the `argList`, and continues to the next iteration of the loop.
12. If the argument is `-ms`, it checks if there is a next argument available. If not, it calls the `usage` method. If yes, it removes the current argument from the `argList`, parses the next argument as an integer, assigns it to the `size` variable, removes the next argument from the `argList`, and continues to the next iteration of the loop.
13. If the argument is `-csv`, it removes the argument from the `argList` and sets the `csv` variable to `true`.
14. If the argument is `-stats`, it removes the argument from the `argList` and sets the `stats` variable to `true`.
15. If the argument is `-conscrypt`, it removes the argument from the `argList` and sets the `conscrypt` variable to `true`.
16. If the argument does not match any of the above cases, it prints an error message to `System.err`, calling the `usage` method, and breaks the switch statement.
17. The loop continues to the next iteration until all arguments in the `argList` have been processed.

Overall, the purpose of the `parseArgs` method is to extract the relevant command line arguments and assign them to the corresponding variables in the `NatsBench` class, performing any necessary validation along the way.

The `parseArgs` method is responsible for parsing the command line arguments passed to the program. It takes an array of strings `args` as its input. 

The method first creates a new ArrayList called `argList` and populates it with the elements of the `args` array. 

Next, it extracts the last element from `argList` and assigns it to the `subject` variable. The extracted element is then removed from `argList`. 

After that, the method iterates over the remaining elements in `argList` using an iterator. For each element, it checks if it matches any of the supported flags. If a match is found, it performs the corresponding action.

The supported flags and their corresponding actions are as follows:

- `-s`: If the next element exists, it is considered as the value for the `urls` variable. The next element and the flag itself are then removed from `argList`.
- `-tls`: The flag itself is removed from `argList` and the `secure` variable is set to `true`.
- `-np`: If the next element exists, it is parsed as an integer and assigned to the `numPubs` variable. The next element and the flag itself are then removed from `argList`.
- `-ns`: If the next element exists, it is parsed as an integer and assigned to the `numSubs` variable. The next element and the flag itself are then removed from `argList`.
- `-n`: If the next element exists, it is parsed as an integer and assigned to the `numMsgs` variable. The next element and the flag itself are then removed from `argList`.
- `-ms`: If the next element exists, it is parsed as an integer and assigned to the `size` variable. The next element and the flag itself are then removed from `argList`.
- `-csv`: The flag itself is removed from `argList` and the `csv` variable is set to `true`.
- `-stats`: The flag itself is removed from `argList` and the `stats` variable is set to `true`.
- `-conscrypt`: The flag itself is removed from `argList` and the `conscrypt` variable is set to `true`.

If none of the supported flags are matched, it prints an error message and calls the `usage` method.

Overall, the `parseArgs` method extracts the necessary information from the command line arguments and assigns them to the corresponding variables, while also handling any potential errors.

![sequence diagram](./images/io_nats_examples_benchmark_NatsBench_parseArgs.png)

### private static Properties loadProperties(String configPath) 
```java
private static Properties loadProperties(String configPath) {
    try {
        InputStream is = new FileInputStream(configPath);
        Properties prop = new Properties();
        prop.load(is);
        return prop;
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
}
```
### Method: `loadProperties` 

This method is defined in the class `io.nats.examples.benchmark.NatsBench`.

#### Description

The `loadProperties` method loads properties from a configuration file specified by the `configPath` parameter. 

#### Parameters

- `configPath`: A string representing the path to the configuration file.

#### Return Value

- Returns an instance of the `Properties` class, which contains the loaded properties.

#### Steps

1. Open a try block.
2. Declare a variable `is` of type `InputStream` and initialize it with a new instance of `FileInputStream`, passing the `configPath` as an argument.
3. Declare a variable `prop` of type `Properties` and initialize it with a new instance of `Properties`.
4. Call the `load` method on the `prop` object, passing `is` as an argument. This will load the properties from the input stream.
5. Close the try block and return the `prop` object.
6. If an `IOException` occurs during the execution of the try block, catch it and throw a new `RuntimeException` with the caught `IOException` as its cause.

The `loadProperties` method implemented in the `NatsBench` class of the `io.nats.examples.benchmark` package is responsible for loading properties from a configuration file specified by the `configPath` parameter. 

The method first attempts to create an input stream from the file using the `FileInputStream` class. It then instantiates a `Properties` object and loads the properties from the input stream using the `load` method. Finally, it returns the loaded properties.

If an `IOException` occurs during the process, a `RuntimeException` is thrown, indicating a failure to load the properties.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    args = "-s nats://192.168.50.183:4222 -csv foo".split(" ");
    Properties properties = null;
    try {
        if (args.length == 1 && args[0].endsWith(".properties")) {
            properties = loadProperties(args[0]);
            new NatsBench(properties).start();
        } else {
            new NatsBench(args).start();
        }
    } catch (Exception e) {
        System.err.printf("Exiting due to exception [%s]\n", e.getMessage());
        e.printStackTrace();
        System.exit(-1);
    }
    System.exit(0);
}
```
The `main` method in class `io.nats.examples.benchmark.NatsBench` is the entry point of the program. It takes the command-line arguments as input and performs a series of steps to initialize and start the benchmarking process. Here is a step-by-step description of what the method does:

1. The `args` variable is reassigned with a test set of command-line arguments for demonstration purposes. These arguments consist of the NATS server URL (`-s nats://192.168.50.183:4222`) and a flag for generating a CSV file (`-csv foo`). The original command-line arguments are replaced with this test set.

2. The `properties` variable is declared and initialized as `null`.

3. A `try-catch` block is used to handle any exception that might occur during the execution of the following code.

4. The `if` statement checks if the length of the `args` array is equal to 1 and if the value of the first element in the array ends with `.properties`. This condition is used to determine whether the command-line argument is a properties file path.

5. If the `if` condition is satisfied, the `loadProperties` method is called with the argument `args[0]` to load the properties file and assign it to the `properties` variable.

6. If the `if` condition is not satisfied, the `else` block is executed. In this block, a new instance of the `NatsBench` class is created with the `args` array as the constructor argument.

7. The `start` method is called on the `NatsBench` instance to begin the benchmarking process.

8. If any exception occurs within the `try` block, the `catch` block is executed. The exception message is printed to the standard error stream using `System.err.printf`, and the exception stack trace is printed using `e.printStackTrace()`. Finally, the program is terminated with a non-zero status code by calling `System.exit(-1)`.

9. If no exception occurs, the program is terminated with a zero status code by calling `System.exit(0)`.

In summary, the `main` method initializes the command-line arguments, loads properties if the argument is a path to a properties file, creates a `NatsBench` instance, starts the benchmarking process, handles any exceptions that occur, and terminates the program with an appropriate status code.

The `main` method in the `NatsBench` class is the entry point for the benchmark program. It receives command-line arguments, sets up properties, and starts the benchmark. 

The method first sets the `args` variable to a preset value using the `-s` and `-csv` options. Then, it initializes the `properties` variable to `null`. 

In the `try` block, the method checks if `args` has only one argument and if that argument is a properties file. If it is, the method loads the properties from the file using the `loadProperties` method and creates a new instance of `NatsBench` with those properties. If not, it creates a new instance of `NatsBench` with the original command-line arguments.

If an exception occurs during the setup or execution of the benchmark, the method catches the exception, prints an error message to the console, prints the stack trace, and exits with a status code of -1.

Finally, the method exits with a status code of 0, indicating successful execution.
## Benchmark

**Benchmark**

The `Benchmark` class is a utility class that extends the `Sample` class. It provides functionality for collecting and calculating benchmark metrics. This class can be used to measure and analyze the performance of different code snippets or algorithms.
### public final void close() 
```java
public final void close() {
    while (subChannel.size() > 0) {
        subs.addSample(subChannel.poll());
    }
    while (pubChannel.size() > 0) {
        pubs.addSample(pubChannel.poll());
    }
    if (subs.hasSamples()) {
        start = subs.getStart();
        end = subs.getEnd();
        if (pubs.hasSamples()) {
            end = Math.min(end, pubs.getEnd());
        }
    } else {
        start = pubs.getStart();
        end = pubs.getEnd();
    }
    msgBytes = pubs.msgBytes + subs.msgBytes;
    ioBytes = pubs.ioBytes + subs.ioBytes;
    msgCnt = pubs.msgCnt + subs.msgCnt;
    jobMsgCnt = pubs.jobMsgCnt + subs.jobMsgCnt;
}
```
The `close()` method in the `io.nats.examples.benchmark.Benchmark` class performs the following steps:

1. It checks if the `subChannel` has any remaining elements using the `size()` method.
2. If there are elements in the `subChannel`, it retrieves the element using the `poll()` method and adds it to the `subs` object through the `addSample()` method.
3. The process is repeated for the `pubChannel` and the retrieved elements are added to the `pubs` object.
4. It checks if the `subs` object has any samples using the `hasSamples()` method.
5. If `subs` has samples, it sets the `start` and `end` variables to the values of `subs.getStart()` and `subs.getEnd()` respectively.
6. If the `pubs` object also has samples, it sets the `end` variable to the minimum of its current value and `pubs.getEnd()`.
7. If `subs` does not have any samples, it sets the `start` and `end` variables to the values of `pubs.getStart()` and `pubs.getEnd()` respectively.
8. It computes the total message bytes by summing the `msgBytes` values of `pubs` and `subs`.
9. It computes the total IO bytes by summing the `ioBytes` values of `pubs` and `subs`.
10. It computes the total message count by summing the `msgCnt` values of `pubs` and `subs`.
11. It computes the job message count by summing the `jobMsgCnt` values of `pubs` and `subs`.

Note: The exact behavior and usage of the `subChannel`, `subs`, `pubChannel`, and `pubs` objects are not specified in the `close()` method. More information about these objects and related classes is required to fully understand the method's functionality.

The `close` method in the `Benchmark` class is used to perform cleanup and calculate statistics related to message publishing and subscription channels. 

The method first collects all remaining samples from the subscription channel and adds them to a `subs` object. It then does the same for the publishing channel, adding samples to a `pubs` object. 

Next, it checks if the `subs` object has any samples. If it does, it sets the `start` and `end` variables by taking the start and end values from the `subs` object. If the `pubs` object also has samples, it updates the `end` variable to be the minimum of the current `end` value and the `end` value from the `pubs` object.

If the `subs` object does not have any samples, it sets the `start` and `end` variables based on the `pubs` object.

Finally, the method calculates and updates the total message bytes, IO bytes, message count, and job message count by summing the corresponding values from the `pubs` and `subs` objects.

Overall, the `close` method is responsible for cleaning up resources and calculating statistics related to message publishing and subscription channels in a benchmark scenario.

![sequence diagram](./images/io_nats_examples_benchmark_Benchmark_close.png)

### public final String report() 
```java
public final String report() {
    StringBuilder sb = new StringBuilder();
    sb.append(String.format("%s stats: %s\n", name, this));
    if (pubs.hasSamples()) {
        String indent = " ";
        if (subs.hasSamples()) {
            sb.append(String.format("%sPub stats: %s\n", indent, pubs));
            indent = "  ";
        }
        if (pubs.getSamples().size() > 1) {
            for (Sample stat : pubs.getSamples()) {
                sb.append(String.format("%s[%2d] %s (%d msgs)\n", indent, pubs.getSamples().indexOf(stat) + 1, stat, stat.jobMsgCnt));
            }
            sb.append(String.format("%s %s\n", indent, pubs.statistics()));
        }
    }
    if (subs.hasSamples()) {
        String indent = " ";
        sb.append(String.format("%sSub stats: %s\n", indent, subs));
        indent = "  ";
        if (subs.getSamples().size() > 1) {
            for (Sample stat : subs.getSamples()) {
                sb.append(String.format("%s[%2d] %s (%d msgs)\n", indent, subs.getSamples().indexOf(stat) + 1, stat, stat.jobMsgCnt));
            }
            sb.append(String.format("%s %s\n", indent, subs.statistics()));
        }
    }
    return sb.toString();
}
```
The method `report()` in the class `io.nats.examples.benchmark.Benchmark` is used to generate a report based on the statistics collected by the benchmarking process. The report includes information about the publishing and subscribing activities.

Here is a step-by-step description of the method:

1. Create a new `StringBuilder` object to store the report content.

2. Append the name of the benchmark followed by the word "stats" and a colon, using the `String.format()` method to format the string and add it to the `StringBuilder`.

3. Check if there are any samples collected for publishing activities (`pubs.hasSamples()`).

4. If there are samples, create a string variable called `indent` and assign it a space character.

5. If there are also samples collected for subscribing activities (`subs.hasSamples()`), append the word "Pub stats" to the report with an indentation of one space and add it to the `StringBuilder`. Then update the `indent` variable to contain two space characters.

6. Check if there is more than one sample collected for publishing activities (`pubs.getSamples().size() > 1`).

7. If there are multiple samples, iterate over each sample using a for loop.

8. Append the index of the current sample, the sample information, and the number of messages processed by the sample to the report using the `String.format()` method and the `indexOf()` method of the `List` object returned by `pubs.getSamples()`. The index is incremented by 1 to match the displayed index.

9. After the loop, append the summary statistics of the publishing activities (`pubs.statistics()`) to the report with the appropriate indentation.

10. Check if there are any samples collected for subscribing activities (`subs.hasSamples()`).

11. If there are samples, update the `indent` variable to contain one space character and append the word "Sub stats" to the report with the appropriate indentation and add it to the `StringBuilder`.

12. Update the `indent` variable to contain two space characters.

13. Check if there are multiple samples collected for subscribing activities (`subs.getSamples().size() > 1`).

14. If there are multiple samples, iterate over each sample using a for loop.

15. Append the index of the current sample, the sample information, and the number of messages processed by the sample to the report using the `String.format()` method and the `indexOf()` method of the `List` object returned by `subs.getSamples()`. The index is incremented by 1 to match the displayed index.

16. After the loop, append the summary statistics of the subscribing activities (`subs.statistics()`) to the report with the appropriate indentation.

17. Finally, return the generated report as a string by calling the `toString()` method on the `StringBuilder` object.

The `report()` method in the `Benchmark` class is used to generate a report of the statistics gathered during benchmarking. 

The method first creates a `StringBuilder` object to store the report. It then appends the name of the benchmark and its corresponding statistics to the report.

If there are sample statistics for publishing (i.e., `pubs.hasSamples()` returns true), the report appends the publishing statistics. It first checks if there are also sample statistics for subscribing. If so, it indents the following publishing statistics. 

If there are more than one sample statistics for publishing, the method iterates over each sample and appends its index, performance metrics, and the number of messages used in the benchmark. Finally, it appends the overall statistics for publishing.

If there are sample statistics for subscribing, the method appends the subscribing statistics. It indents the following subscribing statistics. 

If there are more than one sample statistics for subscribing, the method iterates over each sample and appends its index, performance metrics, and the number of messages used in the benchmark. Finally, it appends the overall statistics for subscribing.

The method then returns the report as a string.

![sequence diagram](./images/io_nats_examples_benchmark_Benchmark_report.png)

### public final String csv() 
```java
public final String csv() {
    StringBuilder sb = new StringBuilder();
    String header = "#RunID, ClientID, Test Msgs, MsgsPerSec, BytesPerSec, Total Msgs, Total Bytes, DurationSecs";
    sb.append(String.format("%s stats: %s\n", name, this));
    sb.append(header);
    sb.append("\n");
    sb.append(csvLines(subs, "S"));
    sb.append(csvLines(pubs, "P"));
    return sb.toString();
}
```
The `csv()` method in the `Benchmark` class is used to generate a CSV (Comma-Separated Values) report based on the provided attributes.

Here is a step-by-step description of what this method does based on its BODY:

1. It begins by creating a new `StringBuilder` object to store the generated CSV report.
2. It defines a string variable `header` which contains the column names for the report.
3. It appends the name of the benchmark and its related statistics to the report using the `String.format()` method. The format specifier `%s` is replaced with the name of the benchmark and `this` refers to the current object (which is the benchmark itself).
4. It appends the `header` string to the report.
5. It appends a new line character (`\n`) to the report.
6. It then calls the `csvLines` method twice, passing the `subs` and `pubs` attributes along with the strings `"S"` and `"P"` respectively. The `csvLines` method is responsible for generating the CSV lines for the given subs/pubs attributes and their respective identifiers.
7. Finally, it returns the generated CSV report as a string by calling the `toString()` method on the `StringBuilder` object.

Note: The specifics of the `csvLines()` method are not provided, so the exact details of how the CSV lines are generated for the `subs` and `pubs` attributes are not included in this description.

The method `csv()` in the `Benchmark` class is used to generate a CSV (Comma Separated Values) representation of the benchmark statistics. 

The method starts by creating a `StringBuilder` object to store the CSV string. 

It then adds a header line to the CSV string, which contains the column names for the various statistics being measured. 

Next, it appends the benchmark name and its associated statistics to the CSV string. 

After that, it adds CSV lines for each subscriber (identified by 'S') and publisher (identified by 'P') in the benchmark. These lines contain the specific statistics for each subscriber and publisher. 

Finally, it returns the CSV string by converting the `StringBuilder` to a `String`. 

Overall, this method aggregates and formats the benchmark statistics into a CSV format for further analysis and presentation.

![sequence diagram](./images/io_nats_examples_benchmark_Benchmark_csv.png)

### String csvLines(SampleGroup grp, String prefix) 
```java
String csvLines(SampleGroup grp, String prefix) {
    StringBuilder sb = new StringBuilder();
    int j = 0;
    for (Sample stat : grp.getSamples()) {
        String line = String.format("%s,%s%d,%d,%d,%.2f,%d,%d,%.4f", runId, prefix, j++, stat.getJobMsgCnt(), stat.rate(), stat.throughput(), stat.msgCnt, stat.msgBytes, (double) stat.duration() / 1000000000.0);
        sb.append(line);
        sb.append("\n");
    }
    return sb.toString();
}
```
The `csvLines` method defined in the `io.nats.examples.benchmark.Benchmark` class takes two parameters: `SampleGroup grp` and `String prefix`. It returns a CSV-formatted string representing the statistical data of the provided `SampleGroup` object.

Here's a step-by-step description of what the method does based on its body:

1. Create a new `StringBuilder` object named `sb` to store the csv lines.
2. Initialize an integer variable `j` with a value of 0 for line numbering.
3. Iterate over each `Sample` object in the `SampleGroup` using a for-each loop:
    a. Format a line of CSV data using the current `Sample` object and other relevant parameters.
    b. Append the formatted line to the `sb` object.
    c. Append a new line character to the `sb` object to separate rows.
4. After iterating through all the `Sample` objects, convert the `sb` object to a string using the `toString()` method.
5. Return the resulting CSV-formatted string.

The CSV format is as follows:
```
<runId>,<prefix><lineNumber>,<stat.getJobMsgCnt()>,<stat.rate()>,<stat.throughput()>,<stat.msgCnt>,<stat.msgBytes>,<stat.duration() / 1000000000.0>
```
- `<runId>` is the identifier of the current benchmark run.
- `<prefix>` is a prefix string passed as a parameter.
- `<lineNumber>` is an incrementing value starting from 0 to number the lines.
- `<stat.getJobMsgCnt()>` returns the job message count of the current `Sample` object.
- `<stat.rate()>` returns the rate of the current `Sample` object.
- `<stat.throughput()>` returns the throughput of the current `Sample` object.
- `<stat.msgCnt>` returns the message count of the current `Sample` object.
- `<stat.msgBytes>` returns the message bytes of the current `Sample` object.
- `<stat.duration() / 1000000000.0>` returns the duration in seconds of the current `Sample` object.

The method `csvLines` in the class `io.nats.examples.benchmark.Benchmark` takes a `SampleGroup` object and a `String` prefix as parameters. It creates a StringBuilder to hold the CSV lines and initializes a counter `j` to 0. 

The method then iterates over each `Sample` object in the `SampleGroup` and formats a line of CSV data using the properties of the `Sample` object, `runId`, the `prefix`, and `j`. The formatted line is then appended to the `StringBuilder` followed by a new line character.

Finally, the method returns the contents of the `StringBuilder` as a `String`, which represents the CSV lines for the given `SampleGroup` and prefix.

![sequence diagram](./images/io_nats_examples_benchmark_Benchmark_csvLines.png)

## JsPublishInRoundsBench

**JsPublishInRoundsBench**

The `JsPublishInRoundsBench` class is a public class that is used for benchmarking the publishing of JavaScript code in rounds.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    // TO RUN WITH ARGS FROM IDE, ADD A LINE LIKE THESE
    // args = "-r 100 -p 128".split(" ");
    // args = "-r 250 -p 100".split(" ");
    // args = "myhost:4222 -r 1000 -p 64".split(" ");
    // args = "-r 500 -p 64 -o file -c 2".split(" ");
    // args = "help".split(" ");
    Arguments a = readArgs(args);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(a.server, true))) {
        JetStreamManagement jsm = nc.jetStreamManagement();
        StreamConfiguration.Builder builder = StreamConfiguration.builder().name(a.stream).storageType(a.file ? StorageType.File : StorageType.Memory).subjects(a.subject);
        if (a.replicas > 0) {
            builder.replicas(a.replicas);
        }
        StreamConfiguration sc = builder.build();
        try {
            jsm.addStream(sc);
            nc.flush(Duration.ofSeconds(5));
        } catch (Exception e) {
            System.out.println(e);
        }
        JetStream js = nc.jetStream();
        final Message m = NatsMessage.builder().subject(a.subject).data(new byte[a.payloadSize]).build();
        int sent = 0;
        int failed = 0;
        long totalElapsed = 0;
        while ((sent + failed) < a.totalMsgs) {
            long start = System.currentTimeMillis();
            List<CompletableFuture<PublishAck>> futures = new ArrayList<>();
            for (int x = 0; x < a.roundSize; x++) {
                futures.add(js.publishAsync(m));
            }
            while (futures.size() > 0) {
                List<CompletableFuture<PublishAck>> notDone = new ArrayList<>();
                for (CompletableFuture<PublishAck> f : futures) {
                    if (f.isDone()) {
                        if (f.isCompletedExceptionally()) {
                            failed++;
                        } else {
                            sent++;
                        }
                    } else {
                        notDone.add(f);
                    }
                }
                futures = notDone;
            }
            long roundElapsed = System.currentTimeMillis() - start;
            totalElapsed += roundElapsed;
            if ((sent + failed) % 10_000 == 0) {
                long pubPerSec = totalElapsed == 0 ? 0 : (sent + failed) * 1000L / totalElapsed;
                System.out.println("Sent " + sent + " | Failed " + failed + " | " + (sent + failed) + " | Round Elapsed " + roundElapsed + " | Total Elapsed " + totalElapsed + " | Pub/Sec " + pubPerSec);
            }
        }
        long pubPerSec = (sent + failed) * 1000L / totalElapsed;
        System.out.println("\nFINAL Sent " + sent + " | Failed " + failed + " | " + (sent + failed) + " | Total Elapsed " + totalElapsed + " | Pub/Sec " + pubPerSec);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `JsPublishInRoundsBench` class performs the following steps:

1. It reads the arguments passed to the program and creates an `Arguments` object to hold the parsed values.
2. It establishes a connection to the NATS server by calling `Nats.connect()` with the server options created using `ExampleUtils.createExampleOptions()` method.
3. It obtains a `JetStreamManagement` instance from the connection to manage JetStream streams.
4. It creates a `StreamConfiguration.Builder` object to configure the JetStream stream. The configuration includes the stream name, storage type (File or Memory), and subjects.
5. If the `-r` argument specifies the number of replicas, it sets the replicas value in the builder object.
6. It builds the stream configuration using the builder object.
7. It adds the stream to JetStream by calling `addStream()` method of `JetStreamManagement`. If an exception occurs, it is caught and printed.
8. It flushes the connection to ensure that all pending messages are sent to the server.
9. It obtains a `JetStream` instance from the connection to perform publishing operations.
10. It creates a `Message` object to represent the message to be published. The message includes the subject and a byte array as the payload.
11. It initializes counters for the number of messages sent, failed, and the total elapsed time.
12. It enters a loop that continues until the total number of sent and failed messages reaches the specified `totalMsgs` value.
13. Inside the loop, it records the start time of the current round.
14. It creates a list of `CompletableFuture` objects to hold the results of asynchronous publishing operations.
15. It loops `roundSize` number of times and adds `js.publishAsync(m)` calls to the list of futures.
16. Inside a nested loop, it checks if any of the futures have completed.
17. If a future is completed and not completed exceptionally, it increments the `sent` counter. Otherwise, it increments the `failed` counter.
18. It keeps track of the futures that are not done in a new list.
19. It assigns the new list of futures to the original list to continue processing.
20. It calculates the elapsed time for the round and adds it to the `totalElapsed` counter.
21. If the number of sent and failed messages is a multiple of 10,000, it calculates the publication rate per second and prints the progress.
22. After the loop, it calculates the publication rate per second for all messages and prints the final statistics.
23. If any exception occurs during the process, it prints the stack trace.

The `main` method in the `JsPublishInRoundsBench` class is responsible for executing a performance benchmark for publishing messages to a NATS JetStream stream. 

Here is a high-level overview of what the method does:

1. Reads the command-line arguments and parses them using the `readArgs` method.
2. Establishes a connection to the NATS server using the provided server URL.
3. Creates a JetStreamManagement object to manage JetStream.
4. Builds a StreamConfiguration object with the specified stream name, storage type, and subject.
5. Adds the stream using the JetStreamManagement object.
6. Publishes messages asynchronously to the stream in multiple rounds based on the round size argument.
7. Tracks the number of messages sent, failed, and the elapsed time for each round.
8. Prints the progress and performance metrics periodically.
9. Prints the final metrics at the end of the benchmark.
10. Closes the connection to the NATS server.

This method allows for the benchmarking of message publishing performance using NATS JetStream and provides insights into the number of messages sent, failed, and the publishing rate.

![sequence diagram](./images/io_nats_examples_benchmark_JsPublishInRoundsBench_main.png)

### private static Arguments readArgs(String[] args) 
```java
private static Arguments readArgs(String[] args) {
    Arguments a = new Arguments();
    if (args.length > 0) {
        for (int x = 0; x < args.length; x++) {
            switch(args[x]) {
                case "-m":
                    a.totalMsgs = Integer.parseInt(args[++x]);
                    break;
                case "-p":
                    a.payloadSize = Integer.parseInt(args[++x]);
                    break;
                case "-r":
                    a.roundSize = Integer.parseInt(args[++x]);
                    break;
                case "-c":
                    a.replicas = Integer.parseInt(args[++x]);
                    break;
                case "-o":
                    a.file = args[++x].equalsIgnoreCase("file");
                    break;
                case "-t":
                    a.stream = args[++x];
                    break;
                case "-u":
                    a.subject = args[++x];
                    break;
                case "help":
                    System.err.println(usageString + defaultArgs());
                    System.exit(-1);
                default:
                    a.server = args[x];
                    break;
            }
        }
    }
    return a;
}
```
**Step-by-step description of the `readArgs` method:**

1. Create a new `Arguments` object called `a`.
2. Check if the `args` array has any elements (`args.length > 0`).
3. If it does, start a loop that iterates through each element of the `args` array.
4. Inside the loop, check the value of the current element (`args[x]`) using a switch statement.
5. For each case, perform the following actions:
   - **case "-m"**: Set the `totalMsgs` property of `a` to the integer value of the next element in the `args` array (`Integer.parseInt(args[++x])`).
   - **case "-p"**: Set the `payloadSize` property of `a` to the integer value of the next element in the `args` array.
   - **case "-r"**: Set the `roundSize` property of `a` to the integer value of the next element in the `args` array.
   - **case "-c"**: Set the `replicas` property of `a` to the integer value of the next element in the `args` array.
   - **case "-o"**: Set the `file` property of `a` to `true` if the next element in the `args` array is equal to the string "file", `false` otherwise.
   - **case "-t"**: Set the `stream` property of `a` to the next element in the `args` array.
   - **case "-u"**: Set the `subject` property of `a` to the next element in the `args` array.
   - **case "help"**: Print an error message to the standard error stream, including the usage string and default arguments, and exit the system with a status of -1.
   - **default**: Set the `server` property of `a` to the current element (`args[x]`).
6. Return the `a` object.


The `readArgs` method is a static method that takes an array of string arguments (`args`) as input and returns an instance of the `Arguments` class. This method is responsible for parsing the command-line arguments and populating the fields of the `Arguments` object with the corresponding values.

The method first creates a new instance of the `Arguments` class. It then checks if the length of the input `args` array is greater than 0. If so, it proceeds to iterate through the elements of the array.

Inside the loop, there is a `switch` statement that checks each argument value. Depending on the value, different fields of the `Arguments` object are assigned values. Here are the different cases:

- `-m`: The `totalMsgs` field of `Arguments` is set to the integer value of the next argument.
- `-p`: The `payloadSize` field of `Arguments` is set to the integer value of the next argument.
- `-r`: The `roundSize` field of `Arguments` is set to the integer value of the next argument.
- `-c`: The `replicas` field of `Arguments` is set to the integer value of the next argument.
- `-o`: The `file` field of `Arguments` is set to `true` if the next argument is "file", otherwise it is set to `false`.
- `-t`: The `stream` field of `Arguments` is set to the value of the next argument.
- `-u`: The `subject` field of `Arguments` is set to the value of the next argument.
- `help`: If the argument is "help", an error message is printed to `System.err` with the usage string and default arguments. Then the program exits with a return value of -1.
- Default: If none of the above cases match, the argument value is assumed to be the server value and is assigned to the `server` field of `Arguments`.

After the loop finishes iterating through all the arguments, the method returns the `Arguments` object.

Overall, the `readArgs` method provides a way to parse command-line arguments in a specific format and populate an `Arguments` object with the corresponding values.

![sequence diagram](./images/io_nats_examples_benchmark_JsPublishInRoundsBench_readArgs.png)

## SampleGroup

**SampleGroup**

The `SampleGroup` class is a subclass of the `Sample` class. It inherits the properties and methods of the parent class and can be used to represent a group or collection of samples.
### public void addSample(Sample stat) 
```java
public void addSample(Sample stat) {
    samples.add(stat);
    if (samples.size() == 1) {
        start = stat.start;
        end = stat.end;
    }
    this.ioBytes += stat.ioBytes;
    this.jobMsgCnt += stat.jobMsgCnt;
    this.msgCnt += stat.msgCnt;
    this.msgBytes += stat.msgBytes;
    this.start = Math.min(this.start, stat.start);
    this.end = Math.max(this.end, stat.end);
}
```
The `addSample` method in the `SampleGroup` class is used to add a new sample to the group. Here is a step-by-step description of what the method is doing:

1. Add the input `stat` sample to the `samples` list.
2. Check if the size of the `samples` list is equal to 1, indicating that it's the first sample added to the group.
   - If true, set the `start` and `end` variables of the group to the same values as the `stat` sample's `start` and `end` variables.
3. Increase the `ioBytes` variable of the group by the value of `stat.ioBytes`.
4. Increase the `jobMsgCnt` variable of the group by the value of `stat.jobMsgCnt`.
5. Increase the `msgCnt` variable of the group by the value of `stat.msgCnt`.
6. Increase the `msgBytes` variable of the group by the value of `stat.msgBytes`.
7. Update the `start` variable of the group to the minimum value between the current `start` value and `stat.start`.
8. Update the `end` variable of the group to the maximum value between the current `end` value and `stat.end`.

Note: The `Sample` class is not provided in the question, so the specific details of its properties and methods are unclear.

The `addSample` method in the `SampleGroup` class is used to add a new `Sample` object to the collection of samples. It updates various statistics and properties of the `SampleGroup` based on the values of the added `Sample` object. 

Specifically, the method performs the following operations:

1. The `Sample` object is added to the `samples` collection.
2. If the `samples` collection size is 1 (i.e., this is the first sample being added), the `start` and `end` properties of the `SampleGroup` are set to the `start` and `end` properties of the added `Sample` object.
3. The `ioBytes`, `jobMsgCnt`, `msgCnt`, and `msgBytes` properties of the `SampleGroup` are incremented by the corresponding properties of the added `Sample` object.
4. The `start` property of the `SampleGroup` is updated to the minimum value between the current `start` property and the `start` property of the added `Sample` object.
5. The `end` property of the `SampleGroup` is updated to the maximum value between the current `end` property and the `end` property of the added `Sample` object.

Overall, this method updates the statistics and properties of the `SampleGroup` based on the values of the added `Sample` object, allowing for analysis and comparison of the samples within the group.

![sequence diagram](./images/io_nats_examples_benchmark_SampleGroup_addSample.png)

### public long minRate() 
```java
public long minRate() {
    long min = (samples.isEmpty() ? 0L : samples.get(0).rate());
    for (Sample s : samples) {
        min = Math.min(min, s.rate());
    }
    return min;
}
```
The `minRate()` method is implemented in the `SampleGroup` class located in the `io.nats.examples.benchmark` package. It calculates the minimum rate among all the samples stored in the `samples` list.

Here is a step-by-step description of the method:

1. Initialize the `min` variable to 0. This variable will hold the minimum rate value. If the list of samples (`samples`) is empty, the value of `min` remains 0. Otherwise, it is set to the rate of the first sample in the list (`samples.get(0).rate()`).

2. Iterate through each sample (`s`) in the `samples` list.

3. Inside the loop, compare the rate of the current sample (`s.rate()`) with the current value of `min` using the `Math.min()` function.

4. If the rate of the current sample is smaller than the current value of `min`, update the value of `min` to the rate of the current sample.

5. Repeat steps 3 and 4 for each sample in the `samples` list.

6. After the loop, all samples have been checked, and the `min` variable holds the minimum rate value among all the samples.

7. Finally, return the value of `min` as the result of the `minRate()` method.

So overall, the `minRate()` method calculates and returns the minimum rate value among the samples stored in the `samples` list.

The `minRate` method in the `SampleGroup` class calculates the minimum rate among a collection of samples. 

It starts by initializing the `min` variable with a default value of 0 if the collection of samples is empty, or with the rate value of the first sample if the collection is not empty. 

Then, it iterates over each sample in the collection and compares its rate with the current minimum value. If the rate of the current sample is lower than the current minimum, the `min` variable is updated with the new lower rate.

Finally, the method returns the minimum rate value found among all the samples.

![sequence diagram](./images/io_nats_examples_benchmark_SampleGroup_minRate.png)

### public long maxRate() 
```java
public long maxRate() {
    long max = (samples.isEmpty() ? 0L : samples.get(0).rate());
    for (Sample s : samples) {
        max = Math.max(max, s.rate());
    }
    return max;
}
```
The `maxRate` method is a public method defined in the `io.nats.examples.benchmark.SampleGroup` class. It returns a `long` value representing the maximum rate calculated from a list of `Sample` objects stored in the `samples` field.

Here is a step-by-step description of what the `maxRate` method does:

1. Declare a `long` variable called `max` and assign it the value 0L. This variable will be used to keep track of the maximum rate.

2. Check if the `samples` list is empty using the `isEmpty` method. If it is empty, set `max` to 0L. Otherwise, retrieve the rate of the first `Sample` object in the list using the `rate` method and assign it to `max`.

3. Start a loop that iterates over all the `Sample` objects in the `samples` list.

4. On each iteration, retrieve the rate of the current `Sample` object using the `rate` method.

5. Use the `Math.max` function to compare the current rate with the value of `max` and assign the higher value to `max`. This ensures that `max` always contains the highest rate found so far.

6. After the loop finishes, return the value stored in `max`. This represents the maximum rate calculated from all the `Sample` objects in the `samples` list.

The method `maxRate()` defined in the class `io.nats.examples.benchmark.SampleGroup` calculates the maximum rate of the samples in the `samples` list. 

It first initializes the `max` variable to 0 if the `samples` list is empty, otherwise it assigns the rate of the first sample in the list to `max`. 

Then it iterates over each sample in the list and compares its rate with the current maximum (`max`). If the rate of the current sample is greater than `max`, the value of `max` is updated with the rate of the current sample. 

Finally, it returns the maximum rate (`max`) found in the `samples` list.

![sequence diagram](./images/io_nats_examples_benchmark_SampleGroup_maxRate.png)

### public long avgRate() 
```java
public long avgRate() {
    long sum = 0L;
    for (Sample s : samples) {
        sum += s.rate();
    }
    return sum / (long) samples.size();
}
```
The `avgRate` method in the `SampleGroup` class calculates the average rate of the samples stored in the `samples` list. Here is a step-by-step description of the method:

1. Initialize a variable `sum` to `0L` to keep track of the sum of rates.
2. Iterate over each `Sample` object `s` in the `samples` list using a `for` loop.
3. For each `Sample`, call the `rate` method to retrieve its rate value and add it to the `sum`.
4. After iterating through all the samples, calculate the average rate by dividing the `sum` by the size of the `samples` list using the `(long)` cast to ensure the result is of type `long`.
5. Return the calculated average rate.
6. The method signature indicates that the return type is `long`, so the result of the average rate calculation will be a whole number.

The `avgRate` method in the `SampleGroup` class is used to calculate the average rate of a set of samples. It iterates over the `samples` list and adds up the rate of each sample to calculate the sum. Finally, it divides the sum by the number of samples to get the average rate and returns it.

![sequence diagram](./images/io_nats_examples_benchmark_SampleGroup_avgRate.png)

### public double stdDev() 
```java
public double stdDev() {
    double avg = avgRate();
    double sum = 0.0;
    for (Sample s : samples) {
        sum += Math.pow((double) s.rate() - avg, 2);
    }
    double variance = sum / (double) samples.size();
    return Math.sqrt(variance);
}
```
## Method: stdDev()

Calculates the standard deviation of the rates in the `SampleGroup` class.

### Step 1: Calculate the Average Rate
- Declare a variable `avg` of type `double`
- Assign the value returned by the `avgRate()` method to `avg`

### Step 2: Calculate the Sum of Squared Differences
- Declare a variable `sum` of type `double` and assign it the initial value of `0.0`
- Iterate over each `Sample` object `s` in the `samples` collection
    - Calculate the difference between the rate of `s` and the average rate (`avg`)
    - Square the difference using the `Math.pow()` method with the parameters `((double) s.rate() - avg, 2)`
    - Add the squared difference to the `sum` variable

### Step 3: Calculate the Variance
- Declare a variable `variance` of type `double`
- Calculate the variance by dividing the `sum` by the size of the `samples` collection (`(double) samples.size()`)

### Step 4: Calculate the Standard Deviation
- Return the square root of the `variance` using the `Math.sqrt()` method

### Return Value
- The method returns a `double` value representing the standard deviation of the rates in the `SampleGroup` class.

The `stdDev` method calculates the standard deviation of a collection of samples. It first calculates the average rate of the samples by calling the `avgRate` method. Then, it iterates over each sample, subtracts the average rate from the sample rate, squares the result, and adds it to a running sum. After the loop, it divides the sum by the number of samples to calculate the variance. Finally, it returns the square root of the variance, which is the standard deviation.

![sequence diagram](./images/io_nats_examples_benchmark_SampleGroup_stdDev.png)

