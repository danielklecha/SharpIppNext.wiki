# IPP client examples

## [Print-Job](https://datatracker.ietf.org/doc/html/rfc2911#section-3.2.1)

```csharp
await using var stream = File.Open(@"c:\file.pdf", FileMode.Open);
var printerUri = new Uri("ipp://192.168.0.1:631");
var request = new PrintJobRequest
{
    PrinterUri = printer,
    Document = stream,
    DocumentAttributes = new DocumentAttributes
    {
        DocumentName = "Document Name",
        DocumentFormat = "application/octet-stream",
        Compression = Compression.None,
        DocumentNaturalLanguage = "en",
    },
    NewJobAttributes = new NewJobAttributes
    {
        Copies = 1,
        MultipleDocumentHandling = MultipleDocumentHandling.SeparateDocumentsCollatedCopies,
        JobName = "Test Job",
        IppAttributeFidelity = false,
        Finishings = Finishings.None,
        PageRanges = new[] { new SharpIpp.Protocol.Models.Range( 1, 1 ) },
        Sides = Sides.OneSided,
        NumberUp = 1,
        OrientationRequested = Orientation.Portrait,
        PrinterResolution = new Resolution( 600, 600, ResolutionUnit.DotsPerInch ),
        PrintQuality = PrintQuality.Normal
    }
};
var response = await client.PrintJobAsync(request);
```

## Custom operation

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