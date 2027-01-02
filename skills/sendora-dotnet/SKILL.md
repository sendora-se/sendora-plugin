---
name: sendora-dotnet
description: Send email through Sendora with the NuGet packages Sendora, Sendora.AspNetCore, Sendora.FluentEmail and Sendora.Testing, read the message log, manage streams, suppressions, keys, webhooks, servers and sending domains, and receive signed webhooks. Use when a task mentions Sendora or one of those packages.
---

# Sendora

Sendora's .NET packages run on .NET 10 and newer. `Sendora` is the client
for the API. `Sendora.AspNetCore` receives webhooks and sends the mails of
ASP.NET Core Identity. `Sendora.FluentEmail` is a sender for FluentEmail,
and `Sendora.Testing` holds a fake client for tests.
The README beside this skill is the complete reference: every call,
every error code and every event is in it.

## Rules

- Install with `dotnet add package`. Add `Sendora.Testing` to test projects
  alone, since a fake in production loses the app's mail. A package named
  like Sendora whose owner on NuGet.org is not `Sendora` is someone else's.
- Two kinds of key, two clients. A server key (`sk_…`) drives
  `SendoraClient`: `Email`, `Broadcasts`, `Messages`, `Inbound`,
  `InboundDomains`, `Server`, `Streams`, `Suppressions`,
  `TrackingOptOuts`, `Tokens` and `Webhooks`, all inside one server.
  An account key (`ak_…`) drives `SendoraAccountClient`: `Servers`,
  `Servers.Tokens`, `Domains`, `TrackingDomains` and `Erasures`, and it
  never sends. A key of the wrong kind fails with `wrong_token_kind`.
- A server key has full access to its server, or can only send. A send-only
  key calls `Email`, `Broadcasts.SendAsync()` and `Server.GetAsync()`, and
  every other call fails with `send_only_key`. Give a system that only
  sends such a key: `Access = TokenAccess.SendOnly` on a
  `CreateTokenRequest` for
  `account.Servers.Tokens.CreateAsync(serverId, request)`, or
  `TokenAccess = TokenAccess.SendOnly` on the `CreateServerRequest`. Both
  default to `Full`. A key made in the dashboard can only send, unless the
  person chose Full access.
- In an app with a host, register the client with
  `builder.Services.AddSendora(builder.Configuration)`, and take
  `SendoraClient` in a constructor. The key is `ConnectionStrings:sendora`,
  `Sendora:ApiToken` or the variable `SENDORA_API_TOKEN`. In development,
  set it with `dotnet user-secrets`. Any other program calls
  `SendoraClient.FromEnvironment()` once, at startup, and shares the client.
- Every key is a secret. Never hard-code one, log it, commit it or ship it
  to a browser, a Blazor WebAssembly app or a phone.
- An app that sends on several servers registers each further client with
  `AddKeyedSendora("broadcasts", builder.Configuration)`, and takes it with
  `[FromKeyedServices("broadcasts")]`. `AddSendoraAccount()` registers
  `SendoraAccountClient`.
- A host whose environment is not `Development` refuses to start with a
  test server's key. Give it a live key. Set `Sendora:AllowTestKey` only
  for a copy that should deliver nothing.
- A server is created with its first key:
  `account.Servers.CreateAsync(...)` returns `Token.Token` once, and
  `new SendoraClient(key)` sends with it. A server holds at most ten live
  keys, so each system can have its own, and the account two. Rotate by
  creating the new key, switching to it, then revoking the old one. The
  last live key can never be revoked. The account key creates and revokes
  a server's keys (`account.Servers.Tokens`), and a server key only reads
  them.
- A server sends from every verified domain of the account until it is
  locked. If the account sends for several customers, lock each customer's
  server to that customer's domains, so that a leaked key cannot send as
  another customer. Set `SendsFrom = SendsFrom.ChosenDomains` and
  `ChosenDomains` on the `CreateServerRequest`, or on an
  `UpdateServerRequest` for `account.Servers.UpdateAsync(serverId, request)`.
  `SendsFrom.AllDomains` opens it again. A name the account does not have is
  `domain_not_found`.
- For tests and CI, use a test server: `CreateServerRequest` with
  `Mode = ServerMode.Test`. It accepts, logs and fires webhooks like a live
  one but delivers nothing. Its keys start `sk_test_`, and
  `SendoraKeys.IsTestKey(key)` tells them apart. Addresses at
  `simulator.sendora.se` (`hardbounce@`, `softbounce@`, `deferred@`,
  `complaint@`) produce those outcomes on a test server and are refused on
  a live one (`test_address_on_live_server`). Where the message's tracking
  is on, `opened@` adds an open and `clicked@` an open and a click. A
  server's mode never changes.
- For unit tests, pass `FakeSendoraClient`, and read `SentEmails`,
  `SentBatches` and `SentBroadcasts`. In the tests of a whole app, call
  `services.AddSendoraFake()` after the app's own registrations. To answer
  another call, override it in a subclass of its resource, such as
  `MessagesResource`, and hand that to `Use()`. Build answers with
  `AcceptedEmail.FromJson(...)` and the like, and exceptions with
  `SendoraException.FromResponse(...)`.
- Build every request with an object initializer, such as `new Email`. The
  ids of a path come first, then the request, then the
  `CancellationToken`, which you always pass on. A body of one field takes
  that field, such as `TrackingOptOuts.AddAsync(address)`. Do not build request
  bodies by hand or call `HttpClient` yourself.
- Do not add idempotency keys, retry loops or a resilience handler of your
  own. The SDK gives every send a key and repeats a call only when
  repeating is safe, within five seconds of waiting. A call that then
  throws with `IsRetryable` may be tried again later, such as from a queued
  job. Pass a key after the request only when a retry may come from
  another process like that. Build it from an id, such as
  `$"receipt-{order.Id}"`.
- Every call is async. Await it, and never block on it with `.Result` or
  `.Wait()`.
- Every failed call throws a `SendoraException`. Catch its subclass, or
  filter on `error.Code == SendoraErrorCode.RecipientSuppressed` and the
  like, and let anything else go on. Never swallow it. A bad argument throws
  one of .NET's own exceptions before any request.
- Answers are immutable classes, with properties named as the API's fields.
  An absent value is `null`. A fixed set, such as a recipient's `Status`, is
  a struct that can hold a value newer than the release. Compare it with
  `==`, and handle any other value too. Write an answer out with `ToJson()`.
- Never log a request, an answer or an event whole, nor what a `Get…()`
  method of an exception returns, since they can hold addresses and content.
  The packages' own traces, metrics and logs hold none, and nor do an
  exception's message and properties.
- A batch never throws for one bad message. So check each of
  `SendBatchAsync(...)`'s `Results` for a `RefusedBatchItem`.
- Delivery is asynchronous. `Email.SendAsync()` returns `Accepted`. Whether
  the receiver took the message is in
  `(await sendora.Messages.GetAsync(messageId)).Recipients`, and in the
  `delivered`, `bounced`, `deferred` and `spam_complaint` webhook events.
- Receive webhooks in ASP.NET Core with
  `app.MapSendoraWebhooks<MailEvents>("/webhooks/sendora")`, where
  `MailEvents` derives from `SendoraWebhookHandler` and overrides methods
  such as `OnBouncedAsync()`. The secret is `Sendora:WebhookSecret`.
  Anywhere else, call `Verify()` of a `WebhookVerifier` with the raw body
  and the `Sendora-Signature` header before you parse anything, and handle
  `UnknownEvent`, an event that the release cannot read. Answer within 10
  seconds and do slow work afterwards. Deliveries arrive at least once and
  not always in order, so key handling on `Id`, and compare `OccurredAt`, or
  an `inbound` event's `ReceivedAt`.
- Send the mails of ASP.NET Core Identity with
  `AddSendoraIdentityEmailSender<TUser>(options => options.From = ...)`,
  never with a sender of your own that awaits the API. Such a sender shows
  whether an account exists. In the Blazor template, remove the line that
  registers `IdentityNoOpEmailSender`. In `RegisterConfirmation.razor`,
  remove the `else if` block that checks for it, the field
  `emailConfirmationLink` and the markup that shows its link, or the build
  warns.
- With FluentEmail, use the maintained packages, `jcamp.FluentEmail.*`, and
  `AddFluentEmail("no-reply@example.se").AddSendoraSender()`. An
  `IFluentEmail` is one mail and keeps its recipients, so take a new one
  from `IFluentEmailFactory` for each mail. A send that fails gives an
  unsuccessful response rather than an exception, so check
  `response.Successful`. A mail that left out a suppressed recipient is
  successful, and only a warning in the app's log tells. A header that Sendora
  writes itself throws, and so do two different tags, unless a header such as
  `X-Sendora-Tag` sets one.
- `TrackingOptOuts` is the server's list of addresses that are never
  tracked. Remove an entry whose `Source` is `Recipient` only after new
  consent. An entry's `Address` is `null` when only a hash of it is left,
  and only its address removes it.
- A message leaves out each recipient on its stream's suppression list, and
  goes to the others. Nothing else tells the app, so read `Suppressed` on the
  answer, and log the `MessageId` and the count, never the addresses. If every
  recipient is on the list, the send throws `recipient_suppressed`. So give a
  message that one person must get, such as an invoice, no other recipient.
  Lift a hard bounce with `Suppressions.DeleteAsync(...)`. A spam complaint or
  an unsubscribe cannot be lifted by the customer. Set `StreamId` when the send
  went on a stream other than the default.
- `From` must be on a verified sending domain of the account.
  `account.Domains.CreateAsync(domain)` returns the two DNS records to add,
  and `account.Domains.VerifyAsync(domainId)` checks them now. A server key
  cannot manage sending domains, but `Server.GetAsync()` lists those that a
  From may use in `SendingDomains`. On a server locked to chosen domains,
  any other domain fails with `from_domain_not_allowed`. A test server may
  also send from any address at `simulator.sendora.se`. A verified domain
  whose record goes missing keeps sending for 24 hours (`FailingSince`), and
  a `DnsError` changes nothing.
- An email goes unencrypted if the receiving mail server offers no TLS. If
  the user wants a domain's email encrypted or not sent, set
  `RequireTls = true` on the `UpdateDomainRequest` of
  `account.Domains.UpdateAsync(domainId, request)`, or on the
  `CreateDomainRequest` of `account.Domains.CreateAsync(request)`. An email
  that the receiving server cannot take over TLS then bounces with
  `5.7.10`, and its address is not suppressed. Never set it without asking
  the user.
- To rotate a domain's DKIM key, call
  `account.Domains.CreateNewDkimKeyAsync(domainId)` and add the TXT record in
  `NewDkim`. Add it beside the old record, never in its place: the old key
  signs until Sendora finds the new record. Remove an old record in
  `OldDkim` only after its `KeepUntil`.
  `account.Domains.DeleteNewDkimKeyAsync(domainId)` drops a new key whose
  record never comes.
- A person who asks to be forgotten is erased with the account key.
  `account.Erasures.CreateAsync(address)` returns a pending erasure, and
  `account.Erasures.GetAsync(erasureId)` shows it `Done` within a minute. It
  deletes their messages' content and puts a pseudonym in the log on every
  server. It blocks nothing. `address_is_sender` means that the account
  itself sends from the address. Never set `AllowSender` on a
  `CreateErasureRequest` without asking the user, since everything sent from
  the address then loses its content for good.
- A message goes on the server's default transactional stream unless it
  names another with `StreamId`, and `Streams.CreateAsync()` adds one. Never
  make a stream per message or per customer: a stream is a kind of mail.
- Mail to many goes as one broadcast: `Broadcasts.SendAsync()` on a
  broadcast stream, with the content once and one `BroadcastMessageEntry`
  per message, at most 50,000. Follow it with `Broadcasts.GetAsync()` and
  stop it with `Broadcasts.CancelAsync()`. Personalise with `{{ key }}` in
  the content and `Substitutions` on each entry. Never loop over
  `Email.SendAsync()` for a list.
- A message on a broadcast stream must carry `{{ unsubscribe_url }}` in its
  text and its HTML. Sendora puts each recipient's own link there and writes
  the List-Unsubscribe headers itself. An `unsubscribed` event tells your
  system to stop, and the address is then on that stream's list.

## The shape of a call

```csharp
using Microsoft.Extensions.Logging;
using Sendora;

public sealed class Confirmations(SendoraClient sendora, ILogger<Confirmations> logger)
{
    public async Task<string?> SendAsync(
        string address, string orderId, CancellationToken cancellationToken)
    {
        try
        {
            AcceptedEmail accepted = await sendora.Email.SendAsync(
                new Email
                {
                    From = new("no-reply@example.se", "Example AB"),
                    To = [address],
                    Bcc = ["arkiv@example.se"],
                    Subject = "Tack för din beställning",
                    Text = "Hej! Vi har tagit emot din beställning.",
                    Tag = "order",
                    Metadata = { ["order_id"] = orderId },
                },
                cancellationToken);
            if (accepted.Suppressed.Count > 0)
            {
                logger.LogWarning(
                    "{MessageId} left out {Count} suppressed",
                    accepted.MessageId, accepted.Suppressed.Count);
            }
            return accepted.MessageId;
        }
        catch (SendoraException error) when (error.Code == SendoraErrorCode.RecipientSuppressed)
        {
            return null; // nobody is left to send to
        }
    }
}
```

## Where to read more

- The README beside this skill: every method, every error code, the settings,
  retries, webhooks and events, testing, and what reaches your monitoring.
- The guides and the HTTP reference at https://sendora.se/docs.
