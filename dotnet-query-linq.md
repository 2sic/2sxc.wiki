# Guide to Working with LINQ and 2sxc/EAV Data

In many cases you will want to sort, filter or group some data, or quickly check if any data was found. When using Razor or working in WebApi, this is best done with LINQ. This guide will assist you to get everything working.

## LINQ Basics

The way LINQ works is that the namespace `System.Linq` contains a bunch of [extension methods](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) like `.Count()`, `.Where(...)` and more. So to use LINQ you need to add a `@using` statement to razor or just `using` in a WebApi class. Here's a simple razor example:

```razor
@using System.Linq;
@{
var newestPosts = AsDynamic(App.Data["BlogPost"])
    .OrderByDescending(b => b.PublicationDate)
    .Take(3);
}
```

This demonstrates:

1. adding the `using` statement
1. getting all the _BlogPost_ items using `App.Data["BlogPost"]`
1. converting it to a list of `dynamic` objects which will allow the nice syntax using `AsDynamic(...)`
1. sorting these with newest on top using `.OrderByDescending(...)` on the property _PublicationDate_
1. keeping only the first 3 using `.Take(3)`
1. it also shows how placing the parts on separate lines makes the code easier to read

## Important: Working with LINQ and dynamic objects

### LINQ needs IEnumerable<...>
Before we continue, it's important that you really understand that LINQ commands are stored as [extension methods](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) of `IEnumerable<T>`. So this works:

```razor
@using System.Linq;
@{
  var list = new List<string> { "word", "word" };
  var x = list.First();
}
```

...whereas this does not:

```razor
@using System.Linq;
@{
  var y = 27.First();
}
```

This sounds obvious, but there's an important catch: if the compiler doesn't know that something is an `IEnumerable`, it will not even try to use the LINQ extension methods, because it doesn't know that it can. So let's look at that...

### LINQs Problems with dynamic objects #1
Here's an example that would fail:

```razor
@using System.Linq;
@{
  dynamic list = new List<string> { "word", "word" };
  var x = list.First();
}
```

The only difference to before is that _list_ ist now `dynamic`. It contains the same object, but the compiler doesn't treat it that way. In Razor, we use `dynamic` objects all the time, where we run into this problem. Here's an example which fails:

```razor
@using System.Linq;
@{
  var books = AsDynamic(App.Data["Books"]);
  var booksWithoutAuthors = books
    .Where(b => !b.Authors.Any());
}
```

Internally the _b.Authors_ returns a list of authors, but the compiler doesn't know this, since it's treated as a `dynamic` object. You would get an error. To solve this, we must tell the compiler that _b.Authors_ is an IEnumerable, like this:

```razor
@using System.Linq;
@using System.Collections.Generic;
@{
  var books = AsDynamic(App.Data["Books"]);
  var booksWithoutAuthors = books
    .Where(b => !(b.Authors as IEnumerable<dynamic>).Any());
}
```

But let's be honest - it's ugly, long and prone to typos. Especially in a complex query where you could have many of these. So we recommend to define a shorthand for it, like this:

```razor
@using System.Linq;
@using Dynlist = System.Collections.Generic.IEnumerable<dynamic>;
@{
  var books = AsDynamic(App.Data["Books"]);
  var booksWithoutAuthors = books
    .Where(b => !(b.Authors as Dynlist).Any());
}
```

### LINQs problem with dynamic objects #2

LINQ methods often have multiple signatures, meaning I can do either one of these:

```razor
@using System.Linq;
@{
  var list = new List<string> { "dog", "cat", "hound" };
  var x = list.Contains("dog");
  var y = list.Contains(w => w == "dog" || w == "hound");
}
```

So the call accepts an object (in this case "dog") or an [anonymous lambda function](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions) - which means this neat `w => w...` syntax. This causes problem with `dynamic` objects because the compiler doesn't know if it's an object or a function. So this would fail:

```razor
@using System.Linq;
@{
  dynamic weWant = "dog";
  var list = new List<string> { "dog", "cat", "hound" };
  var x = list.Contains(weWant);
}
```

To fix this, we must tell the compiler it's an object:

```razor
@using System.Linq;
@{
  dynamic weWant = "dog";
  var list = new List<string> { "dog", "cat", "hound" };
  var x = list.Contains(weWant as object);
}
```

The above example is a bit trivial to explain the problem, but here's a real life example, taken from the 2sxc razor tutorial:

```razor
@using System.Linq;
@using Dynlist = System.Collections.Generic.IEnumerable<dynamic>;
@{
  var persons = AsDynamic(App.Data["Persons"]);
  var books = AsDynamic(App.Data["Books"]);
  var booksWithAwardedAuthors = books
    .Where(b => (b.Authors as Dynlist)
      .SelectMany(a => a.Awards as Dynlist)
      .Any()
    );
  var otherBooks = books
    .Where(b => !(booksWithAwardedAuthors as Dynlist)
      .Contains(b as object)
    );
}
```

### LINQs problem with dynamic object #3

The last bit has to do with how `dynamic` objects are built, since they are usually wrapper-objects to help write nicer template code. As wrappers, they are different objects every time. This shows the problem:

```razor
@using System.Linq;
@using Dynlist = System.Collections.Generic.IEnumerable<dynamic>;
@{
  // this is just the data object, "@bookData.Author" wouldn't work
  var bookData1 = App.Data["Books"].First();
  var bookData2 = App.Data["Books"].First();

  // this is now a dynamic object, allowing @bookDyn1.Author"
  var bookDyn1 = AsDynamic(bookData1);
  var bookDyn2 = AsDynamic(bookData2);

  var dataIsSame = bookData1 == bookData2; // true
  var dynIsSame = bookDyn1 == bookDyn2; // false before 2sxc 9.42
}
```

This doesn't sound like a big deal, but it is. Look at this code from the example above:

```razor
  var otherBooks = books
    .Where(b => !(booksWithAwardedAuthors as Dynlist)
      .Contains(b as object)
    );
```

The `.Contains(...)` clause receives a variable `b` which is actually the dynamic wrapper, and will _not_ be the same as the dynamic wrapper of dynamic wrappers given in `booksWithAwardedAuthors`. So contains would always say "nope, didn't find it".

Solving the comparison / equality problem requires the underlying wrapper object to tell the .net framework, that `==`, `!=` and a few internal methods must work differently. 2sxc 9.42 does this, so the above code would actually work in 2sxc 9.42, but not in previous versions. If another system gives you `dynamic` objects, you will probably have to write it like this:

```razor
  // this example is for non-2sxc objects or 2sxc before 9.42
  var otherBooks = books
    .Where(b => !(booksWithAwardedAuthors as Dynlist)
      .Contains(bookWithAward => bookWithAward != null && bookWithAward.SomeProperty == b.SomeProperty)
    );
```

### LINQs problem with boolean null-objects

In many cases, dynamic objects could have a property like `Show` which could be a boolean, but it could also be `null`. So this could cause an error:

```razor
var show = links.Where(x => x.Show);
```

To fix this, the easiest way is to really compare it with `true` or `false` as you want, each way will result in treating the `null` as the opposite (so you decide if null should be yes or no):

```razor
@using System.Linq;
@using Dynlist = System.Collections.Generic.IEnumerable<dynamic>;
Dynlist list;
list = links.Where(x => x.Show == true);  // take true, skip false & null
list = links.Where(x => x.Show != true);  // take false & null, skip true
list = links.Where(x => x.Show == false); // take false, skip true & null
list = links.Where(x => x.Show != false); // take true & null, skip false
list = links.Where(x => x.Show == null);  // take null, skip true & false
```



## Querying Data and Data Sources with code and LINQ
The following (extension) methods can be used on lists from 2sxc data streams (they all inherit from types implementing [IEnumerable](https://msdn.microsoft.com/de-de/library/system.collections.ienumerable(v=vs.110).aspx)):
* [.Where()](#where) - filter a list (IEnumerable) based on a specific criteria
* [.Any()](#any) - returns true if any of the elements matches a criteria
* [.OrderBy() / .OrderByDescending()](#orderby--orderbydescending) - order a list (IEnumerable) by a specific field
* [.First() / .Last()](#first--last) - get first or last element in the list
* [.Select()](#select) - transform list into a new list, selecting specific field(s)
* [.Take() / .Skip()](#take--skip) - paging functions
* [.Count()](#count) - count number of elements
* [.IndexOf()](#indexof) - find index of a specific element in the list

## Where
Filter a list (IEnumerable) based on a criteria.

Example: Basic filter of a list by string

```C#
var items = AsDynamic(Data["Default"]);
items = items.Where(p => p.Name == "Chuck Norris");
// items now contains only items which have "Chuck Norris" as name property
```

## Any
Returns true if any of the elements matches a criteria.

```C#
var items = AsDynamic(Data["Default"]);
var containsChuckNorris = items.Any(p => p.Name == "Chuck Norris");
// if containsChuckNorris is true, at least one element has name "Chuck Norris"
```

Here's another Any - to see if a relationship contains something. It's a bit more complex, because Razor needs to know what it's working with:

```c#
// filter - keep only those that have this Category
// note that the compare must run on the EntityId because of object wrapping/unwrapping
    postsToShow = postsToShow
        .Where(p => (p.Categories as List<dynamic>)
            .Any(c => c.EntityId == ListContent.Category[0].EntityId))

```

## OrderBy / OrderByDescending
Order a list (IEnumerable) by a specific field.

```C#
var items = AsDynamic(Data["Default"]);
items = items.OrderBy(p => p.Name);
// items are now ordered by property "Name"
```

## First / Last
Get first or last element of the list.

```C#
var items = AsDynamic(Data["Default"]);
var first = items.First(); // contains the first element
var last = items.Last(); // contains the last element
```

## Select
Transform list into a new list, selecting only specified field(s).

```C#
var items = AsDynamic(Data["Default"]);
var names = items.Select(p => p.Name); // names is a list of all names
```

## Take / Skip
Paging functions: Take only n elements, skip m elements

```C#
var items = AsDynamic(Data["Default"]);
items = items.Skip(10).Take(10); // Skips the first 10 elements and select only 10
```

## Count
Count number of elements in a list.

```C#
var items = AsDynamic(Data["Default"]);
var count = items.Count(); // contains the number of elements in the list
```

## IndexOf
Find index of a specific element in the list.

```C#
@{
    var items = AsDynamic(Data["Default"]);
}
@foreach(var item in items) {
    <h1>Item number @items.IndexOf(item)</h1>
}
```