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

# Building
You can use any solution for building & running tests. But you also should care about other supported platforms. To check if tour changes do not harmed other projects you can:
* run `.\Source\compile.cmd` - builds .Net 4, .Net 4.5, .Net WS
* run `dotnet build` - in Root folder to build .Net Core 
## Different platforms support
Because of compiling for different platforms we do use:
* Conditional compilation. Different projects & configurations define compilation symbols:
  * FW4 - .Net 4.0 compatibility level
  * SILVERLIGHT - Silverlight compatibility level
  * NETFX_CORE - Windows Store 8 compatibility level
  * NOASYNC - async is not supported 
  * NETSTANDARD - .Net Core (netstandard1.6) compatibility level
* Exclude files from builds - some files are excluded from builds in projects, corresponding to target framework
* Implementing non excising classes and enums. There are some under `.\Source\Compatibility` folder.
## Run tests
NUnit is used as unit testing framework. Most tests are run for all supported databases, and written in same pattern:
```cs
[TestFixture]
public class Test: TestBase // TestBase - base class, provides base methods & object data sources
{
    // DataContextSourceAttribute - implements Nunit ITestBuilder and provides context values to test
    [Test, DataContextSource]
    public void Test(string context)
    {
        // TestBase.GetDataContext - creates new IDataContext, supports creating WCF client & server
        using(var db = GetDataContext(context))
        {
            // Here is the most interesting
            // this.Person - list of persons, corresponding Person table in databases (derived from TestBase)
            // db.Person - database table
            // So test checks that LINQ to Objects query produces the same result as executed database query
            AreEqual(this.Person.Where(_ => _.Name == "John"), db.Person.Where(_ => _.Name == "John"));
        }
    }

}
```