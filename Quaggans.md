```C#
// Get a single quaggan.
Quaggan cakeQuaggan = GW2Api.V2.Quaggans.GetQuaggan("cake");

// Get a quaggan image
Bitmap cakeQuagganImage = GW2Api.V2.Quaggans.GetQuaggan("cake").GetImage();

// Get all quaggans.
IEnumerable<Lazy<Quaggan>> quaggans = GW2Api.V2.Quaggans.GetAllQuaggans();
```