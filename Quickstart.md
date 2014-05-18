### Windows
*Assumes you have installed [scriptcs](http://chocolatey.org/packages/ScriptCs)*
* <kbd>Win</kbd>+<kbd>R</kbd>
* `cmd`
* `mkdir hello`
* `cd hello`
* `scriptcs -install bau -pre`
* `copy con baufile.csx`
* `Require<Bau>().Do(() => Console.WriteLine("Hello World!")).Execute();`
* <kbd>Ctrl</kbd>+<kbd>Z</kbd>
* <kbd>Enter</kbd>
* `scriptcs baufile.csx`

For more information, see the [[Documentation]] and [Samples](https://github.com/bau-build/bau/tree/dev/src/samples).