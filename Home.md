# Install & Run

1. Go to the [latest release](https://github.com/mathisdt/sdb2/releases/latest) and download the package for your operating system (bundles for Linux and Windows available). 
    - If you're on any other OS you still can download the package `sdb2-without-jre.zip`, install Java 11 or newer and use the command `.../path/to/java -jar .../path/to/sdb2-without-jre/bin/sdb2.jar`.
2. Extract the ZIP file to any folder.
3. Navigate to the `bin` directory.
    - On Linux, start the script `sdb2.sh`.
    - On Windows, start the executable `sdb2.exe` or the batch file `sdb2.bat`.

You will be presented with a new, empty database which is automatically created in the directory `~/.songdatabase/songs` (Linux) or `%userprofile%\.songdatabase\songs` (Windows) respectively. If you want your database (which is stored as a simple XML file) in any other place, you may add the desired location as parameter when starting Song Database, e.g. `sdb2.sh ~/mysongs.xml` or `sdb2.exe C:\mysongs.xml`.