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





























