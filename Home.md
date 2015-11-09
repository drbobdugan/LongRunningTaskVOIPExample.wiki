## LongRunningTaskRecordVOIPExample

A minimized project that demonstrates how create a long running iOS background task using VOIP.  The bulk of the project is a minimally modified version of a [Twilio iOS Tutorial](https://www.twilio.com/docs/quickstart/php/ios-client).  Comments were added, delegate methods for `TCDevice` and `TCConnection` were added, and code to detect when app was in the background was added.

The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskVOIPExample/Screenshot.png" height=500/>

- `Red Phone`: make a connection to VOIP server
- `HANGUP`: end connection to VOIP server
- `Text Field`: not used

Once the `Red Phone` button is pressed the app will use Twilio to connect to a Heroku VOIP server running at `http://longrunningtaskviopexample.herokuapp.com`.  The user can end the connect attempt or the connection by pressing the `HANGUP` button.

During the connect and for the duration of the connection the user can place the application in the background (e.g. press the home button and swipe to another application).  If this happens iOS treats the application as a long-running background task with `Infinite` time.  To uncover this behavior I modified the Twilio iOS client example so all `TCDevice` and `TCConnection` delegate methods were implemented and included a debugging statement in each which displayed the current state and `BackgroundTimeRemaining`.

In the console output below the `TCConnection -> connectionDidDisconnect:` delegate method is called with a state of `Background` and `BackgroundTimeRemaining` of `Infinite`:

    2015-11-09 09:54:02.657 LongRunningTaskVOIPExample[223:22019] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-09 09:54:08.479 LongRunningTaskVOIPExample[223:22019] -[AppDelegate applicationDidBecomeActive:]
    2015-11-09 09:54:17.801 LongRunningTaskVOIPExample[223:22019] -[ViewController dialButtonPressed:]
    2015-11-09 09:54:21.276 LongRunningTaskVOIPExample[223:22019] -[AppDelegate applicationWillResignActive:]
    2015-11-09 09:54:21.445 LongRunningTaskVOIPExample[223:22019] -[ViewController connectionDidStartConnecting:]
    2015-11-09 09:54:21.449 LongRunningTaskVOIPExample[223:22019] State: Inactive, BackgroundTimeRemaining: Infinite
    2015-11-09 09:54:21.454 LongRunningTaskVOIPExample[223:22019] -[ViewController connectionDidConnect:]
    2015-11-09 09:54:21.456 LongRunningTaskVOIPExample[223:22019] State: Inactive, BackgroundTimeRemaining: Infinite
    2015-11-09 09:54:21.923 LongRunningTaskVOIPExample[223:22019] -[AppDelegate applicationDidEnterBackground:]
    2015-11-09 09:54:35.727 LongRunningTaskVOIPExample[223:22019] -[ViewController connectionDidDisconnect:]
    2015-11-09 09:54:35.728 LongRunningTaskVOIPExample[223:22019] State: Background, BackgroundTimeRemaining: Infinite
    2015-11-09 09:54:36.719 LongRunningTaskVOIPExample[223:22138] 09:54:36.718 ERROR:     [0x28c4000] AVAudioSessionUtilities.h:111: GetProperty: AudioSessionGetProperty ('cilt') failed with error: '!siz'
    2015-11-09 09:54:36.721 LongRunningTaskVOIPExample[223:22138] 09:54:36.721 ERROR:     [0x28c4000] AVAudioSessionUtilities.h:124: GetProperty_DefaultToZero: AudioSessionGetProperty ('cilt') failed with error: '!siz'
    2015-11-09 10:00:15.456 LongRunningTaskVOIPExample[223:22019] -[AppDelegate applicationWillEnterForeground:]
    2015-11-09 10:00:16.305 LongRunningTaskVOIPExample[223:22019] -[AppDelegate applicationDidBecomeActive:]

**NOTE**: The two errors in the console output are artifacts from the Twilio example that I was not able to correct.  For the purposes of this example they can be ignored.