# Development rules and regulations, code style
Follow this [document](https://github.com/linq2db/linq2db/files/1056002/Development.rules.and.regulations.docx)

# Project structure description
## linq2db
Solution & folder structure
```
.\ //Root folder
.\Data // Contains fileserver databases & scripts for creating & initializing test databases
.\NuGet // Stuff for nuget package, readme.txt
.\Redist // Redistributable binaries unavailable in nugget
.\Source // Source
.\Tests // Unit tests stuff
.\Tests\FSharp // F# models & tests
.\Tests\Linq // All unit tests
.\Tests\Model // Models for tests
.\Tests\TestApp // Test application
.\Tests\Tests.NetCore // Obsolete, needed due to some VS2015 problems with building & running Core tests
.\Tests\VisualBasic //Visual Basic models & tests
```
Solutions:
* `.\linq2db.4.5.sln` - VS2015/2017 solution, .Net 4.5 (NO SL & WS projects)
* `.\linq2db.sln` - VS2015 solution, .Net 4.5, SL, WS projects
* `.\linq2db.core.sln` - VS2015 solution, .Net Core projects

Projects:
* `.\Source\LinqToDB.csproj` - .Net 4.5 
* `.\Source\LinqToDB.Silverlight.4.csproj` - SL 4
* `.\Source\LinqToDB.Silverlight.5.csproj` - SL 5
* `.\Source\LinqToDB.WindowsStore.csproj` - WS 8
* `.\Source\LinqToDB.xproj` & `.\Source\project.json` - VS2015 .Net Core project


