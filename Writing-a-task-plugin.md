Modularity is a fundamental aspect of the design of Bau. The core Bau library is as small as possible. It's plugins that add colour to the show.

### HelloWorld
The following example is pretty much the simplest task plugin you could write.
##### Plugin
```C#
public class HelloWorld : Bau.Task
{
    protected override void OnActionsExecuted()
    {
        System.Console.WriteLine("Hello world!");
    }
}
```
##### Usage
```C#
// baufile.csx
Require<BauPack>().Task<HelloWorld>().Execute();
```
Execute `scriptcs baufile.csx`.

### Greeter
Here's a *slightly* more advanced example which has properties which can be set in the `Action` defined in the `Do()` for the task, and an extension method `Greeter()` providing direct access to the plugin without having to use the generic syntax `Task<Greeter>()`.
##### Plugin
```C#
namespace BauGreeter
{
    using Bau;

    public class Greeter : Task
    {
        public string Greeting { get; set; }

        protected override void OnActionsExecuted()
        {
            System.Console.WriteLine(this.Greeting);
        }
    }

    public static class Plugin
    {
        public static IBauPack<Greeter> Greeter(this IBauPack bau, string name = BauPack.DefaultTask)
        {
            return new BauPack<Greeter>(bau, name);
        }
    }
}
```
##### Usage
```C#
// baufile.csx
Require<BauPack>().Greeter().Do(g => g.Greeting = "Hello world!").Execute();
```
Execute `scriptcs baufile.csx`.
