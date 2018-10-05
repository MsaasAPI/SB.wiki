# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Install Demo01](#install-demo01)
+ [Demo01 Anatomy](#demo01-anatomy)
    + [Program.java](#programjava)
    + [pom.xml](#pomxml) 


# PREREQUISITE
+ Complete [Get Started with VS Code for Java](https://github.com/MsaasAPI/API/wiki/Get-Started-with-VS-Code-for-Java).


# INSTALL DEMO01
1. Download the [project source code](https://github.com/MsaasAPI/SB/tree/master/Java/Demo01) by [partially downloading the repository](https://github.com/MsaasAPI/API/wiki/Download-Certain-Project-from-Git-Repository) <sup>*advisable*</sup> or by downloading the entire [SB repository](https://github.com/MsaasAPI/SB) <sup>*not advisable*</sup>.

2. Unzip/Extract the folder.

3. Open VS Code. Then open the project folder by either a. clicking Open Folder button, b. hotkey **Ctrl K** + **Ctrl O**, or c. **File** > **Open Folder…**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/008.png)
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/009.png)

4. Select target folder (extracted zip file folder) on [*File Explorer*](https://en.wikipedia.org/wiki/File_Explorer), and click **Select Folder** button.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/010.png)

5. Build project - Open *Command Palette* by either a. hotkey **F1**, b. hotkey **Ctrl** + **Shift P**, or c. **View** > **Command Palette…**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/017.png)

6. The following popup palette will appear at top center of VS Code window.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/018.png)

7. Type the following command, and press **Enter** key.
    ```
    Tasks: Run Build Task
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/026.png)

8. Then type the following command, and press **Enter** key.  
    ```
    Compile
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/027.png)

9. Then type the following command, and press **Enter** key.  
    ```
    Continue without scanning the task output
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/028.png)

10. On the pop-up *Integrated Terminal*, verify the build is successful.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/029.png)

11. Press **F5** key to launch the debugger. During the first-time launch, select **Java** for the following pop-up query if prompted.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/030.png)

12. If *log4j* verbose option is activated, hundreds of message lines may appear on console. Verify there is no error.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/068.png)

13. Click [*Explorer*](https://code.visualstudio.com/docs/getstarted/userinterface#_explorer) icon on activity bar.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/007.png)

14. Click **Logs** folder (This folder shall be automatically created during the project initial run).
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/069.png)

15. Click the first ever log file created under **Logs** folder, and log file will be opened on the right.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/070.png)

16. The log generally contains at least one of the following:
    + Case number of a new case just created.
    + Case JSON of the case just created.
    + HTTP Status Code (200, 201, 204, etc).

17. If no error is found in log file and on the console, we are ready to take deep look at the source code.

# DEMO01 ANATOMY
1. This project is architected in such a way that all Java codes are condensed in one single file **Project.java**, at the expense of poor object-oriented design. Only two files warrants our attention:
    + *Program.java*: Java codes.
    + *pom.xml*: dependencies.

#### Program.java
2. On *Explorer*, navigate to **src** > **main** > **java** > **com** > **contoso** > **The Project Name** > **Program.java**. **Program.java** will open on the right.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/071.png)

3. In this application, the basic flow is:
    + Get access token (Bearer Token).
    ```
    GetRequestToken()
    ```
    + Compile header and payload (if any).
    ```
    SetPayloads()
    AddMetaDataToHttpRequest()
    ```
    + Make HTTP request (GET, POST, or PATCH).
    ```
    Run()
    MakeRequest()
    ```
    + Log returns.

4. In *Get access token* stage, the [*ADAL for Java*](https://github.com/AzureAD/azure-activedirectory-library-for-java) library is leveraged. The steps are as follow:
    + Retrieve SSL certificate from keystore configured in [Set up SSL Keystore](https://github.com/MsaasAPI/API/wiki/Set-up-SSL-Keystore-for-Java-Case-API-Application).
    + Extract private key and compile JWT to instantiate authContext.
    + Make POST request for token.
    + Receive and store access token.

5. In *Compile header and payload* stage, the steps are as follow:
    + In *SetPayloads()*, pre-drafted attributes are added to _payloads cache for later use.
    + In *AddMetaDataToHttpRequest()*, header(s) and payload(s) are added to *request* instance.

6. In *Make HTTP request* stage, the steps are as follow:
    + In *Run()*, it serves as a wrapper/facade for MakeRequest() by configuring/converting argument to proper values to MakeRequest(). At the end, it also log results.
    + In *MakeRequest()*, it invokes *AddMetaDataToHttpRequest()* configure header/payload, execute request, and cache transactions for later use.
    + Note that logging and caching is different in that the former persists returned payload into file system, while the latter persists some important values in memory for immediate later use during the same session.
    + It is worth-noting that, besides individual scenario runs, there is also a Demo() run, which has this flow
        + Invokes *Run()*.
        ```
        Run(Api.DEMO, "");
        ```
        + Which in turn invokes *Demo()*.
        ```
        Demo();
        ```
        + In *Demo()*, the following methods are invoked to simulate a common scenario which any partner would use:
        ```
        Scenario100_1a_CreateCase()
        Scenario100_2a_GetNewCase()
        Scenario100_2a_GetPartnerCaseReferenceIdGuidFromNewCase()
        Scenario100_2a_GetDefaultCustomerFromNewCase()
        Scenario100_2a_GetDefaultCustomerIdGuidFromDefaultCustomer()
        Scenario100_2a_GetContactIdGuidByKeywordFromDefaultCustomer()
        Scenario110_AssignReassignPartnerCaseReferencesAgent()
        Scenario115_ChangePartnerCaseReferencesPartnerCaseState()
        Scenario120_CreateNote()
        Scenario145_UpdateContact()
        Scenario190_CloseCase()
        ```

#### pom.xml
7. On *Explorer*, click **pom.xml**, which will then open on the right.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/072.png)

8. It contains the following dependencies:
    + [junit](http://www.java2s.com/Open-Source/Maven_Repository/JUnit/junit/).
    + [ADAL for Java](https://maven-repository.com/artifact/com.microsoft.azure/adal4j/1.0.0).
    + [slf for Java](https://mvnrepository.com/artifact/org.slf4j/slf4j-log4j12).
    + [Apache Http Client](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpclient).
    + [JSON in Java](https://mvnrepository.com/artifact/org.json/json).
