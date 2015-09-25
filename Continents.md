```C#
// Get all continents
IEnumerable<Continent> continents = GW2Api.V2.Continents.GetAll();

// Get a specific continent
Continent continent = GW2Api.V2.Continents.GetById(1);
```