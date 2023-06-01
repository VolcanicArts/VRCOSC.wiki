# Notes
Every module class is instantiated when VRCOSC is started. So if you have a module that has class-wide variables that control states, make sure to reset them in the `OnModuleStart` event.

I also recommend to never instantiate anything in the constructor of the module, rather make the objects you want to instantiate nullable and if they're null in `OnModuleStart` then instantiate them. This will make sure that if a user doesn't run the module but the objects you instantiate throw any exception, the app can still update and module updates can still be received.

# Repositories

If you host your module on GitHub, tag it with `vrcosc`. This will be used in the future for curated module listing and automatic updates!

# Templates

Templates are available through the use of NuGet. Running the following in a command prompt will install the template

`dotnet new install VolcanicArts.VRCOSC.Templates`

Next you can create a new project for your module where the project name is the module name.

`dotnet new VRCOSCModuleDefault -n MODULENAME`

# Assembly

To organise your assembly in the listing screen, you need to set a custom AssemblyProduct. In Rider, this can be done here:
![image](https://github.com/VolcanicArts/VRCOSC/assets/29819296/27961cbf-008a-4acb-879f-48f1131b1ca7)

The AssemblyProduct is the name that will be used to display to the user what assembly your modules are contained in

# Testing

Build your custom module as a DLL. Drag the DLL into `%appdata%/VRCOSC/assemblies`. (Re)start VRCOSC

# Section 0 - Class name
The class name when creating a module must explicitly be the title of the module plus `Module`. This is to differentiate the class from anything else that may be inside the framework.

This class name is used when saving data, so if this class name is changed at any point, user data will not be read from storage and they will need to redefine all the settings they may have customised. It is vital this does not get changed, so choose a name that best fits the module's purpose.

# Section 1 - Metadata
All modules are provided with a set of properties to override which define the metadata of the module.

```c#
    public virtual string Title => string.Empty;
    public virtual string Description => string.Empty;
    public virtual string Author => string.Empty;
    public virtual string Prefab => string.Empty;
    public virtual ModuleType ModuleType => ModuleType.General;
    public virtual IEnumerable<string> Info => new List<string>();
    protected virtual TimeSpan DeltaUpdate => TimeSpan.MaxValue;
    protected virtual bool ShouldUpdateImmediately => true;
```

Above is the metadata defined for a default module. Note that these are default settings and are already defined for you if you don't need to override one or more of the properties.

### Title
The title of the module is what's shown to the user. This can be different from the class name explained before, but in practise it should match as to not cause confusion.

### Description
A customisable description of your module. Keep this short, it gets displayed on the module card in the GUI.

### Author
Your name. Can be your real name, online pseudonym, though we suggest it be your GitHub username.

### Prefab
If this module is associated with a prefab, and if so the name of the unitypackage.

### ModuleType
For grouping your module. This is more for organisation than anything else, but allows the user to filter modules a lot easier. If you think your module requires a new module type, make a post in the `module-development` forum in the [Discord Server](https://discord.gg/vj4brHyvT5) and I'll be happy to add it.

### Info
This allows you to define text that appears in the help menu (the question mark on the module listing page). It's meant to be used as a small area to notify users of any extra things they may have to do to work with the parameters listed, but can be used for anything you want to tell the user

### DeltaUpdate
This changes the duration between `OnModuleUpdate` calls. When set to `TimeSpan.MaxValue`, update calls are disabled, so if you're using `OnModuleUpdate` make sure to set this to a sensible TimeSpan that corresponds to what your module is doing.

### ShouldUpdateImmediately
Whether the OnModuleUpdate method should be ran once right after the module has started.

# Section 2 - Attributes
Attributes of a module are the settings and parameters. Settings allow the user to customise any settings you require for your module, and parameters are what get sent to and received from VRChat

To create attributes, you must call `CreateSetting()` and `CreateParameter()` inside the overridden `CreateAttributes()` method. Below is an example taken from the HypeRate module.

```c#
public override void CreateAttributes()
{
    CreateParameter<bool>(HeartrateParameter.Enabled, ParameterMode.Write, "VRCOSC/Heartrate/Enabled", "Enabled", "Whether this module is attempting to emit values");
    CreateParameter<float>(HeartrateParameter.Normalised, ParameterMode.Write, "VRCOSC/Heartrate/Normalised", "Normalised", "The heartrate value normalised to 240bpm");
    CreateParameter<float>(HeartrateParameter.Units, ParameterMode.Write, "VRCOSC/Heartrate/Units", "Units", "The units digit 0-9 mapped to a float");
    CreateParameter<float>(HeartrateParameter.Tens, ParameterMode.Write, "VRCOSC/Heartrate/Tens", "Tens", "The tens digit 0-9 mapped to a float");
    CreateParameter<float>(HeartrateParameter.Hundreds, ParameterMode.Write, "VRCOSC/Heartrate/Hundreds", "Hundreds", "The hundreds digit 0-9 mapped to a float");
}
```

### Settings
A setting requires an Enum as a key. It's recommended you create an Enum along the lines of `[ModuleName]Setting` to keep things organised.

Following that is the display name and description of the setting. These are cosmetic and only serve the purpose of describing what the setting does to the user. You have more space with the description that in the module metadata so this can be more in-depth.

Finally you define the default value of the setting. This _must_ be set, even if it's an empty string, or a false bool, as this tells the module what type the setting is.

Settings can also have an optional list of dependencies. These are other settings that are required to be in a certain state for this setting to be enabled and editable.

Settings get stored locally on a user's machine under their keys. There are a few notes on how the storage works:
- If a key is changed or removed, the user's value for the previous key is deleted
- If a new key is added, the default setting will be used
- If a user hasn't changed the default value of a setting, and you change the default value, it will reflect on their end

### Settings Retrieval
You can access settings by calling the `GetSetting<T>()` method where `T` is the setting's type. This can be done in any of the events (defined below), and it will return the latest value of what the user entered. Settings are not editable at runtime and so you can guarantee that a setting will stay consistent during the duration of the module's uptime.

Setting retrieval can also be useful for metadata.

For example, `DeltaUpdate` can be changed using settings as that property is read on module start. Below is an example taken from the Clock module.

```c#
    protected override TimeSpan DeltaUpdate => GetSetting<bool>(ClockSetting.SmoothSecond) ? TimeSpan.FromMilliseconds(50) : TimeSpan.FromSeconds(1);
```

You could also set delta update directly from an integer setting if you wanted the user to have complete customisation.

```c#
    protected override TimeSpan DeltaUpdate => TimeSpan.FromMilliseconds(GetSetting<int>(ExampleSetting.DeltaUpdate));
```

### Parameters
A parameter requires an Enum as a key. It's recommended you create an Enum along the lines of `[ModuleName]Parameter`. Next is the parameter mode. This doesn't affect how the data is sent, but is a contingency to make sure your code works as expected. Next is the parameter's name, and then finally a description.

```c#
    CreateParameter<bool>(MediaParameter.Play, ParameterMode.ReadWrite, @"VRCOSC/Media/Play", "Play/Pause", @"True for playing. False for paused");
    CreateParameter<float>(MediaParameter.Volume, ParameterMode.ReadWrite, @"VRCOSC/Media/Volume", "Volume", @"The volume of the process that is controlling the media");
    CreateParameter<bool>(MediaParameter.Muted, ParameterMode.ReadWrite, @"VRCOSC/Media/Muted", "Muted", @"True to mute. False to unmute");
    CreateParameter<int>(MediaParameter.Repeat, ParameterMode.ReadWrite, @"VRCOSC/Media/Repeat", "Repeat", @"0 for disabled. 1 for single. 2 for list");
    CreateParameter<bool>(MediaParameter.Shuffle, ParameterMode.ReadWrite, @"VRCOSC/Media/Shuffle", "Shuffle", @"True for enabled. False for disabled");
    CreateParameter<bool>(MediaParameter.Next, ParameterMode.Read, @"VRCOSC/Media/Next", "Next", @"Becoming true causes the next track to play");
    CreateParameter<bool>(MediaParameter.Previous, ParameterMode.Read, @"VRCOSC/Media/Previous", "Previous", @"Becoming true causes the previous track to play");
```

To handle incoming parameters, methods can be overridden:

```c#
    protected virtual void OnAnyParameterReceived(VRChatOscData data) { }
    protected virtual void OnBoolParameterReceived(Enum key, bool value) { }
    protected virtual void OnIntParameterReceived(Enum key, int value) { }
    protected virtual void OnFloatParameterReceived(Enum key, float value) { }
```

`OnAnyParameterReceived` should not be used unless you absolutely have to as this allows any avatar parameter to enter your module, not just the registered parameters. If you'd like an example, a viable use case is the Counter module.

# Section 3 - Events
All modules come with default module events. These are separate from events that occur due to OSC. It's important to note that all events are _synchronous_ and if you need to do initialisation of something that will take more than a few microseconds you must use an asynchronous Task to stop the update thread freezing.

Events can be accessed by overriding the `OnModuleStart`, `OnModuleUpdate`, `OnModuleStop`, `OnAvatarChange`, and `OnPlayerUpdate` methods.

### Module Start
The start event occurs whenever VRChat is started or a user manually started the modules. This is only called once on start so is the perfect place to do initial setup of anything your module may need to function, but which is dynamic at runtime.

### Module Update
The update event occurs once right after [ModuleStart](https://github.com/VolcanicArts/VRCOSC/wiki/Module-Creation#modulestart), and then x amount of time later on repeat. The time is defined by the [DeltaUpdate](https://github.com/VolcanicArts/VRCOSC/wiki/Module-Creation#deltaupdate) property in the metadata.

### Module Stop
The stop event occurs when all modules are stopped due to VRChat closing or a user manually stopping the modules. This is only called once on stop so can be used to clear any OSC parameters on a user's avatar and reset local module settings (if they aren't already set to a default in Start)

### Avatar Change
The avatar change event occurs whenever a user enters a new avatar or when a user loads into a world. Bear in mind that if a user hasn't started VRCOSC before VRChat then you will not receive this event for the first avatar they load into. The avatar ID is passed through this method for use.

### Player Update
This is called whenever anything about the player is updated, for example, their AFK parameter. This can be used to trigger module code that only needs to be ran when something happens to the player's client

# Section 4 - ChatBox V3

If you want your module to interface with ChatBox V3, have it extend `ChatBoxModule` instead of `Module`

## Creating Attributes
To integrate with ChatBox V3 you need to create states, events, and variables.

*ALWAYS* register variables before states/events as this allows you to call `GetVariableFormat()` so your states/events can contain the correctly formatted variables.

Every module that interacts with CBV3 should contain at least 1 state with a key of `default`. If a module only has a single state called `default` then the UI filters out the name to make it cleaner.

To create variables, call `CreateVariable()`. To create states and events, call `CreateState()` and `CreateEvent()` respectively

## Setting Attributes

To set states, call `ChangeStateTo()`. To trigger events, call `TriggerEvent()`. To set variable values, call `SetVariableValue`()

## OnModuleStart

*ALWAYS* call `ChangeStateTo()` with your starting state. If you do not do this then CBV3 will not register your module as ChatBox-enabled until a valid state is set

# Section 5 - Custom Attribute UI

Instead of calling `CreateSetting()` with the intent on adding a simple boolean or int, you can create a custom extension of `ModuleAttribute<T>` or `ModuleAttributeList<T>` and register that. This allows you to create custom UI.

As this isn't a particularly mass use case as the default settings offered will be useful to 99% of people I won't go into great detail here. If you'd like to get a rundown of how custom UI works then please go to the module-development channel on the Discord server and I'll help you as it requires knowledge of the UI framework I use.