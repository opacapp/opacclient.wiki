## Checking out the source code
    $ git clone https://github.com/raphaelm/opacclient.git opacclient
    $ cd opacclient/

You can also do this directly from Android Studio.

## Import project in Android Studio
We assume you have an [Android Studio](https://developer.android.com/studio/index.html) installation ready to use.

1. Start Android Studio and choose 'Open project'
2. Select the folder ``opacclient`` inside the repository you just cloned (not the repository folder itself)
3. Download the current library configuration files by running
```
$ ./gradlew downloadJson
```
on the console or double-clicking the downloadJson task (under :opacclient -> other) in the Gradle tool window on the right side

4. Start coding! You can run the app on an Android device or emulator using the "play" button in the toolbar.

Should work. If not, play around or email us at info@opacapp.net. Happy hacking!

## Build with gradle
```
$ cd opacclient
$ ./gradlew assembleDebug
```

## Running the Unit Tests
The Unit Tests connect to all supported libraries and run some basic tests to ensure that the API classes work as intended. Because of the high number of libraries, running the Unit Tests will take quite a long time, and some of them will fail because of unreachable library servers.
To run the Unit Tests, follow these steps:

1. Click on the `Run -> Edit Configurations...` menu entry in Android Studio
2. Add a new Run configuration of the `JUnit` type
3. Set the name of the new run configuration to `tests`
4. Set `Use classpath of module` to `tests`
5. Set the `Class` to `de.geeksfactory.opacclient.tests.apitests.LibraryApiTestCases`
6. Add `-Djsse.enableSNIExtension=false` to the `VM Options` field to avoid [this](http://stackoverflow.com/questions/7615645/ssl-handshake-alert-unrecognized-name-error-since-upgrade-to-java-1-7-0)
7. Click `OK` to close the Run configurations window and run the Unit Tests using the `tests` configuration

## Running the `MeaningDetector` Tool
The MeaningDetector tool connects to all supported libraries, calls the `OpacApi.getSearchFields()` function and tries to detect the meaning of all search fields using the `MeaningDetector.detectMeaning(SearchField)` function. If this fails, it will prompt the user to enter the correct meaning for the search field and the tool will change the configuration files in the `opacapp\src\main\assets\meanings` directory accordingly.
To run this tool, follow these steps:

1. Click on the `Run -> Edit Configurations...` menu entry in Android Studio
2. Add a new Run configuration of the `Application` type
3. Set the name of the new run configuration to `meaningdetector`
4. Set `Use classpath of module` to `meaningdetector`
5. Set the `Main class` to `de.geeksfactory.opacclient.meanings.Main`
6. Add `-Djsse.enableSNIExtension=false` to the `VM Options` field to avoid [this](http://stackoverflow.com/questions/7615645/ssl-handshake-alert-unrecognized-name-error-since-upgrade-to-java-1-7-0)
7. Click `OK` to close the Run configurations window and run the tool using the `meaningdetector` configuration