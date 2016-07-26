# Building 101.

## Building for Linux/Windows/etc.

1. Download and install QtCreator from qt.io (even on Linux it's better to use whole installation to avoid incompatibility between libraries etc.)
2. Download and install JDK
3. Download and install Android SDK & NDK
4. Update and configure Android SDK, add a simulated device.
5. Follow this guide (http://doc.qt.io/qt-5/androidgs.html) to configure QtCreator to work with Android SDK/NDK. Basically you need to specify correct paths. You don't necessarily need Apache Ant, since QtCreator can use Gradle.
6. clone repository and open .pro file in QtCreator. If you've configured everything properly, then QtCreator should take care of everything. The biggest problem could arise, when you are configuring Build Kits.

## Running on Windows/Linux
Normally on your Desktop you don't have GPS device, so to be able to run and test this application on you PC you can use command line argument --testSource "path/to/some/gpxfile.gpx" (You can setup it in QtCreator: Project properties -> Desktop Qt ... kit -> Run -> Command line arguments )