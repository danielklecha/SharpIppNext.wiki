```csharp
using SharpIpp;
using SharpIpp.Models;
using SharpIpp.Protocol;
using SharpIpp.Protocol.Models;
using System.Text.Json;
using System.Text.Json.Serialization;

var uriString = "ipp://127.0.0.1:631";
using var httpClient = new HttpClient(new HttpClientHandler
{
    ServerCertificateCustomValidationCallback = (message, cert, chain, errors) => true
});
var client = new SharpIppClient(httpClient, new IppProtocol());
try
{
    var result = await client.GetCUPSPrintersAsync(new CUPSGetPrintersRequest
    {
        Version = new IppVersion(2,0),
        OperationAttributes = new CUPSGetPrintersOperationAttributes
        {
            
            PrinterUri = new Uri(uriString)
        }
    });
    var printers = result.Sections.Where(x => x.Tag == SectionTag.PrinterAttributesTag).ToArray();
    var options = new JsonSerializerOptions { WriteIndented = true };
    options.Converters.Add(new JsonStringEnumConverter());
    var json = JsonSerializer.Serialize(printers, options);
    var path = Path.Combine(AppContext.BaseDirectory ?? Directory.GetCurrentDirectory(), "result.json");
    await File.WriteAllTextAsync(path, json);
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