### Windows
*Assumes you have installed [scriptcs](http://chocolatey.org/packages/ScriptCs)*
* Win+R
* `cmd`
* `mkdir hello`
* `cd hello`
* `scriptcs -install bau -pre`
* `copy con baufile.csx`
* `Require<Bau>().Do(() => Console.WriteLine("Hello World!")).Execute();`
* Ctrl+Z, Enter
* `scriptcs baufile.csx`

For more information, see the [[Documentation]] and [Samples](https://github.com/bau-build/bau/tree/dev/src/samples).