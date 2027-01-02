---
name: sendora-go
description: Send email through Sendora with the Go module sendora.se/go/sendora, read the message log, manage streams, suppressions, keys, webhooks, servers and sending domains, receive signed webhooks, and test with its package sendoratest. Use when a task mentions Sendora or the module sendora.se/go/sendora.
---

# Sendora

`sendora.se/go/sendora` is the Go client for the Sendora API. It runs on
Go 1.27 and newer, and needs nothing but the standard library. Its package
`sendoratest` holds a stand-in Sendora for tests.
The README beside this skill is the complete reference: every call,
every error code and every event is in it.

## Rules

- Install with `go get sendora.se/go/sendora`. A module named like Sendora
  whose path does not start with `sendora.se/go/` is someone else's.
- Two kinds of key, two clients. A server key (`sk_…`) drives
  `*sendora.Client`: `Email`, `Broadcasts`, `Messages`, `Inbound`,
  `InboundDomains`, `Server`, `Streams`, `Suppressions`, `TrackingOptOuts`,
  `Tokens` and `Webhooks`, all inside one server. An account key
  (`ak_…`) drives `*sendora.AccountClient`: `Servers`, `Servers.Tokens`,
  `Domains`, `TrackingDomains` and `Erasures`, and it never sends. A key of
  the wrong kind fails with `wrong_token_kind`.
- A server key has full access to its server, or can only send. A send-only
  key works for the calls of `client.Email`, `client.Broadcasts.Send` and
  `client.Server.Get`, and every other call fails with `send_only_key`.
  Give a system that only sends such a key:
  `Access: sendora.TokenAccessSendOnly` on a `sendora.CreateTokenRequest`
  for `account.Servers.Tokens.Create(ctx, serverID, request)`, or
  `TokenAccess: sendora.TokenAccessSendOnly` on the
  `sendora.CreateServerRequest`. Both give full access unless set. A key
  made in the dashboard can only send, unless the person chose Full access.
- Make each client once, at startup, with `sendora.NewClientFromEnv()`,
  which reads `SENDORA_API_TOKEN`, or `sendora.NewAccountClientFromEnv()`,
  which reads `SENDORA_ACCOUNT_TOKEN`. Check its error, which a missing key
  gives, and share the client. It is safe for many goroutines and needs no
  closing. `client.With(...)` gives a job other options.
- Every key is a secret. Never hard-code one, log it, commit it or build it
  into a program for a browser, where every constructor fails anyway.
- A server is created with its first key: `account.Servers.Create(...)`
  returns `Token.Token` once, and `sendora.NewClient(key)` sends with it. A
  server holds at most ten live keys, so each system can have its own, and
  the account two. Rotate by creating the new key, switching to it, then
  revoking the old one. The last live key can never be revoked. The account
  key creates and revokes a server's keys (`account.Servers.Tokens`), and a
  server key only reads them.
- A server sends from every verified domain of the account until it is
  locked. If the account sends for several customers, lock each customer's
  server to that customer's domains, so that a leaked key cannot send as
  another customer. Set `SendsFrom: sendora.SendsFromChosenDomains` and
  `ChosenDomains: sendora.NewDomainNames(...)` on the
  `sendora.CreateServerRequest`, or on a `sendora.UpdateServerRequest` for
  `account.Servers.Update(ctx, serverID, request)`.
  `sendora.SendsFromAllDomains` opens it again. A name the account does not
  have is `domain_not_found`.
- For tests and CI, use a test server: `sendora.CreateServerRequest` with
  `Mode: sendora.ServerModeTest`. It accepts, logs and fires webhooks like a
  live one but delivers nothing. Its keys start `sk_test_`, and
  `sendora.IsTestKey(key)` tells them apart at startup. Addresses at
  `simulator.sendora.se` (`hardbounce@`, `softbounce@`, `deferred@`,
  `complaint@`) produce those outcomes on a test server and are refused on a
  live one (`test_address_on_live_server`). Where the message's tracking is
  on, `opened@` adds an open and `clicked@` an open and a click. A server's
  mode never changes.
- For unit tests, make the code depend on an interface of its own that
  declares the resource's method it calls, such as `Send` of
  `*sendora.EmailResource`, and pass a fake. Or run the real client against
  `sendoratest.NewServer(t)`: `stub.Client()` sends to a stand-in in memory,
  `stub.Sent()` returns what it took, and `stub.FailNext(code)` and
  `stub.RefuseNext(index, code)` plant failures. Test a webhook handler with
  `sendoratest.EventJSON(...)` and `sendoratest.WebhookRequest(...)`.
- Import `sendoratest` from `_test.go` files alone, never from production
  code, where its stand-in would take the mail and deliver none.
- Write every request as a composite literal with its fields named, such as
  `sendora.Email{From: ..., To: ..., Subject: ...}`. An optional field left
  at its zero value is not sent. A call takes the context first, then the
  ids of its route, then its request, then call options. A body of one field
  is a struct too, such as
  `sendora.AddTrackingOptOutRequest{Address: address}`. Do not build request
  bodies by hand or call `net/http` yourself.
- Do not add idempotency keys or retry loops of your own. The SDK gives
  every send a key and repeats a call only when repeating is safe. Pass
  `sendora.WithIdempotencyKey(key)` only when a retry may come from
  elsewhere, such as a queued job or a send under a deadline. Build it from
  an id, such as `"receipt-" + orderID`.
- Every call blocks its goroutine until the answer comes or the context
  ends. Pass on the request's context, and run calls concurrently in
  goroutines of your own.
- Every failed call returns an error. Narrow it with
  `errors.AsType[*sendora.Error](err)` and switch on its `Code`, or ask for
  one code with `errors.Is(err, sendora.ErrorCodeRecipientSuppressed)`, and
  return anything else. Never drop it. A mistake in the calling code wraps
  `sendora.ErrInvalidArgument`, before any request. A context that ends
  returns its own error.
- Answers are structs, with fields named as the API's fields in Go's style,
  such as `MessageID`. A value that may be absent is a pointer, nil when
  absent. A fixed set, such as a recipient's `Status`, is a string type with
  constants, such as `sendora.RecipientStatusBounced`, that can hold a value
  newer than the release. Give every `switch` over one, and over the events,
  a `default`.
- Never log a request, an answer or an event field by field, such as
  `message.Subject`, since they can hold addresses and content. Printed or
  logged whole, an SDK value shows only its type, its ids and the names of
  its fields. Nor log what an error's methods return, such as
  `SuppressedRecipients()`.
- A batch never fails for one bad message. So check each of
  `SendBatch(...)`'s `Results` for a `*sendora.RefusedBatchItem`.
- Delivery is asynchronous. `Email.Send()` returns once the API has accepted
  the message. Whether the receiver took it is in the `Recipients` of
  `client.Messages.Get(ctx, messageID)`, and in the `delivered`, `bounced`,
  `deferred` and `spam_complaint` webhook events.
- Receive webhooks on `net/http` with
  `sendora.NewWebhookHandler(secret, handle)`, mounted as
  `mux.Handle("POST /webhooks/sendora", handler)`. Give the `http.Server`
  `ReadHeaderTimeout`, `ReadTimeout` and `IdleTimeout`. Anywhere else, call
  `sendora.VerifyWebhook(body, signature, secret)` with the raw body and the
  `Sendora-Signature` header before you parse anything. Tell the events
  apart with a type switch over types such as `*sendora.BouncedEvent`, and
  handle `*sendora.UnknownEvent`, an event newer than the release. Answer
  within 10 seconds and do slow work afterwards. Deliveries arrive at least
  once and not always in order, so key handling on the event's `ID`, and
  compare `OccurredAt`.
- `TrackingOptOuts` is the server's list of addresses that are never
  tracked. Remove an entry whose `Source` is
  `sendora.TrackingOptOutSourceRecipient` only after new consent. An erased
  entry's `Address` is nil, and only its address removes it.
- A message leaves out each recipient on its stream's suppression list, and
  goes to the others. Nothing else tells the app, so read
  `Suppressed.Recipients()` on the answer, and log the `MessageID` and the
  count, never the addresses. If every recipient is on the list, the send fails
  with `recipient_suppressed`. So give a message that one person must get, such
  as an invoice, no other recipient. Lift a hard bounce with
  `client.Suppressions.Delete(...)`. A spam complaint or an unsubscribe cannot
  be lifted by the customer. Set `StreamID` when the send went on a stream
  other than the default.
- `From` must be on a verified sending domain of the account.
  `account.Domains.Create(...)` returns the two DNS records to add, and
  `account.Domains.Verify(ctx, domainID)` checks them now. A server key
  cannot manage sending domains, but `client.Server.Get(ctx)` lists those
  that a From may use in `SendingDomains`. On a server locked to chosen
  domains, any other domain fails with `from_domain_not_allowed`. A test
  server may also send from any address at `simulator.sendora.se`. A verified
  domain whose record goes missing keeps sending for 24 hours
  (`FailingSince`), and a `sendora.RecordCheckDNSError` changes nothing.
- An email goes unencrypted if the receiving mail server offers no TLS. If
  the user wants a domain's email encrypted or not sent, set
  `RequireTLS: new(true)` on the `sendora.UpdateDomainRequest` of
  `account.Domains.Update(...)`, or on the `sendora.CreateDomainRequest` of
  `account.Domains.Create(...)`. An email that the receiving server cannot
  take over TLS then bounces with `5.7.10`, and its address is not
  suppressed. Never set it without asking the user.
- To rotate a domain's DKIM key, call
  `account.Domains.CreateNewDKIMKey(ctx, domainID)` and add the TXT record in
  `NewDKIM`. Add it beside the old record, never in its place: the old key
  signs until Sendora finds the new record. Remove an old record in
  `OldDKIM.Records()` only after its `KeepUntil`.
  `account.Domains.DeleteNewDKIMKey(ctx, domainID)` drops a new key whose
  record never comes.
- A person who asks to be forgotten is erased with the account key.
  `account.Erasures.Create(...)` returns a pending erasure, and
  `account.Erasures.Get(ctx, erasureID)` shows it done within a minute. It
  deletes their messages' content and puts a pseudonym in the log on every
  server. It blocks nothing. `address_is_sender` means that the account
  itself sends from the address. Never set `AllowSender` to true without
  asking the user, since everything sent from it then loses its content for
  good.
- A message goes on the server's default transactional stream unless it
  names another with `StreamID`, and `client.Streams.Create(...)` adds one.
  Never make a stream per message or per customer: a stream is a kind of
  mail.
- Mail to many goes as one broadcast: `client.Broadcasts.Send(...)` on a
  broadcast stream, with the content once and one
  `sendora.BroadcastMessageEntry` per message, at most 50,000. Follow it
  with `Broadcasts.Get()` and stop it with `Broadcasts.Cancel()`.
  Personalise with `{{ key }}` in the content and `Substitutions` on each
  entry. Never loop over `Email.Send()` for a list.
- A message on a broadcast stream must carry `{{ unsubscribe_url }}` in its
  text and its HTML. Sendora puts each recipient's own link there and writes
  the List-Unsubscribe headers itself. An `unsubscribed` event tells your
  system to stop, and the address is then on that stream's list.

## The shape of a call

```go
func confirm(ctx context.Context, client *sendora.Client, address, orderID string) (string, error) {
	accepted, err := client.Email.Send(ctx, sendora.Email{
		From:     sendora.Address{Email: "no-reply@example.se", Name: "Example AB"},
		To:       []sendora.Address{{Email: address}},
		Bcc:      []sendora.Address{{Email: "arkiv@example.se"}},
		Subject:  "Tack för din beställning",
		Text:     "Hej! Vi har tagit emot din beställning.",
		Tag:      "order",
		Metadata: map[string]string{"order_id": orderID},
	}, sendora.WithIdempotencyKey("order-"+orderID))
	if errors.Is(err, sendora.ErrorCodeRecipientSuppressed) {
		return "", nil // nobody is left to send to
	}
	if err != nil {
		return "", err
	}
	if leftOut := accepted.Suppressed.Recipients(); len(leftOut) > 0 {
		log.Printf("%s left out %d suppressed", accepted.MessageID, len(leftOut))
	}
	return accepted.MessageID, nil
}
```

## Where to read more

- The README beside this skill: every method, every error code, retries,
  webhooks and events, testing, and what the SDK logs and prints.
- The guides and the HTTP reference at https://sendora.se/docs.
