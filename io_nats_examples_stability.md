# io.nats.examples.stability
![class diagram](./images/io_nats_examples_stability.png)
## StabilitySub

**StabilitySub**

The `StabilitySub` class is a public class that represents a stability subsystem in a software system. It is responsible for handling stability-related functionalities and ensuring the stability of the overall system. This class provides various methods and properties to monitor and manage stability issues, such as identifying and resolving performance bottlenecks, managing resources efficiently, and handling errors and exceptions effectively. With the `StabilitySub` class, software engineers can implement and maintain a robust and stable software system.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String subject;
    String server;
    long nullCount = 0;
    long messageCount = 0;
    long payloadCount = 0;
    long restarts = 0;
    if (args.length == 2) {
        server = args[0];
        subject = args[1];
    } else if (args.length == 1) {
        server = Options.DEFAULT_URL;
        subject = args[0];
    } else {
        usage();
        return;
    }
    Instant start = Instant.now();
    System.out.println("Running stability subscriber for indefinite test, ctrl-c to cancel...\n");
    while (true) {
        try {
            Options options = new Options.Builder().server(server).noReconnect().build();
            Connection nc = Nats.connect(options);
            Subscription sub = nc.subscribe(subject);
            try {
                while (true) {
                    // receive as long as we can
                    Message msg = sub.nextMessage(Duration.ofHours(1));
                    if (msg == null) {
                        nullCount++;
                    } else if (msg.getData() != null) {
                        payloadCount += msg.getData().length;
                    }
                    messageCount++;
                    if (messageCount != 0 && messageCount % 100_000 == 0) {
                        Instant finish = Instant.now();
                        System.out.printf("Running for %s\n", Duration.between(start, finish).toString().substring(2).replaceAll("(\\d[HMS])(?!$)", "$1 ").toLowerCase());
                        System.out.printf("Received %s messages.\n", NumberFormat.getIntegerInstance().format(messageCount));
                        System.out.printf("Received %s payload bytes.\n", Utils.humanBytes(payloadCount));
                        System.out.printf("Received %s null messages.\n", NumberFormat.getIntegerInstance().format(nullCount));
                        System.out.printf("Restarted %s times.\n", NumberFormat.getIntegerInstance().format(restarts));
                        System.out.printf("Current memory usage is %s / %s / %s free/total/max\n", Utils.humanBytes(Runtime.getRuntime().freeMemory()), Utils.humanBytes(Runtime.getRuntime().totalMemory()), Utils.humanBytes(Runtime.getRuntime().maxMemory()));
                        System.out.println();
                    }
                }
            } catch (Exception exp) {
                System.out.println("Exception from running connection, creating a new one.");
                exp.printStackTrace();
                System.out.println("Reconnecting...");
                System.out.println();
            }
            restarts++;
        } catch (Exception exp) {
            System.out.println("Exception connecting, exiting...");
            exp.printStackTrace();
            System.exit(-1);
        }
    }
}
```
The `main` method in the `StabilitySub` class performs the following steps:

1. It takes in command line arguments `args` representing the server and subject.
2. It initializes and assigns values to the variables `subject` and `server` based on the number of command line arguments.
3. If the number of command line arguments is neither 2 nor 1, it calls the `usage()` method and returns.
4. It initializes the variable `start` with the current time.
5. It prints a message indicating that the stability subscriber is running indefinitely and can be cancelled using `ctrl-c`.
6. It enters an infinite loop.
7. Inside the loop, it attempts to establish a connection to the NATS server using the provided server URL.
8. It creates a subscription on the provided subject.
9. Inside a nested loop, it continuously receives messages from the subscription.
10. For each received message:
  - If the message is `null`, it increments the `nullCount` variable.
  - If the message contains data, it increments the `payloadCount` variable by the length of the data.
  - It increments the `messageCount` variable.
  - If the number of received messages is a multiple of 100,000, it prints the current statistics including the duration, number of messages, payload bytes, null messages, restarts, and memory usage.
11. If an exception occurs during the inner loop, it prints an error message, prints the stack trace, and continues to the next iteration of the outer loop.
12. After the inner loop, it increments the `restarts` variable.
13. If an exception occurs outside the inner loop, it prints an error message, prints the stack trace, and exits the program with status code -1.

Note: The method does not provide the implementation of the `usage()` method or any other methods/classes used within the `main` method.

The `main` method in the `StabilitySub` class is a Java program that runs a stability subscriber for an indefinite test. This program connects to a NATS server and subscribes to a specified subject. It then continuously receives messages from the subscription and performs certain calculations and print statements periodically. If any exceptions occur during the connection or message receiving process, the program will create a new connection and continue. The program will keep running until it is manually stopped.

![sequence diagram](./images/io_nats_examples_stability_StabilitySub_main.png)

## StabilityPub

**StabilityPub**

The `StabilityPub` class is a public class that is designed to provide stability functionality. It incorporates various methods and attributes to ensure stable performance and reliability in software applications. This class can be utilized by software engineers to enhance the stability of their projects and mitigate potential issues.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String subject;
    String server;
    int msgSize;
    long messageCount = 0;
    long payloadCount = 0;
    if (args.length == 3) {
        server = args[0];
        subject = args[1];
        msgSize = Integer.parseInt(args[2]);
    } else if (args.length == 2) {
        server = Options.DEFAULT_URL;
        subject = args[0];
        msgSize = Integer.parseInt(args[1]);
    } else {
        usage();
        return;
    }
    try {
        Options options = new Options.Builder().server(server).noReconnect().build();
        Connection nc = Nats.connect(options);
        Instant start = Instant.now();
        byte[] payload = new byte[msgSize];
        System.out.println("Running stability publisher for indefinite test, ctrl-c to cancel...\n");
        while (true) {
            nc.publish(subject, payload);
            payloadCount += msgSize;
            messageCount++;
            // This is a long running test, we are going to try for a message rate around
            // 10,000/sec not a lot but ok for wifi/slow consumers, the main point
            // is to run a long time and be able to watch memory/stability over time
            if (messageCount != 0 && messageCount % 1_000 == 0) {
                nc.flush(Duration.ofSeconds(30));
                try {
                    Thread.sleep(100);
                } catch (Exception exp) {
                    // ignore it
                }
            }
            if (messageCount != 0 && messageCount % 100_000 == 0) {
                Instant finish = Instant.now();
                System.out.printf("Running for %s\n", Duration.between(start, finish).toString().substring(2).replaceAll("(\\d[HMS])(?!$)", "$1 ").toLowerCase());
                System.out.printf("Sent %s messages.\n", NumberFormat.getIntegerInstance().format(messageCount));
                System.out.printf("Sent %s payload bytes.\n", Utils.humanBytes(payloadCount));
                System.out.printf("Current memory usage is %s / %s / %s free/total/max\n", Utils.humanBytes(Runtime.getRuntime().freeMemory()), Utils.humanBytes(Runtime.getRuntime().totalMemory()), Utils.humanBytes(Runtime.getRuntime().maxMemory()));
                System.out.println();
            }
        }
    } catch (Exception exp) {
        exp.printStackTrace();
        System.exit(-1);
    }
}
```
The `main` method in the `StabilityPub` class is performing the following steps:

1. Declare variables: `subject`, `server`, `msgSize`, `messageCount`, and `payloadCount`.

2. Check the `args` array length:
   - If `args` length is 3, assign `args[0]` to `server`, `args[1]` to `subject`, and convert `args[2]` to an integer and assign it to `msgSize`.
   - If `args` length is 2, assign the default value `Options.DEFAULT_URL` to `server`, `args[0]` to `subject`, and convert `args[1]` to an integer and assign it to `msgSize`.
   - If `args` length is neither 3 nor 2, call the `usage()` method (not provided in the code snippet) and return from the method.

3. Create an instance of `Options` using the `Builder` class with the specified `server` value, and disable reconnection.

4. Establish a connection to the NATS server using the `Options` created.

5. Get the current time using `Instant.now()` and assign it to `start`.

6. Create a byte array called `payload` with the size of `msgSize`.

7. Print a message indicating that the stability publisher is running indefinitely.

8. Start a loop that runs indefinitely.

9. Inside the loop:
   - Publish the `payload` to the specified `subject` using the `nc.publish()` method.
   - Increment `payloadCount` by the size of `msgSize`.
   - Increment `messageCount` by 1.

10. Check if `messageCount` is not zero and is divisible by 1,000:
    - Flush the connection using `nc.flush()` with a timeout of 30 seconds.
    - Sleep for 100 milliseconds.

11. Check if `messageCount` is not zero and is divisible by 100,000:
    - Get the current time using `Instant.now()` and assign it to `finish`.
    - Print the elapsed time since `start`.
    - Print the number of messages sent.
    - Print the total payload size sent.
    - Print the current memory usage (free, total, max).

12. Catch any exception that occurs and print the stack trace.
13. Exit the program with a status code of -1.

The `main` method in the `StabilityPub` class is a Java entry point for running a stability test for publishing messages to a NATS server. 

The method takes in command line arguments to specify the NATS server, the subject to publish to, and the size of messages to publish. If the correct number of arguments is not provided, the `usage()` method is called to display the expected format and the method returns.

Inside the method, a NATS connection is established using the provided server information. A `payload` byte array is created with the specified message size.

A loop is then started to continuously publish messages to the specified subject. With each iteration, the payload size and message count are updated. Additionally, every 1,000 messages published, the connection is flushed and a small sleep of 100 milliseconds is introduced.

Furthermore, every 100,000 messages published, the duration of the test, number of messages sent, payload size of sent messages, and current memory usage are printed to the console.

If any exception occurs during execution, it is printed and the program exits with a status of -1.

![sequence diagram](./images/io_nats_examples_stability_StabilityPub_main.png)

