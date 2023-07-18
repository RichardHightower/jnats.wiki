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

