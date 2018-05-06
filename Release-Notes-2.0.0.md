LINQ To DB 2.0 contains a lot of major changes, new features and fixes. Below is the list of most important changes.

# Breaking Changes (are they really breaking? it depends)

### Changes to target frameworks
Version 2.0 drops support for legacy frameworks: net4.0, silverlight, windows8 store.
List of supported targets now includes:
- net45
- netstandard1.6
- netstandard2.0
- netcoreapp2.0

Also you can notice that now linq2db nuget package supports all those thargets and you don't need to use linq2db.core package if you want to target .net core projects. This package is now deprecated and will not be updated anymore.

Who will be affected by this change:
- People that used deprecated frameworks. They should continue use 1.x version or migrate their projects.
- Users of linq2db.core package. They should update their nuget references to use linq2db package.

### Default enumeration mapping behavior changes for text columns
Starting from version 2.0, LINQ To DB will use ToString() method to create database value for enums, mapped to text column. Prior versions used numeric representation of enumeration value, converted to string.

How to find out if I'm affected by this change?
You are affected if you have text columns mapped to enumeration without explicit mappings specified for fields.
See following example:
```cs
// enums like that are not affected, because they have explicit mappings from enum fields to database values
public enum GoodEnum
{
    [MapValue("1")]
    First,
    [MapValue("Second")]
    Second
}

// enums like that will change their behavior
public enum BadEnum
{
    // v1.x: "0" used as a database value 
    // v2: "First" used as a database value
    First,
    // v1.x: "1" used as a database value 
    // v2: "Second" used as a database value
    Second
}
```

We want to say that it is generally bad idea to have no explicit enumeration field mappings as you depend on library behavior which could change and change to enumeration (adding/removing/reordering fields) could lead to mapped value change.

#### I'm affected. What should I do?
First of all you can re-enable old behavior using following configuration flag:
```cs
Configuration.UseEnumValueNameForStringColumns = false;
```
But we recommend to add explicit mappings to your enumeration.