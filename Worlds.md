```C#
// Get a single world.
World pikenSquare = GW2Api.V2.Worlds.GetWorldById(2012);

// Get multiple worlds with language.
RequestedLanguage language = RequestedLanguage.de;
IEnumerable<World> worlds = GW2Api.V2.Worlds.GetWorldById(language, 1001, 2012);

// Get all worlds.
IEnumerable<World> allWorlds = GW2Api.V2.Worlds.GetAllWorlds();
```