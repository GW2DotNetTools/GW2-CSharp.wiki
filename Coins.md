```C#
// Get the value of coins in gems
Coin coin = GW2Api.V2.Exchanges.GetCoin(new Money(10000)); //Raw API money
Coin coin = GW2Api.V2.Exchanges.GetCoin(new Money(10, 50, 2)); //2g 50s 10c
```