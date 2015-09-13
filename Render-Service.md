```C#
// Get a rendered Icon.
const string signature = "943538394A94A491C8632FBEF6203C2013443555";
const string fileId = "102478";
Bitmap bitmap = RenderService.GetImage(signature, fileId, FileFormat.png);
```