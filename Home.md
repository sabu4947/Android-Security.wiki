**SABARISH V.S**
**CB.SC.P2CYS23001**


**Android Studio Installation**

Step1- Open google chrome and find the link to install Android Studio

![1](https://github.com/sabu4947/Android-Security/assets/54542719/33b39892-16e9-4961-b7af-25f699d24afa)

Step2- Android Studio is being installed, since i am using windows as host OS, download the windows.exe file.

![2](https://github.com/sabu4947/Android-Security/assets/54542719/128b736d-499a-49ea-982c-2446d0f52d7a)

Step3- Run the application

![3](https://github.com/sabu4947/Android-Security/assets/54542719/23c42121-9aa5-4998-aa27-2e51d51f4fce)

Step4- The installation process has started.

![4](https://github.com/sabu4947/Android-Security/assets/54542719/d8f5a009-5e9a-484b-9055-67384386504f)

Step5-Once the installation is complete, The Android Studio homepage will be displayed.

![5](https://github.com/sabu4947/Android-Security/assets/54542719/b6e39680-a128-4971-9793-41270b6b9b2c)

Step6- Choose Empty activity as mentioned in the lecture.

![6](https://github.com/sabu4947/Android-Security/assets/54542719/533bd421-13e6-4aa8-b6c1-cdf6c463b99e)

Step 7-After renaming my filename as MyApp01 and we chose android version as nougat 7.0 and it is advised not to switch to lower versions as there will be compatibility issues.

![7](https://github.com/sabu4947/Android-Security/assets/54542719/03fe09b1-82fa-4cb7-baae-909c95172a2a)

Step8- The gradle files which are required to execute this project is being downloaded.

![8](https://github.com/sabu4947/Android-Security/assets/54542719/bc328481-f1bc-4ef6-9914-65218c45dce3)

Step9- We can open Device manager by selecting it's icon and check the emulators present. By clicking Add device, we can create a new android emulator.

![9](https://github.com/sabu4947/Android-Security/assets/54542719/9ac5d1ad-d638-483a-8f1f-b0511fb3872d)

Step10- After clicking create device, We can create by choosing "create virtual device" instead of choosing connect remote device.

![10](https://github.com/sabu4947/Android-Security/assets/54542719/f9f612be-823c-478a-9210-21d8df88550a)

Step11- We can create a new hardware profile instead of existing device and modify the screen size also.

![11](https://github.com/sabu4947/Android-Security/assets/54542719/89d1c589-074c-4097-ad41-5ea6ae7c413d)

Step12- While choosing the emulator, make sure it has play store otion as we might be needed to download few applications.

![12](https://github.com/sabu4947/Android-Security/assets/54542719/f8883d70-9714-4024-9314-3672e88a9142)

Step13- We have to choose the android version and download it accordingly.

![13](https://github.com/sabu4947/Android-Security/assets/54542719/0d6aaa1d-9f73-46b6-aa69-29ba453b28dd)

Step14- Here, i am installing "R" version of android since it is a stable version having Android 11, so higher the version, better will be the security.

![14](https://github.com/sabu4947/Android-Security/assets/54542719/26d59c9d-4361-4639-87eb-013188ff60f8)

Step15- The installation has completed, click finish

![15](https://github.com/sabu4947/Android-Security/assets/54542719/42bebdca-527c-47ec-88c3-ddc371bbd45d)

Step16- Once we have completed the setup of AVD, click finish

![16](https://github.com/sabu4947/Android-Security/assets/54542719/aa29d87a-5d06-4e0e-9fd9-08c71e8fe708)

Step17- Here, we have named the AVD as demo_avd with android version 11

![17](https://github.com/sabu4947/Android-Security/assets/54542719/16fff561-4045-4411-b4ee-bcd8972e7c97)

Step18- The Emulator has been launched successfully

![18](https://github.com/sabu4947/Android-Security/assets/54542719/72434b95-6f1e-4de2-9515-b1a6aa5d847a)

Step19- The gradle has been built successfully

![19](https://github.com/sabu4947/Android-Security/assets/54542719/12ed81ed-de59-4334-8d62-d9efef802a64)

Step20- Exploring created application-We click on the run application button, to launch the created application in the Avd.

![20](https://github.com/sabu4947/Android-Security/assets/54542719/100b1f92-ddc4-4a08-a364-8c3a98f1d721)

Step21- On clicking on the Email icon, we note that a Snackbar message is shown in the application.

![21](https://github.com/sabu4947/Android-Security/assets/54542719/03e29e12-28ad-4f32-b353-fe04a25aecae)

Basic ADB commands

adb devices

![image](https://github.com/sabu4947/Android-Security/assets/54542719/312c7296-2135-46fa-a0f7-bf40480fbce3)

 adb-s emulator-5554 shell

![image](https://github.com/sabu4947/Android-Security/assets/54542719/d616bf6a-4c84-4ed1-bc87-029f2bebb2b7)

Basic commands-

![image](https://github.com/sabu4947/Android-Security/assets/54542719/6a027524-dd1c-4298-bdb2-c962caef92ab)

pm list packages

![image](https://github.com/sabu4947/Android-Security/assets/54542719/d5562612-0dc3-43d4-afaa-39a76333a646)

pm list packages | grep youtube

![image](https://github.com/sabu4947/Android-Security/assets/54542719/ec307b56-c5f8-4944-ae69-52b2e7843e02)

pm list packages has various options to configure the output.-3 option is used to filter and display only show third party packages.-s option is used to filter and display only system packages

pm list packages -3

![image](https://github.com/sabu4947/Android-Security/assets/54542719/db6eeaa4-fefd-4bbf-95e7-e2700c577e08)

To check the Process ID (PID) of the currently running applications, we use the ps-A command.

ps -A | grep youtube

![image](https://github.com/sabu4947/Android-Security/assets/54542719/8fb88870-87b3-4c80-90f2-21b369963bcd)

pm path is used to get the path of the installed APK file.

pm  path com.google.android.youtube

![image](https://github.com/sabu4947/Android-Security/assets/54542719/0eb162fa-2ae4-4ffe-8ac9-78efa9fee2aa)

adb pull /product/app/YouTube/YouTube.apk

![image](https://github.com/sabu4947/Android-Security/assets/54542719/50713b5a-4af8-4c6d-b0a1-fe9b4a1fe4f5)

dir

![image](https://github.com/sabu4947/Android-Security/assets/54542719/95b2a259-cace-46ce-825d-c7d2b5dadf79)

echo "This is some file" > somefile.txt

adb push somefile.txt /sdcard/

![image](https://github.com/sabu4947/Android-Security/assets/54542719/e6f4b777-b41c-4bd0-a2fb-922b6ba9ec90)

somefile got txt.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/b6555192-1511-4c79-ac3f-13d21151af19)

**Basic Components**

# Activities
Activities are the entry points for user interactions with an app. Each activity represents a single screen with a user interface. Activities work together to form a cohesive user experience but operate independently.

## Services
Services are components that perform long-running operations in the background. They don't have a user interface but can run in the background even when the user isn't interacting with the app.

### Broadcast Receivers
Broadcast receivers respond to broadcast messages from other applications or from the system. These messages are often referred to as events or intents.

# Content Providers
Content providers manage access to a structured set of data. They encapsulate data and provide mechanisms for defining data security. Content providers are the standard interface that connects data in one process with code running in another process.

**Additional Components**

# Fragments
Fragments are modular sections of an activity. They have their own lifecycle and can be added or removed while the activity is running. Fragments make it easier to build dynamic and flexible UI designs on large screens.

## Views
Views are the basic building blocks of user interface components in Android. A view occupies a rectangular area on the screen and is responsible for drawing and event handling.

### Layouts
Layouts are container views that hold other views (widgets) and define their position on the screen. Android provides several types of layouts like Linear Layout, Relative Layout, and Constraint Layout.


# Manifest
Essential for any Android application. It provides essential information about the app to the Android system, which the system must have before it can run any of the app's code.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/615be882-0ebe-4ed4-9b9b-0355437ce738)

**Permissions on Android**

App permissions help support user privacy by protecting access to the following:

Restricted data, such as system state and users' contact information.
Restricted actions, such as connecting to a paired device and recording audio.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/174c6e34-a9f0-49f3-a0cd-bd2f069e4151)

Types of Permissions

**Normal Permissions**

These permissions protect less sensitive data or resources. They are automatically granted by the system upon app installation.
Examples:
Accessing the internet: android.permission.INTERNET
Setting an alarm: com.android.alarm.permission.SET_ALARM

**Dangerous Permissions (Runtime Permission)**
These permissions protect sensitive user data and critical device functions. Users must explicitly grant these permissions.

Therefore, you need to request runtime permissions in your app before you can access the restricted data or perform restricted actions.

Examples:

Accessing the user's location: android.permission.ACCESS_FINE_LOCATION
Reading contacts: android.permission.READ_CONTACTS
Accessing the camera: android.permission.CAMERA

Characteristics: Require explicit user consent at runtime. If an app needs a dangerous permission, it must include a corresponding <uses-permission> element in the app's manifest file and request the permission at runtime.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/edd18384-783c-4c5e-9c17-223aaf46c035)

**Broadcast Receiver**
Broadcast in Android is the system-wide events that can occur when the device starts, when a message is received on the device, when incoming calls are received, or when a device goes to airplane mode, etc.

Broadcast Receivers are used to respond to these system-wide events. Broadcast Receivers allow us to register for the system and application events, and when that event happens, the registered receivers get notified.

There are mainly two types of Broadcast Receivers:

Static Broadcast Receivers: These types of receivers are declared in the manifest file and work even if the app is closed.

Dynamic Broadcast Receivers: These types of receivers work only if the app is active or minimized.

**Intents in Android**

Intents are messaging objects used to request an action from another app component. They are a fundamental aspect of Android development, allowing for communication between different components of an application or between different applications.

**Implicit Intent**

Definition: An implicit intent does not specify the component to receive the intent. Instead, it declares a general action to perform, which allows a component from another app to handle it.

Usage: The Android OS determines which component(s) can handle the intent based on the action specified and any data associated with it.
Example: If you want to open a webpage, you create an intent with the action Intent.ACTION_VIEW and the URL. The OS will then decide which activity (e.g., a web browser) can handle this intent.

Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.example.com"));
startActivity(intent);

**Explicit Intent**

Definition: An explicit intent specifies the exact component (activity, service, or broadcast receiver) to handle the intent. This is done by providing the component's class name.

Usage: It is used within the same application when you know the exact activity or service that should respond to the intent.

Example: Starting an activity within the same app by explicitly mentioning its class.

Intent intent = new Intent(this, TargetActivity.class);
startActivity(intent);

**Intent Filters**

Definition: An intent filter is an expression in an app's manifest file that specifies the types of intents the component can respond to.

Usage: By declaring intent filters, an application can specify the intents it can handle. This is used for components like BroadcastReceivers and activities that are intended to be launchable by certain types of intents.

Example: An activity declared as a launcher activity (the main entry point of the application).

<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

**Shared Preferences**

Definition: Shared Preferences is a mechanism for storing and retrieving small amounts of primitive data in the form of key-value pairs.

Storage: The data is stored in an XML file in the application's private directory.

Use Cases: It is typically used to store simple data such as user preferences, settings, and configuration values.

Security: Shared Preferences is not suitable for storing sensitive information because it can be easily accessed by rooted devices or by users with physical access to the device.

**Reverse Engineering of Android App**

# APK Tool

![image](https://github.com/sabu4947/Android-Security/assets/54542719/b39f4222-cddc-47fb-bf10-566d10b34e19)

Decomiplation: Trying to reach to Source Code From Executable File. Here .dex means Dalvik Executable Code Format

apktool d .\app-debug.apk -o test

![image](https://github.com/sabu4947/Android-Security/assets/54542719/a2b5087f-1709-4e97-b399-534829e995c4)

We observe that the testsample directory does not contain the classes.dex and resources.arsc files previously present in the ZIP file. We observe that there is a apktool.yml file created in the directory. We also observe that there is another AndroidManifest.xml in a new directory called original. We also observe that there is a new directory called smali which was decompiled from the classes.dex file present in the original APK ZIP archive.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/730b5632-a709-462b-845b-36409f5b4061)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/3c762347-4e6c-4a70-a885-f45a060abff1)


**Jadx tool**

jadx is a Dex to Java decompiler. It is a command line and GUI tools for producing Java source code from Android Dex and Apk files

![image](https://github.com/sabu4947/Android-Security/assets/54542719/f29b3812-f896-4249-810d-502243988f3b)

decompiled JAVA source code is in the JADX window.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/cb6aa3e6-deaf-460d-93ff-8f96eb63ba30)

**We install the APK to the emulator by typing the below command**

adb install diva-beta.apk

**1. Insecure Logging**

We type adb logcat in the terminal window.

adb logcat | grep-i "credit card"
We click on the Insecure Logging button. We type a number in the EditText field and click on the Check Out button. We observe that An error occurred toast message is shown, and that the logcat has logged the input that was entered.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/b5327504-ee39-49a9-9c3f-2b1841fe4182)

We open JADX and open the diva-beta.apk file. We observe the decompiled source code and open the LogActivity in the JADX


![image](https://github.com/sabu4947/Android-Security/assets/54542719/2a251065-1eca-4358-8a0a-230be360c294)

**2. Hardcoding Issues- Part 1**

We observe the decompiled source code and open the HardcodeActivity in the JADX.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/6932c9a8-8241-4345-aa5f-1e46defb17cb)

We type the hardcoded vendor key in the EditText field.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/d9bf7c99-c9b2-4358-afa7-7269e1029b99)

**3. Insecure Data Storage- Part 1**

We explore the application by entering username and password in the EditText field

![image](https://github.com/sabu4947/Android-Security/assets/54542719/c39d1099-563d-4286-8512-d773895f6355)

Inside the /data/data/jakhar.aseem.diva directory, we notice the databases and shared_prefs directory.

We type cat shared_prefs/jakhar.aseem.diva_preferences.xml to see the username and password thatwere saved by the application.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/01db284a-4dbd-43aa-a311-35ab55647a08)

We observe the decompiled source code and open the InsecureDataStorage1Activity in the JADX.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/26174662-1a7a-499f-b013-b63a6eb9e9c2)

**4. Insecure Data Storage- Part 2**

We explore the application by entering username and password in the EditText field.

We use adb shell to explore the file system used by the application.

Inside the /data/data/jakhar.aseem.diva directory, we notice the databases and shared_prefs directory.

We observe that there is a new file inside the databases directory

![image](https://github.com/sabu4947/Android-Security/assets/54542719/8c45892b-9ecd-447d-b27a-8949c6256a4a)

We open the ids2 database using the sqlite3 program, and enter select * from myuser; to view the saved username and password

![image](https://github.com/sabu4947/Android-Security/assets/54542719/da3a4ba0-8509-4416-a728-c93073986981)

We observe the decompiled source code and open the InsecureDataStorage2Activity in the JADX

![image](https://github.com/sabu4947/Android-Security/assets/54542719/1a23e21b-5f63-499e-b087-70952aca31cd)

**5. Insecure Data Storage- Part 3**

We explore the application by entering username and password in the EditText field.

We use adb shell to explore the file system used by the application.

Inside the /data/data/jakhar.aseem.diva directory, we observe that there is a new file with the name uinfo-1455578291tmp. We display the contents of the file using the cat uinfo-1455578291tmp command.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/4775c66a-79b0-451d-8403-de0c9d897313)


We observe the decompiled source code and open the InsecureDataStorage3Activity in the JADX

![image](https://github.com/sabu4947/Android-Security/assets/54542719/5172472a-240b-4eff-91cb-9e1adcf2e48f)

**7. Input Validation Issues- Part 1**

We explore the application by entering values in the search EditText field

![image](https://github.com/sabu4947/Android-Security/assets/54542719/b02f1c93-7755-43af-a597-ba83cff96c38)

We observe the decompiled source code in the JADX.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/046645bb-37ef-4228-9de1-caa2bc2cbec1)

We understand that for this Task an activity called SQLInjectionActivity is used.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/e24c8f14-006d-42f7-ab1a-380732dea964)

We enter 1' OR 1=1-- so that the above SQL query becomes

SELECT * FROM sqliuser WHERE user ='1' OR 1=1--' 

The WHERE clause condition gets evaluated to FALSE or TRUE which is equivalent to TRUE, hence all the records in the database are displayed in the Toast message.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/15b9bad1-e6b9-437e-9e9b-8ea06669e056)

We enter a sensitive path like file:///data/data/jakhar.aseem.diva/shared_prefs/jakhar.aseem.diva_preferences.xml

which only the application has access to and normal user of the device does not have access to. We observe that the file contents are displayed in the WebView.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/c1d17fe5-87dc-4ca1-bff1-2e8953dfdf9a)

We observe the decompiled source code and open the InputValidation2URISchemeActivity in the JADX.

We observe that the user input value in the EditText field is used directly to load in the WebView without any sanitization or validation.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/13ca2310-9d70-40f6-9770-bb5446e57c09)

**.ACCESS CONTROL ISSUES - PART 1**

We explore the application by entering values in the search EditText field

![image](https://github.com/sabu4947/Android-Security/assets/54542719/8bcb0dda-ddab-4485-95af-fdbced622fbd)

by pressing view API CREDENTIALS

![image](https://github.com/sabu4947/Android-Security/assets/54542719/3a878abd-3ce5-4460-b82c-0357bc8c9929)

Our aim is without any userinteraction we need acces that API CREDENTIALS

When we open the adb logcat and click on the button, we can find the activity name. Command

logcat | grep -i “APICredActivity”

![image](https://github.com/sabu4947/Android-Security/assets/54542719/4ebaf55f-9ba4-4aff-98df-38fd5be3b506)

we run the following command:

adb shell am start –n jakhar.aseem.diva/.APICredsActivity

and confirm that when we run the following command with the device on the screen with the button.And it automatically shows the screen with the credentials without restrictions, like we had pressed the button.

**Access Control Issues – Part 3**

![image](https://github.com/sabu4947/Android-Security/assets/54542719/258687eb-27c5-47db-86c2-882b6f700f7b)

Let’s Create a PIN and Access the Private Notes via the Generated PIN.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/e8ca0c98-c9ba-4e55-9511-e382cea46e07)

Our Goal is to access the Private Notes without interacting with the application.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/e9599a9e-0510-43be-8e77-076abc377e1d)

2 Files has been logged while creating PIN and Viewing the Private Notes. Analyze the Source code in the JADX.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/69839636-c5ff-4499-a04f-10db3e1fcbdd)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/a63810b7-b5c1-4520-8c6c-7672c7f60849)

**AccessControl3Activity**
In our AccessControl3Activity, we store our PIN using a SharedPreferences object. This PIN is used for authentication.

When the correct PIN is entered, it launches the AccessControl3NotesActivity activity. This activity validates the entered PIN before showing the notes via a query to NotesProvider.CONTENT_URI.

The NotesProvider is a content provider that dumps all of the notes.

To dump the content provided by NotesProvider, you can use the following command in your terminal:

# adb shell content query --uri content://jakhar.aseem.diva.provider.notesprovider/notes/

**Android Keystore and Key Signing**

The Android Keystore and key signing are essential components in ensuring the security and integrity of Android applications. The Android Keystore System allows developers to securely store cryptographic keys in a way that makes them less susceptible to extraction and misuse.

**Common Operations**

# Generating Keys

You can generate asymmetric (RSA, EC) and symmetric (AES) keys.

## Using Keys

Keys can be used for various operations like encryption, decryption, signing, and verification.

### Storing and Retrieving Keys

Once generated, keys can be stored and later retrieved for cryptographic operations.

Key Generation:

keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

![image](https://github.com/sabu4947/Android-Security/assets/54542719/3582f9e7-c67c-4c0c-b65d-572e281e290a)

**Key Signing**

Key signing is a crucial process in Android development that ensures the authenticity and integrity of an APK file. Each APK must be signed with a certificate before it can be installed on a device.

**Key Components**

**Signing Keys**: The private key used to sign the APK, which must be kept secure.

**Certificates**: The public key certificate corresponding to the signing key, embedded in the APK, allows users to verify the source of the application.

**Tools Used**

**Jarsigner**

Used to sign Java ARchive (JAR) files, including APKs.
Signs the APK file using the private key from the keystore.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/cca1d38c-a125-405c-a0df-bc2d4c7f4537)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/8a70db49-a3c9-4da4-bfdc-adb7a58b661b)

**APK Signature Scheme v2 and v3**

Enhances security by providing stronger guarantees that the APK hasn't been tampered with.
The newer Android versions (7.0 and above) use APK Signature Scheme v2 or v3, which offers additional protections compared to the original JAR signing.

**Verifying a Signed JAR/APK File**

To verify that a JAR or APK file has been correctly signed and has not been tampered with, use:

jarsigner -verify -verbose -certs my-application.apk

Lecture 11 MobSF Tool

Installing Mobsf Tool in Kali Linux VM

git clone https://github.com/MobSF/Mobile-Security-Framework-MobSF.git

![image](https://github.com/sabu4947/Android-Security/assets/54542719/78770d7c-f30e-478a-b7c1-6b8a3178ea53)

Setting Up MobSF Tool

![image](https://github.com/sabu4947/Android-Security/assets/54542719/8e05ac96-4d7c-42e6-8242-4ee539ac15c1)

`./setup.sh`  

Then run to install all the dependencies

![image](https://github.com/sabu4947/Android-Security/assets/54542719/59b841c2-6edf-48b7-9145-61e01b5bbd67)

irst get into the virtual enviroment using the command

. ./venv/bin/activate

![image](https://github.com/sabu4947/Android-Security/assets/54542719/ac42b7d5-baac-4755-a438-292f15aba66f)

The installation is succesful use the command

bash ./run.sh

To run mobsf tool

![image](https://github.com/sabu4947/Android-Security/assets/54542719/50df0b84-b6b9-480d-a1ce-98991f416545)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/4cdb1bcd-c5d4-4a3b-b098-3315624aa6f5)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/6c6d979f-148b-4ae0-9bcc-f3021fd6b882)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/7a625540-0727-44c8-8c3a-69878afafc00)

Static Analysis:

Code Analysis: Scans the application's code for security vulnerabilities, including insecure API usage, hardcoded secrets, and configuration issues.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/32f3ac89-cd0c-47bd-8fe6-1b2df816b5df)

list of Activities

![image](https://github.com/sabu4947/Android-Security/assets/54542719/f6a10866-9fa1-4288-bc31-1e01df059c96)

Recent Scans

![image](https://github.com/sabu4947/Android-Security/assets/54542719/4e040c5f-4d8c-4e70-91ba-6a70a053dd74)

Application Permissions

![image](https://github.com/sabu4947/Android-Security/assets/54542719/78f547f2-e549-4a9c-8cd9-0b8e6842f5b4)

Binary Analysis: Decompiles and disassembles the application binary to identify potential security issues in the compiled code.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/7b4a8bc2-e051-402a-80aa-7d4f4ad729d3)

Manifest Analysis (Android): Analyzes the Android manifest file for permissions, activities, services, and other components to identify potential security misconfigurations.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/6dd5a5dc-692e-4505-8f81-30ca080f7147)

Overall Analysis:

![image](https://github.com/sabu4947/Android-Security/assets/54542719/77673ffb-264e-4f21-8048-9cc6a961cc7b)

**Frida Tool**

Frida is a dynamic instrumentation toolkit designed for developers, reverse engineers, and security researchers. It allows you to inject scripts into running processes to inspect and modify their behavior on the fly.

**Use Cases**

Security Testing: Inspect and modify the behavior of applications to find vulnerabilities and test security mechanisms.

Reverse Engineering: Understand how applications work internally by examining and modifying their runtime behavior.

Debugging: Debug applications by injecting scripts to track down bugs and performance issues.

Bypassing Restrictions: Modify app behavior to bypass certain restrictions or implement additional features.

**How Frida Works**
Frida uses an injector to load a shared library into the target process. This library provides a JavaScript runtime environment where user scripts are executed. The scripts can hook into various functions, manipulate memory, and interact with the app in real-time.

Frida is powerful for:

**Dynamic Instrumentation**: Injecting scripts into running processes.

**Function Hooking**: Hooking into functions to intercept and modify their behavior.

**Memory Manipulation**: Allowing manipulation of memory in real-time.

**Interprocess Communication**: Enabling communication between scripts and target processes.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/a652d8a1-73d9-49f1-ab1c-365e5ac76dc8)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/0179b322-8a8d-4129-8051-fa80d1ccd47f)

**With Burp Suite:**

![image](https://github.com/sabu4947/Android-Security/assets/54542719/7a393061-6868-49f5-b651-f31d1a612e59)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/807a980c-d0ea-434b-9e26-15b616b17923)

**Search for CA Certificate**

![image](https://github.com/sabu4947/Android-Security/assets/54542719/82ab914b-109b-42e7-a315-9cc71b098d78)

**Burp Suite for android:**

**Configuring an Android Device to Work with Burp Suite**

**Step 1: Configure a Dedicated Proxy Listener in Burp**

To enable Burp to intercept the HTTP traffic generated by the Android device, we need to configure a proxy listener and bind it to an open port.

In Burp, open the Settings dialog.

Go to Tools > Proxy.

Under Proxy Listeners, click Add.

On the Binding tab, set "Bind to port" to any available port.

Set "Bind to address" to All interfaces.

Click OK and confirm the entries when prompted.

Burp is now ready to receive HTTP traffic on the assigned port and forward it to the target web server.

**Step 2: Configure Your Device to Proxy Traffic Through Burp**

On your Android device, go to the network and internet settings.

Open the network details for the Wi-Fi network that you want to use for testing.
Enter edit mode.

In the advanced settings, choose the option to configure a proxy manually.

Set the Proxy hostname to the IP address of the machine you're using to run Burp.

Set the Proxy port to the port you assigned to the new proxy listener you configured in Burp.

Save your changes and then connect to the Wi-Fi network. Your device's web traffic is now proxied through Burp.

**Step 3: Add Burp's CA Certificate to Your Device's Trust Store**

Each installation of Burp has its own built-in certificate authority (CA). To work with any HTTPS traffic in Burp, we need to add the associated CA certificate to your device's trust store. This enables Burp to impersonate the target web server during the TLS handshake, allowing us to read and modify HTTPS traffic.

In Burp, open the Settings dialog.
Go to Tools > Proxy.

Under Proxy Listeners, click "Import / export CA certificate."

In CA Certificate dialog, select "Export > Certificate in DER format" and click Next.

Enter a filename and location for the certificate, explicitly including the .der file extension.

Click Next. The dialog indicates that the certificate was successfully exported.

Add the certificate to your device's trust store.

**Step 4: Test the Configuration**

In Burp, go to the Proxy > Intercept tab.

Use the button to turn the Intercept feature on.

On your Android device, open the browser.

Browse to any site using HTTPS. If you've completed the configuration successfully, the page should load without any security warnings, and you should see your traffic in Burp on the Proxy > HTTP history tab.

**Lecture 14 Androwarn**

Androwarn is a tool designed to help in the analysis of Android applications by generating analysis reports. It detects potential security issues and vulnerabilities in Android APK files. Here are the steps to use Androwarn for Android malware analysis:

Step 1: Install Dependencies Androwarn requires certain dependencies to be installed. Ensure you have Python installed, and then install the necessary Python packages.

Install Python version 3.7.1

Activate Python Virtual Environemnt

. ./venv/bin/activate

![image](https://github.com/sabu4947/Android-Security/assets/54542719/625f76eb-f0fd-4374-b978-63ade515f090)

Step 2: Download Androwarn Download the Androwarn tool from its official GitHub repository.

 git clone https://github.com/maaaaz/androwarn.git

cd androwarn

Install all required packages from requirement.txt

pip install requirement.txt

![image](https://github.com/sabu4947/Android-Security/assets/54542719/967fcb67-7e28-48d2-a9ee-8438b1155f70)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/06a32bb1-7b22-4743-aaca-9a91531497c2)

Step 3: Manually Install Androguard

![image](https://github.com/sabu4947/Android-Security/assets/54542719/d9c1a8a7-d9f5-4b9d-af24-013d9f08b5af)

**Step 4: Run Androwarn**

 python androwarn.py -i diva-beta.apk -r html -v 3

Execute Androwarn to analyze the APK file. diva-beta.apk with the path to your APK file.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/e295e755-2b54-47ca-972d-99e8fe7ac704)

Step 5: Review the Output

Androwarn will generate a detailed report based on the analysis of the APK file. This report will highlight various aspects such as potential security issues, suspicious behaviors, and other vulnerabilities.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/7102a30f-67e9-4803-bab5-edcf0637624b)

Step 6: Interpret the Results

Examine the report to understand the potential threats and vulnerabilities present in the APK file. The report will categorize findings and provide insights into what the APK might be doing.

**CRYLOGGER**

CRYLOGGER is a tool that checks Android apps for mistakes in how they use cryptography, which is a way to secure data. These mistakes, called crypto misuses, happen when the encryption methods aren't used correctly according to security guidelines.

**Here's how CRYLOGGER works:**

Automatic Detection: CRYLOGGER finds crypto misuses in your Android app automatically.

No Code Analysis Needed: No need for manual code analysis, CRYLOGGER does it for you.

How it Works: It runs your Android app on the official Android Emulator.

Testing Methods: It tests your app either by randomly interacting with it (like a Monkey) or by using the actions you perform on the emulator's interface.

CRYLOGGER runs your app by using Monkey or the user-interface events you send to the emulator.

adb shell monkey -p your.package.name -v 500

![image](https://github.com/sabu4947/Android-Security/assets/54542719/85c57f8e-652a-40f4-84c3-9a846815d808)

It will make logs and specifies the analysis made upon cryptographic functionalities of the application.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/71069808-7f46-492e-8cb7-4d4374b718e0)

**Fuzzing**

“fuzzing” technique to test the security and vulnerabilities of crypto libraries in Android applications.

The tools used for fuzzing in this lecture include

OSS-Fuzz: Continuous Fuzzing Service for Open Source Software

ClusterFuzz: Scalable Fuzzing Infrastructure

FuzzBench: Fuzzer benchmarking as a service

which are automated processes used by Google for open-source projects.

Fuzzing involves testing the behavior and vulnerabilities of functions by manipulating inputs, such as strings or images.

[Fuzzing](https://github.com/google/fuzzing) Refer this for more information.

These are all common fuzzing tools, but we will be discussing the CDF (crypto differential fuzzing) tool.

**CDF (crypto differential fuzzing)**

CDF is a tool to automatically test the correctness and security of cryptographic software. CDF can detect implementation errors, compliance failures, side-channel leaks, and so on.

CDF implements a combination of unit tests with "differential fuzzing", an approach that compares the behavior of different implementations of the same primitives when fed edge cases and values maximizing the code coverage.

Unlike general-purpose fuzzers and testing software, CDF is:

Smart: CDF knows what kind of algorithm it's testing and adapts to the tested functions.

Fast: CDF tests only what needs to be tested and parallelizes its tests as much as possible.

Polyvalent: CDF isn't specific to any language or API, but supports arbitrary executable programs or scripts.

Portable: CDF will run on any Unix or Windows platform, since it is written in Go without any platform-specific dependencies.

The purpose of CDF is to provide more efficient testing tool to developers and security researchers, being more effective than test vectors and cheaper than manual audit of formal verification.


INSTALLATION

![image](https://github.com/sabu4947/Android-Security/assets/54542719/811ac8d0-9e96-4107-b984-6edb222ccb80)

git clone https://github.com/kudelskisecurity/cdf.git

![image](https://github.com/sabu4947/Android-Security/assets/54542719/7499e460-4466-4ceb-9bc3-e9620efd6e61)

**First build the cdf binary.**

make

![image](https://github.com/sabu4947/Android-Security/assets/54542719/189d953f-ff5e-482b-904e-23bbb89877c4)

make examples-all

will build all the examples.

while

make examples-go
will only build the Go examples.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/8e3711d3-4839-44f3-a4b3-5663e960d099)

make test
will run unit tests (of CDF).

you may want to view usage info by running

cdf -h

You may then try an example such as the rsaenc interface against the RSA OAEP Go and CryptoPP examples. Viewing CryptoPP as our reference, you can test the Go implementation by doing:

cdf rsaenc /examples/oaep_rsa2048_go /examples/oaep_rsa2048_cryptopp

This command will perform various tests specific to the rsaenc interface.

![image](https://github.com/sabu4947/Android-Security/assets/54542719/0037d801-1159-4e0d-ac98-876ccfb045ce)

![image](https://github.com/sabu4947/Android-Security/assets/54542719/92864374-3bcd-4928-86dc-77836eaf590f)

**Machine Learning for Malware Detection in Android**

Machine learning is a powerful tool for malware detection in Android, leveraging the ability to recognize patterns and features indicative of malicious behavior. This document provides an overview of the process and its components.

**Overview of the Process**

1.	Data Collection
2.	Feature Extraction
3.	Model Training
4.	Model Evaluation
5.	Deployment

**Detailed Explanation**

**Data Collection**

The first step in utilizing machine learning for malware detection is to gather a comprehensive dataset of Android applications. This dataset should include both benign (harmless) and malicious samples to ensure the model can learn to differentiate between the two.

•	**Sources**: Google Play Store, third-party app stores, malware databases, and repositories.
•	**Labeling**: Each sample should be accurately labeled as benign or malicious, often requiring expert analysis or existing antivirus tools.

**Feature Extraction**
Once the dataset is collected, the next step is to extract relevant features from each application. Features are specific attributes or properties that the machine learning model will use to make its predictions.

•	**Permissions**: The permissions requested by the app, such as access to contacts, SMS, and location.

•	**API Calls**: The API calls made by the app, which can indicate the app's behavior.

•	**Network Traffic Patterns**: Analysis of the app's network communication, looking for suspicious patterns.

•	**Code Structure**: Structural analysis of the app's code, including control flow and data flow analysis.

•	**Metadata**: Information such as app size, version, and developer details.

**Model Training**

With the features extracted, the next step is to train the machine learning model. This involves feeding the model with the training data and allowing it to learn the distinguishing features of benign and malicious apps.

•	**Algorithms**: Common algorithms include decision trees, support vector machines (SVM), neural networks, and ensemble methods like random forests.

•	**Training Process**: The model iteratively adjusts its parameters to minimize prediction errors on the training data.

**Model Evaluation**

After training the model, it is crucial to evaluate its performance to ensure it can accurately detect malware.
•	Validation Dataset: A separate dataset, not used during training, is used for validation.
•	Metrics: Common evaluation metrics include accuracy, precision, recall, F1-score, and ROC-AUC.
•	Cross-Validation: Techniques like k-fold cross-validation can be used to ensure the model's robustness and generalizability.

**Deployment**

Once the model has been trained and evaluated, it can be deployed into a real-world malware detection system.

•	Integration: The model is integrated into a security application or service that monitors Android devices.

•	Real-Time Analysis: The deployed model analyzes new apps in real-time, flagging those that exhibit suspicious behavior for further review or automatic action.

•	Continuous Learning: The system continuously updates the model with new data and refines its features to adapt to evolving malware threats.

**Continuous Improvement**

To maintain effectiveness, the machine learning model must be continuously updated with new data and improved feature extraction techniques. This involves:
•	Regular Updates: Periodically retraining the model with the latest data to capture new types of malware.

•	Feature Refinement: Enhancing the feature extraction process to include new indicators of malicious behavior.

•	Feedback Loop: Incorporating feedback from false positives and false negatives to improve model accuracy.

**Conclusion**

Machine learning provides an effective and adaptive solution for identifying and mitigating malware threats on Android devices. By following a structured process of data collection, feature extraction, model training, evaluation, and deployment, developers can create robust malware detection systems that protect users from a wide range of threats.

**Pegasus Spyware**

Pegasus is a powerful spyware developed by the Israeli company NSO Group. It is very stealthy and can be installed on devices without the user knowing. Pegasus can extract a lot of information from an infected device, including:

Text Messages and Emails: Pegasus can read SMS messages and emails, giving access to private conversations.

Call Logs and Voice Calls: It can view call logs and even record voice calls, revealing the victim's contacts and conversations.

Location Data: Pegasus can track the GPS location of the device, allowing the attacker to monitor the victim’s movements.

Photos and Videos: It can access the device’s camera and gallery, capturing photos and videos stored on the device.

Microphone Activation: Pegasus can turn on the device’s microphone to record sounds and conversations happening around the device.

Browser History and Bookmarks: The spyware can view browsing history and bookmarks, revealing the victim’s internet activity.

Social Media and Messaging Apps: Pegasus can infiltrate apps like WhatsApp, Facebook, Skype, and Telegram, capturing messages, call logs, and shared media.

Contacts and Calendars: It can access contacts and calendar entries, revealing personal and professional connections and appointments.

Passwords and Authentication Tokens: The spyware can capture stored passwords and authentication tokens, enabling further breaches into online accounts.

Email Attachments and Downloaded Files: Pegasus can retrieve attachments from emails and other downloaded files, potentially containing sensitive documents.

Encrypted Communications: By capturing keystrokes and taking screenshots, Pegasus can bypass encryption and access the content of secure communications.

Application Data: It can access data from various installed applications, including banking apps and health apps.

System Information: Pegasus can collect detailed system information, including device model, operating system version, installed apps, and settings.

Keylogging: It can log keystrokes, capturing every text typed on the device, including passwords and personal messages.

**Key Points**

Stealth Operation: Pegasus works silently in the background and can avoid detection by most antivirus software.

Surveillance Power: Its ability to extract extensive data makes it a powerful tool for surveillance but also raises serious privacy and security concerns.

**Infection Methods**

Devices can get infected with Pegasus spyware through several advanced methods:

Zero-Click Exploits: These attacks do not need any action from the victim. Pegasus can exploit vulnerabilities in apps like iMessage and WhatsApp to deliver the spyware. Simply receiving a malicious message can be enough.

Spear-Phishing: Targeted phishing attacks can trick the victim into clicking a malicious link sent via email, SMS, or a messaging app. The link usually leads to a website that exploits browser or operating system vulnerabilities to install Pegasus.

**MYCALCULATOR APP**

**Androidmanifest.xml**

manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.DataFlair.mycalculator">
<application android:allowBackup="true" android:icon="@mipmap/ic_launcher" android:label="@string/app_name" android:roundIcon="@mipmap/ic_launcher_round" android:supportsRtl="true" android:theme="@style/AppTheme">
<activity android:name=".MainActivity">
<intent-filter>
<action android:name="android.intent.action.MAIN"/>
<category android:name="android.intent.category.LAUNCHER"/>
</intent-filter>
</activity>
</application>
</manifest>

**MainActivity.java**

package com.mycalculator.app;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;


public class MainActivity extends AppCompatActivity {

    double in1 = 0, i2 = 0;
    TextView edittext1;
    boolean Add, Sub, Multiply, Divide, Remainder, deci;
    Button button_0, button_1, button_2, button_3, button_4, button_5, button_6, button_7, button_8, button_9, button_Add, button_Sub,
            button_Mul, button_Div, button_Equ, button_Del, button_Dot, button_Remainder;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        button_0 = (Button) findViewById(R.id.b0);
        button_1 = (Button) findViewById(R.id.b1);
        button_2 = (Button) findViewById(R.id.b2);
        button_3 = (Button) findViewById(R.id.b3);
        button_4 = (Button) findViewById(R.id.b4);
        button_5 = (Button) findViewById(R.id.b5);
        button_6 = (Button) findViewById(R.id.b6);
        button_7 = (Button) findViewById(R.id.b7);
        button_8 = (Button) findViewById(R.id.b8);
        button_9 = (Button) findViewById(R.id.b9);
        button_Dot = (Button) findViewById(R.id.bDot);
        button_Add = (Button) findViewById(R.id.badd);
        button_Sub = (Button) findViewById(R.id.bsub);
        button_Mul = (Button) findViewById(R.id.bmul);
        button_Div = (Button) findViewById(R.id.biv);
        button_Remainder = (Button) findViewById(R.id.BRemain);
        button_Del = (Button) findViewById(R.id.buttonDel);
        button_Equ = (Button) findViewById(R.id.buttoneql);

        edittext1 = (TextView) findViewById(R.id.display);

        button_1.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "1");
            }
        });

        button_2.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "2");
            }
        });

        button_3.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "3");
            }
        });

        button_4.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "4");
            }
        });

        button_5.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "5");
            }
        });

        button_6.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "6");
            }
        });

        button_7.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "7");
            }
        });

        button_8.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "8");
            }
        });

        button_9.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "9");
            }
        });

        button_0.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText(edittext1.getText() + "0");
            }
        });

        button_Add.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (edittext1.getText().length() != 0) {
                    in1 = Float.parseFloat(edittext1.getText() + "");
                    Add = true;
                    deci = false;
                    edittext1.setText(null);
                }
            }
        });

        button_Sub.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (edittext1.getText().length() != 0) {
                    in1 = Float.parseFloat(edittext1.getText() + "");
                    Sub = true;
                    deci = false;
                    edittext1.setText(null);
                }
            }
        });

        button_Mul.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (edittext1.getText().length() != 0) {
                    in1 = Float.parseFloat(edittext1.getText() + "");
                    Multiply = true;
                    deci = false;
                    edittext1.setText(null);
                }
            }
        });

        button_Div.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (edittext1.getText().length() != 0) {
                    in1 = Float.parseFloat(edittext1.getText() + "");
                    Divide = true;
                    deci = false;
                    edittext1.setText(null);
                }
            }
        });

        button_Remainder.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (edittext1.getText().length() != 0) {
                    in1 = Float.parseFloat(edittext1.getText() + "");
                    Remainder = true;
                    deci = false;
                    edittext1.setText(null);
                }
            }
        });

        button_Equ.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (Add || Sub || Multiply || Divide || Remainder) {
                    i2 = Float.parseFloat(edittext1.getText() + "");
                }

                if (Add) {

                    edittext1.setText(in1 + i2 + "");
                    Add = false;
                }

                if (Sub) {

                    edittext1.setText(in1 - i2 + "");
                    Sub = false;
                }

                if (Multiply) {
                    edittext1.setText(in1 * i2 + "");
                    Multiply = false;
                }

                if (Divide) {
                    edittext1.setText(in1 / i2 + "");
                    Divide = false;
                }
                if (Remainder) {
                    edittext1.setText(in1 % i2 + "");
                    Remainder = false;
                }
            }
        });

        button_Del.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edittext1.setText("");
                in1 = 0.0;
                i2 = 0.0;
            }
        });

        button_Dot.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (deci) {
                    //do nothing or you can show the error
                } else {
                    edittext1.setText(edittext1.getText() + ".");
                    deci = true;
                }

            }
        });
    }
}

OUTPUT
we should give the input some values as 1+2 = 3

my app output.













































































































