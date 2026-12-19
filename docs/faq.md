# Frequently Asked Questions

## General Questions

### What is Droidnet Comlink?
Droidnet Comlink is an iPhone, iPad and Apple Watch app that controls your droid through a DroidNet Signal Booster. Tap a command, or say it after a wake phrase such as "Hey R2".

### What droids are supported?
Any droid (or, really, any device) that can receive serial commands through a Droidnet Signal Booster can work with the app. 

### Do I need special hardware?
Yes, you need a [DroidNet Signal Booster](https://github.com/travisccook/DroidNetSignalBooster-releases) (a Raspberry Pi running our free software) connected to your droid's control system.

### Does it work offline?
Yes, for tapping commands: you only need to be on the same Wi-Fi as your Signal Booster.

Voice control also works offline if your device can recognize US English speech by itself. If it can't, Apple's servers do that part, so voice control needs an internet connection. iCloud Sync and Update Library need the internet too.

## Setup Questions

### Why does the app need so many permissions?
- **Microphone**: To hear your voice commands
- **Speech Recognition**: To convert speech to text
- **Local Network**: To send commands to your droid

### Which wake phrases can I use?
"Hey R2", "Hey R2-D2", "Hey C2" or "Hey Chopper". Pick one in Settings → Voice Control. The TensorFlow Lite wake word engine supports only "Hey R2".

### How do I connect multiple droids?
In Settings → Droidnet Signal Boosters, select each Signal Booster you want. Commands will be sent to all selected droids simultaneously.

## Usage Questions

### Why must the app stay open for voice control?
Listening stops when you leave the app. To stop the screen from sleeping, turn on Voice Tab under Settings → Display → Keep Screen Awake.

### What's the command format?
Say your wake phrase, then one of the command's voice triggers. Example: "Hey R2, play cantina band"

### Where are the commands?
The app starts empty, because every droid is different. Go to the Commands tab and tap + to make one, or import a set another builder shared. You can set multiple voice triggers for each command.

### How do I stop voice recognition quickly?
Tap the microphone button on the Voice tab, or say your wake phrase and then the safe word: "Hey R2, platypus". You can change the safe word in Settings → Voice Control.

## Troubleshooting

### Commands aren't working
1. Look for "Test Mode" in the app. It means no Signal Booster is selected, so nothing is really sent.
2. Select your Signal Booster in Settings → Droidnet Signal Boosters.
3. For voice, check that the wake phrase in Settings → Voice Control is the one you're saying.

### The app says "Session Refreshing"
This is normal. The app refreshes its listening session every 45 minutes, while you aren't using it.

### My Signal Booster isn't appearing
- Ensure it's on the same WiFi network
- Check that it's powered on and running
- In the iOS Settings app, check that Droidnet Comlink has Local Network permission

### Voice recognition seems slow
- Reduce background noise
- Try restarting the app

## Privacy & Security

### Is my voice data sent to servers?
Never to ours. If your device can recognize US English speech by itself, the app requires your voice to stay on the device. If it can't, Apple's speech recognition service processes the audio on Apple's servers, under Apple's privacy policy.

### What data does the app collect?
We don't collect any. Your commands and settings are stored on your device. They go to iCloud only if you turn on iCloud Sync, and your commands go to a Signal Booster's web page only if you set up Web Sync. See the [Privacy Policy](../PRIVACY.md) for the details.

### Can others control my droid?
Anyone on the same Wi-Fi network as your Signal Booster may be able to send it commands: there is no password or pairing step. Use a Wi-Fi network you trust.

## Advanced Features

### Can I share my command sets?
Yes! Use Export Commands on the Commands tab, then send the file to another builder.

---

Have a question not answered here? [Ask in our support forum](https://github.com/travisccook/droidnet-comlink-support/issues/new?labels=question)!
