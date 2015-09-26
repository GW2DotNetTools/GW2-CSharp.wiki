```C#
// Get a single RessourceFiles.
RessourceFile ressourceFile = GW2Api.V2.RessourceFiles.Get("map_heropoint");

// Get multiple RessourceFiles.
IEnumerable<RessourceFile> ressourceFiles = GW2Api.V2.RessourceFiles.GetMultiple("map_heropoint", "wvw_battles_hollow_green");

// Get all RessourceFiles.
IEnumerable<RessourceFile> ressourceFiles = GW2Api.V2.RessourceFiles.GetAll();
```