Every once in a while you may run into an issue with the application which may prove hard to debug. These issues may include:

1. Startup Issues
   * Application does not show up even after a while
   * Application gets stuck during the splash screen
2. Application Crashes
   * Application disappears without displaying a dialogue
   * Application displays an error dialogue without sufficient information
3. Application Freezes

## Troubleshooting Steps

In these cases you may retrieve the application log by invoking the application via the command line:

1. Download a [jar version of the application](https://github.com/dotStart/Beacon/releases/latest/download/Beacon.jar) if you haven't done so already (e.g. Windows users)
2. Start the application on a command line (preferably running bash) via `java -jar Beacon.jar`
3. Check the logs for any obvious problems
4. If nothing stands out or the issue is not related to your system's configuration, submit it as a bug report (please make sure to attach the log as a text file rather than pasting it in your issue)