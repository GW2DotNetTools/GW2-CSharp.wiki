```C#
// Get recent games
string token = "58751B23-07DA-AB49-A5DE-0DBC9BA6C79ECCDE107E-2785-4296-BAEF-64AD20580F8A";
IEnumerable<PvpGame> games = GW2Api.V2.PvpGame.GetRecent(token);
```