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
3) Deleting your OSC folder to force reset the configs: [Guide](https://github.com/VolcanicArts/VRCOSC/wiki/FAQ#parameters-are-being-received-by-vrchat-in-the-osc-debug-menu-but-wont-update-on-my-avatar)
3) Change worlds. This can restart the OSC server
4) Restarting VRChat
5) Restarting VRCOSC
6) Ensuring your VPN is disabled
7) As a last resort, restarting your PC can fix certain VRChat and Windows issues

## Specific Issues

### My quick menu says I've been timed out for spam
This is due to your VRChat client lagging and VRChat not taking that into account between when VRCOSC sends ChatBox values. You can increase the `ChatBox Time Span` value in the settings tab by 100-200 milliseconds to compensate for this. VRChat has a default minimum of 1500 milliseconds. If it still occurs, keep increasing the value. Note that if this timeout is only happening for you during loading in or out of worlds that's normal behaviour, since VRChat will commonly lag during those times.

### Media is refusing to connect to Spotify
Ensure you have the [Desktop](https://www.spotify.com/uk/download/windows) version and not the Windows Store version.

Also ensure that you have the following setting enabled:
![image](https://user-images.githubusercontent.com/29819296/211019070-d74e70c6-55d2-4000-ad9f-34f4054c4108.png)

### Media time isn't showing or is stuck at 00:00
Some media sources like a browser don't expose the time of the media they're playing, and means I cannot get the details.

### Parameters are being received by VRChat in the OSC debug menu, but won't update on my avatar
Close VRChat. Go to VRChat's [install](https://github.com/VolcanicArts/VRCOSC/wiki/FAQ/#vrchat) and delete the `OSC` folder. Open VRChat. This will force VRChat to regenerate the OSC config for your avatar. You may need to re-enable OSC for your avatar through your action menu: Options -> OSC -> Enable.

### My HardwareStats usage is different from Task Manager
Task Manager rounds values. The library I use for gathering hardware statistics is more accurate.

### My CPU usage is far lower than it should be
I take the total CPU usage for your entire computer. Since VRChat is single-cored, it may show as 100% usage on that core but only 5% usage total.

### My CPU temp is stuck at 0
VRCOSC needs to be ran as administrator to get your CPU temp.

### VRCOSC keeps saying it's failing to update
If you're on the latest update this means that it cannot contact GitHub's servers for whatever reason. You can ignore the error. It should stop happening in around an hour.

If you're on a previous version that's very outdated (for example, 5+ versions), then you can re-install VRCOSC using the notification prompt in the app.

### VRCOSC has a bunch of green lines
If VRCOSC looks like this:

<img src="https://user-images.githubusercontent.com/29819296/212423061-d683955e-4445-47b3-9e01-8b3b60cfd77f.png" width=25% height=25%>

You need to disable your iGPU:

<img src="https://user-images.githubusercontent.com/29819296/212423137-fc4ef7d9-9fe9-4e02-a4a8-bc6975bf6e77.png" width=50% height=50%>

