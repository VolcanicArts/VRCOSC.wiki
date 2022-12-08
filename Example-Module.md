```csharp
public class MyExampleModule : Module
{
    public override string Title => "My Example Module";
    public override string Description => "A module that is an example";
    public override string Author => "VolcanicArts";
    public override ModuleType ModuleType => ModuleType.General;

    protected override void CreateAttributes()
    {
        CreateSetting(ExampleSetting.MySetting, "My Setting", "An example setting", false);

        CreateParameter<bool>(ExampleParameter.MyParameter, "VRCOSC/My/Example/Parameter", "An example output parameter", ActionMenu.Button);
    }

    protected override void OnStart()
    {
        Terminal.Log("My module has started!");
    }

    protected override void OnButtonPressed(Enum key)
    {
        if (key == ExampleParameter.MyParameter && GetSetting<bool>(ExampleSetting.MySetting))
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

    private enum ExampleParameter
    {
        MyParameter
    }
}
```