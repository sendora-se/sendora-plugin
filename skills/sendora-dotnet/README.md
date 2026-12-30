# Sendora for .NET

The .NET packages for [Sendora](https://sendora.se), email through an API
and SMTP. They run on .NET 10 and newer. You write a request as an object
initializer, and the compiler refuses one that lacks a required field.
Every call is async and takes a `CancellationToken`. Each kind of failure
has an exception class of its own.

| Package               | What it holds                                                                                                                     |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `Sendora`             | The clients for the whole API, their registration among an app's services, a health check, and the check of a webhook's signature |
| `Sendora.AspNetCore`  | An endpoint that receives webhooks, and a sender for the mails of ASP.NET Core Identity                                           |
| `Sendora.FluentEmail` | A sender for FluentEmail                                                                                                          |
| `Sendora.Testing`     | For your tests: a client that records what it is given and sends nothing, and signed examples of every webhook event              |

This README covers all four.

## Install

```sh
dotnet add package Sendora
```

Add the other three the same way, each where you need it. Each brings
`Sendora` with it. Add `Sendora.Testing` to your test projects alone. The
four are released together, at one version, and `Sendora` owns them all on
NuGet.org.

- `Sendora` depends on Microsoft's packages alone, and an ASP.NET Core app
  has them all already.
- `Sendora`, `Sendora.AspNetCore` and `Sendora.Testing` work in an app
  published with Native AOT. `Sendora.FluentEmail` is not marked for it,
  since FluentEmail is not.
- The packages are for servers. Anyone can read a key inside a browser or
  a phone app. So a client throws `PlatformNotSupportedException` in
  Blazor WebAssembly, and on Android, iOS, Mac Catalyst and tvOS.
- An app on an older .NET, or on .NET Framework, sends over SMTP instead,
  as the SMTP guide at [sendora.se/docs](https://sendora.se/docs) shows.

## Send an email

```csharp
using Sendora;

using var sendora = SendoraClient.FromEnvironment(); // the key from SENDORA_API_TOKEN

Attachment invoice = await Attachment.FromFileAsync("faktura.pdf");
AcceptedEmail accepted = await sendora.Email.SendAsync(new Email
{
    From = new("no-reply@example.se", "Example AB"),
    To = ["anna@example.com"],
    Subject = "Din faktura för september",
    Text = "Hej Anna, fakturan finns bifogad.",
    Attachments = [invoice with { ContentType = "application/pdf" }],
    Tag = "invoice",
    Metadata = { ["invoice_id"] = "2026-0912" },
});
Console.WriteLine(accepted.MessageId);
```

In a file-based app, the first line names the package. Save this as
`send.cs`, and run it with `dotnet run send.cs`:

```csharp
#:package Sendora@*

using Sendora;

using var sendora = SendoraClient.FromEnvironment();

await sendora.Email.SendAsync(new Email
{
    From = "no-reply@example.se",
    To = ["anna@example.com"],
    Subject = "Hej",
    Text = "Hej Anna!",
});
```

## The two clients

Your Sendora account has servers. A server is a sender of its own, with
its own keys, streams, message log, suppressions and webhooks, and it is
live or a test server for life.

Two kinds of key, two clients. `SendoraClient` takes a server key (`sk_…`)
and works inside one server: sending, broadcasts, the log,
received mail, streams, suppressions, the not-tracked list, keys, webhooks
and the server's own limits. `SendoraAccountClient` takes an account key
(`ak_…`) and manages the account: its servers, their keys, its sending and
tracking domains, and erasures. You create a server key in the dashboard, on
the server's **API keys** tab. Both kinds of key are secrets. Keep them in
your backend, and never ship one to a browser or an app.

A server key has full access to its server, or can only send. One made in
the dashboard can only send, unless you choose **Full access** there. It
works for `Email`, `Broadcasts.SendAsync()` and `Server.GetAsync()`. Every
other call needs full access, and fails with `send_only_key` without it.

Each property of a client, such as `Email`, is a resource: a class that
holds that part's calls, such as `EmailResource`.

You can make a client in these ways:

- `AddSendora()` registers one among an app's services, as the next
  section shows.
- `SendoraClient.FromEnvironment()` reads the key from `SENDORA_API_TOKEN`,
  and `SendoraAccountClient.FromEnvironment()` from
  `SENDORA_ACCOUNT_TOKEN`. Both read the API's address from
  `SENDORA_BASE_URL` when it is set.
- `new SendoraClient(key)` takes the key.
- `new SendoraClient(options)` takes `SendoraClientOptions`, and the
  account's client `SendoraAccountClientOptions`.
- `new SendoraClient(options, httpClient)` also takes an `HttpClient` of
  yours, as "Proxies and your own HttpClient" says.

A constructor reads nothing from the environment. Without a key, each way
fails at once, so make the client at startup.

The options are these:

| Option                                         | Default                  | What it is                                                                                            |
| ---------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------- |
| `ApiToken`, or `AccountToken` on the account's | None                     | The key                                                                                               |
| `BaseUrl`                                      | `https://api.sendora.se` | The API's address: https, or http to a loopback address alone                                         |
| `Timeout`                                      | 30 seconds               | How long one attempt may take, its connection and answer included; at most 2,147,483,647 ms           |
| `MaxRetries`                                   | 2                        | At most how many times a failed call is repeated; 0 turns retries off                                 |
| `ConfigureHandler`                             | None                     | Changes the client's own `SocketsHttpHandler`, such as for a proxy                                    |
| `AllowTestKey`                                 | `false`                  | On `SendoraClientOptions` alone: lets an app that does not run as `Development` start with a test key |

Make one client for each key, and share it. It is immutable and safe to use
from many threads, and it keeps its connections between calls. Dispose a
client that you made yourself when the application ends. `ToString()` shows
the client's `BaseUrl`, never the key.

## In an app with a host

In a web app, register the client among the app's services:

```csharp
using Sendora;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSendora(builder.Configuration);
builder.Services.AddScoped<Receipts>();

var app = builder.Build();
app.MapPost("/orders/{id}/receipt", async (
    string id, Receipts receipts, CancellationToken cancellationToken) =>
{
    var order = new Order(id, "anna@example.com"); // from your database
    return Results.Ok(await receipts.SendAsync(order, cancellationToken));
});
app.Run();

public sealed record Order(string Id, string CustomerEmail);

public sealed class Receipts(SendoraClient sendora)
{
    public async Task<string> SendAsync(Order order, CancellationToken cancellationToken)
    {
        AcceptedEmail accepted = await sendora.Email.SendAsync(
            new Email
            {
                From = new("no-reply@example.se", "Example AB"),
                To = [order.CustomerEmail],
                Subject = "Tack för din beställning",
                Text = $"Hej! Vi har tagit emot beställning {order.Id}.",
                Metadata = { ["order_id"] = order.Id },
            },
            $"receipt-{order.Id}", // the send's idempotency key
            cancellationToken);
        return accepted.MessageId;
    }
}
```

A worker service registers it the same way:

```csharp
using Sendora;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSendora(builder.Configuration);
builder.Services.AddHostedService<Reminders>();
builder.Build().Run();

public sealed class Reminders(SendoraClient sendora) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromDays(1));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            await sendora.Email.SendAsync(
                new Email
                {
                    From = "no-reply@example.se",
                    To = ["anna@example.com"],
                    Subject = "En påminnelse",
                    Text = "Hej Anna, fakturan förfaller i morgon.",
                },
                stoppingToken);
        }
    }
}
```

In development, keep a test server's key out of your code with user
secrets:

```sh
dotnet user-secrets init
dotnet user-secrets set "Sendora:ApiToken" "sk_test_…"
```

### The settings

`AddSendora(builder.Configuration)` reads these from the app's
configuration. `AddSendoraAccount()` and `MapSendoraWebhooks()` read theirs.
An empty value counts as unset.

| Setting                     | What it holds                                                                   |
| --------------------------- | ------------------------------------------------------------------------------- |
| `ConnectionStrings:sendora` | A server key, or `Endpoint=https://api.sendora.se;ApiToken=sk_…`                |
| `Sendora:ApiToken`          | A server key                                                                    |
| `Sendora:AccountToken`      | An account key, for `AddSendoraAccount()`                                       |
| `Sendora:BaseUrl`           | The API's address                                                               |
| `Sendora:Timeout`           | The timeout of one attempt in hours, minutes and seconds, such as `00:00:30`    |
| `Sendora:MaxRetries`        | At most how many times a failed call is repeated                                |
| `Sendora:AllowTestKey`      | `true` lets an app that does not run as `Development` start with a test key     |
| `Sendora:WebhookSecret`     | The signing secret of the webhook endpoint, as "Receiving in ASP.NET Core" says |

- For each setting, a connection string wins over the section `Sendora`.
  The section wins over the variables `SENDORA_API_TOKEN`,
  `SENDORA_ACCOUNT_TOKEN` and `SENDORA_BASE_URL`.
- The account's client takes the connection string's `Endpoint`, and never
  its key.
- An Aspire app declares a connection string named `sendora` in its
  AppHost, and references it from the project that sends.
- `AddSendora(options => options.ApiToken = key)` takes the settings from
  your code instead, and reads neither the configuration nor the variables.
- `Configure<SendoraClientOptions>()`, after `AddSendora()`, sets what no
  configuration can hold, such as `ConfigureHandler`. For a client under a
  service key, that key is its first argument.
- The settings are checked as the host starts. A missing key or a malformed
  setting stops the app. The message names each, and shows no value.
- The client takes the app's `ILoggerFactory` and `TimeProvider`. It never
  sends through `IHttpClientFactory`, so a handler that your app adds there
  never repeats a call. Aspire's service defaults add such a handler.

### Several servers, and the account

An app can send on several servers. Register each further client under a
service key, and the account's client beside them:

```csharp
using Sendora;

builder.Services.AddSendora(builder.Configuration);
builder.Services.AddKeyedSendora("broadcasts", builder.Configuration);
builder.Services.AddSendoraAccount(builder.Configuration);

public sealed class Newsletter([FromKeyedServices("broadcasts")] SendoraClient sendora)
{
    public Task<AcceptedBroadcast> SendAsync(
        SendBroadcastRequest news, CancellationToken cancellationToken) =>
        sendora.Broadcasts.SendAsync(news, cancellationToken);
}
```

The client under `broadcasts` reads `ConnectionStrings:broadcasts` and the
section `Sendora:broadcasts`. What they leave out, it takes from the
settings of the client without a service key, but never that client's
server key. So a forgotten key stops the app, rather than send on another
server. A class takes the account's client as `SendoraAccountClient`.

### The environment guard

A test server delivers nothing. So an app that sends a password reset
under a test server's key would fail its users without an error anywhere.
When the host's environment is anything but `Development`, a key that
starts `sk_test_` therefore stops the app as it starts. The environment is
`Production` unless `DOTNET_ENVIRONMENT` says otherwise, or in a web app
`ASPNETCORE_ENVIRONMENT`.

For a copy of the app that should deliver nothing, set
`Sendora:AllowTestKey` to `true`. In `Development`, a live key starts the
app and logs one warning, since its mail reaches real people.

### The health check

```csharp
using Sendora;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSendora(builder.Configuration);
builder.Services.AddHealthChecks().AddSendora(tags: ["ready"]);

var app = builder.Build();
app.MapHealthChecks("/ready", new() { Predicate = check => check.Tags.Contains("ready") });
app.Run();
```

The check asks the API for the key's server, through the client without a
service key. A check that fails is `Unhealthy`, and names the error code. It
takes 5 seconds at most. `failureStatus` and `timeout` set others. Tag the
check for readiness, never liveness, since an outage of Sendora's should
not restart your app.

## Requests

Every request is a record, such as `Email`, which you set with an object
initializer. A property that the API requires is `required`. A property
that you never set is never sent. `with` returns a copy with some
properties changed. Two requests are equal when their properties are, so a
test can check what was sent. A request's `ToString()` names the properties
set, never their values.

Every method takes the ids of its route first, then its request, then a
`CancellationToken`, which the tables below leave out. Where a request
would have one field, the method takes its value, as in
`TrackingOptOuts.AddAsync("anna@example.com")`.

An `Email` has these properties:

| Property                   | What it holds                                                              |
| -------------------------- | -------------------------------------------------------------------------- |
| `From`                     | The sender, on a verified sending domain that the server may send from     |
| `To`, `Cc`, `Bcc`          | The recipients, at most 50 in all                                          |
| `Subject`, `Text`, `Html`  | The content, with at least one of `Text` and `Html`, which the API checks  |
| `Headers`                  | Headers of your own, such as `Reply-To`                                    |
| `Attachments`              | Files                                                                      |
| `Tag`, `Metadata`          | Your own, which the log and the webhooks give back                         |
| `StreamId`                 | The stream that it goes on, the default transactional stream when left out |
| `TrackOpens`, `TrackLinks` | Whether it is tracked, as "Sending" says                                   |

An address is a string, or `new("anna@example.com", "Anna")`. Your own keys,
in `Headers`, `Metadata` and `Substitutions`, are sent as you wrote them, in
your order.

An attachment is an `Attachment`:

- `Attachment.FromFileAsync(path)` reads a file, and names the attachment
  after it. `with { Name = "kvitto.pdf" }` names it otherwise, such as for
  an upload with a temporary file name. A file that it cannot read throws
  .NET's own exception, such as `FileNotFoundException`.
- `Attachment.FromBytes(name, bytes)` takes the content as bytes, and
  `Attachment.FromBase64(name, base64)` as base64.
- `with` sets `ContentType`, and `ContentId` for an inline image. Without a
  content type, the attachment goes as `application/octet-stream`.

`Email`, `Address`, `Attachment`, `Message` and `Server` are common names.
In a file where one clashes with a type of yours, give Sendora's an alias,
such as `using SendoraEmail = Sendora.Email;`.

### Answers

Every answer is an immutable class with a property for each field, named
as the API names it, such as `MessageId`. A time is a `DateTimeOffset` in
UTC. A property that may hold no value is nullable, and no other is. A
property from a fixed set is a struct, as "New values and fields" says. Two
answers are equal when their JSON is. An answer's `ToString()` shows no
value but an id.

## Sending

| Call                                   | Returns                                                              |
| -------------------------------------- | -------------------------------------------------------------------- |
| `sendora.Email.SendAsync(email)`       | `AcceptedEmail` with `MessageId`, `Status`, `SubmittedAt` and `Test` |
| `sendora.Email.SendBatchAsync(emails)` | `BatchResult` with `Results`, one per message in order; 100 at most  |

`Accepted` means that the message is stored and queued for delivery.
Delivery, deferral, bounce and complaint arrive later, as events on the
message and as webhooks. `Test` is true when a test server took the
message, which it never delivers.

An idempotency key names a request, so that a retry cannot send twice. The
SDK makes a random UUID for every send, and repeats it on each retry. Give
your own after the request, `SendAsync(email, key)` or
`SendBatchAsync(emails, key)`, when a retry may come from another process,
such as a queued job.

The API remembers an accepted send's key for 24 hours. The same key with
the same body returns that send's answer again, and with a different body
fails with `idempotency_key_mismatch`. A key is 1 to 255 printable ASCII
characters. Any other character throws `ArgumentException` before anything
is sent, and the API refuses a key of another length. When a send fails,
the exception's `GetIdempotencyKey()` returns the key that it went under.

A message's `TrackOpens` and `TrackLinks` switch tracking on or off for
that message, whatever its stream's switches say. Left unset, the stream
decides. `true` fails with `tracking_not_confirmed` until an administrator
has switched tracking on for a stream in the dashboard. Where Sendora has
not opened tracking to the account, it fails with `tracking_unavailable`.

A batch never throws for one refused message. Each result is an
`AcceptedBatchItem` with the `MessageId`, or a `RefusedBatchItem` with the
`Code`, the `Message` and the refusal's fields. Its `RetryAfter` is a number
of seconds, where an exception's is a `TimeSpan`. Both have `Index`,
the message's place in the list, counted from 0. A retried batch returns
the messages sent before as accepted, with `Replayed` set.

```csharp
using Sendora;

BatchResult batch = await sendora.Email.SendBatchAsync(emails, "invoices-2026-09");
foreach (BatchItem result in batch.Results)
{
    if (result is RefusedBatchItem refused)
    {
        Console.WriteLine($"{refused.Index} {refused.Code} {refused.Message}");
    }
}
```

## Messages

| Call                                                                 | Returns                                                                                                  |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `sendora.Messages.GetAsync(messageId)`                               | `MessageDetail`: the message with its recipients, `Tracking`, its attachments described and its `Events` |
| `sendora.Messages.SearchAsync(search)`                               | `MessagePage` with `Messages` and `Next`, newest first                                                   |
| `sendora.Messages.SearchAllAsync(search)`                            | Every match, page by page, as an `IAsyncEnumerable<Message>`                                             |
| `sendora.Inbound.GetAsync(inboundMessageId)`                         | `InboundMessageDetail`: envelope, addresses, headers, text, HTML, attachments described                  |
| `sendora.Inbound.SearchAsync(search)`                                | `InboundPage` of received mail with `Messages` and `Next`, newest first                                  |
| `sendora.Inbound.SearchAllAsync(search)`                             | Every received match, page by page, as an `IAsyncEnumerable<InboundMessage>`                             |
| `sendora.Inbound.GetRawAsync(inboundMessageId)`                      | The raw message, `message/rfc822`, as a `byte[]`                                                         |
| `sendora.Inbound.GetAttachmentAsync(inboundMessageId, attachmentId)` | An attachment's content, as a `byte[]`                                                                   |

Each search also comes without a request, which matches everything.

An inbound stream can also receive on a domain of yours: every address on
it, whatever the local part, lands on the stream. Claim the domain with the
stream's id, and add the two records that the answer gives: an MX that names
Sendora and a TXT record that proves the claim. Mail is accepted once both
are seen. A stream holds one domain, and the first account to verify a name
holds it.

| Call                                                  | Returns                                                                                   |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `sendora.InboundDomains.CreateAsync(request)`         | `InboundDomain` with `Mx` and `Txt` to add                                                |
| `sendora.InboundDomains.ListAsync()`                  | `InboundDomainList` with `Domains`                                                        |
| `sendora.InboundDomains.GetAsync(inboundDomainId)`    | One domain with the state of its records                                                  |
| `sendora.InboundDomains.VerifyAsync(inboundDomainId)` | `VerifiedInboundDomain`, with `Check` per record: `Ok`, `Missing`, `Mismatch`, `DnsError` |
| `sendora.InboundDomains.DeleteAsync(inboundDomainId)` | Nothing; mail to it is refused from then on                                               |

`CreateInboundDomainRequest` sets `StreamId` and `Domain`.

`MessageSearch` sets the filters of `Messages.SearchAsync()`:

- `Recipient`, a whole address or three characters or more of one;
- `StreamId`, `BroadcastId` and `Tag`;
- `Status`, from one to five `RecipientStatus` values: `Queued`,
  `Delivered`, `Deferred`, `Bounced` or `Expired`;
- `From` and `To`, each a `DateTimeOffset`;
- `Limit`, 1 to 100 and 50 by default, and `After`, the previous page's
  `Next`.

A sent message's body is never returned, and the log keeps messages for 13
months.

`InboundSearch` sets the filters of `Inbound.SearchAsync()`. They are
`StreamId`, and `From`, the sender's address. `Recipient` is the address of
yours that the mail went to, and `MailboxHash` the text after a plus sign
in it. `ReceivedFrom` and `ReceivedTo` take a `DateTimeOffset`, and `Limit`
and `After` work as above.

A call that ends in `AllAsync` fetches a page only when your loop reaches
it, and follows `Next` until the last page. Break out of the loop to stop.
Each page is a call of its own, with its own retries, and a failure ends
the loop with that call's exception.

Where mail is tracked, each `MessageRecipient` has `Tracked`, `Opens`,
`Clicks`, `FirstOpenAt` and `FirstHumanOpenAt`. `Messages.GetAsync()` adds
`Tracking`, and its timeline, `Events`, holds `Open` and `Click` events. The
`Tracking` of each says what is known of it, such as whether a machine did
it. An administrator switches tracking on for a stream in the dashboard. A
message's own `TrackOpens` and `TrackLinks` win over the stream's.

```csharp
using Sendora;

MessageDetail message = await sendora.Messages.GetAsync(messageId);
int delivered = message.Recipients.Count(
    recipient => recipient.Status == RecipientStatus.Delivered);
Console.WriteLine($"{delivered} of {message.Recipients.Count} delivered");

var bounced = new MessageSearch
{
    Status = [RecipientStatus.Bounced],
    From = new DateTimeOffset(2026, 9, 1, 0, 0, 0, TimeSpan.Zero),
};
await foreach (Message found in sendora.Messages.SearchAllAsync(bounced))
{
    Console.WriteLine($"{found.MessageId} {found.Subject}");
}
```

## Streams

Every message goes on a stream of its server. A server starts with a
default transactional stream, and you add more: transactional and
broadcast ones, and one inbound stream, which receives mail at its
`InboundAddress` instead of sending. Each sending stream has a suppression
list of its own. Its `TrackOpens` and `TrackLinks` show its tracking
switches, which an administrator moves in the dashboard. A stream is a
`MessageStream`, a name that keeps clear of `System.IO.Stream`.

| Call                                             | Returns                                                                                                                   |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `sendora.Streams.CreateAsync(request)`           | `MessageStream`; a taken name is `stream_exists`, a second inbound stream `inbound_stream_exists`, both with `ExistingId` |
| `sendora.Streams.ListAsync()`                    | `StreamList` with `Streams`, archived ones included                                                                       |
| `sendora.Streams.GetAsync(streamId)`             | One stream                                                                                                                |
| `sendora.Streams.UpdateAsync(streamId, request)` | The updated stream                                                                                                        |
| `sendora.Streams.ArchiveAsync(streamId)`         | The stream with `ArchivedAt`; it takes no new messages from then on                                                       |

`CreateStreamRequest` sets `Kind`, a `StreamKind`, and `Name`.
`UpdateStreamRequest` sets `Name`, and an inbound stream's
`ContentRetentionDays`, from 1 to 30. `ResetContentRetentionDays` puts the
days back to the default of 30. Leaving both unset leaves the days as they
are, and setting both throws `ArgumentException` before anything is sent.

```csharp
using Sendora;

MessageStream stream = await sendora.Streams.CreateAsync(new CreateStreamRequest
{
    Kind = StreamKind.Transactional,
    Name = "Aviseringar",
});
await sendora.Email.SendAsync(new Email
{
    From = "no-reply@example.se",
    To = ["anna@example.com"],
    Subject = "Leveransen är på väg",
    Text = "Hej Anna, paketet lämnade lagret i dag.",
    StreamId = stream.StreamId,
});
```

## Broadcasts

One message to many on a broadcast stream, sent as a whole: the content
once, and one entry per message, up to 50,000 messages and 50 MB as built.
Each entry becomes a message of its own in the log, with its own events and
webhooks, which carry the `BroadcastId`.

Every recipient gets their own unsubscribe link where
`{{ unsubscribe_url }}` stands, which the text and the HTML must each have.
Addresses on the stream's suppression list are dropped, and counted in
`Suppressed`. The SDK sets an idempotency key, so a retry returns the same
broadcast, and `SendAsync(request, key)` takes your own.

An entry's `Substitutions`, up to 20 strings, replace `{{ key }}` in the
subject, the text and the HTML, escaped in the HTML. A key that the content
names and an entry lacks fails with `substitution_missing`. A broadcast's
`TrackOpens` and `TrackLinks` apply to every message, as a send's do.

| Call                                          | Returns                                                                                          |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `sendora.Broadcasts.SendAsync(request)`       | `AcceptedBroadcast` with `BroadcastId`, `Total`, `Suppressed` and `Test`                         |
| `sendora.Broadcasts.GetAsync(broadcastId)`    | `BroadcastDetail` with `Status`, `Released`, `Failed`, `Opened`, `Clicked` and `Links`           |
| `sendora.Broadcasts.ListAsync(query)`         | `BroadcastPage` with `Broadcasts` and `Next`, newest first; `PageQuery` sets `Limit` and `After` |
| `sendora.Broadcasts.CancelAsync(broadcastId)` | The cancelled `Broadcast`; what had not left counts as failed                                    |

`SendBroadcastRequest` has `Messages`, and the properties of an `Email`
other than its recipients. Its `StreamId` is required, and names a
broadcast stream. A `BroadcastMessageEntry` has `To`, `Cc` and
`Bcc`, and `Substitutions`, `Headers` and `Metadata` of its own. `Released`
counts the messages handed to the mail server so far. `Failed` counts those
that could not be, the ones that a cancel held back included.

```csharp
using Sendora;

AcceptedBroadcast accepted = await sendora.Broadcasts.SendAsync(new SendBroadcastRequest
{
    StreamId = "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    From = new("nyheter@example.se", "Example AB"),
    Subject = "Nyheter i oktober, {{ first_name }}",
    Text = "Hej! Här är månadens nyheter. Vill du inte ha fler? {{ unsubscribe_url }}",
    Messages =
    [
        new() { To = ["anna@example.com"], Substitutions = { ["first_name"] = "Anna" } },
        new() { To = ["bo@example.com"], Substitutions = { ["first_name"] = "Bo" } },
    ],
});
BroadcastDetail progress = await sendora.Broadcasts.GetAsync(accepted.BroadcastId);
```

## Suppressions

Addresses that a stream no longer sends to: hard bounces, spam complaints,
unsubscribes and entries added by hand in the dashboard. An entry's `Reason`
is `HardBounce`, `SpamComplaint`, `Unsubscribe` or `Manual`. A send to one
of them fails with `recipient_suppressed`.

| Call                                        | Returns                                                                                                   |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `sendora.Suppressions.ListAsync(query)`     | `SuppressionPage` with `Suppressions` and `Next`; `SuppressionQuery` sets `StreamId`, `Limit` and `After` |
| `sendora.Suppressions.ListAllAsync(query)`  | Every entry, page by page                                                                                 |
| `sendora.Suppressions.DeleteAsync(request)` | Nothing; the address may be sent to again                                                                 |

Every sending stream has a list of its own. Without `StreamId`, the calls
mean the default transactional stream. A spam complaint or a recipient's own
unsubscribe cannot be lifted this way (`spam_complaint_locked`,
`unsubscribe_locked`). Only Sendora support can, at the recipient's own
request. The exception of a refused send gives the list's `StreamId`, and
its recipients from `GetSuppressedRecipients()`.

```csharp
using Sendora;

await sendora.Suppressions.DeleteAsync(
    new DeleteSuppressionRequest { Address = "anna@example.com" });
```

## The not-tracked list

Addresses the server never tracks, on any of its streams. Mail to one still
goes out, untracked, and its opens and clicks of mail already sent are not
recorded.

| Call                                           | Returns                                                                      |
| ---------------------------------------------- | ---------------------------------------------------------------------------- |
| `sendora.TrackingOptOuts.ListAsync(query)`     | `TrackingOptOutPage` with `TrackingOptOuts` and `Next`; `PageQuery` as above |
| `sendora.TrackingOptOuts.ListAllAsync(query)`  | Every entry, page by page                                                    |
| `sendora.TrackingOptOuts.AddAsync(address)`    | The new `TrackingOptOut`, or the entry that the address had                  |
| `sendora.TrackingOptOuts.DeleteAsync(address)` | Nothing; `not_found` if the address is not listed                            |

An entry's `Source` is `Manual`, or `Recipient` if the recipient asked for
it. Remove a recipient's own entry only after new consent. An entry's
`Address` is `null` when only a keyed hash of it is left, after an erasure
or when the recipient asked from mail that had left the log.
`DeleteAsync()` finds that entry too, by its address, and nothing else
removes it.

To let a recipient ask, write `{{ tracking_opt_out_url }}` in the text or
the HTML of a message on any stream. Each recipient then gets a copy with
their own link to a page in Swedish and English. Its button lists the
address with the `Source` `Recipient`, and sends the `tracking_opted_out`
event.

```csharp
await sendora.TrackingOptOuts.AddAsync("anna@example.com");
```

## Keys

A server key with full access reads the keys of its own server. The `Access`
of each is `Full` or `SendOnly`. The account key creates and revokes them,
under `account.Servers.Tokens`. So does a person, in the dashboard.

| Call                               | Returns                                          |
| ---------------------------------- | ------------------------------------------------ |
| `sendora.Tokens.ListAsync()`       | `TokenList` with `Tokens`, revoked ones included |
| `sendora.Tokens.GetAsync(tokenId)` | One `Token`, without its value                   |

## The server

The key's own server: its name and id, and whether it is live or a test
server. It lists every limit that a send on it must keep to. A limit's
`Scope` says whose it is: the `Account`'s, the `Server`'s, or `Test` for
what the account's test servers share. Each limit counts its `Period`, a
`Minute`, a `Day` or a `Month`, and says what that period has used. An
account can have a daily cap beside its monthly cap.

`SendingDomains` lists the domains that a From address may use: every
verified sending domain of the account. If the server is locked to chosen
domains, it lists the verified ones of those alone. On a test server,
`simulator.sendora.se` comes last.

`InboundCap` is the account's monthly cap on received mail, apart from the
limits on sending, with its `Limit`, `Used` and `ResetsAt`. Past it, mail
to the account is refused for now, so senders retry. It is `null` on a test
server, and for an account whose plan includes no received mail.

| Call                        | Returns                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `sendora.Server.GetAsync()` | `OwnServer` with `Mode`, `Limits`, each with `Used` and `ResetsAt`, `InboundCap`, and `SendingDomains` to send from |

```csharp
using Sendora;

OwnServer own = await sendora.Server.GetAsync();
foreach (ServerLimit limit in own.Limits)
{
    Console.WriteLine($"{limit.Scope} {limit.Period} {limit.Used} of {limit.Limit}");
}
foreach (SendableDomain sending in own.SendingDomains)
{
    Console.WriteLine(sending.Domain);
}
```

## Webhooks

An https URL of yours that Sendora posts events to as they happen, signed
with a secret shown once at creation. A webhook holds up to two live
secrets, so a new one can be rolled in beside the old one. Every delivery
is then signed with each, the newest first, and you delete the old secret
once your receiver has switched.

| Call                                                        | Returns                                                                                         |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `sendora.Webhooks.CreateAsync(request)`                     | `CreatedWebhook` with its `Secret`, once                                                        |
| `sendora.Webhooks.ListAsync()`                              | `WebhookList` with `Webhooks`                                                                   |
| `sendora.Webhooks.GetAsync(webhookId)`                      | One `Webhook`                                                                                   |
| `sendora.Webhooks.DeleteAsync(webhookId)`                   | Nothing; pending deliveries are dropped                                                         |
| `sendora.Webhooks.ListDeliveriesAsync(webhookId, query)`    | `DeliveryPage` with `Deliveries` and `Next`; `DeliveryQuery` sets `Status`, `Limit` and `After` |
| `sendora.Webhooks.ListAllDeliveriesAsync(webhookId, query)` | Every delivery, page by page                                                                    |
| `sendora.Webhooks.ReplayAsync(webhookId, deliveryId)`       | The `Delivery`, queued again                                                                    |
| `sendora.Webhooks.CreateSecretAsync(webhookId)`             | `CreatedWebhookSecret`, a second secret with its `Secret` value, once                           |
| `sendora.Webhooks.DeleteSecretAsync(webhookId, secretId)`   | Nothing; the last live secret is refused                                                        |

`CreateWebhookRequest` sets `Url`, the `Events` it takes, each a
`WebhookEventName`, and a `StreamId` to hear only one stream's message
events. Events about the caps arrive either way. Without `Events`, a
webhook takes every event but `opened` and `clicked`, of which one
recipient can make many. Its `InboundContent` is `Full`, the default, or
`Reference`, which leaves a received message's content out of the
`inbound` event.

Events about a message are `delivered`, `bounced`, `deferred`,
`spam_complaint` and `unsubscribed`. Each has `MessageId`, `StreamId`,
`Recipient`, `OccurredAt`, `ServerId`, `BroadcastId`, `Test`, your `Tag`
and `Metadata`, and `Details` from the recipient's mail server or Sendora. A
`bounced` event's `Details.Hard` says whether it was a hard bounce, which puts
the address on the stream's suppression list. Its `Expired` says whether the
message expired after repeated deferrals. For `unsubscribed`, `Details.Source`
is `Link` or `OneClick`.

`opened` and `clicked` are about a tracked copy, and go only to a webhook
that names them. They have the properties of the events about a message.
Their `Details` say whether a machine did it, and for `clicked` give the
`Link`.

`tracking_opted_out` says that a recipient asked not to be tracked. It has
the properties of the events about a message, but for `Details`.

`cap_warning` and `cap_reached` are about usage, with `Scope`, `Cap`,
`Used`, `OccurredAt` and the period, `PeriodStart` to `PeriodEnd`.
`inbound_cap_warning` and `inbound_cap_reached` say that received mail nears
or reaches the account's monthly cap, with the same properties but `Scope`.

`inbound` is about a message received on an inbound stream. It has
`InboundMessageId`, `EnvelopeRecipient`, `ReceivedAt`, the sizes and the
`Authentication` verdicts. For a webhook whose `InboundContent` is `Full`,
`Content` holds the message itself: `From`, `To`, `Subject`, `Text`,
`Html`, `Attachments` and the rest. `Content.ContentOmitted` says why a
part was left out. `TooLarge` means the text or the HTML was too large, and
`Inbound.GetRawAsync()` downloads the whole message. `Expired` means that
the stream's `ContentRetentionDays` have passed. An attachment's bytes come
from `Inbound.GetAttachmentAsync()`.

Every event has `Id`, the delivery's id, and `Attempt`. Answer 2xx within 10
seconds. A failed delivery is retried with growing delays for about a day,
each attempt signed anew, then it is `Dead` until you replay it. Deliveries
arrive at least once and not always in order. So key your handling on `Id`,
and compare `OccurredAt`, or the `ReceivedAt` of `inbound`.

### Receiving in ASP.NET Core

`Sendora.AspNetCore` maps an endpoint that checks each delivery and calls
your method for its event:

```csharp
using System.Threading.Channels;
using Sendora;
using Sendora.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<Customers>(); // a class of yours
builder.Services.AddSingleton(Channel.CreateUnbounded<BouncedEvent>());
builder.Services.AddHostedService<BounceReports>();

var app = builder.Build();
app.MapSendoraWebhooks<MailEvents>("/webhooks/sendora");
app.Run();

public sealed class MailEvents(Customers customers, Channel<BouncedEvent> slowWork)
    : SendoraWebhookHandler
{
    public override async Task OnBouncedAsync(
        BouncedEvent bounced, CancellationToken cancellationToken)
    {
        // False for a delivery that it has seen, and for one older than what it knows.
        bool isNews = await customers.RecordBounceAsync(
            bounced.Id, bounced.Recipient, bounced.OccurredAt, cancellationToken);
        if (isNews && bounced.Details.Hard)
        {
            slowWork.Writer.TryWrite(bounced);
        }
    }
}

public sealed class BounceReports(Channel<BouncedEvent> slowWork, ILogger<BounceReports> logger)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (BouncedEvent bounced in slowWork.Reader.ReadAllAsync(stoppingToken))
        {
            logger.LogInformation("{MessageId} bounced for good.", bounced.MessageId);
        }
    }
}
```

The handler keys on the delivery's id, and hands what takes longer to a
`Channel<T>` that a background service reads. The channel is in memory, so
keep work that must not be lost in your database instead.

- The secret is `Sendora:WebhookSecret`. An app without one stops as it
  starts. A second webhook names its own setting, as in
  `MapSendoraWebhooks<NewsEvents>("/webhooks/news", "Sendora:news:WebhookSecret")`.
- A missing, malformed or stale signature gets 400 before the body is read.
  A body that its signature does not match gets 400 too. The answer holds
  the error's code alone.
- The handler can take any of your services, scoped ones included, such as
  a `DbContext`. Override the methods of the events that your app acts on.
  The others do nothing.
- The endpoint answers 204 once your method is done. An exception of yours
  goes on to the app's own handling, which answers 500 by default. Sendora
  then delivers the event again.
- The signature is the endpoint's check. So it admits anonymous callers,
  skips antiforgery and stays out of the app's OpenAPI document.
- It takes a body of up to 20 MB, the largest delivery that Sendora sends.
  Kestrel and IIS take it too, unless your app lowers their limits.
- Sendora posts only to public https URLs. In development, post the signed
  examples of `Sendora.Testing` to the endpoint, with no tunnel.

| `event`               | Class                    | Method                     |
| --------------------- | ------------------------ | -------------------------- |
| `delivered`           | `DeliveredEvent`         | `OnDeliveredAsync`         |
| `bounced`             | `BouncedEvent`           | `OnBouncedAsync`           |
| `deferred`            | `DeferredEvent`          | `OnDeferredAsync`          |
| `spam_complaint`      | `SpamComplaintEvent`     | `OnSpamComplaintAsync`     |
| `unsubscribed`        | `UnsubscribedEvent`      | `OnUnsubscribedAsync`      |
| `opened`              | `OpenedEvent`            | `OnOpenedAsync`            |
| `clicked`             | `ClickedEvent`           | `OnClickedAsync`           |
| `tracking_opted_out`  | `TrackingOptedOutEvent`  | `OnTrackingOptedOutAsync`  |
| `cap_warning`         | `CapWarningEvent`        | `OnCapWarningAsync`        |
| `cap_reached`         | `CapReachedEvent`        | `OnCapReachedAsync`        |
| `inbound`             | `InboundEvent`           | `OnInboundAsync`           |
| `inbound_cap_warning` | `InboundCapWarningEvent` | `OnInboundCapWarningAsync` |
| `inbound_cap_reached` | `InboundCapReachedEvent` | `OnInboundCapReachedAsync` |
| any other             | `UnknownEvent`           | `OnUnknownAsync`           |

Each class derives from `WebhookEvent`, which has `Id`, `Attempt` and
`Event`. The first eight also derive from `MessageEvent`, which holds what
they share.

A signed event that this release cannot read is an `UnknownEvent` with its
payload in `Json`, rather than an error. So your endpoint still answers it
with 204. Such an event is newer than the release, or a known one whose
body has changed. Upgrade to read it as its class.

### Receiving elsewhere

`WebhookVerifier`, in `Sendora`, makes the same checks for any other
receiver. Make it once, at startup, with `new WebhookVerifier(secret)`,
which throws without a secret. `Verify()` takes the raw body exactly as it
arrived and the `Sendora-Signature` header, and returns the event as a class
of its own. Answer 400 when it throws, and 2xx to every event that you have
taken.

```csharp
using Sendora;

public sealed class SendoraReceiver(WebhookVerifier verifier)
{
    public int Receive(ReadOnlySpan<byte> body, string? signature)
    {
        WebhookEvent webhookEvent;
        try
        {
            webhookEvent = verifier.Verify(body, signature);
        }
        catch (SendoraWebhookVerificationException)
        {
            return 400;
        }
        switch (webhookEvent)
        {
            case BouncedEvent { Details.Hard: true } bounced:
                Console.WriteLine($"{bounced.MessageId} bounced for good");
                break;
            case InboundEvent { Content: not null } inbound:
                Console.WriteLine($"{inbound.InboundMessageId} arrived with its content");
                break;
            case UnknownEvent unknown:
                Console.WriteLine($"An event that this release cannot read: {unknown.Event}");
                break;
            default:
                break; // every other event
        }
        return 204;
    }
}
```

- Take the body as bytes. A body that a framework decoded into a `string`
  with another charset fails the check. `Verify()` also takes a `string`,
  which it encodes as UTF-8.
- A missing header is `null`, which `Verify()` refuses as
  `invalid_signature`.
- `CheckHeader(signature)` checks the header alone, so that you can refuse
  a malformed or a stale one before you read the body.
- A signature more than five minutes from your clock throws
  `stale_signature`. A second constructor takes another tolerance.
- A wrong signature throws `invalid_signature`.
- A signed body that is not an event throws `unexpected_response`.

The signature is `Sendora-Signature: t=<unix seconds>,v1=<hex>[,v1=<hex>]`,
one `v1` per live secret of the webhook. Each is an HMAC-SHA256 of
`<t>.<raw body>`, whose key is the whole secret, `whsec_` included. The
verifier compares them in constant time, and the one that your secret
produces is enough. To roll a secret, create the new one with
`Webhooks.CreateSecretAsync()`, and move your receiver to it while both
sign every delivery. Then delete the old one.

## ASP.NET Core Identity

`Sendora.AspNetCore` sends the mails of ASP.NET Core Identity, which ask a
user to confirm an address, or hold a link or a code for a new password.
Register it after Identity, with your own class of user:

```csharp
using Sendora;
using Sendora.AspNetCore;

builder.Services.AddSendora(builder.Configuration);
builder.Services.AddSendoraIdentityEmailSender<ApplicationUser>(
    options => options.From = new("konto@example.se", "Example AB"));
```

It serves `MapIdentityApi()`, the Razor Pages UI and the Blazor Web App
template. It takes the place of any sender registered before it, and a
registration after it wins.

In the Blazor template's `Program.cs`, remove the line that registers
`IdentityNoOpEmailSender`. Then, in
`Components/Account/Pages/RegisterConfirmation.razor`, remove the `else if`
block that checks for it, the field `emailConfirmationLink` and the markup
that shows its link. Keep the paragraph that asks the user to check their
email. If the field and the markup stay, the build warns that nothing sets
the field (CS0649).

- Without `From`, the app stops as it starts. `StreamId` and `Tag` are
  optional.
- The mails are in Swedish when the request's UI culture is Swedish, and in
  English otherwise. They name neither your app nor Sendora. For them to
  follow the browser's language, call `app.UseRequestLocalization("en", "sv")`.
- Identity's older `IEmailSender` goes through the same queue. A mail sent
  through it has the subject and the HTML that it was given.
- No open or link in them is tracked.
- A mail waits in a queue in memory, which holds up to 1,000. So Identity's
  answer shows neither the time that the API takes nor its refusal, either
  of which would tell whether a user has an account. When the queue is full,
  Identity waits for room.
- Once your Sendora account has sent all of its minute's emails, the rest
  wait for the next minute.
- A mail that the API refuses, or that fails after its retries, is lost.
  Its code is logged at `Warning`.
- As the app stops, it first sends what is queued, for as long as the host's
  shutdown timeout allows. The rest is lost, and the log says how many.

To write a mail yourself, derive from `SendoraIdentityMails<TUser>` and
override its method. The methods are `CreateConfirmationLinkMailAsync`,
`CreatePasswordResetLinkMailAsync` and `CreatePasswordResetCodeMailAsync`:

```csharp
using System.Text.Encodings.Web;
using Sendora.AspNetCore;

builder.Services.AddSendoraIdentityEmailSender<ApplicationUser, WelcomeMails>(
    options => options.From = new("konto@example.se", "Example AB"));

public sealed class WelcomeMails : SendoraIdentityMails<ApplicationUser>
{
    public override ValueTask<IdentityMail> CreateConfirmationLinkMailAsync(
        ApplicationUser user, string email, string link) =>
        ValueTask.FromResult(new IdentityMail
        {
            Subject = "Välkommen till Example",
            Text = $"Bekräfta din e-postadress: {link}",
            Html = $"""<p><a href="{HtmlEncoder.Default.Encode(link)}">Bekräfta</a></p>""",
        });
}
```

The link and the code come as plain text, so encode them in your HTML. Your
class is a singleton. It runs while Identity waits, and only for a user who
has an account. So keep it quick, since the time that it takes tells that
the account exists.

## FluentEmail

`Sendora.FluentEmail` sends the mails of FluentEmail, in its maintained
form, `jcamp.FluentEmail.Core` from 4.0.0:

```csharp
using FluentEmail.Core;
using FluentEmail.Core.Models;
using Sendora;
using Sendora.FluentEmail;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSendora(builder.Configuration);
builder.Services.AddFluentEmail("no-reply@example.se", "Example AB").AddSendoraSender();
builder.Services.AddSingleton<OrderMail>();

public sealed class OrderMail(IFluentEmailFactory mails)
{
    public async Task<string?> SendAsync(string address, CancellationToken cancellationToken)
    {
        SendResponse response = await mails
            .Create()
            .To(address)
            .Subject("Tack för din beställning")
            .Body("Hej! Vi har tagit emot din beställning.")
            .Header("X-Sendora-Metadata-order_id", "1042")
            .SendAsync(cancellationToken);
        return response.Successful ? response.MessageId : response.ErrorMessages[0];
    }
}
```

`AddSendoraSender()` sends through the client that `AddSendora()` registers.
As with FluentEmail's own senders, if the app has registered a sender
already, that one stays and Sendora's is not used. For another client, or
without a container, make a `new SendoraSender(sendora)` yourself.

An `IFluentEmail` is one mail, and it keeps the recipients that it was
given. So `OrderMail`, which lives as long as the app, takes a new one from
`IFluentEmailFactory` for each mail. One that it kept would send each mail
to the recipients of the mails before it too.

### From the original FluentEmail

The original `FluentEmail.Core` has had no release since 2022, and
`jcamp.FluentEmail.Core` is its maintained fork. To move an app to it:

1. Replace each `FluentEmail.*` package with its `jcamp.FluentEmail.*`
   counterpart, such as `FluentEmail.Razor` with `jcamp.FluentEmail.Razor`.
2. Add `Sendora.FluentEmail`, and put `AddSendora()` and `AddSendoraSender()`
   in place of the registration of your present sender.
3. Leave the rest of your code as it is, since the namespaces are the same.

```sh
dotnet remove package FluentEmail.Core
dotnet add package jcamp.FluentEmail.Core
dotnet add package Sendora.FluentEmail
```

### What becomes of a mail

- A mail that the API takes gives a response with Sendora's id of the
  message. One that fails gives a response that is not successful, whose
  `ErrorMessages` hold the error's code and then its message. Cancellation
  throws.
- FluentEmail has no field for some of what a message can have. So headers
  set it, as over SMTP, and reach no recipient. They are
  `X-Sendora-Stream`, `X-Sendora-Tag`, `X-Sendora-Metadata-<key>`,
  `X-Sendora-Track-Opens` and `X-Sendora-Track-Links`. The last two are
  `true` or `false`, and any other value throws `ArgumentException`.
  `X-Tag` and `X-Metadata-<key>` work too, and Sendora's own headers win
  over them.
- `X-Sendora-Idempotency-Key` sets the send's idempotency key. A send that
  failed may still have reached the API, as after a timeout. So if your app
  may send a mail again, give it this header, with the same value each time.
- A mail has one tag. A tag header wins over FluentEmail's own tags, and
  without one, two different tags throw `ArgumentException`.
- A header that Sendora writes itself, such as `DKIM-Signature`, throws
  `ArgumentException`.
- The priority is not sent, since the API has none.
- `Send()`, which FluentEmail's interface requires, blocks until the API
  answers. Call `SendAsync()`.

Sendora and FluentEmail both have an `Email`, an `Address` and an
`Attachment`. A file that uses the namespaces of both says which it means,
as with `using Attachment = FluentEmail.Core.Models.Attachment;`.

## The account: servers, keys, domains and erasures

An account key (`ak_…`) manages the account and never sends. An
administrator creates one in the dashboard under Account › Account keys,
and the account holds up to two live ones.

```csharp
using Sendora;

using var account = SendoraAccountClient.FromEnvironment(); // the key from SENDORA_ACCOUNT_TOKEN

CreatedServer server = await account.Servers.CreateAsync(
    new CreateServerRequest { Name = "Fakturering" });
using var sendora = new SendoraClient(server.Token.Token);
```

A server is created with its default transactional stream and its first
key, whose value is in the answer this once. A server holds up to ten live
keys, so each system can have its own, and never falls below one. To
rotate a key, create the new one, switch to it, and revoke the old one.

| Call                                                    | Returns                                                                              |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `account.Servers.CreateAsync(request)`                  | `CreatedServer` with its first key as `Token`, once; a taken name is `server_exists` |
| `account.Servers.ListAsync()`                           | `ServerList` with `Servers`, oldest first                                            |
| `account.Servers.GetAsync(serverId)`                    | One `Server`                                                                         |
| `account.Servers.UpdateAsync(serverId, name)`           | The renamed server                                                                   |
| `account.Servers.UpdateAsync(serverId, request)`        | The server after the change; if one part is refused, nothing changes                 |
| `account.Servers.DeleteAsync(serverId)`                 | Nothing; `server_in_flight` while its messages are still being delivered             |
| `account.Servers.Tokens.CreateAsync(serverId, name)`    | `CreatedToken` with its `Token` value, once; an eleventh live key is `token_limit`   |
| `account.Servers.Tokens.CreateAsync(serverId, request)` | The same, with the access that the request sets                                      |
| `account.Servers.Tokens.ListAsync(serverId)`            | `TokenList` with `Tokens`, revoked ones included                                     |
| `account.Servers.Tokens.GetAsync(serverId, tokenId)`    | One key, without its value                                                           |
| `account.Servers.Tokens.RevokeAsync(serverId, tokenId)` | Nothing; the last live key is refused (`last_token`)                                 |

A live key is one that is not revoked. A key's value is kept out of the
answer's `ToString()`, so a logged answer does not show it. Read it from the
property `Token`, which `Json` and `ToJson()` hold too. A webhook's secret is
kept the same way.

`CreateServerRequest` sets `Name`, and `Mode`, `Live` by default or `Test`.
`UpdateServerRequest` sets `Name`. Both can also lock the server to chosen
domains, as below.

A key made here has full access, unless `CreateTokenRequest` sets `Access` to
`TokenAccess.SendOnly`. The same goes for a new server's first key and
`TokenAccess` on `CreateServerRequest`. A key's access never changes.

Give a system that only sends, over the API or SMTP, a send-only key. A
send-only key cannot read your log, your received email or your suppression
lists, and it cannot change a setting. Whoever gets hold of it can still send
as you until you revoke it.

```csharp
using Sendora;

CreatedToken created = await account.Servers.Tokens.CreateAsync(serverId, new CreateTokenRequest
{
    Name = "Fakturasystemet",
    Access = TokenAccess.SendOnly,
});
```

Sending domains belong to the account. Every server sends from them, unless
it is locked to some of them. A domain sends once both DNS records are
seen. A lookup that fails at the resolver (`DnsError`) changes nothing. A
verified domain whose record goes missing keeps sending for 24 hours while
the account's administrators are told, and `FailingSince` says when that
began.

| Call                                             | Returns                                                                            |
| ------------------------------------------------ | ---------------------------------------------------------------------------------- |
| `account.Domains.CreateAsync(domain)`            | `SendingDomain` with `ReturnPath` (CNAME) and `Dkim` (TXT) to add                  |
| `account.Domains.CreateAsync(request)`           | The same, from a `CreateDomainRequest` that can set `RequireTls`                   |
| `account.Domains.ListAsync()`                    | `DomainList` with `Domains`                                                        |
| `account.Domains.GetAsync(domainId)`             | One domain with the state of its records                                           |
| `account.Domains.UpdateAsync(domainId, request)` | The domain after the change                                                        |
| `account.Domains.VerifyAsync(domainId)`          | `VerifiedDomain`, with `Check` per record: `Ok`, `Missing`, `Mismatch`, `DnsError` |
| `account.Domains.DeleteAsync(domainId)`          | Nothing; mail from it is refused from then on                                      |

```csharp
using Sendora;

SendingDomain domain = await account.Domains.CreateAsync("example.se");
Console.WriteLine($"{domain.ReturnPath.Type} {domain.ReturnPath.Host} {domain.ReturnPath.Value}");
Console.WriteLine($"{domain.Dkim.Type} {domain.Dkim.Host} {domain.Dkim.Value}");
```

Sendora sends an email over TLS if the receiving mail server offers it, and
unencrypted if it does not. Set `RequireTls` on a domain, and its email goes
over TLS or not at all:

```csharp
using Sendora;

await account.Domains.UpdateAsync(domainId, new UpdateDomainRequest { RequireTls = true });
```

The change holds for every email accepted from then on, whichever server,
key or stream sends it. An email that the receiving server cannot take over
TLS bounces after about two hours, with the code `550` and the status
`5.7.10`. The bounce suppresses no address. TLS protects an email on its way
to that server, not in the recipient's mailbox.

If you send for several customers, lock each customer's server to that
customer's domains. A key that leaks from one customer's site then cannot
send as another.

```csharp
using Sendora;

await account.Servers.UpdateAsync(serverId, new UpdateServerRequest
{
    SendsFrom = SendsFrom.ChosenDomains,
    ChosenDomains = ["example.se"],
});
```

`ChosenDomains` takes 1 to 100 of the account's sending domains, verified
or not, and replaces the ones the server had. `CreateServerRequest` sets
both properties too, so a server can be locked from its first key.
`SendsFrom.AllDomains` opens it again. An administrator can do the same in
the dashboard. Every server in an answer has both `SendsFrom` and
`ChosenDomains`.

A domain that is removed from the account leaves every lock. A locked
server that has none left sends nothing until you choose another or open
it.

A tracking domain is the host that tracked links and the open pixel use: a
subdomain of a verified sending domain, with one CNAME record to add. If a
proxy sits in front of your DNS, as Cloudflare's does, switch it off for
this record. CAA records above it must let Let's Encrypt issue its
certificate. A host whose records are not right within 7 days is removed.
After a delete, links in sent mail work for as long as the CNAME record
points at Sendora, so keep the record while those links matter.

| Call                                                    | Returns                                                               |
| ------------------------------------------------------- | --------------------------------------------------------------------- |
| `account.TrackingDomains.CreateAsync(host)`             | `TrackingDomain` with `Cname` to add                                  |
| `account.TrackingDomains.ListAsync()`                   | `TrackingDomainList` with `TrackingDomains`                           |
| `account.TrackingDomains.GetAsync(trackingDomainId)`    | One tracking domain with what the last check found                    |
| `account.TrackingDomains.VerifyAsync(trackingDomainId)` | The tracking domain as it stands: `State`, `Cname.Check`, `Caa.Check` |
| `account.TrackingDomains.DeleteAsync(trackingDomainId)` | Nothing; new mail stops using it at once                              |

```csharp
using Sendora;

TrackingDomain tracking = await account.TrackingDomains.CreateAsync("links.example.se");
Console.WriteLine($"{tracking.Cname.Type} {tracking.Cname.Host} {tracking.Cname.Value}");
```

An erasure removes one person's data from every server of the account, as a
request under the right to erasure asks. The content of every message to or
from the address, sent and received, is deleted, and the address becomes a
pseudonym in the message log. The erasure is `Pending`, and Sendora carries
it out within a minute. Erasing an address again changes nothing more, and
later mail to or from it is sent and received as before.

| Call                                    | Returns                                                                                   |
| --------------------------------------- | ----------------------------------------------------------------------------------------- |
| `account.Erasures.CreateAsync(address)` | `Erasure`, `Pending`                                                                      |
| `account.Erasures.GetAsync(erasureId)`  | The erasure; once `Done`, its `Pseudonym`, `Messages` and `ReceivedMessages`, for 30 days |

```csharp
using Sendora;

Erasure erasure = await account.Erasures.CreateAsync("anna@example.com");
Console.WriteLine((await account.Erasures.GetAsync(erasure.ErasureId)).Status);
```

A key of the wrong kind fails with `wrong_token_kind`: a server key on the
account's calls, or an account key on a server's.

## Errors

Every failed call throws a `SendoraException`. Its class says what
happened, and its `Code` says why.

| Class                                 | When                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------ |
| `SendoraConnectionException`          | No answer: `connection_failed`                                                       |
| `SendoraTimeoutException`             | An attempt took longer than `Timeout`: `timeout`                                     |
| `SendoraBadRequestException`          | 400                                                                                  |
| `SendoraAuthenticationException`      | 401                                                                                  |
| `SendoraPermissionDeniedException`    | 403                                                                                  |
| `SendoraNotFoundException`            | 404                                                                                  |
| `SendoraConflictException`            | 409                                                                                  |
| `SendoraUnprocessableEntityException` | 422                                                                                  |
| `SendoraRateLimitException`           | 429, `rate_limited` and a used-up cap alike                                          |
| `SendoraServerException`              | 500 or more                                                                          |
| `SendoraApiException`                 | Any other status, such as 402, 410 or 413, and the base of the classes for a status  |
| `SendoraResponseValidationException`  | A 2xx answer that the SDK could not read; the call took effect, so do not send again |
| `SendoraWebhookVerificationException` | `WebhookVerifier`: `invalid_signature`, `stale_signature` or `unexpected_response`   |

`SendoraTimeoutException` derives from `SendoraConnectionException`.
`StatusCode` is `null` when no answer came, and on
`SendoraResponseValidationException` and
`SendoraWebhookVerificationException`. `Message` is the API's message.
Where that would name a key of your own, such as a metadata entry's, the SDK
writes its own message, with `<key>` in the key's place.

These properties read the fields of the API's error. Each is `null` where
the error has none:

- `RetryAfter`, a `TimeSpan`, from the error or else its `Retry-After`
  header;
- `Scope`, whose limit it is, `Limit`, `Cap` and `Used`;
- `ResetsAt`, a `DateTimeOffset`;
- `Max`, the most that there may be;
- `StreamId`, on `recipient_suppressed`;
- `ExistingId`, the id of what already exists;
- `Index`, on `substitution_missing`.

What can hold your own data comes from methods instead, so that a logger
that writes an exception's properties does not write it:

- `GetIssues()`, one `ValidationIssue` per field, with its `Path` and
  `Message`;
- `GetSuppressedRecipients()`, on `recipient_suppressed`;
- `GetAddresses()`, on `test_address_on_live_server`;
- `GetKeys()`, on `substitution_missing`;
- `GetIdempotencyKey()`, the key that a send went under;
- `GetJson()`, the API's error as it came.

```csharp
using Sendora;

try
{
    await sendora.Email.SendAsync(email);
}
catch (SendoraRateLimitException error) when (error.Code == SendoraErrorCode.RateLimited)
{
    Console.WriteLine($"Try again in {error.RetryAfter ?? TimeSpan.FromMinutes(1)}");
}
catch (SendoraRateLimitException error)
{
    Console.WriteLine($"{error.Code}: a cap is used up until {error.ResetsAt}");
}
catch (SendoraException error) when (error.Code == SendoraErrorCode.RecipientSuppressed)
{
    foreach (SuppressedRecipient entry in error.GetSuppressedRecipients())
    {
        Console.WriteLine($"{entry.Address} {entry.Reason}");
    }
}
```

`SendoraErrorCode` has a property for each code, such as `RateLimited` for
`rate_limited`:

| Code                              | Status | Meaning                                                                                                                      |
| --------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `invalid_request`                 | 400    | A field is wrong; `GetIssues()` says which.                                                                                  |
| `idempotency_key_required`        | 400    | A batch was sent without a key, which the SDK always sends.                                                                  |
| `unauthorized`                    | 401    | The key is missing, malformed or revoked.                                                                                    |
| `wrong_token_kind`                | 403    | A server key where an account key is needed, or the reverse; the message names the kind.                                     |
| `send_only_key`                   | 403    | The server key can only send, and the call needs one with full access.                                                       |
| `payment_required`                | 402    | An invoice is unpaid, payment is paused, or the account's plan does not include broadcasts.                                  |
| `account_paused`                  | 403    | Sendora has paused the account.                                                                                              |
| `account_not_active`              | 403    | The account is not approved to send, or not active for an inbound stream.                                                    |
| `tracking_unavailable`            | 403    | A message asked for tracking, and tracking is not open to the account.                                                       |
| `tracking_not_confirmed`          | 409    | A message asked for tracking before an administrator first switched it on in the dashboard.                                  |
| `spam_complaint_locked`           | 403    | Only support can lift a spam-complaint suppression.                                                                          |
| `unsubscribe_locked`              | 403    | Only support can lift a recipient's own unsubscribe.                                                                         |
| `not_found`                       | 404    | No such id on this server, or no such suppressed or not-tracked address.                                                     |
| `domain_exists`                   | 409    | The account already has the domain; `ExistingId` names it.                                                                   |
| `unverified_domain_limit`         | 409    | The account has as many unverified domains as it may; `Max` says how many.                                                   |
| `domain_reserved`                 | 400    | The name is Sendora's own; no account can receive on it.                                                                     |
| `tracking_domain_exists`          | 409    | The account already has the host, or one on that sending domain; `ExistingId` names it.                                      |
| `tracking_domain_limit`           | 409    | The account has as many tracking domains as it may.                                                                          |
| `tracking_host_is_sending_domain` | 422    | The host is a sending domain itself; choose a subdomain.                                                                     |
| `tracking_host_not_verified`      | 422    | The host is not under a verified sending domain of the account.                                                              |
| `tracking_host_taken`             | 409    | Another account holds the host.                                                                                              |
| `inbound_domain_exists`           | 409    | The stream already has a domain (`ExistingId` names it), or another account holds the name verified.                         |
| `webhook_exists`                  | 409    | The server already has a webhook for that URL; `ExistingId` names it.                                                        |
| `webhook_limit`                   | 409    | The server has as many webhooks as it may; `Max` says how many.                                                              |
| `stream_exists`                   | 409    | The server already has a stream with that name; `ExistingId` names it.                                                       |
| `inbound_stream_exists`           | 409    | The server already has a live inbound stream; `ExistingId` names it.                                                         |
| `default_stream`                  | 409    | The default stream cannot be archived.                                                                                       |
| `last_token`                      | 409    | The only live key cannot be revoked.                                                                                         |
| `last_secret`                     | 409    | The only live secret of a webhook cannot be deleted.                                                                         |
| `secret_limit`                    | 409    | The webhook already holds two live secrets; `Max` says how many.                                                             |
| `token_limit`                     | 409    | The server already holds ten live keys; `Max` says how many.                                                                 |
| `server_exists`                   | 409    | The account already has a server with that name.                                                                             |
| `server_limit`                    | 409    | The account has as many servers as it may; `Max` says how many.                                                              |
| `server_reserved`                 | 409    | The server sends Sendora's own mail and cannot be renamed, locked to domains or removed.                                     |
| `server_in_flight`                | 409    | Messages of the server are still being delivered; delete it later.                                                           |
| `request_too_large`               | 413    | The body exceeds 10 MB, or 64 MB for a broadcast. Also the plain-text 413 of the API's proxy.                                |
| `domain_not_found`                | 422    | A name in `ChosenDomains` is no sending domain of the account; the message names it.                                         |
| `from_domain_not_allowed`         | 422    | The server is locked to chosen domains, and the From domain is not one of them.                                              |
| `from_domain_not_verified`        | 422    | The From domain is not a verified sending domain.                                                                            |
| `stream_not_found`                | 422    | The request's `StreamId` names no stream of this server.                                                                     |
| `stream_archived`                 | 422    | The stream is archived and takes no new messages.                                                                            |
| `stream_paused`                   | 422    | Sendora paused the stream after complaints; support resumes it.                                                              |
| `stream_not_sendable`             | 422    | An inbound stream receives mail; it takes no messages and has no list.                                                       |
| `stream_not_broadcast`            | 422    | A broadcast goes on a broadcast stream; this one is transactional.                                                           |
| `substitution_missing`            | 422    | The content names a `{{ key }}` a message does not give; `Index` and `GetKeys()` say which.                                  |
| `broadcast_not_open`              | 409    | The broadcast is completed or cancelled; nothing is left to cancel.                                                          |
| `unsubscribe_placeholder_missing` | 422    | A broadcast message lacks `{{ unsubscribe_url }}` in a part.                                                                 |
| `list_unsubscribe_reserved`       | 422    | Sendora writes List-Unsubscribe on broadcast streams; leave it out.                                                          |
| `recipient_suppressed`            | 422    | Recipients on the suppression list; `GetSuppressedRecipients()` lists them.                                                  |
| `test_address_on_live_server`     | 422    | Addresses at simulator.sendora.se are for test servers; `GetAddresses()` lists them.                                         |
| `stream_kind_not_allowed`         | 422    | A test server has no inbound stream; receive on a live server.                                                               |
| `mode_immutable`                  | 400    | A server's mode is fixed at creation; create a new server for the other mode.                                                |
| `idempotency_key_mismatch`        | 422    | The key was used before with a different body.                                                                               |
| `content_expired`                 | 410    | The stream's `ContentRetentionDays` have passed; the message itself stays.                                                   |
| `content_unreadable`              | 409    | The received message's stored content cannot be opened; Sendora has been told.                                               |
| `rate_limited`                    | 429    | Per-minute limit; `RetryAfter`, `Scope`, `Limit`. Also the plain-text 429 of the API's proxy, for too many requests at once. |
| `daily_cap_reached`               | 429    | The account's daily cap is used up; `Scope`, `Cap`, `Used`, `ResetsAt`.                                                      |
| `monthly_cap_reached`             | 429    | The monthly cap is used up; `Scope`, `Cap`, `Used`, `ResetsAt`.                                                              |
| `sending_disabled`                | 503    | Sending is paused for everyone; `RetryAfter`.                                                                                |
| `connection_failed`               | none   | The request did not reach the API, or its answer was lost; `InnerException` holds the failure.                               |
| `timeout`                         | none   | An attempt took longer than `Timeout`.                                                                                       |
| `unexpected_response`             | any    | Any other answer without a JSON error body, such as a proxy's, or a signed webhook body that is no event.                    |
| `invalid_signature`               | none   | A webhook's signature is missing, malformed or wrong.                                                                        |
| `stale_signature`                 | none   | A webhook's signature is further from your clock than the tolerance.                                                         |

Three more codes, `not_for_connections`, `read_only_connection` and
`test_server_only`, reach only an app connected through Sendora's MCP
server. A key never meets them.

`IsRetryable` is true when waiting and calling again could succeed: after
`rate_limited`, `sending_disabled`, `connection_failed`, `timeout` and every
5xx. It is false for `connection_failed` where a retry would fail the same
way, as on an untrusted certificate. It is also false for
`daily_cap_reached` and `monthly_cap_reached`, which last until `ResetsAt`.

A bad argument throws one of .NET's own exceptions before any request, and
none of them is a `SendoraException`:

- `ArgumentNullException` for a `null`;
- `ArgumentException` for a bad value, such as an id that is empty, `.` or
  `..`, or an API key with a character that no key has;
- `ArgumentOutOfRangeException` for a timeout or a number of retries out of
  its range;
- `InvalidOperationException` for a client without a key;
- `ObjectDisposedException` for a call on a disposed client.

None of their messages shows a key, an address or an id. A call whose
`CancellationToken` is cancelled throws `OperationCanceledException`. A send
that was cancelled may still have reached the API.

## New values and fields

The API may add a value to a set the SDK knows, such as a recipient's
status, before your release does. Each such set is a struct, such as
`RecipientStatus`, with a property for every value that the release knows.
A value newer than the release reads as it was sent, rather than failing
the call. Its `IsKnown` is false, and `ToString()` returns it.

A struct's value is no constant, so compare with `==` rather than in a
`switch`, and handle any other value too:

```csharp
using Sendora;

if (recipient.Status == RecipientStatus.Bounced)
{
    Console.WriteLine($"{recipient.Address} bounced");
}
else if (!recipient.Status.IsKnown)
{
    Console.WriteLine($"A status newer than this release: {recipient.Status}");
}
```

A request can send a newer value too: `new StreamKind("newer_kind")`.

A field newer than your release has no property yet, but every answer keeps
the JSON it was read from. `Json` holds it as a `JsonElement`, and
`ToJson()` returns it as text. Every answer has `FromJson()`, which reads it
back.

## Retries and timeouts

Lost connections, timeouts, `rate_limited`, `sending_disabled` and server
errors are retried with jittered backoff, twice by default. That includes
the plain-text 429 of the proxy in front of the API. A retry waits
`RetryAfter`, the time the API asks for, or else its backoff. All of a
call's waits stay within five seconds, and a call that would wait longer
throws at once, for you to schedule. No other failure is retried, so
`daily_cap_reached` and `monthly_cap_reached` are thrown at once, with
`ResetsAt`.

Nine calls create something or post an event again, so a repeat could do it
twice. They are repeated only after a `rate_limited` or `sending_disabled`
answer, which comes before a call takes effect. They are never repeated
after a lost connection, a timeout or a server error. They are
`Streams.CreateAsync()`, `Webhooks.CreateAsync()`,
`Webhooks.CreateSecretAsync()`, `Webhooks.ReplayAsync()`,
`InboundDomains.CreateAsync()`, `Servers.CreateAsync()`,
`Servers.Tokens.CreateAsync()`, `Domains.CreateAsync()` and
`TrackingDomains.CreateAsync()`. Every other call is repeated after those
failures too. So a delete whose answer was lost can throw `not_found`, and a
cancel `broadcast_not_open`, although it took effect.

`Timeout` bounds a whole attempt, connecting and reading the answer
included, 30 seconds by default. `MaxRetries` of 0 turns retries off.
`WithTimeout()` and `WithMaxRetries()` return a copy of the client that
shares its connections, for one call that may take longer or a job that
must not retry. A copy needs no disposing:

```csharp
using Sendora;

SendoraClient patient = sendora.WithTimeout(TimeSpan.FromMinutes(2)).WithMaxRetries(0);
```

Every call is async. Never block on one with `.Result` or `.Wait()`.

## Proxies and your own HttpClient

The client uses .NET's default proxy, which reads `https_proxy`,
`http_proxy`, `all_proxy` and `no_proxy`, the lowercase name first.
`no_proxy` takes no `*`, and a name without a leading dot matches only
itself. Loopback goes through the proxy unless `no_proxy` lists it. When
none is set, .NET reads the user's settings on Windows and the system's on
macOS.

For anything else, such as another proxy or a private certificate
authority, change the client's own handler:

```csharp
using System.Net;
using Sendora;

using var sendora = new SendoraClient(new SendoraClientOptions
{
    ApiToken = token,
    ConfigureHandler = handler => handler.Proxy = new WebProxy("http://proxy.example.com:3128"),
});
```

In an app with a host, set it beside the app's configuration:

```csharp
using System.Net;
using Sendora;

builder.Services.AddSendora(builder.Configuration);
builder.Services.Configure<SendoraClientOptions>(options =>
    options.ConfigureHandler = handler =>
        handler.Proxy = new WebProxy("http://proxy.example.com:3128"));
```

A private authority's certificate goes in the handler's
`SslOptions.CertificateChainPolicy`. The handler follows no redirect, and
`ConfigureHandler` may not turn redirects on. The API never redirects, and
a redirect could carry the key to another host.

`new SendoraClient(options, httpClient)` sends every call through an
`HttpClient` of yours, for handlers of your own. The SDK still builds each
request with its own headers, speaks HTTP/1.1, and applies its timeout and
its retries.

- In your `SocketsHttpHandler`, set `AllowAutoRedirect` to `false`, so no
  redirect is followed, and `ActivityHeadersPropagator` to `null`, so no
  trace header reaches the API.
- Add no handler that retries, since it would repeat calls under the SDK's
  own retries.
- Your client's own `Timeout`, 100 seconds by default, still ends a call,
  as `timeout`. Set it above the SDK's `Timeout`, or to
  `Timeout.InfiniteTimeSpan`.
- The SDK never disposes your client.

## Testing your code

You can test code that calls Sendora in five ways.

### A fake client

`FakeSendoraClient`, in `Sendora.Testing`, is a `SendoraClient` that sends
nothing. It records each send with its idempotency key, in `SentEmails`,
`SentBatches` and `SentBroadcasts`, and answers as a test server does:

```csharp
using Sendora.Testing;
using Xunit;

public sealed class ReceiptsTest
{
    [Fact]
    public async Task AReceiptNamesItsOrder()
    {
        using var sendora = new FakeSendoraClient();
        var receipts = new Receipts(sendora);

        await receipts.SendAsync(
            new Order("1042", "anna@example.com"), TestContext.Current.CancellationToken);

        SentEmail sent = Assert.Single(sendora.SentEmails);
        Assert.Equal("1042", sent.Email.Metadata["order_id"]);
        Assert.Equal("receipt-1042", sent.IdempotencyKey);
    }
}
```

- `FailNextSend()` makes the next send throw, such as with
  `SendoraException.FromResponse(422, body)`.
- Any other call throws `NotSupportedException` until the test hands the
  fake a resource of its own with `Use()`.
- The fake checks a send's arguments as the client does. What only the API
  refuses, such as an unverified domain, it accepts.
- A send repeated under its idempotency key is recorded again, with a new
  id, where the API would answer with the first.

`AddSendoraFake()` puts a fake in place of each client that the app under
test registered. The app then starts without a key:

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Sendora.Testing;
using Xunit;

public sealed class OrdersTest
{
    [Fact]
    public async Task AnOrderGetsItsReceipt()
    {
        await using var factory = new WebApplicationFactory<Program>().WithWebHostBuilder(
            host => host.ConfigureTestServices(services => services.AddSendoraFake()));
        using var client = factory.CreateClient();

        using var response = await client.PostAsync(
            "/orders/1042/receipt", null, TestContext.Current.CancellationToken);

        var sendora = factory.Services.GetRequiredService<FakeSendoraClient>();
        Assert.Equal("Tack för din beställning", Assert.Single(sendora.SentEmails).Email.Subject);
    }
}
```

- A client under a service key has a fake under the same key. Every call of
  the account's client throws.
- Identity's mails wait in a queue, which the app empties as it stops. So
  take the fake from the services, dispose the factory, and read the fake
  then.
- Let tests use made-up content and addresses, never a customer's, since a
  test that fails prints what it compared.

### A resource of your own

Each resource is an abstract class whose members are virtual. A member that
your subclass leaves out throws `NotSupportedException`, so it overrides
only the calls that your code makes, and keeps compiling as a release adds
calls. NSubstitute and Moq can make a double of one too. Each client has a
protected constructor and virtual properties, for a double of your own, such
as of `SendoraAccountClient`, which has no fake.

```csharp
using Sendora;

public sealed class RecordingEmail : EmailResource
{
    public List<Email> Sent { get; } = [];

    public override Task<AcceptedEmail> SendAsync(
        Email email, CancellationToken cancellationToken = default)
    {
        Sent.Add(email);
        return Task.FromResult(AcceptedEmail.FromJson(
            """
            {"messageId": "0b7c6a55-6f0e-4bd4-9a3c-0f6f2f8d4a11", "status": "accepted",
             "submittedAt": "2026-09-26T10:00:00.000Z", "test": true}
            """));
    }
}
```

An answer has no public constructor, since a new field would change it.
Build one from the API reference's JSON with its `FromJson()`, as above,
and an event the same way. Build an exception from a status and the API's
error body with `SendoraException.FromResponse()`. A new release may read a
field that an older fixture lacks, and the fixture then fails. So refresh
your fixtures from the reference after an upgrade.

### A test server

A test server takes a send as a live one does, through validation, the
suppression list, the log and the webhooks. But it delivers nothing, and it
has no inbound stream. Its keys start `sk_test_`, and
`SendoraKeys.IsTestKey()` tells them apart. An app with a host refuses one
outside `Development` by itself, as "The environment guard" says. Any other
program makes the check itself, at startup. This one counts every
environment but `Development` and `Staging` as production. Like .NET's
host, it takes an unset `DOTNET_ENVIRONMENT` as `Production`:

```csharp
using Sendora;

CreatedServer ci = await account.Servers.CreateAsync(
    new CreateServerRequest { Name = "CI", Mode = ServerMode.Test });

string key = Environment.GetEnvironmentVariable("SENDORA_API_TOKEN") ?? "";
bool production = Environment.GetEnvironmentVariable("DOTNET_ENVIRONMENT")
    is not ("Development" or "Staging");
if (production && SendoraKeys.IsTestKey(key))
{
    throw new InvalidOperationException("A test server's key delivers nothing.");
}
```

Addresses at `simulator.sendora.se` (`hardbounce@`, `softbounce@`,
`deferred@`, `complaint@`, with any `+label`) produce those outcomes, and
any other address is marked delivered. Where the message's tracking is on,
`opened@` and `clicked@` are also opened 5 seconds after their delivery.
`clicked@` is clicked on its first tracked link 5 seconds after that. A
server's mode is fixed when it is created, so going live means a new server
and a new key. Test mail is free and counts against its own monthly cap,
which all of the account's test servers share.

### A stub server

To test the whole client, point `BaseUrl` at a stub server on loopback that
answers with the reference's JSON. `http` is allowed to a loopback address
alone. The SDK repeats a call after a retryable answer, such as a `503`, so
turn retries off in a test that gives one:

```csharp
using Sendora;

using var sendora = new SendoraClient(new SendoraClientOptions
{
    ApiToken = "sk_unit_test",
    BaseUrl = new Uri($"http://127.0.0.1:{port}"),
    MaxRetries = 0,
});
```

### Signed webhooks

`SendoraWebhookExamples` returns an example of each event, with the values
that your test sets. `SendoraWebhookSigner` signs one for a test that posts
it to your endpoint:

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc.Testing;
using Sendora.Testing;
using Xunit;

public sealed class WebhooksTest
{
    [Fact]
    public async Task ABounceIsTaken()
    {
        const string secret = "whsec_test";
        await using var factory = new WebApplicationFactory<Program>().WithWebHostBuilder(
            host => host.UseSetting("Sendora:WebhookSecret", secret));
        using var client = factory.CreateClient();
        string bounced = SendoraWebhookExamples.Bounced(new() { Recipient = "olle@example.com" });

        using var request = SendoraWebhookSigner.CreateRequest(
            "/webhooks/sendora", bounced, secret);
        using var response = await client.SendAsync(
            request, TestContext.Current.CancellationToken);

        Assert.Equal(HttpStatusCode.NoContent, response.StatusCode);
    }
}
```

## What reaches your monitoring

Sendora's packages never put an email address, a subject or a message's
content in your logs, traces, metrics or error reports. No setting changes
that. They record ids, statuses, timings and error codes.

They record them in these places:

| Where                          | What                                                                                                                                                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The `ActivitySource` `Sendora` | A span for each call, with the tags below                                                                                                                                                                                                                          |
| The `Meter` `Sendora`          | `sendora.client.operation.duration`, a histogram in seconds, and `sendora.client.retries`, a counter, each by `sendora.operation` and `error.type`                                                                                                                 |
| The log category `Sendora`     | At `Debug`, each retry with its operation, route, code and delay, and the code of a webhook request that the endpoint refused. At `Warning`, a live key in `Development`, the code of an Identity mail that failed, and how many Identity mails a stop left unsent |
| The health check               | Healthy, or the error code                                                                                                                                                                                                                                         |
| An exception                   | The code, the status, ids, limits, times and a message, and .NET's own exception for a lost connection                                                                                                                                                             |

| A span's tag                                 | What it holds                                                    |
| -------------------------------------------- | ---------------------------------------------------------------- |
| `sendora.operation`                          | The call, such as `Email.Send`                                   |
| `http.request.method`, `url.template`        | The method, and the route's pattern, such as `/v1/messages/{id}` |
| `server.address`                             | The host in `BaseUrl`                                            |
| `http.response.status_code`                  | The last attempt's status, once the API answered it              |
| `http.request.resend_count`                  | How many retries went out, once there was one                    |
| `error.type`                                 | The code of a call that failed                                   |
| `sendora.message.id`, `sendora.broadcast.id` | The id that a single send or a broadcast returned                |

- OpenTelemetry listens through `AddSource("Sendora")` and
  `AddMeter("Sendora")`. No span is made and nothing is measured until
  something listens.
- A tag, metadata, an attachment's name and an idempotency key are not
  recorded either.
- A code that the release does not know is recorded as `unknown`. A call
  whose `CancellationToken` is cancelled has the `error.type` `cancelled`,
  and any other exception than a `SendoraException` has `_OTHER`.
- Only a client registered among an app's services logs.
- What can hold an address or a key of your own comes from an exception's
  methods, such as `GetSuppressedRecipients()`, and never from its
  properties. So a logger that writes the properties writes none of it.
- The SDK's own handler sends no trace header, so none of your `baggage`
  reaches the API. Under an `HttpClient` of yours, .NET's own span shows
  the request's URL, which holds ids alone.

The rule covers what the packages themselves emit. Outside it are a process
dump, a snapshot debugger, and what your own code or handlers log or throw,
such as a whole request or answer. So is .NET's exception for an
attachment's file that cannot be read, whose message gives the path.

## Versions

The packages follow semantic versioning. Only a new major version can break
your code: a renamed or removed class, method or property, a changed type,
default or error code, or a newer floor than .NET 10. A minor version adds
classes, methods, properties, error codes, values of a fixed set or events,
and a patch fixes a bug.

A minor version can add values, events and fields that your release does
not know. Compare a fixed set's values as "New values and fields" says. A
new event arrives as an `UnknownEvent` until you upgrade, and as its own
class after that. Refresh your test fixtures from the reference after an
upgrade, as "A resource of your own" says.

`SendoraClient.Version` returns the release's version.

## Docs

Guides and the HTTP reference: [sendora.se/docs](https://sendora.se/docs).
