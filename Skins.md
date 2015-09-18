```C#
// Get all skins
Dictionary<int, Lazy<Skin>> skins = GW2Api.V2.Skins.GetAllSkins();
Skin adeptHelm = skins[263].Value;

// Get specific skin in specific language
Skin skin = GW2Api.V2.Skins.GetSkinById(1, RequestedLanguage.De)
```