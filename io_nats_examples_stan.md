# io.nats.examples.stan
![class diagram](./images/io_nats_examples_stan.png)
## StanRandom

**StanRandom**

The `StanRandom` class is a public class that provides functionality related to generating random numbers.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String server = "help";
    if (args.length == 1) {
        server = args[0];
    } else if (args.length == 0) {
        server = Options.DEFAULT_URL;
    }
    if (server.equals("help")) {
        usage();
        return;
    }
    try {
        Options options = new Options.Builder().server(server).noReconnect().build();
        Connection nc = Nats.connect(options);
        Future<Message> replyFuture = nc.request("stan.random", null);
        Message reply = replyFuture.get();
        System.out.printf("The next stan-random number is %s\n", new String(reply.getData(), StandardCharsets.UTF_8));
        nc.close();
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method in the `StanRandom` class is responsible for executing the following steps:

1. Set the default value of the `server` variable to "help".

2. Check if the `args` array has a length of 1. If true, assign the value of the first argument to the `server` variable.

3. If the `args` array has a length of 0, assign the value of `Options.DEFAULT_URL` to the `server` variable.

4. Check if the `server` variable is equal to "help". If true, call the `usage()` method and return from the `main` method.

5. Create an `Options` object with a specified server and no reconnection settings.

6. Establish a connection to the NATS server using the specified options.

7. Send a request with the subject "stan.random" and a null payload to the NATS server. Store the future result in the `replyFuture` variable.

8. Retrieve the actual reply message by calling `get()` on the `replyFuture` object.

9. Print the message's payload as a string using UTF-8 encoding.

10. Close the NATS connection.

11. If any exception is caught during the execution, print the stack trace.

The `main` method in class `io.nats.examples.stan.StanRandom` is used to request a random number from a `stan.random` topic using the NATS messaging system. 
 
- It takes a command-line argument for the NATS server address, if provided.
- If the server address is not provided, it uses the default URL from the `Options` class.
- If the server address is set to "help", it displays the usage information.
- It creates a connection to the NATS server using the specified server address.
- It sends a request to the `stan.random` topic for a random number and waits for the reply.
- Once the reply is received, it prints the random number to the console.
- Finally, it closes the NATS connection. If any exception occurs during this process, it prints the stack trace.

![sequence diagram](./images/io_nats_examples_stan_StanRandom_main.png)

## StanExit

**StanExit**

`StanExit` is a public class that represents an exit in a virtual environment. It provides functionality for managing and handling exits within the environment. This class can be utilized by software engineers to simulate the behavior of exits and incorporate them into their applications.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String server = "help";
    if (args.length == 1) {
        server = args[0];
    } else if (args.length == 0) {
        server = Options.DEFAULT_URL;
    }
    if (server.equals("help")) {
        usage();
        return;
    }
    try {
        Options options = new Options.Builder().server(server).noReconnect().build();
        Connection nc = Nats.connect(options);
        Future<Message> replyFuture = nc.request("stan.exit", null);
        Message reply = replyFuture.get();
        System.out.printf("I asked stan to exit without confirmation, he replied \"%s\"\n", new String(reply.getData(), StandardCharsets.UTF_8));
        replyFuture = nc.request("stan.exit", "confirm".getBytes(StandardCharsets.UTF_8));
        reply = replyFuture.get();
        System.out.printf("I asked stan to exit with confirmation, he replied \"%s\"\n", new String(reply.getData(), StandardCharsets.UTF_8));
        nc.close();
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```## Stan

**Stan**

The `Stan` class is a public class that represents an entity in a software system. It encapsulates certain functionalities and attributes related to the entity.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String server = "help";
    if (args.length == 1) {
        server = args[0];
    } else if (args.length == 0) {
        server = Options.DEFAULT_URL;
    }
    if (server.equals("help")) {
        usage();
        return;
    }
    try {
        SecureRandom random = new SecureRandom();
        CompletableFuture<Void> latch = new CompletableFuture<>();
        Options options = new Options.Builder().server(server).noReconnect().build();
        Connection nc = Nats.connect(options);
        Dispatcher d = nc.createDispatcher((msg) -> {
            String reply = "";
            boolean exit = false;
            switch(msg.getSubject()) {
                case "stan.time":
                    reply = LocalTime.now().toString();
                    break;
                case "stan.random":
                    reply = String.valueOf(random.nextInt());
                    break;
                case "stan.exit":
                    if ("confirm".equals(new String(msg.getData(), StandardCharsets.UTF_8))) {
                        reply = "exiting";
                        exit = true;
                    } else {
                        reply = "you have to confirm the exit";
                    }
                    break;
            }
            nc.publish(msg.getReplyTo(), reply.getBytes(StandardCharsets.UTF_8));
            if (exit) {
                try {
                    nc.flush(Duration.ZERO);
                    latch.complete(null);
                } catch (TimeoutException e) {
                    e.printStackTrace();
                }
            }
        });
        d.subscribe("stan.time");
        d.subscribe("stan.random");
        d.subscribe("stan.exit");
        nc.flush(Duration.ZERO);
        System.out.println("Stan is listening...");
        latch.get();
        System.out.println("Stan is exiting ...");
        nc.close();
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method in the `io.nats.examples.stan.Stan` class can be described as follows:

1. The method starts by initializing the `server` variable with the value "help".
2. It checks the length of the `args` array to determine if any command-line arguments were provided.
3. If only one argument was provided, the value is assigned to the `server` variable.
4. If no arguments were provided, the `server` variable is assigned the value of `Options.DEFAULT_URL`.
5. If the value of the `server` variable is "help", the `usage` method is called and the method returns.
6. Inside a try-catch block, the method proceeds with the execution.
7. It creates a `SecureRandom` object and a `CompletableFuture` object called `latch`.
8. It creates an `Options` object using the `server` value, disabling reconnection.
9. It establishes a `Connection` to the NATS server using the `Options` object.
10. It creates a `Dispatcher` object associated with the NATS connection, using a lambda function to define the message handling logic.
11. Inside the lambda function, the method checks the subject of the message and performs different actions accordingly:
    - If the subject is "stan.time", it sets the reply message to the current time.
    - If the subject is "stan.random", it sets the reply message to a random integer.
    - If the subject is "stan.exit", it checks the content of the message data. If it is "confirm", it sets the reply message to "exiting" and sets the `exit` variable to true. Otherwise, it sets the reply message to "you have to confirm the exit".
12. It publishes the reply message to the reply-to subject specified in the incoming message.
13. If the `exit` variable is true, it attempts to flush the connection to ensure all messages are sent and completes the `latch` object.
14. It subscribes to the subjects "stan.time", "stan.random", and "stan.exit" using the `Dispatcher` object.
15. It flushes the connection to ensure all subscriptions are registered with the NATS server.
16. It prints "Stan is listening..." to the console.
17. It waits for the `latch` object to complete, effectively blocking the method until the `exit` condition is triggered.
18. It prints "Stan is exiting ..." to the console.
19. It closes the NATS connection.
20. Finally, any exceptions that occur during the execution are caught and printed to the console.

The `main` method in the `io.nats.examples.stan.Stan` class establishes a connection to the NATS server and sets up a dispatcher to handle incoming messages. It listens for three different subjects: "stan.time", "stan.random", and "stan.exit". 

When a message is received, the method determines the appropriate response based on the subject. If the subject is "stan.time", the current local time is returned as a reply. If the subject is "stan.random", a random number is generated and returned as a reply. If the subject is "stan.exit" and the message data is "confirm", the method replies with "exiting" and triggers a cleanup process to close the connection to the NATS server.

After setting up the dispatcher and subscribing to the relevant subjects, the method waits for incoming messages using a CompletableFuture latch. Once the latch is completed, indicating that the "stan.exit" message with "confirm" has been received, the method prints a "Stan is exiting..." message, flushes any pending messages to the server, and closes the connection.

If any exception occurs during the process, it is caught and printed to the console.

![sequence diagram](./images/io_nats_examples_stan_Stan_main.png)

## StanTime

**StanTime**

`StanTime` is a public class that represents a specific point in time. It provides methods and functionalities for manipulating and managing time-related operations. It can be used in software applications to handle time-based computations and tasks.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String server = "help";
    if (args.length == 1) {
        server = args[0];
    } else if (args.length == 0) {
        server = Options.DEFAULT_URL;
    }
    if (server.equals("help")) {
        usage();
        return;
    }
    try {
        Options options = new Options.Builder().server(server).noReconnect().build();
        Connection nc = Nats.connect(options);
        Future<Message> replyFuture = nc.request("stan.time", null);
        Message reply = replyFuture.get();
        System.out.printf("The time where stan is, is \"%s\"\n", new String(reply.getData(), StandardCharsets.UTF_8));
        nc.close();
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```