Use the method `CustomOperationAsync` to send fully customizable requests to your printer.

```csharp
var request = new IppRequestMessage
{
    RequestId = 1,
    IppOperation = (IppOperation)0x000A,
    Version = IppVersion.V11
};
request.OperationAttributes.AddRange(
    new []
    {
        new IppAttribute(Tag.Charset, "attributes-charset", "utf-8"),
        new IppAttribute(Tag.NaturalLanguage, "attributes-natural-language", "en"),
        new IppAttribute(Tag.NameWithoutLanguage, "requesting-user-name", "test"),
        new IppAttribute(Tag.Uri, "printer-uri", "ipp://localhost:631"),
        new IppAttribute(Tag.Integer, "job-id", 1),
    });
client.CustomOperationAsync("ipp://localhost:631", request);
```