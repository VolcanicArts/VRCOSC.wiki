Here you'll find common things that can fix issues you're running into when using VRCOSC and VRChat.

Anything that isn't listed here or that doesn't solve your issue can be posted in the support forum channel on the [Discord Server](https://discord.gg/vj4brHyvT5).

## Useful Locations

These can be pasted into file explorer.

### VRCOSC
Logs: `%appdata%\VRCOSC\logs`

Install: `%localappdata%\VRCOSC`

### VRChat
Install: `%appdata%\..\LocalLow\VRChat\VRChat`

## Things to try first
1) Ensuring that OSC is enabled through your action menu: Options -> OSC -> Enable
2) Ensuring that your OSC config has been reset: Options -> OSC -> Reset Config
3) Restarting VRChat
4) Restarting VRCOSC

## Specific Issues

### My ChatBox keeps getting stuck on the same value occasionally
This is due to your VRChat client lagging and VRChat not taking that into account between when I send ChatBox values. You can increase the ChatBox value in the settings tab by 100-200 milliseconds to compensate for this.

### My media time isn't showing
If you're using Spotify, ensure you have the desktop version and not the Windows store version.

Some media sources (like a browser) don't expose the time of the media they're playing, and as such means I cannot get the details.

### Parameters are being received by VRChat in the OSC debug menu, but won't update on my avatar
Close VRChat. Go to where VRChat is installed and delete the `OSC` folder. Open VRChat. This will force VRChat to regenerate the OSC config for your avatar. You may need to re-enable OSC for your avatar through your action menu: Options -> OSC -> Enable.

### My HardwareStats usage is different from Task Manager
Task Manager rounds values. The library I use for gathering hardware statistics is more accurate.

### My CPU usage is stuck at 0
VRCOSC needs to be ran as administrator to get your CPU usage.

### VRCOSC keeps saying it's failing to update
If you're on the latest update this means that it cannot contact GitHub's servers for whatever reason. You can ignore the error. It should stop happening in around an hour.