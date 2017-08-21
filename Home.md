# Welcome

If you want to change and improve this solution, go ahead and try:

```
$ git clone https://ademcatamak@bitbucket.org/ademcatamak/rapidlogger.git
```
## General Info

*Install-Package RapidLogger*

Project can be installed over Nuget or over Packege Manager Console with command above. If you give decision about use this package, you have to know that, startup project framework must be bigger than .Net 4.5, and this project expect RapidLogger.NlogAdapter or RapidLogger.Log4NetAdapter.

This project (package) does not contains more features than Log4Net or any other logging package. This package meet some of my needs.

* When package after downloaded, you can use directly. Do not need to configuration (Only File and Console Logger can be used without Configuration)
* Logging operation can be performed sync (Debug, Error, Info etc.) or async (DebugAsync, ErrorAsync etc.)
* You can log Console, File, Db at the same time.
* You can append your own logger class also.
* If you want to use logger with DI (any IoC Container), package contains neccessary *Interfaces* for you.

"[Usage](https://bitbucket.org/ademcatamak/rapidlogger/wiki/Usage)" page contains example and code snippet. You can check it.