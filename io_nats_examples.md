# io.nats.examples
![class diagram](./images/io_nats_examples.png)
## NatsReply

**NatsReply**

The `NatsReply` class is a public class used in software engineering. It is designed to handle replies in response to NATS requests. The class encapsulates the necessary functionality and methods required to manage and process these replies efficiently.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectAndMsgCount(args, usageString);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // dispatcher runs callback in another thread
        CountDownLatch latch = new CountDownLatch(exArgs.msgCount);
        final AtomicInteger counter = new AtomicInteger(0);
        Dispatcher d = nc.createDispatcher((msg) -> {
            System.out.printf("\nMessage Received [%d]\n", counter.incrementAndGet());
            if (msg.hasHeaders()) {
                System.out.println("  Headers:");
                for (String key : msg.getHeaders().keySet()) {
                    for (String value : msg.getHeaders().get(key)) {
                        System.out.printf("    %s: %s\n", key, value);
                    }
                }
            }
            System.out.printf("  Subject: %s\n  Data: %s\n", msg.getSubject(), new String(msg.getData(), StandardCharsets.UTF_8));
            nc.publish(msg.getReplyTo(), msg.getData());
            latch.countDown();
        });
        d.subscribe(exArgs.subject);
        nc.flush(Duration.ofSeconds(5));
        latch.await();
        // This isn't required, closing the connection will do it
        nc.closeDispatcher(d);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsReply` class is used to demonstrate NATS request-reply messaging pattern. It sets up a NATS connection, creates a dispatcher, subscribes to a subject, and processes incoming messages.

Here is a step-by-step description of what the method is doing:

1. Create an `ExampleArgs` instance `exArgs` by parsing the command-line arguments using the `expectSubjectAndMsgCount` method from the `ExampleUtils` class.

2. Connect to the NATS server using the `Nats.connect` method and passing the server address obtained from `exArgs`. The `ExampleUtils.createExampleOptions` method is used to create NATS connection options.

3. Create a `CountDownLatch` instance `latch` with a count equal to `exArgs.msgCount`. This latch will be used to wait for all the expected messages to be received.

4. Create an `AtomicInteger` instance `counter` and initialize it to 0. This counter will be used to keep track of the number of messages received.

5. Create a dispatcher `d` using the `createDispatcher` method on the NATS connection. The dispatcher is responsible for handling incoming messages.

6. Set the callback for the dispatcher using a lambda expression `(msg) -> { ... }`. This callback function is executed when a message is received.

7. Inside the callback function:
   - Print the message index using `counter.incrementAndGet()`.
   - If the message has headers, print each header and its corresponding value.
   - Print the subject and data of the message.
   - Publish the message data back to the reply subject using `nc.publish`.
   - Count down the latch to indicate that a message has been processed.

8. Subscribe the dispatcher to the subject obtained from `exArgs.subject` using the `subscribe` method.

9. Flush the connection to ensure that all pending messages are sent within a timeout of 5 seconds, using `nc.flush`.

10. Wait for all the expected messages to be processed by calling `latch.await()`. This blocks the current thread until the latch count reaches zero.

11. Close the dispatcher by calling `nc.closeDispatcher(d)`. This step is not required as closing the connection will automatically close the dispatcher.

12. Catch any exceptions that occur and print the stack trace using `e.printStackTrace()`.

Overall, the main method sets up the NATS connection, creates a dispatcher, processes incoming messages, and handles any exceptions that occur during the process. It demonstrates the request-reply messaging pattern using NATS.

The `main` method in the `NatsReply` class is a Java program that connects to a NATS server, sets up a dispatcher to listen for messages on a specified subject, and reacts to incoming messages by printing information about the message, replying to the sender, and counting the number of received messages. 

Here's a brief description of what the `main` method does:

1. It expects command-line arguments to specify the NATS server address and the subject to subscribe to.
2. It creates a connection to the NATS server using the provided server address.
3. It creates a dispatcher that will run a callback function when a message is received.
4. It sets up a latch and a counter to keep track of the number of received messages.
5. The callback function prints information about the received message, including any headers, the subject, and the data.
6. It publishes a reply to the sender using the reply-to field of the received message.
7. It decrements the latch count to indicate that a message has been processed.
8. It subscribes the dispatcher to the specified subject.
9. It flushes the connection to ensure all published messages are sent.
10. It waits for the latch count to reach zero, indicating that all messages have been processed.
11. It closes the dispatcher (although this step is not required as the connection will close it automatically).
12. It handles any exceptions that may occur during the execution of the program.

![sequence diagram](./images/io_nats_examples_NatsReply_main.png)

## ExampleArgs

**ExampleArgs**
### public void parse(String[] args, Trail trail, String usageString) 
```java
public void parse(String[] args, Trail trail, String usageString) {
    try {
        if (args != null) {
            String lastKey = null;
            for (int x = 0; x < args.length; x++) {
                String arg = args[x];
                if (arg.startsWith("-")) {
                    if (++x >= args.length) {
                        usageThenExit(usageString);
                    }
                    handleKeyedArg(arg, args[x]);
                    lastKey = arg;
                } else if (trail == null) {
                    if (lastKey != null) {
                        handleKeyedArg(lastKey, arg);
                    }
                } else {
                    handleTrailingArg(trail, arg);
                    lastKey = null;
                }
            }
        }
    } catch (RuntimeException e) {
        System.err.println("Exception while processing command line arguments: " + e + "\n");
        usageThenExit(usageString);
    }
}
```
The `parse` method is used to parse command line arguments based on the provided `args`, `trail`, and `usageString`.

Here is a step-by-step description of what the method does:

1. Checks if `args` is not null.
2. Initializes a variable `lastKey` to keep track of the last key encountered.
3. Iterates over each argument in the `args` array.
4. Checks if the current argument starts with a "-" (indicating a keyed argument).
    - If true, it checks if there is a value associated with the keyed argument.
        - If there is no value, it calls the `usageThenExit` method with the `usageString`.
        - If there is a value, it calls the `handleKeyedArg` method to handle the keyed argument, passing the keyed argument and its value.
    - Sets the `lastKey` variable to the current argument.
5. Checks if the `trail` object is null.
    - If true, it checks if a `lastKey` exists.
        - If it does, it calls the `handleKeyedArg` method to handle the keyed argument with the current argument as its value.
    - If false, it calls the `handleTrailingArg` method to handle the trailing argument, passing the `trail` object and the current argument.
    - Resets the `lastKey` variable to null.
6. If no exceptions occur during the execution of the parsing, the method exits.
7. If a `RuntimeException` occurs, it prints an error message indicating the exception and calls the `usageThenExit` method with the `usageString` to display the correct usage information.

The `parse` method in the `ExampleArgs` class is used to parse command line arguments. It takes in three parameters: an array of strings representing the command line arguments (`args`), a `Trail` object representing trailing arguments, and a string containing a usage message (`usageString`).

The method starts by checking if the `args` array is not null. It then iterates over each element in the `args` array. If an element starts with "-" (indicating a keyed argument), it checks if there is a value associated with it (by incrementing `x` and checking if the next element exists). If no value is found, it prints a usage message and exits.

If a value is found, the method calls the `handleKeyedArg` method to handle the keyed argument. The variable `lastKey` is updated with the current `arg`.

If the element does not start with "-", it checks if the `trail` object is null. If it is not null, the method calls the `handleTrailingArg` method to handle the trailing argument, and sets `lastKey` to null.

If the `trail` object is null and `lastKey` is not null, it means the argument is a value for the last keyed argument, so the method calls the `handleKeyedArg` method to handle it.

If an exception occurs while processing the command line arguments, an error message is printed, and the usage message is displayed before exiting.

Overall, this method is responsible for parsing command line arguments, handling keyed arguments and trailing arguments, and displaying a usage message if there is an error.

![sequence diagram](./images/io_nats_examples_ExampleArgs_parse.png)

### private void handleTrailingArg(Trail trail, String arg) 
```java
private void handleTrailingArg(Trail trail, String arg) {
    if (subject == null) {
        // subject always the first expected
        subject = arg;
    } else if (trail == Trail.MESSAGE) {
        if (message == null) {
            message = arg;
        } else {
            message = message + " " + arg;
        }
    } else if (trail == Trail.QUEUE_AND_COUNT) {
        if (queue == null) {
            queue = arg;
        } else {
            msgCount = Integer.parseInt(arg);
        }
    } else {
        // Expect.COUNT
        msgCount = Integer.parseInt(arg);
    }
}
```
The `handleTrailingArg` method is responsible for handling the trailing arguments passed to a command-line application. Let's break down the step-by-step description of what this method does based on its body:

1. It takes two parameters: `Trail trail` which represents the type of trailing argument, and `String arg` which represents the actual argument value.

2. If the `subject` is `null`, it means that the current argument is the subject. So, the method assigns the argument value to the `subject` variable.

3. If the `trail` type is `Trail.MESSAGE`, it means that the current argument is part of a message. If the `message` is `null`, it assigns the argument value to the `message` variable. Otherwise, it appends the argument value to the existing `message` with a space separator.

4. If the `trail` type is `Trail.QUEUE_AND_COUNT`, it means that the current argument is for queue and count. If the `queue` is `null`, it assigns the argument value to the `queue` variable. Otherwise, it parses the argument value as an integer and assigns it to the `msgCount` variable.

5. If the `trail` type is neither `Trail.MESSAGE` nor `Trail.QUEUE_AND_COUNT`, it means that the current argument is for count only. So, it parses the argument value as an integer and assigns it to the `msgCount` variable.

In summary, the `handleTrailingArg` method handles different trailing arguments based on their types and assigns the respective values to the corresponding variables (`subject`, `message`, `queue`, or `msgCount`).

The `handleTrailingArg` method, defined in the `ExampleArgs` class in the `io.nats.examples` package, is responsible for handling trailing arguments passed to the program. 

Based on its body, the method checks the value of the `trail` parameter to determine how to process the `arg` parameter. 

If the `trail` is `Trail.MESSAGE`, the method appends the `arg` to the `message` string variable. If `message` is null, it assigns `arg` to `message`.

If the `trail` is `Trail.QUEUE_AND_COUNT`, the method assigns `arg` to the `queue` variable. If `queue` is not null, it converts `arg` to an integer and assigns it to the `msgCount` variable.

If the `trail` is neither `Trail.MESSAGE` nor `Trail.QUEUE_AND_COUNT`, it assumes `trail` is `Trail.COUNT` and assigns `arg` to the `msgCount` variable after converting it to an integer.

Overall, this method handles different scenarios based on the value of `trail` and assigns values to various instance variables accordingly.

![sequence diagram](./images/io_nats_examples_ExampleArgs_handleTrailingArg.png)

### private void handleKeyedArg(String key, String value) 
```java
private void handleKeyedArg(String key, String value) {
    switch(key) {
        case "-s":
            server = value;
            break;
        case "-sub":
            subject = value;
            break;
        case "-q":
            queue = value;
            break;
        case "-m":
            if (message == null) {
                message = value;
            } else {
                message = message + " " + value;
            }
            break;
        case "-con":
            consumer = value;
            break;
        case "-strm":
            stream = value;
            break;
        case "-mir":
            mirror = value;
            break;
        case "-pull":
            pullSize = Integer.parseInt(value);
            break;
        case "-mcnt":
            msgCount = Integer.parseInt(value);
            break;
        case "-msize":
            msgSize = Integer.parseInt(value);
            break;
        case "-scnt":
            subCount = Integer.parseInt(value);
            break;
        case "-dur":
            durable = value;
            break;
        case "-buk":
            bucket = value;
            break;
        case "-desc":
            description = value;
            break;
        case "-deliver":
            deliverSubject = value;
            break;
        case "-r":
            if (headers == null) {
                headers = new Headers();
            }
            String[] hdr = value.split(":");
            headers.add(hdr[0], hdr[1]);
            break;
        default:
            containedUnknown = true;
            break;
    }
}
```
The `handleKeyedArg` method in the `ExampleArgs` class is used to handle different command line arguments and their corresponding values. Here is a step-by-step description of what the method does:

1. Receives two parameters: `key` (the command line argument) and `value` (the corresponding value for the argument).
2. Checks the value of the `key` using a `switch` statement.
3. If the `key` is `-s`, sets the `server` variable to the `value`.
4. If the `key` is `-sub`, sets the `subject` variable to the `value`.
5. If the `key` is `-q`, sets the `queue` variable to the `value`.
6. If the `key` is `-m`, checks if the `message` variable is `null`. If it is, sets the `message` variable to the `value`. Otherwise, appends the `value` to the existing `message` with a space in between.
7. If the `key` is `-con`, sets the `consumer` variable to the `value`.
8. If the `key` is `-strm`, sets the `stream` variable to the `value`.
9. If the `key` is `-mir`, sets the `mirror` variable to the `value`.
10. If the `key` is `-pull`, parses the `value` as an integer and sets the `pullSize` variable to it.
11. If the `key` is `-mcnt`, parses the `value` as an integer and sets the `msgCount` variable to it.
12. If the `key` is `-msize`, parses the `value` as an integer and sets the `msgSize` variable to it.
13. If the `key` is `-scnt`, parses the `value` as an integer and sets the `subCount` variable to it.
14. If the `key` is `-dur`, sets the `durable` variable to the `value`.
15. If the `key` is `-buk`, sets the `bucket` variable to the `value`.
16. If the `key` is `-desc`, sets the `description` variable to the `value`.
17. If the `key` is `-deliver`, sets the `deliverSubject` variable to the `value`.
18. If the `key` is `-r`, checks if the `headers` variable is `null`. If it is, initializes it as a new `Headers` object.
19. Splits the `value` on `:` and adds the resulting key-value pair to the `headers` object.
20. If the `key` does not match any of the above cases, sets the `containedUnknown` variable to `true`.
21. The method does not have a return value.

The `handleKeyedArg` method is used to process each command line argument and set the corresponding variables based on their values.

**Method Description**

The `handleKeyedArg` method is responsible for handling command line arguments passed to the program. It accepts a `key` and a `value` as parameters. 

Based on the `key` provided, the method performs different actions. If the `key` matches one of the cases in the switch statement, the corresponding value is assigned to the appropriate variable.

For example, if the `key` is `-s`, the value is assigned to the `server` variable. Similarly, for `-sub`, the value is assigned to the `subject` variable. 

If the `key` is `-m`, the value is added to the `message` variable, either by initializing it with the provided value or by concatenating the new value with the existing one.

If the `key` is `-r`, the value is split into a header name and a header value and added to the `headers` object.

If none of the cases in the switch statement match the provided `key`, `containedUnknown` variable is set to `true`.

Overall, the `handleKeyedArg` method is responsible for parsing and assigning values to different variables based on the provided command line arguments.

![sequence diagram](./images/io_nats_examples_ExampleArgs_handleKeyedArg.png)

### public void displayBanner() 
```java
public void displayBanner() {
    if (title == null) {
        System.out.println("\nExample");
    } else {
        System.out.format("\n%s Example\n", title);
    }
    _banner("server", server);
    _banner("stream", stream);
    _banner("subject", subject);
    _banner("bucket", bucket);
    _banner("description", description);
    _banner("queue", queue);
    _banner("message", message);
    _banner("mirror", mirror);
    _banner("consumer", consumer);
    _banner("durable", durable);
    _banner("deliver", deliverSubject);
    _banner("msgCount", msgCount, msgCountUnlimitedFlag);
    _banner("msgSize", msgSize);
    _banner("subCount", subCount);
    _banner("pullSize", pullSize);
    _banner("Headers", headers == null || headers.size() == 0 ? Integer.MIN_VALUE : headers.size());
    System.out.println();
}
```
The `displayBanner` method is defined in the `ExampleArgs` class and is responsible for printing out a formatted banner based on the values of various attributes.

Here are the steps performed by the `displayBanner` method:

1. Check if the `title` attribute is null.
    - If it is null, print the default banner which says "Example".
    - If it is not null, print a formatted banner with the value of `title`.

2. Call the `_banner` method for each attribute and print a banner with its name and value. The `_banner` method is not shown in the provided code snippet, but its purpose is to format and print a banner based on the given attribute name and value.

3. Print a new line to separate the banner from the rest of the output.

The `displayBanner` method in the `ExampleArgs` class is used to print a banner with information about various parameters related to the example. 

It first checks if the `title` is null, and if so, it prints "Example" as the title using `System.out.println`. If the `title` is not null, it formats and prints the title with the value of `title`.

The method then calls the `_banner` method for several parameters and prints their values. The parameters include "server", "stream", "subject", "bucket", "description", "queue", "message", "mirror", "consumer", "durable", "deliver", "msgCount", "msgSize", "subCount", "pullSize", and "Headers". 

After printing these banner sections, the method adds a newline before returning.

![sequence diagram](./images/io_nats_examples_ExampleArgs_displayBanner.png)

### private void _banner(String label, int value, boolean unlimited) 
```java
private void _banner(String label, int value, boolean unlimited) {
    if (unlimited && (value == Integer.MAX_VALUE || value < 1)) {
        System.out.format("  %s: Unlimited\n", label);
    } else if (value > Integer.MIN_VALUE) {
        System.out.format("  %s: %s\n", label, value);
    }
}
```
The `_banner` method is defined in the `io.nats.examples.ExampleArgs` class. It takes three parameters: `label` (a string), `value` (an integer), and `unlimited` (a boolean).

Here is a step-by-step description of what the `_banner` method does based on its body:

1. It first checks if `unlimited` is `true` and if `value` is either equal to `Integer.MAX_VALUE` or less than `1`. This condition is checked using the logical AND operator (`&&`).

2. If the above condition is true, it means that `unlimited` is `true` and `value` is either equal to `Integer.MAX_VALUE` or less than `1`. In this case, the method prints a formatted string to the console using `System.out.format()`. The formatted string contains the `label` followed by the word "Unlimited" on a new line.

3. If the condition in step 1 is false, it moves to the next condition which checks if `value` is greater than `Integer.MIN_VALUE`. This is done using the greater than (`>`) operator.

4. If the above condition is true, it means that `value` is greater than `Integer.MIN_VALUE`. In this case, the method prints a formatted string to the console using `System.out.format()`. The formatted string contains the `label` followed by the `value` on a new line.

5. If both conditions in step 2 and step 4 are false, the method does nothing and returns.

The `_banner` method in the `io.nats.examples.ExampleArgs` class is used to print a banner message based on the given label, value, and unlimited flag. 

If the unlimited flag is set to true and the value is either equal to `Integer.MAX_VALUE` or less than 1, the method will print the label followed by "Unlimited".

If the value is greater than `Integer.MIN_VALUE`, the method will print the label followed by the value.

This method is used for displaying information in a formatted manner, mainly for debugging or informational purposes.

![sequence diagram](./images/io_nats_examples_ExampleArgs__banner.png)

### private static void usageThenExit(String usageString) 
```java
private static void usageThenExit(String usageString) {
    if (usageString != null) {
        System.out.println(usageString);
    }
    System.exit(-1);
}
```
The method `usageThenExit` in the class `io.nats.examples.ExampleArgs` is used to print a usage string and then exit the program.

Here is a step-by-step description of what the method is doing:

1. The method `usageThenExit` has a parameter called `usageString` of type `String`. This parameter is used to specify the usage string that should be printed.

2. The method checks if the `usageString` is not `null` using an if statement.

3. If the `usageString` is not `null`, the method prints the `usageString` using `System.out.println()`.

4. After printing the `usageString` (if it exists), the method calls `System.exit(-1)`.

5. The `System.exit(-1)` call is used to terminate the program execution and return an error code (-1 in this case) to indicate that the program has exited with an error.

The `usageThenExit` method in the `ExampleArgs` class is a static method that takes a `usageString` as a parameter. It is used to display the usage string and then exit the program with a status code of -1.

The method first checks if the `usageString` is not null. If it is not null, it prints the `usageString` to the standard output using `System.out.println`. Then, regardless of the value of `usageString`, it exits the program by calling `System.exit(-1)`.

This method is typically used to display the usage information for a command-line application and terminate the program if necessary, for example, when invalid command-line arguments are provided.

![sequence diagram](./images/io_nats_examples_ExampleArgs_usageThenExit.png)

## NatsSubDispatch

**NatsSubDispatch**

The `NatsSubDispatch` class is a public class that provides functionality for dispatching messages received from NATS subscribers.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectAndMsgCount(args, usageString);
    System.out.printf("Trying to connect to %s, and listen to %s for %d messages.\n\n", exArgs.server, exArgs.subject, exArgs.msgCount);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // dispatcher runs callback in another thread
        CountDownLatch latch = new CountDownLatch(exArgs.msgCount);
        Dispatcher d = nc.createDispatcher(msg -> {
            System.out.printf("Received message \"%s\" on subject \"%s\"\n", new String(msg.getData(), StandardCharsets.UTF_8), msg.getSubject());
            latch.countDown();
        });
        d.subscribe(exArgs.subject);
        nc.flush(Duration.ZERO);
        latch.await();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```## NatsSubQueue

**NatsSubQueue**

The `NatsSubQueue` class is a public class that represents a subscription queue in a NATS messaging system. This class provides functionality for managing and organizing multiple subscriptions within a queue. It allows subscribers to receive messages from the queue in a round-robin fashion, ensuring that each subscriber gets an equal share of the messages.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectQueueAndMsgCount(args, usageString);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        Subscription sub = nc.subscribe(exArgs.subject, exArgs.queue);
        nc.flush(Duration.ofSeconds(5));
        System.out.println();
        for (int i = 0; i < exArgs.msgCount; i++) {
            Message msg = sub.nextMessage(Duration.ofHours(1));
            System.out.printf("Received message \"%s\" on subject \"%s\"\n", new String(msg.getData(), StandardCharsets.UTF_8), msg.getSubject());
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```## NatsPub

**NatsPub**

The `NatsPub` class is a public class that serves as a publishing mechanism for the NATS messaging system. It provides functionality to publish messages to NATS channels/topics.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectAndMessage(args, usageString);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, false))) {
        String hdrNote = exArgs.hasHeaders() ? " with " + exArgs.headers.size() + " header(s)" : "";
        System.out.printf("\nPublishing '%s' to '%s'%s, server is %s\n\n", exArgs.message, exArgs.subject, hdrNote, exArgs.server);
        nc.publish(NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(exArgs.message, StandardCharsets.UTF_8).build());
        nc.flush(Duration.ofSeconds(5));
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsPub` class is a main entry point for the program. Here is a step-by-step description of what it does:

1. It receives an array of `String` arguments `args` as a parameter.
2. It expects the `args` array to contain a subject and a message, and stores them in an `ExampleArgs` object called `exArgs`. It uses the `ExampleUtils.expectSubjectAndMessage` method to extract the subject and the message from the `args` array.
3. It creates a new NATS connection using the `Nats.connect` method, passing in the results of `ExampleUtils.createExampleOptions(exArgs.server, false)` as the connection options. It creates example options for the NATS connection using the server from the `exArgs` object and sets the `noEcho` option to `false`.
4. It creates a string `hdrNote` that represents a note about the presence of headers in the `exArgs` object. If the `exArgs` object has headers, it appends the number of headers to the note.
5. It prints a formatted string to the console using `System.out.printf`. The string contains the message to be published, the subject it is published to, the `hdrNote` note, and the server the NATS connection is using.
6. It publishes the message to the NATS subject using the `nc.publish` method. It builds a `NatsMessage` object using the `NatsMessage.builder()` method and sets its subject, headers, and data properties using the corresponding properties of the `exArgs` object. The message data is encoded using the UTF-8 character set.
7. It flushes the NATS connection using the `nc.flush` method, setting a timeout of 5 seconds.
8. If an exception occurs during the execution of the method, it catches the exception and prints its stack trace using `e.printStackTrace()`.

The `main` method in the class `io.nats.examples.NatsPub` is responsible for publishing a message to a NATS server. 

The method first expects a subject and a message as command-line arguments, which are extracted using the `ExampleUtils.expectSubjectAndMessage` method. It then establishes a connection to the NATS server using the provided server URL.

Next, it checks if there are any headers provided in the command-line arguments and displays the number of headers if present.

After printing the details of the message to be published, the method uses the connection to publish the message. It constructs a `NatsMessage` object with the provided subject, headers, and message data in UTF-8 encoding, and publishes it to the NATS server using the `publish` method.

Finally, the method flushes any buffered messages from the connection within a timeout of 5 seconds, and catches and prints any exception that may occur during the execution.

In summary, this method is a standalone program that allows users to publish a message to a NATS server, and it handles the necessary setup, publishing, and error handling.

![sequence diagram](./images/io_nats_examples_NatsPub_main.png)

## ConnectTime

**ConnectTime**

The `ConnectTime` class is an example that demonstrates how to build a listener to track connect time. It provides usage instructions and supports various authentication methods such as TLS, challenge response authentication using a private key file, JWT/NKey authentication using user credentials file, and user/pass/token authentication via URL.
### public static Options createOptions(String server) throws Exception 
```java
public static Options createOptions(String server) throws Exception {
    Options.Builder builder = new Options.Builder().server(server).connectionTimeout(Duration.ofSeconds(5)).pingInterval(Duration.ofSeconds(10)).reconnectWait(Duration.ofSeconds(1)).maxReconnects(-1).traceConnection();
    builder = builder.connectionListener((conn, type) -> System.out.println("Status change " + type));
    builder = builder.errorListener(new ErrorListener() {

        @Override
        public void slowConsumerDetected(Connection conn, Consumer consumer) {
            System.out.println("NATS connection slow consumer detected");
        }

        @Override
        public void exceptionOccurred(Connection conn, Exception exp) {
            System.out.println("NATS connection exception occurred");
            exp.printStackTrace();
        }

        @Override
        public void errorOccurred(Connection conn, String error) {
            System.out.println("NATS connection error occurred " + error);
        }
    });
    if (System.getenv("NATS_NKEY") != null && System.getenv("NATS_NKEY") != "") {
        AuthHandler handler = new ExampleAuthHandler(System.getenv("NATS_NKEY"));
        builder.authHandler(handler);
    } else if (System.getenv("NATS_CREDS") != null && System.getenv("NATS_CREDS") != "") {
        builder.authHandler(Nats.credentials(System.getenv("NATS_CREDS")));
    }
    return builder.build();
}
```
## Method: createOptions(String server)

This method is used to create and configure an instance of the `Options` class. The `Options` class is part of the NATS Java library and is used to configure the behavior of NATS connections.

### Step 1: Initialize the `Options.Builder` object

```java
Options.Builder builder = new Options.Builder()
    .server(server)
    .connectionTimeout(Duration.ofSeconds(5))
    .pingInterval(Duration.ofSeconds(10))
    .reconnectWait(Duration.ofSeconds(1))
    .maxReconnects(-1)
    .traceConnection();
```

- Initializes a new `Options.Builder` object.
- Sets the server address using the provided `server` parameter.
- Sets the connection timeout to 5 seconds.
- Sets the ping interval to 10 seconds.
- Sets the reconnect wait time to 1 second.
- Sets the maximum number of reconnects to -1 (unlimited).
- Enables connection tracing.

### Step 2: Set the connection and error listeners

```java
builder = builder.connectionListener((conn, type) -> System.out.println("Status change " + type));
builder = builder.errorListener(new ErrorListener() {
    // Implement error listener methods
});
```

- Sets a connection listener that prints a status change message when any connection state changes occur.
- Sets an error listener using an anonymous class that implements the `ErrorListener` interface. This class defines behavior for slow consumer detection, exceptions, and errors that occur during the NATS connection.

### Step 3: Configure authentication (optional)

```java
if (System.getenv("NATS_NKEY") != null && System.getenv("NATS_NKEY") != "") {
    AuthHandler handler = new ExampleAuthHandler(System.getenv("NATS_NKEY"));
    builder.authHandler(handler);
} else if (System.getenv("NATS_CREDS") != null && System.getenv("NATS_CREDS") != "") {
    builder.authHandler(Nats.credentials(System.getenv("NATS_CREDS")));
}
```

- Checks if the `NATS_NKEY` environment variable is set and not empty. If true, creates an instance of `ExampleAuthHandler` with the value of `NATS_NKEY` and sets it as the authentication handler for the NATS connection.
- Otherwise, checks if the `NATS_CREDS` environment variable is set and not empty. If true, creates a NATS credential authentication handler using the value of `NATS_CREDS` and sets it as the authentication handler for the NATS connection.

### Step 4: Build and return the `Options` object

```java
return builder.build();
```

- Builds the `Options` object using the configured settings and authentication handler.
- Returns the built `Options` object.

The `Options` object can then be used to create a NATS connection with the desired configuration options.

The `createOptions` method in the `io.nats.examples.ConnectTime` class is responsible for creating and configuring an instance of the `Options` class for connecting to a NATS server. 

Here's a breakdown of what the method does:

1. Create a new `Options.Builder` object.
2. Set the NATS server address using the `server` parameter.
3. Set the connection timeout duration to 5 seconds using `connectionTimeout`.
4. Set the ping interval duration to 10 seconds using `pingInterval`.
5. Set the reconnect wait duration to 1 second using `reconnectWait`.
6. Set the maximum number of reconnect attempts to -1 (infinite) using `maxReconnects`.
7. Enable tracing of the connection using `traceConnection`.
8. Set a connection listener that will print the status change using `connectionListener`.
9. Set an error listener that will handle slow consumer detection, exceptions, and connection errors using `errorListener`.
10. Check if the `NATS_NKEY` environment variable is set and not empty. If true, create an `ExampleAuthHandler` with the value of `NATS_NKEY` and set it as the authentication handler using `authHandler`.
11. If the `NATS_NKEY` environment variable is not set or empty, check if the `NATS_CREDS` environment variable is set and not empty. If true, create a NATS credentials object with the value of `NATS_CREDS` and set it as the authentication handler using `authHandler`.
12. Build and return the `Options` object using `builder.build()`.

![sequence diagram](./images/io_nats_examples_ConnectTime_createOptions.png)

### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String server = ExampleUtils.getServer(args);
    try {
        System.out.println();
        System.out.printf("Timing connect time to %s.\n", server);
        System.out.println();
        Options options = createOptions(server);
        long start = System.nanoTime();
        Connection nc = Nats.connect(options);
        long end = System.nanoTime();
        double seconds = ((double) (end - start)) / 1_000_000_000.0;
        System.out.printf("Connect time to %s was %.3f seconds\n", server, seconds);
        nc.close();
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method defined in the `ConnectTime` class is performing the following steps:

1. It receives a command-line argument `args` which contains the server information.
2. It retrieves the server information from `args` using the `getServer` method of the `ExampleUtils` class.
3. It prints a blank line to separate the output and then prints a formatted string indicating the timing of connect time to the server.
4. It creates an `Options` object using the `createOptions` method, passing the retrieved server information as a parameter.
5. It gets the current time using `System.nanoTime()` and assigns it to the variable `start` to measure the start time of the connection.
6. It establishes a connection to the server using the `Nats.connect()` method and assigns the connection object to the variable `nc`.
7. It gets the current time again using `System.nanoTime()` and assigns it to the variable `end` to measure the end time of the connection.
8. It calculates the connect time in seconds by subtracting the start time from the end time, dividing the result by 1 billion, and casting it to a double.
9. It prints a formatted string indicating the connect time to the server.
10. It closes the connection using the `close()` method of the `Connection` object.
11. If any exception occurs during the execution of the above steps, it catches the exception and prints the stack trace.

The `main` method in class `io.nats.examples.ConnectTime` is responsible for measuring and printing the connect time to a NATS server. It takes a server address as an argument and creates options for connecting to the server. It then measures the time taken to establish a connection using `System.nanoTime()`, calculates the duration in seconds, and prints the connect time to the specified server. Finally, it closes the connection and handles any exceptions that may occur.

![sequence diagram](./images/io_nats_examples_ConnectTime_main.png)

## ExampleUtils

**ExampleUtils**

The `ExampleUtils` class is a public class that provides utility methods for various operations. It serves as a collection of helper methods that can be used by software engineers to simplify common tasks and improve code reusability. The class encapsulates a set of functionality that can be easily accessed and utilized in different parts of a software project.
### public static Options createExampleOptions(String server, boolean allowReconnect, ErrorListener el, ConnectionListener cl) 
```java
public static Options createExampleOptions(String server, boolean allowReconnect, ErrorListener el, ConnectionListener cl) {
    if (el == null) {
        el = new ErrorListener() {
        };
    }
    Options.Builder builder = new Options.Builder().server(server).connectionTimeout(Duration.ofSeconds(5)).pingInterval(Duration.ofSeconds(10)).reconnectWait(Duration.ofSeconds(1)).connectionListener(cl).errorListener(el);
    if (!allowReconnect) {
        builder = builder.noReconnect();
    } else {
        builder = builder.maxReconnects(-1);
    }
    if (System.getenv("NATS_NKEY") != null && System.getenv("NATS_NKEY") != "") {
        AuthHandler handler = null;
        try {
            handler = new ExampleAuthHandler(System.getenv("NATS_NKEY"));
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
        builder.authHandler(handler);
    } else if (System.getenv("NATS_CREDS") != null && System.getenv("NATS_CREDS") != "") {
        builder.authHandler(Nats.credentials(System.getenv("NATS_CREDS")));
    }
    return builder.build();
}
```
### Method: createExampleOptions

##### Description:
This method is used to create and configure an instance of the Options class. The Options class is from the NATS Java Client library, and it provides various configuration options for connecting to a NATS server.

##### Parameters:
- **server:** A string representing the server URL to connect to.
- **allowReconnect:** A boolean indicating whether automatic reconnection to the server is allowed.
- **el:** An instance of the ErrorListener interface, used for handling error events.
- **cl:** An instance of the ConnectionListener interface, used for handling connection events.

##### Return Type:
- An instance of the Options class.

##### Steps:

1. Check if `el` is null. If it is null, create a new anonymous implementation of the ErrorListener interface.
2. Create a new instance of the Options.Builder class.
3. Set the server URL using the `server` parameter.
4. Set the connection timeout to 5 seconds using the `connectionTimeout` method of the Duration class.
5. Set the ping interval to 10 seconds using the `pingInterval` method of the Duration class.
6. Set the reconnect wait time to 1 second using the `reconnectWait` method of the Duration class.
7. Set the connection listener using the `connectionListener` method and the `cl` parameter.
8. Set the error listener using the `errorListener` method and the previously created error listener object.
9. Check if `allowReconnect` is false. If it is false, disable automatic reconnection using the `noReconnect` method of the Options.Builder class.
10. If `allowReconnect` is true, set the maximum number of reconnect attempts to -1 (unlimited) using the `maxReconnects` method of the Options.Builder class.
11. Check if the environment variable `NATS_NKEY` is set and not empty.
12. If `NATS_NKEY` is set and not empty:
   1. Create a new instance of the ExampleAuthHandler class using the value of the `NATS_NKEY` environment variable.
   2. Set the authentication handler using the `authHandler` method and the created ExampleAuthHandler object.
13. If `NATS_NKEY` is not set or empty, check if the environment variable `NATS_CREDS` is set and not empty.
14. If `NATS_CREDS` is set and not empty, set the authentication handler using the `authHandler` method and the `Nats.credentials` method with the value of the `NATS_CREDS` environment variable.
15. Finally, build the Options object using the `build` method of the Options.Builder class and return it.

The `createExampleOptions` method in the `ExampleUtils` class is a static method that creates and returns an instance of the `Options` class with custom configuration.

The method takes the following parameters:

- `server` (String): The NATS server URL
- `allowReconnect` (boolean): Specifies whether or not the NATS client should attempt to automatically reconnect to the server if the connection is lost
- `el` (ErrorListener): An optional error listener implementation
- `cl` (ConnectionListener): An optional connection listener implementation

The method first checks if an `ErrorListener` is provided. If not, it creates a default `ErrorListener`. It then creates a new `Options.Builder` object and sets various configuration options such as the server URL, connection timeout, ping interval, and reconnect wait.

Depending on the value of `allowReconnect`, the method either enables or disables automatic reconnection by calling the `noReconnect()` or `maxReconnects(-1)` methods respectively.

The method then checks if a `NATS_NKEY` environment variable is set. If so, it creates an instance of the `ExampleAuthHandler` class using the value of the `NATS_NKEY` environment variable and sets it as the authentication handler for the `Options.Builder`.

If the `NATS_NKEY` environment variable is not set, the method checks if a `NATS_CREDS` environment variable is set. If so, it creates an authentication handler using the `Nats.credentials()` method and sets it as the authentication handler for the `Options.Builder`.

Finally, the method calls the `build()` method on the `Options.Builder` to create and return the final `Options` object with the configured settings.

![sequence diagram](./images/io_nats_examples_ExampleUtils_createExampleOptions.png)

### public static ExampleArgs optionalServer(String[] args, String usageString) 
```java
public static ExampleArgs optionalServer(String[] args, String usageString) {
    ExampleArgs ea = new ExampleArgs(args, null, usageString);
    if (ea.containedUnknown) {
        usage(usageString);
    }
    return ea;
}
```
The `optionalServer` method, defined in the `ExampleUtils` class in the `io.nats.examples` package, takes two parameters: `args` of type `String[]` and `usageString` of type `String`. This method returns an instance of the `ExampleArgs` class.

Here is a step-by-step description of what the `optionalServer` method does:

1. Create a new object of the `ExampleArgs` class, using the `args` and `null` values as parameters. Assign the new object to the variable `ea`.
   ```java
   ExampleArgs ea = new ExampleArgs(args, null, usageString);
   ```

2. Check if the `containedUnknown` variable of the `ea` object is `true`.
   ```java
   if (ea.containedUnknown) {
   ```

3. If the `containedUnknown` variable is indeed `true`, call the `usage` method (presumably defined elsewhere) and pass the `usageString` parameter.
   ```java
   usage(usageString);
   ```

4. Return the `ea` object.
   ```java
   return ea;
   ```

The optionalServer method in the ExampleUtils class takes an array of String arguments and a usageString as inputs. It creates an instance of ExampleArgs using the given arguments and the usageString. If the ExampleArgs object contains unknown arguments, it calls the usage method with the usageString. Finally, it returns the ExampleArgs object.

![sequence diagram](./images/io_nats_examples_ExampleUtils_optionalServer.png)

### public static ExampleArgs expectSubjectAndMessage(String[] args, String usageString) 
```java
public static ExampleArgs expectSubjectAndMessage(String[] args, String usageString) {
    ExampleArgs ea = new ExampleArgs(args, ExampleArgs.Trail.MESSAGE, usageString);
    if (ea.containedUnknown || ea.message == null) {
        usage(usageString);
    }
    return ea;
}
```
The method `expectSubjectAndMessage` is a static method defined in the `ExampleUtils` class. It takes two parameters: an array of strings `args` and a string `usageString`. 

1. It creates a new instance of `ExampleArgs` by passing `args`, `ExampleArgs.Trail.MESSAGE`, and `usageString` as parameters. 

2. It checks if the new instance of `ExampleArgs` (`ea`) contains any unknown values or if the `message` variable is null. If either of these conditions is true, it calls the `usage` method with `usageString` as a parameter. 

3. Finally, it returns the instance of `ExampleArgs` (`ea`). 

Note: The `usage` method is not defined in the given code snippet, so its functionality is not described here.

The `expectSubjectAndMessage` method is a static method defined in the `io.nats.examples.ExampleUtils` class. It takes two parameters: `args` (an array of strings) and `usageString` (a string). 

The purpose of this method is to expect a subject and a message as arguments and return an `ExampleArgs` object. 

Here's how it works:

1. It creates an `ExampleArgs` object `ea` by passing the `args`, `ExampleArgs.Trail.MESSAGE`, and `usageString` parameters to its constructor.
2. It checks if the `ea` object contains any unknown elements (`ea.containedUnknown`) or if the `message` property of `ea` is null. If either of these conditions is true, it calls a `usage` method with the `usageString` parameter.
3. Finally, it returns the `ea` object.

Overall, this method validates the arguments and returns an `ExampleArgs` object if the arguments are as expected. Otherwise, it displays the usage instructions by calling the `usage` method.

![sequence diagram](./images/io_nats_examples_ExampleUtils_expectSubjectAndMessage.png)

### public static ExampleArgs expectSubjectAndMsgCount(String[] args, String usageString) 
```java
public static ExampleArgs expectSubjectAndMsgCount(String[] args, String usageString) {
    ExampleArgs ea = new ExampleArgs(args, ExampleArgs.Trail.COUNT, usageString);
    if (ea.containedUnknown || ea.msgCount < 1) {
        usage(usageString);
    }
    return ea;
}
```
The `expectSubjectAndMsgCount` method, defined in the `ExampleUtils` class in the `io.nats.examples` package, expects two parameters: `args` of type `String[]` and `usageString` of type `String`.

Here is a step-by-step description of what the method does based on its body:

1. Create a new `ExampleArgs` object called `ea` by calling the constructor of `ExampleArgs` with `args`, `ExampleArgs.Trail.COUNT`, and `usageString` as parameters. The `ExampleArgs` class is assumed to have a constructor that takes these parameters.

2. Check if the `ea` object contains any unknown elements (i.e., `containedUnknown` is true) or if the `msgCount` field of `ea` is less than 1.

3. If either of the above conditions is true, call the `usage` method (assumed to be a static method in the `ExampleUtils` class) and pass `usageString` as a parameter.

4. Finally, return the `ea` object.

The purpose of this method seems to be to validate the `args` parameter and ensure that it contains a valid `msgCount` value. If any issues are found, the `usage` method is called to display the usage instructions. The method returns the validated `ExampleArgs` object.

The method `expectSubjectAndMsgCount` is a static method defined in the class `io.nats.examples.ExampleUtils` that takes in two parameters: an array of strings `args` and a string `usageString`. 

This method is used to validate and retrieve the subject and message count from the command line arguments. It creates an instance of `ExampleArgs` using the `args` array and sets the `Trail` to `COUNT`. 

It then performs two checks: 
1. It checks if there are any unknown arguments or options passed in the `args` array, and if so, it sets the `containedUnknown` flag to true. 
2. It also checks if the message count (`msgCount`) is less than 1, and if so, it assumes that the message count is not provided correctly. 

If either of these checks fails, it calls the `usage` method with the `usageString` parameter to display the correct usage information. 

Finally, it returns the created `ExampleArgs` instance.

![sequence diagram](./images/io_nats_examples_ExampleUtils_expectSubjectAndMsgCount.png)

### public static ExampleArgs expectSubjectQueueAndMsgCount(String[] args, String usageString) 
```java
public static ExampleArgs expectSubjectQueueAndMsgCount(String[] args, String usageString) {
    ExampleArgs ea = new ExampleArgs(args, ExampleArgs.Trail.COUNT, usageString);
    if (ea.containedUnknown || ea.msgCount < 1) {
        usage(usageString);
    }
    return ea;
}
```
The `expectSubjectQueueAndMsgCount` method is a static method defined in the class `io.nats.examples.ExampleUtils`. Here is a step-by-step description of what this method does based on its body:

1. It takes two parameters, `args` (an array of strings) and `usageString` (a string).
2. It creates a new instance of the `ExampleArgs` class, passing `args`, `ExampleArgs.Trail.COUNT`, and `usageString` as arguments to the constructor. This `ExampleArgs` class is likely a custom class that handles command-line arguments parsing.
3. It checks if the `containedUnknown` flag is set to `true` or if `msgCount` (a property of the `ExampleArgs` instance) is less than 1.
4. If either of the above conditions is true, it calls the `usage` method, passing `usageString` as an argument. The `usage` method is not defined in the given code snippet, but it is likely a method that prints a usage message or throws an exception to indicate invalid input.
5. Finally, it returns the `ExampleArgs` instance.

In summary, the `expectSubjectQueueAndMsgCount` method takes an array of strings and a usage string, creates an instance of the `ExampleArgs` class, checks for any unknown arguments or an invalid message count, and returns the `ExampleArgs` instance.

The `expectSubjectQueueAndMsgCount` method in the `ExampleUtils` class is a utility method that takes in an array of strings `args` and a `usageString` as parameters. 

The method creates an `ExampleArgs` object `ea` by passing the `args` and `ExampleArgs.Trail.COUNT` to its constructor. It then checks if the `ea` object contains any unknown parameters or if the `msgCount` field of `ea` is less than 1. If either of these conditions is true, the `usage` method is called with the `usageString` as a parameter.

Finally, the method returns the `ea` object.

Overall, this method is used to validate the input parameters and return an `ExampleArgs` object that contains the validated parameters.

![sequence diagram](./images/io_nats_examples_ExampleUtils_expectSubjectQueueAndMsgCount.png)

### public static void sleep(long millis) 
```java
public static void sleep(long millis) {
    try {
        if (millis > 0) {
            Thread.sleep(millis);
        }
    } catch (InterruptedException e) {
        // ignore
    }
}
```
The `sleep` method defined in the `io.nats.examples.ExampleUtils` class is used to pause the execution flow of a program for a specified amount of time.

Here is a step-by-step description of what the `sleep` method does based on its body:

1. The `sleep` method accepts a single parameter `millis`, which represents the amount of time in milliseconds to sleep.

2. Inside the method, there is a try-catch block to handle any potential interruptions that may occur during the sleep.

3. The code checks if the `millis` parameter is greater than 0. This check is done to prevent unnecessary sleep when the provided time is not positive.

4. If `millis` is greater than 0, the method calls `Thread.sleep(millis)` to pause the execution of the current thread for the specified number of milliseconds.

5. If an interruption occurs while the thread is sleeping, an `InterruptedException` is thrown.

6. The catch block catches the `InterruptedException` and simply ignores it. This means that if an interruption occurs, the method will not take any action and continue execution without raising any exceptions.

7. After the try-catch block, the method finishes and returns control to the calling code.

By using this `sleep` method, software engineers can introduce delays in their code when necessary, such as waiting for external resources to become available or for synchronization purposes.

The `sleep` method, defined in the `io.nats.examples.ExampleUtils` class, is used to pause the execution of a program for a specified number of milliseconds. The method takes in a `long` parameter `millis` which represents the number of milliseconds to sleep. 

Inside the method, an `if` condition is used to check if `millis` is greater than 0. If it is, the method uses the `Thread.sleep` method to pause the execution of the program for the specified number of milliseconds. 

If the sleep is interrupted while waiting, an `InterruptedException` may occur. However, this exception is caught and ignored, meaning that the sleep will simply be interrupted without throwing an error.

Overall, the `sleep` method allows for the intentional pausing of a program's execution for a specified period of time.

![sequence diagram](./images/io_nats_examples_ExampleUtils_sleep.png)

### public static void sleepRandom(long millis) 
```java
public static void sleepRandom(long millis) {
    try {
        Thread.sleep(ThreadLocalRandom.current().nextLong(millis));
    } catch (InterruptedException e) {
        // ignore
    }
}
```
The `sleepRandom` method in the `io.nats.examples.ExampleUtils` class is used to pause the execution of a thread for a random amount of time specified in milliseconds.

Here is a step-by-step description of what the method does:

1. The method takes in a single parameter `millis`, which represents the number of milliseconds for which the thread should be paused.
2. Inside the method, a call is made to `ThreadLocalRandom.current().nextLong(millis)`. This generates a random long value between 0 (inclusive) and `millis` (exclusive).
3. The `Thread.sleep()` method is then called with the generated random value as the argument. This causes the current thread to pause for the specified amount of time.
4. If the thread is interrupted while sleeping, the `InterruptedException` is caught and ignored.

Overall, the purpose of the `sleepRandom` method is to introduce a random delay in the execution of the thread. This can be useful in scenarios where you want to simulate unpredictable or variable processing times.

The `sleepRandom` method defined in the `io.nats.examples.ExampleUtils` class is used to introduce a random delay in the execution of a thread for a specified amount of time. 

The method accepts a parameter `millis`, which represents the maximum number of milliseconds that the thread should sleep for. The method uses `ThreadLocalRandom.current().nextLong(millis)` to generate a random number less than `millis`, which is then used as the argument to `Thread.sleep()`. 

This method is often used in example code or testing scenarios where a random delay is required to simulate real-world conditions or to introduce variability in the execution timing.

![sequence diagram](./images/io_nats_examples_ExampleUtils_sleepRandom.png)

### public static String randomString(int length) 
```java
public static String randomString(int length) {
    StringBuilder sb = new StringBuilder();
    while (sb.length() < length) {
        sb.append(Long.toHexString(ThreadLocalRandom.current().nextLong()));
    }
    return sb.substring(0, length);
}
```
The `randomString` method, defined in the `io.nats.examples.ExampleUtils` class, generates a random string of a specified length.

Here is a step-by-step description of what the method does:

1. Create a new `StringBuilder` object called `sb` to store the generated random string.

2. Enter a loop that continues until the length of the generated string (`sb`) is equal to the specified length.

3. Inside the loop, call the `nextLong` method of `ThreadLocalRandom.current()` to generate a random `long` value.

4. Convert the generated `long` value to a hexadecimal representation using the `Long.toHexString` method.

5. Append the hexadecimal representation of the generated `long` value to the `sb` object using the `append` method of `StringBuilder`.

6. Repeat steps 3-5 until the length of the generated string is equal to the specified length.

7. After the loop, return a substring of the generated string, starting from index 0 and ending at the specified length.

In conclusion, the `randomString` method generates a random string of the desired length by appending hexadecimal representations of random `long` values to a `StringBuilder` object until the desired length is reached.

The `randomString` method in the `ExampleUtils` class generates a random string of a specified length. 

Here's how it works:

1. Create an empty `StringBuilder` object to store the random string.
2. Repeat the following steps until the length of the string in the `StringBuilder` reaches the specified length:
   a. Generate a random `long` value using `ThreadLocalRandom.current().nextLong()`.
   b. Convert the random `long` value to a hexadecimal string using `Long.toHexString()`.
   c. Append the hexadecimal string to the `StringBuilder`.
3. Once the length of the `StringBuilder` is equal to the specified length, return a substring of the `StringBuilder` containing the first `length` characters. This ensures that the final random string has the correct length.

Overall, this method provides a convenient way to generate random strings of a specific length.

![sequence diagram](./images/io_nats_examples_ExampleUtils_randomString.png)

## NatsSub

**NatsSub**

The `NatsSub` class is a public class that represents a subscriber in a NATS messaging system. It allows listening to messages published on specific subjects and handling them accordingly. This class provides functionality for subscribing, unsubscribing, and handling received messages. It is used in software applications to interact with the NATS messaging system and process incoming messages efficiently.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectAndMsgCount(args, usageString);
    System.out.printf("\nTrying to connect to %s, and listen to %s for %d messages.\n\n", exArgs.server, exArgs.subject, exArgs.msgCount);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        Subscription sub = nc.subscribe(exArgs.subject);
        nc.flush(Duration.ofSeconds(5));
        for (int i = 0; i < exArgs.msgCount; i++) {
            Message msg = sub.nextMessage(Duration.ofHours(1));
            System.out.printf("\nMessage Received [%d]\n", (i + 1));
            if (msg.hasHeaders()) {
                System.out.println("  Headers:");
                for (String key : msg.getHeaders().keySet()) {
                    for (String value : msg.getHeaders().get(key)) {
                        System.out.printf("    %s: %s\n", key, value);
                    }
                }
            }
            System.out.printf("  Subject: %s\n  Data: %s\n", msg.getSubject(), new String(msg.getData(), StandardCharsets.UTF_8));
        }
    } catch (Exception exp) {
        System.err.println(exp);
    }
}
```
The `main` method defined in the `io.nats.examples.NatsSub` class performs the following steps:

1. Parses the command-line arguments using the `ExampleUtils.expectSubjectAndMsgCount` method and assigns the result to the `exArgs` variable.
2. Prints a formatted string indicating the server connection details and the subject to listen to for a certain number of messages.
3. Attempts to establish a connection to the NATS server using the `Nats.connect` method with the options provided by `ExampleUtils.createExampleOptions`.
4. Subscribes to the subject specified in the `exArgs` variable using the `subscribe` method of the `Connection` object, and assigns the result to the `sub` variable.
5. Calls `flush` on the connection object with a timeout duration of 5 seconds, ensuring that all pending messages are sent before proceeding.
6. Enters a loop that iterates `exArgs.msgCount` times.
7. Retrieves the next message from the subscription using the `nextMessage` method of the `Subscription` object, with a timeout duration of 1 hour.
8. Prints a formatted string indicating the order of the received message.
9. If the message has headers, prints each header key-value pair.
10. Prints the subject and data of the received message, decoding the data using `StandardCharsets.UTF_8`.
11. Catches any exceptions that occur during the execution of the method and prints the exception message to the standard error output.

The `main` method in the `NatsSub` class is responsible for connecting to a NATS server, subscribing to a specific subject, and receiving a specified number of messages. 

It starts by parsing the command line arguments using `ExampleUtils.expectSubjectAndMsgCount` method and printing the connection details. 

Then, it establishes a connection to the NATS server using `Nats.connect` and creates a subscription for the specified subject using `nc.subscribe`.

After that, it waits for the specified number of messages, using `sub.nextMessage`, and processes each message by printing its index, header (if any), subject, and data.

If any exception occurs during the process, it is caught, and the error message is printed.

![sequence diagram](./images/io_nats_examples_NatsSub_main.png)

## NatsReqFuture

**NatsReqFuture**

The `NatsReqFuture` class is a public class that allows software engineers to work with NATS request futures. It provides methods and functionality for managing request futures in the NATS messaging system.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectAndMessage(args, usageString);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, false))) {
        String hdrNote = exArgs.hasHeaders() ? " with " + exArgs.headers.size() + " header(s)," : "";
        System.out.printf("\nRequesting '%s' on %s,%s server is %s\n\n", exArgs.message, exArgs.subject, hdrNote, exArgs.server);
        Future<Message> replyFuture = nc.request(NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(exArgs.message, StandardCharsets.UTF_8).build());
        Message reply = replyFuture.get(5, TimeUnit.SECONDS);
        System.out.printf("\nReceived reply '%s' on subject '%s'\n\n", new String(reply.getData(), StandardCharsets.UTF_8), reply.getSubject());
        if (reply.hasHeaders()) {
            System.out.println("  Headers:");
            for (String key : reply.getHeaders().keySet()) {
                for (String value : reply.getHeaders().get(key)) {
                    System.out.printf("    %s: %s\n", key, value);
                }
            }
        }
    } catch (Exception e) {
        System.err.println(e);
    }
}
```
The `main` method in the `NatsReqFuture` class performs the following steps:

1. It expects command line arguments for the subject and message to send. These arguments are captured and processed using the `ExampleUtils.expectSubjectAndMessage` method.

2. It creates a connection to a NATS server using the server information from the command line arguments. The connection is automatically closed at the end of the try block using a try-with-resources statement.

3. It generates a header note based on whether the command line arguments contain headers. This note indicates the number of headers received.

4. It prints a formatted message to the console indicating the subject, message, header note, and server information.

5. It constructs a `NatsMessage` object using the subject, headers, and message from the command line arguments. The message is encoded using UTF-8.

6. It sends the request using the `nc.request` method, passing the `NatsMessage` object. This method returns a `Future` that represents the reply for the request.

7. It waits for the reply using the `replyFuture.get` method with a timeout of 5 seconds. This method blocks until the reply is received or the timeout is exceeded.

8. It prints a formatted message to the console indicating the received reply data and the subject it was received on.

9. If the reply message contains headers, it prints each header key-value pair to the console.

10. If any exception occurs during the execution of the above steps, it catches it and prints the exception to the console.

The `main` method in the `io.nats.examples.NatsReqFuture` class is a program entry point that demonstrates how to make a request over a NATS connection and handle the response using a future.

Within the method:

1. It expects the subject and message as command-line arguments using the `ExampleUtils.expectSubjectAndMessage` method and stores them in `exArgs`.
2. It creates a NATS connection using `ExampleUtils.createExampleOptions` with the server information from `exArgs`.
3. It prints a formatted message indicating the request details, including the message, subject, and an optional note about headers.
4. It sends the request using `nc.request` method and stores the future response message in `replyFuture`.
5. It waits for the response message for a maximum of 5 seconds using `replyFuture.get`.
6. It prints a formatted message indicating the received reply and the subject it was received on.
7. If the reply has headers, it prints the headers key-value pairs.
8. If any exception occurs during the execution, it prints the error to the standard error output.

![sequence diagram](./images/io_nats_examples_NatsReqFuture_main.png)

## ExampleAuthHandler

**ExampleAuthHandler**

The `ExampleAuthHandler` class is a public class that implements the `AuthHandler` interface. It provides functionality for authentication handling.
### public byte[] sign(byte[] nonce) 
```java
public byte[] sign(byte[] nonce) {
    try {
        return this.nkey.sign(nonce);
    } catch (GeneralSecurityException | IOException | NullPointerException ex) {
        return null;
    }
}
```
## Method Sign - Description

The `sign` method is a public method defined in the `ExampleAuthHandler` class, located in the `io.nats.examples` package. This method takes a byte array `nonce` as input and returns a byte array.

Here is a step-by-step description of what this method is doing:

1. The method starts by wrapping its logic in a `try-catch` block to handle potential exceptions.
2. It attempts to invoke the `sign` method on the `nkey` object, passing the `nonce` as an argument.
3. If the invocation is successful, the method returns the byte array result generated by the `sign` method.
4. If any exception of type `GeneralSecurityException`, `IOException`, or `NullPointerException` occurs during the invocation, the catch block is executed.
5. In the catch block, a `null` value is returned to indicate an error or failure in signing the `nonce`.
6. Finally, the method terminates its execution.

Please note that the details of the `sign` method implementation are not provided in the given code snippet. The behavior and functionality of the `sign` method depend on the implementation of the `nkey` object and the specific cryptographic signing algorithm it uses.

The `sign` method in the `ExampleAuthHandler` class is responsible for generating a digital signature for a given nonce. It takes in a byte array representing the nonce and uses an underlying `nkey` object to sign the nonce using a cryptographic algorithm. If the signing process encounters any exceptions such as `GeneralSecurityException`, `IOException`, or `NullPointerException`, it will return `null`.

![sequence diagram](./images/io_nats_examples_ExampleAuthHandler_sign.png)

## NatsReq

**NatsReq**

The `NatsReq` class is a public class that represents a request made to the NATS messaging system. This class provides functionalities for creating and handling request messages.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleUtils.expectSubjectAndMessage(args, usageString);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, false))) {
        String hdrNote = exArgs.hasHeaders() ? " with " + exArgs.headers.size() + " header(s)," : "";
        System.out.printf("\nRequesting '%s' on %s,%s server is %s\n\n", exArgs.message, exArgs.subject, hdrNote, exArgs.server);
        Message reply = nc.request(NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(exArgs.message, StandardCharsets.UTF_8).build(), Duration.ofSeconds(5));
        if (reply == null) {
            System.out.printf("\nNo reply received for subject '%s'\n\n", exArgs.subject);
        } else {
            System.out.printf("\nReceived reply '%s' on subject '%s'\n\n", new String(reply.getData(), StandardCharsets.UTF_8), reply.getSubject());
            if (reply.hasHeaders()) {
                System.out.println("  Headers:");
                for (String key : reply.getHeaders().keySet()) {
                    for (String value : reply.getHeaders().get(key)) {
                        System.out.printf("    %s: %s\n", key, value);
                    }
                }
            }
        }
    } catch (Exception e) {
        System.err.println(e);
    }
}
```
The `main` method in class `io.nats.examples.NatsReq` is responsible for making a request to a NATS server and handling the response. 

Here is a step-by-step description of what the method does based on its body:

1. The method expects command line arguments `args` and a usage string `usageString` to be passed when it is called.

2. It calls the `ExampleUtils.expectSubjectAndMessage` method, passing in the `args` and `usageString`, to obtain an instance of `ExampleArgs` which contains the subject and message to be used in the request.

3. It creates a NATS connection `nc` by calling `Nats.connect` and passing in the result of `ExampleUtils.createExampleOptions` method, which creates options for connecting to the NATS server specified in `exArgs.server`.

4. It constructs a header note `hdrNote` based on whether `exArgs` has headers or not.

5. It uses `System.out.printf` to print a message indicating the request details, including the message, subject, header note, and server.

6. It makes a request to the NATS server by calling `nc.request` with a `NatsMessage` object. The `NatsMessage` object is constructed using `exArgs.subject`, `exArgs.headers`, `exArgs.message`, and the character encoding `StandardCharsets.UTF_8`.

7. It waits for a reply from the NATS server for a maximum of 5 seconds. If no reply is received within the timeout, it uses `System.out.printf` to print a message indicating that no reply was received for the specified subject.

8. If a reply is received, it uses `System.out.printf` to print the received reply and the subject it was received on.

9. If the reply has headers, it uses `System.out.println` to print a message indicating that there are headers in the reply.

10. It iterates over the keys of the reply headers and for each key, it iterates over the values associated with that key and uses `System.out.printf` to print the key-value pair.

11. If any Exception occurs during the execution of the method, it catches the `Exception` and uses `System.err.println` to print the error message.

Overall, the `main` method is responsible for making a request to a NATS server, handling the response, and printing the relevant details to the console.

The `main` method in the `NatsReq` class is responsible for sending a request to a NATS server and receiving its reply. 

Here's a breakdown of what the method does:

1. Parses the command-line arguments to determine the subject and message to send.
2. Establishes a connection to the NATS server.
3. Prints a message indicating the request details, including the subject, message, and optional headers.
4. Sends the request using the `nc.request` method and waits for a reply for a maximum of 5 seconds.
5. If no reply is received within the timeout period, a message is printed indicating that no reply was received.
6. If a reply is received, it is printed along with the subject it was received on.
7. If the reply includes headers, they are printed as well.
8. If any exception occurs during the execution, it is caught and an error message is printed.

![sequence diagram](./images/io_nats_examples_NatsReq_main.png)

## ReportNoResponders

**ReportNoResponders**

The `ReportNoResponders` class is a public class that provides functionality for generating a report on the absence of responders. It is designed to be utilized by software engineers in order to generate these reports efficiently.
### public static void main(String[] args) throws IOException 
```java
public static void main(String[] args) throws IOException {
    // without new option
    Options options = new Options.Builder().server(Options.DEFAULT_URL).build();
    try (Connection nc = Nats.connect(options)) {
        CompletableFuture<Message> future = nc.request("no-one-is-listening", null);
        try {
            future.get();
        } catch (Exception e) {
            System.out.println(e);
        }
    } catch (Exception e) {
        System.out.println(e);
    }
    // new option
    options = new Options.Builder().server(Options.DEFAULT_URL).reportNoResponders().build();
    try (Connection nc = Nats.connect(options)) {
        CompletableFuture<Message> future = nc.request("no-one-is-listening", null);
        try {
            future.get();
        } catch (Exception e) {
            System.out.println(e);
        }
    } catch (Exception e) {
        System.out.println(e);
    }
}
```
The `main` method in the `io.nats.examples.ReportNoResponders` class performs the following steps:

1. Creates an instance of the `Options` class with the default server URL and without the "reportNoResponders" option.
2. Establishes a connection to the NATS server using the options created in step 1.
3. Creates a `CompletableFuture` object, `future`, by sending a request to the NATS server with the subject "no-one-is-listening" and no payload.
4. Tries to retrieve the message received as a response by calling `future.get()`.
    - If an exception is thrown during the retrieval, it is caught and the exception is printed to the console.
5. Closes the connection to the NATS server.
6. Creates a new instance of the `Options` class with the default server URL and the "reportNoResponders" option enabled.
7. Establishes a new connection to the NATS server using the updated options.
8. Repeats steps 3-5 using the new connection and the updated options.

Overall, this `main` method demonstrates how to use the NATS Java client library to send a request and handle the case when no responder is listening to the specified subject. It showcases the difference in behavior between connecting to the server with and without the "reportNoResponders" option.

The method `main` in class `io.nats.examples.ReportNoResponders` is used to demonstrate how to use the NATS Java client library to send a request message to a NATS server and handle the case where no responders are available to handle the request.

The method first creates an instance of `Options` with the default NATS server URL. It then establishes a connection to the NATS server using the created options.

Next, it creates a `CompletableFuture` to represent the response to the request message. The method then sends a request message with the subject "no-one-is-listening" and no payload using the `nc.request` method. It attempts to retrieve the response by calling `future.get()`, which will block until a response is received or a timeout occurs.

If an exception is caught during the retrieval of the response, it is printed to the console. The connection to the NATS server is then closed in a try-with-resources block.

The method is then called again with a new set of options, this time using the `reportNoResponders` option. This option instructs the NATS server to send a message to the client if no responders are available to handle the request.

The same steps as before are repeated to send a request message and retrieve the response. Any exceptions that occur are printed to the console.

In summary, this method demonstrates how to use the NATS Java client library to send a request message and handle the case where no responders are available, both with and without the `reportNoResponders` option.

![sequence diagram](./images/io_nats_examples_ReportNoResponders_main.png)

## NatsPubMany

**NatsPubMany**

# NatsPubMany

This class is an example of publishing many messages. It provides functionality to publish multiple messages using the NATS messaging system.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Core Publish Many Messages", args, usageString).defaultSubject("example-subject").defaultMessage("hello").defaultMsgCount(10).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, false))) {
        String hdrNote = exArgs.hasHeaders() ? " with " + exArgs.headers.size() + " header(s)" : "";
        System.out.printf("\nPublishing %d x '%s' to '%s'%s, server is %s\n\n", exArgs.msgCount, exArgs.message, exArgs.subject, hdrNote, exArgs.server);
        for (int i = 0; i < exArgs.msgCount; i++) {
            // simulating real timing
            sleep(ThreadLocalRandom.current().nextLong(500));
            nc.publish(NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(exArgs.message + " # " + i, StandardCharsets.UTF_8).build());
            nc.flush(Duration.ofSeconds(5));
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsPubMany` class is responsible for publishing multiple messages to a NATS server. Here is a step-by-step description of what the method does:

1. The method begins by parsing the command-line arguments using the `ExampleArgs` class. It creates an `ExampleArgs` object using the builder pattern and provides default values for the subject, message, and message count.
2. The method then tries to establish a connection to the NATS server using the `Nats.connect` method. It uses the `ExampleUtils.createExampleOptions` method to create the appropriate connection options from the provided command-line arguments.
3. If the connection is successfully established, the method proceeds to print a message indicating the number of messages to be published, the message content, the subject, and the number of headers (if any). It also prints the server details.
4. Next, a loop is initiated to publish the specified number of messages. Within the loop, each iteration is delayed by a randomly generated time (500 milliseconds or less) to simulate real timing.
5. Each message is published using the `publish` method of the `Connection` object. The message subject, headers, and data are specified using an `NatsMessage` builder pattern.
6. After publishing each message, the `flush` method is called with a timeout duration of 5 seconds to ensure that the message is sent to the NATS server before proceeding to the next iteration.
7. If an exception occurs during the execution of the method, it is caught and the stack trace is printed.

In summary, the `main` method sets up a connection to a NATS server, publishes a specified number of messages with a delay between each publication, and handles any exceptions that occur during the process.

The `main` method in the `NatsPubMany` class is responsible for publishing multiple messages to a NATS server. 

It first parses the command line arguments using the `ExampleArgs` class. These arguments allow the user to specify the subject, message, message count, and server URL.

After establishing a connection to the NATS server, the method prints out the details of the publishing operation, including the message count, message content, subject, and number of headers (if any).

Then, a loop is executed for the specified message count. Within each iteration, the method simulates a random delay, publishes a message with the given subject and headers, and flushes the connection to ensure that the message is sent.

If any exception occurs during the process, it is caught and the stack trace is printed.

![sequence diagram](./images/io_nats_examples_NatsPubMany_main.png)

