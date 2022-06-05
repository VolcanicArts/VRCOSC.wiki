# Creating a Module
The README provides basic details on how to create a module, and links to other modules that have been created. This page goes more in-depth and explains what each section is specifically doing.

# Section 0 - Class name
The class name when creating a module must explicitly be the title of the module plus `Module`. This is to differentiate the class from anything else that may be inside the framework.

This class name is used when saving data, so if this class name is changed at any point, user data will not be read from storage and they will need to redefine all the settings and parameters they may have customised. It is vital this does not get changed, so choose a name that best fits the module's purpose.

# Section 1 - Metadata
All modules are provided with a set of properties to override which define the metadata of the module.

```c#
    public virtual string Title => string.Empty;
    public virtual string Description => string.Empty;
    public virtual string Author => string.Empty;
    public virtual double DeltaUpdate => double.PositiveInfinity;
    public virtual Colour4 Colour => Colour4.Black;
    public virtual ModuleType Type => ModuleType.General;
    public virtual bool Experimental => false;
```

Above is the metadata defined for a default module. Note that these are default settings and are already defined for you if you don't need to override one or more of the properties.

### Title
The title of the module is what's shown to the user. This can be different from the class name explained before, but in practise it should match as to not cause confusion.

### Description
A customisable description of your module. Keep this short, it gets displayed on the module card in the GUI.

### Author
Your name. Can be your real name, online pseudonym, though we suggest it be your GitHub username.

### DeltaUpdate
This changes the duration between `OnUpdate()` calls. When set to positive infinity, update calls are disabled, so if you're using `OnUpdate()` make sure to set this to a sensible number that corresponds to what your module is doing.

### Colour
This is purely for GUI purposes, and is the colour that gets displayed. This can be any colour you like, though having it correspond to what your module is doing is preferred (for example, the Spotify module is Spotify green). Darker colours work better, though any colour can be used and darkened. The `Colour4` class or `VRCOSCColour` should be used here.

### Type
For grouping your module. This is more for organisation than anything else, but allows the user to filter modules a lot easier. If you think your module requires a new module type, feel free to make one.

### Experimental
This shouldn't really be touched by anyone that is PRing a new module. It simply defines if a module is deemed experimental. However, new modules that haven't been extensively tested or don't have a defined purpose will usually have `Experimental` set to true, so you can set that to true if you wish.