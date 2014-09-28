## 1. Install SimpleDb.Net from NuGet

    nuget install SimpleDb.NET

## 2. Set up AWS

If you don't already have an Amazon Web Services account, [sign up for free](https://aws.amazon.com).

[Get your public and private API keys](https://console.aws.amazon.com/iam/home?nc1=h_m_sc#security_credential) - you need both for SimpleDB.Net to make the API calls. *Be sure to keep them safe!*

## 3. Start working with your data!

SimpleDb.NET doesn't require any configuration. To begin using it, just call `SimpleDbContext.Create`:

```C#
using(var simpleDb = SimpleDbContext.Create("publicKey", "privateKey"))
{

  // Create a Domain
  var myFirstDomain = simpleDb.Domains.Add("MyFirstDomain");

  // Add some items to our domain
  myFirstDomain.Items.Add("MyFirstItem", new Dictionary<string, SimpleDbAttributeValue> {
    { "ProductName", "Cheese" },
    { "Price", 3.45 }
  });
  myFirstDomain.Items.Add("MySecondItem", new Dictionary<string, SimpleDbAttributeValue> {
    { "ProductName", "Crackers" },
    { "Price", 1.99 }
  });

  // Call Submit so our new items actually get sent and saved to AWS
  simpleDb.SubmitChanges();

  // Query our domain for items with a price higher than 2
  var expensiveItems = from item in simpleDb.Domains["MyFirstDomain"].Items
              where item["Price"] > 2
              orderby item => item["Price"] descending
              select item;
    
  // Delete everything to clean up
  myFirstDomain.Delete();
}
```

Check out the [Technical Docs](https://github.com/rexm/SimpleDb.Net/wiki/Technical-Docs) to get a complete API reference.