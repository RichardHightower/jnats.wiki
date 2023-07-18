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

