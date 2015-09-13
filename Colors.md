```C#
// Getting a single color.
Color skyColor = GW2Api.Colors.GetColorById(10);


// Getting all colors.
Dictionary<int, Lazy<Color>> allColors = GW2Api.Colors.GetAllColors();

// Colors will be loaded once they are needed.
Color skyColor = allColors[10].Value;
```