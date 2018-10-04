| [⏮SB Prev]() | [SB Next⏭](https://github.com/MsaasAPI/API/wiki/Get-Started-with-Skeleton-Project) |
| --- | --- |


📑This list is NOT intended to be exhaustive.📑
# CONTENTS
+ [Non SB-specific Issues](https://github.com/MsaasAPI/API/wiki/Java-VS-Code-Case-API-Troubleshooting)
+ [Multi-Threading Null Pointer Exception](#multi-threading-null-pointer-exception)  
+ [Next Step](#next-step) *<sup>optional</sup>*


# SERVICE-BUS-SPECIFIC ISSUES
### MULTI-THREADING NULL POINTER EXCEPTION
+ Symptom: In spite of not applying multi-threading, the following error occurs when a Service Bus message is received from the queue/subscription.
    ```
    ERROR [pool-1-thread-2] (MessageAndSessionPump.java196) - onMessage with message containing sequence number 'xxxx' 
    threw exception java.lang.NullPointerException
        at java.base/java.util.concurrent.CompletableFuture$UniCompose.tryFire(CompletableFuture.java:1072)
        at java.base/java.util.concurrent.CompletableFuture$Completion.exec(CompletableFuture.java:479)
        at java.base/java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:290)
        at java.base/java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1603)
        at java.base/java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:177)
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/052.png)
+ Analysis: For Azure Service Bus package version 1.2.8 or later, [registerMessageHandler is deprecated](https://github.com/Azure/azure-service-bus-java/compare/1.2.7...master).
    ```
    [Java] The method registerMessageHandler(IMessageHandler, MessageHandlerOptions) 
    from the type IMessageAndSessionPump is deprecated
    ```
+ Suggestions
    + If registerMessageHandler is used, use 1.2.7 only.
    ```
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-servicebus</artifactId>
    <version>1.2.7</version>
    ```
    + On the other hand, when using 1.2.6 or earlier versions, the following warning will occur, which will need further configuration work:
    ```
    SLF4J: No SLF4J providers were found.
    SLF4J: Defaulting to no-operation (NOP) logger implementation
    SLF4J: See http://www.slf4j.org/codes.html#noProviders for further details.
    SLF4J: Class path contains SLF4J bindings targeting slf4j-api versions prior to 1.8.
    SLF4J: Ignoring binding found at [jar:file:/C:/Users/v-juili/.m2/repository/org/slf4j/slf4j-log4j12/1.7.25/slf4j-log4j12-1.7.25.jar!/org/slf4j/impl/StaticLoggerBinder.class]
    SLF4J: See http://www.slf4j.org/codes.html#ignoredBindings for an explanation.
    ```


# NEXT STEP
1. *<sup>optional</sup>* In case interested, [Start Java Project from Scratch](https://github.com/MsaasAPI/API/wiki/Get-Started-with-Skeleton-Project) might be useful for the reader to start a brand new Java project in VS Code.