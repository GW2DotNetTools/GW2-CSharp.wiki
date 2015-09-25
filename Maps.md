```C#
// Get all maps.
IEnumerable<Lazy<Map>> maps = GW2Api.V2.Maps.GetAll();

// Get specific map with language.
Map map = GW2Api.V2.Maps.GetById(50, RequestedLanguage.De);
```