### Windows
* Win+R
* `cmd`
* `mkdir hello`
* `cd hello`
* `scriptcs -install bau -pre`
* `copy con baufile.csx`
* `Require<BauPack>().Do(() => Console.WriteLine("Hello World!")).Execute();`
* Ctrl+Z, Enter
* `scriptcs baufile.csx`
```