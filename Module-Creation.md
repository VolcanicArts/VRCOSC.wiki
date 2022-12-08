# Creating a Module

# Notes
Every module class is instantiated when VRCOSC is started. So if you have a module that has class-wide variables that control states, make sure to reset them in the `OnStart` event.

When your module is created and you want to start testing it, it will need to be added into the module list. This was originally automatically generated but is now defined as to keep modules in the same order and not confuse users. It can be found in the `ModuleManager` class at the top.

# Section 0 - Class name
The class name when creating a module must explicitly be the title of the module plus `Module`. This is to differentiate the class from anything else that may be inside the framework.

This class name is used when saving data, so if this class name is changed at any point, user data will not be read from storage and they will need to redefine all the settings and parameters they may have customised. It is vital this does not get changed, so choose a name that best fits the module's purpose.

# Section 1 - Metadata
All modules are provided with a set of properties to override which define the metadata of the module.

```c#
    public virtual string Title => string.Empty;
    public virtual string Description => string.Empty;
    public virtual string Author => string.Empty;
    public virtual ModuleType ModuleType => ModuleType.General;
    public virtual string Prefab => string.Empty;
    protected virtual int DeltaUpdate => int.MaxValue;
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

### DeltaUpdate
This changes the duration between `OnUpdate` calls. When set to `int.MaxValue`, update calls are disabled, so if you're using `OnUpdate` make sure to set this to a sensible number that corresponds to what your module is doing. This is done in milliseconds, so an update rate of once per second would be `1000`

### ModuleType
For grouping your module. This is more for organisation than anything else, but allows the user to filter modules a lot easier. If you think your module requires a new module type, feel free to make one.

# Section 2 - Attributes
Attributes of a module are the settings and outgoing parameters. They allow the user to customise any settings you require for your module, as well as the destination of OSC parameters.

Attributes get stored locally on a user's machine under their keys. There are a few notes on how the storage works:
- If a key is changed or removed, the user's value for the previous key is deleted
- If a new key is added, the default setting will be used
- If a user hasn't changed the default value of an attribute, and you change the default value, it will reflect on their end

To create attributes, you must call `CreateSetting()` and `CreateParameter()` inside the overridden `CreateAttributes()` method. Below is an example taken from the HypeRate module.

```c#
    public override void CreateAttributes()
    {
        CreateParameter<bool>(HeartrateParameter.Enabled, ParameterMode.Write, "VRCOSC/Heartrate/Enabled", "Whether this module is attempting to emit values");
        CreateParameter<float>(HeartrateParameter.Normalised, ParameterMode.Write, "VRCOSC/Heartrate/Normalised", "The heartrate value normalised to 60bpm");
        CreateParameter<float>(HeartrateParameter.Units, ParameterMode.Write, "VRCOSC/Heartrate/Units", "The units digit 0-9 mapped to a float");
        CreateParameter<float>(HeartrateParameter.Tens, ParameterMode.Write, "VRCOSC/Heartrate/Tens", "The tens digit 0-9 mapped to a float");
        CreateParameter<float>(HeartrateParameter.Hundreds, ParameterMode.Write, "VRCOSC/Heartrate/Hundreds", "The hundreds digit 0-9 mapped to a float");
    }
```

### Settings
A setting requires an Enum as a key. This can be any Enum, however it's recommended you create an Enum along the lines of `[ModuleName]Setting` to keep things organised.

Following that is the display name and description of the setting. These are cosmetic and only serve the purpose of describing what the setting does to the user. You have more space with the description that in the module metadata so this can be more in-depth.

Finally you define the default value of the setting. This _must_ be set, even if it's an empty string, or a false bool, as this tells the module what type the setting is.

### Settings Retrieval
You can access settings by calling the `GetSetting<T>()` method where `T` is the setting's type. This can be done in any of the events (defined below), and it will return the latest value of what the user entered. Settings are not editable at runtime and so you can guarantee that a setting will stay consistent during the duration of the module's uptime.

Setting retrieval can also be useful for metadata.

For example, `DeltaUpdate` can be changed using settings as that property is read on module start. Below is an example taken from the Clock module.

```c#
    protected override int DeltaUpdate => GetSetting<bool>(ClockSetting.SmoothSecond) ? 50 : 1000;
```

You could also set delta update directly from an integer setting if you wanted the user to have complete customisation.

```c#
    protected override int DeltaUpdate => GetSetting<int>(ExampleSetting.DeltaUpdate);
```

### Parameters
A parameter also requires an Enum as a key. This is recommended as `[ModuleName]Parameter`. The definition requires a parameter name and description, however the default value is always a string, as this is the default address the value of the parameter gets sent to. This means you do not have to define the `/avatar/parameters` prefix if you are sending the value to avatar parameters.

```c#
        CreateParameter<bool>(MediaParameter.Play, ParameterMode.ReadWrite, "VRCOSC/Media/Play", "True for playing. False for paused");
        CreateParameter<float>(MediaParameter.Volume, ParameterMode.ReadWrite, "VRCOSC/Media/Volume", "The volume of the process that is controlling the media", ActionMenu.Radial);
        CreateParameter<bool>(MediaParameter.Muted, ParameterMode.ReadWrite, "VRCOSC/Media/Muted", "True to mute. False to unmute");
        CreateParameter<int>(MediaParameter.Repeat, ParameterMode.ReadWrite, "VRCOSC/Media/Repeat", "0 for disabled. 1 for single. 2 for list");
        CreateParameter<bool>(MediaParameter.Shuffle, ParameterMode.ReadWrite, "VRCOSC/Media/Shuffle", "True for enabled. False for disabled");
        CreateParameter<bool>(MediaParameter.Next, ParameterMode.Read, "VRCOSC/Media/Next", "Becoming true causes the next track to play", ActionMenu.Button);
        CreateParameter<bool>(MediaParameter.Previous, ParameterMode.Read, "VRCOSC/Media/Previous", "Becoming true causes the previous track to play", ActionMenu.Button);
```

Above is how the `Media` module defines its parameters. Some parameters are able to write to and read from VRChat, others just read from VRChat. Those that have an ActionMenu pair (that isn't just a toggle) have an ActionMenu value set so that their respective methods (explained below) get called.

To handle incoming parameters, methods can be overridden. The top 3 get called with their respective types (for example, a registered button parameter will called the `OnBoolParameterReceived` method, but it will also called the `OnButtonPressed` method, giving you options.

```c#
    protected virtual void OnBoolParameterReceived(Enum key, bool value) { }
    protected virtual void OnIntParameterReceived(Enum key, int value) { }
    protected virtual void OnFloatParameterReceived(Enum key, float value) { }
    protected virtual void OnButtonPressed(Enum key) { }
    protected virtual void OnRadialPuppetChange(Enum key, float radialValue) { }
```

# Section 3 - Events
All modules come with default module events. These are separate from events that occur due to OSC. Each event can be accessed by overriding the base method.

Events can be accessed by overriding the `OnStart`, `OnUpdate`, `OnStop`, `OnAvatarChange`, and `OnPlayerStateUpdate` methods.

### Start
The Start event occurs whenever VRChat is started or a user manually started the modules. This is only called once on start so is the perfect place to do initial setup of anything your module may need to function, but which is dynamic at runtime.

### Update
The Update event occurs once right after the module is started, and then x amount of time later on repeat. The time is defined by the [DeltaUpdate](https://github.com/VolcanicArts/VRCOSC/wiki/Module-Creation#deltaupdate) property in the metadata.

### Stop
The Stop event occurs when all modules are stopped due to VRChat closing or a user manually stopping the modules. This is only called once on stop so can be used to clear any OSC parameters on a user's avatar and reset local module settings (if they aren't already set to a default in Start)

### Avatar Change
The avatar change methods occurs whenever a user enters a new avatar. This also occurs when a user loads into a world after starting the game. Bear in mind that if the user hasn't started VRCOSC before VRChat then you will not receive this event for the first avatar they load into.

### Player State Update
This is called whenever anything pertaining to the default VRChat parameters are updated, and are forwarded to the `Player` attribute. This allows you to read everything about the player's state in your module. You can also control the player from here using VRChat's OSC inputs.