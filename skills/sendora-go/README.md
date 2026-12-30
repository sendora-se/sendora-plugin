# Sendora for Go

The Go module for [Sendora](https://sendora.se), email through an API
and SMTP. It runs on Go 1.27 and newer, and needs nothing but the standard
library. Every call takes a `context.Context` first and returns an error.
A request is a struct whose fields you name, and an optional field left at
its zero value is not sent. A call that the API or the network fails
returns a `*sendora.Error`, whose `Code` says why.

| Package                             | What it holds                                                                                                               |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `sendora.se/go/sendora`             | The clients for the whole API, the check of a webhook's signature, and a handler for `net/http` that receives webhooks      |
| `sendora.se/go/sendora/sendoratest` | For your tests alone: a stand-in Sendora in memory that records what it is sent, and signed examples of every webhook event |

This README covers both.

## Install

```sh
go get sendora.se/go/sendora
```

- The module needs Go 1.27 or newer, as its `go.mod` says. With an older
  Go, `go get` fetches a newer toolchain first. Where `GOTOOLCHAIN` is
  `local`, as in Docker's `golang` images, the build fails instead, with a
  message that names Go 1.27.
- The module requires no other module, so your build fetches nothing else.
- The module reads and writes JSON with `encoding/json/v2`. So it does not
  build under `GOEXPERIMENT=nojsonv2`, which leaves that package out.
- `sendoratest` comes with the module. Import it from your `_test.go` files
  alone, as "Testing your code" says.
- The module is for servers. Anyone can read a key inside a program that
  runs in a browser, so every constructor fails in a program built for
  `GOOS=js`. A program built for WASI runs on a server, and there they work.
- A program on an older Go sends over SMTP instead, as the SMTP guide at
  [sendora.se/docs](https://sendora.se/docs) shows.

## Send an email

```go
package main

import (
	"context"
	"log"
	"os"

	"sendora.se/go/sendora"
)

func main() {
	client, err := sendora.NewClientFromEnv() // the key from SENDORA_API_TOKEN
	if err != nil {
		log.Fatal(err)
	}

	invoice, err := os.ReadFile("faktura.pdf")
	if err != nil {
		log.Fatal(err)
	}

	accepted, err := client.Email.Send(context.Background(), sendora.Email{
		From:    sendora.Address{Email: "no-reply@example.se", Name: "Example AB"},
		To:      []sendora.Address{{Email: "anna@example.com"}},
		Subject: "Din faktura för september",
		Text:    "Hej Anna, fakturan finns bifogad.",
		Attachments: []sendora.Attachment{
			{Name: "faktura.pdf", Content: invoice, ContentType: "application/pdf"},
		},
		Tag:      "invoice",
		Metadata: map[string]string{"invoice_id": "2026-0912"},
	})
	if err != nil {
		log.Fatal(err)
	}
	log.Print(accepted.MessageID)
}
```

Save it as `main.go` in a module of your own, and run it with `go run .`.

## The two clients

Your Sendora account has servers. A server is a sender of its own, with
its own keys, streams, message log, suppressions and webhooks, and it is
live or a test server for life.

Two kinds of key, two clients. `*sendora.Client` takes a server key (`sk_…`)
and works inside one server: sending, broadcasts, the log,
received mail, streams, suppressions, the not-tracked list, keys, webhooks
and the server's own limits. `*sendora.AccountClient` takes an account key
(`ak_…`) and manages the account: its servers, their keys, its sending and
tracking domains, and erasures. You create a server key in the dashboard,
on the server's **API keys** tab. Both kinds of key are secrets. Keep them in
your backend, and never ship one to a browser or an app.

A server key has full access to its server, or can only send. One made in
the dashboard can only send, unless you choose **Full access** there. It
works for the calls of `client.Email`, `client.Broadcasts.Send` and
`client.Server.Get`. Every other call needs full access, and fails with
`send_only_key` without it.

Each field of a client, such as `client.Email`, is a resource that holds
that part's calls, such as `*sendora.EmailResource`.

You make a client in these ways:

- `sendora.NewClientFromEnv()` reads the key from `SENDORA_API_TOKEN`, and
  `sendora.NewAccountClientFromEnv()` from `SENDORA_ACCOUNT_TOKEN`. Both read
  the API's address from `SENDORA_BASE_URL` when it is set. An empty
  variable counts as unset, and an option wins over a variable.
- `sendora.NewClient(key)` and `sendora.NewAccountClient(key)` take the key
  from your code, and read no variable.

Each also takes the options below. A constructor strips the whitespace
around a key. Without a key, or with one that holds a character that no key
has, it returns nil and an error that wraps `sendora.ErrInvalidArgument`.
The error names the parameter or the variable, never the key. So make the
client as your program starts, and a missing key stops it at once.

| Option                                | Default                  | What it sets                                                                          |
| ------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------- |
| `sendora.WithBaseURL(url)`            | `https://api.sendora.se` | The API's address: https, or http to `localhost` or a loopback address alone          |
| `sendora.WithAttemptTimeout(timeout)` | 30 seconds               | How long one attempt may take, from its request to the last byte of its answer        |
| `sendora.WithMaxRetries(retries)`     | 2                        | How many times a failed call is repeated; 0 turns retries off                         |
| `sendora.WithHTTPClient(httpClient)`  | The SDK's own            | An `*http.Client` of yours, as "Proxies and your own http.Client" says                |
| `sendora.WithLogger(logger)`          | None                     | A `*slog.Logger` that each retry is logged to, as "What the SDK logs and prints" says |

Make one client for each key, and share it. A client is safe for use by many
goroutines at once. Every client that the SDK makes shares one transport and
its connections, so a client for each server opens no more connections than
one would. A client needs no closing, since idle connections close by
themselves. Printed or logged, a client shows its base URL, never its key.

`client.With(options...)` and `account.With(options...)` return a copy of
the client with more options, which shares its key and its connections.
Here a job that must not wait on retries sends through one:

```go
once, err := client.With(sendora.WithMaxRetries(0))
if err != nil {
	return err
}
_, err = once.Email.Send(ctx, email)
return err
```

In a web app, make the client as the app starts, and share it with your
handlers:

```go
package main

import (
	"fmt"
	"log"
	"net/http"
	"time"

	"sendora.se/go/sendora"
)

func main() {
	client, err := sendora.NewClientFromEnv()
	if err != nil {
		log.Fatal(err) // no key: the app stops as it starts
	}

	mux := http.NewServeMux()
	mux.HandleFunc("POST /orders/{id}/receipt", func(writer http.ResponseWriter, request *http.Request) {
		orderID := request.PathValue("id")
		accepted, err := client.Email.Send(request.Context(), sendora.Email{
			From:     sendora.Address{Email: "no-reply@example.se", Name: "Example AB"},
			To:       []sendora.Address{{Email: "anna@example.com"}}, // from your database
			Subject:  "Tack för din beställning",
			Text:     "Hej! Vi har tagit emot beställning " + orderID + ".",
			Metadata: map[string]string{"order_id": orderID},
		}, sendora.WithIdempotencyKey("receipt-"+orderID))
		if err != nil {
			http.Error(writer, "Try again later.", http.StatusServiceUnavailable)
			return
		}
		fmt.Fprintln(writer, accepted.MessageID)
	})

	server := &http.Server{
		Addr:              ":8080",
		Handler:           mux,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       15 * time.Second,
		IdleTimeout:       time.Minute,
	}
	log.Fatal(server.ListenAndServe())
}
```

## Requests

Every request is a struct, such as `sendora.Email`, which you write as a
composite literal with its fields named. An optional field that you leave at
its zero value, such as `""`, `0` or nil, is not sent. A required field, such
as `Subject`, is always sent as it stands. A slice that is empty but not nil
is sent as `[]`. A call takes its request by value, so it never keeps or
changes yours.

Every method takes a `context.Context` first, then the ids of its route,
then its request, and last its call options, which the tables below leave
out. The one call option is `sendora.WithIdempotencyKey`, which the sends
alone take. A body of one field is a struct too, such as
`sendora.CreateDomainRequest{Domain: "example.se"}`.

An `Email` has these fields:

| Field                      | What it holds                                                             |
| -------------------------- | ------------------------------------------------------------------------- |
| `From`                     | The sender, on a verified sending domain that the server may send from    |
| `To`, `Cc`, `Bcc`          | The recipients, at most 50 in all                                         |
| `Subject`, `Text`, `HTML`  | The content, with at least one of `Text` and `HTML`, which the API checks |
| `Headers`                  | Headers of your own, such as `Reply-To`                                   |
| `Attachments`              | Files, at most 20, in a message of at most 10 MB, counted after base64    |
| `Tag`, `Metadata`          | Your own, which the log and the webhooks give back                        |
| `StreamID`                 | The stream that it goes on, the default transactional stream when empty   |
| `TrackOpens`, `TrackLinks` | Whether it is tracked, as "Sending" says; nil lets its stream decide      |

An address is a `sendora.Address`, with `Email` and an optional `Name`. The
names in `Headers`, `Metadata` and `Substitutions` are your own. The SDK
sends each as you wrote it, and sorts the pairs by name.

An attachment is a `sendora.Attachment`. `Name` is the file's name as the
recipient sees it, and `Content` its bytes, such as `os.ReadFile` returns.
`ContentType` sets its type, and `ContentID` makes it an inline image, which
the HTML shows through `cid:` and the id. Without a content type, the
attachment goes as `application/octet-stream`.

`TrackOpens` and `TrackLinks` are each a `*bool`, since `false` turns
tracking off where the stream has it on. `new(false)` sets one in an
expression.

A string must be UTF-8. One that is not fails before any request, with an
error that wraps `sendora.ErrInvalidArgument`. So does an id that is empty,
`.` or `..`. The message names the field or the parameter, never its value.

### Answers

Every answer is a struct with a field for each of the API's fields, named as
the API names it in Go's style, such as `MessageID` for `messageId`. A call
returns a pointer to its answer, which is yours. A time is a `time.Time` in
UTC. A field that may hold no value is a pointer, nil when it holds none, and
no other field is. An empty list or map is nil. A field from a fixed set is a
string type, as "New values and fields" says.

Printed or logged, an answer shows its type, its ids and the names of the
fields set, never their values. `encoding/json` still writes every field,
since a program that marshals an answer asks for its content.

## Sending

| Call                                  | Returns                                                                       |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| `client.Email.Send(ctx, email)`       | `*sendora.AcceptedEmail` with `MessageID`, `Status`, `SubmittedAt` and `Test` |
| `client.Email.SendBatch(ctx, emails)` | `*sendora.BatchResult` with `Results`, one per message in order; 100 at most  |

A `Status` of `sendora.AcceptedEmailStatusAccepted` means that the message
is stored and queued for delivery. Delivery, deferral, bounce and complaint
arrive later, as events on the message and as webhooks. `Test` is true when
a test server took the message, which it never delivers.

An idempotency key names a send, so that a retry cannot send it twice. The
SDK makes a random UUID for every send, and repeats it on each retry. Give
your own with the call option `sendora.WithIdempotencyKey(key)` when a retry
may come from elsewhere, such as a queued job.

The API remembers an accepted send's key for 24 hours. The same key with the
same body returns that send's answer again, and with a different body fails
with `idempotency_key_mismatch`. A key is 1 to 255 printable ASCII
characters, with no space at either end. Any other key fails before anything
is sent, and so does a key given to any call but `Email.Send`,
`Email.SendBatch` and `Broadcasts.Send`. When a send fails, the error's
`IdempotencyKey()` returns the key that it went under.

A send that your context ends returns the context's own error, which holds
no key, and the send may still have reached the API. So give a send under a
deadline a key of your own. Repeat the same email under that key within 24
hours, and it goes once:

```go
ctx, cancel := context.WithTimeout(ctx, 10*time.Second)
defer cancel()

_, err := client.Email.Send(ctx, email, sendora.WithIdempotencyKey("receipt-"+orderID))
if errors.Is(err, context.DeadlineExceeded) {
	// The send may have gone. Send it again later under the same key.
	return sendLater(orderID)
}
return err
```

An email's `TrackOpens` and `TrackLinks` switch tracking on or off for that
message, whatever its stream's switches say. Left nil, the stream decides.
`true` fails with `tracking_not_confirmed` until an administrator has
switched tracking on for a stream in the dashboard. Where Sendora has not
opened tracking to the account, it fails with `tracking_unavailable`.

A batch never fails for one refused message. Each of its `Results` is a
`*sendora.AcceptedBatchItem` with the `MessageID`, or a
`*sendora.RefusedBatchItem` with the `Code` and the `Message`. A refused
item's methods give what only some refusals carry, as an error's methods do,
such as `RetryAfter()` and `SuppressedRecipients()`. Both kinds have
`Index`, the message's place in the list, counted from 0. A retried batch
returns the messages sent before as accepted, with `Replayed` set.

```go
batch, err := client.Email.SendBatch(ctx, emails, sendora.WithIdempotencyKey("invoices-2026-09"))
if err != nil {
	return err
}
for _, result := range batch.Results {
	if refused, ok := result.(*sendora.RefusedBatchItem); ok {
		fmt.Println(refused.Index, refused.Code, refused.Message)
	}
}
```

## Messages

| Call                                                             | Returns                                                                                                           |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `client.Messages.Get(ctx, messageID)`                            | `*sendora.MessageDetail`: the message with its recipients, `Tracking`, its attachments described and its `Events` |
| `client.Messages.Search(ctx, search)`                            | `*sendora.MessagePage` with `Messages` and `Next`, newest first                                                   |
| `client.Messages.SearchAll(ctx, search)`                         | Every match, page by page, as an `iter.Seq2[*sendora.Message, error]`                                             |
| `client.Inbound.Get(ctx, inboundMessageID)`                      | `*sendora.InboundMessageDetail`: envelope, addresses, headers, text, HTML, attachments described                  |
| `client.Inbound.Search(ctx, search)`                             | `*sendora.InboundPage` of received mail with `Messages` and `Next`, newest first                                  |
| `client.Inbound.SearchAll(ctx, search)`                          | Every received match, page by page, as an `iter.Seq2[*sendora.InboundMessage, error]`                             |
| `client.Inbound.Raw(ctx, inboundMessageID)`                      | The raw message, `message/rfc822`, as a `[]byte`                                                                  |
| `client.Inbound.Attachment(ctx, inboundMessageID, attachmentID)` | An attachment's content, as a `[]byte`                                                                            |

A search with nothing set, such as `sendora.MessageSearch{}`, matches
everything.

An inbound stream can also receive on a domain of yours. Every address on
it, whatever the local part, lands on the stream. Claim the domain with the
stream's id, and add the two records that the answer gives: an MX that names
Sendora and a TXT record that proves the claim. Mail is accepted once both
are seen. A stream holds one domain, and the first account to verify a name
holds it.

| Call                                                 | Returns                                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `client.InboundDomains.Create(ctx, request)`         | `*sendora.InboundDomain` with `MX` and `TXT` to add                                  |
| `client.InboundDomains.List(ctx)`                    | `*sendora.InboundDomainList` with `Domains`                                          |
| `client.InboundDomains.Get(ctx, inboundDomainID)`    | One domain with the state of its records                                             |
| `client.InboundDomains.Verify(ctx, inboundDomainID)` | `*sendora.VerifiedInboundDomain`, with a `sendora.RecordCheck` per record in `Check` |
| `client.InboundDomains.Delete(ctx, inboundDomainID)` | Nothing; mail to it is refused from then on                                          |

`sendora.CreateInboundDomainRequest` sets `StreamID` and `Domain`. A
`sendora.RecordCheck` is `RecordCheckOk`, `RecordCheckMissing`,
`RecordCheckMismatch` or `RecordCheckDNSError`.

`sendora.MessageSearch` sets the filters of `Messages.Search`:

- `Recipient`, a whole address or three characters or more of one;
- `StreamID`, `BroadcastID` and `Tag`;
- `Status`, from one to five `sendora.RecipientStatus` values:
  `RecipientStatusQueued`, `RecipientStatusDelivered`,
  `RecipientStatusDeferred`, `RecipientStatusBounced` or
  `RecipientStatusExpired`;
- `From` and `To`, each a `time.Time`;
- `Limit`, 1 to 100 and 50 by default, and `After`, the previous page's
  `*Next`.

A sent message's body is never returned, and the log keeps messages for 13
months.

`sendora.InboundSearch` sets the filters of `Inbound.Search`. They are
`StreamID`, and `From`, the sender's address. `Recipient` is the address of
yours that the mail went to, and `MailboxHash`, a `*string`, the text after a
plus sign in it. `ReceivedFrom` and `ReceivedTo` take a `time.Time`, and
`Limit` and `After` work as above.

`SearchAll`, `ListAll` and `ListAllDeliveries` each return an `iter.Seq2`,
which you range over. Each fetches a page only when your loop reaches it,
and follows `Next` until the last page. Break out of the loop to stop. Each page is a call of its own,
with its own retries. A page that fails yields its error once, with a nil
item, and ends the loop.

Where mail is tracked, each `MessageRecipient` has `Tracked`, `Opens`,
`Clicks`, `FirstOpenAt` and `FirstHumanOpenAt`. `Messages.Get` adds
`Tracking`, and its timeline, `Events`, holds events of the types
`TimelineEventTypeOpen` and `TimelineEventTypeClick`. Each such event's
`Tracking` says what is known of the open or the click, such as whether a
machine made it. An administrator switches tracking on for a stream in the
dashboard. A message's own `TrackOpens` and `TrackLinks` win over the
stream's.

```go
message, err := client.Messages.Get(ctx, messageID)
if err != nil {
	return err
}
delivered := 0
for _, recipient := range message.Recipients {
	if recipient.Status == sendora.RecipientStatusDelivered {
		delivered++
	}
}
fmt.Println(delivered, "of", len(message.Recipients), "delivered")

bounced := sendora.MessageSearch{
	Status: []sendora.RecipientStatus{sendora.RecipientStatusBounced},
	From:   time.Date(2026, 9, 1, 0, 0, 0, 0, time.UTC),
}
for found, err := range client.Messages.SearchAll(ctx, bounced) {
	if err != nil {
		return err
	}
	fmt.Println(found.MessageID, found.Subject)
}
```

## Streams

Every message goes on a stream of its server. A server starts with a
default transactional stream, and you add more: transactional and broadcast
ones, and one inbound stream, which receives mail at its `InboundAddress`
instead of sending. Each sending stream has a suppression list of its own.
Its `TrackOpens` and `TrackLinks` show its tracking switches, which an
administrator moves in the dashboard. Each call returns a stream as a
`sendora.MessageStream`.

| Call                                           | Returns                                                                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `client.Streams.Create(ctx, request)`          | `*sendora.MessageStream`; a taken name is `stream_exists`, a second inbound stream `inbound_stream_exists`, both with `ExistingID()` |
| `client.Streams.List(ctx)`                     | `*sendora.StreamList` with `Streams`, archived ones included                                                                         |
| `client.Streams.Get(ctx, streamID)`            | One stream                                                                                                                           |
| `client.Streams.Update(ctx, streamID, change)` | The updated stream                                                                                                                   |
| `client.Streams.Archive(ctx, streamID)`        | The stream with `ArchivedAt`; it takes no new messages from then on                                                                  |

`sendora.CreateStreamRequest` sets `Kind`, a `sendora.StreamKind`, and
`Name`. `sendora.UpdateStreamRequest` sets `Name`, and an inbound stream's
`ContentRetentionDays`, from 1 to 30. `ResetContentRetentionDays` puts the
days back to the default of 30. A change that sets both fails before any
request, and the API refuses one that sets nothing.

```go
stream, err := client.Streams.Create(ctx, sendora.CreateStreamRequest{
	Kind: sendora.StreamKindTransactional,
	Name: "Aviseringar",
})
if err != nil {
	return err
}
_, err = client.Email.Send(ctx, sendora.Email{
	From:     sendora.Address{Email: "no-reply@example.se"},
	To:       []sendora.Address{{Email: "anna@example.com"}},
	Subject:  "Leveransen är på väg",
	Text:     "Hej Anna, paketet lämnade lagret i dag.",
	StreamID: stream.StreamID,
})
return err
```

## Broadcasts

A broadcast is one message to many on a broadcast stream, sent as a whole:
the content once, and one entry per message. It holds up to 50,000 messages
and 50 MB as built. Each entry becomes a message of its own in the log, with
its own events and webhooks, which carry the `BroadcastID`.

Every recipient gets their own unsubscribe link where `{{ unsubscribe_url }}`
stands, which the text and the HTML must each have. Addresses on the
stream's suppression list are dropped, and counted in `Suppressed`. The SDK
sets an idempotency key, so a retry returns the same broadcast, and
`sendora.WithIdempotencyKey` gives your own.

An entry's `Substitutions`, up to 20 strings, replace `{{ key }}` in the
subject, the text and the HTML, escaped in the HTML. A key that the content
names and an entry lacks fails with `substitution_missing`. A broadcast's
`TrackOpens` and `TrackLinks` apply to every message, as a send's do.

| Call                                         | Returns                                                                                                                |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `client.Broadcasts.Send(ctx, broadcast)`     | `*sendora.AcceptedBroadcast` with `BroadcastID`, `Total`, `Suppressed` and `Test`                                      |
| `client.Broadcasts.Get(ctx, broadcastID)`    | `*sendora.BroadcastDetail` with `Status`, `Released`, `Failed`, `Opened`, `Clicked` and `Links`                        |
| `client.Broadcasts.List(ctx, query)`         | `*sendora.BroadcastPage` with `Broadcasts` and `Next`, newest first; `sendora.BroadcastQuery` sets `Limit` and `After` |
| `client.Broadcasts.Cancel(ctx, broadcastID)` | The cancelled `*sendora.Broadcast`; what had not left counts as failed                                                 |

`sendora.SendBroadcastRequest` has `Messages`, and the fields of an `Email`
other than its recipients. A `sendora.BroadcastMessageEntry` has `To`, `Cc`
and `Bcc`, and `Substitutions`, `Headers` and `Metadata` of its own.
`Released` counts the messages handed to the mail server so far. `Failed`
counts those that could not be, the ones that a cancel held back included.

```go
accepted, err := client.Broadcasts.Send(ctx, sendora.SendBroadcastRequest{
	StreamID: "7c9e6679-7425-40de-944b-e07fc1f90ae7",
	From:     sendora.Address{Email: "nyheter@example.se", Name: "Example AB"},
	Subject:  "Nyheter i oktober, {{ first_name }}",
	Text:     "Hej! Här är månadens nyheter. Vill du inte ha fler? {{ unsubscribe_url }}",
	Messages: []sendora.BroadcastMessageEntry{
		{To: []sendora.Address{{Email: "anna@example.com"}}, Substitutions: map[string]string{"first_name": "Anna"}},
		{To: []sendora.Address{{Email: "bo@example.com"}}, Substitutions: map[string]string{"first_name": "Bo"}},
	},
})
if err != nil {
	return err
}
progress, err := client.Broadcasts.Get(ctx, accepted.BroadcastID)
if err != nil {
	return err
}
fmt.Println(progress.Status, progress.Released, "of", progress.Total)
```

## Suppressions

Suppressions are the addresses that a stream no longer sends to: hard
bounces, spam complaints, unsubscribes and entries added by hand in the
dashboard. An entry's `Reason` is `SuppressionReasonHardBounce`,
`SuppressionReasonSpamComplaint`, `SuppressionReasonUnsubscribe` or
`SuppressionReasonManual`. A send to one of them fails with
`recipient_suppressed`.

| Call                                       | Returns                                                                                                                    |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `client.Suppressions.List(ctx, query)`     | `*sendora.SuppressionPage` with `Suppressions` and `Next`; `sendora.SuppressionQuery` sets `StreamID`, `Limit` and `After` |
| `client.Suppressions.ListAll(ctx, query)`  | Every entry, page by page                                                                                                  |
| `client.Suppressions.Delete(ctx, request)` | Nothing; the address may be sent to again                                                                                  |

Every sending stream has a list of its own. Without a `StreamID`, the calls
mean the default transactional stream. A spam complaint or a recipient's own
unsubscribe cannot be lifted this way (`spam_complaint_locked`,
`unsubscribe_locked`). Only Sendora's support can, at the recipient's own
request. The error of a refused send gives the list's stream from
`StreamID()`, and its recipients from `SuppressedRecipients()`.

```go
err := client.Suppressions.Delete(ctx, sendora.DeleteSuppressionRequest{Address: "anna@example.com"})
if errors.Is(err, sendora.ErrorCodeNotFound) {
	return nil // the address was not on the list
}
return err
```

## The not-tracked list

These are the addresses that the server never tracks, on any of its
streams. Mail to one still goes out, untracked, and its opens and clicks of
mail already sent are not recorded.

| Call                                          | Returns                                                                                                                 |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `client.TrackingOptOuts.List(ctx, query)`     | `*sendora.TrackingOptOutPage` with `TrackingOptOuts` and `Next`; `sendora.TrackingOptOutQuery` sets `Limit` and `After` |
| `client.TrackingOptOuts.ListAll(ctx, query)`  | Every entry, page by page                                                                                               |
| `client.TrackingOptOuts.Add(ctx, request)`    | The new `*sendora.TrackingOptOut`, or the entry that the address had                                                    |
| `client.TrackingOptOuts.Delete(ctx, request)` | Nothing; `not_found` if the address is not listed                                                                       |

An entry's `Source` is `TrackingOptOutSourceManual`, or
`TrackingOptOutSourceRecipient` if the recipient asked for it. Remove a
recipient's own entry only after new consent. An entry's `Address` is nil
when only a keyed hash of it is left, after an erasure or when the recipient
asked from mail that had left the log. `Delete` finds that entry too, by its
address, and nothing else removes it.

To let a recipient ask, write `{{ tracking_opt_out_url }}` in the text or the
HTML of a message on any stream. Each recipient then gets a copy with their
own link to a page in Swedish and English. Its button lists the address with
the `Source` `TrackingOptOutSourceRecipient`, and sends the
`tracking_opted_out` event.

```go
_, err := client.TrackingOptOuts.Add(ctx, sendora.AddTrackingOptOutRequest{Address: "anna@example.com"})
return err
```

## Keys

A server key with full access reads the keys of its own server. The
`Access` of each is `TokenAccessFull` or `TokenAccessSendOnly`. The account
key creates and revokes them, under `account.Servers.Tokens`, and so does a
person, in the dashboard.

| Call                              | Returns                                                   |
| --------------------------------- | --------------------------------------------------------- |
| `client.Tokens.List(ctx)`         | `*sendora.TokenList` with `Tokens`, revoked ones included |
| `client.Tokens.Get(ctx, tokenID)` | One `*sendora.Token`, without its value                   |

## The server

`client.Server` reads the key's own server: its name and id, and whether it
is live or a test server. It lists every limit that a send on it must keep
to. A limit's `Scope` says whose it is: `LimitScopeAccount` for the
account's, `LimitScopeServer` for the server's own, or `LimitScopeTest` for
what the account's test servers share. Each limit counts its `Period`,
`LimitPeriodMinute`, `LimitPeriodDay` or `LimitPeriodMonth`, and says what
that period has used. An account can have a daily cap beside its
monthly cap.

`SendingDomains` lists the domains that a From address may use: every
verified sending domain of the account. If the server is locked to chosen
domains, it lists the verified ones of those alone. On a test server,
`simulator.sendora.se` comes last.

`InboundCap` is the account's monthly cap on received mail, apart from the
limits on sending, with its `Limit`, `Used` and `ResetsAt`. Past it, mail to
the account is refused for now, so senders retry. It is nil on a test
server, and for an account whose plan includes no received mail.

| Call                     | Returns                                                                                                                      |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `client.Server.Get(ctx)` | `*sendora.OwnServer` with `Mode`, `Limits`, each with `Used` and `ResetsAt`, `InboundCap`, and `SendingDomains` to send from |

```go
own, err := client.Server.Get(ctx)
if err != nil {
	return err
}
for _, limit := range own.Limits {
	fmt.Println(limit.Scope, limit.Period, limit.Used, "of", limit.Limit)
}
for _, sending := range own.SendingDomains {
	fmt.Println(sending.Domain)
}
```

## Webhooks

A webhook is an https URL of yours, which Sendora posts events to as they
happen. Each delivery is signed with a secret that the API shows once, at
creation. A webhook holds up to two secrets at a time, so a new one can be
rolled in beside the old one. Every delivery is then signed with each, the
newest first, and you delete the old secret once your receiver has switched.

| Call                                                       | Returns                                                                                                          |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `client.Webhooks.Create(ctx, request)`                     | `*sendora.CreatedWebhook` with its `Secret`, once                                                                |
| `client.Webhooks.List(ctx)`                                | `*sendora.WebhookList` with `Webhooks`                                                                           |
| `client.Webhooks.Get(ctx, webhookID)`                      | One `*sendora.Webhook`                                                                                           |
| `client.Webhooks.Delete(ctx, webhookID)`                   | Nothing; pending deliveries are dropped                                                                          |
| `client.Webhooks.ListDeliveries(ctx, webhookID, query)`    | `*sendora.DeliveryPage` with `Deliveries` and `Next`; `sendora.DeliveryQuery` sets `Status`, `Limit` and `After` |
| `client.Webhooks.ListAllDeliveries(ctx, webhookID, query)` | Every delivery, page by page                                                                                     |
| `client.Webhooks.Replay(ctx, webhookID, deliveryID)`       | The `*sendora.Delivery`, queued again                                                                            |
| `client.Webhooks.CreateSecret(ctx, webhookID)`             | `*sendora.CreatedWebhookSecret`, a second secret with its `Secret` value, once                                   |
| `client.Webhooks.DeleteSecret(ctx, webhookID, secretID)`   | Nothing; the webhook's last secret is refused                                                                    |

`sendora.CreateWebhookRequest` sets `URL`, the `Events` it takes, each a
`sendora.WebhookEventName`, and a `StreamID` to hear only one stream. With
`Events` nil, a webhook takes every event but `opened` and `clicked`, of
which one recipient can make many. An empty list that is not nil is sent
as `[]`, which the API refuses. Its `InboundContent` is
`sendora.InboundContentFull`, the default, or
`sendora.InboundContentReference`, which leaves a received message's content
out of the `inbound` event.

Events about a message are `delivered`, `bounced`, `deferred`,
`spam_complaint` and `unsubscribed`. Each has `MessageID`, `StreamID`,
`Recipient`, `OccurredAt`, `ServerID`, `BroadcastID`, `Test`, your `Tag` and
`Metadata`, and `Details` from the recipient's mail server or Sendora. A
`bounced` event's `Details.Hard` says whether it was a hard bounce, which puts
the address on the stream's suppression list. Its `Details.Expired` says
whether the message expired after repeated deferrals. For `unsubscribed`,
`Details.Source` is `UnsubscribeSourceLink` or `UnsubscribeSourceOneClick`.

`opened` and `clicked` are about a tracked copy, and go only to a webhook
that names them. They have the fields of the events about a message. Their
`Details` say whether a machine did it, and for `clicked` give the `Link`.

`tracking_opted_out` says that a recipient asked not to be tracked. It has
the fields of the events about a message, except `Details`.

`cap_warning` and `cap_reached` are about usage, with `Scope`, `Cap`, `Used`,
`OccurredAt` and the period, `PeriodStart` to `PeriodEnd`.
`inbound_cap_warning` and `inbound_cap_reached` say that received mail nears
or reaches the account's monthly cap, with the same fields except `Scope`.

`inbound` is about a message received on an inbound stream. It has
`InboundMessageID`, `EnvelopeRecipient`, `ReceivedAt`, the sizes and the
`Authentication` verdicts. For a webhook whose `InboundContent` is
`sendora.InboundContentFull`, `Content` holds the message itself: `From`,
`To`, `Subject`, `Text`, `HTML`, `Attachments` and the rest.
`Content.ContentOmitted` says why a part was left out.
`ContentOmittedTooLarge` means that the text or the HTML was too large, and
`Inbound.Raw` downloads the whole message. `ContentOmittedExpired` means that
the stream's `ContentRetentionDays` have passed. An attachment's bytes come
from `Inbound.Attachment`.

Every event has `ID`, the delivery's id, and `Attempt`. Answer 2xx within 10
seconds. Any other answer, or none in time, fails the attempt. A failed
delivery is retried with growing delays for about a day, each attempt
signed anew, and is then dead until you replay it. Deliveries arrive at
least once and not always in order. So key your handling on `ID`, and
compare `OccurredAt`, or the `ReceivedAt` of `inbound`.

### Receiving on net/http

`sendora.NewWebhookHandler(secret, handle)` returns a
`*sendora.WebhookHandler`, an `http.Handler` that checks each delivery and
calls your function with its event:

```go
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"time"

	"sendora.se/go/sendora"
)

func main() {
	hooks, err := sendora.NewWebhookHandler(os.Getenv("SENDORA_WEBHOOK_SECRET"), handle)
	if err != nil {
		log.Fatal(err) // no secret: the app stops as it starts
	}

	mux := http.NewServeMux()
	mux.Handle("POST /webhooks/sendora", hooks)
	server := &http.Server{
		Addr:              ":8080",
		Handler:           mux,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       15 * time.Second,
		IdleTimeout:       time.Minute,
	}
	log.Fatal(server.ListenAndServe())
}

func handle(ctx context.Context, event sendora.Event) error {
	bounced, ok := event.(*sendora.BouncedEvent)
	if !ok {
		return nil // every other event
	}

	// False for a delivery that it has seen, and for one older than what it knows.
	isNews, err := customers.RecordBounce(ctx, bounced.ID, bounced.Recipient, bounced.OccurredAt)
	if err != nil {
		return err // a 500, so Sendora delivers the event again
	}
	if isNews && bounced.Details.Hard {
		go notifySupport(bounced.MessageID) // slow work, which the answer does not wait for
	}
	return nil
}
```

`customers` and `notifySupport` stand for your own code. The function keys
on the delivery's id, and hands what takes longer to a goroutine. A
goroutine's work is lost if the app stops, so keep work that must not be
lost in your database instead.

- The secret is the webhook's. An empty one fails `NewWebhookHandler` with an
  error that wraps `sendora.ErrInvalidArgument`, so an app without one stops
  as it starts. A second webhook gets a handler of its own, under its own
  secret.
- A missing, malformed or stale signature gets 400 before the body is read.
  A body that its signature does not match, or that is no event, gets 400
  too. The answer holds the error's code alone, as plain text.
- The handler takes a body of up to 20 MiB, the largest delivery that
  Sendora sends. It answers 413 to a larger one, which it never reads whole.
- It gives the body 10 seconds to arrive, the time that Sendora waits for
  an answer, in place of your server's `ReadTimeout`.
- It calls your function with the request's context. It answers 204 when
  the function returns nil, and 500 when it returns an error, and Sendora
  then delivers the event again. It logs nothing of the body or of your
  error.
- `sendora.WithTolerance` and `sendora.WithHandlerLogger`, after the
  function, set its tolerance and its logger. The tolerance is five minutes
  by default, as in "Receiving elsewhere".
- The zero value of `http.Server` sets no limit at all. So set
  `ReadHeaderTimeout`, `ReadTimeout` and `IdleTimeout` on the server that
  serves the handler, as above. They bound its other routes, and a request
  until it reaches the handler.
- Sendora posts only to public https URLs. So in development, a test of
  yours posts the signed examples of `sendoratest` to your handler, with no
  tunnel.

| `event`               | Type                              |
| --------------------- | --------------------------------- |
| `delivered`           | `*sendora.DeliveredEvent`         |
| `bounced`             | `*sendora.BouncedEvent`           |
| `deferred`            | `*sendora.DeferredEvent`          |
| `spam_complaint`      | `*sendora.SpamComplaintEvent`     |
| `unsubscribed`        | `*sendora.UnsubscribedEvent`      |
| `opened`              | `*sendora.OpenedEvent`            |
| `clicked`             | `*sendora.ClickedEvent`           |
| `tracking_opted_out`  | `*sendora.TrackingOptedOutEvent`  |
| `cap_warning`         | `*sendora.CapWarningEvent`        |
| `cap_reached`         | `*sendora.CapReachedEvent`        |
| `inbound`             | `*sendora.InboundEvent`           |
| `inbound_cap_warning` | `*sendora.InboundCapWarningEvent` |
| `inbound_cap_reached` | `*sendora.InboundCapReachedEvent` |
| any other             | `*sendora.UnknownEvent`           |

A type switch tells the events apart, and needs a `default` for the events
that a newer release adds. Each type embeds `sendora.EventInfo`, with `ID`,
`Attempt` and `Event`, which `Info()` returns too. The eight events about a
message, from `delivered` to `tracking_opted_out`, also embed
`sendora.MessageInfo`, which holds what they share. So each is a
`sendora.MessageEvent`, whose `Message()` returns that part, and one
`case sendora.MessageEvent:` takes them all.

A signed event that this release cannot read, one newer than it, is an
`*sendora.UnknownEvent` with its body in `JSON`, rather than an error. So
your handler still answers it with 204. Upgrade to read it as its type.

### Receiving elsewhere

`sendora.VerifyWebhook(body, signature, secret)` makes the same checks for a
framework that is not `net/http`. It takes the raw body exactly as it
arrived, the `Sendora-Signature` header and the webhook's secret, and
returns the event. Answer 400 when it returns a `*sendora.Error`, and 2xx to
every event that you have taken.

```go
func receive(body []byte, signature, secret string) int {
	event, err := sendora.VerifyWebhook(body, signature, secret)
	if errors.Is(err, sendora.ErrInvalidArgument) {
		return http.StatusInternalServerError // no secret is set, and Sendora retries
	}
	if err != nil {
		return http.StatusBadRequest
	}
	switch event := event.(type) {
	case *sendora.BouncedEvent:
		if event.Details.Hard {
			fmt.Println(event.MessageID, "bounced for good")
		}
	case *sendora.InboundEvent:
		if event.Content != nil {
			fmt.Println(event.InboundMessageID, "arrived with its content")
		}
	case *sendora.UnknownEvent:
		fmt.Println("an event newer than this release:", event.Event)
	default:
		// every other event
	}
	return http.StatusNoContent
}
```

- Take the body as bytes, before anything parses it. A body that a framework
  decoded and wrote out again fails the check.
- A missing header is `""`, which fails with `invalid_signature`.
- A signature more than five minutes from your clock fails with
  `stale_signature`. `sendora.WithTolerance(tolerance)`, after the secret,
  sets another tolerance.
- A wrong signature fails with `invalid_signature`.
- A signed body that is not an event fails with `unexpected_response`.
- An empty secret fails with an error that wraps `sendora.ErrInvalidArgument`
  instead. Otherwise an unset variable would refuse every delivery as if its
  signature were wrong. Answer it with 500, since the fault is your
  program's.

The signature is `Sendora-Signature: t=<unix seconds>,v1=<hex>[,v1=<hex>]`,
one `v1` per secret of the webhook. Each is an HMAC-SHA256 with that
secret over `<t>.<raw body>`, compared in constant time, and the one that
your secret produces is enough. To roll a secret, create the new one with
`Webhooks.CreateSecret`, and move your receiver to it while both sign every
delivery. Then delete the old one.

## The account: servers, keys, domains and erasures

An account key (`ak_…`) manages the account and never sends. An
administrator creates one in the dashboard under
**Account** › **Account keys**, and the account holds up to two live ones.

```go
account, err := sendora.NewAccountClientFromEnv() // the key from SENDORA_ACCOUNT_TOKEN
if err != nil {
	return err
}

created, err := account.Servers.Create(ctx, sendora.CreateServerRequest{Name: "Fakturering"})
if err != nil {
	return err
}
client, err := sendora.NewClient(created.Token.Token)
if err != nil {
	return err
}
_, err = client.Email.Send(ctx, email)
return err
```

A server is created with its default transactional stream and its first
key, whose value is in the answer this once. A server holds up to ten live
keys, so each system can have its own, and never falls below one. To
rotate a key, create the new one, switch to it, and revoke the old one.

| Call                                                    | Returns                                                                                       |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `account.Servers.Create(ctx, request)`                  | `*sendora.CreatedServer` with its first key as `Token`, once; a taken name is `server_exists` |
| `account.Servers.List(ctx)`                             | `*sendora.ServerList` with `Servers`, oldest first                                            |
| `account.Servers.Get(ctx, serverID)`                    | One `*sendora.Server`                                                                         |
| `account.Servers.Update(ctx, serverID, request)`        | The server after the change; if one part is refused, nothing changes                          |
| `account.Servers.Delete(ctx, serverID)`                 | Nothing; `server_in_flight` while its messages are still being delivered                      |
| `account.Servers.Tokens.Create(ctx, serverID, request)` | `*sendora.CreatedToken` with its `Token` value, once; an eleventh live key is `token_limit`   |
| `account.Servers.Tokens.List(ctx, serverID)`            | `*sendora.TokenList` with `Tokens`, revoked ones included                                     |
| `account.Servers.Tokens.Get(ctx, serverID, tokenID)`    | One key, without its value                                                                    |
| `account.Servers.Tokens.Revoke(ctx, serverID, tokenID)` | Nothing; the last live key is refused (`last_token`)                                          |

A live key is one that is not revoked. A key's value is left out when the
SDK prints or logs an answer, so a logged answer does not show it. Read it
from the field `Token`, which `encoding/json` writes too. A webhook's secret
is kept the same way.

`sendora.CreateServerRequest` sets `Name`, and `Mode`,
`sendora.ServerModeLive` by default or `sendora.ServerModeTest`.
`sendora.UpdateServerRequest` sets a new `Name`. Both can also lock the
server to chosen domains, as below. `sendora.CreateTokenRequest` sets a new
key's `Name`, and its `Access`.

A key made here has full access, unless `Access` is
`sendora.TokenAccessSendOnly`. The same goes for a new server's first key
and `TokenAccess` on `sendora.CreateServerRequest`. A key's access never
changes.

Give a system that only sends, over the API or SMTP, a send-only key. A
send-only key cannot read your log, your received email or your suppression
lists, and it cannot change a setting. Whoever gets hold of it can still send
as you until you revoke it.

```go
created, err := account.Servers.Tokens.Create(ctx, serverID, sendora.CreateTokenRequest{
	Name:   "Fakturasystemet",
	Access: sendora.TokenAccessSendOnly,
})
if err != nil {
	return err
}
fmt.Println(created.Prefix, created.Access)
```

Sending domains belong to the account. Every server sends from them, unless
it is locked to some of them. A domain sends once both DNS records are
seen. A lookup that fails at the resolver, `RecordCheckDNSError`, changes
nothing. A verified domain whose record goes missing keeps sending for 24
hours while the account's administrators are told, and `FailingSince` says
when that began.

| Call                                             | Returns                                                                       |
| ------------------------------------------------ | ----------------------------------------------------------------------------- |
| `account.Domains.Create(ctx, request)`           | `*sendora.SendingDomain` with `ReturnPath` (CNAME) and `DKIM` (TXT) to add    |
| `account.Domains.List(ctx)`                      | `*sendora.DomainList` with `Domains`                                          |
| `account.Domains.Get(ctx, domainID)`             | One domain with the state of its records                                      |
| `account.Domains.Update(ctx, domainID, request)` | The domain after the change                                                   |
| `account.Domains.Verify(ctx, domainID)`          | `*sendora.VerifiedDomain`, with a `sendora.RecordCheck` per record in `Check` |
| `account.Domains.Delete(ctx, domainID)`          | Nothing; mail from it is refused from then on                                 |

```go
domain, err := account.Domains.Create(ctx, sendora.CreateDomainRequest{Domain: "example.se"})
if err != nil {
	return err
}
fmt.Println(domain.ReturnPath.Type, domain.ReturnPath.Host, domain.ReturnPath.Value)
fmt.Println(domain.DKIM.Type, domain.DKIM.Host, domain.DKIM.Value)
```

Sendora sends an email over TLS if the receiving mail server offers it, and
unencrypted if it does not. Set `RequireTLS` on a domain, as you add it or
later, and its email goes over TLS or not at all:

```go
domain, err := account.Domains.Update(ctx, domainID, sendora.UpdateDomainRequest{RequireTLS: new(true)})
if err != nil {
	return err
}
fmt.Println(domain.RequireTLS)
```

The change holds for every email accepted from then on, whichever server,
key or stream sends it. An email that the receiving server cannot take over
TLS bounces after about two hours, with the code `550` and the status
`5.7.10`. The bounce suppresses no address. TLS protects an email on its way
to that server, not in the recipient's mailbox.

If you send for several customers, lock each customer's server to that
customer's domains. A key that leaks from one customer's site then cannot
send as another.

```go
locked, err := account.Servers.Update(ctx, serverID, sendora.UpdateServerRequest{
	SendsFrom:     sendora.SendsFromChosenDomains,
	ChosenDomains: sendora.NewDomainNames("example.se"),
})
if err != nil {
	return err
}
fmt.Println(locked.ChosenDomains.Names())
```

`ChosenDomains` takes 1 to 100 of the account's sending domains, verified
or not, and replaces the ones the server had. `CreateServerRequest` sets
both fields too, so a server can be locked from its first key.
`sendora.SendsFromAllDomains` opens it again. An administrator can do the
same in the dashboard. Every server in an answer has both `SendsFrom` and
`ChosenDomains`, whose `Names()` returns a slice.

A domain that is removed from the account leaves every lock. A locked
server that has none left sends nothing until you choose another or open
it.

A tracking domain is the host that tracked links and the open pixel use: a
subdomain of a verified sending domain, with one CNAME record to add. CAA
records above it must let Let's Encrypt issue its certificate. A host whose
records are not right within 7 days is removed.

| Call                                                    | Returns                                                               |
| ------------------------------------------------------- | --------------------------------------------------------------------- |
| `account.TrackingDomains.Create(ctx, request)`          | `*sendora.TrackingDomain` with `CNAME` to add                         |
| `account.TrackingDomains.List(ctx)`                     | `*sendora.TrackingDomainList` with `TrackingDomains`                  |
| `account.TrackingDomains.Get(ctx, trackingDomainID)`    | One tracking domain with what the last check found                    |
| `account.TrackingDomains.Verify(ctx, trackingDomainID)` | The tracking domain as it stands: `State`, `CNAME.Check`, `CAA.Check` |
| `account.TrackingDomains.Delete(ctx, trackingDomainID)` | Nothing; new mail stops using it at once                              |

```go
tracking, err := account.TrackingDomains.Create(ctx, sendora.CreateTrackingDomainRequest{Host: "links.example.se"})
if err != nil {
	return err
}
fmt.Println(tracking.CNAME.Type, tracking.CNAME.Host, tracking.CNAME.Value)
```

An erasure removes one person's data from every server of the account, as
a request under the right to erasure asks. The content of every message to
or from the address, sent and received, is deleted, and the address becomes
a pseudonym in the message log. The erasure is pending, and Sendora carries
it out within a minute. Erasing an address again changes nothing more, and
later mail to or from it is sent and received as before.

| Call                                    | Returns                                                                                                |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `account.Erasures.Create(ctx, request)` | `*sendora.Erasure`, `ErasureStatusPending`                                                             |
| `account.Erasures.Get(ctx, erasureID)`  | The erasure; once `ErasureStatusDone`, its `Pseudonym`, `Messages` and `ReceivedMessages`, for 30 days |

```go
erasure, err := account.Erasures.Create(ctx, sendora.CreateErasureRequest{Address: "anna@example.com"})
if err != nil {
	return err
}
later, err := account.Erasures.Get(ctx, erasure.ErasureID)
if err != nil {
	return err
}
fmt.Println(later.Status)
```

A key of the wrong kind fails with `wrong_token_kind`: a server key on the
account's calls, or an account key on a server's.

## Errors

Every call that the API or the network fails returns a `*sendora.Error`,
and so does a webhook that fails its check. Its `Code` says why.
`StatusCode` is the answer's status, or 0 when no answer came, and
`Message` says why in words. Narrow an error with `errors.AsType`, or
`errors.As`, and switch on its code:

```go
_, err := client.Email.Send(ctx, email)
failure, ok := errors.AsType[*sendora.Error](err)
if !ok {
	return err // nil, or an error of your context or your code
}
switch failure.Code {
case sendora.ErrorCodeRateLimited:
	wait, given := failure.RetryAfter()
	if !given {
		wait = time.Minute
	}
	return sendAfter(wait)
case sendora.ErrorCodeDailyCapReached, sendora.ErrorCodeMonthlyCapReached:
	resets, _ := failure.ResetsAt()
	return sendAfter(time.Until(resets))
case sendora.ErrorCodeRecipientSuppressed:
	for _, entry := range failure.SuppressedRecipients() {
		fmt.Println(entry.Address, entry.Reason)
	}
	return nil
default:
	return err
}
```

An `ErrorCode` is an error too, so `errors.Is(err, sendora.ErrorCodeNotFound)`
finds a code anywhere in a chain of wrapped errors. `Error()` returns the
code, the status and the message, as in
`sendora: not_found (404): No such id.`. A call that got no answer adds Go's
own error, which names the request's method and URL.

`Message` is the API's message. For `invalid_request` with issues, and for
`substitution_missing`, the API's message would name a key of yours. So the
SDK writes its own, with `<key>` in the key's place, and `JSON()` keeps the
API's.

`Code`, `StatusCode` and `Message` hold none of your data. Everything else
comes from a method. Each of these returns a value and whether the error has
one, as in `wait, ok := failure.RetryAfter()`:

- `RetryAfter()`, how long to wait before calling again;
- `Scope()`, whose limit or cap refused the call, and `Limit()`, `Cap()` and
  `Used()`;
- `ResetsAt()`, when the day's or the month's count starts again;
- `Max()`, the most that there may be;
- `StreamID()`, on `recipient_suppressed`;
- `ExistingID()`, the id of what already exists;
- `Index()`, on `substitution_missing`.

What can hold your own data comes from methods alone, so that no printer or
logger of fields writes it. Each returns nil when the error has none, and
`IdempotencyKey()` returns the key and whether there is one:

- `Issues()`, one `sendora.ValidationIssue` per field, with its `Path` and
  `Message`;
- `SuppressedRecipients()`, on `recipient_suppressed`, each a
  `sendora.SuppressedRecipient` with its `Address` and `Reason`;
- `Addresses()`, on `test_address_on_live_server`;
- `Keys()`, on `substitution_missing`;
- `IdempotencyKey()`, the key that a send went under;
- `JSON()`, the API's error as it came.

`Retryable()` reports whether waiting and calling again could succeed, as
"Retries and timeouts" says. `Unwrap()` returns Go's own error on a call
that got no answer, so that `errors.As` finds a `*tls.CertificateVerificationError`
or a `*net.DNSError` in it.

`sendora.ErrorCode` has a constant for each code, named after the code in
Go's style, such as `sendora.ErrorCodeRateLimited` for `rate_limited`:

| Code                              | Status | Meaning                                                                                                                                      |
| --------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `invalid_request`                 | 400    | A field is wrong; `Issues()` says which.                                                                                                     |
| `idempotency_key_required`        | 400    | A batch was sent without a key, which the SDK always sends.                                                                                  |
| `unauthorized`                    | 401    | The key is missing, malformed or revoked.                                                                                                    |
| `wrong_token_kind`                | 403    | A server key where an account key is needed, or the reverse; the message names the kind.                                                     |
| `send_only_key`                   | 403    | The server key can only send, and the call needs one with full access.                                                                       |
| `payment_required`                | 402    | An invoice is unpaid, payment is paused, or the account's plan does not include broadcasts.                                                  |
| `account_paused`                  | 403    | Sendora has paused the account.                                                                                                              |
| `account_not_active`              | 403    | The account is not approved to send, or not active for an inbound stream.                                                                    |
| `tracking_unavailable`            | 403    | A message asked for tracking, and tracking is not open to the account.                                                                       |
| `tracking_not_confirmed`          | 409    | A message asked for tracking before an administrator first switched it on in the dashboard.                                                  |
| `spam_complaint_locked`           | 403    | Only support can lift a spam-complaint suppression.                                                                                          |
| `unsubscribe_locked`              | 403    | Only support can lift a recipient's own unsubscribe.                                                                                         |
| `not_found`                       | 404    | No such id on this server, or no such suppressed or not-tracked address.                                                                     |
| `domain_exists`                   | 409    | The account already has the domain; `ExistingID()` names it.                                                                                 |
| `unverified_domain_limit`         | 409    | The account has as many unverified domains as it may; `Max()` says how many.                                                                 |
| `domain_reserved`                 | 400    | The name is Sendora's own, or a return-path host; no account can receive on it.                                                              |
| `tracking_domain_exists`          | 409    | The account already has the host, or one on that sending domain; `ExistingID()` names it.                                                    |
| `tracking_domain_limit`           | 409    | The account has as many tracking domains as it may.                                                                                          |
| `tracking_host_is_sending_domain` | 422    | The host is a sending domain itself; choose a subdomain.                                                                                     |
| `tracking_host_not_verified`      | 422    | The host is not under a verified sending domain of the account.                                                                              |
| `tracking_host_taken`             | 409    | Another account holds the host.                                                                                                              |
| `inbound_domain_exists`           | 409    | The stream already has a domain (`ExistingID()` names it), or another account holds the name verified.                                       |
| `webhook_exists`                  | 409    | The server already has a webhook for that URL; `ExistingID()` names it.                                                                      |
| `webhook_limit`                   | 409    | The server has as many webhooks as it may; `Max()` says how many.                                                                            |
| `stream_exists`                   | 409    | The server already has a stream with that name; `ExistingID()` names it.                                                                     |
| `inbound_stream_exists`           | 409    | The server already has a live inbound stream; `ExistingID()` names it.                                                                       |
| `default_stream`                  | 409    | The default stream cannot be archived.                                                                                                       |
| `last_token`                      | 409    | The only live key cannot be revoked.                                                                                                         |
| `last_secret`                     | 409    | A webhook's only secret cannot be deleted.                                                                                                   |
| `secret_limit`                    | 409    | The webhook already holds two secrets; `Max()` says how many.                                                                                |
| `token_limit`                     | 409    | The server already holds ten live keys; `Max()` says how many.                                                                               |
| `server_exists`                   | 409    | The account already has a server with that name.                                                                                             |
| `server_limit`                    | 409    | The account has as many servers as it may; `Max()` says how many.                                                                            |
| `server_reserved`                 | 409    | The server sends Sendora's own mail and cannot be renamed, locked to domains or removed.                                                     |
| `server_in_flight`                | 409    | Messages of the server are still being delivered; delete it later.                                                                           |
| `request_too_large`               | 413    | The body exceeds 10 MB, or 64 MB for a broadcast. Also the plain-text 413 of the API's proxy.                                                |
| `domain_not_found`                | 422    | A name in `ChosenDomains` is no sending domain of the account; the message names it.                                                         |
| `from_domain_not_allowed`         | 422    | The server is locked to chosen domains, and the From domain is not one of them.                                                              |
| `from_domain_not_verified`        | 422    | The From domain is not a verified sending domain.                                                                                            |
| `stream_not_found`                | 422    | `StreamID` names no stream of this server.                                                                                                   |
| `stream_archived`                 | 422    | The stream is archived and takes no new messages.                                                                                            |
| `stream_paused`                   | 422    | Sendora paused the stream after complaints; support resumes it.                                                                              |
| `stream_not_sendable`             | 422    | An inbound stream receives mail; it takes no messages and has no list.                                                                       |
| `stream_not_broadcast`            | 422    | A broadcast goes on a broadcast stream; this one is transactional.                                                                           |
| `substitution_missing`            | 422    | The content names a `{{ key }}` that a message does not give; `Index()` and `Keys()` say which.                                              |
| `broadcast_not_open`              | 409    | The broadcast is completed or cancelled; nothing is left to cancel.                                                                          |
| `unsubscribe_placeholder_missing` | 422    | A broadcast message lacks `{{ unsubscribe_url }}` in a part.                                                                                 |
| `list_unsubscribe_reserved`       | 422    | Sendora writes List-Unsubscribe on broadcast streams; leave it out.                                                                          |
| `recipient_suppressed`            | 422    | Recipients on the suppression list; `SuppressedRecipients()` lists them.                                                                     |
| `test_address_on_live_server`     | 422    | Addresses at simulator.sendora.se are for test servers; `Addresses()` lists them.                                                            |
| `stream_kind_not_allowed`         | 422    | A test server has no inbound stream; receive on a live server.                                                                               |
| `mode_immutable`                  | 400    | A server's mode is fixed at creation; create a new server for the other mode.                                                                |
| `idempotency_key_mismatch`        | 422    | The key was used before with a different body.                                                                                               |
| `content_expired`                 | 410    | The stream's `ContentRetentionDays` have passed; the message itself stays.                                                                   |
| `content_unreadable`              | 409    | The received message's stored content cannot be opened; Sendora has been told.                                                               |
| `rate_limited`                    | 429    | Per-minute limit; `RetryAfter()`, `Scope()`, `Limit()`. Also the plain-text 429 of the API's proxy, for too many requests at once.           |
| `daily_cap_reached`               | 429    | The account's daily cap is used up; `Scope()`, `Cap()`, `Used()`, `ResetsAt()`.                                                              |
| `monthly_cap_reached`             | 429    | The monthly cap is used up; `Scope()`, `Cap()`, `Used()`, `ResetsAt()`.                                                                      |
| `sending_disabled`                | 503    | Sending is paused for everyone; `RetryAfter()`.                                                                                              |
| `connection_failed`               | none   | The request did not reach the API, or its answer was lost or broke HTTP; `Unwrap()` returns the failure.                                     |
| `timeout`                         | none   | An attempt took longer than its timeout.                                                                                                     |
| `unexpected_response`             | any    | Any other answer without a JSON error body, such as a proxy's, or a signed webhook body that is no event. After a 2xx, the call took effect. |
| `invalid_signature`               | none   | A webhook's signature is missing, malformed or wrong.                                                                                        |
| `stale_signature`                 | none   | A webhook's signature is further from your clock than the tolerance.                                                                         |

Three more codes, `not_for_connections`, `read_only_connection` and
`test_server_only`, reach only an app connected through Sendora's MCP
server. A key never meets them.

`Retryable()` is true when waiting and calling again could succeed: after
`rate_limited`, `sending_disabled`, `connection_failed`, `timeout` and every
5xx. It is false for `connection_failed` where a retry would fail the same
way, as on a certificate that fails verification. It is also false for
`daily_cap_reached` and `monthly_cap_reached`, which last until
`ResetsAt()`.

Two kinds of failure are no `*sendora.Error`:

- A mistake in your code fails before any request, with an error that wraps
  `sendora.ErrInvalidArgument`. That covers a bad option, an empty id, a
  string that is not UTF-8 and an idempotency key that breaks its rule. The
  message names the parameter or the field, never its value.
- A call that your context ends returns the context's own error, such as
  `context.DeadlineExceeded`, as it is. A send that it ended may still have
  reached the API.

## New values and fields

The API may add a value to a set that the SDK knows, such as a recipient's
status, before your release does. Each such set is a string type, such as
`sendora.RecipientStatus`, with a constant for every value that the release
knows. A value newer than the release comes through as it was sent, rather
than failing the call. So give every `switch` over one a `default`:

```go
switch recipient.Status {
case sendora.RecipientStatusDelivered:
	fmt.Println(recipient.Address, "delivered")
case sendora.RecipientStatusBounced, sendora.RecipientStatusExpired:
	fmt.Println(recipient.Address, "not delivered")
default:
	fmt.Println(recipient.Address, recipient.Status) // on its way, or a status newer than this release
}
```

A request can send a newer value too, as `sendora.StreamKind("newer_kind")`.

A field newer than your release is skipped as the answer is read. Upgrade
to read it. An error keeps the API's error whole in `JSON()`, and a refused
batch item keeps its item in `JSON()` too.

## Retries and timeouts

Lost connections, timeouts, `rate_limited`, `sending_disabled` and server
errors are retried with jittered backoff, twice by default. That includes
the plain-text 429 of the proxy in front of the API. A retry honours the
wait that the API asks for, when the call's waits stay within five seconds
in total. A call that is asked to wait longer fails at once, for you to
schedule.
No other failure is retried, so `daily_cap_reached` and
`monthly_cap_reached` fail at once, with `ResetsAt()`.

Nine calls create something, or post a delivery again, so a repeat could do
it twice. They are repeated only when they cannot have run: after
`rate_limited`, after `sending_disabled`, and after a connection that never
opened. They are never repeated after a timeout, a connection lost midway or
a server error. They are `client.Streams.Create`, `client.Webhooks.Create`,
`client.Webhooks.CreateSecret`, `client.Webhooks.Replay`,
`client.InboundDomains.Create`, `account.Servers.Create`,
`account.Servers.Tokens.Create`, `account.Domains.Create` and
`account.TrackingDomains.Create`. `Retryable()` is still true after their
timeout, since calling again could succeed. So before you call one again,
look for what the first call may have made, such as with
`account.Servers.List`.

`sendora.WithAttemptTimeout` bounds each attempt, from its request to the
last byte of its answer, 30 seconds by default. Your context bounds the
whole call, its retries and their waits included, and ends it at once.
`sendora.WithMaxRetries(0)` turns retries off. `Inbound.Raw` returns up to
35 MiB at once, so give a large message a longer attempt through `With`:

```go
patient, err := client.With(sendora.WithAttemptTimeout(2 * time.Minute))
if err != nil {
	return err
}
raw, err := patient.Inbound.Raw(ctx, inboundMessageID)
if err != nil {
	return err
}
return os.WriteFile("message.eml", raw, 0o600)
```

Every call blocks its goroutine until the answer comes or the context ends,
as `net/http` does. To make calls concurrently, run them in goroutines of
your own.

## Proxies and your own http.Client

The SDK's own transport takes a proxy from `HTTPS_PROXY`, `HTTP_PROXY` and
`NO_PROXY`, or their lower-case names, as Go's own client does. Go reads them
once, at a program's first request. It never sends a request for
`localhost` or a loopback address through a proxy. It compares the name as
written, though, so the SDK refuses an http base URL with `LOCALHOST`, which
would go through one.

For anything else, such as another proxy, a private certificate authority
or a transport of your own, give the client an `*http.Client` of yours:

```go
func newClient() (*sendora.Client, error) {
	authority, err := os.ReadFile("/etc/ssl/private-authority.pem")
	if err != nil {
		return nil, err
	}
	roots := x509.NewCertPool()
	roots.AppendCertsFromPEM(authority)

	proxy, err := url.Parse("http://proxy.example.com:3128")
	if err != nil {
		return nil, err
	}

	protocols := new(http.Protocols)
	protocols.SetHTTP1(true)

	httpClient := &http.Client{Transport: &http.Transport{
		Proxy:           http.ProxyURL(proxy),
		TLSClientConfig: &tls.Config{RootCAs: roots, MinVersion: tls.VersionTLS12},
		Protocols:       protocols,
	}}
	return sendora.NewClientFromEnv(sendora.WithHTTPClient(httpClient))
}
```

- The SDK still builds each request with its own headers, and applies its
  timeout and its retries.
- It calls through a copy of your client that follows no redirect, since
  Go keeps the `Authorization` header on some redirects. The API never
  redirects.
- Give the transport HTTP/1.1 alone, as above and as the SDK's own does. A
  timeout then closes its connection, and the next attempt opens a new one.
  Over HTTP/2, Go's default, a connection to a peer that has gone silent
  stays in use.
- Add no transport that retries by itself, since it would repeat each
  attempt under the SDK's own retries.
- Your client's own `Timeout` ends an attempt too, as `timeout`.

## Testing your code

You can test code that calls Sendora in four ways.

### An interface of your own

Go code depends on what it needs through an interface that it declares
itself. A resource's method is that need, so a fake needs no mocking
library. Declare the method that your code calls:

```go
type mailer interface {
	Send(ctx context.Context, email sendora.Email, options ...sendora.CallOption) (*sendora.AcceptedEmail, error)
}

// Receipts sends an order's receipt. Its Mail is client.Email in production.
type Receipts struct {
	Mail mailer
}

func (receipts Receipts) Send(ctx context.Context, orderID, address string) error {
	_, err := receipts.Mail.Send(ctx, sendora.Email{
		From:     sendora.Address{Email: "no-reply@example.se", Name: "Example AB"},
		To:       []sendora.Address{{Email: address}},
		Subject:  "Tack för din beställning",
		Text:     "Hej! Vi har tagit emot beställning " + orderID + ".",
		Metadata: map[string]string{"order_id": orderID},
	}, sendora.WithIdempotencyKey("receipt-"+orderID))
	return err
}
```

A test then hands it a fake:

```go
type fakeMail struct {
	sent []sendora.Email
}

func (fake *fakeMail) Send(_ context.Context, email sendora.Email, _ ...sendora.CallOption,
) (*sendora.AcceptedEmail, error) {
	fake.sent = append(fake.sent, email)
	return &sendora.AcceptedEmail{MessageID: "0b7c6a55-6f0e-4bd4-9a3c-0f6f2f8d4a11", Test: true}, nil
}

func TestAReceiptNamesItsOrder(t *testing.T) {
	fake := &fakeMail{}

	err := Receipts{Mail: fake}.Send(t.Context(), "1042", "anna@example.com")
	if err != nil {
		t.Fatal(err)
	}
	if len(fake.sent) != 1 || fake.sent[0].Metadata["order_id"] != "1042" {
		t.Fatalf("sent %d emails", len(fake.sent))
	}
}
```

An answer is a struct with exported fields, so a fake builds one as a
composite literal, as above. A fake builds an error as
`&sendora.Error{Code: sendora.ErrorCodeNotFound}`, or as the API would give
it, with `sendora.ErrorFromResponse(status, header, body)`. That takes the
status, an `http.Header` and the API reference's JSON as bytes. A call that
pages for you, such as `SearchAll`, returns an `iter.Seq2`, which a fake
builds from a slice:

```go
func messagesOf(messages ...*sendora.Message) iter.Seq2[*sendora.Message, error] {
	return func(yield func(*sendora.Message, error) bool) {
		for _, message := range messages {
			if !yield(message, nil) {
				return
			}
		}
	}
}
```

### The stand-in Sendora

`sendoratest.NewServer(t)` takes the test's `testing.TB`. It starts a
stand-in Sendora in memory for that test, and closes it when the test ends.
`stub.Client()` returns the real
`*sendora.Client`, whose calls the stand-in answers, so a test runs the code
that your program runs. `stub.Sent()` returns each send, batch and broadcast
that the stand-in took, as a `sendoratest.Send`:

```go
func TestTheReceiptGoesOnceForItsOrder(t *testing.T) {
	stub := sendoratest.NewServer(t)
	receipts := Receipts{Mail: stub.Client().Email}

	for range 2 { // the second send stands for a retry of the first
		err := receipts.Send(t.Context(), "1042", "anna@example.com")
		if err != nil {
			t.Fatal(err)
		}
	}

	sent := stub.Sent()
	if len(sent) != 1 || sent[0].IdempotencyKey != "receipt-1042" {
		t.Fatalf("the stand-in took %d sends", len(sent))
	}
	if subject := sent[0].Emails[0].Subject; subject != "Tack för din beställning" {
		t.Errorf("the receipt's subject is %q", subject)
	}
}
```

- The stand-in answers each call with the API reference's example of its
  success, as a test server answers, with `Test` true. A send gets a new
  message id and the time of the send. A delete answers nothing, and a route
  that the API lacks gets the API's `not_found`.
- A send repeated under its key gets its first answer again, and another
  body under that key fails with `idempotency_key_mismatch`, as the API does.
  `Sent()` holds the send once. A `sendoratest.Send` has the
  `IdempotencyKey`, the `Emails` of a send or a batch, the `Broadcast` of a
  broadcast, and the `Body` as it came.
- `stub.FailNext(code)` fails the next call with the API's error for the
  code, at its status, such as 422 for
  `sendora.ErrorCodeRecipientSuppressed`.
  `sendora.ErrorCodeConnectionFailed` breaks the connection instead. A code
  that only the SDK gives, such as `timeout`, fails the test.
  `stub.RefuseNext(index, code)` refuses the email at the index of the next
  batch.
- Its client retries nothing, so a failure meets the call that it fails.
  `stub.Client(sendora.WithMaxRetries(2))` turns the retries on.
  `stub.AccountClient()` returns an account's client.
- It serves on Go's in-memory network, so it needs no port, and works inside
  a `testing/synctest` bubble.
- The stand-in fails the test that made it on a mistake, such as a bad
  option or a code that the API never returns. So give each subtest a
  stand-in of its own.

`sendoratest` holds test helpers alone. Import it from your `_test.go` files,
and keep it out of production code. Mail sent through a stand-in's client
reaches no one.

### A test server

A test server takes a send as a live one does, through validation, the
suppression list, the log and the webhooks. But it delivers nothing, and it
has no inbound stream. Create one in the dashboard, or with
`account.Servers.Create` and the `Mode` `sendora.ServerModeTest`. Its keys
start `sk_test_`, and `sendora.IsTestKey(key)` tells them apart. So a
program refuses one at startup where its mail must arrive:

```go
if os.Getenv("APP_ENV") == "production" && sendora.IsTestKey(os.Getenv("SENDORA_API_TOKEN")) {
	log.Fatal("SENDORA_API_TOKEN is a test server's key, which delivers nothing.")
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

### Signed webhooks

`sendoratest.EventJSON(name, options...)` returns an example of each event,
as Sendora posts it, with a new id each time.
`sendoratest.WebhookRequest(target, body, secret)` signs it and builds the
request that Sendora would post, for a test of your handler:

```go
func TestAHardBounceIsRecorded(t *testing.T) {
	const secret = "whsec_test"

	var bounced []string
	handler, err := sendora.NewWebhookHandler(secret, func(_ context.Context, event sendora.Event) error {
		if bounce, ok := event.(*sendora.BouncedEvent); ok && bounce.Details.Hard {
			bounced = append(bounced, bounce.Recipient)
		}
		return nil
	})
	if err != nil {
		t.Fatal(err)
	}

	body := sendoratest.EventJSON(sendora.WebhookEventNameBounced, sendoratest.WithRecipient("olle@example.com"))
	recorder := httptest.NewRecorder()
	handler.ServeHTTP(recorder, sendoratest.WebhookRequest("/webhooks/sendora", body, secret))

	if recorder.Code != http.StatusNoContent || len(bounced) != 1 {
		t.Fatalf("the handler answered %d", recorder.Code)
	}
}
```

Each option of `EventJSON` changes one field, where the event has it:

| Option                                 | What it changes                                                                                                  |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `sendoratest.WithRecipient(address)`   | `Recipient`, on each event about a message                                                                       |
| `sendoratest.WithMessageID(id)`        | `MessageID`, on each event about a message                                                                       |
| `sendoratest.WithMetadata(metadata)`   | `Metadata`, on each event about a message                                                                        |
| `sendoratest.WithOccurredAt(occurred)` | `OccurredAt`, on each event about a message and on the four events of the caps                                   |
| `sendoratest.WithSoftBounce()`         | `Details.Hard`, which it makes false on `bounced`                                                                |
| `sendoratest.WithoutContent()`         | The `inbound` event's `Content`, which it leaves out, as a webhook whose `InboundContent` is `reference` gets it |

`sendoratest.Sign(body, secret, at)` returns the `Sendora-Signature` header
alone, for a framework that is not `net/http`. The verifier refuses a time
more than its tolerance from now, so sign at `time.Now()`.

## What the SDK logs and prints

Sendora's packages never put an email address, a subject or a message's
content in your logs, traces, metrics or error reports. No setting changes
that. They record ids, statuses, timings and error codes.

The SDK makes no traces or metrics, and logs nothing unless you give it a
`*slog.Logger`:

- `sendora.WithLogger(logger)` logs each retry at debug level, with its
  operation, the route's pattern such as `/v1/messages/{id}`, the attempt,
  the status, the code and the delay. The line holds no id, and nothing of
  the request or its answer.
- `sendora.WithHandlerLogger(logger)` logs each refusal of a webhook handler
  at debug level, with its status and its code alone. So a secret that no
  longer matches shows in your logs.

Every value of the package `sendora` prints its type and the names of the
fields set, never their values, under every verb of `fmt`. An answer and an
event print their ids too. Through `slog`, a value logs the same, as a
group. So `log.Printf("%+v", message)` writes no address and no subject. An
error's `Error()` holds no address, no key and nothing of a message's
content.

That covers a value of the SDK's, printed or logged as itself. A field that
your own code prints, such as `message.Subject`, shows what it holds. So
does a struct of yours that holds an SDK value in an unexported field, which
`fmt` prints field by field, and any value that `encoding/json` writes. A
`sendoratest.Server`, and each `Send` that it records, print what they hold,
the body included, since they keep what your test sent.

## Versions

The module follows semantic versioning. Before 1.0.0, a minor version can
break your code. From 1.0.0, no 1.x release breaks it. A renamed or removed
name, a changed type or signature, or a changed default would need a new
major version, under a new import path.
A minor adds functions, methods,
fields, constants, values of a fixed set or events, and may raise the floor
of Go. A patch fixes a bug. A version found faulty is retracted by the next
release, which the go command then warns of.

`sendora.Version` holds the release's version, which each request names in
its `User-Agent`.

## Docs

Guides and the HTTP reference: [sendora.se/docs](https://sendora.se/docs).
