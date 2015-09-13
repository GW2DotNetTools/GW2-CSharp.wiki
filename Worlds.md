```C#
// Get a single world.
World pikenSquare = GW2Api.Worlds.GetWorldById(2012);

// Get multiple worlds with language.
IEnumerable<World> worlds = GW2Api.Worlds.GetWorldById(RequestedLanguage.fr, 1001, 2012);

// Get all worlds.
IEnumerable<World> allWorlds = GW2Api.Worlds.GetAllWorlds();
```