# io.nats.examples.autobench
![class diagram](./images/io_nats_examples_autobench.png)
## NatsAutoBench

**NatsAutoBench**

The `NatsAutoBench` class is a benchmark implementation that is similar to the .NET client. It executes a series of scenarios and benchmarks each one. This class is specifically designed to minimize boilerplate and focus on the nats client code and measurement. Each benchmark is implemented in its own class, while the `NatsAutoBench` class builds instances of these benchmarks and runs them.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    // TO RUN WITH ARGS FROM IDE, ADD A LINE LIKE THESE
    // args = "myhost:4222 med".split(" ");
    args = "small PubOnly".split(" ");
    // args = "large PubOnlyWithHeaders".split(" ");
    // args = "med JsPubAsync".split(" ");
    // args = "help".split(" ");
    // args = "latency large".split(" ");
    Arguments a = readArgs(args);
    System.out.printf("Connecting to NATS server at %s\n", a.server);
    try {
        Options.Builder builder = new Options.Builder().server(a.server).connectionTimeout(Duration.ofSeconds(1)).noReconnect();
        /**
         * The conscrypt flag is provided for testing with the conscrypt jar. Using it through reflection is
         * deprecated but allows the library to ship without a dependency. Using conscrypt should only require the
         * jar plus the flag. For example, to run after building locally and using the test cert files:
         * java -cp ./build/libs/jnats-&lt;version&gt;-examples.jar:./build/libs/jnats-&lt;version&gt;-fat.jar:<path to conscrypt.jar> \
         * -Djavax.net.ssl.keyStore=src/test/resources/keystore.jks -Djavax.net.ssl.keyStorePassword=password \
         * -Djavax.net.ssl.trustStore=src/test/resources/truststore.jks -Djavax.net.ssl.trustStorePassword=password \
         * io.nats.examples.autobench.NatsAutoBench tls://localhost:4443 med conscrypt
         */
        if (a.conscrypt) {
            Provider provider = (Provider) Class.forName("org.conscrypt.OpenSSLProvider").newInstance();
            Security.insertProviderAt(provider, 1);
        }
        if (a.server.startsWith("tls")) {
            System.out.println("Security Provider - " + SSLContext.getDefault().getProvider().getInfo());
        }
        Options connectOptions = builder.build();
        List<AutoBenchmark> tests = buildTestList(a);
        System.out.println("Running warmup");
        runWarmup(connectOptions);
        System.out.printf("Current memory usage is %s / %s / %s free/total/max\n", AutoBenchmark.humanBytes(Runtime.getRuntime().freeMemory()), AutoBenchmark.humanBytes(Runtime.getRuntime().totalMemory()), AutoBenchmark.humanBytes(Runtime.getRuntime().maxMemory()));
        System.out.print("Executing tests ");
        for (AutoBenchmark test : tests) {
            test.execute(connectOptions);
            System.out.print(".");
            // Ask for GC and wait a moment between tests
            System.gc();
            try {
                Thread.sleep(500);
            } catch (Exception exp) {
                // ignore
            }
        }
        System.out.println();
        System.out.println();
        Class<? extends AutoBenchmark> lastTestClass = null;
        AutoBenchmark lastTest = null;
        for (AutoBenchmark test : tests) {
            if (test.getClass() != lastTestClass) {
                if (lastTestClass != null) {
                    test.afterPrintLastOfKind();
                    System.out.println();
                }
                test.beforePrintFirstOfKind();
                lastTest = test;
                lastTestClass = test.getClass();
            }
            test.printResult();
        }
        if (lastTest != null) {
            lastTest.afterPrintLastOfKind();
        }
        System.out.println();
        System.out.printf("Final memory usage is %s / %s / %s free/total/max\n", AutoBenchmark.humanBytes(Runtime.getRuntime().freeMemory()), AutoBenchmark.humanBytes(Runtime.getRuntime().totalMemory()), AutoBenchmark.humanBytes(Runtime.getRuntime().maxMemory()));
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method in the `NatsAutoBench` class is the entry point of the program. It takes an array of strings (`args`) as a parameter.

1. The initial approach of running the program is commented out, and a new set of arguments is provided to the `args` variable. These arguments define the behavior of the program. (e.g., `"small PubOnly"`, `"large PubOnlyWithHeaders"`, etc.)

2. The arguments are then passed to the `readArgs` method, which parses and processes the arguments to generate an `Arguments` object (`a`).

3. The connection to the NATS server at the specified address (`a.server`) is established. The connection timeout is set to 1 second, and the reconnection feature is turned off.

4. If the `conscrypt` flag in `a` is set to `true`, the `org.conscrypt.OpenSSLProvider` provider is loaded dynamically using reflection, and inserted as the second provider in the security providers list.

5. If the server address starts with `"tls"`, the default security provider's info (SSLContext.getDefault().getProvider().getInfo()) is printed.

6. The connection options are built using the `Options.Builder` class.

7. The list of benchmarks to be executed is created by calling the `buildTestList` method with the `a` object.

8. A warm-up is performed by calling the `runWarmup` method with the connection options.

9. The current memory usage (free/total/max) is printed.

10. The tests are executed one by one. For each test:
   - The `execute` method of the test is called with the connection options.
   - A dot (".") is printed to indicate progress.
   - The garbage collector is invoked, and the thread is put to sleep for 500 milliseconds.

11. After all the tests are executed, a blank line is printed.

12. The results are printed for each test. Tests of the same class are grouped together, and the `beforePrintFirstOfKind`, `printResult`, and `afterPrintLastOfKind` methods are called accordingly.

13. Finally, the final memory usage (free/total/max) is printed.

14. If any exception occurs during the execution, it is printed along with its stack trace.

The `main` method in the `NatsAutoBench` class is responsible for executing the different performance tests specified by the arguments passed to it. 

Initially, it reads the command line arguments and sets the `args` variable accordingly. Then, it creates an `Arguments` object by calling the `readArgs` method with the `args` variable.

Next, it initializes an `Options.Builder` object with the NATS server address and sets some connection options such as connection timeout and disabling reconnect. 

If the `a.conscrypt` flag is set to `true`, it dynamically loads the conscrypt library using reflection. 

If the NATS server address starts with "tls", it prints the security provider information for SSL/TLS connections.

Then, it builds the actual `Options` object using the builder and retrieves the list of performance test objects by calling the `buildTestList` method with the `Arguments` object.

After that, it runs a warmup phase by calling the `runWarmup` method with the `connectOptions`.

The memory usage is displayed using the `Runtime` class.

Finally, it executes each performance test object in the list by calling the `execute` method and prints a dot for each test. It also triggers garbage collection and sleeps for 500 milliseconds between tests.

After the tests are executed, it prints the results grouped by their respective test types (i.e., classes) and calls the appropriate methods (`beforePrintFirstOfKind`, `afterPrintLastOfKind`, and `printResult`) on each test object.

In the end, it prints the final memory usage and catches any exceptions that occur during the execution and prints the stack trace.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_main.png)

### public static void runWarmup(Options connectOptions) throws Exception 
```java
public static void runWarmup(Options connectOptions) throws Exception {
    AutoBenchmark warmup = (new PubSubBenchmark("warmup", 100_000, 64));
    warmup.execute(connectOptions);
    if (warmup.getException() != null) {
        System.out.println("Encountered exception " + warmup.getException().getMessage());
        System.exit(-1);
    }
}
```
The `runWarmup` method is a public static method defined in the `io.nats.examples.autobench.NatsAutoBench` class. It takes an `Options` object as a parameter and can throw an `Exception`. The purpose of this method is to perform a warm-up phase for the `PubSubBenchmark` by executing it with the provided `connectOptions`.

Here are the step-by-step details of what the `runWarmup` method does:

1. Create a new `PubSubBenchmark` object named `warmup` with the following parameters:
   - Benchmark name: "warmup"
   - Message count: 100,000
   - Message size: 64 bytes

2. Execute the warm-up benchmark by calling the `execute` method of the `warmup` object and passing the `connectOptions` as an argument.

3. Check if the warm-up benchmark encountered any exception by calling the `getException` method of the `warmup` object. If an exception is present, print the exception message to the console by calling the `getMessage` method of the exception object.

4. Exit the program with a status code of -1 by calling the `exit` method of the `System` class.

Note: The method should be called within a `try-catch` block to handle any possible exception that may be thrown.

The `runWarmup` method is a static method defined in the `NatsAutoBench` class in the package `io.nats.examples.autobench`. 

This method performs a warm-up execution for an AutoBenchmark object. It creates a new `PubSubBenchmark` object named "warmup" with parameters 100,000 and 64. It then executes the warmup using the provided `connectOptions` parameter.

After the warmup execution, the method checks if any exception occurred during the execution of the benchmark. If an exception is found, it prints the exception message and exits the program with a status code of -1.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_runWarmup.png)

### public static List<AutoBenchmark> buildTestList(Arguments a) 
```java
public static List<AutoBenchmark> buildTestList(Arguments a) {
    List<AutoBenchmark> tests = new ArrayList<>();
    if (a.allTests || a.pubOnly) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new PubBenchmark("PubOnly " + msize, mcnt, msize));
    }
    if (a.PubOnlyWithHeaders) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new PubWithHeadersBenchmark("PubOnlyWithHeaders " + msize, mcnt, msize));
    }
    if (a.allTests || a.pubSub) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new PubSubBenchmark("PubSub " + msize, mcnt, msize));
    }
    if (a.allTests || a.pubDispatch) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new PubDispatchBenchmark("PubDispatch " + msize, mcnt, msize));
    }
    AtomicBoolean jsPubSyncSaveForJsSub = new AtomicBoolean(false);
    AtomicBoolean jsPubAsyncSaveForJsSub = new AtomicBoolean(a.allTests);
    if (!a.allTests && a.jsSub) {
        if (a.jsPubAsync || !a.jsPubSync) {
            // have to publish somewhere, async is faster
            a.jsPubAsync = true;
            jsPubAsyncSaveForJsSub.set(true);
        } else {
            jsPubSyncSaveForJsSub.set(false);
        }
    }
    if (a.allTests || a.jsPubSync) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new JsPubBenchmark("JsPubSync " + msize, mcnt, msize, a.jsFile, true, jsPubSyncSaveForJsSub.get()));
    }
    if (a.allTests || a.jsPubAsync) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new JsPubBenchmark("JsPubAsync " + msize, mcnt, msize, a.jsFile, false, jsPubAsyncSaveForJsSub.get()));
    }
    if (a.allTests || a.jsSub) {
        addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new JsSubBenchmark("JsSub " + msize, mcnt, msize));
    }
    if (a.allTests || a.jsPubRounds) {
        addTestsWithRounds(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt, rsize) -> new JsPubAsyncRoundsBenchmark("JsPubAsyncRounds " + msize + "," + rsize, mcnt, msize, a.jsFile, rsize));
    }
    if (a.allTests || a.reqReply) {
        addRequestReplyTests(a.baseMsgs, a.maxSize, tests, sizes, msgsDivider, (msize, mcnt) -> new ReqReplyBenchmark("ReqReply " + msize, mcnt, msize));
    }
    if (a.allTests || a.latency) {
        addLatencyTests(a.latencyMsgs, a.maxSize, tests, sizes, (msize, mcnt) -> new LatencyBenchmark("Latency " + msize, mcnt, msize, a.lcsv));
    }
    return tests;
}
```
The method `buildTestList` is a static method in the class `io.nats.examples.autobench.NatsAutoBench`. It takes an instance of the `Arguments` class as a parameter and returns a list of `AutoBenchmark` objects.

The method starts by creating an empty `ArrayList` named `tests` to store the benchmarks:

```java
List<AutoBenchmark> tests = new ArrayList<>();
```

The method then checks the `a.allTests` and `a.pubOnly` flags. If either of them is true, it calls the `addTests` method to add `PubBenchmark` objects to the `tests` list:

```java
if (a.allTests || a.pubOnly) {
    addTests(a.baseMsgs, a.maxSize, tests, sizes, msgsMultiple, (msize, mcnt) -> new PubBenchmark("PubOnly " + msize, mcnt, msize));
}
```

Similarly, if the `a.PubOnlyWithHeaders` flag is true, it calls the `addTests` method to add `PubWithHeadersBenchmark` objects to the `tests` list.

Next, the method checks the `a.allTests` and `a.pubSub` flags. If either of them is true, it calls the `addTests` method to add `PubSubBenchmark` objects to the `tests` list.

The process is repeated for the `a.allTests`, `a.pubDispatch`, `a.jsSub`, `a.jsPubSync`, `a.jsPubAsync`, `a.jsPubRounds`, `a.reqReply`, and `a.latency` flags, with different benchmark classes being used based on the flag.

Finally, the method returns the `tests` list containing all the benchmarks that have been added.

```java
return tests;
```

The `buildTestList` method in the `io.nats.examples.autobench.NatsAutoBench` class is used to create a list of `AutoBenchmark` objects based on the provided `Arguments` object.

Here's a breakdown of what the method does:

1. It initializes an empty list of `AutoBenchmark` objects.
2. If the `allTests` flag is set to true or the `pubOnly` flag is set to true, it adds `PubBenchmark` objects to the list using the `addTests()` method.
3. If the `PubOnlyWithHeaders` flag is set to true, it adds `PubWithHeadersBenchmark` objects to the list using the `addTests()` method.
4. If the `allTests` flag is set to true or the `pubSub` flag is set to true, it adds `PubSubBenchmark` objects to the list using the `addTests()` method.
5. If the `allTests` flag is set to true or the `pubDispatch` flag is set to true, it adds `PubDispatchBenchmark` objects to the list using the `addTests()` method.
6. It initializes two `AtomicBoolean` variables, `jsPubSyncSaveForJsSub` and `jsPubAsyncSaveForJsSub`, with initial values based on the provided arguments.
7. If the `jsSub` flag is set to true and the conditions are met, it updates the values of `jsPubSyncSaveForJsSub` and `jsPubAsyncSaveForJsSub`.
8. If the `allTests` flag is set to true or the `jsPubSync` flag is set to true, it adds `JsPubBenchmark` objects to the list using the `addTests()` method.
9. If the `allTests` flag is set to true or the `jsPubAsync` flag is set to true, it adds `JsPubBenchmark` objects to the list using the `addTests()` method.
10. If the `allTests` flag is set to true or the `jsSub` flag is set to true, it adds `JsSubBenchmark` objects to the list using the `addTests()` method.
11. If the `allTests` flag is set to true or the `jsPubRounds` flag is set to true, it adds `JsPubAsyncRoundsBenchmark` objects to the list using the `addTestsWithRounds()` method.
12. If the `allTests` flag is set to true or the `reqReply` flag is set to true, it adds `ReqReplyBenchmark` objects to the list using the `addRequestReplyTests()` method.
13. If the `allTests` flag is set to true or the `latency` flag is set to true, it adds `LatencyBenchmark` objects to the list using the `addLatencyTests()` method.
14. Finally, it returns the populated list of `AutoBenchmark` objects.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_buildTestList.png)

### private static void addTests(int baseMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, long[] msgsMultiple, AutoBenchmarkConstructor abc) 
```java
private static void addTests(int baseMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, long[] msgsMultiple, AutoBenchmarkConstructor abc) {
    for (int i = 0; i < sizes.length; i++) {
        int size = sizes[i];
        long msgMult = msgsMultiple[i];
        if (size > maxSize) {
            break;
        }
        tests.add(abc.construct(size, msgMult * baseMsgs));
    }
}
```
The `addTests` method in the `NatsAutoBench` class is responsible for adding tests to a list based on certain criteria. Here is a step-by-step description of what the method does:

1. It takes the following parameters as input: 
   - `baseMsgs` (an integer representing the base number of messages),
   - `maxSize` (a long representing the maximum allowed size),
   - `tests` (a list of `AutoBenchmark` objects where the tests will be added),
   - `sizes` (an array of integers representing the different sizes of the tests),
   - `msgsMultiple` (an array of longs representing the multiples of messages for each size),
   - `abc` (an `AutoBenchmarkConstructor` object responsible for creating instances of `AutoBenchmark`).

2. It starts a loop, iterating over the `sizes` array from the beginning to the end.

3. For each iteration, it retrieves the current `size` from the `sizes` array.

4. It also retrieves the current `msgMult` from the `msgsMultiple` array, corresponding to the current iteration.

5. It checks if the current `size` is greater than the `maxSize`. If it is, the loop is exited using the `break` statement.

6. If the `size` is within the allowed range, the method calls the `construct` method of the `abc` object, passing in the `size` and the product of `msgMult` and `baseMsgs`.

7. The resulting `AutoBenchmark` object returned by the `construct` method is then added to the `tests` list.

8. The loop continues until all sizes in the `sizes` array have been processed or until the `break` statement is executed.

9. Once the loop is completed, the `addTests` method finishes execution.

Overall, the `addTests` method iterates over different sizes and multiples of messages, and for each combination, it constructs an `AutoBenchmark` object using the provided constructor and adds it to the given list of tests. The method exits early if the size exceeds the maximum allowed size.

The `addTests` method in class `NatsAutoBench` is responsible for adding tests to a list of `AutoBenchmark` objects. 

It takes in the base number of messages (`baseMsgs`), maximum size (`maxSize`), a list of `AutoBenchmark` objects (`tests`), an array of sizes (`sizes`), an array of message multiples (`msgsMultiple`), and an `AutoBenchmarkConstructor` object (`abc`).

Inside the method, it iterates over the `sizes` array using a for loop. For each iteration, it retrieves the current size and message multiple. If the current size is greater than the maximum size, the loop breaks.

Otherwise, it constructs an `AutoBenchmark` object using the `abc.construct` method and adds it to the `tests` list. The size and message count are calculated based on the current size and the product of the message multiple and base number of messages.

In summary, the `addTests` method generates `AutoBenchmark` objects based on the given size, message multiple, base number of messages, and maximum size, and adds them to the provided list of tests.
### private static void addLatencyTests(int latencyMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, AutoBenchmarkConstructor abc) 
```java
private static void addLatencyTests(int latencyMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, AutoBenchmarkConstructor abc) {
    for (int size : sizes) {
        if (size > maxSize) {
            break;
        }
        tests.add(abc.construct(size, latencyMsgs));
    }
}
```
The `addLatencyTests` method belongs to the `NatsAutoBench` class in the `io.nats.examples.autobench` package. This method takes in several parameters: `latencyMsgs`, `maxSize`, `tests`, `sizes`, and `abc`.

1. Initialize the method:
```java
private static void addLatencyTests(int latencyMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, AutoBenchmarkConstructor abc) {
```

2. Iterate through each element in the `sizes` array:
```java
for (int size : sizes) {
```

3. Check if the current `size` exceeds the `maxSize` limit:
```java
if (size > maxSize) {
    break;
}
```
- If the condition is true, exit the loop.

4. Create a new `AutoBenchmark` object using the `abc.construct` method:
```java
tests.add(abc.construct(size, latencyMsgs));
```
- `size` and `latencyMsgs` are used as arguments to create the new `AutoBenchmark` object.
- Append the new object to the `tests` list.

5. Close the method:
```java
}
```

In summary, the `addLatencyTests` method iterates through an array of sizes. For each size, it checks if it exceeds the maximum size. If not, it creates a new `AutoBenchmark` object and adds it to the `tests` list using the `abc.construct` method.

The `addLatencyTests` method is used to add latency tests to a list of `AutoBenchmark` objects. It takes in parameters such as `latencyMsgs` (the number of latency messages), `maxSize` (the maximum size of the test messages), `tests` (the list of `AutoBenchmark` objects), `sizes` (an array of sizes for the test messages), and `abc` (an `AutoBenchmarkConstructor` object).

In the method, a loop iterates through each `size` in the `sizes` array. If the `size` is greater than `maxSize`, the loop is terminated using the `break` statement.

For each `size` within the allowed range, the `abc.construct(size, latencyMsgs)` method is called to construct an `AutoBenchmark` object with the given `size` and `latencyMsgs` values. The constructed object is then added to the `tests` list using the `tests.add()` method.

Overall, this method dynamically adds latency tests to the `tests` list based on the provided parameters.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_addLatencyTests.png)

### // Request reply is a 4 message trip, and runs the full loop before sending another message
// so we run fewer because the client cannot batch any socket calls to the server together
private static void addRequestReplyTests(int baseMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, int[] msgsDivider, AutoBenchmarkConstructor abc) 
```java
// Request reply is a 4 message trip, and runs the full loop before sending another message
// so we run fewer because the client cannot batch any socket calls to the server together
private static void addRequestReplyTests(int baseMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, int[] msgsDivider, AutoBenchmarkConstructor abc) {
    for (int i = 0; i < sizes.length; i++) {
        int size = sizes[i];
        int msgDivide = msgsDivider[i];
        if (size > maxSize) {
            break;
        }
        tests.add(abc.construct(size, baseMsgs / msgDivide));
    }
}
```
The method `addRequestReplyTests` is defined in the class `io.nats.examples.autobench.NatsAutoBench`. It takes in several parameters: `baseMsgs` (an integer), `maxSize` (a long), `tests` (a `List` of `AutoBenchmark` objects), `sizes` (an array of integers), `msgsDivider` (an array of integers), and `abc` (an `AutoBenchmarkConstructor` object). 

The method adds request-reply tests to the `tests` list based on the given parameters. 

Here is a step-by-step description of what the method does:

1. Start a `for` loop that iterates through the `sizes` array.
2. Inside the loop, get the current `size` from the `sizes` array.
3. Get the corresponding `msgDivide` value from the `msgsDivider` array using the same index.
4. Check if the `size` is greater than `maxSize`. If it is, break out of the loop.
5. Call the `abc.construct()` method with the `size` and `baseMsgs / msgDivide` as parameters.
6. Add the constructed `AutoBenchmark` object to the `tests` list using the `add()` method.
7. Repeat steps 2-6 until the end of the `sizes` array is reached.

This method basically constructs request-reply tests based on the given parameters and adds them to a list for further processing or use.

The method `addRequestReplyTests` in class `NatsAutoBench` is used to add request-reply tests to a list of `AutoBenchmark` objects. 

This method takes several parameters including `baseMsgs`, `maxSize`, `tests`, `sizes`, `msgsDivider`, and `abc`. 

The method iterates through each element in the `sizes` array and checks if the size is greater than the `maxSize` value. If it is, the loop is broken. 

For each iteration, the method constructs an `AutoBenchmark` object using the `abc` parameter and the current `size` and `baseMsgs/msgDivide` as arguments. The constructed `AutoBenchmark` is then added to the `tests` list.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_addRequestReplyTests.png)

### private static void addTestsWithRounds(int baseMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, long[] msgsMultiple, AutoBenchmarkRoundSizeConstructor abrsc) 
```java
private static void addTestsWithRounds(int baseMsgs, long maxSize, List<AutoBenchmark> tests, int[] sizes, long[] msgsMultiple, AutoBenchmarkRoundSizeConstructor abrsc) {
    for (int i = 0; i < sizes.length; i++) {
        int size = sizes[i];
        long msgMult = msgsMultiple[i];
        if (size > maxSize) {
            break;
        }
        for (int rs : roundSize) {
            if (rs <= msgMult * baseMsgs) {
                tests.add(abrsc.construct(size, msgMult * baseMsgs, rs));
            }
        }
    }
}
```
The method `addTestsWithRounds` is defined in the class `io.nats.examples.autobench.NatsAutoBench` and takes several input parameters: `baseMsgs` (an integer), `maxSize` (a long), `tests` (a List of `AutoBenchmark` objects), `sizes` (an array of integers), `msgsMultiple` (an array of long), and `abrsc` (an instance of `AutoBenchmarkRoundSizeConstructor`).

Here is a step-by-step description of what the method does:

1. The method starts by iterating over each element in the `sizes` array.
2. Inside the loop, it retrieves the current size value from the `sizes` array and assigns it to the local variable `size`.
3. It also retrieves the corresponding `msgsMultiple` value for the current index from the `msgsMultiple` array and assigns it to the local variable `msgMult`.
4. The method then checks if the `size` is greater than the `maxSize`. If it is, the loop is terminated using the `break` statement.
5. Within the loop, another loop is started, iterating over each element in an array named `roundSize`.
6. Inside this inner loop, it checks if the current round size (`rs`) is less than or equal to the product of `msgMult` and `baseMsgs`. If it is, it proceeds to the next step.
7. When the condition is met, the method calls the `construct` method on the `abrsc` object, passing the `size`, `msgMult * baseMsgs`, and `rs` as arguments.
8. The `construct` method is responsible for creating an `AutoBenchmark` object based on the provided parameters. The resulting object is then added to the `tests` list using the `add` method.
9. After adding the test, the inner loop continues iterating until all elements in the `roundSize` array have been processed.
10. Once the inner loop completes, the outer loop continues to the next element in the `sizes` array.
11. The process is repeated until all elements in the `sizes` array have been processed or until the `break` statement is encountered.

In summary, the `addTestsWithRounds` method iterates over different sizes and round sizes, checks certain conditions, and uses an `AutoBenchmarkRoundSizeConstructor` object to construct and add `AutoBenchmark` objects to a list.

The method `addTestsWithRounds` is used to add tests to a list of `AutoBenchmark` objects based on specific conditions. 

The method takes in several parameters: `baseMsgs` (an integer), `maxSize` (a long), `tests` (a list of `AutoBenchmark` objects), `sizes` (an array of integers), `msgsMultiple` (an array of longs), and `abrsc` (an object of type `AutoBenchmarkRoundSizeConstructor`).

Within the method, there is a loop that iterates over the `sizes` array, and for each size, the method checks if it exceeds the `maxSize`. If it does, the loop breaks.

For each valid size, the method then iterates over a separate array called `roundSize`. For each round size, the method checks if it is less than or equal to the product of `msgMult * baseMsgs`. If it is, a new `AutoBenchmark` object is constructed using the `abrsc.construct` method, with the `size`, `msgMult * baseMsgs`, and `rs` as parameters. This new `AutoBenchmark` object is then added to the `tests` list.

In summary, the `addTestsWithRounds` method adds `AutoBenchmark` objects to a list based on certain conditions involving the size and round size values.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_addTestsWithRounds.png)

### private static Arguments readArgs(String[] args) 
```java
private static Arguments readArgs(String[] args) {
    Arguments a = new Arguments();
    if (args.length > 0) {
        for (int x = 0; x < args.length; x++) {
            switch(args[x].toLowerCase()) {
                case "conscrypt":
                    a.conscrypt = true;
                    break;
                case "large":
                    a.baseMsgs = 500_000;
                    a.latencyMsgs = 25_000;
                    break;
                case "med":
                    a.baseMsgs = 50_000;
                    a.latencyMsgs = 2_500;
                    break;
                case "small":
                    a.baseMsgs = 5_000;
                    a.latencyMsgs = 250;
                    a.maxSize = 1024;
                    break;
                case "tiny":
                    a.baseMsgs = 1_000;
                    a.latencyMsgs = 50;
                    a.maxSize = 1024;
                    break;
                case "nano":
                    a.baseMsgs = 10;
                    a.latencyMsgs = 5;
                    a.maxSize = 512;
                    break;
                case "pubonly":
                    a.allTests = false;
                    a.pubOnly = true;
                    break;
                case "pubonlywithheaders":
                    a.allTests = false;
                    a.PubOnlyWithHeaders = true;
                    break;
                case "pubsub":
                    a.allTests = false;
                    a.pubSub = true;
                    break;
                case "pubdispatch":
                    a.allTests = false;
                    a.pubDispatch = true;
                    break;
                case "reqreply":
                    a.allTests = false;
                    a.reqReply = true;
                    break;
                case "latency":
                    a.allTests = false;
                    a.latency = true;
                    break;
                case "jspubsync":
                    a.allTests = false;
                    a.jsPubSync = true;
                    break;
                case "jspubasync":
                    a.allTests = false;
                    a.jsPubAsync = true;
                    break;
                case "jssub":
                    a.allTests = false;
                    a.jsSub = true;
                    break;
                case "jspubrounds":
                    a.allTests = false;
                    a.jsPubRounds = true;
                    break;
                case "jsfile":
                    a.jsFile = true;
                    break;
                case "-lcsv":
                    a.lcsv = args[++x];
                    break;
                case "help":
                    System.err.println(usageString);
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
The `readArgs` method in the `NatsAutoBench` class is responsible for parsing command line arguments and setting values in the `Arguments` object based on those arguments.

Here is a step-by-step description of what this method does:

1. Create a new instance of the `Arguments` class.

2. Check if the length of the `args` array (command line arguments) is greater than zero.

3. If there are command line arguments present, iterate through each argument using a `for` loop.

4. For each argument, convert it to lowercase using `toLowerCase()` method.

5. Use a `switch` statement to match the argument against various cases.

6. If the argument matches "conscrypt", set the `conscrypt` flag in the `Arguments` object to `true`.

7. If the argument matches "large", set the `baseMsgs` variable in the `Arguments` object to 500,000, and the `latencyMsgs` variable to 25,000.

8. If the argument matches "med", set the `baseMsgs` variable to 50,000, and the `latencyMsgs` variable to 2,500.

9. If the argument matches "small", set the `baseMsgs` variable to 5,000, the `latencyMsgs` variable to 250, and the `maxSize` variable to 1024.

10. If the argument matches "tiny", set the `baseMsgs` variable to 1,000, the `latencyMsgs` variable to 50, and the `maxSize` variable to 1024.

11. If the argument matches "nano", set the `baseMsgs` variable to 10, the `latencyMsgs` variable to 5, and the `maxSize` variable to 512.

12. If the argument matches "pubonly", set the `allTests` flag to `false`, and the `pubOnly` flag to `true`.

13. If the argument matches "pubonlywithheaders", set the `allTests` flag to `false`, and the `PubOnlyWithHeaders` flag to `true`.

14. If the argument matches "pubsub", set the `allTests` flag to `false`, and the `pubSub` flag to `true`.

15. If the argument matches "pubdispatch", set the `allTests` flag to `false`, and the `pubDispatch` flag to `true`.

16. If the argument matches "reqreply", set the `allTests` flag to `false`, and the `reqReply` flag to `true`.

17. If the argument matches "latency", set the `allTests` flag to `false`, and the `latency` flag to `true`.

18. If the argument matches "jspubsync", set the `allTests` flag to `false`, and the `jsPubSync` flag to `true`.

19. If the argument matches "jspubasync", set the `allTests` flag to `false`, and the `jsPubAsync` flag to `true`.

20. If the argument matches "jssub", set the `allTests` flag to `false`, and the `jsSub` flag to `true`.

21. If the argument matches "jspubrounds", set the `allTests` flag to `false`, and the `jsPubRounds` flag to `true`.

22. If the argument matches "jsfile", set the `jsFile` flag to `true`.

23. If the argument matches "-lcsv", set the `lcsv` variable in the `Arguments` object to the next element in the `args` array.

24. If the argument matches "help", print a usage string and exit the program with a status code of -1.

25. If the argument doesn't match any of the above cases, assume it is the NATS server address and set it in the `server` variable in the `Arguments` object.

26. After processing all the arguments, return the `Arguments` object.

This method allows the program to read command line arguments and configure the behavior of the auto benchmarking tool accordingly.

The `readArgs` method in the `NatsAutoBench` class is responsible for parsing the command line arguments and storing them in an `Arguments` object. It takes an array of strings `args` as input and returns an `Arguments` object.

Here's a brief description of what the method does based on its body:

- Creates a new `Arguments` object.
- Checks if the length of the input arguments array is greater than 0.
- If there are arguments:
  - Iterates through each argument using a for loop.
  - Uses a switch statement to handle different argument values.
  - Sets various fields in the `Arguments` object based on the argument value. For example, if the argument is "large", it sets the `baseMsgs` field to 500_000 and the `latencyMsgs` field to 25_000.
  - If the argument is not recognized, it assumes it is the server address and sets the `server` field accordingly.
- Returns the populated `Arguments` object.

This method allows for command line configuration and customization of the `Arguments` object, which can be used elsewhere in the software.

![sequence diagram](./images/io_nats_examples_autobench_NatsAutoBench_readArgs.png)

## ReqReplyBenchmark

**ReqReplyBenchmark**

The `ReqReplyBenchmark` class is a public class that extends the `AutoBenchmark` class.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    final CompletableFuture<Void> go = new CompletableFuture<>();
    final CompletableFuture<Void> replyReady = new CompletableFuture<>();
    final CompletableFuture<Void> requestReady = new CompletableFuture<>();
    final CompletableFuture<Void> requestDone = new CompletableFuture<>();
    final CompletableFuture<Void> replyDone = new CompletableFuture<>();
    Thread replyThread = new Thread(() -> {
        try {
            Connection replyConnect = Nats.connect(connectOptions);
            if (replyConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                Subscription sub = replyConnect.subscribe(subject);
                defaultFlush(replyConnect);
                replyReady.complete(null);
                int count = 0;
                while (count < this.getMessageCount()) {
                    Message msg = sub.nextMessage(Duration.ofSeconds(5));
                    if (msg != null) {
                        replyConnect.publish(msg.getReplyTo(), payload);
                        count++;
                    }
                }
                replyDone.complete(null);
                replyConnect.flush(Duration.ofSeconds(5));
            } catch (Exception exp) {
                this.setException(exp);
            } finally {
                replyConnect.close();
            }
        } catch (Exception ex) {
            replyReady.cancel(true);
            this.setException(ex);
        } finally {
            replyDone.complete(null);
        }
    }, "ReqReply Test - Reply");
    replyThread.start();
    Thread requestThread = new Thread(() -> {
        try {
            Connection requestConnect = Nats.connect(connectOptions);
            if (requestConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                requestReady.complete(null);
                go.get();
                for (int i = 0; i < this.getMessageCount(); i++) {
                    Future<Message> incoming = requestConnect.request(subject, payload);
                    incoming.get();
                }
                requestDone.complete(null);
            } finally {
                requestConnect.close();
            }
        } catch (Exception ex) {
            requestReady.cancel(true);
            this.setException(ex);
        } finally {
            requestDone.complete(null);
        }
    }, "ReqReply Test - Request");
    requestThread.start();
    getFutureSafely(replyReady);
    getFutureSafely(requestReady);
    if (this.getException() != null) {
        // just in case the other thread is waiting
        go.complete(null);
        return;
    }
    this.startTiming();
    go.complete(null);
    getFutureSafely(requestDone);
    getFutureSafely(replyDone);
    this.endTiming();
}
```
The `execute` method in the `io.nats.examples.autobench.ReqReplyBenchmark` class performs the following steps:

1. Creates a payload using the `createPayload` method.
2. Retrieves the subject using the `getSubject` method.
3. Initializes `CompletableFuture` objects `go`, `replyReady`, `requestReady`, `requestDone`, and `replyDone`.
4. Creates a new thread `replyThread` which handles the reply side of the request-reply benchmark.
   - Connects to the NATS server using the provided `connectOptions`.
   - If the connection status is not `CONNECTED`, throws an exception.
   - Subscribes to the subject.
   - Flushes the connection.
   - Completes the `replyReady` future.
   - Enters a loop to receive messages from the subscription and publish replies.
      - Retrieves the next message from the subscription within a timeout of 5 seconds.
      - If a message is received, publishes a reply to the message's reply subject with the payload.
      - Increments the count.
   - Completes the `replyDone` future.
   - Flushes the connection.
   - Closes the connection.
   - Handles any exceptions that occurred during the process and sets the exception in the parent object.
5. Starts the `replyThread`.
6. Creates a new thread `requestThread` which handles the request side of the request-reply benchmark.
   - Connects to the NATS server using the provided `connectOptions`.
   - If the connection status is not `CONNECTED`, throws an exception.
   - Completes the `requestReady` future.
   - Waits for the `go` future to complete.
   - Sends requests to the subject with the payload.
   - Completes the `requestDone` future.
   - Closes the connection.
   - Handles any exceptions that occurred during the process and sets the exception in the parent object.
7. Starts the `requestThread`.
8. Waits for the `replyReady` and `requestReady` futures to complete.
9. Checks if an exception occurred in the process. If yes, completes the `go` future and returns.
10. Starts the timing of the benchmark.
11. Completes the `go` future.
12. Waits for the `requestDone` and `replyDone` futures to complete.
13. Ends the timing of the benchmark.

Please note that there might be additional methods and variables used within the class that are not mentioned in this description.

The `execute` method in the `ReqReplyBenchmark` class is responsible for executing a request-reply benchmark test using the NATS messaging system. Here is a brief description of what the method does:

1. It creates a payload (message content) and determines the subject (message destination).
2. It initializes several `CompletableFuture` objects to control the flow of execution.
3. It starts two threads: one for handling replies and one for sending requests.
4. The reply thread connects to the NATS server, subscribes to the specified subject, and waits for incoming messages.
5. Upon receiving a message, the reply thread publishes a reply with the payload and continues this process until the desired number of messages has been processed.
6. The reply thread completes the `replyDone` future and closes the connection.
7. The request thread connects to the NATS server, completes the `requestReady` future, and waits for the `go` future to signal it to start sending requests.
8. The request thread sends requests to the specified subject and waits for replies for each request.
9. After sending all requests, the request thread completes the `requestDone` future and closes the connection.
10. The caller waits for the `replyReady` and `requestReady` futures to ensure that the reply and request threads have successfully initialized.
11. If an exception has occurred during the setup phase, the method returns early to avoid waiting and completes the `go` future.
12. The method starts timing the test.
13. The `go` future is completed to allow the request thread to start sending requests.
14. The caller waits for the completion of the `requestDone` and `replyDone` futures.
15. The method ends timing and completes the benchmark test.

In summary, the `execute` method sets up and runs a request-reply benchmark test using NATS, measuring the performance of sending requests and receiving replies.

![sequence diagram](./images/io_nats_examples_autobench_ReqReplyBenchmark_execute.png)

## JsSubBenchmark

**JsSubBenchmark**

The `JsSubBenchmark` class is a public subclass of `AutoBenchmark` that is used for creating and executing JavaScript sub-benchmarks. It provides functionalities to measure the performance of specific JavaScript operations or functions within a larger benchmark. This class allows software engineers to easily benchmark and analyze the performance of JavaScript code in order to optimize its execution.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    String subject = JsPubBenchmark.getSubject(getMessageCount(), getMessageSize());
    try {
        Connection nc = Nats.connect(connectOptions);
        JetStream js = nc.jetStream();
        ConsumerConfiguration c = ConsumerConfiguration.builder().ackPolicy(AckPolicy.None).build();
        PushSubscribeOptions pso = PushSubscribeOptions.builder().configuration(c).build();
        JetStreamSubscription jsSub = js.subscribe(subject, pso);
        try {
            this.startTiming();
            for (int i = 0; i < this.getMessageCount(); i++) {
                jsSub.nextMessage(Duration.ofSeconds(1));
            }
            defaultFlush(nc);
            this.endTiming();
        } finally {
            try {
                nc.jetStreamManagement().deleteStream(JsPubBenchmark.getStream(getMessageCount(), getMessageSize()));
            } catch (IOException | JetStreamApiException ex) {
                this.setException(ex);
            } finally {
                nc.close();
            }
        }
    } catch (IOException | JetStreamApiException ex) {
        this.setException(ex);
    }
}
```
The method `execute` in the `JsSubBenchmark` class is used to perform a benchmarking operation on a JetStream subscription.

1. First, it creates a subject using the `JsPubBenchmark.getSubject` method, which takes the message count and message size as parameters.

2. Then, it establishes a connection to the NATS server using the provided `connectOptions` parameter.

3. After that, it retrieves the `JetStream` instance from the connection.

4. It also creates a `ConsumerConfiguration` object with the acknowledgment policy set to `None`.

5. Next, it creates a `PushSubscribeOptions` object using the `ConsumerConfiguration` and subscribes to the subject using the `js.subscribe` method.

6. The method then starts the timing for the benchmark.

7. It iterates over the specified number of messages and calls the `jsSub.nextMessage` method with a timeout of 1 second to wait for the next message. This effectively consumes the messages from the subscription.

8. After consuming all the messages, it flushes any remaining messages that have not been processed.

9. Finally, it stops the timing for the benchmark.

10. In the `finally` block, it attempts to delete the stream associated with the benchmark using the `nc.jetStreamManagement().deleteStream` method. If an exception occurs during deletion, it sets the exception using the `setException` method. Regardless of whether the deletion is successful or not, it closes the connection using the `nc.close()` method.

11. If any exceptions occur during the execution of the benchmark, they are caught in the respective catch blocks and the exception is set using the `setException` method.

The `execute` method in the `JsSubBenchmark` class is responsible for executing the JavaScript subscription benchmark. 

Here is a breakdown of what the method does:

1. It takes an `Options` parameter for connection options.
2. It creates a subject based on the message count and message size.
3. It connects to the NATS server using the provided connection options.
4. It retrieves the JetStream instance from the connection.
5. It creates a consumer configuration with the `AckPolicy` set to `None`.
6. It creates push subscription options with the consumer configuration.
7. It subscribes to the subject using the JetStream instance and the push subscription options.
8. It starts timing.
9. It loops through the message count and calls `nextMessage` on the subscription, waiting for a maximum of 1 second for each message.
10. It calls `defaultFlush` on the connection to ensure all messages are delivered.
11. It ends timing.
12. It attempts to delete the stream associated with the benchmark using the JetStream management API.
13. If an exception occurs during stream deletion or JetStream API calls, it sets the exception.
14. Finally, it closes the connection.

Overall, this method sets up a subscription to a subject and consumes a specified number of messages while recording the time taken. It also handles cleanup by deleting the associated stream and closing the connection.

![sequence diagram](./images/io_nats_examples_autobench_JsSubBenchmark_execute.png)

## JsPubAsyncRoundsBenchmark

**JsPubAsyncRoundsBenchmark**

`JsPubAsyncRoundsBenchmark` is a public class that extends the `AutoBenchmark` class. It is used for asynchronous rounds benchmarking in JavaScript applications. This class provides methods and functionalities to measure the performance of asynchronous rounds in JavaScript applications, aiding software engineers in evaluating and optimizing the efficiency of their code.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    String stream = getStream();
    try {
        Connection nc = Nats.connect(connectOptions);
        StreamConfiguration sc = StreamConfiguration.builder().name(stream).subjects(subject).storageType(file ? StorageType.File : StorageType.Memory).build();
        JetStreamManagement jsm = nc.jetStreamManagement();
        jsm.addStream(sc);
        JetStream js = nc.jetStream();
        try {
            long messagesLeft = getMessageCount();
            this.startTiming();
            while (messagesLeft > 0) {
                long thisRound;
                if (messagesLeft > roundSize) {
                    thisRound = roundSize;
                    messagesLeft -= roundSize;
                } else {
                    thisRound = messagesLeft;
                    messagesLeft = 0;
                }
                List<CompletableFuture<PublishAck>> futures = new ArrayList<>((int) roundSize);
                for (long l = 0; l < thisRound; l++) {
                    futures.add(js.publishAsync(subject, payload));
                }
                while (futures.size() > 0) {
                    List<CompletableFuture<PublishAck>> notDone = new ArrayList<>((int) roundSize);
                    for (CompletableFuture<PublishAck> f : futures) {
                        if (!f.isDone()) {
                            notDone.add(f);
                        }
                    }
                    futures = notDone;
                }
            }
            defaultFlush(nc);
            this.endTiming();
        } finally {
            try {
                jsm.deleteStream(stream);
            } catch (IOException | JetStreamApiException ex) {
                this.setException(ex);
            } finally {
                nc.close();
            }
        }
    } catch (IOException | JetStreamApiException ex) {
        this.setException(ex);
    }
}
```
The `execute` method in the `JsPubAsyncRoundsBenchmark` class is responsible for performing a benchmark test by publishing messages asynchronously to a NATS JetStream. 

Here's a step-by-step breakdown of what the method does:

1. It creates a payload (byte array) and retrieves the subject and stream names.
2. It establishes a connection to the NATS server using the specified connection options.
3. It builds a `StreamConfiguration` object based on the provided stream name and subject, as well as the storage type (file or memory).
4. It uses the JetStreamManagement instance to add the stream with the specified configuration.
5. It retrieves a JetStream instance for further interaction with the stream.
6. It starts a timing measurement.
7. It enters a loop to publish messages in rounds until all messages have been sent.
8. Within each round, it determines the size of the current round based on the remaining number of messages.
9. It creates a list of `CompletableFuture<PublishAck>` objects to hold the asynchronous publishing operations.
10. It iterates over the current round size and adds a `publishAsync` operation to the list for each message to be published.
11. It enters a loop to wait for all the asynchronous publish operations to complete.
12. Within this loop, it checks each future in the list and removes the completed ones.
13. Once all messages in the round have been published, it flushes any pending data in the connection.
14. It ends the timing measurement.
15. Finally, it deletes the stream and closes the connection. Any exceptions that occur during the deletion or closing process are handled and set as the benchmark's exception.
16. Any exceptions that occur during the connection setup or publishing process are also caught and set as the benchmark's exception.

![sequence diagram](./images/io_nats_examples_autobench_JsPubAsyncRoundsBenchmark_execute.png)

## PubSubBenchmark

**PubSubBenchmark**

The `PubSubBenchmark` class extends the `ThrottledBenchmark` class and is a public class. It is used for performing benchmarking on a publish-subscribe system.
### void executeWithLimiter(Options connectOptions) throws InterruptedException 
```java
void executeWithLimiter(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    final CompletableFuture<Void> go = new CompletableFuture<>();
    final CompletableFuture<Void> subReady = new CompletableFuture<>();
    final CompletableFuture<Void> pubReady = new CompletableFuture<>();
    final CompletableFuture<Void> subDone = new CompletableFuture<>();
    final CompletableFuture<Void> pubDone = new CompletableFuture<>();
    Thread subThread = new Thread(() -> {
        try {
            int count = 0;
            Connection subConnect = Nats.connect(connectOptions);
            if (subConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                Subscription sub = subConnect.subscribe(subject);
                defaultFlush(subConnect);
                subReady.complete(null);
                while (count < this.getMessageCount()) {
                    Message msg = sub.nextMessage(Duration.ofSeconds(5));
                    if (msg != null) {
                        count++;
                    } else {
                        throw new Exception("No messages within timeout.");
                    }
                }
                subDone.complete(null);
            } catch (Exception exp) {
                this.setException(exp);
            } finally {
                subConnect.close();
            }
        } catch (Exception ex) {
            subReady.cancel(true);
            this.setException(ex);
        } finally {
            subDone.complete(null);
        }
    }, "PubSub Test - Subscriber");
    subThread.start();
    Thread pubThread = new Thread(() -> {
        try {
            Connection pubConnect = Nats.connect(connectOptions);
            if (pubConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                pubReady.complete(null);
                go.get();
                for (int i = 0; i < this.getMessageCount(); i++) {
                    pubConnect.publish(subject, payload);
                    adjustAndSleep(pubConnect);
                }
                try {
                    pubConnect.flush(Duration.ofSeconds(5));
                } catch (Exception e) {
                }
                pubDone.complete(null);
            } finally {
                pubConnect.close();
            }
        } catch (Exception ex) {
            pubReady.cancel(true);
            this.setException(ex);
            pubFailed();
        } finally {
            pubDone.complete(null);
        }
    }, "PubSub Test - Publisher");
    pubThread.start();
    getFutureSafely(subReady);
    getFutureSafely(pubReady);
    if (this.getException() != null) {
        // just in case the other thread is waiting
        go.complete(null);
        return;
    }
    startTiming();
    go.complete(null);
    getFutureSafely(pubDone);
    getFutureSafely(subDone);
    endTiming();
    pubThread.join();
    subThread.join();
}
```
The method `executeWithLimiter` defined in the class `io.nats.examples.autobench.PubSubBenchmark` performs the following steps:

1. Create a payload for the message.
2. Get the subject for the message.
3. Create five `CompletableFuture` objects: `go`, `subReady`, `pubReady`, `subDone`, and `pubDone`.
4. Create a new thread for the subscriber.
5. In the subscriber thread:
   - Connect to the NATS server using the provided `connectOptions`.
   - Check if the connection to the server was successful.
   - Subscribe to the specified subject.
   - Invoke `defaultFlush` to flush any pending data to be sent.
   - Signal that the subscriber is ready by completing the `subReady` future.
   - Enter a loop to receive messages until the desired message count is reached.
   - For each received message, increment the `count` variable.
   - If no message is received within the specified timeout, throw an exception.
   - Signal that the subscriber has completed by completing the `subDone` future.
   - Close the subscriber connection.
6. In case of any exception in the subscriber thread, cancel the `subReady` future and set the `exception` property of the class.
7. Complete the `subDone` future to indicate completion.
8. Create a new thread for the publisher.
9. In the publisher thread:
   - Connect to the NATS server using the provided `connectOptions`.
   - Check if the connection to the server was successful.
   - Signal that the publisher is ready by completing the `pubReady` future.
   - Wait until the `go` future completes.
   - Publish the payload to the specified subject for the desired message count.
   - Adjust the publishing rate and sleep according to the implementation details.
   - Flush any pending data to be sent within a timeout of 5 seconds.
   - Signal that the publisher has completed by completing the `pubDone` future.
   - Close the publisher connection.
10. In case of any exception in the publisher thread, cancel the `pubReady` future, set the `exception`, and invoke the `pubFailed` method of the class.
11. Complete the `pubDone` future to indicate completion.
12. Get the results of the `subReady` and `pubReady` futures safely.
13. If an exception occurred during the execution, complete the `go` future and return.
14. Start the timing for the benchmark.
15. Complete the `go` future to start the execution of the publisher thread.
16. Get the results of the `pubDone` and `subDone` futures safely.
17. End the timing for the benchmark.
18. Wait for the publisher and subscriber threads to finish by invoking the `join` method on their respective threads.

The `executeWithLimiter` method in the `PubSubBenchmark` class is responsible for executing a benchmark test for publishing and subscribing messages using NATS. 

Here's a breakdown of what the method does:

1. It initializes some variables and creates a payload.
2. It sets up several CompletableFuture objects to handle synchronization between threads.
3. It creates a new thread for the subscriber.
   - This thread connects to NATS using the provided options and checks if the connection was successful.
   - It subscribes to a specific subject and waits for messages.
   - It counts the received messages until the desired count is reached.
   - It completes the corresponding CompletableFuture objects and handles any exceptions.
4. It creates a new thread for the publisher.
   - This thread connects to NATS using the provided options and checks if the connection was successful.
   - It completes the corresponding CompletableFuture objects and waits for the start signal from the subscriber thread.
   - It publishes messages to the specified subject and adjusts the sleep time between each publish.
   - It flushes the connection and completes the CompletableFuture objects.
5. It waits for the subscriber and publisher threads to complete their execution.
6. It handles any exceptions and completes the corresponding CompletableFuture objects.
7. It performs timing operations for measuring the benchmark performance.
8. It waits for the publisher and subscriber threads to join before returning.
## LatencyBenchmark

**LatencyBenchmark**

The `LatencyBenchmark` class extends the `AutoBenchmark` class and is publicly accessible. It is used for measuring and evaluating latency in software systems.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    final CompletableFuture<Void> go = new CompletableFuture<>();
    final CompletableFuture<Void> subReady = new CompletableFuture<>();
    final CompletableFuture<Void> pubReady = new CompletableFuture<>();
    final CompletableFuture<Void> subDone = new CompletableFuture<>();
    final CompletableFuture<Void> pubDone = new CompletableFuture<>();
    final CyclicBarrier lockStep = new CyclicBarrier(2);
    final AtomicLong start = new AtomicLong();
    Thread subThread = new Thread(() -> {
        try {
            Connection subConnect = Nats.connect(connectOptions);
            if (subConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                Subscription sub = subConnect.subscribe(subject);
                subConnect.flush(Duration.ofSeconds(5));
                subReady.complete(null);
                go.get();
                int count = 0;
                while (count < this.getMessageCount()) {
                    Message msg = sub.nextMessage(Duration.ofSeconds(5));
                    if (msg != null) {
                        measurements.add(System.nanoTime() - start.get());
                        count++;
                        lockStep.await(5000, TimeUnit.MILLISECONDS);
                    }
                }
                subDone.complete(null);
            } catch (Exception exp) {
                this.setException(exp);
            } finally {
                subConnect.close();
            }
        } catch (Exception ex) {
            subReady.cancel(true);
            this.setException(ex);
        } finally {
            subDone.complete(null);
        }
    }, "Latency Test - Subscriber");
    subThread.start();
    Thread pubThread = new Thread(() -> {
        try {
            Connection pubConnect = Nats.connect(connectOptions);
            if (pubConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                pubReady.complete(null);
                go.get();
                for (int i = 0; i < this.getMessageCount(); i++) {
                    lockStep.reset();
                    start.set(System.nanoTime());
                    pubConnect.publish(subject, payload);
                    try {
                        pubConnect.flush(Duration.ofMillis(5000));
                    } catch (Exception e) {
                    }
                    lockStep.await();
                }
                pubDone.complete(null);
            } finally {
                pubConnect.close();
            }
        } catch (Exception ex) {
            pubReady.cancel(true);
            this.setException(ex);
        } finally {
            pubDone.complete(null);
        }
    }, "Latency Test - Publisher");
    pubThread.start();
    getFutureSafely(subReady);
    getFutureSafely(pubReady);
    if (this.getException() != null) {
        // just in case the other thread is waiting
        go.complete(null);
        return;
    }
    go.complete(null);
    getFutureSafely(pubDone);
    getFutureSafely(subDone);
}
```
The `execute` method defined in the `LatencyBenchmark` class is used to execute a latency benchmark test. Here is a step-by-step description of what the method does:

1. Create a byte array payload using the `createPayload()` method.
2. Get the subject for the test using the `getSubject()` method.
3. Initialize `CompletableFuture` objects for synchronization purposes: `go`, `subReady`, `pubReady`, `subDone`, `pubDone`.
4. Initialize a `CyclicBarrier` object called `lockStep` with a value of 2.
5. Initialize an `AtomicLong` object called `start` to keep track of the start time for each message.
6. Create a new thread called `subThread` to run the subscriber logic.
7. Inside the `subThread`:
   - Connect to the NATS server using the provided `connectOptions`.
   - Check if the connection status is connected, throw an exception if not.
   - Create a subscription to the subject.
   - Complete the `subReady` future to signal that the subscriber is ready.
   - Wait for the `go` future to be completed before proceeding.
   - Create a loop to receive messages until the desired message count is reached.
   - Inside the loop, wait for the next message with a timeout of 5 seconds.
   - If a message is received, calculate the latency by subtracting the start time from the current time and add it to a list of measurements.
   - Increase the count and wait for the `lockStep` barrier to synchronize with the publisher thread.
   - Once the desired message count is reached, complete the `subDone` future to signal that the subscriber is finished.
   - If an exception occurs, set the exception in the `LatencyBenchmark` object and close the connection.
8. Start the `subThread`.
9. Create a new thread called `pubThread` to run the publisher logic.
10. Inside the `pubThread`:
    - Connect to the NATS server using the provided `connectOptions`.
    - Check if the connection status is connected, throw an exception if not.
    - Complete the `pubReady` future to signal that the publisher is ready.
    - Wait for the `go` future to be completed before proceeding.
    - Create a loop to publish messages until the desired message count is reached.
    - Inside the loop, reset the `lockStep` barrier and set the start time.
    - Publish the payload to the subject.
    - Flush the connection with a timeout of 5 seconds.
    - Wait for the `lockStep` barrier to synchronize with the subscriber thread.
    - Once the desired message count is reached, complete the `pubDone` future to signal that the publisher is finished.
    - If an exception occurs, set the exception in the `LatencyBenchmark` object and close the connection.
11. Start the `pubThread`.
12. Wait for the `subReady` and `pubReady` futures to complete, ensuring that both threads are ready before continuing.
13. If an exception occurred during the benchmark setup, complete the `go` future to allow the other thread to continue and return from the method.
14. Otherwise, complete the `go` future to allow both threads to continue.
15. Wait for the `pubDone` and `subDone` futures to complete, ensuring that both threads have finished before returning from the method.

The `execute` method in the `LatencyBenchmark` class is responsible for executing a latency benchmark test. 

The method starts by creating a payload and getting the subject to be used during the test. It then initializes various CompletableFuture objects to synchronize the execution of the subscriber and publisher threads.

The subscriber thread is started in a separate thread. It connects to the NATS server using the provided connection options, subscribes to the given subject, and waits for the `go` CompletableFuture to be completed. Once `go` is completed, it enters a loop to receive messages from the subscription. For each message received, it measures the latency by subtracting the current time from the start time and adds the result to a list of measurements. The loop continues until the desired number of messages is received. Finally, it completes the `subDone` CompletableFuture and closes the connection.

Similarly, the publisher thread is started in another separate thread. It connects to the NATS server, waits for the `go` CompletableFuture to be completed, and then enters a loop to publish messages to the given subject. It measures the start time before publishing each message and waits for the `lockStep` CyclicBarrier to synchronize with the subscriber thread. The loop continues until the desired number of messages is published. Finally, it completes the `pubDone` CompletableFuture and closes the connection.

After starting the subscriber and publisher threads, the method waits for the `subReady` and `pubReady` CompletableFutures to complete. It checks for any exceptions that might have occurred in either thread. If an exception is found, it immediately completes the `go` CompletableFuture and returns. Otherwise, it completes the `go` CompletableFuture and waits for the `pubDone` and `subDone` CompletableFutures to complete.

Overall, the `execute` method performs a latency benchmark test by running the subscriber and publisher threads concurrently and measuring the latency of message communication between them.

![sequence diagram](./images/io_nats_examples_autobench_LatencyBenchmark_execute.png)

### @Override
public void beforePrintFirstOfKind() 
```java
@Override
public void beforePrintFirstOfKind() {
    System.out.println("Latency                 |           nanos              |            |");
    System.out.println("| payload     |   count |    min |  median  |      max | std dev ms |");
    System.out.println("| ----------- | ------- | ------ | -------- | -------- | ---------- |");
    if (lcsv != null) {
        try {
            lcsvOut = new FileOutputStream(lcsv);
            allPayloadSizes = new ArrayList<>();
            allMeasurements = new ArrayList<>();
        } catch (FileNotFoundException e) {
            throw new RuntimeException(e);
        }
    }
}
```
The `beforePrintFirstOfKind` method is a method defined in the `LatencyBenchmark` class from the `io.nats.examples.autobench` package. It is an overridden method with the `@Override` annotation.

Here is a step-by-step description of what this method is doing based on its body:

1. Output a line to the console with the text "Latency                 |           nanos              |            |".
2. Output a line to the console with the text "| payload     |   count |    min |  median  |      max | std dev ms |".
3. Output a line to the console with the text "| ----------- | ------- | ------ | -------- | -------- | ---------- |".
4. Check if the `lcsv` variable is not null.
5. If `lcsv` is not null, then do the following steps:
   1. Create a `FileOutputStream` object, `lcsvOut`, with `lcsv` as the file path.
   2. Create two new empty ArrayList objects: `allPayloadSizes` and `allMeasurements`.
   3. Catch `FileNotFoundException` if it occurs and throw a new `RuntimeException` with the caught exception as the cause.

That's the step-by-step description of the `beforePrintFirstOfKind` method based on its body.

The `beforePrintFirstOfKind` method is a part of the `LatencyBenchmark` class in the `io.nats.examples.autobench` package. 

This method is called before printing the first result of its kind. It initializes some variables and opens a `FileOutputStream` for writing latency data to a file if provided. This method is responsible for setting up a basic table structure with column headers for displaying latency statistics.

![sequence diagram](./images/io_nats_examples_autobench_LatencyBenchmark_beforePrintFirstOfKind.png)

### @Override
public void printResult() 
```java
@Override
public void printResult() {
    if (this.getException() != null) {
        String message = this.getException().getMessage();
        if (message == null) {
            message = this.getException().getClass().getCanonicalName();
        }
        System.out.printf("%-18s Exception: %12s\n", getName(), message);
        return;
    }
    if (allMeasurements != null) {
        allPayloadSizes.add(getMessageSize());
        allMeasurements.add(measurements);
    }
    LongSummaryStatistics stats = measurements.stream().mapToLong(Long::longValue).collect(LongSummaryStatistics::new, LongSummaryStatistics::accept, LongSummaryStatistics::combine);
    // Convert to micro-seconds
    long min = stats.getMin() / 1_000;
    long max = stats.getMax() / 1_000;
    long count = stats.getCount();
    double average = stats.getAverage() / 1e3;
    double median = calcMedian() / 1e3;
    double stdDev = Math.sqrt(measurements.stream().mapToDouble(Long::doubleValue).map(d -> ((d - average) * (d - average))).sum()) / (1e3 * (count - 1));
    System.out.printf("| %-11s | %7s | %6s | %8.2f | %8s | +/- %6.2f |\n", getName().replaceAll("Latency ", "") + " bytes", NumberFormat.getIntegerInstance().format(count), NumberFormat.getIntegerInstance().format(min), median, NumberFormat.getIntegerInstance().format(max), stdDev);
}
```
The `printResult` method in the `LatencyBenchmark` class is responsible for printing the result of the benchmarking process. Here is a step-by-step description of what the method does:

1. First, it checks if there is an exception recorded in the benchmarking process:
    - If there is an exception, it retrieves the exception message, or the canonical name of the exception class if the message is null.
    - Prints the exception message along with the name of the benchmark in a formatted string and returns from the method.
  
2. If there is no exception, it proceeds to the next step:
    - It checks if the `allMeasurements` list is not null. If it is null, this step is skipped.
    - Adds the current message size to the `allPayloadSizes` list.
    - Adds the `measurements` list to the `allMeasurements` list.
  
3. It calculates the statistics (minimum, maximum, count, average) for the measurements using the Java 8 stream API and `LongSummaryStatistics` class.
  
4. Converts the minimum and maximum values from nanoseconds to microseconds.
  
5. Calculates the median by calling the `calcMedian()` method and converts it from nanoseconds to microseconds.
  
6. Calculates the standard deviation by using the formula that involves summing squares of the differences from the average, dividing by the count minus 1, taking the square root, and converting from nanoseconds to microseconds.
  
7. Prints the benchmark result in a formatted string:
    - Prints the name of the benchmark (with "Latency " removed) followed by "bytes".
    - Prints the count, minimum, median, maximum, and standard deviation values in a table-like format.
  
The result is printed using `System.out.printf` along with various formatting specifiers.

The `printResult` method in the `LatencyBenchmark` class is responsible for printing the results of a latency benchmark. 

If an exception has occurred during the benchmark, the method prints the exception message. 

If the benchmark has been successful, it calculates various statistics based on the measurements and prints them in a formatted table. The statistics include the minimum, maximum, average, median, and standard deviation of the latency measurements. These statistics are converted to microseconds before being printed.

![sequence diagram](./images/io_nats_examples_autobench_LatencyBenchmark_printResult.png)

### @Override
public void afterPrintLastOfKind() 
```java
@Override
public void afterPrintLastOfKind() {
    if (allMeasurements != null) {
        try {
            int cols = allPayloadSizes.size();
            int rows = allMeasurements.get(0).size();
            StringBuilder sb = new StringBuilder();
            for (int c = 0; c < cols; c++) {
                if (c > 0) {
                    sb.append(",");
                }
                sb.append(allPayloadSizes.get(c)).append(" bytes");
            }
            sb.append("\r\n");
            lcsvOut.write(sb.toString().getBytes(StandardCharsets.US_ASCII));
            for (int r = 0; r < rows; r++) {
                sb.setLength(0);
                for (int c = 0; c < cols; c++) {
                    if (c > 0) {
                        sb.append(",");
                    }
                    sb.append(allMeasurements.get(c).get(r));
                }
                sb.append("\r\n");
                lcsvOut.write(sb.toString().getBytes(StandardCharsets.US_ASCII));
            }
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```
##### Method: `afterPrintLastOfKind()`

This method is defined in the `LatencyBenchmark` class. It is an overridden method from the parent class. 

The purpose of this method is to write measurement data to a file in a specific format. This data includes payload sizes and corresponding measurements for each payload size.

Here is a step-by-step description of what the method is doing:

1. Check if the `allMeasurements` list is not null.
2. If the `allMeasurements` list is not null, proceed with the following steps. Otherwise, exit the method.
3. Calculate the number of columns (`cols`) in the `allPayloadSizes` list.
4. Calculate the number of rows (`rows`) in the first sublist of the `allMeasurements` list.
5. Create a `StringBuilder` object, named `sb`, to build a string representation of the data.
6. Iterate over the columns of the `allPayloadSizes` list:
    - If the current column index (`c`) is greater than 0, append a comma (`,`) to the `sb` object.
    - Append the payload size at index `c` of the `allPayloadSizes` list to the `sb` object, followed by the string " bytes".
7. Append a newline character (`\n`) to the `sb` object.
8. Write the bytes representation of the `sb` object to the `lcsvOut` output stream using the US-ASCII character set.
9. Iterate over the rows of the `allMeasurements` list:
    - Reset the length of the `sb` object to 0.
    - Iterate over the columns of the `allPayloadSizes` list:
        - If the current column index (`c`) is greater than 0, append a comma (`,`) to the `sb` object.
        - Append the measurement at index `r` of the sublist at index `c` of the `allMeasurements` list to the `sb` object.
    - Append a newline character (`\n`) to the `sb` object.
    - Write the bytes representation of the `sb` object to the `lcsvOut` output stream using the US-ASCII character set.
10. If an `IOException` occurs during the writing process, a `RuntimeException` with the same exception is thrown.

Please note that the behavior of some variables (e.g., `allMeasurements`, `allPayloadSizes`, `lcsvOut`) is not provided in the given code snippet. The above description assumes that they are properly initialized and have valid values.

The `afterPrintLastOfKind` method in the `io.nats.examples.autobench.LatencyBenchmark` class is responsible for writing measurement data to a file after the last print of its kind. 

It first checks if `allMeasurements` is not null. If it is not null, it proceeds to write the measurement data to a file in CSV format. 

The method calculates the number of columns (`cols`) and rows (`rows`) based on the size of `allPayloadSizes` and `allMeasurements`. 

It then creates a `StringBuilder` (`sb`) to build the CSV content. It iterates over the columns and appends each payload size followed by " bytes" to the `sb` object. Once all payload sizes are appended, it appends a new line character (`"n"`) to mark the end of the line. 

It writes this line to the output file using the `lcsvOut` object. 

Next, it iterates over the rows and columns again to append all the measurement values to the `sb` object, separated by commas. Once all measurement values for a row are appended, it appends a new line character. 

It writes each line to the output file. 

If an `IOException` occurs during the file writing process, it throws a `RuntimeException`.

![sequence diagram](./images/io_nats_examples_autobench_LatencyBenchmark_afterPrintLastOfKind.png)

### public double calcMedian() 
```java
public double calcMedian() {
    int size = measurements.size();
    int middle = measurements.size() / 2;
    measurements.sort(Long::compareTo);
    if (size % 2 == 1) {
        return measurements.get(middle).longValue();
    } else {
        double low = measurements.get(middle - 1).doubleValue() / 2.0;
        double high = measurements.get(middle).doubleValue() / 2.0;
        // already divided by 2
        return high + low;
    }
}
```
The `calcMedian` method in the `io.nats.examples.autobench.LatencyBenchmark` class calculates the median value of a list of measurements.

1. Get the size of the `measurements` list.
2. Calculate the index of the middle element by dividing the size by 2.
3. Sort the `measurements` list in ascending order using a lambda expression.
4. Check if the size of the list is odd, i.e., if `size % 2 == 1`.
   - If true, return the value of the element at the `middle` index as a `long` data type.
   - If false (i.e., the size is even), continue to the next step.
5. Calculate the low and high values of the median range.
   - Divide the value of the element at the `middle - 1` index by 2.0 and assign it to the `low` variable as a `double`.
   - Divide the value of the element at the `middle` index by 2.0 and assign it to the `high` variable as a `double`.
6. Calculate the median by adding the `high` and `low` values and return the result.

Note: The `measurements` list is assumed to contain numeric values, and the `calcMedian` method returns the median value.

The method `calcMedian` is a public method defined in the `LatencyBenchmark` class of the `io.nats.examples.autobench` package. This method calculates the median value of a list of measurements. 

The method first determines the size of the measurements list and then finds the index of the middle element by dividing the size by 2. It then sorts the measurements list in ascending order using the `sort` method.

If the size of the measurements list is odd, it returns the middle element as the median value. If the size of the measurements list is even, it calculates the median by dividing the values of the two middle elements by 2 and returning their sum.

Overall, the `calcMedian` method provides a way to calculate the median value of a list of measurements.

![sequence diagram](./images/io_nats_examples_autobench_LatencyBenchmark_calcMedian.png)

## PubDispatchBenchmark

**PubDispatchBenchmark**

The `PubDispatchBenchmark` class is a public class that extends the `ThrottledBenchmark` class. It is used for benchmarking the performance of the "PubDispatch" functionality.
### void executeWithLimiter(Options connectOptions) throws InterruptedException 
```java
void executeWithLimiter(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    final CompletableFuture<Void> go = new CompletableFuture<>();
    final CompletableFuture<Void> subReady = new CompletableFuture<>();
    final CompletableFuture<Void> pubReady = new CompletableFuture<>();
    final CompletableFuture<Void> subDone = new CompletableFuture<>();
    final CompletableFuture<Void> pubDone = new CompletableFuture<>();
    Thread subThread = new Thread(() -> {
        try {
            Connection subConnect = Nats.connect(connectOptions);
            if (subConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                AtomicInteger count = new AtomicInteger(0);
                Dispatcher d = subConnect.createDispatcher((msg) -> {
                    if (count.incrementAndGet() >= this.getMessageCount()) {
                        subDone.complete(null);
                    }
                });
                d.subscribe(subject);
                subConnect.flush(Duration.ofSeconds(5));
                subReady.complete(null);
                // For simplicity the test doesn't have a connection listener so just loop
                // we are async so otherwise we can't know if the connection closed under us
                while (subConnect.getStatus() == Connection.Status.CONNECTED && !subDone.isDone()) {
                    try {
                        subDone.get(100, TimeUnit.MILLISECONDS);
                    } catch (TimeoutException | CancellationException e) {
                        //ignore these
                    }
                }
                if (count.get() < this.getMessageCount()) {
                    throw new Exception("Dispatcher missed " + NumberFormat.getIntegerInstance().format(this.getMessageCount() - count.get()) + " messages.");
                }
            } catch (Exception exp) {
                this.setException(exp);
            } finally {
                subConnect.close();
            }
        } catch (Exception ex) {
            subReady.cancel(true);
            this.setException(ex);
        } finally {
            subDone.complete(null);
        }
    }, "PubDispatch Test - Subscriber");
    subThread.start();
    Thread pubThread = new Thread(() -> {
        try {
            Connection pubConnect = Nats.connect(connectOptions);
            if (pubConnect.getStatus() != Connection.Status.CONNECTED) {
                throw new Exception("Unable to connect");
            }
            try {
                pubReady.complete(null);
                go.get();
                for (int i = 0; i < this.getMessageCount(); i++) {
                    pubConnect.publish(subject, payload);
                    this.adjustAndSleep(pubConnect);
                }
                defaultFlush(pubConnect);
                pubDone.complete(null);
            } finally {
                pubConnect.close();
            }
        } catch (Exception ex) {
            pubReady.cancel(true);
            this.setException(ex);
            this.pubFailed();
        } finally {
            pubDone.complete(null);
        }
    }, "PubDispatch Test - Publisher");
    pubThread.start();
    getFutureSafely(subReady);
    getFutureSafely(pubReady);
    if (this.getException() != null) {
        // just in case the other thread is waiting
        go.complete(null);
        return;
    }
    startTiming();
    go.complete(null);
    getFutureSafely(pubDone);
    getFutureSafely(subDone);
    endTiming();
}
```
The `executeWithLimiter` method in the `io.nats.examples.autobench.PubDispatchBenchmark` class performs the following steps:

1. Generate a payload by invoking the `createPayload` method.
2. Retrieve the subject by invoking the `getSubject` method.
3. Create several `CompletableFuture` objects: `go`, `subReady`, `pubReady`, `subDone`, `pubDone`.
4. Create a new `Thread` called `subThread`:
   a. Connect to the NATS server using the provided `connectOptions`.
   b. Check if the connection is successful. If not, throw an exception.
   c. Create an `AtomicInteger` called `count` and set it to 0.
   d. Create a dispatcher for the connection that increments the `count` and completes the `subDone` future when the message count reaches the specified limit.
   e. Subscribe to the subject using the dispatcher.
   f. Flush the connection to ensure that all pending messages are sent.
   g. Complete the `subReady` future to signal that the subscriber is ready.
   h. Enter a loop to check if the connection is still active and if the `subDone` future is not yet completed. If so, wait for 100 milliseconds.
   i. If the loop exits and the `count` is less than the expected message count, throw an exception indicating the number of missed messages.
   j. If any exception occurs during the process, set it as the exception for this method.
   k. Finally, close the connection.
5. If any exception occurs during the `subThread` execution, cancel the `subReady` future and set the exception for this method.
6. Complete the `subDone` future to ensure that other threads waiting for it can proceed.
7. Create a new `Thread` called `pubThread`:
   a. Connect to the NATS server using the provided `connectOptions`.
   b. Check if the connection is successful. If not, throw an exception.
   c. Complete the `pubReady` future to signal that the publisher is ready.
   d. Wait for the `go` future to be completed before proceeding.
   e. Publish the specified number of messages to the subject with the generated payload, adjusting and sleeping between each message.
   f. Flush the connection to ensure that all pending messages are sent.
   g. Complete the `pubDone` future to signal that the publishing is done.
   h. Finally, close the connection.
8. If any exception occurs during the `pubThread` execution, cancel the `pubReady` future, set the exception for this method, and invoke `pubFailed`.
9. Complete the `pubDone` future to ensure that other threads waiting for it can proceed.
10. Wait for the `subReady` and `pubReady` futures to be completed.
11. Check if any exception occurred during the execution. If so, complete the `go` future and return.
12. Start the timing for benchmarking purposes.
13. Complete the `go` future to signal that all threads can proceed with execution.
14. Wait for the `pubDone` and `subDone` futures to be completed.
15. End the timing for benchmarking purposes.

The `executeWithLimiter` method in the `PubDispatchBenchmark` class is responsible for executing a benchmark test involving publishing and subscribing to messages using NATS messaging system.

The method first creates a payload and gets the subject to be used for publishing and subscribing. Then it initializes several `CompletableFuture` objects to track the progress and completion of different stages of the test.

It spawns two separate threads: one for subscribing and one for publishing. The subscribing thread establishes a connection to the NATS server using the provided `connectOptions` and creates a dispatcher to handle incoming messages. It waits for the dispatcher to subscribe to the desired subject, and once ready, it enters a loop to receive messages until the expected number of messages has been received. If the dispatcher misses any messages, an exception is thrown. Finally, it closes the connection.

The publishing thread also establishes a connection to the NATS server using the provided `connectOptions` and waits for the subscribing thread to be ready before proceeding. Then, it publishes the expected number of messages to the specified subject, adjusting and sleeping as necessary. After publishing, it flushes the connection and completes the `pubDone` future to signal completion.

The main thread waits for the `subReady` and `pubReady` futures to complete before checking if any exceptions occurred during setup. If an exception is present, it completes the `go` future and returns. Otherwise, it starts the timing, completes the `go` future to allow the publishing thread to proceed, and waits for the `pubDone` and `subDone` futures to complete. Finally, it ends the timing.

Overall, the method executes a benchmark test by spawning separate threads for subscribing and publishing, taking into consideration the number of messages to be sent and received, and tracking the progress and completion of different stages of the test.

![sequence diagram](./images/io_nats_examples_autobench_PubDispatchBenchmark_executeWithLimiter.png)

## JsPubBenchmark

**JsPubBenchmark**

The `JsPubBenchmark` class is a public class that extends the `AutoBenchmark` class. It is used for benchmarking JavaScript public APIs.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    String stream = getStream();
    if (saveForSub) {
        String key = getKey(getMessageCount(), getMessageSize());
        SAVED_STREAMS.put(key, stream);
        SAVED_SUBJECTS.put(key, subject);
    }
    try {
        Connection nc = Nats.connect(connectOptions);
        StreamConfiguration sc = StreamConfiguration.builder().name(stream).subjects(subject).storageType(file ? StorageType.File : StorageType.Memory).build();
        JetStreamManagement jsm = nc.jetStreamManagement();
        jsm.addStream(sc);
        JetStream js = nc.jetStream();
        try {
            this.startTiming();
            if (sync) {
                for (int i = 0; i < this.getMessageCount(); i++) {
                    js.publish(subject, payload);
                }
            } else {
                for (int i = 0; i < this.getMessageCount(); i++) {
                    js.publishAsync(subject, payload);
                }
            }
            defaultFlush(nc);
            this.endTiming();
        } finally {
            try {
                if (!saveForSub) {
                    jsm.deleteStream(stream);
                }
            } catch (IOException | JetStreamApiException ex) {
                this.setException(ex);
            } finally {
                nc.close();
            }
        }
    } catch (IOException | JetStreamApiException ex) {
        this.setException(ex);
    }
}
```
The `execute` method is defined in the `JsPubBenchmark` class and takes an `Options` object as an argument. It performs the following steps:

1. Create a payload by calling the `createPayload` method.
2. Get the subject and stream by calling the `getSubject` and `getStream` methods, respectively.
3. If the `saveForSub` flag is enabled, save the stream and subject in the `SAVED_STREAMS` and `SAVED_SUBJECTS` maps using the key generated from the message count and size.
4. Connect to the NATS server using the provided `connectOptions`.
5. Create a `StreamConfiguration` object based on the stream, subject, and storage type (file or memory).
6. Use the NATS connection to perform JetStream management operations.
    - Add the stream to JetStream using the `addStream` method of `JetStreamManagement`.
7. Access the JetStream using the NATS connection.
8. Start timing the execution.
9. If the `sync` flag is enabled, publish messages to the subject synchronously using a loop and the `publish` method of `JetStream`.
    - Otherwise, use a loop and the `publishAsync` method of `JetStream` to publish messages asynchronously.
10. Flush the connection to ensure that all messages are sent before continuing.
11. End timing the execution.
12. If the `saveForSub` flag is disabled, delete the stream using the `deleteStream` method of `JetStreamManagement`.
13. Close the NATS connection.
14. If any exceptions occur during the process, set the exception using the `setException` method.

This method allows the benchmarking of publishing messages to NATS using JetStream, with options for synchronous or asynchronous publishing and saving the stream and subject for future use.

**Method Description:**
The `execute` method in the `JsPubBenchmark` class is responsible for executing the JetStream publish benchmark. 

This method performs the following steps:

1. It gets the payload, subject, and stream from the configuration.
2. If `saveForSub` flag is set, it saves the stream and subject in the `SAVED_STREAMS` and `SAVED_SUBJECTS` collections respectively.
3. It establishes a connection to the NATS server using the provided connection options.
4. It creates a `StreamConfiguration` object with the given stream and subject, and the specified storage type (File or Memory).
5. It adds the stream using the `JetStreamManagement` interface.
6. It retrieves the `JetStream` interface to perform publish operations.
7. It starts the timing of the benchmark.
8. If the `sync` flag is set, it publishes messages synchronously to the provided subject using the configured payload. Otherwise, it publishes messages asynchronously.
9. After publishing all the messages, it flushes the publisher to ensure completion.
10. It ends the timing of the benchmark.
11. If `saveForSub` is set to false, it deletes the stream using the `JetStreamManagement` interface.
12. It closes the connection.

This method handles exceptions such as `IOException` and `JetStreamApiException` by setting the exception in the benchmark object.

![sequence diagram](./images/io_nats_examples_autobench_JsPubBenchmark_execute.png)

## ThrottledBenchmark

**ThrottledBenchmark**

The `ThrottledBenchmark` class is an abstract class that extends the `AutoBenchmark` class. It provides functionality for running benchmark tests with throttling capabilities.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    while (true) {
        this.pubFailed = false;
        this.sent.set(0);
        this.reset();
        this.executeWithLimiter(connectOptions);
        if (this.getException() == null || pubFailed) {
            break;
        }
        // Keep going if sub failed, but slow down
        long currentPubRate = (long) ((1e9 * (double) this.sent.get()) / ((double) this.getRuntimeNanos()));
        if (this.targetPubRate == 0) {
            this.targetPubRate = 2 * currentPubRate;
        }
        this.targetPubRate = this.targetPubRate - this.targetPubRate / 10;
        if (this.targetPubRate < 500) {
            break;
        }
    }
}
```
The `execute` method is a loop that will continue executing until a break condition is met. Here is a step-by-step description of what the `execute` method is doing based on its body:

1. The `pubFailed` flag is set to `false`.
2. The `sent` counter is reset to `0`.
3. An internal method called `reset()` is called.
4. The `executeWithLimiter` method is called, passing in the provided `connectOptions`.
5. If there is no exception or if `pubFailed` is `true`, the loop is broken.
6. If the subscription has failed, the `currentPubRate` is calculated by dividing the number of messages sent by the runtime in nanoseconds.
7. If the `targetPubRate` is `0`, it is set to two times the `currentPubRate`.
8. The `targetPubRate` is reduced by 10%.
9. If the `targetPubRate` falls below 500, the loop is broken.

Overall, the `execute` method is repeatedly executing the `executeWithLimiter` method, adjusting the target publication rate based on the current rate of publication, and breaking the loop under certain conditions.

The `execute` method in the `ThrottledBenchmark` class is used to execute a benchmark with throttling. 

Here's a breakdown of what the method does:

1. It starts a while loop that runs indefinitely.
2. It sets the `pubFailed` variable to false, resets the `sent` counter, and resets any previous exceptions.
3. It calls the `executeWithLimiter` method with the given `connectOptions`.
4. If there is no exception or if `pubFailed` is true, it breaks the loop.
5. If there was an exception, it calculates the current publishing rate (`currentPubRate`).
6. If the `targetPubRate` is 0 (has not been set yet), it sets it to twice the current publishing rate.
7. It recalculates the `targetPubRate` by reducing it by 10%.
8. If the `targetPubRate` is less than 500, it breaks the loop.

Overall, this method continuously executes a benchmark with throttling, adjusting the publishing rate based on previous results until it reaches a target rate or encounters an exception.

![sequence diagram](./images/io_nats_examples_autobench_ThrottledBenchmark_execute.png)

### void adjustAndSleep(Connection nc) throws InterruptedException 
```java
void adjustAndSleep(Connection nc) throws InterruptedException {
    long count = sent.incrementAndGet();
    if (this.targetPubRate <= 0) {
        return;
    } else if (count % 1000 != 0) {
        // Only sleep every 1000 message
        return;
    }
    long now = System.nanoTime();
    long start = this.getStart();
    double rate = (1e9 * (double) count) / ((double) (now - start));
    double delay = (1.0 / ((double) this.targetPubRate));
    // 5%
    double adjust = delay / 20.0;
    if (adjust == 0) {
        // 1ns min
        adjust = 1e-9;
    }
    if (rate < this.targetPubRate) {
        delay -= adjust;
    } else if (rate > this.targetPubRate) {
        delay += adjust;
    }
    if (delay < 0) {
        delay = 0;
    }
    // we are doing this every 1000 messages
    delay = delay * 1000;
    long nanos = (long) (delay * 1e9);
    LockSupport.parkNanos(nanos);
    // Flush small messages regularly
    if (this.getMessageSize() < 64 && count != 0 && count % 100_000 == 0) {
        try {
            nc.flush(Duration.ofSeconds(5));
        } catch (Exception e) {
        }
    }
}
```
## adjustAndSleep Method Overview

The `adjustAndSleep` method is defined in the `ThrottledBenchmark` class within the `io.nats.examples.autobench` package. It takes a `Connection` object as a parameter and can throw an `InterruptedException`.

This method is responsible for adjusting the publishing rate of messages in order to meet a target rate, and introducing delays between message publishing. It also periodically flushes small messages.

## Step-by-Step Description of adjustAndSleep Method

1. Increment the `sent` counter by 1 and store the new count in the `count` variable.
2. If the target publishing rate is less than or equal to 0, return from the method.
3. If the count is not divisible by 1000 (i.e., not a multiple of 1000), return from the method. This means the method will only proceed every 1000 messages.
4. Get the current system time in nanoseconds and store it in the `now` variable.
5. Get the start time of the benchmark in nanoseconds and store it in the `start` variable.
6. Calculate the current publishing rate by dividing the count by the elapsed time since the start of the benchmark. The result is stored in the `rate` variable.
7. Calculate the target delay per message by dividing 1 by the target publishing rate. The result is stored in the `delay` variable.
8. Calculate the adjustment amount by dividing the delay by 20. If the adjustment amount is 0, set it to 1 nanosecond.
9. If the current rate is less than the target rate, subtract the adjustment from the delay. If the current rate is greater than the target rate, add the adjustment to the delay.
10. If the delay is less than 0, set it to 0.
11. Multiply the delay by 1000 to convert it to microseconds, since smaller delays are more manageable at this level.
12. Convert the delay to nanoseconds and store it in the `nanos` variable.
13. Use `LockSupport.parkNanos(nanos)` to introduce a delay before continuing.
14. If the message size is less than 64 bytes and the count is not 0 and is a multiple of 100,000, flush the connection to send any pending messages. This is done to ensure small messages are sent regularly.
15. Catch any exception that occurs during the flush process and ignore it.

This is a high-level description of the `adjustAndSleep` method and the steps it takes based on the provided code.

The `adjustAndSleep` method in the `ThrottledBenchmark` class adjusts the publishing rate of messages and sleeps for a specific duration based on the current message count. 

Here's a breakdown of what the method does:

1. It increments the `sent` count.
2. If the `targetPubRate` is zero or negative, the method returns.
3. If the count is not evenly divisible by 1000, the method returns.
4. It calculates the publishing rate based on the count and the elapsed time since the benchmark started.
5. It calculates the desired delay between message publications based on the `targetPubRate`.
6. It calculates an adjustment value based on 5% of the desired delay.
7. If the adjustment value is zero, it sets it to a minimum of 1 nanosecond.
8. If the calculated rate is lower than the desired rate, it decreases the delay by the adjustment value. If it's higher, it increases the delay.
9. If the delay becomes negative, it sets it to 0.
10. The delay is multiplied by 1000 to adjust it to milliseconds.
11. The method sleeps for the calculated delay duration using `LockSupport.parkNanos()`.
12. If the message size is less than 64 bytes and the count is a multiple of 100,000, the method tries to flush the connection using the `nc.flush()` method with a timeout of 5 seconds. If an exception is thrown, it ignores it.

Overall, this method adjusts the publication rate of messages based on a desired rate and sleeps periodically to maintain the desired rate. It also flushes the connection regularly for small messages.

![sequence diagram](./images/io_nats_examples_autobench_ThrottledBenchmark_adjustAndSleep.png)

## PubWithHeadersBenchmark

**PubWithHeadersBenchmark**

**PubWithHeadersBenchmark**

The `PubWithHeadersBenchmark` class is a public class that extends the `AutoBenchmark` class. This class is responsible for benchmarking the performance of a pub with headers. It provides methods and functionality to measure and analyze the performance of various operations related to a pub with headers. The `PubWithHeadersBenchmark` class is a crucial component for evaluating and optimizing the performance of pub with headers in software applications.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    int msize = (int) getMessageSize();
    int headersSize = msize / 10;
    if (headersSize < 4) {
        headersSize = 4;
    }
    msize = Math.max(0, msize - headersSize);
    byte[] payload = new byte[msize];
    StringBuilder sb = new StringBuilder();
    while (sb.length() < headersSize) {
        sb.append(NUID.nextGlobal());
    }
    String headerValue = sb.substring(0, headersSize - 3);
    String subject = getSubject();
    try {
        Connection nc = Nats.connect(connectOptions);
        try {
            this.startTiming();
            for (int i = 0; i < this.getMessageCount(); i++) {
                nc.publish(NatsMessage.builder().subject(subject).data(payload).headers(new Headers().put("hdr", headerValue)).build());
            }
            defaultFlush(nc);
            this.endTiming();
        } finally {
            nc.close();
        }
    } catch (IOException ex) {
        this.setException(ex);
    }
}
```
The `execute` method in the class `io.nats.examples.autobench.PubWithHeadersBenchmark` is responsible for executing a benchmark test by publishing messages with headers to a NATS server. Here is a step-by-step description of what the method does:

1. Get the message size from the options and store it in `msize` variable.
2. Calculate the headers size by dividing the `msize` by 10.
3. If the calculated `headersSize` is less than 4, set it to 4.
4. Reduce the `msize` by the `headersSize`.
5. Create a byte array `payload` with size `msize`.
6. Create a `StringBuilder` `sb` to generate random header values.
7. Generate random header values using `NUID.nextGlobal()` and append them to `sb` until its length is equal to `headersSize`.
8. Truncate `sb` to `headersSize - 3` characters and store it in a variable `headerValue`.
9. Get the subject from the options.
10. Connect to the NATS server using the specified `connectOptions`.
11. Start timing the execution of the benchmark test.
12. Iterate `getMessageCount()` times and for each iteration, publish a message to the NATS server using the `nc.publish` method. The message contains the subject, `payload` as the data, and a header with key `"hdr"` and value `headerValue`.
13. Flush the connection to ensure all published messages are sent to the server.
14. End timing the execution of the benchmark test.
15. Close the connection to the NATS server.
16. Catch any `IOException` that occurs during the execution of the benchmark test and set it as the exception for reporting purposes.

The `execute` method in the `PubWithHeadersBenchmark` class is responsible for executing the benchmark for publishing messages with headers over a NATS connection.

Here is a brief description of what this method does:

1. Calculates the message size and the headers size based on the given message size.
2. Initializes a byte array for the payload of the message.
3. Creates a `StringBuilder` to generate the header value by appending a random global NUID until the desired length is reached.
4. Gets the subject of the message.
5. Establishes a connection to the NATS server using the provided `connectOptions`.
6. Starts the timing for the benchmark.
7. Within a loop, publishes a message with the specified subject, payload, and headers (containing "hdr" and the generated headerValue) using the NATS connection.
8. Flushes any pending messages in the connection.
9. Ends the timing for the benchmark.
10. Closes the NATS connection.
11. If any IOException occurs during the execution, it sets the exception.

Overall, this method sets up the necessary components for publishing messages with headers and performs the benchmark measurement.

![sequence diagram](./images/io_nats_examples_autobench_PubWithHeadersBenchmark_execute.png)

## PubBenchmark

**PubBenchmark**

The `PubBenchmark` class is a public class that extends the `AutoBenchmark` class. It is used for benchmarking performance in a software application.
### public void execute(Options connectOptions) throws InterruptedException 
```java
public void execute(Options connectOptions) throws InterruptedException {
    byte[] payload = createPayload();
    String subject = getSubject();
    try {
        Connection nc = Nats.connect(connectOptions);
        try {
            this.startTiming();
            for (int i = 0; i < this.getMessageCount(); i++) {
                nc.publish(subject, payload);
            }
            defaultFlush(nc);
            this.endTiming();
        } finally {
            nc.close();
        }
    } catch (IOException ex) {
        this.setException(ex);
    }
}
```
The `execute` method in the `PubBenchmark` class performs the following steps:

1. It starts by creating a payload for the message using the `createPayload()` method.
2. It gets the subject for publishing the message using the `getSubject()` method.
3. It establishes a connection to the NATS server using the `connectOptions` provided.
4. It starts timing the execution of the method using the `startTiming()` method.
5. It enters a loop to publish the message multiple times, based on the value of `getMessageCount()`.
6. Inside the loop, it publishes the message to the NATS server using the `nc.publish(subject, payload)` method.
7. After the loop, it flushes the publish buffer to ensure all messages are sent using the `defaultFlush(nc)` method.
8. It ends timing the execution of the method using the `endTiming()` method.
9. Finally, it closes the connection to the NATS server using the `nc.close()` method.
10. If an IOException occurs during the execution, it sets the exception using the `setException(ex)` method.

The method `execute` in the `PubBenchmark` class sends a specified number of messages over NATS using the provided connect options. 

Here is a breakdown of what the method does:

1. It generates a payload for the messages using the `createPayload()` method.
2. It retrieves the subject for publishing the messages using the `getSubject()` method.
3. It establishes a connection to the NATS server using the provided connect options.
4. It starts the timing for benchmarking the execution.
5. It iterates a specified number of times (determined by `getMessageCount()`) and publishes the payload to the specified subject.
6. It flushes the connection to ensure the messages are sent to the server.
7. It ends the timing for benchmarking the execution.
8. It closes the connection to the NATS server.
9. If there is an exception during the execution, it sets the exception in the benchmark object.

![sequence diagram](./images/io_nats_examples_autobench_PubBenchmark_execute.png)

## AutoBenchmark

**AutoBenchmark**

The `AutoBenchmark` class is an abstract class that provides a framework for performing benchmarking on various automated tasks. It serves as a foundation for implementing benchmarking features and can be extended by other classes to define specific benchmarking functionalities.
### public static String toSafeName(String text) 
```java
public static String toSafeName(String text) {
    StringBuilder sb = new StringBuilder();
    for (int x = 0; x < text.length(); x++) {
        char c = text.charAt(x);
        if (Character.isLetterOrDigit(c) || c == '.' || c == '-' || c == '_') {
            sb.append(c);
        }
    }
    return sb.toString().trim();
}
```
## Description of the `toSafeName` method

The `toSafeName` method is a static method defined in the `io.nats.examples.autobench.AutoBenchmark` class. It takes in a `String` parameter named `text` and returns a modified version of the input string.

Here is a step-by-step description of what the `toSafeName` method does:

1. Create a new `StringBuilder` object named `sb` to store the modified string.
2. Iterate through each character in the `text` string using a for loop.
3. Retrieve the current character at index `x` using the `charAt` method of the `text` string.
4. Check if the current character `c` is a letter, digit, period (`.`), hyphen (`-`) or underscore (`_`).
5. If the character is one of the allowed characters, append it to the `sb` StringBuilder object using the `append` method.
6. After iterating through all characters in the `text` string, return the modified string by calling the `toString` method on the `sb` StringBuilder object.
7. Trim the modified string using the `trim` method before returning it.

The purpose of this `toSafeName` method is to remove any characters from the input string that are not letters, digits, periods, hyphens, or underscores, thus creating a "safe" version of the input string that can be used as a name or identifier.

The `toSafeName` method takes a string as input and returns a new string that only contains letters, digits, period (.), hyphen (-), and underscore (_) characters. It iterates over each character in the input string and checks if it is either a letter, digit, period, hyphen, or underscore. If it is, the character is appended to a `StringBuilder` object. Once all characters have been checked, the method trims any leading or trailing whitespace from the resulting string and returns it.

![sequence diagram](./images/io_nats_examples_autobench_AutoBenchmark_toSafeName.png)

### public void defaultFlush(Connection nc) 
```java
public void defaultFlush(Connection nc) {
    try {
        nc.flush(Duration.ofSeconds(5));
    } catch (Exception e) {
        /* ignore */
    }
}
```
The `defaultFlush` method in the `io.nats.examples.autobench.AutoBenchmark` class performs the following steps:

1. Takes a `Connection` object `nc` as a parameter.
2. Attempts to flush the connection by calling the `flush` method on the `nc` object with a timeout duration of 5 seconds.
3. If the flush operation throws an exception, it catches it and ignores it.

The method `defaultFlush` is defined in the `AutoBenchmark` class of the `io.nats.examples.autobench` package. 

This method takes a `Connection` object `nc` as a parameter and attempts to invoke the `flush` method of the `Connection` object with a timeout of 5 seconds, specified using `Duration.ofSeconds(5)`.

If the `flush` method throws an exception, the method catches the exception and ignores it.

![sequence diagram](./images/io_nats_examples_autobench_AutoBenchmark_defaultFlush.png)

### public void printResult() 
```java
public void printResult() {
    if (this.runtimeNanos == 0) {
        System.out.printf("%-26s %18s\n", name, "no data from test run");
        return;
    } else if (this.exception != null) {
        String message = this.exception.getMessage();
        if (message == null) {
            message = this.exception.getClass().getCanonicalName();
        }
        System.out.printf("%-26s %12s Exception: %12s\n", getName(), NumberFormat.getIntegerInstance().format(this.messageCount), message);
        return;
    }
    // 1e9 for nanos to seconds
    double messagesPerSecond = 1e9 * ((double) this.messageCount) / ((double) this.runtimeNanos);
    double bytesPerSecond = 1e9 * ((double) (this.messageCount * this.messageSize)) / ((double) this.runtimeNanos);
    System.out.printf("%-26s %12s %18s msg/s %12s/s\n", this.name, NumberFormat.getIntegerInstance().format(this.messageCount), NumberFormat.getIntegerInstance().format((long) messagesPerSecond), AutoBenchmark.humanBytes(bytesPerSecond));
}
```
The `printResult()` method in the `AutoBenchmark` class is a void method that does not take any arguments. Here is a step-by-step description of what this method does based on its body:

1. Check if the `runtimeNanos` variable is equal to 0. If it is, print the name of the benchmark followed by the message "no data from test run" using `System.out.printf()`.
2. If the `exception` variable is not null, handle the exception scenario. Get the message from the exception and assign it to the `message` variable. If the message is null, get the canonical name of the exception class and assign it to the `message` variable. Print the name of the benchmark, the formatted messageCount using `NumberFormat.getIntegerInstance()`, and the exception message using `System.out.printf()`.
3. If neither of the above conditions are met, calculate the messages per second and bytes per second. To calculate messages per second, divide the message count by the runtime nanoseconds and multiply by 1e9. To calculate bytes per second, multiply the message count by the message size, divide by runtime nanoseconds, and multiply by 1e9.
4. Print the name of the benchmark, the formatted messageCount, the formatted messages per second, and the formatted bytes per second using `System.out.printf()`.
5. The method execution ends here.

Note: The `AutoBenchmark.humanBytes()` method is referenced in the last line, but its implementation is not provided in the given code snippet. Therefore, we can't describe its behavior accurately.

The `printResult` method in the `AutoBenchmark` class prints the result of a test run. 
It first checks if the `runtimeNanos` is equal to zero, indicating that no data was collected from the test run. In this case, it prints the name of the test and "no data from test run". 
If `runtimeNanos` is not zero, it checks if an exception occurred during the test run. If an exception occurred, it prints the name of the test, the message count, and the exception message. 
If no exception occurred, it calculates the messages per second and bytes per second metrics based on the message count, message size, and runtime in nanoseconds. It then prints the name of the test, the message count, messages per second, and bytes per second.

![sequence diagram](./images/io_nats_examples_autobench_AutoBenchmark_printResult.png)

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
#### Method: humanBytes(double bytes)

This method, defined in the `io.nats.examples.autobench.AutoBenchmark` class, takes in a `double` value representing the number of bytes and returns a formatted string representation of the value in human-readable units.

**Step 1:** Define the base value as 1024 and create an array of strings named `pre` containing the prefixes ("k", "m", "g", "t", "p", "e").

**Step 2:** Initialize the string variable `post` with the value "b" representing the unit of bytes.

**Step 3:** Check if the input `bytes` is less than the base value. If it is, return the formatted string with the `bytes` value and the unit "b".

**Step 4:** If the `bytes` value is greater than or equal to the base value, calculate the exponent of the `bytes` value using the logarithm function. Store the result as an integer in the variable `exp`.

**Step 5:** Subtract 1 from the `exp` value and store the result in the variable `index`.

**Step 6:** Combine the `pre` array value at the `index` position with the `post` value to form the `units` string.

**Step 7:** Calculate the division of the `bytes` value by the power of the base raised to the `exp` value. Format the result as a string with 2 decimal places and store it in the variable `formattedBytes`.

**Step 8:** Return the formatted string with the `formattedBytes` value and the `units` value.

The `humanBytes` method in class `AutoBenchmark` is used to convert a given number of bytes into a human-readable format. It takes a `double` value of `bytes` as input and converts it into kilobytes (k), megabytes (m), gigabytes (g), terabytes (t), petabytes (p), exabytes (e), or bytes (b). The method first checks if the given value is less than 1024, in which case it returns the value with "b" appended. If the value is greater than or equal to 1024, it calculates the appropriate exponent (exp) based on the logarithm of the value with base 1024. It then uses the exponent to determine the index of the corresponding unit (pre) and appends "b" to it. Finally, it returns the formatted value divided by 1024 raised to the power of the exponent, along with the appropriate units.

![sequence diagram](./images/io_nats_examples_autobench_AutoBenchmark_humanBytes.png)

