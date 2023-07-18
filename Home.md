# io.nats.client.utils
![class diagram](./images/io_nats_client_utils.png)
## CoverageServerPool

**CoverageServerPool**

The `CoverageServerPool` class is a concrete implementation of the `ServerPool` interface. It is used for testing purposes to set properties and call the builder in the `Options` class.
## CloseOnUpgradeAttempt

**CloseOnUpgradeAttempt**

This `CloseOnUpgradeAttempt` class is a public class that extends the `SocketDataPort` class. It is designed to handle the closing of a socket connection when an upgrade attempt is made.
## RunProxy

**RunProxy**

The RunProxy class is a public class that implements the Runnable interface. It is a quick proxy server implementation used for testing purposes.
### @Override
public void run() 
```java
@Override
public void run() {
    try {
        runImpl();
    } catch (IOException ex) {
        throw new UncheckedIOException(ex);
    }
}
```
The `run` method in the `io.nats.client.utils.RunProxy` class can be described as follows:

1. This method is an implementation of the `run` method from the `Runnable` interface and is marked with the `@Override` annotation.
2. The method begins by defining a `try` block.
3. Inside the `try` block, the `runImpl` method is called. It is assumed that this method contains the actual logic that needs to be executed.
4. If an `IOException` is thrown during the execution of the `runImpl` method, the method catches it.
5. Inside the `catch` block, a new `UncheckedIOException` is created with the caught `IOException` as the cause of the exception.
6. Finally, the `UncheckedIOException` is thrown, indicating that an exception occurred during the execution of the `runImpl` method.

The `run` method in the `RunProxy` class of the `io.nats.client.utils` package is an overridden method that implements the `Runnable` interface. This method internally calls the `runImpl` method, which performs the actual logic of the execution. If any `IOException` occurs during the execution, it catches the exception and throws it as an `UncheckedIOException`. Overall, the `run` method is responsible for executing a specific set of instructions and handling any potential IO errors that may occur.

![sequence diagram](./images/io_nats_client_utils_RunProxy_run.png)

### private void runImpl() throws IOException 
```java
private void runImpl() throws IOException {
    while (true) {
        Socket client = server.accept();
        executor.submit(() -> proxy(client));
    }
}
```
The `runImpl` method in the `RunProxy` class is used to continuously accept new client connections and spawn a separate thread to handle each connection. Here is a step-by-step description of what the method is doing:

1. The method sets up an infinite loop using the `while (true)` construct.
2. Inside the loop, it waits for a new client connection by calling the `accept()` method on the `server` socket object. This method blocks until a client connection is established.
3. Once a client connection is established, the method proceeds to the next line.
4. It creates a new `Socket` object named `client` to represent the established client connection.
5. The method then uses an `executor` object, which is likely an instance of the `ExecutorService` interface, to submit a new task to be executed in a separate thread.
6. The submitted task is a lambda expression defined as `() -> proxy(client)`. This lambda expression represents the code to be executed in the separate thread. It invokes the `proxy` method, passing the `client` socket object as an argument.
7. The `executor` is responsible for managing threads and executing tasks concurrently. It will ensure that the submitted task is executed asynchronously while the `runImpl` method continues to the next iteration of the loop.
8. Once the task is submitted, the loop repeats, waiting for the next client connection.

In summary, each time the `runImpl` method is called, it sets up a loop that continuously accepts client connections. It spawns a new thread to handle each connection by submitting a task to an executor. This design allows the server to handle multiple client connections concurrently.

The `runImpl` method defined in the `io.nats.client.utils.RunProxy` class is responsible for running a server that accepts client connections and handles them concurrently.

Here's what the method does:

1. The method starts an infinite loop using the `while (true)` construct.
2. Within the loop, it waits for a client to connect to the server by calling the `accept` method on the `server` instance of `Socket`. This method will block until a client connection is made.
3. Once a client connection is established, a new thread is created and submitted to an executor using the `executor.submit()` method. This allows multiple client connections to be handled simultaneously.
4. The submitted task is a lambda expression that invokes the `proxy` method, passing the connected `client` socket as an argument. The `proxy` method likely handles the actual communication with the client.
5. The loop continues to accept new client connections, repeating the process.

In summary, the `runImpl` method sets up a server to listen for client connections, and for each connection, it spawns a new thread to handle the client's requests. This enables concurrent processing of multiple client connections.

![sequence diagram](./images/io_nats_client_utils_RunProxy_runImpl.png)

### private void proxy(Socket client) 
```java
private void proxy(Socket client) {
    Socket remote;
    try {
        remote = handshake(client);
        if (null == remote) {
            return;
        }
    } catch (Exception ex) {
        System.err.println("Failure to establish a proxy:");
        ex.printStackTrace(System.err);
        try {
            client.close();
        } catch (Exception ignored) {
        }
        return;
    }
    executor.submit(() -> transferTo(remote, client, "remote -> client"));
    executor.submit(() -> transferTo(client, remote, "client -> remote"));
}
```
The `proxy` method is a private method defined in the `io.nats.client.utils.RunProxy` class. This method takes a `Socket` object named `client` as a parameter.

Here is a step-by-step description of what this method is doing:

1. The method starts by declaring a `Socket` object named `remote`.

2. Inside a try-catch block, a handshake operation is performed by calling the `handshake` method and passing the `client` socket as a parameter. The result of the handshake operation is assigned to the `remote` variable. If the `remote` variable is `null`, the method returns, indicating a failure to establish a proxy.

3. If an exception occurs during the handshake operation, an error message is printed to the standard error stream and the exception stack trace is also printed. Then, the `client` socket is closed, and the method returns.

4. If the handshake is successful and the `remote` variable is not `null`, the method continues execution.

5. The method then submits two tasks to an executor. These tasks are implemented as lambda expressions and use the `transferTo` method to transfer data between the `remote` and `client` sockets.

6. The first task transfers data from the `remote` socket to the `client` socket. The method provides a description of this transfer as "remote -> client".

7. The second task transfers data from the `client` socket to the `remote` socket. The method provides a description of this transfer as "client -> remote".

8. The method does not wait for the completion of these tasks and returns immediately.

In summary, the `proxy` method establishes a proxy connection by performing a handshake operation between the `client` socket and a remote socket. If the handshake is successful, it submits two tasks to an executor to transfer data between the two sockets. The method does not wait for the completion of these tasks and returns.

The `proxy` method is a private method defined in the `RunProxy` class, belonging to the `io.nats.client.utils` package. 

This method takes a `Socket` object named `client` as its parameter.

The purpose of this method is to establish a proxy connection between a client and a remote server. It starts by performing a handshake with the client using the `handshake` method, which returns a `Socket` object named `remote`. 

If the `remote` socket is null, indicating a failure in the handshake process, the method returns and terminates. Otherwise, it submits two tasks to an executor (implemented as a thread pool) - one for transferring data from the remote server to the client, and another for transferring data from the client to the remote server. 

These tasks are executed concurrently and run in separate threads, allowing bi-directional communication between the client and the remote server.

If an exception occurs during the handshake process or while transferring data, an error message is printed to the error stream, and the client socket is closed.

![sequence diagram](./images/io_nats_client_utils_RunProxy_proxy.png)

### private void transferTo(Socket from, Socket to, String description) 
```java
private void transferTo(Socket from, Socket to, String description) {
    try {
        InputStream in = from.getInputStream();
        OutputStream out = to.getOutputStream();
        // Really inefficient!
        while (true) {
            int ch = in.read();
            if (ch < 0) {
                return;
            }
            out.write(ch);
        }
    } catch (Exception ex) {
        System.err.println("Failure to forward data (" + description + "):");
        ex.printStackTrace(System.err);
    }
}
```
The `transferTo` method in the `RunProxy` class is used to transfer data from one socket to another. This method takes in three parameters: `from`, `to`, and `description`.

1. The `from` parameter represents the socket from which the data will be read.
2. The `to` parameter represents the socket to which the data will be written.
3. The `description` parameter is an optional string that describes the purpose of the transfer.

The method starts by creating an input stream (`in`) from the `from` socket and an output stream (`out`) from the `to` socket.

Next, there is a while loop that continues indefinitely. 

Inside the loop, it reads a single character (`ch`) from the input stream. If the value of `ch` is less than 0, it means the end of the stream has been reached, so the method returns, indicating that the transfer is complete.

Otherwise, it writes the character `ch` to the output stream.

If any exception occurs during the transfer, it is caught and handled. The method prints an error message indicating the failure to forward the data and prints the stack trace of the exception.

Overall, the `transferTo` method is a simple and potentially inefficient way to transfer data from one socket to another. It reads a single character at a time from the `from` socket and writes it to the `to` socket until the end of the stream is reached.

The `transferTo` method, defined in the `RunProxy` class of the `io.nats.client.utils` package, is responsible for transferring data between two sockets (`from` and `to`). The method takes three parameters: `from` (the source socket), `to` (the destination socket), and `description` (a string describing the operation).

Inside the method, it creates input and output streams to read from the source socket and write to the destination socket, respectively. It then starts a loop to read data from the input stream byte by byte. If the read byte is less than zero, it means there is no more data to read, so the loop is exited.

Each byte read is immediately written to the output stream, effectively transferring the data from the source socket to the destination socket. This transfer process continues until there is no more data to read.

If any exception occurs during the transfer process, an error message is printed to the standard error stream, indicating the failure to forward data along with the provided description. The stack trace of the exception is also printed for debugging purposes.

![sequence diagram](./images/io_nats_client_utils_RunProxy_transferTo.png)

### private Socket handshake(Socket client) throws IOException 
```java
private Socket handshake(Socket client) throws IOException {
    String line = getLatin1Line(client.getInputStream());
    Matcher matcher = REQUEST_LINE_PATTERN.matcher(line);
    if (!matcher.matches()) {
        System.err.println("proxy received unexpected request line=" + line);
        return null;
    }
    if (!"CONNECT".equalsIgnoreCase(matcher.group(1))) {
        System.err.println("Unsupported method='" + matcher.group(1) + "'");
        client.getOutputStream().write("HTTP/1.0 405 Method Not Allowed\r\nContent-Length: 0\r\n\r\n".getBytes(UTF_8));
        return null;
    }
    while (true) {
        line = getLatin1Line(client.getInputStream());
        if (null == line) {
            System.err.println("Premature close...");
            return null;
        }
        if ("".equals(line)) {
            break;
        }
    }
    String remoteHost = matcher.group(2);
    int remotePort = Integer.parseInt(matcher.group(3));
    Socket remote;
    try {
        remote = new Socket();
        remote.setTcpNoDelay(true);
        remote.setReceiveBufferSize(2 * 1024 * 1024);
        remote.setSendBufferSize(2 * 1024 * 1024);
        remote.connect(new InetSocketAddress(remoteHost, remotePort));
        remote = new Socket(remoteHost, remotePort);
    } catch (Exception ex) {
        System.err.println("Remote connect to " + remoteHost + ":" + remotePort + " failed:");
        ex.printStackTrace(System.err);
        client.getOutputStream().write("HTTP/1.0 400 Bad Connection\r\nContent-Length: 0\r\n\r\n".getBytes(UTF_8));
        return null;
    }
    client.getOutputStream().write("HTTP/1.0 200 OK\r\n\r\n".getBytes(UTF_8));
    return remote;
}
```
The `handshake()` method in the `RunProxy` class is used to establish a connection between the client and the remote server using the HTTP CONNECT method.

1. The method starts by reading a line from the input stream of the `client` socket using the `getLatin1Line()` method.
2. It then creates a `Matcher` object by matching the regular expression pattern defined in the `REQUEST_LINE_PATTERN` against the line obtained in the previous step.
3. If the line does not match the pattern, an error message is printed and `null` is returned.
4. If the method in the HTTP request line is not "CONNECT", an error message is printed, a response with HTTP status code 405 (Method Not Allowed) is sent back to the client, and `null` is returned.
5. The method then enters a loop to read lines from the input stream until a blank line is encountered. These lines are not processed, they are simply skipped.
6. The remote host and port are extracted from the matched groups in the regular expression pattern.
7. A new `Socket` object is created and configured with TCP options and buffer sizes.
8. An attempt is made to connect the remote socket to the remote host and port specified.
9. If the connection is unsuccessful, an error message is printed, a response with HTTP status code 400 (Bad Connection) is sent back to the client, and `null` is returned.
10. If the connection is successful, a response with HTTP status code 200 (OK) is sent back to the client, and the remote socket is returned.

The `handshake` method in the `RunProxy` class is a private method that takes a `Socket` object as input and performs a handshake process with the client. 

Here is a breakdown of what the method does:

1. Reads the request line from the client's input stream using the `getLatin1Line` method.
2. Checks if the request line matches the expected pattern defined in the `REQUEST_LINE_PATTERN`.
3. If the request line does not match the expected pattern, it prints an error message and returns `null`.
4. If the request line matches but the method is not `CONNECT`, it prints an error message, sends an HTTP response with status code 405 (Method Not Allowed), and returns `null`.
5. Reads additional lines from the client's input stream until an empty line is encountered.
6. Extracts the remote host and port from the request line.
7. Attempts to connect to the remote host and port using a new `Socket` object.
8. If the connection fails, it prints an error message, sends an HTTP response with status code 400 (Bad Connection), and returns `null`.
9. If the connection succeeds, it sends an HTTP response with status code 200 (OK) to the client's output stream and returns the remote `Socket` object.

Note that there are several error messages logged to `System.err` and HTTP responses written to the client's output stream indicating the status of the handshake process.

![sequence diagram](./images/io_nats_client_utils_RunProxy_handshake.png)

## ResourceUtils

**ResourceUtils**

The `ResourceUtils` class is an abstract class that provides utility methods for working with resources in software development. This class serves as a helper for handling various types of resources, such as files, URLs, and more. It is designed to be extended by other classes to implement specific resource-related functionality.
### public static List<String> resourceAsLines(String fileName) 
```java
public static List<String> resourceAsLines(String fileName) {
    try {
        ClassLoader classLoader = ResourceUtils.class.getClassLoader();
        File file = new File(classLoader.getResource(fileName).getFile());
        return Files.readAllLines(file.toPath());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
### Method Name: resourceAsLines

#### Description:
This method is used to read a resource file and returns its contents as a list of strings.

#### Parameters:
- fileName: A string representing the name of the resource file to be read.

#### Return Type:
- List&lt;String&gt;: A list of strings containing the lines of the resource file.

#### Steps:

1. Get the class loader of the ResourceUtils class by calling `ResourceUtils.class.getClassLoader()` and assign it to a variable called `classLoader`.

2. Create a new File object by calling `new File(classLoader.getResource(fileName).getFile())` and assign it to a variable called `file`. This retrieves the file from the resource using the class loader.

3. Call `Files.readAllLines(file.toPath())` to read all the lines of the file and return them as a list of strings.

4. If any exception occurs during the process, catch it and throw a new RuntimeException, wrapping the original exception.

The `resourceAsLines` method in the `ResourceUtils` class is a utility method that enables a software engineer to read the contents of a file as a list of strings. 

Here's how it works:
- The method receives a `fileName` parameter, which specifies the name of the file to be read.
- It obtains the `ClassLoader` for the `ResourceUtils` class.
- Using the `ClassLoader`, it retrieves the resource (file) with the specified `fileName`.
- It creates a `File` object from the resource URL.
- It uses the `Files.readAllLines()` method to read all the lines of the file into a `List<String>`.
- Finally, it returns the list of strings containing the lines of the file.

If the file cannot be read or if an exception occurs during the process, the method throws a `RuntimeException` with the appropriate error message.

![sequence diagram](./images/io_nats_client_utils_ResourceUtils_resourceAsLines.png)

### public static String resourceAsString(String fileName) 
```java
public static String resourceAsString(String fileName) {
    try {
        ClassLoader classLoader = ResourceUtils.class.getClassLoader();
        File file = new File(classLoader.getResource(fileName).getFile());
        return new String(Files.readAllBytes(file.toPath()), StandardCharsets.UTF_8);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
### Method: resourceAsString

The method `resourceAsString` is defined in the class `io.nats.client.utils.ResourceUtils` and is responsible for converting a resource file to a string.

#### Parameters
- `fileName` : A String representing the name of the file to be converted to a string.

#### Return Value
- Returns a String containing the contents of the resource file.

#### Steps:
1. Get the class loader of the `ResourceUtils` class using `ResourceUtils.class.getClassLoader()`.
2. Create a `File` object using `classLoader.getResource(fileName).getFile()`. This will retrieve the URL of the resource file and convert it to a file path.
3. Read all the bytes from the file using `Files.readAllBytes(file.toPath())`. The `Files` class is part of the `java.nio.file` package and provides methods for file I/O operations.
4. Convert the bytes to a string using `new String(bytes, StandardCharsets.UTF_8)`. The `StandardCharsets.UTF_8` specifies the character encoding.
5. Return the string containing the contents of the resource file.

#### Exception Handling
- If any exception occurs during the execution of the method, a `RuntimeException` is thrown with the exception as the cause.

The `resourceAsString` method in the `ResourceUtils` class is used to read the contents of a resource file as a string. 

It takes a `fileName` parameter, which represents the name of the resource file to be read. 

First, it obtains the `ClassLoader` for the `ResourceUtils` class. Then, it creates a `File` object by getting the resource URL using the `ClassLoader` and converting it to a file path. 

Next, it reads all the bytes from the file path using the `Files.readAllBytes()` method, and converts the bytes into a string using the UTF-8 character encoding. Finally, it returns the string representation of the resource file contents.

If any exception occurs during the process, it throws a `RuntimeException`.

![sequence diagram](./images/io_nats_client_utils_ResourceUtils_resourceAsString.png)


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


# io.nats.examples.jetstream
![class diagram](./images/io_nats_examples_jetstream.png)
## NatsJsUtils

**NatsJsUtils**

`NatsJsUtils` is a public class that provides various utility methods specifically designed for working with the NatsJs library. It offers a set of helper functions that simplify and streamline the process of interacting with NatsJs in order to build robust and scalable software applications.
### public static void exitIfStreamExists(JetStreamManagement jsm, String streamName) throws IOException, JetStreamApiException 
```java
public static void exitIfStreamExists(JetStreamManagement jsm, String streamName) throws IOException, JetStreamApiException {
    if (streamExists(jsm, streamName)) {
        System.out.println("\nThe example cannot run since the stream '" + streamName + "' already exists.\n" + "It depends on the stream being in a new state. You can either:\n" + "  1) Change the stream name in the example.\n  2) Delete the stream.\n  3) Restart the server if the stream is a memory stream.");
        System.exit(-1);
    }
}
```
The method `exitIfStreamExists` in the class `io.nats.examples.jetstream.NatsJsUtils` is used to check if a stream with a given name already exists in the JetStream Management (JSM) and exit the program if it does. 

Here is a step-by-step description of what the method does:

1. The method takes two parameters: 
   - `jsm` - An instance of the `JetStreamManagement` class, which is used to interact with the JSM.
   - `streamName` - The name of the stream to check.

2. The method calls the `streamExists` method to check if a stream with the given name already exists in the JSM. The `streamExists` method is not shown in the provided code, but it is assumed to return a boolean value indicating whether the stream exists or not.

3. If the `streamExists` method returns `true`, it means that the stream already exists in the JSM.

4. In that case, the method prints a message to the console using `System.out.println`. The message explains that the example cannot run because the specified stream already exists. 

5. The message provides options to handle the situation, such as changing the stream name, deleting the existing stream, or restarting the server if the stream is a memory stream.

6. Finally, the method calls `System.exit(-1)` to terminate the program with a non-zero exit code (-1), indicating that the program was terminated due to the stream already existing.

In summary, the `exitIfStreamExists` method is used to check if a stream with a given name already exists in the JSM, and if so, it provides instructions on how to resolve the issue and terminates the program.

The `exitIfStreamExists` method in the `io.nats.examples.jetstream.NatsJsUtils` class is used to check if a given stream exists in the JetStream cluster. If the stream already exists, the method prints a message stating that the example cannot run because the stream is already present. It provides three options to resolve the issue: changing the stream name in the example, deleting the stream, or restarting the server if the stream is a memory stream. Finally, the method terminates the program by calling `System.exit(-1)`.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_exitIfStreamExists.png)

### public static void exitIfStreamNotExists(Connection nc, String streamName) throws IOException, JetStreamApiException 
```java
public static void exitIfStreamNotExists(Connection nc, String streamName) throws IOException, JetStreamApiException {
    if (!streamExists(nc, streamName)) {
        System.out.println("\nThe example cannot run since the stream '" + streamName + "' does not exist.\n" + "It depends on the stream existing and having data.");
        System.exit(-1);
    }
}
```
The `exitIfStreamNotExists` method in the `io.nats.examples.jetstream.NatsJsUtils` class is used to check if a stream with the given name exists in the NATS JetStream server. If the stream does not exist, it prints an error message to the console and terminates the application.

Here is a step-by-step description of how the method works:

1. The method takes two parameters: `nc`, which is a `Connection` object representing the NATS connection, and `streamName`, which is the name of the stream that needs to be checked for existence.

2. The method calls the `streamExists` method (which is not shown in the code snippet) to check if the stream exists. This method might be implemented elsewhere in the codebase and returns a boolean value indicating whether the stream exists or not.

3. If `streamExists` returns `false`, it means that the stream does not exist.

4. In that case, the method prints an error message to the console using `System.out.println`. The error message includes the name of the stream that does not exist.

5. The error message also provides additional information, stating that the example cannot run because it depends on the stream existing and having data.

6. Finally, the method terminates the application by calling `System.exit(-1)` with an exit code of -1. This negative exit code is often used to indicate an error condition.

Overall, the `exitIfStreamNotExists` method is a utility method that helps to ensure that the NATS JetStream example application can only be executed when the required stream exists.

The `exitIfStreamNotExists` method in the `NatsJsUtils` class is used to check if a given stream exists in a NATS connection. If the stream does not exist, it prints an error message stating that the example cannot run because the specified stream does not exist and terminates the program with an exit code of -1. This method ensures that the stream required by the example code exists and has data before continuing execution.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_exitIfStreamNotExists.png)

### public static StreamInfo createOrReplaceStream(JetStreamManagement jsm, String streamName, StorageType storageType, String... subjects) throws IOException, JetStreamApiException 
```java
public static StreamInfo createOrReplaceStream(JetStreamManagement jsm, String streamName, StorageType storageType, String... subjects) throws IOException, JetStreamApiException {
    try {
        jsm.deleteStream(streamName);
    } catch (Exception ignore) {
    }
    // Create a stream, here will use a file storage type, and one subject,
    // the passed subject.
    StreamConfiguration sc = StreamConfiguration.builder().name(streamName).storageType(storageType).subjects(subjects).build();
    // Add or use an existing stream.
    StreamInfo si = jsm.addStream(sc);
    System.out.printf("Created stream '%s' with subject(s) %s\n", streamName, si.getConfiguration().getSubjects());
    return si;
}
```
The `createOrReplaceStream` method in the `NatsJsUtils` class is used to create or replace a stream in the JetStream server. Here is a step-by-step description of what the method does:

1. Start by deleting the existing stream (if any) with the given `streamName`. This is done using the `deleteStream` method of the `JetStreamManagement` instance `jsm`. If an exception occurs during the deletion, it is ignored.

2. Create a `StreamConfiguration` object named `sc` with the following properties:
   - `name`: The name of the stream, which is set to the given `streamName`.
   - `storageType`: The storage type of the stream, which is set to the provided `storageType`.
   - `subjects`: An array of subjects associated with the stream, which is set to the given `subjects`.

3. Add or use an existing stream based on the `StreamConfiguration` `sc`. This is done using the `addStream` method of the `JetStreamManagement` instance `jsm`. The method returns a `StreamInfo` object named `si`.

4. Print a confirmation message to the console, stating that a stream with the given `streamName` has been created, along with the associated subjects obtained from `si.getConfiguration().getSubjects()`.

5. Return the `StreamInfo` object `si`.

This method allows for easy creation or replacement of a stream in the JetStream server, providing flexibility and customization options.

The `createOrReplaceStream` method in the `NatsJsUtils` class is used to create or replace a stream in the JetStream messaging system. 

The method takes the JetStream management interface (`JetStreamManagement`), the name of the stream (`streamName`), the storage type for the stream (`storageType`), and an array of subjects (`subjects`) as input parameters.

First, it attempts to delete any existing stream with the same name (`streamName`).

Then, it creates a new stream using the provided stream name, storage type, and subjects. The `StreamConfiguration` object is built with the specified name, storage type, and subjects. 

After creating the stream, the method returns the `StreamInfo` object containing information about the newly created stream.

Finally, a message is printed to the console indicating the successful creation of the stream, including the stream name and its associated subjects.

In case of any exceptions thrown during the process, they are ignored and the method proceeds without interruption.

The method throws `IOException` and `JetStreamApiException` which need to be handled by the caller.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_createOrReplaceStream.png)

### public static StreamInfo createStream(JetStreamManagement jsm, String streamName, StorageType storageType, String... subjects) throws IOException, JetStreamApiException 
```java
public static StreamInfo createStream(JetStreamManagement jsm, String streamName, StorageType storageType, String... subjects) throws IOException, JetStreamApiException {
    // Create a stream, here will use a file storage type, and one subject,
    // the passed subject.
    StreamConfiguration sc = StreamConfiguration.builder().name(streamName).storageType(storageType).subjects(subjects).build();
    // Add or use an existing stream.
    StreamInfo si = jsm.addStream(sc);
    System.out.printf("Created stream '%s' with subject(s) %s\n", streamName, si.getConfiguration().getSubjects());
    return si;
}
```
The `createStream` method in class `io.nats.examples.jetstream.NatsJsUtils` is used to create a stream in JetStream. It takes several parameters including the JetStreamManagement object (`jsm`), the name of the stream (`streamName`), the storage type (`storageType`), and one or more subjects (`subjects`).

Here is a step-by-step description of what the method does:

1. It creates a new StreamConfiguration object (`sc`) using the `StreamConfiguration.builder()` method.
2. It sets the name of the stream using the `name()` method and the passed `streamName` parameter.
3. It sets the storage type of the stream using the `storageType()` method and the passed `storageType` parameter.
4. It sets the subjects of the stream using the `subjects()` method and the passed `subjects` parameter.
5. It builds the StreamConfiguration object using the `build()` method.
6. It adds the stream using the JetStreamManagement object (`jsm`) and the StreamConfiguration object (`sc`), and assigns the returned StreamInfo object to the `si` variable.
7. It prints a message to the console indicating that the stream has been created, including the stream name and the subjects associated with it.
8. It returns the StreamInfo object (`si`).

The `throws` statement indicates that the method may throw IOException or JetStreamApiException, so appropriate exception handling should be implemented when calling this method.

The `createStream` method is a static method that belongs to the `NatsJsUtils` class. It takes in several parameters: 
- `JetStreamManagement jsm`: An instance of the `JetStreamManagement` class, which is responsible for managing JetStream streams.
- `String streamName`: The name of the stream to be created.
- `StorageType storageType`: The type of storage to be used for the stream.
- `String... subjects`: An array of subjects or topics to associate with the stream.

This method is used to create a new stream in JetStream by calling the `addStream` method on the `JetStreamManagement` instance passed as an argument. The `addStream` method takes in a `StreamConfiguration` object, which is built using the provided stream name, storage type, and subjects. 

After successfully creating the stream, the method prints a message indicating the name of the created stream and the associated subjects. Finally, it returns a `StreamInfo` object, which may contain additional information about the created stream.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_createStream.png)

### public static StreamInfo createStreamOrUpdateSubjects(JetStreamManagement jsm, String streamName, StorageType storageType, String... subjects) throws IOException, JetStreamApiException 
```java
public static StreamInfo createStreamOrUpdateSubjects(JetStreamManagement jsm, String streamName, StorageType storageType, String... subjects) throws IOException, JetStreamApiException {
    StreamInfo si = getStreamInfoOrNullWhenNotExist(jsm, streamName);
    if (si == null) {
        return createStream(jsm, streamName, storageType, subjects);
    }
    // check to see if the configuration has all the subject we want
    StreamConfiguration sc = si.getConfiguration();
    boolean needToUpdate = false;
    for (String sub : subjects) {
        if (!sc.getSubjects().contains(sub)) {
            needToUpdate = true;
            sc.getSubjects().add(sub);
        }
    }
    if (needToUpdate) {
        sc = StreamConfiguration.builder(sc).subjects(sc.getSubjects()).build();
        si = jsm.updateStream(sc);
        System.out.printf("Existing stream '%s' was updated, has subject(s) %s\n", streamName, si.getConfiguration().getSubjects());
    } else {
        System.out.printf("Existing stream '%s' already contained subject(s) %s\n", streamName, si.getConfiguration().getSubjects());
    }
    return si;
}
```
The `createStreamOrUpdateSubjects` method is used to either create a new stream with the specified subjects or update an existing stream by adding new subjects to it. 

Here is a step-by-step description of what the method is doing based on its body:

1. First, the method takes in the following parameters: `JetStreamManagement jsm` (an instance of JetStreamManagement), `String streamName` (the name of the stream), `StorageType storageType` (the storage type of the stream), and `String... subjects` (a variable number of subjects).

2. The method calls the `getStreamInfoOrNullWhenNotExist` method to get the information of the stream with the given `streamName` from the `jsm` instance. If the stream does not exist, the method returns `null`.

3. If the stream does not exist (i.e., `si` is null), the method calls the `createStream` method to create a new stream with the given `streamName`, `storageType`, and `subjects`. The created stream is then returned.

4. If the stream exists, the method retrieves the configuration of the stream using `si.getConfiguration()` and assigns it to `sc`.

5. The method initializes a boolean variable `needToUpdate` as `false`. This variable is used to determine whether the stream configuration needs to be updated.

6. The method then iterates over each subject in the `subjects` array. For each subject, it checks if it already exists in the stream's configuration using `sc.getSubjects().contains(sub)`. If the subject does not exist, it sets `needToUpdate` to `true` and adds the subject to the stream's configuration using `sc.getSubjects().add(sub)`.

7. After iterating through all the subjects, the method checks if `needToUpdate` is `true`. If it is, it creates a new `StreamConfiguration` object by building on top of the existing `sc` object with the updated subjects using `StreamConfiguration.builder(sc).subjects(sc.getSubjects()).build()`.

8. Next, the method calls `jsm.updateStream(sc)` to update the stream's configuration with the new `sc` object. The updated stream information is then assigned to `si`.

9. Finally, the method prints a message to the console indicating that the existing stream was updated and lists the subjects in the updated configuration if `needToUpdate` is `true`. If `needToUpdate` is `false`, it prints a message indicating that the existing stream already contained the specified subjects.

10. The method returns the `si` object, which contains the updated stream information.

The `createStreamOrUpdateSubjects` method is a static method that is used to create a new stream or update an existing stream in JetStream. 

The method takes several parameters, including `jsm` (a JetStreamManagement object), `streamName` (the name of the stream), `storageType` (the storage type for the stream), and `subjects` (an array of subjects to be associated with the stream).

The method first checks if a stream with the given `streamName` already exists by calling the `getStreamInfoOrNullWhenNotExist` method. If the stream does not exist, it calls the `createStream` method to create a new stream with the specified parameters.

If the stream already exists, the method checks if the existing stream configuration includes all the subjects specified in the `subjects` parameter. If any of the subjects are missing, it updates the stream configuration to include those missing subjects.

After updating the stream configuration, the method prints a message to indicate whether the stream was updated or already contained the specified subjects.

Finally, the method returns the `StreamInfo` object for the stream, which contains information about the stream including its configuration.

Note that the method throws `IOException` and `JetStreamApiException` in case of any errors during the stream creation or update process.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_createStreamOrUpdateSubjects.png)

### // ----------------------------------------------------------------------------------------------------
// PUBLISH
// ----------------------------------------------------------------------------------------------------
public static void publish(Connection nc, String subject, int count) throws IOException, JetStreamApiException 
```java
// ----------------------------------------------------------------------------------------------------
// PUBLISH
// ----------------------------------------------------------------------------------------------------
public static void publish(Connection nc, String subject, int count) throws IOException, JetStreamApiException {
    publish(nc.jetStream(), subject, "data", count, -1, false);
}
```
### Method: publish

This method is defined in the `io.nats.examples.jetstream.NatsJsUtils` class. The purpose of this method is to publish a message to a specified subject using the NATS JetStream API.

#### Parameters

- `nc` (Connection): The NATS connection used to access the JetStream API.
- `subject` (String): The subject to which the message will be published.
- `count` (int): The number of times the message will be republished.

#### Exceptions

- `IOException`: This exception is thrown when there is an I/O error while publishing the message.
- `JetStreamApiException`: This exception is thrown when there is an error while interacting with the JetStream API.

#### Steps

1. Call the `publish` method with the following arguments:
   - `nc.jetStream()`: This returns a JetStream instance from the NATS connection.
   - `subject`: The subject to which the message will be published.
   - `"data"`: The data of the message.
   - `count`: The number of times the message will be republished.
   - `-1`: The maximum message size (-1 indicates no limit).
   - `false`: Indicates whether to create a durable consumer.

It is important to note that the `publish` method does not return any value. However, it may throw `IOException` or `JetStreamApiException` if there are any errors during the publishing process.

The `publish` method in the class `io.nats.examples.jetstream.NatsJsUtils` is responsible for publishing messages to a NATS JetStream topic. This method takes a `Connection` object `nc`, a `String` representation of the subject, and an `int` count as parameters. 

Inside the `publish` method, it calls the overloaded `publish` method passing the `JetStream` instance of the `Connection`, the subject, a default message value of "data", the count, a timeout value of -1, and a boolean flag of `false`. 

By calling this method, you can publish messages to the specified NATS JetStream topic using the provided `Connection`.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_publish.png)

### public static void publish(JetStream js, String subject, String prefix, int count, int msgSize, boolean verbose) throws IOException, JetStreamApiException 
```java
public static void publish(JetStream js, String subject, String prefix, int count, int msgSize, boolean verbose) throws IOException, JetStreamApiException {
    if (verbose) {
        System.out.print("Publish ->");
    }
    for (int x = 1; x <= count; x++) {
        byte[] data = makeData(prefix, msgSize, verbose, x);
        Message msg = NatsMessage.builder().subject(subject).data(data).build();
        js.publish(msg);
    }
    if (verbose) {
        System.out.println(" <-");
    }
}
```
The `publish` method in the `NatsJsUtils` class is responsible for publishing messages to a JetStream subject. Here is a step-by-step description of what the method does:

1. The method takes the following parameters:
   - `js` (type: `JetStream`) - JetStream instance to be used for publishing messages.
   - `subject` (type: `String`) - The subject to which messages will be published.
   - `prefix` (type: `String`) - A prefix to be used when generating message data.
   - `count` (type: `int`) - Number of messages to be published.
   - `msgSize` (type: `int`) - Size of each message.
   - `verbose` (type: `boolean`) - Flag indicating whether to print verbose output.

2. If `verbose` is true, the method prints "Publish ->" to the console.

3. In a loop that runs `count` times, the method does the following:
   - Generates message data using the `makeData` method, passing `prefix`, `msgSize`, `verbose`, and the current iteration `x`.
   - Builds a `Message` object using `NatsMessage.builder()`, setting the subject to `subject` and the data to the generated message data.
   - Publishes the message to the JetStream using the `js.publish(msg)` method.

4. If `verbose` is true, the method prints " <-" to the console.

Note: The `makeData` method is not shown in the provided code snippet, so its functionality is not described here.

The `publish` method in the `NatsJsUtils` class is used to publish messages to a JetStream topic. It takes the following parameters:

- `js`: The JetStream instance that is used for publishing the messages.
- `subject`: The subject of the messages.
- `prefix`: A prefix used to generate the data for each message.
- `count`: The number of messages to publish.
- `msgSize`: The size of the messages in bytes.
- `verbose`: A boolean flag indicating whether to print debugging information.

The method iterates from 1 to `count` and for each iteration, it generates a message data using the `makeData` method. The message is then built using the `NatsMessage.builder()` and published using the `js.publish` method.

If the `verbose` flag is set to true, the method prints "Publish ->" before publishing the messages and "<-" after publishing all the messages.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_publish.png)

### public static byte[] makeData(String prefix, int msgSize, boolean verbose, int x) 
```java
public static byte[] makeData(String prefix, int msgSize, boolean verbose, int x) {
    if (msgSize == 0) {
        return null;
    }
    String text = prefix + "-" + x + ".";
    if (verbose) {
        System.out.print(" " + text);
    }
    byte[] data = text.getBytes(StandardCharsets.US_ASCII);
    if (msgSize > data.length) {
        byte[] larger = new byte[msgSize];
        System.arraycopy(data, 0, larger, 0, data.length);
        data = larger;
    }
    return data;
}
```
## Method: makeData

This method is defined in the class `io.nats.examples.jetstream.NatsJsUtils` and takes four parameters: `prefix` (String), `msgSize` (int), `verbose` (boolean), and `x` (int). It returns a byte array.

### Step 1
Check if the `msgSize` parameter is equal to 0.
- If it is, return `null`.

### Step 2
Create a `String` called `text` by concatenating the `prefix` parameter, a dash ("-"), the `x` parameter, and a dot (".").
- Example: If `prefix` = "example", `x` = 3, the `text` would be "example-3.".

### Step 3
Check if the `verbose` parameter is `true`.
- If it is, print the `text` to the console with a leading whitespace.
- Example (if `text` = "example-3."): `" example-3."`.

### Step 4
Convert the `text` into a byte array using the `StandardCharsets.US_ASCII` encoding.

### Step 5
Check if the `msgSize` is greater than the length of the `data` byte array.
- If it is, create a new byte array called `larger` with a size equal to `msgSize`.
- Copy the `data` byte array to the `larger` byte array starting from index 0 up to the length of the `data` byte array.
- Set the `data` byte array to the `larger` byte array.

### Step 6
Return the `data` byte array.

The `makeData` method takes in four parameters: `prefix` (a string), `msgSize` (an integer), `verbose` (a boolean), and `x` (an integer). 

This method is responsible for creating a byte array of data to be used for a message, given the provided parameters. If the `msgSize` is 0, the method returns null. Otherwise, it concatenates the `prefix` and `x` with a hyphen and a dot, and converts it to a byte array using the US_ASCII encoding. 

If the `verbose` parameter is true, it prints the text to the console. The method proceeds to check if the `msgSize` is larger than the length of the created byte array. If it is, a larger byte array is created and the original data is copied into it. 

The method eventually returns the resulting byte array.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_makeData.png)

### public static long extractId(String data) 
```java
public static long extractId(String data) {
    int at1 = data.indexOf("#");
    if (at1 == -1) {
        return -1;
    }
    int at2 = data.indexOf("#", at1 + 1);
    if (at2 == -1) {
        return -1;
    }
    return Long.parseLong(data.substring(at1 + 1, at2));
}
```
The `extractId` method in the `NatsJsUtils` class is designed to extract a long id from a given string `data`. Here is a step-by-step description of how it works:

1. The method takes a single parameter `data` of type String.
2. It initializes an integer variable `at1` and assigns it the index of the first occurrence of the character "#" in the input `data` using the `indexOf()` method.
3. It checks if `at1` is equal to -1, which indicates that the character "#" does not exist in the string `data`.
4. If `at1` is -1, the method returns -1 to indicate that the id extraction failed.
5. If `at1` is not -1, it proceeds to find the second occurrence of the character "#" in `data` by calling `indexOf("#", at1 + 1)`.
6. It initializes another integer variable `at2` and assigns it the index of the second "#" occurrence.
7. It checks if `at2` is equal to -1, which indicates that the second "#" character does not exist in the string `data`.
8. If `at2` is -1, the method returns -1 to indicate that the id extraction failed.
9. If `at2` is not -1, it proceeds to extract the substring between the two "#" characters using the `substring()` method. The substring starts at the index `at1 + 1` and ends at the index `at2`.
10. It then converts the extracted substring to a long value using the `Long.parseLong()` method.
11. Finally, the method returns the extracted long id.

To summarize, the `extractId` method takes a string `data`, searches for a specific pattern of "#" characters, and extracts a long id from the substring between the first and second "#" characters.

The `extractId` method defined in the `NatsJsUtils` class of the `io.nats.examples.jetstream` package is used to extract an ID from a provided string. 

The method takes a single parameter `data`, which is the input string from which the ID needs to be extracted. 

Internally, the method searches for the first occurrence of the "#" character in the input string using the `indexOf` method. If no "#" is found, the method returns -1, indicating that no ID could be extracted. 

If a "#" is found, the method continues searching for the next occurrence of "#" starting from the position after the first occurrence. If no second "#" is found, again, -1 is returned. 

Finally, if both occurrences of "#" are found, the method extracts the substring between the first and second "#" characters (exclusively) using the `substring` method. This extracted substring is then parsed into a `long` data type using `Long.parseLong()`. The resulting parsed `long` value is then returned.

The `extractId` method can be used to extract an ID from a string that follows the pattern: "#ID#" where "ID" represents the specific identifier that needs to be extracted.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_extractId.png)

### public static long extractId(byte[] data) 
```java
public static long extractId(byte[] data) {
    int at1 = -1;
    int at2 = -1;
    for (int x = 0; x < data.length; x++) {
        if (data[x] == (byte) '#') {
            if (at1 == -1) {
                at1 = x;
            } else {
                at2 = x;
                break;
            }
        }
    }
    if (at1 == -1 || at2 == -1) {
        return -1;
    }
    return Long.parseLong(new String(data, at1 + 1, at2 - at1 - 1));
}
```
## Method Description: extractId

This method is defined in the `NatsJsUtils` class within the `io.nats.examples.jetstream` package. It takes a byte array called `data` as its input.

### Steps:

1. Initialize two integer variables `at1` and `at2` with the initial value of -1.
2. Run a loop from 0 to the length of the `data` array.
3. Inside the loop, check if the current element in the `data` array is equal to the ASCII value of the '#' character.
4. If the condition is true and the value of `at1` is still -1, assign the current index to `at1`.
5. If the condition is true and the value of `at1` is not -1, assign the current index to `at2` and break the loop.
6. Check if either `at1` or `at2` is still -1. If any of them is -1, return -1 as the result.
7. Calculate the substring of `data` starting from `at1 + 1` and ending at `at2 - at1 - 1`.
8. Convert the extracted substring into a `long` value using the `parseLong` method of the `Long` class.
9. Return the extracted `long` value as the result of the method.

The `extractId` method in the `NatsJsUtils` class is used to extract a long ID from a byte array. This method searches for the position of two "#" characters in the byte array and extracts the substring between them. It then converts the extracted substring into a long value and returns it.

Here is a breakdown of the steps taken by the `extractId` method:

1. Initialize two variables, `at1` and `at2`, to store the positions of the two "#" characters. Both are initially set to -1.
2. Iterate through each byte in the input byte array using a for loop.
3. If a "#" character is found, check if `at1` is still -1. If it is, assign the current index `x` to `at1`. Otherwise, assign `x` to `at2` and break out of the loop.
4. After the loop ends, check if either `at1` or `at2` is still set to -1. If either is -1, it means that both "#" characters were not found in the array, so the method returns -1.
5. If both "#" characters were found, create a new string from the data array, starting from `at1 + 1` (to skip the first "#" character) and ending at `at2 - at1 - 1` (to exclude the second "#" character). Convert this substring to a long value using `Long.parseLong` and return it.

In summary, the `extractId` method allows you to parse a byte array and extract a long ID enclosed between two "#" characters.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_extractId.png)

### public static Thread publishInBackground(JetStream js, String subject, String prefix, int count, long delay) 
```java
public static Thread publishInBackground(JetStream js, String subject, String prefix, int count, long delay) {
    Thread t = new Thread(() -> {
        try {
            if (delay > 0) {
                Thread.sleep(delay);
            }
            for (int x = 1; x <= count; x++) {
                String data = prefix + "-" + x;
                Message msg = NatsMessage.builder().subject(subject).data(data.getBytes(StandardCharsets.US_ASCII)).build();
                js.publish(msg);
            }
        } catch (Exception e) {
            e.printStackTrace();
            System.exit(-1);
        }
    });
    t.start();
    return t;
}
```
The `publishInBackground` method is used to publish messages asynchronously in the background using the JetStream API. Here is a step-by-step description of what the method does:

1. Create a new background thread using the `Thread` class.
2. In the new thread, the method performs the following actions:
   - If a `delay` value is provided and it is greater than 0, the thread sleeps for the specified `delay` duration in milliseconds using `Thread.sleep(delay)`. This allows delaying the start of message publishing.
   - For each message to be published (from 1 to `count`):
     - Generate the message data by concatenating the `prefix` string with a hyphen and the current message number (`x`).
     - Create a new `NatsMessage` instance using the provided `subject` and the message data converted to bytes using the US_ASCII character set.
     - Use the JetStream `js` object to publish the message using the `js.publish(msg)` method.
   - If any exception occurs during the message publishing process, it prints the stack trace for debugging purposes using `e.printStackTrace()`.
     It then exits the application with a non-zero status code using `System.exit(-1)`.
3. The new thread is started by calling the `t.start()` method.
4. The method returns the reference to the background thread `t`.

This method allows you to publish multiple messages asynchronously in the background using JetStream. It is useful when you need to send a large number of messages without blocking the main thread or delaying the execution of other tasks.

The `publishInBackground` method defined in the `NatsJsUtils` class allows you to publish messages to JetStream in the background. It creates a new thread that performs the publishing operation asynchronously. 

The method accepts the following parameters:
- `JetStream js`: The JetStream instance used for publishing the messages.
- `String subject`: The subject/topic to which the messages will be published.
- `String prefix`: A string prefix that will be concatenated with the message index to form the actual message.
- `int count`: The number of messages to be published.
- `long delay`: An optional delay (in milliseconds) before starting to publish the messages.

Inside the method, a new `Thread` is created, and its `run` method is implemented using a lambda expression. Within the `run` method, the method sleeps for the specified delay if it is greater than zero. Then, a loop runs from 1 to the specified message count. In each iteration, a message is created with the subject and the data generated using the prefix and the current iteration index. The message is then published using the JetStream instance. 

If any exception occurs during the publishing process, it is caught, and the stack trace is printed. Finally, the new thread is started and returned.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_publishInBackground.png)

### // ----------------------------------------------------------------------------------------------------
// READ MESSAGES
// ----------------------------------------------------------------------------------------------------
public static List<Message> readMessagesAck(JetStreamSubscription sub) throws InterruptedException 
```java
// ----------------------------------------------------------------------------------------------------
// READ MESSAGES
// ----------------------------------------------------------------------------------------------------
public static List<Message> readMessagesAck(JetStreamSubscription sub) throws InterruptedException {
    return readMessagesAck(sub, true, Duration.ofSeconds(1));
}
```
## Method: readMessagesAck

This method is defined in the `io.nats.examples.jetstream.NatsJsUtils` class and is used to read messages from a JetStream subscription and acknowledge them.

### Parameters:
- `sub` (type: `JetStreamSubscription`): The JetStream subscription from which messages will be read.

### Return type:
- `List<Message>`: A list of messages read from the subscription.

### Steps:

1. The method is called with the `sub` parameter, along with default values for the `waitForMessage` and `timeout` parameters.
2. The method internally calls the `readMessagesAck` method again, with the default values for the remaining parameters.
3. The `readMessagesAck` method reads messages from the `sub` subscription.
4. The method waits for a message from the subscription, if `waitForMessage` parameter is set to `true`.
5. The method sets a timeout for reading messages, if the `timeout` parameter is provided.
6. The method returns a list of messages read from the subscription.

### Exceptions:
- `InterruptedException`: This exception is thrown if the thread is interrupted while waiting for a message.

The `readMessagesAck` method in the `io.nats.examples.jetstream.NatsJsUtils` class is a utility method for reading messages from a JetStream subscription and acknowledging them. 

To read messages, the method calls another overloaded version of itself by passing the JetStream subscription, a boolean parameter indicating whether to acknowledge the messages, and a `Duration` representing the timeout for reading messages. 

The method returns a `List` of `Message` objects, which represents the messages read from the subscription. 

If the method encounters an interruption while waiting for messages, it throws an `InterruptedException`.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_readMessagesAck.png)

### public static List<Message> readMessagesAck(JetStreamSubscription sub, boolean verbose, Duration nextMessageTimeout) throws InterruptedException 
```java
public static List<Message> readMessagesAck(JetStreamSubscription sub, boolean verbose, Duration nextMessageTimeout) throws InterruptedException {
    if (verbose) {
        System.out.print("Read/Ack ->");
    }
    List<Message> messages = new ArrayList<>();
    Message msg = sub.nextMessage(nextMessageTimeout);
    while (msg != null) {
        messages.add(msg);
        msg.ack();
        if (verbose) {
            System.out.print(" " + new String(msg.getData()));
        }
        msg = sub.nextMessage(nextMessageTimeout);
    }
    if (verbose) {
        System.out.println(messages.size() == 0 ? " No messages available <-" : " <- ");
    }
    return messages;
}
```
The method `readMessagesAck` in the `NatsJsUtils` class is used to read messages from a JetStream subscription and acknowledge them. The method takes three parameters: `sub` (JetStreamSubscription object), `verbose` (boolean flag indicating whether to print verbose output), and `nextMessageTimeout` (Duration object specifying the timeout for receiving the next message). The method returns a `List` of `Message` objects that were read and acknowledged.

Here is a step-by-step description of what the method does:

1. If `verbose` is `true`, the method prints "Read/Ack ->" to the console.

2. The method initializes an empty `ArrayList` called `messages` to store the read messages.

3. The method calls the `nextMessage` method on the `sub` object, passing `nextMessageTimeout` as the parameter, to receive the next message. The returned message is stored in the `msg` variable.

4. The method enters a while loop that continues as long as `msg` is not `null` (i.e., there are still messages to be read).

5. Inside the loop, the current message (`msg`) is added to the `messages` list using the `add` method.

6. The method calls the `ack` method on the `msg` object to acknowledge that the message has been processed.

7. If `verbose` is `true`, the method prints the message data (converted to a `String`) to the console.

8. The method calls the `nextMessage` method on the `sub` object again to receive the next message and updates the `msg` variable.

9. The loop continues until there are no more messages to be read.

10. If `verbose` is `true`, the method prints either "No messages available <-" or " <- " to the console, depending on whether any messages were read.

11. The method returns the `messages` list containing all the read messages.

The `readMessagesAck` method is a utility method that reads and acknowledges messages from a JetStream subscription. 

This method takes the following parameters:
- `sub`: A `JetStreamSubscription` object representing the subscription from which messages need to be read.
- `verbose`: A boolean indicating whether or not to print additional information during the read/ack process.
- `nextMessageTimeout`: A `Duration` object specifying the time to wait for the next message before timing out.

In the method, a list called `messages` is initialized to store the messages that are read and acknowledged. The method then uses a `while` loop to continuously read messages from the subscription until there are no more messages. 

For each message read, it is added to the `messages` list and acknowledged using the `ack()` method of the `Message` object. If the `verbose` parameter is `true`, additional information about the message is printed to the console. 

After all messages have been read, the method prints the number of messages read if `verbose` is `true`. Finally, the method returns the list of messages.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_readMessagesAck.png)

### // ----------------------------------------------------------------------------------------------------
// PRINT
// ----------------------------------------------------------------------------------------------------
public static void printStreamInfo(StreamInfo si) 
```java
// ----------------------------------------------------------------------------------------------------
// PRINT
// ----------------------------------------------------------------------------------------------------
public static void printStreamInfo(StreamInfo si) {
    printObject(si, "StreamConfiguration", "StreamState", "ClusterInfo", "Mirror", "subjects", "sources");
}
```
The `printStreamInfo` method in the `NatsJsUtils` class is used to print the information of a `StreamInfo` object. Here's a step-by-step description of what the method is doing:

1. It accepts a `StreamInfo` object as a parameter.

2. It calls the `printObject` method with the following arguments:
   - The `StreamInfo` object (`si`) as the first argument.
   - The names of the properties to print from the `StreamInfo` object as the remaining arguments:
     - "StreamConfiguration"
     - "StreamState"
     - "ClusterInfo"
     - "Mirror"
     - "subjects"
     - "sources"

3. The `printObject` method is expected to print the values of the specified properties from the `StreamInfo` object.

4. The method returns void, indicating that it does not have a return value.

In summary, the `printStreamInfo` method takes a `StreamInfo` object and prints specific information from that object using the `printObject` method.

The `printStreamInfo` method in the `NatsJsUtils` class is a utility method that prints information about a given `StreamInfo` object. 

The method takes an instance of `StreamInfo` as a parameter. It then calls the `printObject` utility method, passing the `StreamInfo` object and a list of property names as arguments. 

The `printObject` method will internally retrieve the values of the specified properties from the `StreamInfo` object and print them to the console. The properties that will be printed are: `StreamConfiguration`, `StreamState`, `ClusterInfo`, `Mirror`, `subjects`, and `sources`. 

The purpose of this method is to provide a convenient way for developers to output relevant information about a `StreamInfo` object.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_printStreamInfo.png)

### public static void printObject(Object o, String... subObjectNames) 
```java
public static void printObject(Object o, String... subObjectNames) {
    String s = o.toString();
    for (String sub : subObjectNames) {
        boolean noIndent = sub.startsWith("!");
        String sb = noIndent ? sub.substring(1) : sub;
        String rx1 = ", " + sb;
        String repl1 = (noIndent ? ",\n" : ",\n    ") + sb;
        s = s.replace(rx1, repl1);
    }
    System.out.println(s);
}
```
The `printObject` method in the `NatsJsUtils` class is used to print an object to the console. 

Here's a step-by-step description of what the method does:

1. The method takes two parameters:
    - `o` - the object to be printed
    - `subObjectNames` - an optional list of sub-object names to be indented in the printed output
2. The method begins by converting the object `o` to a string using the `toString()` method.
3. It then iterates over each sub-object name in the `subObjectNames` array.
4. For each sub-object name, it checks if it starts with a "!" character. If it does, it indicates that the sub-object should not be indented.
5. It creates a string `sb` that is the sub-object name without the "!" character.
6. It defines two strings:
    - `rx1` - a regular expression string that matches ", " followed by the sub-object name
    - `repl1` - a replacement string that inserts a line break and indentation (if necessary) before the sub-object name
7. It uses the `replace()` method on the string `s` to replace all occurrences of `rx1` with `repl1`.
8. Finally, it prints the modified string `s` to the console using `System.out.println()`.

This method is useful for printing complex objects in a more readable format, especially when the object contains nested sub-objects that need to be indented.

The `printObject` method in the `NatsJsUtils` class is a utility method used to print the content of an object along with its sub-objects. It takes an `Object` parameter `o` and an optional `String` array `subObjectNames` that specifies the names of the sub-objects to be included in the output.

Inside the method, the input object `o` is converted to a string representation using the `toString()` method. Then, for each sub-object name in the `subObjectNames` array, the method checks if it starts with the exclamation mark (!), indicating that it should not be indented in the output. 

If the sub-object name does not start with an exclamation mark, the method searches for occurrences of `", " + sb` within the string representation and replaces it with either `",
    " + sb` or `,
` + sb`, depending on whether the sub-object should be indented or not. This is done to format the output in a readable way.

Finally, the modified string representation is printed to the console using `System.out.println()`.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_printObject.png)

### // ----------------------------------------------------------------------------------------------------
// REPORT
// ----------------------------------------------------------------------------------------------------
public static void report(List<Message> list) 
```java
// ----------------------------------------------------------------------------------------------------
// REPORT
// ----------------------------------------------------------------------------------------------------
public static void report(List<Message> list) {
    System.out.print("Fetch ->");
    for (Message m : list) {
        System.out.print(" " + new String(m.getData()));
    }
    System.out.println(" <- ");
}
```
# Method: report

This method is defined in the class `io.nats.examples.jetstream.NatsJsUtils` and is used to report messages in a list.

## Parameters

* `list` - A list of `Message` objects.

## Steps

1. Print the statement "Fetch ->".

2. Iterate through each `Message` object in the `list`.
   - For each message, convert the data to a string using `new String(m.getData())`.
   - Print the converted data.

3. Print the statement " <- ".

## Example Usage

```java
List<Message> messages = ...; // List of Message objects
NatsJsUtils.report(messages); // Report the messages in the list
```

The `report` method in the `NatsJsUtils` class is a static method that takes a list of `Message` objects as input. 

This method is responsible for printing the data of each message in the list. 

It starts by printing "Fetch ->" on the console. 

Then, it iterates over the given list of `Message` objects and converts the data of each message to a `String` using `new String(m.getData())`. 

The converted data is then printed on the console with a space separator. 

Finally, it prints "<- " on the console followed by a new line character.
### public static List<Message> report(Iterator<Message> list) 
```java
public static List<Message> report(Iterator<Message> list) {
    List<Message> messages = new ArrayList<>();
    System.out.print("Fetch ->");
    while (list.hasNext()) {
        Message m = list.next();
        messages.add(m);
        System.out.print(" " + new String(m.getData()));
    }
    System.out.println(" <- ");
    return messages;
}
```
The `report` method is defined in the `NatsJsUtils` class in the `io.nats.examples.jetstream` package. It takes an `Iterator<Message>` as its parameter.

Below is a step-by-step description of what the method does based on its implementation:

1. Create an empty `ArrayList` called `messages` to store the `Message` objects.
2. Print "Fetch ->" to the console.
3. Enter a while loop that continues as long as there are more elements in the `list` iterator.
4. Within the loop, get the next `Message` object from the iterator and assign it to the variable `m`.
5. Add the `Message` object `m` to the `messages` list.
6. Print the contents of the `Message` object's data by converting it to a `String` and appending it to the console output.
7. After the loop ends, print " <- " to the console.
8. Return the `messages` list.

The `report` method essentially iterates over the given `Iterator<Message>` and populates a list with all the `Message` objects. It also prints the data of each `Message` object to the console as it goes through the iteration.

The `report` method from the `io.nats.examples.jetstream.NatsJsUtils` class accepts an iterator of `Message` objects as input. 

It initializes an empty list called `messages`.

It also prints "Fetch ->" to the console.

Then, it iterates over each item in the input iterator using a `while` loop. 

For each `Message` object in the iterator, it adds the message to the `messages` list.

It also prints the string representation of the message's data to the console.

After the loop ends, it prints " <- " to the console.

Finally, it returns the list of messages.

Based on this information, the `report` method seems to collect all the messages from the input iterator, print them to the console, and return a list containing all the collected messages.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_report.png)

### // ----------------------------------------------------------------------------------------------------
// MISC
// ----------------------------------------------------------------------------------------------------
public static int countJs(List<Message> messages) 
```java
// ----------------------------------------------------------------------------------------------------
// MISC
// ----------------------------------------------------------------------------------------------------
public static int countJs(List<Message> messages) {
    int count = 0;
    for (Message m : messages) {
        count++;
    }
    return count;
}
```
### Method: countJs

This method is defined in the `io.nats.examples.jetstream.NatsJsUtils` class. It takes a list of `Message` objects as input and returns the count of messages.

#### Steps:
1. Initialize a variable `count` with a value of 0.
2. Iterate through each `Message` object `m` in the `messages` list.
3. Increment the `count` variable by 1 for each iteration.
4. After iterating through all the messages, return the final value of `count`.

#### Example Usage:
```java
List<Message> messages = getMessageList(); // Assuming a method is defined to obtain the message list
int messageCount = NatsJsUtils.countJs(messages);
System.out.println("Total message count: " + messageCount);
```

In the above example, `countJs` method is used to count the messages in the `messages` list and display the total count.

The `countJs` method in the `NatsJsUtils` class is a static method that takes a list of messages as input. It iterates over each message in the list and increments a count variable. Finally, it returns the count of messages in the list. Essentially, it counts the number of messages in the given list.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_countJs.png)

### public static int count408s(List<Message> messages) 
```java
public static int count408s(List<Message> messages) {
    int count = 0;
    for (Message m : messages) {
        if (m.isStatusMessage() && m.getStatus().getCode() == 408) {
            count++;
        }
    }
    return count;
}
```
## Method: count408s

This method is defined in the `io.nats.examples.jetstream.NatsJsUtils` class and takes a list of `Message` objects as input. It returns an integer value representing the count of messages that have a status code of 408.

### Parameters:
- **messages**: A `List` of `Message` objects representing the messages to be checked.

### Return Value:
- An integer value representing the count of messages with a status code of 408.

### Steps:
1. Initialize the `count` variable to 0.
2. Iterate over each `Message` object `m` in the `messages` list.
3. Check if the current message `m` is a status message by using the `isStatusMessage` method.
4. If the message is a status message, check if its status code is equal to 408 by using the `getStatus` method and comparing it to 408.
5. If the status code is 408, increment the `count` variable by 1.
6. Repeat steps 3-5 for each message in the list.
7. Return the final value of the `count` variable.

Note: The method assumes that the `Message` class has the necessary methods `isStatusMessage` and `getStatus` to determine if it is a status message and retrieve its status code, respectively.

The `count408s` method, defined in the `NatsJsUtils` class in the `io.nats.examples.jetstream` package, is used to count the number of messages in a given list that have a status code of 408.

The method takes a `List<Message>` parameter called `messages` and initializes a counter variable, `count`, to 0. 

It then iterates through each message in the `messages` list using a `for-each` loop. For each message, it checks if the message is a status message (i.e., `m.isStatusMessage()` returns `true`) and if the status code of the message is 408 (i.e., `m.getStatus().getCode()` returns 408). If both conditions are true, it increments the `count` variable by 1.

After iterating through all the messages, the method returns the final count.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_count408s.png)

### public static void createCleanMemStream(JetStreamManagement jsm, String stream, String... subs) throws IOException, JetStreamApiException 
```java
public static void createCleanMemStream(JetStreamManagement jsm, String stream, String... subs) throws IOException, JetStreamApiException {
    try {
        jsm.deleteStream(stream);
    } catch (Exception ignore) {
    }
    StreamConfiguration sc = StreamConfiguration.builder().name(stream).storageType(StorageType.Memory).subjects(subs).build();
    jsm.addStream(sc);
}
```
The method `createCleanMemStream` is a static method defined in the class `io.nats.examples.jetstream.NatsJsUtils`. It takes the following parameters:

- `jsm` (type: `JetStreamManagement`): An instance of the `JetStreamManagement` class, which is used for managing JetStream streams.
- `stream` (type: `String`): The name of the JetStream stream to be created.
- `subs` (type: `String[]`): An array of subject names to be associated with the stream.

The purpose of this method is to create a new JetStream stream with a storage type of "Memory" and specified subjects. The method performs the following steps sequentially:

1. Attempt to delete any existing stream with the same name as the `stream` parameter. If the deletion fails for any reason, the exception is ignored and the method continues.
2. Construct a `StreamConfiguration` object using the `StreamConfiguration.builder()` method.
3. Set the name of the stream to the value of the `stream` parameter.
4. Set the storage type of the stream to "Memory".
5. Set the subjects of the stream to the values specified in the `subs` parameter.
6. Build the `StreamConfiguration` object using the `build()` method.
7. Add the stream using the `addStream()` method of the `JetStreamManagement` instance `jsm`, passing the created `StreamConfiguration` object `sc` as parameter.

This method may throw two types of exceptions: `IOException` and `JetStreamApiException`. These exceptions are thrown if there are any errors during the stream creation or deletion process.

The `createCleanMemStream` method is a static method defined in the `NatsJsUtils` class in the `io.nats.examples.jetstream` package. 

This method is used to create a new memory-based JetStream stream with the provided name and list of subjects. If a stream with the same name already exists, it will be deleted prior to creating the new stream.

The method takes the following parameters:
- `jsm`: An instance of the `JetStreamManagement` interface which is used to manage JetStream streams.
- `stream`: The name of the new stream to be created.
- `subs`: An array of subjects that the new stream should handle.

The method starts by attempting to delete an existing stream with the same name, using the `jsm.deleteStream(stream)` method call. If any exception occurs during the deletion process, it is ignored.

Next, a new `StreamConfiguration` object is created using the `StreamConfiguration.builder()` method, specifying the name of the stream, the storage type as memory, and the list of subjects.

Finally, the `jsm.addStream(sc)` method is called to add the new stream with the provided configuration.

Overall, this method ensures that a clean memory-based JetStream stream is created by deleting any existing stream with the same name and then creating a new stream with the provided name and subjects.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_createCleanMemStream.png)

### public static void createCleanFileStream(JetStreamManagement jsm, String stream, String... subs) throws IOException, JetStreamApiException 
```java
public static void createCleanFileStream(JetStreamManagement jsm, String stream, String... subs) throws IOException, JetStreamApiException {
    try {
        jsm.deleteStream(stream);
    } catch (Exception ignore) {
    }
    StreamConfiguration sc = StreamConfiguration.builder().name(stream).storageType(StorageType.File).subjects(subs).build();
    jsm.addStream(sc);
}
```
The `createCleanFileStream` method is defined in the `io.nats.examples.jetstream.NatsJsUtils` class. This method takes in the following parameters:
- `jsm` (type: JetStreamManagement): An instance of the JetStreamManagement class.
- `stream` (type: String): The name of the stream to be created.
- `subs` (type: String...): An array of subjects that the stream should be subscribed to.

The method performs the following steps:

1. It attempts to delete the existing stream with the provided `stream` name using the `jsm.deleteStream` method.
2. If any exception occurs during the deletion process, it is ignored.
3. It creates a new stream configuration `sc` using the `StreamConfiguration.builder()` method.
4. The `name` property of the stream configuration is set to the provided `stream` name.
5. The `storageType` property of the stream configuration is set to `StorageType.File`.
6. The `subjects` property of the stream configuration is set to the provided `subs` array.
7. Finally, it adds the stream to the JetStream using the `jsm.addStream` method with the `sc` configuration.

Note that this method may throw `IOException` or `JetStreamApiException` exceptions, which should be handled by the caller.

The `createCleanFileStream` method in the `NatsJsUtils` class is a utility method designed to create a clean JetStream file stream in the NATS messaging system.

The method takes a `JetStreamManagement` object `jsm` as input, along with a stream name `stream` and an array `subs` of subscription names. It may throw an `IOException` or a `JetStreamApiException`.

The method first tries to delete any existing stream with the given name by calling `jsm.deleteStream(stream)`. If the deletion fails, it ignores the exception and continues.

Next, it creates a new `StreamConfiguration` object `sc` using the provided stream name, file storage type, and subscription names. This configuration is then used to add the stream by calling `jsm.addStream(sc)`.

In summary, the `createCleanFileStream` method ensures that any existing stream with the given name is deleted before creating a new JetStream file stream with the specified name and subscriptions using the NATS messaging system.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsUtils_createCleanFileStream.png)

## NatsJsPullSubExpiresIn

**NatsJsPullSubExpiresIn**

The `NatsJsPullSubExpiresIn` class is used to demonstrate basic use of a pull subscription. Specifically, it showcases the `pullExpiresIn` method, which allows the user to set the batch size and expiration duration for the pull subscription. This class provides an example of how to utilize this functionality.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using primitive Batch With Expire", args, usageString).defaultStream("expires-in-stream").defaultSubject("expires-in-subject").defaultDurable("expires-in-durable").defaultMsgCount(15).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // start publishing the messages, don't wait for them to finish, simulating an outside producer
        publishInBackground(js, exArgs.subject, "expires-in-message", exArgs.msgCount);
        // Build our subscription options.
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).build();
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        int red = 0;
        while (red < exArgs.msgCount) {
            sub.pullExpiresIn(10, Duration.ofSeconds(1));
            // first message
            Message m = sub.nextMessage(Duration.ofSeconds(1));
            while (m != null) {
                if (m.isJetStream()) {
                    // process message
                    red++;
                    System.out.println("" + red + ". " + m);
                    m.ack();
                }
                // other messages should already be on the client
                m = sub.nextMessage(Duration.ofMillis(100));
            }
        }
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in the `io.nats.examples.jetstream.NatsJsPullSubExpiresIn` class is a Java program that demonstrates the use of a pull-based subscription with expiration in NATS JetStream. 

Here is a step-by-step description of what the method is doing:

1. The method starts by parsing command-line arguments using the `ExampleArgs` class, which helps in defining the configuration for the JetStream example.
2. It establishes a connection to the NATS server using the `ExampleUtils.createExampleOptions(exArgs.server)` method.
3. Then, it creates a `JetStreamManagement` context using the NATS connection to interact with JetStream.
4. The method uses the `createStreamExitWhenExists` utility method to create a stream with a given name and subject, if it does not already exist. This is done using the `jsm` context.
5. Next, it creates a `JetStream` context using the NATS connection to interact with JetStream for publishing and subscribing messages.
6. The method starts publishing messages in the background using the `publishInBackground` method, simulating an outside producer. It specifies the subject, a message template, and the number of messages to publish.
7. Then, it builds the subscription options for the pull subscription using the `PullSubscribeOptions` class and sets the durable name.
8. It subscribes to the specified subject using the JetStream context and the pull options, and stores the subscription in the `sub` variable.
9. The method flushes the connection to ensure that all published messages reach the server.
10. It enters a loop where it pulls a batch of messages with a specified expiration of 10 milliseconds and a timeout duration of 1 second.
11. It retrieves the next message from the subscription using the `sub.nextMessage(Duration.ofSeconds(1))` method.
12. If the message is not null and is a JetStream message, it processes the message by incrementing the counter and printing the message to the console. It then acknowledges the message using the `m.ack()` method.
13. It continues to retrieve and process more messages until the desired number of messages (`exArgs.msgCount`) is received.
14. Finally, it deletes the stream using the `jsm.deleteStream(exArgs.stream)` method, as we are done with it.
15. The method catches several exceptions that may occur during the execution and prints the corresponding error messages to the standard error stream.

This main method provides an example of how to create a pull-based subscriber, continuously pulling and processing messages with a given expiration.

The `main` method in the `NatsJsPullSubExpiresIn` class is responsible for demonstrating how to use pull subscriptions with a specified expiration time in JetStream. It performs the following steps:

1. Parses the command line arguments and sets default values.
2. Establishes a connection to the NATS server.
3. Creates a JetStreamManagement context using the connection.
4. Uses the JetStreamManagement context to create a stream if it doesn't already exist.
5. Creates a JetStream context using the connection.
6. Publishes messages to the specified subject in the background.
7. Builds the subscription options for the pull subscription.
8. Subscribes to the specified subject using the pull options.
9. Flushes the connection to ensure that all pending messages are sent.
10. Enters a loop that pulls messages with a maximum expiration time of 10 milliseconds.
11. Processes each pulled message and acknowledges it.
12. Deletes the stream when all messages have been processed.
13. Handles exceptions that may occur during the process.

Overall, the method demonstrates how to create and use pull subscriptions with message expiration in JetStream.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubExpiresIn_main.png)

## NatsJsPushSubBasicSync

**NatsJsPushSubBasicSync**

The `NatsJsPushSubBasicSync` class is an example of JetStream basic synchronous push subscribing. It is used to demonstrate message data setup by running `NatsJsPub` first.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe Basic Synchronous", args, usageString).defaultStream("example-stream").defaultSubject("example-subject").defaultMsgCount(0, // true indicated 0 means unlimited
    true).// .defaultDurable("push-sub-basic-sync-durable")
    build();
    int count = exArgs.msgCount < 1 ? Integer.MAX_VALUE : exArgs.msgCount;
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // The stream (and data) must exist
        exitIfStreamNotExists(nc, exArgs.stream);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Build our subscription options.
        // * A push subscription means the server will "push" us messages.
        // * Durable means the server will remember where we are if we use that name.
        // * Durable can be null or empty, the builder treats them the same.
        // * The stream name is not technically required. If it is not provided, the
        //   code building the subscription will look it up by making a request to the server.
        //   If you know the stream name, you might as well supply it and save a trip to the server.
        PushSubscribeOptions so = PushSubscribeOptions.builder().stream(exArgs.stream).durable(exArgs.durable).build();
        // Subscribe synchronously, then just wait for messages.
        JetStreamSubscription sub = js.subscribe(exArgs.subject, so);
        nc.flush(Duration.ofSeconds(5));
        int red = 0;
        // timeout can be Duration or millis
        Message msg = sub.nextMessage(Duration.ofSeconds(1));
        while (msg != null) {
            System.out.println("\nMessage Received:");
            if (msg.hasHeaders()) {
                System.out.println("  Headers:");
                for (String key : msg.getHeaders().keySet()) {
                    for (String value : msg.getHeaders().get(key)) {
                        System.out.printf("    %s: %s\n", key, value);
                    }
                }
            }
            System.out.printf("  Subject: %s\n  Data: %s\n", msg.getSubject(), new String(msg.getData(), StandardCharsets.UTF_8));
            System.out.println("  " + msg.metaData());
            // Because this is a synchronous subscriber, there's no auto-ack.
            // The default Consumer Configuration AckPolicy is Explicit
            // so we need to ack the message or it'll be redelivered.
            msg.ack();
            ++red;
            if (--count == 0) {
                msg = null;
            } else {
                // timeout can be Duration or millis
                msg = sub.nextMessage(1000);
            }
        }
        System.out.println("\n" + red + " message(s) were received.\n");
        sub.unsubscribe();
        nc.flush(Duration.ofSeconds(5));
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in class `io.nats.examples.jetstream.NatsJsPushSubBasicSync` is responsible for creating a push subscription to receive messages synchronously from a JetStream stream. Here is a step-by-step breakdown of what the method is doing:

1. Create an `ExampleArgs` object by parsing the command-line arguments and providing a usage string, default stream name, default subject, and default message count.
2. Set the `count` variable to either the provided message count or `Integer.MAX_VALUE` if no message count was provided.
3. Establish a connection to the NATS server using the options created by `ExampleUtils.createExampleOptions` method.
4. Check if the stream provided in the command-line arguments exists, and exit the program if it does not.
5. Get the JetStream context from the NATS connection.
6. Create subscription options for the push subscription using the provided stream and durable name from the command-line arguments.
7. Create a JetStream subscription by calling `js.subscribe` with the provided subject and subscription options.
8. Flush the connection to ensure that the subscription is established within 5 seconds.
9. Initialize a counter variable `red` to keep track of the number of received messages.
10. Use a loop to receive messages from the subscription using `sub.nextMessage`. If a message is received, the loop will continue, otherwise the loop will exit.
11. Print details of the received message, including headers, subject, and data.
12. Acknowledge the received message using `msg.ack()` to prevent redelivery.
13. Increment the `red` counter and check if the desired number of messages have been received. If so, set `msg` to `null` to exit the loop.
14. If more messages are expected, call `sub.nextMessage` to wait for the next message with a timeout of 1000 milliseconds.
15. After exiting the loop, print the number of received messages.
16. Unsubscribe from the JetStream subscription.
17. Flush the connection to ensure that the unsubscribe is processed within 5 seconds.
18. Handle any exceptions thrown during the execution of the method by printing the exception stack trace.

The `main` method in the `io.nats.examples.jetstream.NatsJsPushSubBasicSync` class provides a basic synchronous push subscription example in the JetStream messaging system. 

Here's a breakdown of what the method does:

1. It parses the command-line arguments using `ExampleArgs` to set the default values and build the example arguments object.
2. It establishes a connection to the NATS server using the options created from the example arguments.
3. It checks if the specified stream exists on the server and exits if it does not.
4. It creates a JetStream context by calling `nc.jetStream()`.
5. It builds the subscription options for the push subscription, including the stream and durable name.
6. It subscribes synchronously to the specified subject using the JetStream context and the subscription options.
7. It waits for messages using the `nextMessage` method, with a specified timeout.
8. For each message received, it prints the message headers, subject, and data using `System.out.println`.
9. It acknowledges the message to prevent it from being redelivered.
10. It repeats steps 7-9 until all desired messages have been received or the message count reaches zero.
11. It prints the total number of messages received.
12. It unsubscribes from the subscription and flushes the connection.
13. It handles any exceptions that occur during the execution of the method and prints the stack trace.
14. The method ends.

This method serves as an example for implementing a basic synchronous push subscriber using JetStream in the NATS messaging system.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubBasicSync_main.png)

## NatsJsPullSubIterateUseCases

**NatsJsPullSubIterateUseCases**

The `NatsJsPullSubIterateUseCases` class is an implementation that demonstrates various use cases of a pull subscription. It provides an example of how to iteratively pull messages using the `iterate` method, which allows specifying the batch size and the maximum wait duration. This class eliminates the need for manual handling of null values or subscription status.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using macro Iterate, Use Cases", args, usageString).defaultStream("iterate-uc-stream").defaultSubject("iterate-uc-subject").defaultDurable("iterate-uc-durable").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Build our consumer configuration and subscription options.
        // make sure the ack wait is sufficient to handle the reading and processing of the batch.
        ConsumerConfiguration cc = ConsumerConfiguration.builder().ackWait(Duration.ofMillis(2500)).build();
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).configuration(cc).build();
        // 0.1 Initialize. subscription
        // 0.2 Flush outgoing communication with/to the server, useful when app is both publishing and subscribing.
        System.out.println("\n----------\n0. Initialize the subscription and pull.");
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        // 1. iterate, but there are no messages yet.
        // -  Read the messages, get them all (0)
        System.out.println("----------\n1. There are no messages yet");
        Iterator<Message> iterator = sub.iterate(10, Duration.ofSeconds(3));
        List<Message> messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 0 total messages, we received: " + messages.size());
        // 2. Publish 10 messages
        // -  iterate messages, get 10
        System.out.println("----------\n2. Publish 10 which satisfies the batch");
        publish(js, exArgs.subject, "A", 10);
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 3. Publish 20 messages
        // -  iterate messages, only get 10
        System.out.println("----------\n3. Publish 20 which is larger than the batch size.");
        publish(js, exArgs.subject, "B", 20);
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 4. There are still messages left from the last
        // -  iterate messages, get 10
        System.out.println("----------\n4. Get the rest of the publish.");
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 5. Publish 5 messages
        // -  iterate messages, get 5
        // -  Since there are less than batch size we only get what the server has.
        System.out.println("----------\n5. Publish 5 which is less than batch size.");
        publish(js, exArgs.subject, "C", 5);
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 5 total messages, we received: " + messages.size());
        // 6. Publish 15 messages
        // -  iterate messages, only get 10
        System.out.println("----------\n6. Publish 15 which is more than the batch size.");
        publish(js, exArgs.subject, "D", 15);
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 7. There are 5 messages left
        // -  iterate messages, only get 5
        System.out.println("----------\n7. There are 5 messages left.");
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 5 messages, we received: " + messages.size());
        // 8. Read but don't ack.
        // -  iterate messages, get 10, but either take too long to ack them or don't ack them
        System.out.println("----------\n8. iterate but don't ack.");
        publish(js, exArgs.subject, "E", 10);
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        System.out.println("We should have received 10 message, we received: " + messages.size());
        // longer than the ackWait
        sleep(3000);
        // 9. iterate messages,
        // -  get the 10 messages we didn't ack
        System.out.println("----------\n9. iterate, get the messages we did not ack.");
        iterator = sub.iterate(10, Duration.ofSeconds(3));
        messages = report(iterator);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 message, we received: " + messages.size());
        System.out.println("----------\n");
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in the `NatsJsPullSubIterateUseCases` class is performing the following steps:

1. It parses the command line arguments using the `ExampleArgs` class, providing default values for the stream, subject, and durable name if they are not provided.
2. It establishes a connection to the NATS server using the `Nats.connect` method.
3. It creates a JetStreamManagement context using the `jetStreamManagement` method of the connection.
4. It uses the `createStreamExitWhenExists` method to create a stream if it doesn't already exist.
5. It creates a JetStream context using the `jetStream` method of the connection.
6. It configures a consumer with an acknowledgment wait time of 2500 milliseconds using the `ConsumerConfiguration` class.
7. It creates a `PullSubscribeOptions` object with the provided durable name and consumer configuration.
8. It initializes the subscription and performs a flush to ensure that all outgoing communications with the server are completed.
9. It prints the message "0. Initialize the subscription and pull".
10. It subscribes to the subject using the pull options and assigns the resulting `JetStreamSubscription` object to the `sub` variable.
11. It creates an iterator using the `iterate` method of the subscription, specifying a batch size of 10 and a duration of 3 seconds.
12. It reports the received messages by calling the `report` method and assigns the result to the `messages` variable.
13. It acknowledges each message by calling the `ack` method on each message in the `messages` list.
14. It prints the message "We should have received 0 total messages, we received: `messages.size()`".
15. It repeats steps 11-14 for the following cases:

    - When there are no messages yet (prints "1. There are no messages yet").
    - When 10 messages are published (prints "2. Publish 10 which satisfies the batch").
    - When 20 messages are published (prints "3. Publish 20 which is larger than the batch size").
    - When there are still messages left from the last iteration (prints "4. Get the rest of the publish").
    - When 5 messages are published (prints "5. Publish 5 which is less than batch size").
    - When 15 messages are published (prints "6. Publish 15 which is more than the batch size").
    - When there are 5 messages left (prints "7. There are 5 messages left").
    - When 10 messages are published but not acknowledged (prints "8. Iterate but don't ack").
    - When 10 messages that were not acknowledged are retrieved again (prints "9. Iterate, get the messages we did not ack").
    
16. Finally, it deletes the stream using the `deleteStream` method of the JetStreamManagement context.
17. It handles various exceptions that may occur during the execution of the method and prints the corresponding error message.

The `main` method in the `NatsJsPullSubIterateUseCases` class is responsible for demonstrating and testing the usage of pull subscriptions with the "iterate" mode in JetStream. 

Here are the steps performed by the method:

1. It initializes the required configuration for the example.
2. It establishes a connection to the NATS server using the provided example options.
3. It creates a JetStreamManagement context to manage JetStream resources.
4. It uses a utility method to create a stream if it doesn't exist already.
5. It creates a JetStream context to interact with JetStream.
6. It configures the consumer options, including the acknowledgment wait duration.
7. It subscribes to the specified subject with the configured options.
8. It flushes any pending communication with the server.
9. It performs various iterations to pull and process messages from the subscription:
  a. It demonstrates an iteration where no messages are received yet.
  b. It publishes 10 messages to the subject and iterates to retrieve them.
  c. It publishes an additional 20 messages to the subject and iterates to retrieve 10 of them (due to the batch size).
  d. It performs another iteration to retrieve the remaining messages from the previous step.
  e. It publishes 5 messages to the subject and iterates to retrieve them.
  f. It publishes 15 messages to the subject and iterates to retrieve 10 of them (due to the batch size).
  g. It performs another iteration to retrieve the remaining 5 messages from the previous step.
  h. It publishes 10 messages to the subject but intentionally does not acknowledge them.
  i. It waits for a duration longer than the acknowledgment wait period.
  j. It performs another iteration to retrieve the non-acknowledged messages from the previous step.
10. It prints the received messages count after each iteration.
11. Finally, it deletes the stream used in the example.

The method also handles exceptions that may occur during the execution of the example, including JetStreamStatusException, JetStreamApiException, IOException, TimeoutException, and InterruptedException.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubIterateUseCases_main.png)

## NatsJsPubAsync2

**NatsJsPubAsync2**

The `NatsJsPubAsync2` class is an example class that demonstrates asynchronous and future publishing using JetStream. It showcases a scenario where the handling of pub acknowledgements is carried out in a separate thread.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Publish Async 2", args, usageString).defaultStream("example-stream").defaultSubject("example-subject").defaultMessage("hello").defaultMsgCount(10).build();
    String hdrNote = exArgs.hasHeaders() ? ", with " + exArgs.headers.size() + " header(s)" : "";
    System.out.printf("\nPublishing to %s%s. Server is %s\n\n", exArgs.subject, hdrNote, exArgs.server);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStream context.  This hangs off the original connection
        // allowing us to produce data to streams and consume data from
        // JetStream consumers.
        JetStream js = nc.jetStream();
        // See the NatsJsManageStreams example or the NatsJsUtils for examples on how to create the stream
        NatsJsUtils.createStreamOrUpdateSubjects(nc, exArgs.stream, exArgs.subject);
        class Helper {

            Message msg;

            CompletableFuture<PublishAck> future;
        }
        int stop = exArgs.msgCount < 2 ? 2 : exArgs.msgCount + 1;
        CountDownLatch ackLatch = new CountDownLatch(stop - 1);
        LinkedBlockingQueue<Helper> queue = new LinkedBlockingQueue<>();
        LinkedBlockingQueue<Helper> redo = new LinkedBlockingQueue<>();
        new Thread(() -> {
            while (ackLatch.getCount() > 0) {
                Helper h;
                try {
                    // get an item from the queue
                    h = queue.take();
                } catch (InterruptedException e) {
                    throw new RuntimeException(e);
                }
                try {
                    // if the future is done
                    if (h.future.isDone()) {
                        PublishAck pa = h.future.get();
                        // if it gets here the ack is fine
                        System.out.println("Pub ack received " + pa);
                        ackLatch.countDown();
                    } else {
                        // not done yet, put it back in the queue
                        // don't count it b/c we are not done with it.
                        queue.add(h);
                    }
                } catch (InterruptedException e) {
                    redo.add(h);
                    ackLatch.countDown();
                    // do something
                } catch (ExecutionException e) {
                    // do something, the ack probably failed.
                    // may need to republish, the helper has the message
                    redo.add(h);
                    ackLatch.countDown();
                }
            }
        }).start();
        new Thread(() -> {
            for (int x = 1; x < stop; x++) {
                // make unique message data if you want more than 1 message
                String data = exArgs.msgCount < 2 ? exArgs.message : exArgs.message + "-" + x;
                // create a typical NATS message
                Message msg = NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(data, StandardCharsets.UTF_8).build();
                System.out.printf("Publishing message %s on subject %s.\n", data, exArgs.subject);
                // Publish a message, put it in a helper along with the future
                Helper h = new Helper();
                h.msg = msg;
                h.future = js.publishAsync(msg);
                queue.add(h);
            }
            // if all the acks haven't finished, we should check for redo
            while (ackLatch.getCount() > 0) {
                try {
                    Helper h = redo.poll(10, TimeUnit.MILLISECONDS);
                    if (h != null) {
                        System.out.printf("RE publishing message %s.\n", new String(h.msg.getData()));
                        h.future = js.publishAsync(h.msg);
                        queue.add(h);
                    }
                } catch (InterruptedException e) {
                    // ignore or do something
                }
            }
        }).start();
        ackLatch.await();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsJsPubAsync2` class is used to publish messages asynchronously using NATS and JetStream. Here is a step-by-step breakdown of what the method is doing:

1. It starts by parsing command-line arguments and creating an `ExampleArgs` object with default values if they are not provided. These arguments include the stream name, subject name, message content, and message count.

2. It prints a message to the console to indicate the publishing destination (subject) and the server being used.

3. It establishes a connection to the NATS server using the `Nats.connect` method and creates a JetStream context using the `nc.jetStream()` method.

4. It checks if the stream and subject exist and creates them if not using the `createStreamOrUpdateSubjects` method from the `NatsJsUtils` class.

5. It defines an inner class named `Helper` that holds a message and a `CompletableFuture` object for tracking acknowledgments.

6. It determines the number of messages to publish based on the provided message count. If `msgCount` is less than 2, it sets `stop` to 2, otherwise, it sets `stop` to `msgCount + 1`.

7. It initializes a `CountDownLatch` named `ackLatch` with a count of `stop - 1`.

8. It creates two `LinkedBlockingQueue` objects named `queue` and `redo` to hold instances of the `Helper` class.

9. It creates a new thread that continuously takes `Helper` instances from the `queue` and processes them until all acknowledgments are received.

10. Inside the thread, it checks if the future associated with the `Helper` is done. If it is, it retrieves the `PublishAck` object and prints a message indicating that the acknowledgment is received. It then decreases the count of the `ackLatch` by calling `ackLatch.countDown()`. If the future is not done yet, it puts the `Helper` back into the `queue` for further processing.

11. It creates another thread that loops from 1 to `stop` (exclusive). Inside the loop, it creates a unique data string by appending the loop index to the message content if `msgCount` is greater than 1. It then creates a NATS message object and puts it into a `Helper` instance. Next, it publishes the message asynchronously using the `js.publishAsync` method and adds the `Helper` object to the `queue`.

12. After the loop, the thread checks if all acknowledgments have been received by counting the remaining items in the `ackLatch`. If there are still pending acknowledgments, it checks the `redo` queue for messages that need to be republished. If a message is found, it prints a message indicating that it is being republished, publishes the message asynchronously again, and adds the `Helper` object to the `queue`. This process continues until all acknowledgments are received.

13. Finally, it waits for all acknowledgments to be received by calling `ackLatch.await()` and catches any exceptions that occur during the process, printing the stack trace.

This method provides a way to publish messages asynchronously using NATS and JetStream, ensuring that acknowledgments are received before completion.

The `main` method `io.nats.examples.jetstream.NatsJsPubAsync2.main` is responsible for publishing messages asynchronously to a JetStream stream in a NATS server. 

It starts by parsing the command-line arguments and setting up the necessary configuration for publishing. It then establishes a connection to the NATS server.

After establishing the connection, it creates a JetStream context and ensures that the specified stream and subject are available for publishing.

The method then creates two threads: one for consuming the acknowledgments for each published message and another for publishing the messages asynchronously.

The acknowledgment-consuming thread continuously checks the queue for completed futures. If an acknowledgment is received, it prints the acknowledgment message and counts it down. If an exception occurs, it handles the appropriate action and counts down the latch.

The message-publishing thread iterates from 1 to the specified message count (or 2 as the minimum). For each iteration, it creates a unique message data if there is more than one message. It then builds a NATS message object and adds it to the queue along with its associated future for publishing.

If all the acknowledgments haven't finished, the thread checks the redo queue for any failed or interrupted messages. If there are any, it republishes the message and adds it back to the queue.

Finally, the method waits until all acknowledgments have been received by calling `ackLatch.await()`. If any exception occurs during this process, it prints the stack trace.

Overall, this method sets up the necessary configuration, establishes a connection to NATS server, creates a JetStream context, publishes messages asynchronously, and handles message acknowledgments and exceptions.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPubAsync2_main.png)

## Helper

**Helper**

The `Helper` class is a utility class that provides various helper methods for common tasks. It encapsulates reusable code and simplifies the implementation process for software engineers. With the `Helper` class, developers can quickly and efficiently perform complex operations without having to write repetitive code. This class enhances code reusability and promotes modularization in software development.
## NatsJsPushSubFilterSubject

**NatsJsPushSubFilterSubject**

This class, `NatsJsPushSubFilterSubject`, is used for demonstrating JetStream push subscribing with a filter on the subjects. It provides an example of how to implement this functionality.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe with Filter Subject", args, usageString).defaultStream("fs-stream").defaultSubject("fs-subject").build();
    String subjectWild = exArgs.subject + ".*";
    String subjectA = exArgs.subject + ".A";
    String subjectB = exArgs.subject + ".B";
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, subjectWild);
        // Create our JetStream context to publish and receive JetStream messages.
        JetStream js = nc.jetStream();
        publish(js, subjectA, 1);
        publish(js, subjectB, 1);
        publish(js, subjectA, 1);
        publish(js, subjectB, 1);
        // 1. create a subscription that subscribes to the wildcard subject
        ConsumerConfiguration cc = ConsumerConfiguration.builder().ackPolicy(// don't want to worry about acking messages.
        AckPolicy.None).build();
        PushSubscribeOptions pso = PushSubscribeOptions.builder().configuration(cc).build();
        JetStreamSubscription sub = js.subscribe(subjectWild, pso);
        nc.flush(Duration.ofSeconds(5));
        Message m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("\n1A1. Message should be from '" + subjectA + "', Sequence #1. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("1B2. Message should be from '" + subjectB + "', Sequence #2. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("1A3. Message should be from '" + subjectA + "', Sequence #3. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("1B4. Message should be from '" + subjectB + "', Sequence #4. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        // 2. create a subscription that subscribes only to the A subject
        cc = ConsumerConfiguration.builder().ackPolicy(// don't want to worry about acking messages.
        AckPolicy.None).filterSubject(subjectA).build();
        pso = PushSubscribeOptions.builder().configuration(cc).build();
        sub = js.subscribe(subjectWild, pso);
        nc.flush(Duration.ofSeconds(5));
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("\n2A1. Message should be from '" + subjectA + "', Sequence #1. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("2A3. Message should be from '" + subjectA + "', Sequence #3. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("2x. Message should be null: " + m);
        // 3. create a subscription that subscribes only to the A subject
        cc = ConsumerConfiguration.builder().ackPolicy(// don't want to worry about acking messages.
        AckPolicy.None).filterSubject(subjectB).build();
        pso = PushSubscribeOptions.builder().configuration(cc).build();
        sub = js.subscribe(subjectWild, pso);
        nc.flush(Duration.ofSeconds(5));
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("\n3A2. Message should be from '" + subjectB + "', Sequence #2. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("3A4. Message should be from '" + subjectB + "', Sequence #4. " + "It was: '" + m.getSubject() + "', Seq #" + m.metaData().streamSequence());
        m = sub.nextMessage(Duration.ofSeconds(1));
        System.out.println("3x. Message should be null: " + m);
        System.out.println();
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
## Description of the `main` method in class `io.nats.examples.jetstream.NatsJsPushSubFilterSubject`

1. Initialize `exArgs` using `ExampleArgs.builder` with the provided arguments, usage string, default stream, and default subject.
2. Create wildcard subject by concatenating `exArgs.subject` with ".*".
3. Create subjectA by concatenating `exArgs.subject` with ".A".
4. Create subjectB by concatenating `exArgs.subject` with ".B".
5. Connect to the NATS server using `Nats.connect` and pass the example options.
6. Create a JetStreamManagement context using `nc.jetStreamManagement()`.
7. Create a stream if it doesn't exist yet using `createStreamExitWhenExists` utility function, with the JetStreamManagement context, stream name from `exArgs`, and wildcard subject.
8. Create a JetStream context using `nc.jetStream()`.
9. Publish 1 message to subjectA using `publish` utility function and JetStream context.
10. Publish 1 message to subjectB using `publish` utility function and JetStream context.
11. Publish another message to subjectA using `publish` utility function and JetStream context.
12. Publish another message to subjectB using `publish` utility function and JetStream context.
13. Create a `ConsumerConfiguration` with `AckPolicy.None` to configure the next subscription.
14. Create `PushSubscribeOptions` with the consumer configuration.
15. Subscribe to the wildcard subject with the push subscribe options using `js.subscribe`.
16. Flush the connection to ensure all messages are sent before proceeding.
17. Retrieve the next message from the subscription using `sub.nextMessage` with a timeout of 1 second.
18. Print the message subject, sequence number, and metadata to the console.
19. Repeat steps 17 and 18 for the remaining messages.
20. Create a new consumer configuration with the filter subject set to subjectA.
21. Create new push subscribe options with the updated consumer configuration.
22. Subscribe to the wildcard subject with the updated push subscribe options.
23. Flush the connection and retrieve the next message from the subscription for subjectA.
24. Repeat steps 23 and 24 for the remaining messages.
25. Create a new consumer configuration with the filter subject set to subjectB.
26. Create new push subscribe options with the updated consumer configuration.
27. Subscribe to the wildcard subject with the updated push subscribe options.
28. Flush the connection and retrieve the next message from the subscription for subjectB.
29. Repeat steps 28 and 29 for the remaining messages.
30. Print a newline character to the console.
31. Delete the stream using the JetStreamManagement context and the stream name from `exArgs`.
32. Catch any exceptions and print the stack trace.

The `main` method of the `NatsJsPushSubFilterSubject` class is used to demonstrate how to create and use JetStream subscriptions with filter subjects. 

In this method, the following steps are performed:

1. First, it creates an instance of `ExampleArgs` with the given arguments and default values.
2. Then, it establishes a connection to the NATS server using the provided options.
3. Next, it creates a JetStreamManagement context to manage JetStream resources.
4. It uses the utility method `createStreamExitWhenExists` to create a stream with a wildcard subject if it does not already exist.
5. After that, it creates a JetStream context for publishing and receiving JetStream messages.
6. It publishes four messages to two different subjects (`subjectA` and `subjectB`).
7. Then, it creates a subscription that subscribes to the wildcard subject using the `PushSubscribeOptions` and `ConsumerConfiguration` with an `AckPolicy.None`.
8. It waits for messages to be received from the subscription, and then prints the subject and sequence number of each message.
9. Next, it creates another subscription that subscribes only to subjectA using the `PushSubscribeOptions` and `ConsumerConfiguration` with an `AckPolicy.None` and a filter subject of `subjectA`.
10. It waits for messages to be received from this subscription and prints the subject and sequence number of each message.
11. Similarly, it creates a third subscription that subscribes only to subjectB using the `PushSubscribeOptions` and `ConsumerConfiguration` with an `AckPolicy.None` and a filter subject of `subjectB`.
12. It waits for messages to be received from this subscription and prints the subject and sequence number of each message.
13. Finally, it deletes the stream that was created earlier using the JetStreamManagement context.

Overall, this method demonstrates how to create and use JetStream subscriptions with filter subjects in the NATS messaging system.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubFilterSubject_main.png)

## NatsJsPullSubExpiresInUseCases

**NatsJsPullSubExpiresInUseCases**

The NatsJsPullSubExpiresInUseCases class demonstrates miscellaneous use cases of a pull subscription with expiration. It provides an example of how to use the method pullExpiresIn(int batchSize, Duration or millis expiresIn) to set a expiration time for a pull subscription.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using primitive Batch With Expire, Use Cases", args, usageString).defaultStream("expires-in-uc-ack-stream").defaultSubject("expires-in-uc-ack-subject").defaultDurable("expires-in-uc-ack-durable").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Build our subscription options.
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).build();
        // 0.1 Initialize. subscription
        // 0.2 Flush outgoing communication with/to the server, useful when app is both publishing and subscribing.
        // 0.3 Start the pull, you don't have to call this again because AckMode.NEXT
        // -  When we ack a batch message the server starts preparing or adding to the next batch.
        System.out.println("\n----------\n0. Initialize the subscription and pull.");
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        // 1. Publish some that is less than the batch size.
        System.out.println("\n----------\n1. Publish some amount of messages, but not entire batch size.");
        publish(js, exArgs.subject, "A", 6);
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        List<Message> messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 6 total messages, we received: " + messages.size());
        // 2. Publish some more covering our pull size...
        System.out.println("----------\n2. Publish more than the batch size.");
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        publish(js, exArgs.subject, "B", 14);
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 3. There are still 4 messages from B, but the batch was finished
        // -  won't get any messages until a pull is issued.
        System.out.println("----------\n3. Read without issuing a pull.");
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 0 total messages, we received: " + messages.size());
        // 4. re-issue the pull to get the last 4
        System.out.println("----------\n4. Issue the pull to get the last 4.");
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 4 total messages, we received: " + messages.size());
        // 5. publish a lot of messages
        System.out.println("----------\n5. Publish a lot of messages. The last pull was under the batch size.");
        System.out.println("   Issue another pull with batch size less than number of messages.");
        publish(js, exArgs.subject, "C", 25);
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 6. there are still more messages
        System.out.println("----------\n6. Still more messages. Issue another pull with batch size less than number of messages.");
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 7. there are still more messages
        System.out.println("----------\n7. Still more messages. Issue another pull with batch size more than number of messages.");
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 5 total messages, we received: " + messages.size());
        // 8. we got them all
        System.out.println("----------\n8. No messages left.");
        sub.pullExpiresIn(10, Duration.ofMillis(1200));
        messages = readMessagesAck(sub, Duration.ofSeconds(2));
        System.out.println("We should have received 0 total messages, we received: " + messages.size());
        System.out.println("----------\n");
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in class `io.nats.examples.jetstream.NatsJsPullSubExpiresInUseCases` performs the following steps:

1. It parses and builds the command line arguments using `ExampleArgs.builder` and sets default values for stream, subject, and durable.
2. It establishes a connection to the NATS server using `Nats.connect`.
3. It initializes the JetStreamManagement context using `nc.jetStreamManagement`.
4. It creates a stream in memory using the `createStreamExitWhenExists` utility.
5. It initializes the JetStream context using `nc.jetStream`.
6. It builds the pull subscription options using `PullSubscribeOptions.builder`.
7. It initializes the pull subscription by calling `js.subscribe` and stores the subscription in `sub`.
8. It flushes the connection's outgoing communication with the server.
9. It prints a message indicating that the subscription and pull are being initialized.
10. It publishes six messages with the subject and payload.
11. It calls `sub.pullExpiresIn` to start pulling messages from the server, specifying a timeout of 10 milliseconds.
12. It reads the messages from the subscription using `readMessagesAck` and stores them in `messages`.
13. It prints the number of messages received.
14. It prints a message indicating that more messages than the batch size will be published.
15. It calls `sub.pullExpiresIn` again to continue pulling messages.
16. It publishes 14 messages with the subject and payload.
17. It reads the messages from the subscription and stores them in `messages`.
18. It prints the number of messages received.
19. It prints a message indicating that a pull will be issued without actually pulling any messages.
20. It reads the messages from the subscription and stores them in `messages`.
21. It prints the number of messages received.
22. It prints a message indicating that a pull will be issued to get the remaining messages.
23. It calls `sub.pullExpiresIn` again to continue pulling messages.
24. It reads the messages from the subscription and stores them in `messages`.
25. It prints the number of messages received.
26. It prints a message indicating that a lot of messages will be published.
27. It prints a message indicating that another pull will be issued with a batch size less than the number of messages.
28. It publishes 25 messages with the subject and payload.
29. It calls `sub.pullExpiresIn` again to continue pulling messages.
30. It reads the messages from the subscription and stores them in `messages`.
31. It prints the number of messages received.
32. It prints a message indicating that there are still more messages.
33. It calls `sub.pullExpiresIn` again to continue pulling messages.
34. It reads the messages from the subscription and stores them in `messages`.
35. It prints the number of messages received.
36. It prints a message indicating that there are still more messages.
37. It calls `sub.pullExpiresIn` again to continue pulling messages, specifying a larger batch size.
38. It reads the messages from the subscription and stores them in `messages`.
39. It prints the number of messages received.
40. It prints a message indicating that there are no more messages.
41. It calls `sub.pullExpiresIn` again to continue pulling messages.
42. It reads the messages from the subscription and stores them in `messages`.
43. It prints the number of messages received.
44. It prints a message indicating that the processing is complete.
45. It deletes the stream using `jsm.deleteStream`.
46. It catches any exceptions that may occur during the execution of the method and prints them to the standard error.

The `main` method `NatsJsPullSubExpiresInUseCases` class is a use case example of using pull subscriptions with an expiration timer in JetStream. 

This method performs the following actions:
- Initializes and configures the example arguments.
- Establishes a connection to the NATS server.
- Creates a JetStreamManagement context and uses it to create a stream stored in memory.
- Creates a JetStream context.
- Sets up the pull subscription options.
- Initializes the subscription and starts the pull.
- Publishes messages to the specified subject.
- Reads the messages received from the pull subscription.
- Prints the number of messages received.

The method demonstrates different scenarios of publishing messages and pulling them from the subscription using various batch sizes and expiration timers.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubExpiresInUseCases_main.png)

## NatsJsPullSubNoWaitUseCases

**NatsJsPullSubNoWaitUseCases**

The `NatsJsPullSubNoWaitUseCases` class is a public class that provides examples of various use cases for a pull subscription. These examples include demonstrating the functionality of batch size and no wait pull using the `pullNoWait(int batchSize)` method.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using primitive No Wait, Use Cases", args, usageString).defaultStream("nowait-uc-stream").defaultSubject("nowait-uc-subject").defaultDurable("nowait-uc-durable").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Build our subscription options.
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).build();
        // 0.1 Initialize. subscription
        // 0.2 DO NOT start the pull, no wait works differently than regular pull.
        //     With no wait, we have to start the pull the first time and every time the
        //     batch size is exhausted or no waits out.
        // 0.3 Flush outgoing communication with/to the server, useful when app is both publishing and subscribing.
        System.out.println("\n----------\n0. Initialize the subscription and pull.");
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        // 1. Start the pull, but there are no messages yet.
        // -  Read the messages
        // -  Since there are less than the batch size, we get them all (0)
        System.out.println("----------\n1. There are no messages yet");
        sub.pullNoWait(10);
        List<Message> messages = readMessagesAck(sub);
        System.out.println("We should have received 0 total messages, we received: " + messages.size());
        // 2. Publish 10 messages
        // -  Start the pull
        // -  Read the messages
        // -  Since there are exactly the batch size we get them all
        System.out.println("----------\n2. Publish 10 which satisfies the batch");
        publish(js, exArgs.subject, "A", 10);
        sub.pullNoWait(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 3. Publish 20 messages
        // -  Start the pull
        // -  Read the messages
        System.out.println("----------\n3. Publish 20 which is larger than the batch size.");
        publish(js, exArgs.subject, "B", 20);
        sub.pullNoWait(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 4. There are still messages left from the last
        // -  Start the pull
        // -  Read the messages
        System.out.println("----------\n4. Get the rest of the publish.");
        sub.pullNoWait(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 5. Publish 5 messages
        // -  Start the pull
        // -  Read the messages
        System.out.println("----------\n5. Publish 5 which is less than batch size.");
        publish(js, exArgs.subject, "C", 5);
        sub.pullNoWait(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 5 total messages, we received: " + messages.size());
        // 6. Publish 14 messages
        // -  Start the pull
        // -  Read the messages
        // -  we do NOT get a nowait status message if there are more or equals messages than the batch
        System.out.println("----------\n6. Publish 14 which is more than the batch size.");
        publish(js, exArgs.subject, "D", 14);
        sub.pullNoWait(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 7. There are 4 messages left
        // -  Start the pull
        // -  Read the messages
        // -  Since there are less than batch size the last message we get will be a status 404 message.
        System.out.println("----------\n7. There are 4 messages left, which is less than the batch size.");
        sub.pullNoWait(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 4 messages, we received: " + messages.size());
        System.out.println("----------\n");
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in the `NatsJsPullSubNoWaitUseCases` class performs the following steps:

1. It initializes the `ExampleArgs` object by calling the `builder` method with the title of the example, the command line arguments, and the usage string.
2. It establishes a connection to the NATS server using `Nats.connect()` and stores the connection object in the `nc` variable.
3. It creates a `JetStreamManagement` object `jsm` by calling `nc.jetStreamManagement()`.
4. It uses a utility method `createStreamExitWhenExists` to create a stream in memory if it does not already exist.
5. It creates a `JetStream` object `js` by calling `nc.jetStream()`.
6. It builds the subscription options by creating a `PullSubscribeOptions` object with the durable name specified in the `exArgs`.
7. It prints a message to indicate the start of the initialize and pull subscription.
8. It subscribes to the subject specified in `exArgs` and assigns the subscription object to the `sub` variable.
9. It flushes the outgoing communication with the server using `nc.flush()` to ensure that all pending messages are sent.
10. It prints a message indicating that there are no messages yet.
11. It calls `sub.pullNoWait(10)` to start the pull operation with a batch size of 10.
12. It reads the messages from the subscription by calling `readMessagesAck(sub)` and stores them in the `messages` list.
13. It prints the number of messages received.
14. It publishes 10 messages to the subject specified in `exArgs`.
15. It calls `sub.pullNoWait(10)` to start the pull operation again.
16. It reads the messages from the subscription and stores them in the `messages` list.
17. It prints the number of messages received.
18. It publishes 20 messages to the subject specified in `exArgs`.
19. It calls `sub.pullNoWait(10)` to start the pull operation again.
20. It reads the messages from the subscription and stores them in the `messages` list.
21. It prints the number of messages received.
22. It calls `sub.pullNoWait(10)` again to get the remaining messages.
23. It reads the messages from the subscription and stores them in the `messages` list.
24. It prints the number of messages received.
25. It publishes 5 messages to the subject specified in `exArgs`.
26. It calls `sub.pullNoWait(10)` to start the pull operation again.
27. It reads the messages from the subscription and stores them in the `messages` list.
28. It prints the number of messages received.
29. It publishes 14 messages to the subject specified in `exArgs`.
30. It calls `sub.pullNoWait(10)` to start the pull operation again.
31. It reads the messages from the subscription and stores them in the `messages` list.
32. It prints the number of messages received.
33. It calls `sub.pullNoWait(10)` again to get the remaining messages.
34. It reads the messages from the subscription and stores them in the `messages` list.
35. It prints the number of messages received.
36. It prints a separator line.
37. It deletes the stream specified in `exArgs` using the `deleteStream` method of the `JetStreamManagement` object `jsm`.
38. It catches and prints any `RuntimeException`, `JetStreamApiException`, `IOException`, `TimeoutException`, or `InterruptedException` that may occur during the execution.

Note: The code includes comments that provide additional explanations for each step.

The `main` method defined in the class `NatsJsPullSubNoWaitUseCases` is used to demonstrate the use cases of pull subscription with the "no wait" feature in the NATS Java library. 

Here is a summary of what the method does:

1. It parses the command-line arguments and creates an `ExampleArgs` object.
2. It establishes a connection to the NATS server using the provided server options.
3. It creates a JetStreamManagement context to manage JetStream operations.
4. It uses a utility method to create a stream in JetStream if it does not already exist.
5. It creates a JetStream context for publishing and subscribing to messages.
6. It initializes the pull subscription options.
7. It starts the pull subscription, but since there are no messages yet, it does not receive any messages.
8. It publishes 10 messages to the specified subject.
9. It starts the pull subscription again and receives all the 10 messages because the batch size is satisfied.
10. It publishes 20 messages to the subject.
11. It starts the pull subscription again and receives only 10 messages because the batch size is exhausted.
12. It continues to pull the remaining messages until all are received.
13. It publishes 5 messages to the subject.
14. It starts the pull subscription again and receives the 5 messages because they are less than the batch size.
15. It publishes 14 messages to the subject.
16. It starts the pull subscription again and receives 10 messages because the batch size is satisfied.
17. It continues to pull the remaining messages until there are only 4 messages left.
18. It starts the pull subscription again and receives the remaining 4 messages.
19. Finally, it deletes the stream from JetStream as it is no longer needed.

The method also handles various exceptions that may occur during the process and prints out appropriate error messages.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubNoWaitUseCases_main.png)

## NatsJsPullSubMultipleWorkers

**NatsJsPullSubMultipleWorkers**

The `NatsJsPullSubMultipleWorkers` class demonstrates JetStream pull subscribing using a durable consumer and sharing the processing of messages. This example includes multiple subscriptions for the same consumer, although in a real application, these subscriptions would usually run in separate environments to enable horizontal scaling. This class showcases the functionality of subscriptions and emphasizes that a typical application may have multiple consumers handling different subject processing, as well as publishing and subscribing activities.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe, Durable Consumer, Shared Processing", args, usageString).defaultStream("psmw-stream").defaultSubject("psmw-subject").defaultDurable("psmw-durable").defaultMsgCount(100).defaultSubCount(5).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Pre-create a durable pull consumer
        ConsumerConfiguration cc = ConsumerConfiguration.builder().durable(exArgs.durable).ackPolicy(AckPolicy.All).build();
        jsm.addOrUpdateConsumer(exArgs.stream, cc);
        // Create our JetStream context
        JetStream js = nc.jetStream();
        System.out.println();
        // Setup the subscribers
        // - the PullSubscribeOptions can be re-used since all the subscribers are the same
        // - use a concurrent integer to track all the messages received
        // - have a list of subscribers and threads so I can track them
        PullSubscribeOptions pso = PullSubscribeOptions.bind(exArgs.stream, exArgs.durable);
        AtomicInteger allReceived = new AtomicInteger();
        List<JsPullSubWorker> subscribers = new ArrayList<>();
        List<Thread> subThreads = new ArrayList<>();
        for (int id = 1; id <= exArgs.subCount; id++) {
            // setup the subscription
            JetStreamSubscription sub = js.subscribe(exArgs.subject, pso);
            // create and track the runnable
            JsPullSubWorker qs = new JsPullSubWorker(id, exArgs, js, sub, allReceived);
            subscribers.add(qs);
            // create, track and start the thread
            Thread t = new Thread(qs);
            subThreads.add(t);
            t.start();
        }
        // flush outgoing communication with/to the server
        nc.flush(Duration.ofSeconds(1));
        // create and start the publishing
        Thread pubThread = new Thread(new JsPublisher(js, exArgs));
        pubThread.start();
        // wait for all threads to finish
        pubThread.join();
        for (Thread t : subThreads) {
            t.join();
        }
        // report
        for (JsPullSubWorker sub : subscribers) {
            sub.report();
        }
        System.out.println();
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in class `io.nats.examples.jetstream.NatsJsPullSubMultipleWorkers` performs the following steps:

1. Create an `ExampleArgs` object by parsing the command line arguments and setting default values for various parameters.
2. Establish a connection to the NATS server using the options specified in `ExampleUtils.createExampleOptions`.
3. Retrieve a `JetStreamManagement` object from the connection to manage JetStream features.
4. Use the `createStreamExitWhenExists` utility method to create a stream in memory (if it does not already exist).
5. Create a `ConsumerConfiguration` object with the specified durable subscription and acknowledgement policy.
6. Add or update the consumer for the stream using the `addOrUpdateConsumer` method of the `JetStreamManagement` object.
7. Retrieve a `JetStream` object from the connection to interact with JetStream.
8. Print an empty line.
9. Set up the subscribers:
   - Create a `PullSubscribeOptions` object with the specified stream and durable subscription.
   - Initialize an `AtomicInteger` to track the number of received messages.
   - Initialize empty lists to store the subscribers and their corresponding threads.
10. Iterate from 1 to the specified `subCount`:
    - Subscribe to the specified subject using the `subscribe` method of the `JetStream` object.
    - Create a `JsPullSubWorker` object with the current `id`, `exArgs`, `js`, `sub`, and `allReceived` values.
    - Add the new subscriber to the list of subscribers.
    - Create a new thread for the subscriber and add it to the list of threads.
    - Start the thread.
11. Flush any outgoing communication with the NATS server.
12. Create and start a new thread for publishing messages using the `JsPublisher` class.
13. Wait for the publishing thread to finish.
14. Wait for all subscriber threads to finish.
15. Iterate over the list of subscribers and call the `report` method to display the statistics of each subscriber.
16. Print an empty line.
17. Delete the stream using the `deleteStream` method of the `JetStreamManagement` object.
18. Catch any runtime exceptions and print them.
19. Catch specific exceptions and print them.
20. The method ends.

Note: This description assumes familiarity with the NATS Java client library and its associated JetStream features.

The `main` method in class `NatsJsPullSubMultipleWorkers` is responsible for running a program that demonstrates the usage of pulling subscribers with multiple workers in NATS JetStream.

Here is a brief description of what the method does:

1. It parses the command-line arguments using `ExampleArgs` to configure the program.
2. It establishes a connection to the NATS server using the provided server URL.
3. It creates a JetStreamManagement context to manage JetStream operations.
4. It checks if the stream and subject specified in the arguments exist and creates them if they don't.
5. It creates a durable pull consumer with the specified settings.
6. It creates a JetStream context to interact with JetStream.
7. It sets up multiple subscribers, each represented by an instance of `JsPullSubWorker`.
8. Each subscriber is assigned a subscription to the specified subject using the `PullSubscribeOptions`.
9. Each subscriber runs in a separate thread.
10. It flushes outgoing communication with the server.
11. It starts a separate thread for publishing messages using the `JsPublisher` runnable.
12. It waits for all the threads to finish.
13. It reports the number of messages received by each subscriber.
14. It deletes the stream since it is no longer needed.
15. It handles exceptions that may occur during the program execution and prints error messages to the standard error stream.

Overall, this method sets up and runs multiple pulling subscribers that receive messages from a NATS JetStream stream and reports the number of messages received by each subscriber.
## NatsJsPushSubFlowControl

**NatsJsPushSubFlowControl**

The `NatsJsPushSubFlowControl` class is a public class that can be used to demonstrate JetStream listening to flow control messages through the Error Listener.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe Using Flow Control", args, usageString).defaultStream("fc-stream").defaultSubject("fc-subject").build();
    AtomicInteger flowControlMessagesProcessed = new AtomicInteger();
    ErrorListener el = new ErrorListener() {

        @Override
        public void flowControlProcessed(Connection conn, JetStreamSubscription sub, String subject, FlowControlSource source) {
            System.out.printf("Flow Control Processed (%d), Connection: %d, Subject: %s, Source: %s\n", flowControlMessagesProcessed.incrementAndGet(), conn.getServerInfo().getClientId(), subject, source);
        }
    };
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, false, el, null))) {
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Set up the consumer configuration to have flowControl which
        // requires a idle heart beat time
        // IMPORTANT! 500 milliseconds is simply for this example
        // Generally this figure should be longer, otherwise the server
        // will be constantly sending heartbeats if there are no messages pending
        ConsumerConfiguration cc = ConsumerConfiguration.builder().flowControl(500).build();
        PushSubscribeOptions pso = PushSubscribeOptions.builder().configuration(cc).build();
        // This is configured so the subscriber ends up being considered slow
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pso);
        nc.flush(Duration.ofSeconds(5));
        // publish more message data than the subscriber will handle
        byte[] data = new byte[8192];
        for (int x = 1; x <= 1000; x++) {
            Message msg = NatsMessage.builder().subject(exArgs.subject).data(data).build();
            js.publish(msg);
        }
        // sleep to let the messages back up
        sleep(1000);
        int red = 0;
        // timeout can be Duration or millis
        Message msg = sub.nextMessage(Duration.ofSeconds(1));
        while (msg != null) {
            msg.ack();
            ++red;
            // timeout can be Duration or millis
            msg = sub.nextMessage(1000);
        }
        System.out.println("\n" + red + " message(s) were received.");
        System.out.println(flowControlMessagesProcessed.get() + " flow control message(s) were processed.\n");
        sub.unsubscribe();
        nc.flush(Duration.ofSeconds(5));
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsJsPushSubFlowControl` class is performing the following actions:

1. Parses the command-line arguments and builds the `ExampleArgs` object.
2. Defines an `AtomicInteger` object to keep track of the flow control messages processed.
3. Defines an `ErrorListener` implementation that prints information about flow control processing.
4. Establishes a connection to the NATS server using the provided arguments and the `ErrorListener`.
5. Retrieves a `JetStreamManagement` instance from the NATS connection.
6. Calls the `createStreamExitWhenExists` method to create a JetStream stream if it does not exist.
7. Retrieves a `JetStream` instance from the NATS connection.
8. Builds a `ConsumerConfiguration` object with flow control enabled.
9. Builds a `PushSubscribeOptions` object with the previously created `ConsumerConfiguration`.
10. Subscribes to the specified subject using the push subscription and the `PushSubscribeOptions`.
11. Flushes the connection to ensure all pending data is sent.
12. Publishes a large number of messages to the specified subject.
13. Sleeps for 1 second to allow the messages to back up.
14. Iterates through the received messages using the `nextMessage` method with a timeout.
15. Acknowledges each received message and increments a counter.
16. Prints the number of received messages and the number of flow control messages processed.
17. Unsubscribes from the subscription.
18. Flushes the connection to ensure all pending data is sent.
19. Deletes the JetStream stream created earlier.
20. Catches any exceptions and prints the stack trace if an error occurs.

The `main` method in the `NatsJsPushSubFlowControl` class is an entry point for executing a program that demonstrates the use of flow control in NATS JetStream. 

Here's a brief overview of what the method does:

1. Parses the command line arguments using `ExampleArgs` builder.
2. Sets up an `ErrorListener` instance to handle flow control events.
3. Establishes a connection to the NATS server.
4. Retrieves the JetStream management object for managing streams.
5. Creates a new stream if it does not already exist.
6. Retrieves the JetStream object for interacting with JetStream API.
7. Sets up a consumer configuration with flow control and idle heartbeat time.
8. Subscribes to a subject using push-based subscription with the configured consumer configuration.
9. Publishes a large number of messages to the subject.
10. Sleeps for a specific duration to allow the messages to back up.
11. Receives messages from the subscription using a loop with a timeout.
12. Acknowledges each received message.
13. Prints the number of received messages and the number of flow control messages processed.
14. Unsubscribes from the subject.
15. Deletes the stream.

The method handles any exceptions that may occur during its execution and prints the stack trace.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubFlowControl_main.png)

## NatsJsManageStreams

**NatsJsManageStreams**

The `NatsJsManageStreams` class is used to demonstrate the JetStream management (admin) API. It provides an example of how to manage streams in a NatsJs application.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Manage Streams", args, usageString).defaultStream("manage-stream-").defaultSubject("manage-subject-").build();
    String stream1 = exArgs.stream + "1";
    String stream2 = exArgs.stream + "2";
    String subject1 = exArgs.subject + "1";
    String subject2 = exArgs.subject + "2";
    String subject3 = exArgs.subject + "3";
    String subject4 = exArgs.subject + "4";
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // we want to be able to completely create and delete the streams
        // so don't want to work with existing streams
        exitIfStreamExists(jsm, stream1);
        exitIfStreamExists(jsm, stream2);
        // 1. Create (add) a stream with a subject
        System.out.println("\n----------\n1. Configure And Add Stream 1");
        StreamConfiguration streamConfig = StreamConfiguration.builder().name(stream1).subjects(subject1).// .retentionPolicy(...)
        // .maxConsumers(...)
        // .maxBytes(...)
        // .maxAge(...)
        // .maxMsgSize(...)
        storageType(StorageType.Memory).// .replicas(...)
        // .noAck(...)
        // .template(...)
        // .discardPolicy(...)
        build();
        StreamInfo streamInfo = jsm.addStream(streamConfig);
        NatsJsUtils.printStreamInfo(streamInfo);
        // 2. Update stream, in this case add a subject
        //    Thre are very few properties that can actually
        // -  StreamConfiguration is immutable once created
        // -  but the builder can help with that.
        System.out.println("----------\n2. Update Stream 1");
        streamConfig = StreamConfiguration.builder(streamInfo.getConfiguration()).addSubjects(subject2).build();
        streamInfo = jsm.updateStream(streamConfig);
        NatsJsUtils.printStreamInfo(streamInfo);
        // 3. Create (add) another stream with 2 subjects
        System.out.println("----------\n3. Configure And Add Stream 2");
        streamConfig = StreamConfiguration.builder().name(stream2).subjects(subject3, subject4).storageType(StorageType.Memory).build();
        streamInfo = jsm.addStream(streamConfig);
        NatsJsUtils.printStreamInfo(streamInfo);
        // 4. Get information on streams
        // 4.0 publish some message for more interesting stream state information
        // -   SUBJECT1 is associated with STREAM1
        // 4.1 getStreamInfo on a specific stream
        // 4.2 get a list of all streams
        // 4.3 get a list of StreamInfo's for all streams
        System.out.println("----------\n4.1 getStreamInfo");
        publish(nc, subject1, 5);
        streamInfo = jsm.getStreamInfo(stream1);
        NatsJsUtils.printStreamInfo(streamInfo);
        System.out.println("----------\n4.2 getStreamNames");
        List<String> streamNames = jsm.getStreamNames();
        printObject(streamNames);
        System.out.println("----------\n4.3 getStreams");
        List<StreamInfo> streamInfos = jsm.getStreams();
        NatsJsUtils.printStreamInfoList(streamInfos);
        // 5. Purge a stream of it's messages
        System.out.println("----------\n5. Purge stream");
        PurgeResponse purgeResponse = jsm.purgeStream(stream1);
        printObject(purgeResponse);
        // 6. Delete the streams
        // Subsequent calls to getStreamInfo, deleteStream or purgeStream
        // will throw a JetStreamApiException "stream not found [10059]"
        System.out.println("----------\n6. Delete streams");
        jsm.deleteStream(stream1);
        jsm.deleteStream(stream2);
        // 7. Try to delete the consumer again and get the exception
        System.out.println("----------\n7. Delete stream again");
        try {
            jsm.deleteStream(stream1);
        } catch (JetStreamApiException e) {
            System.out.println("Exception was: '" + e.getMessage() + "'");
        }
        System.out.println("----------\n");
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method in the `io.nats.examples.jetstream.NatsJsManageStreams` class performs the following steps:

1. It parses the command-line arguments using the `ExampleArgs.builder` method and creates an instance of `ExampleArgs`.
2. It creates strings for `stream1`, `stream2`, `subject1`, `subject2`, `subject3`, and `subject4` by appending numbers to the `exArgs.stream` and `exArgs.subject` values.
3. It establishes a connection to the NATS server using the `Nats.connect` method.
4. It creates a `JetStreamManagement` context using the `nc.jetStreamManagement` method.
5. It checks if `stream1` and `stream2` already exist, and if they do, the program exits.
6. It configures and adds a stream (`stream1`) with a single subject (`subject1`) using the `jsm.addStream` method.
7. It updates `stream1` by adding an additional subject (`subject2`) using the `jsm.updateStream` method.
8. It configures and adds another stream (`stream2`) with two subjects (`subject3` and `subject4`) using the `jsm.addStream` method.
9. It retrieves information about `stream1` using the `jsm.getStreamInfo` method and prints the stream info to the console.
10. It retrieves a list of all stream names using the `jsm.getStreamNames` method and prints the list to the console.
11. It retrieves a list of `StreamInfo` objects for all streams using the `jsm.getStreams` method and prints the stream info list to the console.
12. It purges all messages from `stream1` using the `jsm.purgeStream` method and prints the `PurgeResponse` object to the console.
13. It deletes `stream1` and `stream2` using the `jsm.deleteStream` method.
14. It tries to delete `stream1` again and catches the `JetStreamApiException` that is thrown.
15. It catches any exceptions that may occur during the execution of the method and prints the stack trace to the console.

The `main` method in the `NatsJsManageStreams` class is responsible for managing streams in the Nats JetStream system. 

Here's a breakdown of what the method does:

1. It parses the command-line arguments using `ExampleArgs.builder` and creates an `ExampleArgs` object.
2. It creates two stream names (`stream1` and `stream2`) and four subject names (`subject1`, `subject2`, `subject3`, `subject4`) based on the `exArgs` object.
3. It establishes a connection to the Nats server using `Nats.connect` and creates a `JetStreamManagement` object (`jsm`).
4. It checks if the streams already exist and exits the program if they do.
5. It configures and adds a stream named `stream1` with a single subject (`subject1`) and prints the stream info using `NatsJsUtils.printStreamInfo`.
6. It updates the `stream1` by adding another subject (`subject2`) and prints the updated stream info.
7. It configures and adds a new stream named `stream2` with two subjects (`subject3`, `subject4`) and prints the stream info.
8. It retrieves and prints the information about `stream1` using `jsm.getStreamInfo`.
9. It retrieves and prints the list of stream names using `jsm.getStreamNames`.
10. It retrieves and prints the list of `StreamInfo` objects for all streams using `jsm.getStreams`.
11. It purges the messages in `stream1` using `jsm.purgeStream` and prints the purge response.
12. It deletes `stream1` and `stream2` using `jsm.deleteStream`.
13. It attempts to delete `stream1` again and catches the `JetStreamApiException` to handle the "stream not found" error.
14. Finally, it catches exceptions and prints the stack trace if any occur.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsManageStreams_main.png)

## NatsJsPushSubQueueDurable

**NatsJsPushSubQueueDurable**

The `NatsJsPushSubQueueDurable` class is an example that showcases how to perform JetStream push subscribing using a durable consumer and a queue. This class provides implementation details and demonstrates the usage of these features in the software development process.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe, Durable Consumer, Queue", args, usageString).defaultStream("qdur-stream").defaultSubject("qdur-subject").defaultQueue("qdur-queue").defaultDurable("qdur-durable").defaultMsgCount(10000).defaultSubCount(5).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createOrReplaceStream(jsm, exArgs.stream, StorageType.Memory, exArgs.subject);
        // Create our JetStream context
        JetStream js = nc.jetStream();
        System.out.println();
        // Setup the subscribers
        // - the PushSubscribeOptions can be re-used since all the subscribers are the same
        // - use a concurrent integer to track all the messages received
        // - have a list of subscribers and threads so I can track them
        PushSubscribeOptions pso = ConsumerConfiguration.builder().durable(exArgs.durable).deliverGroup(exArgs.queue).buildPushSubscribeOptions();
        AtomicInteger allReceived = new AtomicInteger();
        List<JsQueueSubscriber> subscribers = new ArrayList<>();
        List<Thread> subThreads = new ArrayList<>();
        int readCount = exArgs.msgCount / exArgs.subCount;
        System.out.println("Each of the " + exArgs.msgCount + " queue subscriptions will read about " + readCount + " messages.");
        for (int id = 1; id <= exArgs.subCount; id++) {
            // setup the subscription
            JetStreamSubscription sub = js.subscribe(exArgs.subject, exArgs.queue, pso);
            // create and track the runnable
            JsQueueSubscriber qs = new JsQueueSubscriber(id, exArgs, js, sub, allReceived);
            subscribers.add(qs);
            // create, track and start the thread
            Thread t = new Thread(qs);
            subThreads.add(t);
            t.start();
        }
        // flush outgoing communication with/to the server
        nc.flush(Duration.ofSeconds(1));
        // create and start the publishing
        Thread pubThread = new Thread(new JsPublisher(js, exArgs));
        pubThread.start();
        // wait for all threads to finish
        pubThread.join();
        for (Thread t : subThreads) {
            t.join();
        }
        // report
        for (JsQueueSubscriber qs : subscribers) {
            qs.report();
        }
        System.out.println();
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsJsPushSubQueueDurable` class takes in command-line arguments, creates a JetStreamManagement context, creates a stream, and sets up subscribers and publishers for the given stream.

Here is a step-by-step breakdown of what the method does:

1. Parses the command-line arguments and builds an `ExampleArgs` object using the `ExampleArgs.builder()` method.
2. Establishes a connection to the NATS server using the `Nats.connect()` method and creates a `Connection` object.
3. Creates a `JetStreamManagement` object `jsm` using the `nc.jetStreamManagement()` method.
4. Calls the `createOrReplaceStream()` method (not provided in the given code) to create or replace a stream in the JetStreamManagement context, using the `jsm` object, stream name, storage type, and subject.
5. Creates a `JetStream` object `js` using the `nc.jetStream()` method.
6. Prints an empty line.
7. Initializes the `PushSubscribeOptions` object `pso` with the durable name and deliver group obtained from the `exArgs` object.
8. Creates an `AtomicInteger` object `allReceived` to track the total number of messages received by the subscribers.
9. Initializes empty lists to store the subscribers and their corresponding threads.
10. Calculates the number of messages each queue subscription will read based on the total message count and the number of subscribers.
11. Prints the number of messages each queue subscription will read.
12. Iterates over the number of subscribers and performs the following steps for each subscriber:
    1. Sets up a subscription for the given subject, queue, and `pso` object using the `js.subscribe()` method and assigns it to `JetStreamSubscription` object `sub`.
    2. Creates a `JsQueueSubscriber` object `qs` with the subscriber's ID, `exArgs`, `js`, `sub`, and `allReceived` objects.
    3. Adds the `qs` object to the `subscribers` list.
    4. Creates a new thread `t` with `qs` as the target and adds it to the `subThreads` list.
    5. Starts the thread `t`.
13. Flushes outgoing communication with the server using the `nc.flush()` method.
14. Creates and starts a new thread `pubThread` with a `JsPublisher` object and `exArgs` as parameters.
15. Waits for the `pubThread` to finish using the `pubThread.join()` method.
16. Waits for each `subThreads` to finish using the `t.join()` method.
17. Reports the message count for each `JsQueueSubscriber` in the `subscribers` list using the `qs.report()` method.
18. Prints an empty line.
19. Deletes the stream using the `jsm.deleteStream()` method with the stream name obtained from `exArgs`.
20. Catches any exceptions that occur during the execution of the `main` method and prints their stack trace.

The `main` method in the `NatsJsPushSubQueueDurable` class is responsible for setting up a durable consumer with a queue subscription to receive messages from a JetStream stream in a NATS.io messaging system. 

Here's a high-level overview of what the method does:
1. Parses command-line arguments to determine the configuration parameters for the example.
2. Establishes a connection to the NATS server.
3. Creates a JetStreamManagement context to perform administrative operations on JetStream.
4. Uses the JetStreamManagement context to create or replace a stream in memory.
5. Creates a JetStream context to interact with JetStream.
6. Sets up multiple subscribers with queue subscriptions to receive messages from the specified stream and subject.
7. Starts subscriber threads to process the incoming messages.
8. Starts a publisher thread to send messages to the stream.
9. Waits for both the publisher and subscriber threads to finish their tasks.
10. Reports the statistics for each subscriber.
11. Deletes the stream from JetStream.

Note that this method is designed to be run as an example and may need to be adapted for use in a production environment.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubQueueDurable_main.png)

## NatsJsPushSubAsyncQueueDurable

**NatsJsPushSubAsyncQueueDurable**

The `NatsJsPushSubAsyncQueueDurable` class is an example implementation that showcases JetStream push async subscribing. It demonstrates the usage of a durable consumer and a queue.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe, Durable Consumer, Queue", args, usageString).defaultStream("qdur-stream").defaultSubject("qdur-subject").defaultQueue("qdur-queue").defaultDurable("qdur-durable").defaultMsgCount(100).defaultSubCount(5).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context
        JetStream js = nc.jetStream();
        System.out.println();
        // Setup the subscribers
        // - the PushSubscribeOptions can be re-used since all the subscribers are the same
        // - use a concurrent integer to track all the messages received
        // - have a list of subscribers and threads so I can track them
        PushSubscribeOptions pso = PushSubscribeOptions.builder().durable(exArgs.durable).build();
        AtomicInteger allReceived = new AtomicInteger();
        List<JsQueueSubscriber> subscribers = new ArrayList<>();
        Dispatcher d = nc.createDispatcher();
        for (int id = 1; id <= exArgs.subCount; id++) {
            // setup the subscription
            JsQueueSubscriber qs = new JsQueueSubscriber(id, allReceived);
            subscribers.add(qs);
            js.subscribe(exArgs.subject, exArgs.queue, d, qs, false, pso);
        }
        // flush outgoing communication with/to the server
        nc.flush(Duration.ofSeconds(1));
        // create and start the publishing
        Thread pubThread = new Thread(new JsPublisher(js, exArgs));
        pubThread.start();
        // wait for all threads to finish
        pubThread.join();
        long waited = 0;
        while (waited < 60000 && allReceived.get() < exArgs.msgCount) {
            Thread.sleep(100);
            waited += 100;
        }
        // report
        for (JsQueueSubscriber qs : subscribers) {
            qs.report();
        }
        System.out.println();
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method defined in the `NatsJsPushSubAsyncQueueDurable` class performs the following steps:

1. Parse command line arguments and set default values using `ExampleArgs` builder.
2. Connect to the NATS server using NATS Java client library.
3. Create a JetStreamManagement context to manage JetStream features.
4. Use a utility method to create a stream in JetStream if it doesn't already exist.
5. Create a JetStream context to interact with JetStream features.
6. Print a new line.
7. Set up the subscribers for the specified subject and queue.
   - Create a `PushSubscribeOptions` object with the specified durable consumer name.
   - Create an `AtomicInteger` to track the total number of messages received.
   - Create a list of `JsQueueSubscriber` objects to track individual subscribers.
   - Create a dispatcher for handling incoming messages.
   - Iterate over the number of specified subscribers and:
     - Create a `JsQueueSubscriber` object.
     - Add the subscriber to the list of subscribers.
     - Subscribe to the subject and queue using the subscriber object, push mode, and specified options.
8. Flush outgoing communication with the server within a timeout of 1 second.
9. Create and start a separate thread for publishing messages.
10. Wait for the publishing thread to finish.
11. Wait for a maximum of 60 seconds or until all the expected messages have been received.
12. Report the number of messages received by each subscriber.
13. Print a new line.
14. Delete the stream in JetStream as it is no longer needed.
15. Catch and print any exceptions that occurred during the execution of the method.

The `main` method in the `NatsJsPushSubAsyncQueueDurable` class is a program entry point for a Java application that demonstrates the usage of the NATS Java client library for creating a push-based subscriber with durable subscription and queue semantics.

This method performs the following steps:

1. Parses the command line arguments and sets default values using `ExampleArgs` class.
2. Establishes a connection to the NATS server using `Nats.connect` and creates a `JetStreamManagement` context.
3. Uses the `JetStreamManagement` context to create a stream if it doesn't exist already.
4. Creates a `JetStream` context using the NATS connection.
5. Sets up subscribers by creating instances of `JsQueueSubscriber` with a unique ID and tracking all received messages using an `AtomicInteger`.
6. Uses a NATS dispatcher to listen for messages and route them to the appropriate `JsQueueSubscriber`.
7. Starts a separate thread to publish messages to the NATS server using a `JsPublisher`.
8. Waits for the publishing thread to finish and checks if all expected messages have been received within a specified time limit.
9. Prints a report of received messages for each `JsQueueSubscriber`.
10. Deletes the stream that was created earlier since the demo is complete.

Any exceptions that occur during the execution of this method are caught and printed to the console.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubAsyncQueueDurable_main.png)

## NatsJsMirrorSubUseCases

**NatsJsMirrorSubUseCases**

The `NatsJsMirrorSubUseCases` class provides an example of how to use JetStream mirrors for subscribing. This class demonstrates the functionality of subscribing to a mirror within the Nats.js library.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Mirror Subscription Use Cases", args, usageString).defaultStream("example-stream").defaultMirror("example-mirror").defaultSubject("example-subject").defaultDurable("example-durable").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        JetStreamManagement jsm = nc.jetStreamManagement();
        JetStream js = nc.jetStream();
        // Create source stream
        StreamConfiguration sc = StreamConfiguration.builder().name(exArgs.stream).storageType(StorageType.Memory).subjects(exArgs.subject).build();
        jsm.addStream(sc);
        // the Mirror object needs the name of the source stream
        Mirror mirror = Mirror.builder().sourceName(exArgs.stream).build();
        // Now create our mirror stream.
        sc = StreamConfiguration.builder().name(exArgs.mirror).storageType(StorageType.Memory).mirror(mirror).build();
        StreamInfo si = jsm.addStream(sc);
        System.out.println("The mirror configuration...");
        printFormatted(si.getConfiguration());
        System.out.println("\nThe mirror info...");
        printFormatted(si.getMirrorInfo());
        // Send messages.
        publish(js, exArgs.subject, 5);
        System.out.println("\nMessages [pushed] from the stream, " + exArgs.stream + "...");
        JetStreamSubscription sub = js.subscribe(exArgs.subject);
        Message msg = sub.nextMessage(Duration.ofSeconds(1));
        while (msg != null) {
            if (msg.isJetStream()) {
                msg.ack();
                System.out.println(msg + " [pushed] from " + msg.metaData().getStream());
            }
            msg = sub.nextMessage(Duration.ofSeconds(1));
        }
        // to read from the mirror, we must set the mirror as the source [stream]
        System.out.println("\nMessages [pushed] from the mirror, " + exArgs.mirror + "...");
        PushSubscribeOptions pushSo = PushSubscribeOptions.stream(exArgs.mirror);
        sub = js.subscribe(exArgs.subject, pushSo);
        msg = sub.nextMessage(Duration.ofSeconds(1));
        while (msg != null) {
            if (msg.isJetStream()) {
                msg.ack();
                System.out.println(msg + " [pushed] from " + msg.metaData().getStream());
            }
            msg = sub.nextMessage(Duration.ofSeconds(1));
        }
        System.out.println("\nMessages [pulled] from the mirror, " + exArgs.mirror + "...");
        PullSubscribeOptions pullSo = PullSubscribeOptions.builder().stream(exArgs.mirror).durable(exArgs.durable).build();
        sub = js.subscribe(exArgs.subject, pullSo);
        List<Message> messages = sub.fetch(5, Duration.ofSeconds(1));
        for (Message pulled : messages) {
            pulled.ack();
            System.out.println(pulled + " [pulled] from " + pulled.metaData().getStream());
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsJsMirrorSubUseCases` class is executing the following steps:

1. Parses the input arguments using `ExampleArgs.builder`, specifying default values for various parameters.
2. Establishes a connection to the NATS server using `Nats.connect` and creates an instance of `JetStreamManagement` and `JetStream` to interact with JetStream.
3. Creates a source stream by calling `jsm.addStream` with the specified stream configuration.
4. Creates a `Mirror` object with the name of the source stream.
5. Creates a mirror stream by calling `jsm.addStream` with the specified mirror stream configuration.
6. Prints the mirror configuration and mirror info retrieved from the `StreamInfo` object.
7. Publishes 5 messages to the source stream using the `publish` method.
8. Subscribes to messages from the source stream using `js.subscribe`.
9. Iterates over the incoming messages and prints them, acknowledging each message.
10. Sets the mirror stream as the source stream to read messages from the mirror.
11. Subscribes to messages from the mirror stream using `js.subscribe` with `PushSubscribeOptions`.
12. Iterates over the incoming messages from the mirror stream and prints them, acknowledging each message.
13. Prints messages pulled from the mirror stream by subscribing with `PullSubscribeOptions`.
14. Fetches 5 messages from the mirror stream using `sub.fetch` and iterates over them, acknowledging and printing each message.
15. Handles any exceptions that occur during the execution of the method and prints the stack trace.

The `main` method in the class `NatsJsMirrorSubUseCases` is used to demonstrate the use cases of mirror subscriptions in a JetStream-based application. 

Here is a summary of what the method does:

1. Parses command line arguments using `ExampleArgs.builder` to get the configuration information.
2. Establishes a connection to the NATS server using `Nats.connect`.
3. Retrieves the JetStreamManagement and JetStream objects from the connection.
4. Creates a source stream using `jsm.addStream` with the provided configuration.
5. Constructs a Mirror object using the name of the source stream.
6. Creates a mirror stream using `jsm.addStream` with the provided configuration and the Mirror object.
7. Prints the configuration and mirror information of the mirror stream.
8. Publishes 5 messages to the source stream.
9. Subscribes to the source stream, acknowledges and prints the messages pushed to the stream.
10. Subscribes to the mirror stream as a push subscription, acknowledges and prints the messages pushed to the mirror.
11. Subscribes to the mirror stream as a pull subscription, fetches and acknowledges the messages pulled from the mirror.
12. Closes the connection to the NATS server.

Note: If any exceptions occur during the execution of the method, they are caught and printed to the standard error stream.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsMirrorSubUseCases_main.png)

## NatsJsPullSubBatchSizeUseCases

**NatsJsPullSubBatchSizeUseCases**

The `NatsJsPullSubBatchSizeUseCases` class is a public class that provides examples of miscellaneous use cases for a pull subscription. This class specifically focuses on the batch size only pull feature, which is demonstrated through the `pull(int batchSize)` method.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using primitive Batch Size, Use Cases", args, usageString).defaultStream("pull-uc-stream").defaultSubject("pull-uc-subject").defaultDurable("pull-uc-durable").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Build our subscription options.
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).build();
        // 0.1 Initialize. subscription
        // 0.2 Flush outgoing communication with/to the server, useful when app is both publishing and subscribing.
        // 0.3 Start the pull, you don't have to call this again because AckMode.NEXT
        // -  When we ack a batch message the server starts preparing or adding to the next batch.
        System.out.println("\n----------\n0. Initialize the subscription and pull.");
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        sub.pull(10);
        // 1. Publish some that is less than the batch size.
        // -  Do this first as data will typically be published first.
        System.out.println("----------\n1. Publish some amount of messages, but not entire batch size.");
        publish(js, exArgs.subject, "A", 4);
        List<Message> messages = readMessagesAck(sub);
        System.out.println("We should have received 4 total messages, we received: " + messages.size());
        // 2. Publish some more covering our pull size...
        // -  Read what is available, expect only 6 b/c 4 + 6 = 10
        System.out.println("----------\n2. Publish more than the remaining batch size.");
        publish(js, exArgs.subject, "B", 10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 6 total messages, we received: " + messages.size());
        // 3. There are still 4 messages from B, but the batch was finished
        // -  won't get any messages until a pull is issued.
        System.out.println("----------\n3. Read without re-issue.");
        messages = readMessagesAck(sub);
        System.out.println("We should have received 0 total messages, we received: " + messages.size());
        // 4. re-issue the pull to get the last 4
        System.out.println("----------\n4. Re-issue to get the last 4.");
        sub.pull(10);
        messages = readMessagesAck(sub);
        System.out.println("We should have received 4 total messages, we received: " + messages.size());
        System.out.println("----------\n");
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
#### Step-by-Step Description of the `main` Method

1. Create an `ExampleArgs` object using the provided arguments, with default values if not provided.
2. Establish a connection to the NATS server using the options created from the example arguments.
3. Create a JetStreamManagement context.
4. Use the JetStreamManagement context to create a stream in memory, if it does not already exist.
5. Create a JetStream context.
6. Build the pull subscription options.
7. Initialize the subscription and pull by subscribing to the provided subject with the pull options.
8. Flush outgoing communication with the server.
9. Pull 10 messages from the stream.
10. Publish 4 messages to the provided subject.
11. Read and acknowledge the messages received from the subscription.
12. Print the number of messages received.
13. Publish 10 more messages to the provided subject.
14. Read and acknowledge the messages received from the subscription.
15. Print the number of messages received.
16. Read and acknowledge the messages from the subscription without re-issuing a pull.
17. Print the number of messages received.
18. Re-issue the pull to get the remaining 4 messages.
19. Read and acknowledge the messages received from the subscription.
20. Print the number of messages received.
21. Delete the stream.
22. Catch runtime exceptions and print them.
23. Catch JetStreamApiException, IOException, TimeoutException, InterruptedException and print them.

The `main` method defined in the `NatsJsPullSubBatchSizeUseCases` class is used to demonstrate the use cases of pull subscriptions with primitive batch sizes in the NATS JetStream system. 

The method performs the following steps:
1. Parses command line arguments using `ExampleArgs` and creates a NATS connection.
2. Creates a JetStreamManagement context and uses it to create a stream (if it doesn't already exist) for storing messages in memory.
3. Creates a JetStream context.
4. Builds pull subscription options.
5. Initializes the subscription and starts pulling messages.
6. Publishes a certain amount of messages that is less than the batch size.
   - Reads and acknowledges the received messages.
   - Prints the total number of received messages.
7. Publishes more messages to cover the remaining batch size.
   - Reads and acknowledges the received messages.
   - Prints the total number of received messages.
8. Attempts to read messages without re-issuing a pull request.
   - Prints the total number of received messages (which should be 0 in this case).
9. Re-issues a pull request to retrieve the remaining messages.
   - Reads and acknowledges the received messages.
   - Prints the total number of received messages.
10. Deletes the stream.

If any exceptions occur during the process, they are caught and displayed as error messages.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubBatchSizeUseCases_main.png)

## NatsJsPushSubBindDurable

**NatsJsPushSubBindDurable**

The `NatsJsPushSubBindDurable` class is used for demonstrating an example of JetStream push subscribing. It allows for binding to an existing durable and requires running the `NatsJsPub` class first to setup the message data.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscription Binding With Durable", args, usageString).defaultStream("example-stream").defaultSubject("example-subject").defaultDurable("bind-durable").defaultDeliverSubject("bind-deliver").defaultMsgCount(0, // true indicated 0 means unlimited
    true).build();
    int count = exArgs.msgCount < 1 ? Integer.MAX_VALUE : exArgs.msgCount;
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // The stream (and data) must exist
        exitIfStreamNotExists(nc, exArgs.stream);
        // The durable consumer must already exist. Usually it would be made in configuration
        // or via the NATS CLI but we are making it here.
        // Important: The consumer must have a deliver subject when made this way or it will be
        // understood to be a pull consumer by the server.
        // NOTE: If you ran this example already, the consumer will have been created
        //       This is not a problem if it is exactly the same. Most ConsumerConfiguration
        //       properties are not modifiable once created.
        ConsumerConfiguration cc = ConsumerConfiguration.builder().durable(exArgs.durable).deliverSubject(exArgs.deliverSubject).build();
        nc.jetStreamManagement().addOrUpdateConsumer(exArgs.stream, cc);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // bind subscribe to the stream - either variety will work
        // V1. Version designed specifically for this purpose.
        PushSubscribeOptions so = PushSubscribeOptions.bind(exArgs.stream, exArgs.durable);
        // V2. optional long form
        // PushSubscribeOptions so = PushSubscribeOptions.builder()
        //     .bind(true)
        //     .stream(exArgs.stream)
        //     .durable(exArgs.durable)
        //     .build();
        // Subscribe synchronously, then just wait for messages.
        JetStreamSubscription sub = js.subscribe(exArgs.subject, so);
        nc.flush(Duration.ofSeconds(5));
        int red = 0;
        // timeout can be Duration or millis
        Message msg = sub.nextMessage(Duration.ofSeconds(1));
        while (msg != null) {
            System.out.println("\nMessage Received:");
            if (msg.hasHeaders()) {
                System.out.println("  Headers:");
                for (String key : msg.getHeaders().keySet()) {
                    for (String value : msg.getHeaders().get(key)) {
                        System.out.printf("    %s: %s\n", key, value);
                    }
                }
            }
            System.out.printf("  Subject: %s\n  Data: %s\n", msg.getSubject(), new String(msg.getData(), StandardCharsets.UTF_8));
            System.out.println("  " + msg.metaData());
            // Because this is a synchronous subscriber, there's no auto-ack.
            // The default Consumer Configuration AckPolicy is Explicit
            // so we need to ack the message or it'll be redelivered.
            msg.ack();
            ++red;
            if (--count == 0) {
                msg = null;
            } else {
                // timeout can be Duration or millis
                msg = sub.nextMessage(1000);
            }
        }
        System.out.println("\n" + red + " message(s) were received.\n");
        sub.unsubscribe();
        nc.flush(Duration.ofSeconds(5));
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method defined in the `NatsJsPushSubBindDurable` class performs the following steps:

1. Parses the command line arguments using `ExampleArgs` builder and sets default values for stream, subject, durable, deliver subject, and message count.
2. Determines the number of messages to receive based on the `msgCount` value.
3. Establishes a connection to the NATS server using the provided server address.
4. Checks if the specified stream exists, and exits if it doesn't.
5. Creates a durable consumer configuration with the specified durable and deliver subject.
6. Adds or updates the consumer configuration for the specified stream.
7. Creates a JetStream context using the established connection.
8. Binds a push subscription to the specified stream and durable consumer.
9. Subscribes synchronously to the specified subject with the push subscription options.
10. Flushes the connection to ensure all messages are sent/received within the given timeout.
11. Receives messages from the subscription using the `nextMessage` method with a timeout of 1 second.
12. Prints the received message data, subject, headers, and metadata.
13. Acknowledges the received message to prevent redelivery.
14. Decrement the count of remaining messages to receive.
15. Checks if there are more messages to receive. If there are, continues to the next message; otherwise, sets `msg` to null to exit the loop.
16. Prints the number of messages received.
17. Unsubscribes from the subscription.
18. Flushes the connection again to ensure all messages are sent/received within the given timeout.
19. Handles any exceptions that occur during the execution of the method by printing the stack trace.

The `main` method in class `io.nats.examples.jetstream.NatsJsPushSubBindDurable` is used to demonstrate the functionality of creating a push-based durable subscription and binding it to a JetStream stream. 

Here are the main steps performed by the method:

1. Parses the command-line arguments using `ExampleArgs` to determine the stream name, subject, durable name, and other options.

2. Establishes a connection to the NATS server using `Nats.connect()`.

3. Checks if the specified stream exists using `exitIfStreamNotExists()` method.

4. Creates a durable consumer configuration for the subscription using the provided durable name and delivery subject.

5. Adds or updates the consumer configuration for the specified stream using `addOrUpdateConsumer()` method.

6. Creates a JetStream context using `nc.jetStream()`.

7. Binds a push-based subscription to the specified stream and durable name using `PushSubscribeOptions`. It supports both V1 and V2 options.

8. Subscribes synchronously to the specified subject using `js.subscribe()`.

9. Waits for messages to be received and prints their details, including headers, subject, and data.

10. Acknowledges each received message to prevent redelivery using `msg.ack()`.

11. Gradually decreases the count of messages to receive.

12. Unsubscribes from the subscription and flushes the connection to ensure all messages are processed.

13. Prints the total number of received messages.

14. Closes the connection and handles any exceptions that occur.

This method provides a complete example of how to create a push-based durable subscription and bind it to a JetStream stream using the NATS Java client library.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubBindDurable_main.png)

## NatsJsPubAsync

**NatsJsPubAsync**

The `NatsJsPubAsync` class is an example implementation that showcases JetStream asynchronous/future publishing. It provides an illustration of how to publish messages using asynchronous operations.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Publish Async", args, usageString).defaultStream("example-stream").defaultSubject("example-subject").defaultMessage("hello").defaultMsgCount(10).build();
    String hdrNote = exArgs.hasHeaders() ? ", with " + exArgs.headers.size() + " header(s)" : "";
    System.out.printf("\nPublishing to %s%s. Server is %s\n\n", exArgs.subject, hdrNote, exArgs.server);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStream context.  This hangs off the original connection
        // allowing us to produce data to streams and consume data from
        // JetStream consumers.
        JetStream js = nc.jetStream();
        // See the NatsJsManageStreams example or the NatsJsUtils for examples on how to create the stream
        NatsJsUtils.createStreamOrUpdateSubjects(nc, exArgs.stream, exArgs.subject);
        List<CompletableFuture<PublishAck>> futures = new ArrayList<>();
        int stop = exArgs.msgCount < 2 ? 2 : exArgs.msgCount + 1;
        for (int x = 1; x < stop; x++) {
            // make unique message data if you want more than 1 message
            String data = exArgs.msgCount < 2 ? exArgs.message : exArgs.message + "-" + x;
            // create a typical NATS message
            Message msg = NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(data, StandardCharsets.UTF_8).build();
            System.out.printf("Publishing message %s on subject %s.\n", data, exArgs.subject);
            // Publish a message
            futures.add(js.publishAsync(msg));
        }
        while (futures.size() > 0) {
            CompletableFuture<PublishAck> f = futures.remove(0);
            if (f.isDone()) {
                try {
                    PublishAck pa = f.get();
                    System.out.printf("Publish Succeeded on subject %s, stream %s, seqno %d.\n", exArgs.subject, pa.getStream(), pa.getSeqno());
                } catch (ExecutionException ee) {
                    System.out.println("Publish Failed " + ee);
                }
            } else {
                // re queue it and try again
                futures.add(f);
            }
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `io.nats.examples.jetstream.NatsJsPubAsync` class performs the following steps:

1. Parses the command-line arguments using `ExampleArgs.builder` to create an `ExampleArgs` object that contains the stream, subject, message, message count, and server information.
2. Prints the subject, number of headers (if any), and server information.
3. Creates a NATS connection using `Nats.connect` and `ExampleUtils.createExampleOptions` to establish a connection to the NATS server.
4. Creates a JetStream context (`JetStream js`) that allows producing and consuming data from JetStream.
5. Calls `NatsJsUtils.createStreamOrUpdateSubjects` to create a new stream or update existing subjects if necessary.
6. Initializes an empty `List` of `CompletableFuture<PublishAck>` called `futures` to store the futures for pending publish operations.
7. Sets the `stop` variable based on the message count. If the message count is less than 2, `stop` is set to 2; otherwise, it is set to `exArgs.msgCount + 1`.
8. Loops from 1 to `stop`, creating and publishing messages.
9. Creates a `NatsMessage` object with the subject, headers, and data (message) using `NatsMessage.builder`.
10. Prints the message data and subject using `System.out.printf`.
11. Adds the future for the `js.publishAsync` operation to the `futures` list.
12. Enters a loop that continues until all the futures have completed or failed.
13. Removes the first future from the `futures` list and checks if it is done.
14. If the future is done, it retrieves the result using `f.get()` and prints the success message along with the stream and sequence number of the published message.
15. If the future is not done, it adds the future back to the `futures` list for re-queuing and another attempt.
16. Catches any exceptions that occur during the execution of the method and prints the stack trace.

The `main` method in the `NatsJsPubAsync` class is responsible for publishing messages asynchronously to a JetStream stream in NATS. 

The method starts by parsing the command-line arguments and setting up the default values for stream, subject, message, and message count. It then establishes a connection to the NATS server using the specified server address.

A JetStream context is created from the NATS connection, allowing the application to produce and consume data from the JetStream. The method ensures that the required JetStream stream and subjects are created or updated using `NatsJsUtils.createStreamOrUpdateSubjects`.

Next, the method iterates over the number of messages to publish. For each iteration, it constructs a unique message data, creates a NATS message with the specified subject and headers, and publishes the message asynchronously using `js.publishAsync(msg)`. The method stores the returned `CompletableFuture` instances for each published message.

After publishing all the messages, the method waits for each `CompletableFuture` to complete. If a publish operation is successful, it prints a success message with the subject, stream, and sequence number. If a publish operation fails, it prints an error message.

Finally, any exceptions that occur during the execution of the method are caught and printed along with their stack trace.
## NatsJsPullSubBatchSize

**NatsJsPullSubBatchSize**

This class, `NatsJsPullSubBatchSize`, is an example that demonstrates the basic use of a pull subscription with a specific batch size. The batch size is set using the `pull(int batchSize)` method.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using primitive Batch Size", args, usageString).defaultStream("pull-stream").defaultSubject("pull-subject").//                .defaultDurable("pull-durable") // DURABLE IS OPTIONAL SINCE server V2.7.0
    defaultMsgCount(15).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // start publishing the messages, don't wait for them to finish, simulating an outside producer
        publishInBackground(js, exArgs.subject, "pull-message", exArgs.msgCount);
        // Build our subscription options.
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).build();
        // subscribe
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        ConsumerInfo ci = sub.getConsumerInfo();
        if (exArgs.durable == null) {
            System.out.println("Server should have assigned an ephemeral consumer name -> " + ci.getName());
        } else {
            System.out.println("Server consumer is named -> " + ci.getName());
        }
        int red = 0;
        while (red < exArgs.msgCount) {
            sub.pull(10);
            // first message
            Message m = sub.nextMessage(Duration.ofSeconds(1));
            while (m != null) {
                if (m.isJetStream()) {
                    // process message
                    red++;
                    System.out.println("" + red + ". " + m);
                    m.ack();
                }
                // other messages should already be on the client
                m = sub.nextMessage(Duration.ofMillis(100));
            }
        }
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
This `main` method is part of the `NatsJsPullSubBatchSize` class in the `io.nats.examples.jetstream` package. Here is a step-by-step description of what this method does based on the provided body:

1. The method starts by defining an `ExampleArgs` object using the arguments passed to the `main` method. It sets default values for parameters such as the stream name, subject, and number of messages.
2. Next, it establishes a connection to the NATS server using the specified server options.
3. It creates a `JetStreamManagement` context using the established connection.
4. The method calls the `createStreamExitWhenExists` utility method to create a stream in the JetStream namespace if it doesn't already exist.
5. It creates a `JetStream` context using the established connection.
6. The method calls the `publishInBackground` utility method to start publishing messages to the specified subject. This simulates an outside producer.
7. It creates `PullSubscribeOptions` with the specified durable name (if provided).
8. It subscribes to the specified subject using the created `PullSubscribeOptions`. This returns a `JetStreamSubscription`.
9. The method flushes the connection to ensure that all pending messages are sent to the server within 1 second.
10. It retrieves the `ConsumerInfo` from the `JetStreamSubscription`.
11. If no durable name was provided, it prints a message indicating that the server has assigned an ephemeral consumer name. Otherwise, it prints the name of the server consumer.
12. Next, the method enters a loop to consume messages from the subscription until the desired number of messages has been consumed.
13. Inside the loop, it calls `sub.pull(10)` to request fetching 10 messages from the server.
14. It retrieves the next message from the subscription using `sub.nextMessage(Duration.ofSeconds(1))`.
15. It enters another loop to process the received messages.
16. If the message is a JetStream message, it increments a counter (`red`), prints the message, and acknowledges it using `m.ack()`.
17. The inner loop continues until there are no more messages available or until the timeout of 100 milliseconds is reached.
18. The outer loop continues until the desired number of messages has been consumed.
19. After consuming all the messages, the method calls `jsm.deleteStream(exArgs.stream)` to delete the stream.
20. The method handles potential exceptions, such as `JetStreamStatusException`, `JetStreamApiException`, `IOException`, `TimeoutException`, and `InterruptedException`, by printing their stack traces to the standard error stream.

That's a summary of what this method is doing. It sets up the JetStream environment, publishes messages to a subject, subscribes to the subject, pulls and processes messages from the subscription, and eventually deletes the created stream.

The `main` method in the class `io.nats.examples.jetstream.NatsJsPullSubBatchSize` is responsible for creating a pull subscription with a specified batch size for messages in JetStream. 

Here's a brief overview of what the method does:

1. It parses the command line arguments using `ExampleArgs` to set up the default values for the stream name, subject, message count, and durable name.
2. It establishes a connection to the Nats server using the provided server options.
3. It creates a JetStreamManagement context using the Nats connection.
4. It uses the JetStreamManagement context to create a stream with the specified name and subject if it doesn't already exist.
5. It creates a JetStream context using the Nats connection.
6. It starts publishing messages in the background to simulate an outside producer.
7. It builds the subscription options, including the durable name if provided.
8. It subscribes to the specified subject using the JetStream context and the subscription options.
9. It flushes the Nats connection to ensure that all messages are sent.
10. It retrieves the consumer info for the subscription.
11. It enters a loop to pull and process messages until the desired message count is reached.
12. It pulls a batch of messages from the subscription.
13. It iterates over the pulled messages and processes all JetStream messages by printing them and acknowledging them.
14. It continues to pull and process messages until the desired message count is reached.
15. Finally, it deletes the stream using the JetStreamManagement context since it is no longer needed.

In case of any exceptions or errors, they are caught and printed to the standard error stream.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubBatchSize_main.png)

## NatsJsPullSubFetch

**NatsJsPullSubFetch**

The `NatsJsPullSubFetch` class is a public class that demonstrates the basic use of a pull subscription. It contains a method, `fetch`, which can be used to perform a pull operation on a subscription. The `fetch` method takes two parameters - `batchSize` and `maxWait` - to specify the number of messages to fetch and the maximum wait time, respectively. This class is used to illustrate the functionality of pull subscriptions in a NatsJs environment.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using macro Fetch", args, usageString).defaultStream("fetch-stream").defaultSubject("fetch-subject").defaultDurable("fetch-durable-not-required").defaultMsgCount(15).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // start publishing the messages, don't wait for them to finish, simulating an outside producer
        publishInBackground(js, exArgs.subject, "fetch-message", exArgs.msgCount);
        // Build our consumer configuration and subscription options.
        // make sure the ack wait is sufficient to handle the reading and processing of the batch.
        ConsumerConfiguration cc = ConsumerConfiguration.builder().ackWait(Duration.ofMillis(2500)).build();
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).configuration(cc).build();
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        int red = 0;
        while (red < exArgs.msgCount) {
            List<Message> list = sub.fetch(10, Duration.ofSeconds(1));
            for (Message m : list) {
                // process message
                red++;
                System.out.println("" + red + ". " + m);
                m.ack();
            }
        }
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in class `io.nats.examples.jetstream.NatsJsPullSubFetch` performs the following steps:

1. It parses the command line arguments using an `ExampleArgs` object and sets default values for stream, subject, durable, and message count.
2. It establishes a connection to the NATS server using the provided server options.
3. It creates a JetStreamManagement context using the NATS connection to manage JetStream resources.
4. It uses a utility method (`createStreamExitWhenExists`) to create a stream in memory using the JetStreamManagement context, if it does not already exist.
5. It creates a JetStream context using the NATS connection to interact with JetStream.
6. It starts publishing the specified number of messages to the subject in the background, simulating an outside producer.
7. It builds the consumer configuration and subscription options, including the acknowledgment (ack) wait time.
8. It subscribes to the specified subject using pull-based subscription with the configured options.
9. It ensures that any outgoing messages are flushed to the NATS server within one second.
10. It enters a loop and fetches messages from the JetStream subscription in batches of 10, waiting for a maximum of one second for each fetch.
    - Within this loop, it processes each fetched message, acknowledges it, and increments a counter (`red`) for the number of received messages.
    - It prints the number and content of each processed message.
11. Once the counter (`red`) reaches the specified message count, it exits the loop.
12. It deletes the stream using the JetStreamManagement context.
13. It handles possible exceptions during the execution of the code, printing error messages when necessary.

The `main` method in the `NatsJsPullSubFetch` class is responsible for demonstrating the usage of pull subscriptions with Nats Jetstream. 

Here's an overview of what the method does:

1. Parses the command-line arguments using `ExampleArgs.builder()`.
2. Establishes a connection to the Nats server using `Nats.connect()`.
3. Creates a JetStreamManagement context using `nc.jetStreamManagement()`.
4. Uses the utility method `createStreamExitWhenExists()` to create a stream if it doesn't already exist.
5. Creates a JetStream context using `nc.jetStream()`.
6. Starts publishing messages in the background using `publishInBackground()`.
7. Creates the consumer configuration and subscription options using `ConsumerConfiguration.builder()` and `PullSubscribeOptions.builder()`.
8. Subscribes to the defined subject using the pull subscription options.
9. Fetches messages from the subscription using `sub.fetch()`.
10. Processes each message by printing its details and acknowledging it.
11. Deletes the stream using `jsm.deleteStream()` once all messages have been processed.
12. Handles exceptions thrown during the execution.

Note: The method assumes a brief understanding of Nats Jetstream and its concepts like pull subscriptions, streams, and consumers.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubFetch_main.png)

## NatsKeyValueFull

**NatsKeyValueFull**

# NatsKeyValueFull

This class is an example implementation of a Key Value store using the NATS messaging system. It demonstrates how to store and retrieve data in a distributed messaging system.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Key Value Full Example", args, usageString).defaultBucket("exampleBucket").defaultDescription("Example Description").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // get the kv management context
        KeyValueManagement kvm = nc.keyValueManagement();
        // create the bucket
        KeyValueConfiguration kvc = KeyValueConfiguration.builder().name(exArgs.bucket).description(exArgs.description).maxHistoryPerKey(5).storageType(StorageType.Memory).build();
        KeyValueStatus kvs = kvm.create(kvc);
        System.out.println(kvs);
        // get the kv context for the specific bucket
        KeyValue kv = nc.keyValue(exArgs.bucket);
        // Put some keys. Each key is put in a subject in the bucket (stream)
        // The put returns the Revision number in the bucket (stream)
        System.out.println("\n1. Put");
        long seq = kv.put(BYTE_KEY, "Byte Value 1".getBytes());
        System.out.println("Revision number should be 1, got " + seq);
        seq = kv.put(STRING_KEY, "String Value 1");
        System.out.println("Revision number should be 2, got " + seq);
        seq = kv.put(LONG_KEY, 1);
        System.out.println("Revision number should be 3, got " + seq);
        // retrieve the values. all types are stored as bytes
        // so you can always get the bytes directly
        System.out.println("\n2. Get Value (Bytes)");
        byte[] bvalue = kv.get(BYTE_KEY).getValue();
        System.out.println(BYTE_KEY + " from getValue: " + new String(bvalue));
        bvalue = kv.get(STRING_KEY).getValue();
        System.out.println(STRING_KEY + " from getValue: " + new String(bvalue));
        bvalue = kv.get(LONG_KEY).getValue();
        System.out.println(LONG_KEY + " from getValue: " + new String(bvalue));
        // if you know the value is not binary and can safely be read
        // as a UTF-8 string, the getStringValue method is ok to use
        System.out.println("\n3. Get String Value");
        String svalue = kv.get(BYTE_KEY).getValueAsString();
        System.out.println(BYTE_KEY + " from getValueAsString: " + svalue);
        svalue = kv.get(STRING_KEY).getValueAsString();
        System.out.println(STRING_KEY + " from getValueAsString: " + svalue);
        svalue = kv.get(LONG_KEY).getValueAsString();
        System.out.println(LONG_KEY + " from getValueAsString: " + svalue);
        // if you know the value is a long, you can use
        // the getLongValue method
        // if it's not a number a NumberFormatException is thrown
        System.out.println("\n4. Get Long Value");
        Long lvalue = kv.get(LONG_KEY).getValueAsLong();
        System.out.println(LONG_KEY + " from getValueAsLong: " + lvalue);
        try {
            kv.get(STRING_KEY).getValueAsLong();
        } catch (NumberFormatException nfe) {
            System.out.println(STRING_KEY + " value is not a long!");
        }
        // entry gives detail about latest record of the key
        System.out.println("\n5. Get Entry");
        KeyValueEntry entry = kv.get(BYTE_KEY);
        System.out.println(BYTE_KEY + " entry: " + entry);
        entry = kv.get(STRING_KEY);
        System.out.println(STRING_KEY + " entry: " + entry);
        entry = kv.get(LONG_KEY);
        System.out.println(LONG_KEY + " entry: " + entry);
        // delete a key
        System.out.println("\n6. Delete a key");
        kv.delete(BYTE_KEY);
        // if the key has been deleted or purged, get returns null
        // watches or history will return an entry with DELETE or PURGE for the operation
        KeyValueEntry kve = kv.get(BYTE_KEY);
        System.out.println("Deleted key, result of get should be null: " + kve);
        // if the key does not exist there is no entry at all
        System.out.println("\n7. Keys does not exist");
        kve = kv.get(NOT_FOUND);
        System.out.println("Entry for " + NOT_FOUND + " should be null: " + kve);
        // Update values. You can even update a deleted key
        System.out.println("\n8.1 Update values");
        seq = kv.put(BYTE_KEY, "Byte Value 2".getBytes());
        System.out.println("Revision number should be 5, got " + seq);
        seq = kv.put(STRING_KEY, "String Value 2");
        System.out.println("Revision number should be 6, got " + seq);
        seq = kv.put(LONG_KEY, 2);
        System.out.println("Revision number should be 7, got " + seq);
        // values after updates
        System.out.println("\n8.2 Values after update");
        svalue = kv.get(BYTE_KEY).getValueAsString();
        System.out.println(BYTE_KEY + " from getValueAsString: " + svalue);
        svalue = kv.get(STRING_KEY).getValueAsString();
        System.out.println(STRING_KEY + " from getValueAsString: " + svalue);
        lvalue = kv.get(LONG_KEY).getValueAsLong();
        System.out.println(LONG_KEY + " from getValueAsLong: " + lvalue);
        // let's check the bucket info
        System.out.println("\n9.1 Bucket before update/delete");
        kvs = kvm.getStatus(exArgs.bucket);
        System.out.println(kvs);
        // update the bucket
        kvc = KeyValueConfiguration.builder(kvs.getConfiguration()).description(exArgs.description + "-changed").maxHistoryPerKey(6).build();
        kvs = kvm.update(kvc);
        System.out.println("\n9.2 Bucket after update");
        System.out.println(kvs);
        // delete the bucket
        System.out.println("\n9.3 Delete");
        kvm.delete(exArgs.bucket);
        try {
            kvm.getStatus(exArgs.bucket);
            System.out.println("UH OH! Bucket should not have been found!");
        } catch (JetStreamApiException e) {
            System.out.println("Bucket was not found!");
        }
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method in the `io.nats.examples.jetstream.NatsKeyValueFull` class is performing the following steps:

1. Parse the command line arguments and build the `ExampleArgs` object.
2. Create a NATS connection using the `ExampleUtils.createExampleOptions` method.
3. Get the key-value management context using the NATS connection.
4. Create a key-value configuration object with the specified bucket name, description, maximum history per key, and storage type.
5. Create the bucket using the key-value management context and the key-value configuration object. Save the returned key-value status object.
6. Print the key-value status object.
7. Get the key-value context for the specific bucket using the NATS connection.
8. Put some keys into the bucket using the key-value context. Each key is associated with a subject in the bucket (stream). Save the returned revision number.
9. Print the revision numbers for each key.
10. Get the values associated with the keys using the key-value context. All values are stored as bytes, so the byte arrays are obtained using the `getValue` method.
11. Print the values obtained from the key-value context.
12. Get the values associated with the keys as strings using the `getValueAsString` method.
13. Print the string values obtained from the key-value context.
14. Get the value associated with the `LONG_KEY` as a `Long` using the `getValueAsLong` method.
15. Print the `Long` value obtained from the key-value context.
16. Get the key-value entry for each key using the key-value context.
17. Print the key-value entries.
18. Delete a key using the key-value context.
19. Get the deleted key using the key-value context. It should return null.
20. Get a key that does not exist using the key-value context. It should also return null.
21. Update the values of the keys using the key-value context. Save the returned revision numbers.
22. Print the revision numbers after the updates.
23. Get the updated values as strings using the `getValueAsString` method.
24. Print the updated string values.
25. Get the status of the bucket using the key-value management context. Save the returned key-value status object.
26. Print the key-value status object.
27. Update the bucket description and maximum history per key using the key-value configuration object and the key-value management context. Save the returned key-value status object.
28. Print the updated key-value status object.
29. Delete the bucket using the key-value management context.
30. Try to get the status of the deleted bucket using the key-value management context. It should throw a `JetStreamApiException` with the message "Bucket was not found".
31. Catch any exceptions that occur during the execution of the method and print the stack trace.

The `main` method in the class `io.nats.examples.jetstream.NatsKeyValueFull` performs the following tasks:

1. Parses command line arguments and sets default values for a key-value store example.
2. Establishes a connection to the NATS server.
3. Creates a key-value management context.
4. Creates a bucket with a specific configuration.
5. Prints the status of the created bucket.
6. Retrieves the key-value context for the specific bucket.
7. Puts some key-value pairs into the bucket and prints the revision numbers.
8. Retrieves the values of the key-value pairs as bytes and as strings.
9. Retrieves the values of the key-value pairs as long values.
10. Retrieves the latest entry of each key-value pair.
11. Deletes a key.
12. Prints the result of retrieving the deleted key.
13. Updates the values of the key-value pairs.
14. Prints the updated values of the key-value pairs.
15. Retrieves and prints the status of the bucket before and after updating it.
16. Deletes the bucket.

![sequence diagram](./images/io_nats_examples_jetstream_NatsKeyValueFull_main.png)

## NatsJsManageConsumers

**NatsJsManageConsumers**

The `NatsJsManageConsumers` class is a public class that showcases the usage of the JetStream management (admin) API for stream management. It provides an example implementation of this API.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Manage Consumers", args, usageString).defaultStream("mcon-stream").defaultSubject("mcon-subject").defaultDurable("mcon-durable-").build();
    String durable1 = exArgs.durable + "1";
    String durable2 = exArgs.durable + "2";
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // 1. Add Consumers
        System.out.println("\n----------\n1. Configure And Add Consumers");
        ConsumerConfiguration cc = ConsumerConfiguration.builder().durable(// durable name is required when creating consumers
        durable1).build();
        ConsumerInfo ci = jsm.addOrUpdateConsumer(exArgs.stream, cc);
        printObject(ci);
        cc = ConsumerConfiguration.builder().durable(durable2).build();
        ci = jsm.addOrUpdateConsumer(exArgs.stream, cc);
        printObject(ci);
        // 2. get a list of ConsumerInfo's for all consumers
        System.out.println("\n----------\n2. getConsumers");
        List<ConsumerInfo> consumers = jsm.getConsumers(exArgs.stream);
        printConsumerInfoList(consumers);
        // 3. get a list of all consumers
        System.out.println("\n----------\n3. getConsumerNames");
        List<String> consumerNames = jsm.getConsumerNames(exArgs.stream);
        printObject(consumerNames);
        // 4. Delete a consumer, then list them again
        // Subsequent calls to deleteStream will throw a
        // JetStreamApiException [10014]
        System.out.println("\n----------\n3. Delete consumers");
        jsm.deleteConsumer(exArgs.stream, durable1);
        consumerNames = jsm.getConsumerNames(exArgs.stream);
        printObject(consumerNames);
        // 5. Try to delete the consumer again and get the exception
        System.out.println("\n----------\n5. Delete consumer again");
        try {
            jsm.deleteConsumer(exArgs.stream, durable1);
        } catch (JetStreamApiException e) {
            System.out.println("Exception was: '" + e.getMessage() + "'");
        }
        System.out.println("\n----------");
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception exp) {
        exp.printStackTrace();
    }
}
```
The `main` method in the `NatsJsManageConsumers` class is performing the following steps:

1. It starts by parsing the command line arguments using the `ExampleArgs` class, which sets default values for the stream, subject, and durable name.
2. It establishes a connection to the NATS server using the `Nats.connect` method and creates a `JetStreamManagement` context.
3. It uses the `createStreamExitWhenExists` method to create a stream in JetStream if it does not already exist, based on the provided stream and subject.
4. It then performs the following operations related to managing consumers:
   - Configure and add two consumers to the stream using the `addOrUpdateConsumer` method from the `JetStreamManagement` context. It creates a `ConsumerConfiguration` object with a durable name, then adds the consumer to the stream. For each consumer, it also prints the `ConsumerInfo` object using the `printObject` method.
   - Gets a list of all consumers in the stream using the `getConsumers` method and prints the list of `ConsumerInfo` objects using the `printConsumerInfoList` method.
   - Gets a list of the names of all consumers in the stream using the `getConsumerNames` method and prints the list of consumer names using the `printObject` method.
   - Deletes one of the consumers from the stream using the `deleteConsumer` method and prints the updated list of consumer names.
   - Attempts to delete the same consumer again, expecting an exception to be thrown. If an exception is caught, it prints the exception message.
5. Finally, it deletes the stream from JetStream using the `deleteStream` method.

Each step is printed to the console with a unique identifier for easy tracking and understanding.

The `main` method in the class `NatsJsManageConsumers` is used to manage consumers in JetStream through NATS. 

Here are the steps performed by this method:

1. It parses the command line arguments and creates an `ExampleArgs` object.
2. It establishes a connection to the NATS server using the provided options.
3. It creates a JetStreamManagement context.
4. It creates a stream in memory using the provided stream name and subject.
5. It configures and adds two consumers to the stream.
6. It retrieves the list of consumers for the stream.
7. It retrieves the names of all consumers for the stream.
8. It deletes one of the consumers and retrieves the updated list of consumer names.
9. It tries to delete the same consumer again, resulting in an exception.
10. Finally, it deletes the stream.

Throughout the process, informative log messages are printed to the console.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsManageConsumers_main.png)

## NatsJsPullSubFetchUseCases

**NatsJsPullSubFetchUseCases**

The `NatsJsPullSubFetchUseCases` class is an example class that demonstrates miscellaneous use cases of a pull subscription. It showcases the usage of the `fetch` method, which allows fetching a specified number of messages with a maximum wait duration. This class eliminates the need for manual handling of null values or status checks.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using macro Fetch, Use Cases", args, usageString).defaultStream("fetch-uc-stream").defaultSubject("fetch-uc-subject").defaultDurable("fetch-uc-durable-not-required").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // Build our consumer configuration and subscription options.
        // make sure the ack wait is sufficient to handle the reading and processing of the batch.
        ConsumerConfiguration cc = ConsumerConfiguration.builder().ackWait(Duration.ofMillis(2500)).build();
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).configuration(cc).build();
        // 0.1 Initialize. subscription
        // 0.2 Flush outgoing communication with/to the server, useful when app is both publishing and subscribing.
        System.out.println("\n----------\n0. Initialize the subscription and pull.");
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        // 1. Fetch, but there are no messages yet.
        // -  Read the messages, get them all (0)
        System.out.println("----------\n1. There are no messages yet");
        List<Message> messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 0 total messages, we received: " + messages.size());
        // 2. Publish 10 messages
        // -  Fetch messages, get 10
        System.out.println("----------\n2. Publish 10 which satisfies the batch");
        publish(js, exArgs.subject, "A", 10);
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 3. Publish 20 messages
        // -  Fetch messages, only get 10
        System.out.println("----------\n3. Publish 20 which is larger than the batch size.");
        publish(js, exArgs.subject, "B", 20);
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 4. There are still messages left from the last
        // -  Fetch messages, get 10
        System.out.println("----------\n4. Get the rest of the publish.");
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 5. Publish 5 messages
        // -  Fetch messages, get 5
        // -  Since there are less than batch size we only get what the server has.
        System.out.println("----------\n5. Publish 5 which is less than batch size.");
        publish(js, exArgs.subject, "C", 5);
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 5 total messages, we received: " + messages.size());
        // 6. Publish 15 messages
        // -  Fetch messages, only get 10
        System.out.println("----------\n6. Publish 15 which is more than the batch size.");
        publish(js, exArgs.subject, "D", 15);
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 total messages, we received: " + messages.size());
        // 7. There are 5 messages left
        // -  Fetch messages, only get 5
        System.out.println("----------\n7. There are 5 messages left.");
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 5 messages, we received: " + messages.size());
        // 8. Read but don't ack.
        // -  Fetch messages, get 10, but either take too long to ack them or don't ack them
        System.out.println("----------\n8. Fetch but don't ack.");
        publish(js, exArgs.subject, "E", 10);
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        System.out.println("We should have received 10 message, we received: " + messages.size());
        // longer than the ackWait
        sleep(3000);
        // 9. Fetch messages,
        // -  get the 10 messages we didn't ack
        System.out.println("----------\n9. Fetch, get the messages we did not ack.");
        messages = sub.fetch(10, Duration.ofSeconds(3));
        report(messages);
        messages.forEach(Message::ack);
        System.out.println("We should have received 10 message, we received: " + messages.size());
        System.out.println("----------\n");
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | InterruptedException e) {
        System.err.println(e);
    }
}
```
# `main` method in class `io.nats.examples.jetstream.NatsJsPullSubFetchUseCases`

The `main` method in class `io.nats.examples.jetstream.NatsJsPullSubFetchUseCases` demonstrates the use of pull-based subscription with the Fetch mechanism in JetStream. The method follows a step-by-step process to showcase different scenarios of using pull-based subscription.

## Step 0: Initialize the subscription and pull
This step initializes the pull subscription and performs an initial pull. It creates a JetStreamSubscription using the provided subject and pull options. The pull options include the consumer configuration with an acknowledgment wait duration. Then, it fetches messages from the subscription with a specified timeout.

## Step 1: There are no messages yet
In this step, the method demonstrates the case where there are no messages available to fetch. It fetches messages from the subscription and reports the result. Since there are no messages, the result should be an empty list.

## Step 2: Publish 10 messages
This step simulates publishing 10 messages to the subject. The method publishes the messages using the JetStream context and then fetches messages from the subscription. The fetched messages are reported and acknowledged. The result should include the 10 published messages.

## Step 3: Publish 20 messages
In this step, the method publishes 20 messages to the subject. It then tries to fetch messages from the subscription. However, the batch size is set to 10, so only 10 messages will be fetched. The fetched messages are reported and acknowledged. The result should include the 10 fetched messages.

## Step 4: Get the rest of the publish
This step demonstrates fetching the remaining messages from the previous publish. The method fetches messages from the subscription and reports the result. The result should include the remaining 10 messages from the previous publish.

## Step 5: Publish 5 messages
In this step, the method publishes 5 messages to the subject, which is less than the batch size. It then fetches messages from the subscription and reports the result. Since there are less than the batch size, the result should include the 5 published messages.

## Step 6: Publish 15 messages
This step involves publishing 15 messages to the subject, which is more than the batch size. The method fetches messages from the subscription and reports the result. Since the batch size is set to 10, the result should include only 10 of the published messages.

## Step 7: There are 5 messages left
Here, the method demonstrates the case where there are still 5 messages left from the previous publish. It fetches messages from the subscription and reports the result. The result should include the remaining 5 messages.

## Step 8: Fetch but don't ack
In this step, the method publishes 10 messages to the subject and fetches them from the subscription. However, it does not acknowledge the fetched messages. The result of the fetch is reported. The result should include the 10 fetched but unacknowledged messages.

## Step 9: Fetch the messages not acked
This step involves fetching the messages that were not acknowledged in the previous step. The method fetches messages from the subscription and reports the result. The result should include the 10 messages that were not previously acknowledged.

Finally, the method deletes the stream used in the example.

Note: The method includes exception handling code to handle JetStreamStatusException, JetStreamApiException, IOException, and InterruptedException. Any exception that occurs during the execution of the method will be caught and printed to the standard error stream.

The main method in the class `io.nats.examples.jetstream.NatsJsPullSubFetchUseCases` is used to demonstrate the use cases of a pull subscription with macro fetch in the NATS JetStream messaging system. 

Here is a brief description of what the method does:

1. It parses the command line arguments and initializes the JetStreamManagement and JetStream contexts.
2. It creates a stream and ensures that it exists.
3. It builds the consumer configuration and subscription options.
4. It initializes the subscription and performs an initial pull.
5. It publishes messages and fetches them in batches, showing different scenarios like having no messages, having more messages than the batch size, and having messages left from the previous batch.
6. It demonstrates reading messages without acknowledging them and fetching the unacknowledged messages later.
7. Finally, it deletes the stream.

Throughout the method, various print statements are used to provide information about the current scenario and the number of received messages.

Any exceptions that occur during the execution are caught and printed for error handling.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubFetchUseCases_main.png)

## NatsJsPubWithOptionsUseCases

**NatsJsPubWithOptionsUseCases**

The `NatsJsPubWithOptionsUseCases` class provides an example that demonstrates JetStream publishing with options.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Publish With Options Use Cases", args, usageString).defaultStream("pubopts-stream").defaultSubject("pubopts-subject").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // get a management context
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        NatsJsUtils.createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // get a regular context
        JetStream js = nc.jetStream();
        PublishOptions.Builder pubOptsBuilder = PublishOptions.builder().expectedStream(exArgs.stream).messageId("mid1");
        PublishAck pa = js.publish(exArgs.subject, "message1".getBytes(), pubOptsBuilder.build());
        System.out.printf("Published message on subject %s, stream %s, seqno %d.\n", exArgs.subject, pa.getStream(), pa.getSeqno());
        // IMPORTANT!
        // You can reuse the builder in 2 ways.
        // 1. Manually set a field to null or to UNSET_LAST_SEQUENCE if you want to clear it out.
        // 2. Use the clearExpected method to clear the expectedLastId, expectedLastSequence and messageId fields
        // Manual re-use 1. Clearing some fields
        pubOptsBuilder.expectedLastMsgId("mid1").expectedLastSequence(PublishOptions.UNSET_LAST_SEQUENCE).messageId(null);
        pa = js.publish(exArgs.subject, "message2".getBytes(), pubOptsBuilder.build());
        System.out.printf("Published message on subject %s, stream %s, seqno %d.\n", exArgs.subject, pa.getStream(), pa.getSeqno());
        // Manual re-use 2. Setting all the expected fields again
        pubOptsBuilder.expectedLastMsgId(null).expectedLastSequence(// last sequence can be found in last ack
        pa.getSeqno()).messageId("mid3");
        pa = js.publish(exArgs.subject, "message3".getBytes(), pubOptsBuilder.build());
        System.out.printf("Published message on subject %s, stream %s, seqno %d.\n", exArgs.subject, pa.getStream(), pa.getSeqno());
        // reuse() method clears all the fields, then we set some fields.
        pubOptsBuilder.clearExpected().expectedLastSequence(// last sequence can be found in last ack
        pa.getSeqno()).messageId("mid4");
        pa = js.publish(exArgs.subject, "message4".getBytes(), pubOptsBuilder.build());
        System.out.printf("Published message on subject %s, stream %s, seqno %d.\n", exArgs.subject, pa.getStream(), pa.getSeqno());
        // exception when the expected stream does not match [10060]
        try {
            PublishOptions opts = PublishOptions.builder().expectedStream("wrongStream").build();
            js.publish(exArgs.subject, "ex1".getBytes(), opts);
        } catch (JetStreamApiException e) {
            System.out.format("Exception was: '%s'\n", e);
        }
        // exception with wrong last msg ID [10070]
        try {
            PublishOptions opts = PublishOptions.builder().expectedLastMsgId("wrongId").build();
            js.publish(exArgs.subject, "ex2".getBytes(), opts);
        } catch (JetStreamApiException e) {
            System.out.format("Exception was: '%s'\n", e);
        }
        // exception with wrong last sequence [10071]
        try {
            PublishOptions opts = PublishOptions.builder().expectedLastSequence(999).build();
            js.publish(exArgs.subject, "ex3".getBytes(), opts);
        } catch (JetStreamApiException e) {
            System.out.format("Exception was: '%s'\n", e);
        }
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `NatsJsPubWithOptionsUseCases` class performs the following steps:

1. Parses the command line arguments using the `ExampleArgs` builder, providing a default stream name and subject if they are not provided.
2. Establishes a connection to the NATS server using the options created from the parsed arguments.
3. Gets a `JetStreamManagement` instance to manage JetStream streams.
4. Uses the `NatsJsUtils.createStreamExitWhenExists` method to create a stream in memory if it does not already exist, using the provided stream name and subject.
5. Gets a regular `JetStream` instance for publishing messages.
6. Creates a `PublishOptions.Builder` to customize the publishing options.
7. Publishes a message with the subject and payload specified in the arguments, using the `PublishOptions` built from the `PublishOptions.Builder`.
8. Prints out the details of the published message, including the subject, stream, and sequence number.
9. Clears some fields in the `PublishOptions.Builder` manually, and publishes another message with the updated options.
10. Prints out the details of the published message.
11. Sets all the expected fields in the `PublishOptions.Builder` again, based on the last acknowledgement received, and publishes another message.
12. Prints out the details of the published message.
13. Clears all the fields in the `PublishOptions.Builder` using the `clearExpected` method, and publishes another message.
14. Prints out the details of the published message.
15. Catches a `JetStreamApiException` if the expected stream in the `PublishOptions` does not match the actual stream, and prints out the exception.
16. Catches a `JetStreamApiException` if the expected last message ID in the `PublishOptions` is incorrect, and prints out the exception.
17. Catches a `JetStreamApiException` if the expected last sequence in the `PublishOptions` is incorrect, and prints out the exception.
18. Deletes the stream using the `JetStreamManagement` instance, since it is no longer needed.
19. Catches and prints out any other exceptions that may occur during the execution of the method.

The `main` method in the `NatsJsPubWithOptionsUseCases` class is used to demonstrate various use cases of publishing messages with options in the NATS JetStream library. 

Here's a brief summary of what this method does:

1. It parses the command line arguments and creates an instance of `ExampleArgs` using the provided options.
2. It establishes a connection to the NATS server using the options from `ExampleArgs`.
3. It creates a management context to interact with JetStream.
4. It uses a utility method to create a stream if it doesn't already exist.
5. It obtains a regular context to publish messages to JetStream.
6. It creates a `PublishOptions.Builder` instance with specific options for publishing.
7. It publishes a message with the provided options and retrieves the `PublishAck` object.
8. It prints the details of the published message (subject, stream, seqno).
9. It demonstrates how to reuse the builder by modifying and reusing it to publish more messages.
10. It shows how to handle exceptions when the expected stream, last message ID, or last sequence do not match.
11. Finally, it deletes the stream that was created earlier.

This method is primarily used for testing and demonstrating the functionality of the NATS JetStream library for publishing messages with different options.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPubWithOptionsUseCases_main.png)

## NatsJsPushSubBasicAsync

**NatsJsPushSubBasicAsync**

The `NatsJsPushSubBasicAsync` class is an example that demonstrates JetStream basic asynchronous push subscribing with a handler. It is designed to be run after the `NatsJsPub` class, which sets up the message data.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe Basic Async", args, usageString).defaultStream("example-stream").defaultSubject("example-subject").defaultMsgCount(100).// .defaultDurable("push-sub-basic-async-durable")
    build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server, true))) {
        // The stream (and data) must exist
        exitIfStreamNotExists(nc, exArgs.stream);
        // create a dispatcher without a default handler.
        Dispatcher dispatcher = nc.createDispatcher();
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        CountDownLatch msgLatch = new CountDownLatch(exArgs.msgCount);
        AtomicInteger received = new AtomicInteger();
        AtomicInteger ignored = new AtomicInteger();
        // create our message handler.
        MessageHandler handler = msg -> {
            if (msgLatch.getCount() == 0) {
                ignored.incrementAndGet();
                System.out.println("Message Ignored, latch count already reached " + new String(msg.getData(), StandardCharsets.UTF_8));
                msg.nak();
            } else {
                received.incrementAndGet();
                System.out.println("\nMessage Received:");
                if (msg.hasHeaders()) {
                    System.out.println("  Headers:");
                    for (String key : msg.getHeaders().keySet()) {
                        for (String value : msg.getHeaders().get(key)) {
                            System.out.printf("    %s: %s\n", key, value);
                        }
                    }
                }
                System.out.printf("  Subject: %s\n  Data: %s\n", msg.getSubject(), new String(msg.getData(), StandardCharsets.UTF_8));
                System.out.println("  " + msg.metaData());
                // This example here's no auto-ack.
                // The default Consumer Configuration AckPolicy is Explicit
                // so we need to ack the message or it'll be redelivered.
                msg.ack();
                msgLatch.countDown();
            }
        };
        // Build our subscription options.
        // * A push subscription means the server will "push" us messages.
        // * Durable means the server will remember where we are if we use that name.
        // * Durable can by null or empty, the builder treats them the same.
        // * The stream name is not technically required. If it is not provided, the
        //   code building the subscription will look it up by making a request to the server.
        //   If you know the stream name, you might as well supply it and save a trip to the server.
        PushSubscribeOptions so = PushSubscribeOptions.builder().stream(exArgs.stream).durable(// it's okay if this is null, the builder handles it
        exArgs.durable).build();
        // Subscribe using the handler
        js.subscribe(exArgs.subject, dispatcher, handler, false, so);
        // Wait for messages to arrive using the countdown latch. But don't wait forever.
        boolean countReachedZero = msgLatch.await(3, TimeUnit.SECONDS);
        System.out.printf("\nReceived %d messages. Ignored %d messages. Count Reached Zero ? %B.\n", received.get(), ignored.get(), countReachedZero);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the class `io.nats.examples.jetstream.NatsJsPushSubBasicAsync` performs the following steps:

1. Parses the command line arguments using the `ExampleArgs` class and sets default values for the stream, subject, and message count.
2. Establishes a connection to the NATS server using `Nats.connect`.
3. Checks if the specified stream exists using the `exitIfStreamNotExists` method.
4. Creates a dispatcher without a default handler using `nc.createDispatcher`.
5. Creates a JetStream context using `nc.jetStream`.
6. Initializes a `CountDownLatch` to synchronize the receipt of messages.
7. Initializes `AtomicInteger` variables to keep track of the number of received and ignored messages.
8. Defines a message handler that processes incoming messages.
9.  If the `msgLatch` count reaches zero, the message is ignored and a message is printed to the console. The message is negatively acknowledged (`msg.nak`).
10. If the `msgLatch` count is greater than zero, the message is processed, the received count is incremented, and various information about the message is printed to the console. The message is positively acknowledged (`msg.ack`) and the `msgLatch` count is decremented.
11. Builds the options for the subscription, including the stream, subject, and durable name.
12. Subscribes to the specified subject using the message handler, dispatcher, and the subscription options.
13. Waits for messages to arrive using the `msgLatch` countdown latch for a maximum of 3 seconds.
14. Prints the final statistics, including the number of received, ignored, and expired messages.
15. Catches any exceptions that occur during the execution of the method and prints the stack trace.

This method demonstrates how to create a push subscription in JetStream and handle incoming messages asynchronously.

The `main` method in the `NatsJsPushSubBasicAsync` class is the entry point of the program. 

This method performs the following steps:
1. Parses the command line arguments and sets default values for the stream, subject, and message count.
2. Establishes a connection to the NATS server.
3. Checks if the specified stream exists.
4. Creates a NATS dispatcher.
5. Creates a JetStream context.
6. Initializes counters for received and ignored messages.
7. Defines a message handler that processes incoming messages.
8. Subscribes to the specified subject using the handler and push subscription options.
9. Waits for messages to arrive within a specified timeout period.
10. Prints the total number of received and ignored messages, and whether the message count reached zero.
11. Handles any exceptions that occur during the execution of the method.

Overall, this method sets up a push subscription to a subject in the NATS server using JetStream and processes incoming messages asynchronously.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubBasicAsync_main.png)

## NatsJsPubVersusCorePub

**NatsJsPubVersusCorePub**

The `NatsJsPubVersusCorePub` class provides an example of how to publish messages to a stream using either the `JetStream.publish(...)` method or the core `Connection.publish(...)` method. The choice between these two methods depends on whether receiving a publish acknowledgment and setting publish expectations are important to your application.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Publish JetStream Versus Core", args, usageString).defaultStream("js-or-core-stream").defaultSubject("js-or-core-subject").build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStream context.  This hangs off the original connection
        // allowing us to produce data to streams and consume data from
        // JetStream consumers.
        JetStream js = nc.jetStream();
        // Use the utility to create a stream stored in memory.
        NatsJsUtils.createStreamExitWhenExists(nc, exArgs.stream, exArgs.subject);
        // Regular Nats publish is straightforward
        nc.publish(exArgs.subject, "regular-message".getBytes(StandardCharsets.UTF_8));
        // A JetStream publish allows you to set publish options
        // that a regular publish does not.
        // A JetStream publish returns an ack of the publish. There
        // is no ack in a regular message.
        Message msg = NatsMessage.builder().subject(exArgs.subject).data("js-message", StandardCharsets.UTF_8).build();
        PublishAck pa = js.publish(msg);
        System.out.println(pa);
        // set up the subscription
        JetStreamSubscription sub = js.subscribe(exArgs.subject);
        nc.flush(Duration.ofSeconds(5));
        // Both messages appear in the stream
        msg = sub.nextMessage(Duration.ofSeconds(1));
        msg.ack();
        System.out.println("Received Data: " + new String(msg.getData()) + "\n          " + msg.metaData());
        msg = sub.nextMessage(Duration.ofSeconds(1));
        msg.ack();
        System.out.println("Received Data: " + new String(msg.getData()) + "\n          " + msg.metaData());
        // delete the stream since we are done with it.
        nc.jetStreamManagement().deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the class `io.nats.examples.jetstream.NatsJsPubVersusCorePub` performs the following steps:

1. It starts by parsing the command-line arguments using the `ExampleArgs` utility class, which is used to specify the name of the JetStream or Core stream and subject. If these arguments are not provided, default values are used.

2. It establishes a connection to the NATS server using the `Nats.connect` method and passes the server address obtained from `ExampleUtils.createExampleOptions` utility method.

3. The method then creates a JetStream context, `js`, using the `nc.jetStream()` method. This enables producing and consuming data from JetStream.

4. Next, it uses the `NatsJsUtils.createStreamExitWhenExists` utility method to create a stream with the specified name and subject if it does not already exist. This utility method handles the logic to create a stream stored in memory.

5. After that, a regular NATS publish is performed using the `nc.publish` method. The subject and message data are passed to the method.

6. The method then demonstrates a JetStream publish by creating a `Message` object using the `NatsMessage.builder()` method. The subject and message data are specified in this object. This publish allows you to set publish options that are not available in regular publish.

7. The JetStream `js.publish` method is called with the `Message` object to publish the message. The `PublishAck` object, `pa`, is obtained as a result. This `PublishAck` represents an acknowledgement of the publish operation.

8. The `pa` object is printed using `System.out.println` to show the acknowledgement information.

9. A JetStream subscription is set up by calling the `js.subscribe` method with the subject obtained from the command-line arguments. This subscription allows receiving and consuming messages from the specified subject.

10. The `nc.flush` method is used to flush any pending messages to the server within a specific timeout.

11. The `sub.nextMessage` method is called twice to receive messages from the subscription. The duration of waiting for messages is set to 1 second in each call. The received message is stored in the `msg` object.

12. The `msg.ack` method is called to acknowledge the receipt of the message.

13. The received message data is printed using `System.out.println` along with the metadata of the message.

14. The stream created earlier is deleted using the `nc.jetStreamManagement().deleteStream` method.

15. Finally, any exceptions that occur during the execution of the method are caught, and their stack traces are printed using `e.printStackTrace()`.

The `main` method in the `NatsJsPubVersusCorePub` class is used to publish messages to a JetStream or Core stream in NATS. 

Here's a breakdown of what the method does:

1. It parses the command-line arguments and sets default values for the stream and subject if not provided.
2. It establishes a connection to the NATS server using the provided server options.
3. It creates a JetStream context on top of the NATS connection, which allows for producing and consuming data from JetStream.
4. It creates a stream if it doesn't already exist using the provided stream and subject.
5. It publishes a regular message to the subject using NATS publish.
6. It publishes a JetStream message to the subject and prints the publish acknowledgment.
7. It sets up a JetStream subscription to the subject.
8. It waits for messages to appear in the stream for a specific duration.
9. It prints the received message data and metadata.
10. It acknowledges the processed messages.
11. It deletes the stream through the JetStream management API.
12. Any exceptions that occur during the execution are caught and printed to the standard error.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPubVersusCorePub_main.png)

## NatsJsPub

**NatsJsPub**

The `NatsJsPub` class is a public class that serves as an example for demonstrating JetStream publishing. This class showcases how to use JetStream to publish messages.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Publish", args, usageString).defaultStream("example-stream").defaultSubject("example-subject").defaultMessage("hello").defaultMsgCount(10).build();
    String hdrNote = exArgs.hasHeaders() ? ", with " + exArgs.headers.size() + " header(s)" : "";
    System.out.printf("\nPublishing to %s%s. Server is %s\n\n", exArgs.subject, hdrNote, exArgs.server);
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStream context.  This hangs off the original connection
        // allowing us to produce data to streams and consume data from
        // JetStream consumers.
        JetStream js = nc.jetStream();
        // Create the stream
        NatsJsUtils.createStreamOrUpdateSubjects(nc, exArgs.stream, exArgs.subject);
        int stop = exArgs.msgCount < 2 ? 2 : exArgs.msgCount + 1;
        for (int x = 1; x < stop; x++) {
            // make unique message data if you want more than 1 message
            String data = exArgs.msgCount < 2 ? exArgs.message : exArgs.message + "-" + x;
            // create a typical NATS message
            Message msg = NatsMessage.builder().subject(exArgs.subject).headers(exArgs.headers).data(data, StandardCharsets.UTF_8).build();
            // Publish a message and print the results of the publish acknowledgement.
            // We'll use the defaults for this simple example, but there are options
            // to constrain publishing to certain streams, expect sequence numbers and
            // more. See the NatsJsPubWithOptionsUseCases.java example for details.
            // An exception will be thrown if there is a failure.
            PublishAck pa = js.publish(msg);
            System.out.printf("Published message %s on subject %s, stream %s, seqno %d.\n", data, exArgs.subject, pa.getStream(), pa.getSeqno());
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
## Description of the `main` method in class `io.nats.examples.jetstream.NatsJsPub`:

1. The method `main` takes an array of `String` arguments as input.
2. It initializes an `ExampleArgs` object `exArgs` by using the `ExampleArgs.builder()` method, passing in the arguments, a usageString, and default values for stream, subject, message, and msgCount.
3. It creates a headerNote string based on whether `exArgs` has any headers or not.
4. It prints the message `Publishing to [exArgs.subject][hdrNote]. Server is [exArgs.server]`.
5. It creates a connection `nc` with the NATS server by using the `Nats.connect()` method, passing in the options obtained from `ExampleUtils.createExampleOptions(exArgs.server)`.
6. It creates a JetStream context `js` by using the `nc.jetStream()` method.
7. It creates a stream or updates the subjects of an existing stream by calling the `NatsJsUtils.createStreamOrUpdateSubjects()` method, passing in the connection `nc`, `exArgs.stream`, and `exArgs.subject`.
8. It sets the `stop` variable to the value of `exArgs.msgCount + 1`, if `exArgs.msgCount` is less than 2. Otherwise, it sets `stop` to 2.
9. It enters a for loop that iterates from 1 to `stop` (exclusive).
10. For each iteration of the loop, it creates a `String` `data` by appending a unique identifier to `exArgs.message`.
11. It creates a `Message` object `msg` by using the `NatsMessage.builder()` method, setting the subject as `exArgs.subject`, headers as `exArgs.headers`, data as `data` encoded in UTF-8 using `StandardCharsets`, and builds the message.
12. It publishes the message by calling the `js.publish()` method, passing in the `msg`.
13. It prints the result of the publish acknowledgement, including the published message, subject, stream, and sequence number.
14. Any exceptions that occur during the execution of the code are caught and their stack trace is printed.

The `main` method in the `NatsJsPub` class is responsible for publishing messages to a specified NATS subject using JetStream. It first parses the command line arguments using `ExampleArgs` and sets default values if not provided. It then creates a JetStream context and creates a stream if it doesn't exist. 

Next, it loops over the specified message count and publishes messages to the subject. If the message count is greater than 1, it appends a unique identifier to each message. It creates a NATS message with the subject, headers, and data, and publishes it using JetStream. It prints the results of the publish acknowledgement, including the published message data, subject, stream, and sequence number.

If any exception occurs during the execution, it will be caught and printed to the console.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPub_main.png)

## NatsJsPushSubDeliverSubject

**NatsJsPushSubDeliverSubject**

The `NatsJsPushSubDeliverSubject` class is a Java class that demonstrates JetStream push subscribing with a delivery subject. It showcases how the delivery subject can be used as a subject of a core Nats message.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Push Subscribe With Deliver Subject", args, usageString).defaultStream("ds-stream").defaultSubject("ds-subject-").defaultDeliverSubject("ds-target-").build();
    String subjectNoAck = exArgs.subject + "noack";
    String subjectAck = exArgs.subject + "ack";
    String deliverNoAck = exArgs.deliverSubject + "noack";
    String deliverAck = exArgs.deliverSubject + "ack";
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, subjectNoAck, subjectAck);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // The server uses the delivery subject as both an inbox for a JetStream subscription
        // and as a core nats messages subject.
        // BUT BE CAREFUL. THIS IS STILL A JETSTREAM SUBJECT AND ALL MESSAGES
        // ADHERE TO THE ACK POLICY
        // NoAck 1. Set up the noAck consumer / deliver subject configuration
        ConsumerConfiguration cc = ConsumerConfiguration.builder().ackPolicy(AckPolicy.None).ackWait(Duration.ofSeconds(1)).build();
        PushSubscribeOptions pso = PushSubscribeOptions.builder().deliverSubject(deliverNoAck).configuration(cc).build();
        // NoAck 2. Set up the JetStream and core subscriptions
        //          Notice the JetStream subscribes to the real subject
        //          and the core subscribes to the delivery subject
        //          Order matters, you must do the JetStream subscribe first
        //          But you also must make sure the core sub is made
        //          before messages are published
        JetStreamSubscription jsSub = js.subscribe(subjectNoAck, pso);
        nc.flush(Duration.ofSeconds(5));
        Subscription coreSub = nc.subscribe(deliverNoAck);
        // NoAck 3. Publish to the real subject
        publish(js, subjectNoAck, "A", 1);
        // NoAck 4. Read the message with the js no ack subscription. No need to ack
        Message msg = jsSub.nextMessage(Duration.ofSeconds(1));
        printMessage("\nNoAck 4. Read w/JetStream sub", msg);
        // NoAck 5. Read the message with the core subscription on the
        //          no ack deliver subject. Since this message is a JetStream
        //          message we could ack. But we don't have to since the consumer
        //          was setup as AckPolicy None
        msg = coreSub.nextMessage(Duration.ofSeconds(1));
        printMessage("NoAck 5. Read w/core sub", msg);
        // NoAck 6. Sleep longer than the ack wait period to check and make sure the
        //     message is not replayed
        sleep(1100);
        msg = coreSub.nextMessage(Duration.ofSeconds(1));
        printMessage("NoAck 6. Read w/core sub.\nAck Policy is none so no replay even though message was not Ack'd.\nmessage should be null", msg);
        // Ack 1. Set up the Ack consumer / deliver subject configuration
        cc = ConsumerConfiguration.builder().ackPolicy(AckPolicy.Explicit).ackWait(Duration.ofSeconds(1)).build();
        pso = PushSubscribeOptions.builder().deliverSubject(deliverAck).configuration(cc).build();
        // Ack 2. Set up the JetStream and core subscriptions
        jsSub = js.subscribe(subjectAck, pso);
        nc.flush(Duration.ofSeconds(5));
        coreSub = nc.subscribe(deliverAck);
        // Ack 3. Publish to the real subject
        publish(js, subjectAck, "B", 1);
        // Ack 4. Read the message with the js no ack subscription. No need to ack
        msg = jsSub.nextMessage(Duration.ofSeconds(1));
        printMessage("\nAck 4. Read w/JetStream sub", msg);
        // Ack 5. Read the message with the core subscription on the
        //        ack deliver subject.
        //        Even though it is read on a core subscription
        //        it still is a JetStream message. Don't ack this time
        msg = coreSub.nextMessage(Duration.ofSeconds(1));
        printMessage("Ack 5. Read w/core sub", msg);
        // Ack 6. Sleep longer than the ack wait period to check and
        //        see that the message is re-delivered. Ack this time.
        sleep(1100);
        msg = coreSub.nextMessage(Duration.ofSeconds(1));
        msg.ack();
        printMessage("Ack 6. Read w/core sub.\nWasn't Ack'd after step 'Ack 5.' so message was replayed.", msg);
        // Ack 7. Sleep longer than the ack wait period. The message
        //        is not re-delivered this time
        sleep(1100);
        msg = coreSub.nextMessage(Duration.ofSeconds(1));
        printMessage("Ack 7. Read w/core sub.\nMessage received by core sub in step 'Ack 6.' was JetStream so it was Ack'd and therefore not replayed.\nMessage should be null", msg);
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the class `NatsJsPushSubDeliverSubject` performs the following steps:

1. It parses the command-line arguments and creates an `ExampleArgs` object containing the necessary values.
2. It constructs the subject and deliver subject names by appending certain strings to the default subject and deliver subject names from the `ExampleArgs` object.
3. It establishes a connection to the NATS server using the provided server options.
4. It creates a `JetStreamManagement` context using the established NATS connection.
5. It creates a JetStream stream using the `createStreamExitWhenExists` method, passing the `JetStreamManagement` context, stream name, and subjects as arguments.
6. It creates a `JetStream` context using the established NATS connection.
7. It configures a consumer with no ack policy and a deliver subject for no ack, and sets up a JetStream subscription using `PushSubscribeOptions`.
8. It subscribes to the deliver subject using a core NATS subscription.
9. It publishes a message to the real subject.
10. It reads the message from the JetStream subscription without acknowledging it.
11. It reads the message from the core subscription on the deliver subject without acknowledging it.
12. It sleeps for a duration longer than the configured ack wait period.
13. It reads another message from the core subscription, but it should be null since the message was not acknowledged.
14. It configures a consumer with an explicit ack policy and a deliver subject for ack, and sets up a JetStream subscription using `PushSubscribeOptions`.
15. It subscribes to the deliver subject using a core NATS subscription.
16. It publishes a message to the real subject.
17. It reads the message from the JetStream subscription without acknowledging it.
18. It reads the message from the core subscription on the deliver subject without acknowledging it.
19. It sleeps for a duration longer than the configured ack wait period.
20. It reads another message from the core subscription, acknowledges it, and prints the message.
21. It sleeps for a duration longer than the ack wait period.
22. It reads another message from the core subscription, but it should be null since the message was acknowledged and not replayed.
23. It deletes the JetStream stream using the `deleteStream` method of the `JetStreamManagement` context.

This method demonstrates how to use JetStream to subscribe to a subject and process messages with or without acknowledging them. It also shows the behavior of message replay when using different ack policies.

The `main` method in the class `io.nats.examples.jetstream.NatsJsPushSubDeliverSubject` is responsible for demonstrating the usage of push-subscribe with deliver subject in JetStream. 

Here's a high-level overview of what the method does:
1. It parses the command line arguments and builds an `ExampleArgs` object.
2. It establishes a connection to the NATS server.
3. It creates a JetStreamManagement context and uses it to create a stream if it doesn't already exist.
4. It creates a JetStream context.
5. It sets up a no-ack consumer and a JetStream subscription using a specified subject and deliver subject.
6. It publishes a message to the subject.
7. It reads the message from the JetStream subscription and prints it.
8. It reads the message from the core subscription on the deliver subject and prints it.
9. It sets up an ack consumer and a JetStream subscription using a different subject and deliver subject.
10. It publishes another message to the subject.
11. It reads the message from the JetStream subscription and prints it.
12. It reads the message from the core subscription on the deliver subject and prints it.
13. It waits for a period of time to allow the message to be redelivered.
14. It reads the message from the core subscription again, acknowledges the message, and prints it.
15. It waits for another period of time and attempts to read the message from the core subscription, which should be null.
16. Finally, it deletes the stream.

This method demonstrates how to use push-subscribe with deliver subject in JetStream and illustrates the different behavior when using different acknowledgement policies.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubDeliverSubject_main.png)

### private static void printMessage(String label, Message msg) 
```java
private static void printMessage(String label, Message msg) {
    System.out.println(label);
    if (msg == null) {
        System.out.println("  Message: null");
    } else {
        System.out.println("  Message: " + msg);
        System.out.println("  JetStream: " + msg.isJetStream());
        System.out.println("  Meta: " + msg.metaData());
    }
    System.out.println();
}
```
The `printMessage` method in the `NatsJsPushSubDeliverSubject` class is responsible for printing out information about the given message. Here are the steps it follows:

1. Print the given label parameter: 
   ```java
   System.out.println(label);
   ```

2. Check if the `msg` parameter is null. If it is, print a message indicating that the message is null:
   ```java
   if (msg == null) {
       System.out.println("  Message: null");
   }
   ```

3. If the `msg` parameter is not null, print information about the message:
   - Print the message itself by concatenating the message object with the string "Message: ":
     ```java
     System.out.println("  Message: " + msg);
     ```

   - Print whether the message is a JetStream message or not by calling the `isJetStream` method on the message object:
     ```java
     System.out.println("  JetStream: " + msg.isJetStream());
     ```

   - Print the metadata of the message by calling the `metaData` method on the message object:
     ```java
     System.out.println("  Meta: " + msg.metaData());
     ```

4. Print a blank line to separate the output from the next printed message:
   ```java
   System.out.println();
   ```

This method provides a step-by-step description of what it does based on the given body of code.

The `printMessage` method is a private static method defined in the `io.nats.examples.jetstream.NatsJsPushSubDeliverSubject` class. 

This method takes two parameters: a `String` called `label` and a `Message` called `msg`. 

The purpose of this method is to print information about the given message. 

First, it prints the `label`. Then, it checks if the `msg` is `null`. If the `msg` is `null`, it prints "  Message: null". Otherwise, it prints the value of `msg` using its `toString()` method. 

After that, it prints whether the message is from JetStream or not using the `isJetStream()` method of `msg`. 

Finally, it prints the metadata of the message using the `metaData()` method of `msg`. 

Note that this method is defined as `private` and `static`, meaning it can only be accessed within the same class and there is no need to create an instance of the class to use this method.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPushSubDeliverSubject_printMessage.png)

## NatsJsPullSubIterate

**NatsJsPullSubIterate**

The `NatsJsPullSubIterate` class is used to demonstrate the basic use of a pull subscription. It provides a method called `iterate(int batchSize, Duration or millis maxWait)`, which is used for iterating pull operations.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    ExampleArgs exArgs = ExampleArgs.builder("Pull Subscription using macro Iterate", args, usageString).defaultStream("iterate-stream").defaultSubject("iterate-subject").defaultDurable("iterate-durable-not-required").defaultMsgCount(15).build();
    try (Connection nc = Nats.connect(ExampleUtils.createExampleOptions(exArgs.server))) {
        // Create a JetStreamManagement context.
        JetStreamManagement jsm = nc.jetStreamManagement();
        // Use the utility to create a stream stored in memory.
        createStreamExitWhenExists(jsm, exArgs.stream, exArgs.subject);
        // Create our JetStream context.
        JetStream js = nc.jetStream();
        // start publishing the messages, don't wait for them to finish, simulating an outside producer
        publishInBackground(js, exArgs.subject, "iterate-message", exArgs.msgCount);
        // Build our consumer configuration and subscription options.
        // make sure the ack wait is sufficient to handle the reading and processing of the batch.
        ConsumerConfiguration cc = ConsumerConfiguration.builder().ackWait(Duration.ofMillis(2500)).build();
        PullSubscribeOptions pullOptions = PullSubscribeOptions.builder().durable(exArgs.durable).configuration(cc).build();
        JetStreamSubscription sub = js.subscribe(exArgs.subject, pullOptions);
        nc.flush(Duration.ofSeconds(1));
        int red = 0;
        while (red < exArgs.msgCount) {
            Iterator<Message> iter = sub.iterate(10, Duration.ofSeconds(1));
            while (iter.hasNext()) {
                Message m = iter.next();
                // process message
                red++;
                System.out.println("" + red + ". " + m);
                m.ack();
            }
        }
        // delete the stream since we are done with it.
        jsm.deleteStream(exArgs.stream);
    } catch (RuntimeException e) {
        // Synchronous pull calls, including raw calls, fetch, iterate and reader
        // can throw JetStreamStatusException, although it is rare.
        // It also can happen if a new server version introduces a status the client does not understand.
        // The two current statuses that cause this are:
        // 1. 409 "Consumer Deleted" - The consumer was deleted externally in the middle of a pull request.
        // 2. 409 "Consumer is push based" - The consumer was modified externally and changed into a push consumer
        System.err.println(e);
    } catch (JetStreamApiException | IOException | TimeoutException | InterruptedException e) {
        System.err.println(e);
    }
}
```
The `main` method in class `io.nats.examples.jetstream.NatsJsPullSubIterate` is responsible for setting up a pull subscription using the JetStream API and iterating over the received messages.

Here are the steps performed by the method:

1. Parse command-line arguments using `ExampleArgs.builder` to create an `ExampleArgs` object.
2. Establish a connection to the NATS server using `Nats.connect` and provide the server options from `ExampleUtils.createExampleOptions`.
3. Retrieve a JetStreamManagement context from the NATS connection using `nc.jetStreamManagement`.
4. Use the utility method `createStreamExitWhenExists` to create a stream if it doesn't exist. This method ensures that stream creation does not fail if the stream already exists.
5. Retrieve a JetStream context from the NATS connection using `nc.jetStream`.
6. Publish a specified number of messages in the background using the `publishInBackground` method. This method simulates an external producer.
7. Build the consumer configuration using `ConsumerConfiguration.builder` and set the acknowledgement wait time to 2500 milliseconds.
8. Build the pull subscription options using `PullSubscribeOptions.builder` and set the durable name and consumer configuration.
9. Subscribe to the specified subject using the JetStream context and the pull subscription options. This returns a `JetStreamSubscription` object.
10. Flush the NATS connection to ensure that all pending messages are sent before proceeding.
11. Set an initial count for the number of consumed messages to 0.
12. Start a loop that continues until the desired number of messages is consumed.
13. Obtain an iterator from the subscription using `sub.iterate` and specifying a batch size of 10 and timeout of 1 second.
14. Iterate over the messages using a `while` loop and the `hasNext` method of the iterator.
15. Retrieve each message using the `next` method of the iterator.
16. Process the message by incrementing the count, printing the message, and sending an acknowledgement using `m.ack`.
17. Repeat steps 13-16 until the desired number of messages is consumed.
18. Delete the stream using the `deleteStream` method of the JetStreamManagement context since the processing is done.
19. Handle any exceptions that may occur during the execution of the method, such as `JetStreamStatusException`, `JetStreamApiException`, `IOException`, `TimeoutException`, or `InterruptedException`.

The `main` method in the `NatsJsPullSubIterate` class is used to demonstrate and execute a pull subscription using the JetStream feature in NATS messaging system.

Here is a brief summary of what the method does:

1. Parses command line arguments using `ExampleArgs` utility class.
2. Establishes a connection to the NATS server using the provided options.
3. Creates a JetStreamManagement context `jsm`.
4. Uses the `createStreamExitWhenExists` utility method to create a stream if it doesn't exist.
5. Creates a JetStream context `js`.
6. Starts publishing messages to a subject in the background to simulate an external message producer.
7. Builds a consumer configuration and pull subscription options.
8. Subscribes to the subject using the pull subscription options and retrieves a `JetStreamSubscription`.
9. Starts a loop to read and process messages in batches using the `iterate` method on the subscription.
10. Acknowledges each message after processing it.
11. Deletes the stream once all messages have been processed.
12. Handles exceptions thrown during the process, including `JetStreamStatusException`, `JetStreamApiException`, `IOException`, `TimeoutException`, and `InterruptedException`.

The method provides a complete example of how to interact with JetStream for pull-based message consumption in NATS.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPullSubIterate_main.png)

## NatsJsPrefix

**NatsJsPrefix**

The `NatsJsPrefix` class provides an example of connecting to an account that uses a custom prefix. It demonstrates how to set up server configuration and configure accounts with specific exports and imports. This class also includes instructions on starting the NATS server.
### public static void main(String[] args) 
```java
public static void main(String[] args) {
    String prefix = "tar.api";
    String streamMadeBySrc = "stream-made-by-src";
    String streamMadeByTar = "stream-made-by-tar";
    String subjectMadeBySrc = "sub-made-by.src";
    String subjectMadeByTar = "sub-made-by.tar";
    String serverSrc = "nats://src:spass@localhost:4222";
    String serverTar = "nats://tar:tpass@localhost:4222";
    try (Connection ncSrc = Nats.connect(ExampleUtils.createExampleOptions(serverSrc));
        Connection ncTar = Nats.connect(ExampleUtils.createExampleOptions(serverTar))) {
        // Setup JetStreamOptions. SOURCE does not need prefix
        JetStreamOptions jsoSrc = JetStreamOptions.builder().build();
        JetStreamOptions jsoTar = JetStreamOptions.builder().prefix(prefix).build();
        // Management api allows us to create streams
        JetStreamManagement jsmSrc = ncSrc.jetStreamManagement(jsoSrc);
        JetStreamManagement jsmTar = ncTar.jetStreamManagement(jsoTar);
        // add streams with both account
        System.out.println("\n----------\n1S. Add stream from source account.");
        StreamConfiguration scSrc = StreamConfiguration.builder().name(streamMadeBySrc).storageType(StorageType.Memory).subjects(subjectMadeBySrc).build();
        printStreamInfo(jsmSrc.addStream(scSrc));
        System.out.println("----------\n1T. Add stream from target account.");
        StreamConfiguration scTar = StreamConfiguration.builder().name(streamMadeByTar).storageType(StorageType.Memory).subjects(subjectMadeByTar).build();
        printStreamInfo(jsmTar.addStream(scTar));
        // JetStream for both accounts
        System.out.println("----------\n2S. Connect to js from source account.");
        JetStream jsSrc = ncSrc.jetStream(jsoSrc);
        System.out.println("2T. Connect to js from source account.");
        JetStream jsTar = ncTar.jetStream(jsoTar);
        // publish messages from both accounts to both subjects
        System.out.println("----------\n3 S->S. Publish on source stream from source account.");
        jsSrc.publish(subjectMadeBySrc, "src-to-src".getBytes());
        System.out.println("3 S->T. Publish on source target from source account.");
        jsSrc.publish(subjectMadeByTar, "src-to-tar".getBytes());
        System.out.println("3 T->S. Publish on source stream from target account.");
        jsTar.publish(subjectMadeBySrc, "tar-to-src".getBytes());
        System.out.println("3 T->T. Publish on target stream from target account.");
        jsTar.publish(subjectMadeByTar, "tar-to-tar".getBytes());
        // subscribe and read messages
        System.out.println("----------\n4 S<-S. Read from " + subjectMadeBySrc + " from source account");
        readMessages(ncSrc, jsSrc, subjectMadeBySrc);
        System.out.println("4 S<-T. Read from " + subjectMadeByTar + " from source account");
        readMessages(ncSrc, jsSrc, subjectMadeByTar);
        System.out.println("4 T<-S. Read from " + subjectMadeBySrc + " from target account");
        readMessages(ncTar, jsTar, subjectMadeBySrc);
        System.out.println("4 T<-T. Read from " + subjectMadeByTar + " from target account");
        readMessages(ncTar, jsTar, subjectMadeByTar);
        System.out.println("----------\n");
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```
The `main` method in the `io.nats.examples.jetstream.NatsJsPrefix` class performs the following steps:

1. Set up the necessary variables:
   - `prefix` is set to "tar.api".
   - `streamMadeBySrc` is set to "stream-made-by-src".
   - `streamMadeByTar` is set to "stream-made-by-tar".
   - `subjectMadeBySrc` is set to "sub-made-by.src".
   - `subjectMadeByTar` is set to "sub-made-by.tar".
   - `serverSrc` is set to "nats://src:spass@localhost:4222".
   - `serverTar` is set to "nats://tar:tpass@localhost:4222".

2. Establish connections to the NATS server from both the source account and the target account:
   - Create a connection object `ncSrc` using `Nats.connect(ExampleUtils.createExampleOptions(serverSrc))`.
   - Create a connection object `ncTar` using `Nats.connect(ExampleUtils.createExampleOptions(serverTar))`.

3. Set up JetStream options:
   - Create JetStreamOptions object `jsoSrc` with default configurations.
   - Create JetStreamOptions object `jsoTar` with the prefix set to "tar.api".

4. Set up JetStreamManagement objects:
   - Create `jsmSrc` object using `ncSrc.jetStreamManagement(jsoSrc)`.
   - Create `jsmTar` object using `ncTar.jetStreamManagement(jsoTar)`.

5. Add streams to both accounts:
   - Add stream from the source account:
     - Create a StreamConfiguration object `scSrc` with the stream name, storage type, and subject.
     - Use `jsmSrc.addStream(scSrc)` to add the stream to the source account.
     - Print stream information using `printStreamInfo()` method.
   - Add stream from the target account:
     - Create a StreamConfiguration object `scTar` with the stream name, storage type, and subject.
     - Use `jsmTar.addStream(scTar)` to add the stream to the target account.
     - Print stream information using `printStreamInfo()` method.

6. Establish JetStream objects for both accounts:
   - Create `jsSrc` object using `ncSrc.jetStream(jsoSrc)`.
   - Create `jsTar` object using `ncTar.jetStream(jsoTar)`.

7. Publish messages from both accounts to both subjects:
   - Publish a message on the source stream from the source account using `jsSrc.publish()`.
   - Publish a message on the target stream from the source account using `jsSrc.publish()`.
   - Publish a message on the source stream from the target account using `jsTar.publish()`.
   - Publish a message on the target stream from the target account using `jsTar.publish()`.

8. Read messages from the streams:
   - Read messages from the source account for the source subject using `readMessages()` method.
   - Read messages from the source account for the target subject using `readMessages()` method.
   - Read messages from the target account for the source subject using `readMessages()` method.
   - Read messages from the target account for the target subject using `readMessages()` method.

9. Finally, catch any exceptions that occur during the execution of the method and print the stack trace.

The `main` method in the `io.nats.examples.jetstream.NatsJsPrefix` class is responsible for executing a series of operations related to JetStream in the NATS messaging system. 

Here's a brief overview of what the method does:

1. It sets up various variables including the prefix, stream names, subject names, and server URLs for source and target accounts.
2. It establishes connections to the NATS messaging server using the provided server URLs.
3. It creates JetStream options for both the source and target accounts.
4. It creates JetStreamManagement instances for both the source and target accounts to manage stream operations.
5. It adds streams to both the source and target accounts using the JetStreamManagement instances.
6. It establishes JetStream connections for both the source and target accounts.
7. It publishes messages from both accounts to both source and target subjects.
8. It reads messages from the source and target accounts for both the source and target subjects.
9. It handles any exceptions that may occur during the execution of the method.

Overall, this method demonstrates the usage of JetStream in NATS, including stream creation, message publishing, and message reading operations.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPrefix_main.png)

### private static void readMessages(Connection nc, JetStream js, String subject) throws InterruptedException, IOException, JetStreamApiException, TimeoutException 
```java
private static void readMessages(Connection nc, JetStream js, String subject) throws InterruptedException, IOException, JetStreamApiException, TimeoutException {
    JetStreamSubscription sub = js.subscribe(subject);
    nc.flush(Duration.ofSeconds(1));
    Message msg = sub.nextMessage(Duration.ofSeconds(1));
    while (msg != null && msg.isJetStream()) {
        System.out.println("    NatsMessage |" + msg.getSubject() + "|" + new String(msg.getData()));
        msg.ack();
        msg = sub.nextMessage(Duration.ofSeconds(1));
    }
}
```
The `readMessages` method is defined in the `NatsJsPrefix` class in the `io.nats.examples.jetstream` package. This method takes a `Connection` object `nc`, a `JetStream` object `js`, and a `String` parameter `subject` as input.

Here is a step-by-step description of what the `readMessages` method does based on its code:

1. It starts by subscribing to the specified `subject` using the `js.subscribe(subject)` method and assigns the resulting `JetStreamSubscription` object to the `sub` variable.

2. It then flushes the `Connection` by calling `nc.flush(Duration.ofSeconds(1))`. This ensures that any pending messages are sent to the NATS server.

3. It waits for the next message to be received on the subscription `sub` by calling `sub.nextMessage(Duration.ofSeconds(1))` and assigns the resulting `Message` object to the `msg` variable.

4. It enters a `while` loop that executes as long as `msg` is not null and is a JetStream message (as determined by `msg.isJetStream()` check).

5. Inside the loop, it prints the message details using `System.out.println()`. It displays the subject of the message and the content of the message data by calling `msg.getSubject()` and `new String(msg.getData())`, respectively.

6. It acknowledges the message using the `msg.ack()` method. This informs the NATS server that the message has been successfully processed.

7. It then proceeds to the next message by calling `sub.nextMessage(Duration.ofSeconds(1))` and assigns the new `Message` object to `msg`.

8. The loop continues until either `msg` becomes null or the message received is not a JetStream message.

That's a step-by-step description of what the `readMessages` method is doing based on its code.

The `readMessages` method in class `io.nats.examples.jetstream.NatsJsPrefix` is used to read messages from a JetStream subscription. 

Here is a breakdown of what the method does:

1. It takes four parameters: `Connection nc`, `JetStream js`, `String subject`.
2. It creates a JetStream subscription using the `js.subscribe(subject)` method and assigns it to the `sub` variable.
3. It flushes the connection using the `nc.flush(Duration.ofSeconds(1))` method to ensure any pending messages are processed.
4. It retrieves the next message from the subscription using `sub.nextMessage(Duration.ofSeconds(1))` and assigns it to the `msg` variable.
5. It enters a while loop that checks if the `msg` is not null and if it is a JetStream message.
6. Inside the loop, it prints the subject and data of the message using `System.out.println("    NatsMessage |" + msg.getSubject() + "|" + new String(msg.getData()))`.
7. It acknowledges the message using `msg.ack()`.
8. It retrieves the next message from the subscription using `sub.nextMessage(Duration.ofSeconds(1))` and updates the `msg` variable.
9. The loop continues until there are no more JetStream messages or the loop is interrupted.
10. The method does not return any value.

Overall, this method is responsible for reading and processing messages from a JetStream subscription using the NATS messaging system.

![sequence diagram](./images/io_nats_examples_jetstream_NatsJsPrefix_readMessages.png)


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

The `stdDev` method calculates the standard deviation of a collection of samples. It first calculates the average rate of the samples by calling the `avgRate` method. Then, it iterates over each sample, subtracts the average rate from the sample rate, square