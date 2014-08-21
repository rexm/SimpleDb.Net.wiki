## 1. Install SimpleDb.Net from NuGet

    nuget install SimpleDb.NET

## 2. Set up AWS

If you don't already have an Amazon Web Services account, [sign up for free](https://aws.amazon.com).

[Get your public and private API keys](https://console.aws.amazon.com/iam/home?nc1=h_m_sc#security_credential) - you need both for SimpleDB.Net to make the API calls. Be sure to keep them safe!

## 3. Start working with your data!

SimpleDb.NET doesn't require any configuration. To begin using it, just call `SimpleDbContext.Create`:

```C#
using(var simpleDb = SimpleDbContext.Create("publicKey", "privateKey"))
{
  var items = from item in simpleDb.Domains["myDomain"].Items
              where item["Status"] == "Hot" && item["LastUpdated"] > DateTime.Now.AddDays(-1)
              orderby item => item["LastUpdated"] descending
              select item;
    
  foreach(var item in items)
  {
    Console.WriteLine(item["MyOtherAttribute"]);
  }
}
```