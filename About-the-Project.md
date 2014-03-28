##Goals
The goals of SimpleDB.Net are:
- Surface 100% of SimpleDB's capabilities through an easy, "just works" .NET API - no falling back to "low-level" REST for some operations.
- Provide robust LINQ querying and session-based change tracking - similar to Entity Framework.
- Good or better performance compared to rolling your own AWS REST calls from your app.
- No dependencies on third-party libraries (including the AWS SDK).
- Platform-independence: basically, run anywhere Mono can run. Currently, first-tier supported platforms are:
  - Windows
  - OS X
  - Ubuntu


##How to Contribute
First, open an issue.

Before you submit a PR, make sure you've read the Coding Guidelines.

###Coding Guidelines

####Leave Unit Tests Better Than You Found Them
Any time functionality is changed or added, make sure the before and after are unit-tested:

1. Identify the code to change
2. Write tests for the code as-is (if possible)
3. Change the code
  - Update tests if necessary

####Follow The Existing Style
When in doubt, follow the existing coding style. It might not be the best, but that's OK - consistency is most important. That way when we do decide the best coding style, it'll be easy to switch!

A few notes on coding styles:
- Spaces, not tabs (4 to be exact)
- Unix line breaks (Visual Studio might complain; it'll survive ;) )
- Long, fully descriptive names.

####Public API Design Considerations
The public API is very carefully curated. When adding anything new, start with the most limited access modifier - `private`, and promote as needed. But stop before making something `public`:
>`public` is a contract with everyone who will ever use this library, from now until the end of time. It is a promise that the routines will always work as expected.
If we're not prepared to make that promise, it shouldn't be public.

Of course, the public API should also be exclusively SimpleDB-centric.

##History
SimpleDB.Net started in 2009 as a personal exercise by [@rexm](https://github.com/rexm) to learn how to build a LINQ-to-something provider. Amazon had just launched SimpleDB and it seemed like a natural fit.

It was absorbed by a short-lived startup called Cucumber, which was using SimpleDB for some products under development - hence the `Cucumber` project namespace. Rex and colleagues at Cucumber continued to refine & mature it to meet their own needs. After Cucumber dissolved, it sat on the shelf until early 2013, when some colleagues expressed interest in [.NET expression trees](http://msdn.microsoft.com/en-us/library/bb397951.aspx). A weekend of cleanup and minor refactoring (Amazon had dropped SOAP support by that time, for example), it landed on GitHub.