```csharp
using SharpIpp;
using SharpIpp.Exceptions;
using SharpIpp.Models;
using SharpIpp.Protocol;
using SharpIpp.Protocol.Models;
using System.Text.Json;
using System.Text.Json.Serialization;

var filePath = @"C:\example.pdf";
var uriString = "ipp://127.0.0.1:631";
using var httpClient = new HttpClient(new HttpClientHandler
{
    ServerCertificateCustomValidationCallback = (message, cert, chain, errors) => true
});
var client = new SharpIppClient(httpClient, new IppProtocol());
var options = new JsonSerializerOptions { WriteIndented = true };
options.Converters.Add(new JsonStringEnumConverter());
var path = Path.Combine(AppContext.BaseDirectory ?? Directory.GetCurrentDirectory(), "result.json");
try
{
    using var stream = File.OpenRead(filePath);
    var result = await client.PrintJobAsync(new PrintJobRequest
    {
        Version = new IppVersion(2,0),
        Document = stream,
        OperationAttributes = new PrintJobOperationAttributes
        {
            PrinterUri = new Uri(uriString),
            DocumentName = "Example",
            DocumentFormat = "application/pdf",
        },
        JobTemplateAttributes = new JobTemplateAttributes
        {
            Copies = 1
        }
    });
    var json = JsonSerializer.Serialize(result, options);
    await File.WriteAllTextAsync(path, json);
    Console.WriteLine(json);
    Console.WriteLine($"Success response saved to: {path}");
}
catch (IppResponseException ex) when (ex.ResponseMessage is not null)
{
    var json = JsonSerializer.Serialize(ex.ResponseMessage, options);
    await File.WriteAllTextAsync(path, json);
    Console.WriteLine(json);
    Console.WriteLine($"Error response saved to: {path}");
}
catch (Exception ex)
{
    Console.WriteLine(ex);
}
```