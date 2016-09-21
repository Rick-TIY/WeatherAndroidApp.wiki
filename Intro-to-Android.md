## Building a Weather App

#### Setting Up
+ In your browser, navigate to the url ```https://spurious-balance-7335.justapis.io/weather.json```
    - This url returns fake weather in JSON format
    - Notice you have the _name_ paired with the _value_, separated by a colon. 
    - This format is known as _key-value pairs_

+ Now open Android Studio and click _Start a new Android Studio Project_
    - Give it an _Application Name_ of ```Weather```
    - Make sure _Phone and Tablet_ is checked and _Minimum SDK_ is set to _API 15_ and click Next
    - Select _Empty Activity_ and click Next
    - Leave _Activity Name_ with its default name and click Finish
    ![weather001.jpg](https://tiy-learn-content.s3.amazonaws.com/df108b5f-weather001.jpg)

+ Android Studio will start assembling a blank android app and setup all the tools you will need to improve your app
    - On slower computers this can take several minutes to complete
    - Once Android is done assembling your blank weather android app, it should look like this
    ![weather002.jpg](https://tiy-learn-content.s3.amazonaws.com/9f146c31-weather002.jpg)
    - The window on the left shows all the files in your app
    - The window on the right shows the content of the file you are looking at

+ Now we need to setup an emulator so we can look at our app, but first we need to make a small change to the IDE
    - Close the IDE completely
    - Open a terminal
    - VI one of the setup files
        - ```vi /Applications/Android\ Studio.app/Contents/Info.plist```
        - Press ```i``` for insert mode
        - Find the following and change it to _1.8+_

        ```xml
          <key>JVMVersion</key>
          <string>1.6+,1.7+</string>
        ```

        - Press ```esc``` to get out of insert mode
        - Press ```:wq``` to save the change
    - Open Android Studio again and select your project

+ At the top of Android Studio you will see a little icon of an android peeking out of a box and the box has a down arrow on it<br>![weatherapp-003.jpg](https://tiy-learn-content.s3.amazonaws.com/8299a840-weatherapp-003.jpg)
    - Click the icon
    - In SDK Platforms check _Android 6.0 (Marshmallow)  23_
    - Click Apply and let it install
    - Click OK to exit
    ![weatherapp-004.jpg](https://tiy-learn-content.s3.amazonaws.com/a75c7464-weatherapp-004.jpg)

+ On top of the right window click the tab labeled _activity\_main.xml_
    - On the bottom of the right window, click the tab labeled _Design_
    - If you get an error labeled ```Rendering Problems``` click the little icon of the android with the number 24, next to it.
    - Change the dropdown to _API 23_ and an emulator should appear
    ![weather003.jpg](https://tiy-learn-content.s3.amazonaws.com/1c4a22b3-weather003.jpg)

+ Now lets see what it looks like
    - In the very top tray of Android Studio is a _Run_ button in the shape a green triangle
    - Click on Run
    - This will bring up our devices
    - Click the button labeled _Create New Emulator_
    - Select _Nexus 5X_ and click the _Next_ button
    - Select _Marshmallow_ and click the _Next_ button
    - Leave all the defaults and click the _Finish_ button
    - This will bring you back to the original device selection window
    - Select your new emulator and click the _OK_ button
    - Your Nexus 5 emulator should build and display
    - On slow computers this can take a few minutes
    ![weather004.jpg](https://tiy-learn-content.s3.amazonaws.com/6647f493-weather004.jpg)

+ This is your blank weather app
    - There should be a title bar with the name of your app
    - Right below that there is a TextView that says _Hello World!_

+ Stop the emulator and go back to Android Studio

+ We are almost done with setup, we just need to add a few things
    - In the left window, select the file _app>Manifests>AndroidManifest.xml_
    - This file describes the app
    - Since our app will be calling JSON over the Internet, we need to give the app the rights to access the Internet
    - Add the line ```<uses-permission android:name="android.permission.INTERNET" />``` to the AndroidManifest.xml file
    - Make sure you add it inside ```<manifest />``` tags
    ![weather005.jpg](https://tiy-learn-content.s3.amazonaws.com/5e1d5602-weather005.jpg)

+ Our final setup step is to include libraries that will allow our app to read and manipulate JSON
    - In the left window, select the file _Gradle Scripts>build.gradle (Module: app)_
    - This file controls how Android Studio compiles your app and automatically imports any libraries we need
    - Inside the _android_ section we need to add the following exclusions:

```
  packagingOptions {
      exclude 'META-INF/ASL2.0'
      exclude 'META-INF/LICENSE'
      exclude 'META-INF/license.txt'
      exclude 'META-INF/NOTICE'
      exclude 'META-INF/notice.txt'
    }
```

+ Inside the _dependencies_ section we need to add two libraries:

```
  compile 'org.springframework.android:spring-android-rest-template:2.0.0.M3'
  compile 'com.fasterxml.jackson.core:jackson-databind:2.7.5'
```

    
+ At the top of the file you will see an alert with a link
    - Click the link labeled _Sync Now_ and all your changes will be updated
    ![weather006.jpg](https://tiy-learn-content.s3.amazonaws.com/12823717-weather006.jpg)

+ Thats it for setup
    - If everything went well we should be able to run the emulator with no errors

#### Building the User Interface

+ Go back to the design window
    - On top of the right window click the tab labeled _activity\_main.xml_
    - On the bottom of the right window, click the tab labeled _Design_

+ In the phone designer click on _Hello World!_ and delete it

+ On the right side of your designer is your Palette
    - Grab an _Large Text View_ from you Palette and drag it to the top-center of your emulator screen, just below the menu bar
    - It should snap into place
    - This will be the temperature

+ Grab a _Small Text View_ and drag it to just under the _Large Text View_
    - This will be the location    

+ Next, grab a _Medium Text View_ from the Palette and again, drag it to just under the _Small Text View_
    - This will be the weather condition

+ Finally, grab a _WebView_ and drag it to just under the _Medium Text View_
    - This will be the weather image

![weather007.jpg](https://tiy-learn-content.s3.amazonaws.com/649f2fe8-weather007.jpg)


+ At the bottom right of our design window, click the _Text_ tab so we can name and populate our views
    - In the first _TextView_ tab change _android:text_ and _android:id_ to the following

    ``` xml
        android:text="TEMP"
        android:id="@+id/tempTextView"
    ```

    - In the second _TextView_ change _android:text_, _android:id_, and _android:layout below_ to the following

    ``` xml
        android:text="LOCATION"
        android:id="@+id/locationTextView"
        android:layout_below="@+id/tempTextView"
    ```

    - In the third _TextView_ change _android:text_, _android:id_, and _android:layout below_ to the following

    ``` xml
        android:text="CONDITION"
        android:id="@+id/conditionTextView"
        android:layout_below="@+id/locationTextView"
    ```

    - Finally, in the _WebView_ change _android:id_ and _android:layout below_ to the following
    
    ```xml
        android:id="@+id/weatherImgWebView"
        android:layout_below="@+id/conditionTextView"
    ```

![weather009.jpg](https://tiy-learn-content.s3.amazonaws.com/860b8ea9-weather009.jpg)

+ At the bottom right of our design window, click the _Design_ tab and you will see your changes
![weather008.jpg](https://tiy-learn-content.s3.amazonaws.com/a52a7d6a-weather008.jpg)

#### Accessing the Service

So far our app is static, meaning it only displays hard coded text. To make our app useful and dynamic, we are going to populate our fields from a weather web service. In our case we are going to use the service we navigated to at the beginning of this tutorial. To do this, we need to write some code to access the service, parse the data, and plug it into our Views.

+ Create a new class named ```WeatherObject``` in the same folder as _MainActivity.java_, which will be found in the left side window under ```app>java>com.example...weather```
    - This will be the object that encapsulates the weather data we pull from the service
    - Add four private String parameters ```temp```, ```location```, ```condition```, and ```image``` 
    - Now add public getters and setter for each
![weather010.jpg](https://tiy-learn-content.s3.amazonaws.com/1cc43485-weather010.jpg)

+ Now we need to pull the weather data from the weather service and populate the ```WeatherObject```
    - Go back to ```MainActivity.java``` create a new private method called _start_ 

    ```java
      private void start() {
      }
    ```

    - We need to do four things to access our weather service
        + Declare the web service url
        + Create a new rest template
        + Set our rest template to use a JSON converter
        + And finally, read from the rest service and convert the JSON to our ```WeatherObject```

        ```java
          private void start() {
              // The connection URL
              String url = "https://spurious-balance-7335.justapis.io/weather.json";
              // Create a new RestTemplate instance
              RestTemplate restTemplate = new RestTemplate();
              // Add the JSON message converter
              restTemplate.getMessageConverters().add(new MappingJackson2HttpMessageConverter());
              // Make the HTTP GET request, marshaling the response to the WeatherApp
              WeatherObject weatherObject = restTemplate.getForObject(url, WeatherObject.class);
          }
        ``` 

+ Our ```WeatherObject``` is now populated with the data from the weather rest service, so lets plug the data into our app Views
    - Staying in the ```MainActivity.start()``` method, we need to do two things
        + First, get a reference to he _View_ we want to set
        ```TextView tempText = (TextView) findViewById(R.id.tempTextView);```
        + Second set the View with the data from the ```WeatherObject```
        ```tempText.setText(weatherObject.getTemp());```
        + Its that simple
    - Now do the same for for our other three Views ```locationTextView```, ```conditionTextView```, and ```weatherImgWebView```    

    ![weather011.jpg](https://tiy-learn-content.s3.amazonaws.com/328f8079-weather011.jpg)

+ Finally, we need to tell our app to run the ```MainActivity.start()``` method
    - Android apps are multithreaded and have some very strict rules regarding thread usage
        + Views always start on the main thread
        + Service call are not allowed to run on the main thread
        + This supports high response performance and is the same on iOS
    - To automate some of our thread management, we set the ```StrictMode.ThreadPolicy``` in our ```MainActivity.onCreate(Bundle savedInstanceState)``` method
    - Add this to the method

    ```java
      StrictMode.ThreadPolicy policy = new StrictMode.ThreadPolicy.Builder().permitAll().build();
        StrictMode.setThreadPolicy(policy);
    ```

    - With the ```StrictMode.ThreadPolicy``` set, all that is left to do is run call the ```MainActivity.start()``` method
    - Add the following line

    ```java
      start();
    ```

    ![weather012.jpg](https://tiy-learn-content.s3.amazonaws.com/fc2e7b62-weather012.jpg)

+ Thats it, our app should be ready to clean, build, and run
    - In the Android Studio menu, select _Build>Rebuild Project_
    - Finally, click the _Run_ button, select your emulator, and everything should work
