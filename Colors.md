```C#
// Get a single color.
Color skyColor = GW2Api.V2.Colors.GetById(10);

// Get a single color in a specific language.
RequestedLanguage language = RequestedLanguage.de;
Color skyColor = GW2Api.V2.Colors.GetById(10, language);

// Get all colors.
Dictionary<int, Lazy<Color>> allColors = GW2Api.V2.Colors.GetAll();

// Colors will be loaded once they are needed.
Color skyColor = allColors[10].Value;
```