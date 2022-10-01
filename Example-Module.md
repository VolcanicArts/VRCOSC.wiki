```csharp
public class MyExampleModule : Module
{
    public override string Title => "My Example Module";
    public override string Description => "A module that is an example";
    public override string Author => "VolcanicArts";
    public override ColourInfo Colour => Colour4.White;
    public override ModuleType ModuleType => ModuleType.General;

    protected override void CreateAttributes()
    {
        CreateSetting(ExampleSetting.MySetting, "My Setting", "An example setting", false);

        RegisterButtonInput(ExampleInputParameter.MyInputParameter);

        CreateOutgoingParameter(ExampleOutputParameter.MyOutputParameter, "My Output Parameter", "An example output parameter", "/avatar/parameters/MyOutputParameter");
    }

    protected override void OnStart()
    {
        Terminal.Log("My module has started!");
    }

    protected override void OnButtonPressed(Enum key)
    {
        if (key == ExampleInputParameter.MyInputParameter && GetSetting<bool>(ExampleSetting.MySetting))
        {
            Terminal.Log("MyInputParameter was pressed and MyExampleSetting is true!")
            SendParameter(ExampleOutputParameter.MyOutputParameter, true);
        }
    }

    protected override void OnStop()
    {
        Terminal.Log("My module has stopped!");
    }

    private enum ExampleSetting
    {
        MySetting
    }

    private enum ExampleInputParameter
    {
        MyInputParameter
    }

    private enum ExampleOutputParameter
    {
        MyOutputParameter
    }
}
```