```C#
// Get a currency.
Currency gem = GW2Api.V2.Currencies.GetCurrency(CurrencyArt.Gem);

// Get a currency in a specific language.
RequestedLanguage language = RequestedLanguage.de;
Currency gem = GW2Api.V2.Currencies.GetCurrency(CurrencyArt.Gem, language);
```