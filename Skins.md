```C#
// Get all skins
Dictionary<int, Lazy<Skin>> skins = GW2Api.V2.Skins.GetAll();
Skin adeptHelm = skins[263].Value;

// Get specific skin in specific language
Skin skin = GW2Api.V2.Skins.GetById(1, RequestedLanguage.De)
```