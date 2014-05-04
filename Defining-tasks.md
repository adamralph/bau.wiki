```C#
// baufile.csx
//
// usage:
//   scriptcs -install Bau -pre
//   scriptcs baufile.csx
//
// inspired by on http://jasonseifer.com/2010/04/06/rake-tutorial
Require<BauPack>()
    .DependsOn("groom_myself", "walk_dog")
.Task("turn_off_alarm")
    .Do(() => Console.WriteLine("Turned off alarm. Would have liked 5 more minutes, though."))
.Task("make_coffee")
    .DependsOn("turn_off_alarm")
    .Do(() => Console.WriteLine("Made coffee."))
.Task("groom_myself")
    .DependsOn("make_coffee")
    .Do(() =>
    {
        Console.WriteLine("Brushed teeth.");
        Console.WriteLine("Showered.");
        Console.WriteLine("Shaved.");
    })
.Task("walk_dog")
    .DependsOn("make_coffee")
    .Do(() => Console.WriteLine("Walked the dog."))
.Execute();
```
TIP: you can write **any C# you like** in your baufile. The scriptcs [#load](https://github.com/scriptcs/scriptcs/wiki/Writing-a-script#loading-referenced-scripts) and [#r](https://github.com/scriptcs/scriptcs/wiki/Writing-a-script#referencing-assemblies) features are both supported for loading scripts and referencing assemblies.
