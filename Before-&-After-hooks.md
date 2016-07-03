# Before and After hooks, and caching

Caching and hooks aren't in Rest.Fody by default, because adding them manually is extremely easy.
Simply use your own `HttpClient` (marked with the `[RestClient]` attribute), and use a custom `HttpClientHandler`.

Here's an example of a custom `HttpClientHandler` that notifies users before and after a sending a request.

```csharp
/// <summary>
/// <see cref="HttpClientHandler"/> which sends events before and after
/// sending a request.
/// </summary>
public sealed class NotifyingClientHandler : HttpClientHandler
{
    public event Action<HttpRequestMessage> Before;
    public event Action<HttpResponseMessage> After;

    /// <summary>
    /// Trigger <see cref="Before"/>,
    /// call <see cref="HttpClientHandler.SendAsync(HttpRequestMessage, CancellationToken)"/>
    /// and trigger <see cref="After"/>.
    /// </summary>
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        Before?.Invoke(request);
        HttpResponseMessage response = await base.SendAsync(request, cancellationToken);
        After?.Invoke(response);
        return response;
    }
}
```

You'd use it like this:
```csharp
[Service]
public class Api
{
    [RestClient]
    private HttpClient client { get; set; }
    private NotifyingClientHandler handler { get; set; }

    public Api()
    {
         handler = new NotifyingHttpHandler();
         client = new HttpClient(handler);

         handler.Before += req =>
             Console.WriteLine($"Sending request to {req.RequestUri}.");
         handler.After += res =>
             Console.WriteLine($"Received response from {res.RequestMessage.RequestUri}.");
    }
}
```