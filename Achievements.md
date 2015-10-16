```C#
// Get a single achievement.
Achievement achievement = GW2Api.V2.Achievements.Get(10);

// Get a single achievement in a specific language.
RequestedLanguage language = RequestedLanguage.de;
Achievement achievement = GW2Api.V2.Colors.GetById(10, language);

// Get all achievements.
Dictionary<int, Lazy<Achievement>> allAchievements = GW2Api.V2.Achievements.GetAll();

// Get multiple achievements.
RequestedLanguage language = RequestedLanguage.de;
Dictionary<int, Lazy<Achievement>> multipleAchievements = GW2Api.V2.Achievements.GetMultiple(language, 10, 20, 40);
```