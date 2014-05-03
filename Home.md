![Bau](https://raw.githubusercontent.com/bau-build/bau/dev/assets/bau.128.png)

**Note: Bau is currently in early alpha and breaking changes may be introduced at any time.**

### TL;DR
[[Quickstart]]

### About Bau
Bau is a C# task runner. It's built as a [scriptcs](http://scriptcs.net/) [script pack](https://github.com/scriptcs/scriptcs/wiki/Script-Packs-master-list#bau) and is inspired by [Rake](http://rake.rubyforge.org/), [Grunt](http://gruntjs.com/) and [gulp](http://gulpjs.com/).

Bau itself is a small core package which simply allows the definition of tasks (wrappers around `System.Action`), dependencies between tasks and the execution of those tasks.

Custom tasks are provided by [[plugins]].

* [[Quickstart]]
* [[Documentation]]
* [[Plugins]]
* [Samples](https://github.com/bau-build/bau/tree/dev/src/samples)
* [[Contributors]]