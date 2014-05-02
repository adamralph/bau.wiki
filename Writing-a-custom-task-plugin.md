Modularity is a fundamental aspect of the design of Bau. The core Bau library is as small as possible. It's plugins that add colour to the show.

The following example is pretty much the simplest custom task plugin you could write.
### Bau.Greeter Task Plugin
```C#
namespace Bau.Greeter
{
    using ScriptCs.Contracts;

    // first, the custom task itself
    public class GreeterTask : Task
    {
        public string Greeting { get; set; }

        public override void Execute()
        {
            base.Execute();
            System.Console.WriteLine(this.Greeting);
        }
    }

    // next, an extension method for IBauPack which gives access to our custom task
    public static class Plugin
    {
        public static IBauPack<GreeterTask> Greeter(this IBauPack bau, string name = BauPack.DefaultTask)
        {
            return new BauPack<GreeterTask>(bau, name);
        }
    }

    // lastly, some boiler plate to allow scriptcs to bootstrap the plugin
    public class Pack : ScriptPack<BauGreeter>
    {
        public override void Initialize(IScriptPackSession session)
        {
            session.ImportNamespace(this.GetType().Namespace);
            this.Context = new BauGreeter();
        }
    }

    public class BauGreeter : IScriptPackContext
    {
    }
}
```
### Usage
```C#
// baufile.csx
Require<BauPack>().Greeter().Do(g => g.Greeting = "Hello world!").Execute();
```
Execute `scriptcs baufile.csx`.