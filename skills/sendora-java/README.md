# se.sendora:sendora-java

The Java client for [Sendora](https://sendora.se), email through an API
and SMTP. Java 21 or newer, and nothing but the JDK. Each request has a
builder, each answer is an immutable class, and each failure is an
unchecked exception of its own class. Every call blocks its thread, which
costs almost nothing on a virtual thread.

## Install

The SDK comes from Sendora's own Maven repository,
`https://maven.sendora.se`, which serves its sources beside it. Add the
repository for the group `se.sendora` alone, so that no other artifact
can come from it. Then check the SDK's signature, as the next section
shows, so that a copy from anywhere else fails your build.

With Gradle, in `build.gradle.kts`:

```kotlin
repositories {
    mavenCentral()
    exclusiveContent {
        forRepository { maven("https://maven.sendora.se") }
        filter { includeGroup("se.sendora") }
    }
}

dependencies {
    implementation("se.sendora:sendora-java:1.6.1")
}
```

With Maven 3.9 or newer, in `pom.xml`:

```xml
<repositories>
  <repository>
    <id>sendora</id>
    <url>https://maven.sendora.se</url>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>se.sendora</groupId>
    <artifactId>sendora-java</artifactId>
    <version>1.6.1</version>
  </dependency>
</dependencies>
```

Maven asks every repository that a POM declares for every artifact. Two
files keep Sendora's repository to its own group. `.mvn/maven.config`
turns the resolver's group filter on, and points it at `.mvn/rrf/`, which
the resolver otherwise never reads:

```text
-Daether.remoteRepositoryFilter.groupId=true
-Daether.remoteRepositoryFilter.groupId.basedir=${session.rootDirectory}/.mvn/rrf/
```

`.mvn/rrf/groupId-sendora.txt` lists the group. The file is named after
the repository's id, `sendora`:

```text
se.sendora
```

A mirror of `*` in your `settings.xml` takes the repository's place under
its own id, and the filter then no longer applies. If your company
proxies Maven through Nexus or Artifactory, add Sendora's repository
there, and route only `se.sendora` to it. In Nexus that is a routing rule
for `se/sendora/`, and in Artifactory the include pattern `se/sendora/**`.
The proxy keeps each version it has fetched, so your builds then do not
depend on Sendora's repository being up.

Gradle's `exclusiveContent` also keeps Gradle from looking for the SDK
anywhere else. Maven still asks its other repositories. Maven Central
gives the group `se.sendora` only to whoever controls the DNS of
`sendora.se`, so the SDK cannot come from there.

If your application is a Java module, add `requires se.sendora;` to its
`module-info.java`. The SDK's module needs no other module but the JDK's.

### Check the signature

Sendora's release key signs every file of every version. Its fingerprint
is `EBB54C48C042FD37B95B407A8AC6E5B4CA2CAFB0`. Pin it in your build the
first time you install the SDK, as below, and the build then refuses any
file that the key did not sign. The repository serves the key at
`https://maven.sendora.se/KEYS`. Sendora's docs serve the same key at
`https://sendora.se/docs/java-release-key.asc`, and keys.openpgp.org
serves it too.

Gradle checks signatures for a whole build or not at all. This
`gradle/verification-metadata.xml` checks the SDK alone, and trusts every
other group as before:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<verification-metadata xmlns="https://schema.gradle.org/dependency-verification"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="https://schema.gradle.org/dependency-verification https://schema.gradle.org/dependency-verification/dependency-verification-1.3.xsd">
   <configuration>
      <verify-metadata>true</verify-metadata>
      <verify-signatures>true</verify-signatures>
      <keyring-format>armored</keyring-format>
      <key-servers enabled="false"/>
      <trusted-artifacts>
         <trust group="^(?!se[.]sendora$).*$" regex="true" reason="Only Sendora's SDK is checked here"/>
      </trusted-artifacts>
      <trusted-keys>
         <trusted-key id="EBB54C48C042FD37B95B407A8AC6E5B4CA2CAFB0" group="se.sendora"/>
      </trusted-keys>
   </configuration>
   <components/>
</verification-metadata>
```

Save the key from `https://maven.sendora.se/KEYS` beside it, as
`gradle/verification-keyring.keys`. If your build already has a
verification file, add the `trusted-key` line to it, and the key to its
keyring.

With Maven, the pgpverify plugin checks each dependency against a keys
map. Add it to the `pom.xml`:

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.simplify4u.plugins</groupId>
      <artifactId>pgpverify-maven-plugin</artifactId>
      <version>1.19.1</version>
      <executions>
        <execution>
          <goals>
            <goal>check</goal>
          </goals>
        </execution>
      </executions>
      <configuration>
        <keysMapLocation>${project.basedir}/pgp-keys-map.list</keysMapLocation>
      </configuration>
    </plugin>
  </plugins>
</build>
```

Its `pgp-keys-map.list` holds two lines:

```text
se.sendora = 0xEBB54C48C042FD37B95B407A8AC6E5B4CA2CAFB0
(?!se[.]sendora$)* = any, noSig, badSig, noKey
```

pgpverify fails every dependency that its keys map does not list. The
second line lets every group but `se.sendora` through, whatever its
signature. If your build already checks every dependency with pgpverify,
add the first line to your own keys map. A line there that matches every
group, such as `* = any`, lets any key sign the SDK as well. Narrow such
a line to every other group, as the second line above does. The check
runs in the `validate` phase, before anything compiles. pgpverify fetches
the key from a key server, keys.openpgp.org among them.

## The two clients

Your Sendora account has servers. A server is a sender of its own, with
its own keys, streams, message log, suppressions and webhooks, and it is
live or a test server for life.

Two kinds of key, two clients. `Sendora` takes a server key (`sk_…`) and
works inside one server: sending, broadcasts, the log, received
mail, streams, suppressions, the not-tracked list, keys, webhooks and the
server's own limits. `SendoraAccount` takes an account key (`ak_…`) and
manages the account: its servers, their keys, its sending and tracking
domains, and erasures. Both keys are secrets. Keep them in your backend,
and never ship one to a browser or an app.

A server key has full access to its server, or can only send. One made in
the dashboard can only send, unless you choose **Full access** there. It
works for `email()`, `broadcasts().send()` and `server().get()`. Every
other call needs full access, and throws `send_only_key` without it.

```java
import java.nio.file.Path;
import se.sendora.Sendora;
import se.sendora.model.AcceptedEmail;
import se.sendora.model.Attachment;
import se.sendora.model.Email;

Sendora sendora = Sendora.fromEnv(); // the key from SENDORA_API_TOKEN

AcceptedEmail accepted = sendora.email().send(Email.builder()
        .from("no-reply@example.se", "Example AB")
        .to("anna@example.com")
        .subject("Din faktura för september")
        .text("Hej Anna, fakturan finns bifogad.")
        .addAttachment(Attachment.fromFile(Path.of("faktura.pdf")).contentType("application/pdf"))
        .tag("invoice")
        .putMetadata("invoice_id", "2026-0912")
        .build());
System.out.println(accepted.messageId());
```

Each method of a client, such as `email()`, returns a resource: an
interface that holds that part's calls, such as `EmailResource`.

`Sendora.fromEnv()` reads the key from `SENDORA_API_TOKEN`, and
`SendoraAccount.fromEnv()` from `SENDORA_ACCOUNT_TOKEN`. Both read the
API's address from `SENDORA_BASE_URL` when it is set. `builder()` reads
nothing from the environment, so a client set up in code goes where the
code says. `builder().fromEnv()` reads the variables, and a setter called
after it wins. Without a key, `build()` throws `IllegalStateException`,
so build the client at startup.

Build one client per application and share it. It is immutable and safe
to use from many threads, virtual threads included, and it keeps its
connections between calls. In Spring, make it a bean, such as
`@Bean Sendora sendora() { return Sendora.fromEnv(); }`. Spring closes it
at shutdown, since it is `AutoCloseable`, and a short program closes it
with try-with-resources. `toString()` shows the client's `baseUrl`, never
the key.

Both builders take the same settings:

| Setter                            | Default                                                                                      | What it is                                                        |
| --------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `token(String)`                   | None; `fromEnv()` reads `SENDORA_API_TOKEN`, or `SENDORA_ACCOUNT_TOKEN` for `SendoraAccount` | The key                                                           |
| `baseUrl(String)`, `baseUrl(URI)` | `SENDORA_BASE_URL` through `fromEnv()`, then `https://api.sendora.se`                        | The API's address: https, or http to a loopback address alone     |
| `timeout(Duration)`               | 30 seconds                                                                                   | How long one attempt may take, its connection and answer included |
| `maxRetries(int)`                 | 2                                                                                            | How often a failed call is repeated; 0 turns retries off          |
| `httpClient(HttpClient)`          | The SDK's own                                                                                | A `java.net.http.HttpClient` of your own                          |

### Requests

Every request is built with its builder, such as `Email.builder()`. A
setter named after a field replaces what the field holds, and `addTo()`,
`putMetadata()` and the like add one more. No setter takes `null`, and a
field you never set is never sent. `build()` throws
`IllegalStateException` when a required field is missing, and names the
field. `toBuilder()` returns a builder that holds a request's fields, so
one `Email` can start many.

Every method takes a path's ids first, then its request. A body of one
field takes that field itself, such as `trackingOptOuts().add(address)`. A
request's `equals()` compares its fields, so a test can check what was
sent. Its `toString()` names the fields set, never their values.

`from` must be on a verified sending domain that the server may send from.
A test server may also send from any address at `simulator.sendora.se`.
`to`, `cc` and `bcc` take addresses as strings, or as
`Address.of("anna@example.com", "Anna")`, at most 50 in all. At least one
of `text` and `html` is required, which the API checks. `streamId` names the stream the message goes on, and without
it the message goes on the default transactional stream. Your own keys,
in `metadata`, `headers` and `substitutions`, are sent as you wrote them,
in your order.

An attachment is an `Attachment`:

- `Attachment.fromFile(path)` reads a file, and names the attachment
  after it. `fromFile(path, name)` names it otherwise, such as for an
  upload with a temporary file name. A file it cannot read throws
  `UncheckedIOException`.
- `Attachment.of(name, bytes)` takes the content as bytes, and
  `Attachment.ofBase64(name, base64)` as base64.
- `contentType(…)`, and `contentId(…)` for an inline image, return a copy
  with that set. Without a content type, the attachment goes as
  `application/octet-stream`.

### Answers

Every answer is an immutable class, with an accessor for each field named
as the API names it, such as `messageId()`. A time is an `Instant`. A
field that may be absent returns an `Optional`, and no accessor returns
`null`. A field from a fixed set is an enum, as "New values and fields"
says.

## Sending

| Call                                | Returns                                                                      |
| ----------------------------------- | ---------------------------------------------------------------------------- |
| `sendora.email().send(email)`       | `AcceptedEmail` with `messageId()`, `status()`, `submittedAt()` and `test()` |
| `sendora.email().sendBatch(emails)` | `BatchResult` with `results()`, one per message in order; 100 at most        |

`ACCEPTED` means the message is stored and on its way to the mail server.
Delivery, deferral, bounce and complaint arrive later, as events on the
message and as webhooks. `test()` is true when a test server took the
message, which it never delivers.

An idempotency key names a request, so that a retry cannot send twice.
The SDK makes a random UUID for every send, and repeats it on each retry.
Give your own as the last argument, `send(email, key)` or
`sendBatch(emails, key)`, when a retry may come from another process,
such as a queued job.

The API remembers a key for 24 hours. The same key with the same body
returns the first send's answer again, and with a different body fails
with `idempotency_key_mismatch`. A key is 1 to 255
printable ASCII characters, and any other character throws
`IllegalArgumentException` before anything is sent. An exception from a
send carries the key it went under as `idempotencyKey()`.

A message's `trackOpens(…)` and `trackLinks(…)` switch tracking on or off
for that message, whatever its stream's switches say. Left unset, the
stream decides. `true` throws `tracking_not_confirmed` until an
administrator has first switched tracking on in the dashboard. Where
tracking is not open to the account, it throws `tracking_unavailable`.

A batch never throws for one refused message. Each result is an
`AcceptedBatchItem` with the `messageId()`, or a `RefusedBatchItem` with
the `code()` and the fields that a single send would throw. Both have
`index()`, the message's place in the list, counted from 0. A retried
batch returns the messages sent before with `replayed()` set.

```java
import se.sendora.model.BatchItem;
import se.sendora.model.BatchResult;
import se.sendora.model.RefusedBatchItem;

BatchResult batch = sendora.email().sendBatch(emails, "invoices-2026-09");
for (BatchItem result : batch.results()) {
    if (result instanceof RefusedBatchItem refused) {
        System.out.println(refused.index() + " " + refused.codeAsString() + " " + refused.message());
    }
}
```

## Messages

| Call                                                           | Returns                                                                                                      |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `sendora.messages().get(messageId)`                            | `MessageDetail`: the message with its recipients, `tracking()`, its attachments described and its `events()` |
| `sendora.messages().search(search)`                            | `MessagePage` with `messages()` and `next()`, newest first                                                   |
| `sendora.messages().searchAll(search)`                         | Every match, page by page, as a `PagedIterable<Message>`                                                     |
| `sendora.inbound().get(inboundMessageId)`                      | `InboundMessageDetail`: envelope, parties, headers, text, HTML, attachments described                        |
| `sendora.inbound().search(search)`                             | `InboundPage` of received mail with `messages()` and `next()`, newest first                                  |
| `sendora.inbound().searchAll(search)`                          | Every received match, page by page, as a `PagedIterable<InboundMessage>`                                     |
| `sendora.inbound().raw(inboundMessageId)`                      | The raw message, `message/rfc822`, as a `byte[]`                                                             |
| `sendora.inbound().attachment(inboundMessageId, attachmentId)` | An attachment's content, as a `byte[]`                                                                       |

Each search also comes without a request, which matches everything.

A stream can also receive on a domain of yours: every address on it,
whatever the local part, lands on the stream. Claim it with the stream id,
and add the two records the answer gives: an MX that names Sendora and a
TXT record that proves the claim. Mail is accepted once both are seen. A
stream holds one domain, and the first account to verify a name holds it.

| Call                                               | Returns                                                                                      |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `sendora.inboundDomains().create(request)`         | `InboundDomain` with `mx()` and `txt()` to add                                               |
| `sendora.inboundDomains().list()`                  | `InboundDomainList` with `domains()`                                                         |
| `sendora.inboundDomains().get(inboundDomainId)`    | One domain with the state of its records                                                     |
| `sendora.inboundDomains().verify(inboundDomainId)` | `VerifiedInboundDomain`, with `check()` per record: `OK`, `MISSING`, `MISMATCH`, `DNS_ERROR` |
| `sendora.inboundDomains().delete(inboundDomainId)` | Nothing; mail to it is refused from then on                                                  |

`CreateInboundDomainRequest` sets `streamId` and `domain`.

`MessageSearch` sets the filters of `messages().search()`:

- `recipient`, a whole address or three characters or more of one;
- `streamId`, `broadcastId` and `tag`;
- `status`, one `RecipientStatus` or up to five: `QUEUED`, `DELIVERED`,
  `DEFERRED`, `BOUNCED` or `EXPIRED`;
- `from` and `to`, each an `Instant`;
- `limit`, 1 to 100 and 50 by default, and `after`, the previous page's
  `next()`.

Bodies are never returned, and the log keeps messages for 13 months.

`InboundSearch` sets the filters of `inbound().search()`. They are
`streamId`, and `from`, the sender's address. `recipient` is the address
of yours that the mail went to, and `mailboxHash` the text after a plus
sign in it. `receivedFrom` and `receivedTo` take an `Instant`, and
`limit` and `after` work as above.

A `searchAll` returns a `PagedIterable`. It fetches a page only when your
loop reaches it, and follows `next()` until the last page. Break out of
the loop to stop, or call `stream()` for the same items as a `Stream`.
Each page is a call of its own, with its own retries, and a failure ends
the loop with that call's exception.

Where mail is tracked, each `MessageRecipient` has `tracked()`, `opens()`,
`clicks()`, `firstOpenAt()` and `firstHumanOpenAt()`. `messages().get()`
adds `tracking()`, and its timeline, `events()`, holds `OPEN` and `CLICK`
events with their `tracking()` labels. An administrator switches tracking
on for a stream in the dashboard. A message's own `trackOpens` and
`trackLinks` win over the stream's.

```java
import java.time.Instant;
import se.sendora.model.Message;
import se.sendora.model.MessageDetail;
import se.sendora.model.MessageSearch;
import se.sendora.model.RecipientStatus;

MessageDetail message = sendora.messages().get(messageId);
long waiting = message.recipients().stream()
        .filter(recipient -> recipient.status() != RecipientStatus.DELIVERED)
        .count();
System.out.println(waiting + " recipients not delivered yet");

MessageSearch bounced = MessageSearch.builder()
        .status(RecipientStatus.BOUNCED)
        .from(Instant.parse("2026-09-01T00:00:00Z"))
        .build();
for (Message found : sendora.messages().searchAll(bounced)) {
    System.out.println(found.messageId() + " " + found.subject());
}
```

## Streams

Every message goes on a stream of its server. A server starts with a
default transactional stream, and the account adds more: transactional
and broadcast ones, and one inbound stream, which receives mail at its
`inboundAddress()` instead of sending. Each sending stream has a
suppression list of its own. Its `trackOpens()` and `trackLinks()` show
its tracking switches, which an administrator moves in the dashboard. A
stream is a `MessageStream`, a name that keeps clear of
`java.util.stream.Stream`.

| Call                                          | Returns                                                                                                                     |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `sendora.streams().create(request)`           | `MessageStream`; a taken name is `stream_exists`, a second inbound stream `inbound_stream_exists`, both with `existingId()` |
| `sendora.streams().list()`                    | `StreamList` with `streams()`, archived ones included                                                                       |
| `sendora.streams().get(streamId)`             | One stream                                                                                                                  |
| `sendora.streams().update(streamId, request)` | The updated stream                                                                                                          |
| `sendora.streams().archive(streamId)`         | The stream with `archivedAt()`; it takes no new messages from then on                                                       |

`CreateStreamRequest` sets `kind`, a `StreamKind`, and `name`.
`UpdateStreamRequest` sets `name`, and an inbound stream's
`contentRetentionDays`, from 1 to 30. `resetContentRetentionDays()` puts
the days back to the default of 30. Leaving both unset leaves the days as
they are.

```java
import se.sendora.model.CreateStreamRequest;
import se.sendora.model.Email;
import se.sendora.model.MessageStream;
import se.sendora.model.StreamKind;

MessageStream stream = sendora.streams().create(CreateStreamRequest.builder()
        .kind(StreamKind.TRANSACTIONAL)
        .name("Aviseringar")
        .build());
sendora.email().send(Email.builder()
        .from("no-reply@example.se")
        .to("anna@example.com")
        .subject("Leveransen är på väg")
        .text("Hej Anna, paketet lämnade lagret i dag.")
        .streamId(stream.streamId())
        .build());
```

## Broadcasts

One message to many on a broadcast stream, sent as a whole: the content
once, and one entry per message, up to 50,000 and 50 MB per broadcast.
Every message is a message in the log with its own events and webhooks,
carrying the `broadcastId()`. Every recipient gets their own unsubscribe
link where `{{ unsubscribe_url }}` stands. Addresses on the stream's
suppression list are dropped, and counted in `suppressed()`. The SDK sets
an idempotency key, so a retry returns the same broadcast, and
`send(request, key)` takes your own.

A message's `substitutions`, up to 20 strings, replace `{{ key }}` in the
subject, the text and the HTML, escaped in the HTML. A key that the
content names and a message lacks throws `substitution_missing`. A
broadcast's `trackOpens(…)` and `trackLinks(…)` apply to every message, as
a send's do.

| Call                                       | Returns                                                                                              |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| `sendora.broadcasts().send(request)`       | `AcceptedBroadcast` with `broadcastId()`, `total()`, `suppressed()` and `test()`                     |
| `sendora.broadcasts().get(broadcastId)`    | `BroadcastDetail` with `status()`, `released()`, `failed()`, `opened()`, `clicked()` and `links()`   |
| `sendora.broadcasts().list(query)`         | `BroadcastPage` with `broadcasts()` and `next()`, newest first; `PageQuery` sets `limit` and `after` |
| `sendora.broadcasts().cancel(broadcastId)` | The cancelled `Broadcast`; what had not left counts as failed                                        |

`SendBroadcastRequest` takes the content, and a `BroadcastMessageEntry`
for each message.

```java
import se.sendora.model.AcceptedBroadcast;
import se.sendora.model.BroadcastDetail;
import se.sendora.model.BroadcastMessageEntry;
import se.sendora.model.SendBroadcastRequest;

AcceptedBroadcast accepted = sendora.broadcasts().send(SendBroadcastRequest.builder()
        .streamId("7c9e6679-7425-40de-944b-e07fc1f90ae7")
        .from("nyheter@example.se", "Example AB")
        .subject("Nyheter i oktober, {{ first_name }}")
        .text("Hej! Här är månadens nyheter. Vill du inte ha fler? {{ unsubscribe_url }}")
        .addMessage(BroadcastMessageEntry.builder()
                .to("anna@example.com")
                .putSubstitution("first_name", "Anna")
                .build())
        .addMessage(BroadcastMessageEntry.builder()
                .to("bo@example.com")
                .putSubstitution("first_name", "Bo")
                .build())
        .build());
BroadcastDetail progress = sendora.broadcasts().get(accepted.broadcastId());
```

## Suppressions

Addresses the server no longer sends to: hard bounces, spam complaints,
unsubscribes and entries added by hand. A send to one of them throws
`recipient_suppressed`.

| Call                                     | Returns                                                                                                       |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `sendora.suppressions().list(query)`     | `SuppressionPage` with `suppressions()` and `next()`; `SuppressionQuery` sets `streamId`, `limit` and `after` |
| `sendora.suppressions().listAll(query)`  | Every entry, page by page                                                                                     |
| `sendora.suppressions().delete(request)` | Nothing; the address may be sent to again                                                                     |

Every stream has a list of its own. Without `streamId`, the calls mean the
default transactional stream. A spam complaint or a recipient's own
unsubscribe cannot be lifted this way (`spam_complaint_locked`,
`unsubscribe_locked`). Only Sendora support can, at the recipient's own
request. A refused send carries `streamId()` beside
`suppressedRecipients()`.

```java
import se.sendora.model.DeleteSuppressionRequest;

sendora.suppressions().delete(DeleteSuppressionRequest.builder()
        .address("anna@example.com")
        .build());
```

## The not-tracked list

Addresses the server never tracks, on any of its streams. Mail to one
still goes out, untracked, and its opens and clicks of mail already sent
are not recorded.

| Call                                        | Returns                                                    |
| ------------------------------------------- | ---------------------------------------------------------- |
| `sendora.trackingOptOuts().list(query)`     | `TrackingOptOutPage` with `trackingOptOuts()` and `next()` |
| `sendora.trackingOptOuts().listAll(query)`  | Every entry, page by page                                  |
| `sendora.trackingOptOuts().add(address)`    | `TrackingOptOut`, as it stands if the address was listed   |
| `sendora.trackingOptOuts().delete(address)` | Nothing; `not_found` if the address is not listed          |

An entry's `source()` is `MANUAL`, or `RECIPIENT` if the recipient asked
for it. Remove a recipient's own entry only after new consent. An entry's
`address()` is empty when only a keyed hash of it is left, after an
erasure or when the recipient asked from mail that had left the log.
`delete()` still finds that entry by its address, and nothing removes it
without the address.

To let a recipient ask, write `{{ tracking_opt_out_url }}` in the text or
the HTML of a message on any stream. Each recipient then gets a copy with
their own link to a page in Swedish and English. Its button lists the
address with the `source()` `RECIPIENT`, and sends the
`tracking_opted_out` event.

```java
sendora.trackingOptOuts().add("anna@example.com");
```

## Keys

A server key with full access reads the keys of its own server. The
`access()` of each is `FULL` or `SEND_ONLY`. The account key creates and
revokes them, under `account.servers().tokens()`. So does a person, in the
dashboard.

| Call                            | Returns                                            |
| ------------------------------- | -------------------------------------------------- |
| `sendora.tokens().list()`       | `TokenList` with `tokens()`, revoked ones included |
| `sendora.tokens().get(tokenId)` | One `Token`, without its value                     |

`sendora.tokens().create(name)` and `sendora.tokens().revoke(tokenId)` are
deprecated, and go in the next major version. The API refuses both with
`wrong_token_kind`. A stolen server key can then neither make another key nor
revoke its owner's.

## The server

The key's own server: its name and id, and whether it is live or a test
server. It lists every limit a send on it is held to. Each limit counts
its `period()`, a `MINUTE`, a `DAY` or a `MONTH`, and says what that
period has used. An account can have a daily cap beside its monthly cap.

`sendingDomains()` lists the domains that a From address may use: every
verified sending domain of the account. If the server is locked to chosen
domains, it lists the verified ones of those alone. On a test server,
`simulator.sendora.se` comes last.

`inboundCap()` is the account's monthly cap on received mail, apart from
the limits on sending, with its `limit()`, `used()` and `resetsAt()`. Past
it, mail to the account is refused for now, so senders retry. It is empty
on a test server, and for an account whose plan includes no received mail.

| Call                     | Returns                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `sendora.server().get()` | `OwnServer` with `mode()`, `limits()`, each with `used()` and `resetsAt()`, `inboundCap()`, and `sendingDomains()` to send from |

```java
import se.sendora.model.OwnServer;
import se.sendora.model.SendableDomain;
import se.sendora.model.ServerLimit;

OwnServer own = sendora.server().get();
for (ServerLimit limit : own.limits()) {
    System.out.println(limit.scopeAsString() + " " + limit.periodAsString() + " "
            + limit.used() + " of " + limit.limit());
}
for (SendableDomain sending : own.sendingDomains()) {
    System.out.println(sending.domain());
}
```

## Webhooks

An https URL of yours that Sendora posts events to as they happen, signed
with a secret shown once at creation. A webhook holds up to two live
secrets, so a new one can be rolled in beside the old one. Every delivery
is then signed with each, the newest first, and you delete the old secret
once your receiver has switched.

| Call                                                   | Returns                                                                                             |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `sendora.webhooks().create(request)`                   | `CreatedWebhook` with its `secret()`, once                                                          |
| `sendora.webhooks().list()`                            | `WebhookList` with `webhooks()`                                                                     |
| `sendora.webhooks().get(webhookId)`                    | One `Webhook`                                                                                       |
| `sendora.webhooks().delete(webhookId)`                 | Nothing; pending deliveries are dropped                                                             |
| `sendora.webhooks().deliveries(webhookId, query)`      | `DeliveryPage` with `deliveries()` and `next()`; `DeliveryQuery` sets `status`, `limit` and `after` |
| `sendora.webhooks().deliveriesAll(webhookId, query)`   | Every delivery, page by page                                                                        |
| `sendora.webhooks().replay(webhookId, deliveryId)`     | The `Delivery`, queued again                                                                        |
| `sendora.webhooks().createSecret(webhookId)`           | `CreatedWebhookSecret`, a second secret with its `secret()` value, once                             |
| `sendora.webhooks().deleteSecret(webhookId, secretId)` | Nothing; the last live secret is refused                                                            |

`CreateWebhookRequest` sets `url`, the `events` it takes, each a
`WebhookEventName`, and a `streamId` to hear only one stream. Without
`events`, a webhook takes every event but `opened` and `clicked`, of which
one recipient can make many. Its `inboundContent` is `FULL`, the default,
or `REFERENCE`, which leaves a received message's content out of the
`inbound` event.

Events about a message are `delivered`, `bounced`, `deferred`,
`spam_complaint` and `unsubscribed`. Each has `messageId()`, `streamId()`,
`recipient()`, `occurredAt()`, `serverId()`, `broadcastId()`, `test()`,
your `tag()` and `metadata()`, and `details()` from the receiver or
Sendora. A `bounced` event's `details().hard()` says whether it was a hard
bounce, which puts the address on the stream's suppression list. Its
`expired()` says whether the message expired after repeated deferrals. For
`unsubscribed`, `details().source()` is `LINK` or `ONE_CLICK`.
`cap_warning` and `cap_reached` are about usage, with `scope()`, `cap()`,
`used()` and the period, `periodStart()` to `periodEnd()`.

`opened` and `clicked` are about a tracked copy, and go only to a webhook
that names them. They have the same fields as the events above. Their
`details()` say whether a machine did it, and for `clicked` give the
`link()`.

`tracking_opted_out` says that a recipient asked not to be tracked. It
has the same fields as the events above, and no `details()`.

`inbound` is about a message received on an inbound stream. It has
`inboundMessageId()`, `envelopeRecipient()`, the sizes and the
`authentication()` verdicts. For a webhook whose `inboundContent` is
`FULL`, `content()` holds the message itself: `from()`, `to()`,
`subject()`, `text()`, `html()`, `attachments()` and the rest. Its
`contentOmitted()` says why a part was left out. `TOO_LARGE` means the
text or the HTML was too large, and `inbound().raw()` downloads the whole
message. `EXPIRED` means that the stream's content window has passed.

`inbound_cap_warning` and `inbound_cap_reached` say that received mail
nears or reaches the account's monthly cap, with `cap()`, `used()` and
the period. Every event has `id()`, the delivery id, and `attempt()`.

A failed delivery is retried with growing delays for about a day, then it
is `DEAD` until you replay it. Deliveries arrive at least once and not
always in order, so key your handling on `event.id()`.

### Receiving

Verify the signature before you parse anything, answer 2xx quickly, and
do the work afterwards, such as on a queue. `WebhookVerifier.of(secret)`
takes the webhook's secret. Build the verifier at startup, since a
missing secret throws `IllegalArgumentException` there.
`verify(body, signature)` takes the raw body exactly as it arrived and the
`Sendora-Signature` header, and returns the event as a class of its own.
Answer 400 when it throws, and 2xx to every event you have taken. Sendora
retries a delivery that gets any other answer.

- In Spring MVC, take the body as `@RequestBody byte[] body` and the
  header as `@RequestHeader(name = "Sendora-Signature", required = false)`.
- In Jakarta REST, take the body as a `byte[]` parameter and the header
  with `@HeaderParam("Sendora-Signature")`.
- On the JDK's own server, read `exchange.getRequestBody().readAllBytes()`
  and `exchange.getRequestHeaders().getFirst("Sendora-Signature")`.
- Take the body as bytes. A body that a framework decoded into a `String`
  with another charset fails the check. `verify()` also takes a
  `String`, which it encodes as UTF-8.
- A missing header is `null`, which `verify()` takes and refuses as
  `invalid_signature`.
- An `inbound` event with its content can take a few megabytes, more than
  many servers allow a request by default. Raise the limit for the
  webhook's route.

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpHandler;
import java.io.IOException;
import se.sendora.WebhookVerifier;
import se.sendora.exception.WebhookVerificationException;
import se.sendora.model.BouncedEvent;
import se.sendora.model.InboundEvent;
import se.sendora.model.UnknownEvent;
import se.sendora.model.WebhookEvent;

final class SendoraWebhook implements HttpHandler {
    private final WebhookVerifier verifier =
            WebhookVerifier.of(System.getenv("SENDORA_WEBHOOK_SECRET"));

    @Override
    public void handle(HttpExchange exchange) throws IOException {
        byte[] body = exchange.getRequestBody().readAllBytes();
        String signature = exchange.getRequestHeaders().getFirst("Sendora-Signature");
        WebhookEvent event;
        try {
            event = verifier.verify(body, signature);
        } catch (WebhookVerificationException error) {
            exchange.sendResponseHeaders(400, -1);
            exchange.close();
            return;
        }
        switch (event) {
            case BouncedEvent bounced when bounced.details().hard() ->
                    System.out.println(bounced.messageId() + " bounced for good");
            case InboundEvent inbound when inbound.content().isPresent() ->
                    System.out.println(inbound.inboundMessageId() + " arrived with "
                            + inbound.attachmentCount() + " attachments");
            case UnknownEvent unknown ->
                    System.out.println("An event newer than this release: " + unknown.event());
            default -> {} // every other event
        }
        exchange.sendResponseHeaders(204, -1);
        exchange.close();
    }
}
```

Tell the events apart by their class, as above. Comparing
`event.event()` with a string gives no typed access to the event's
fields. Each class is in `se.sendora.model` and extends `WebhookEvent`,
which has `id()`, `attempt()` and `event()`. The first eight below also
extend `MessageEvent`, which holds the fields they share, so a handler
that logs any message's event needs one case.

| `event`               | Class                    |
| --------------------- | ------------------------ |
| `delivered`           | `DeliveredEvent`         |
| `bounced`             | `BouncedEvent`           |
| `deferred`            | `DeferredEvent`          |
| `spam_complaint`      | `SpamComplaintEvent`     |
| `unsubscribed`        | `UnsubscribedEvent`      |
| `opened`              | `OpenedEvent`            |
| `clicked`             | `ClickedEvent`           |
| `tracking_opted_out`  | `TrackingOptedOutEvent`  |
| `cap_warning`         | `CapWarningEvent`        |
| `cap_reached`         | `CapReachedEvent`        |
| `inbound`             | `InboundEvent`           |
| `inbound_cap_warning` | `InboundCapWarningEvent` |
| `inbound_cap_reached` | `InboundCapReachedEvent` |
| any other             | `UnknownEvent`           |

A signed event this release cannot read, one newer than it, is an
`UnknownEvent` with its payload in `toJson()` and `toMap()`, rather than
an error. So your endpoint can still answer it with 2xx, rather than fail
it until Sendora gives up. Upgrade to read it as its class. `WebhookEvent`
is not sealed, so the compiler asks every `switch` over it for a
`default`, and a handler is ready for the next event.

The signature is `Sendora-Signature: t=<unix seconds>,v1=<hex>[,v1=<hex>]`,
one `v1` per live secret of the webhook. Each is an HMAC-SHA256 with that
secret over `<t>.<raw body>`, compared in constant time, and the one your
secret produces is enough. To roll a secret, create the new one with
`webhooks().createSecret()`, and move your receiver to it while both sign
every delivery. Then delete the old one.

- A signature older than five minutes throws `stale_signature`, and
  `withTolerance(Duration)` returns a verifier with another limit.
- A wrong signature throws `invalid_signature`.
- A signed body that is not an event throws `unexpected_response`.
- A `null` or empty secret throws `IllegalArgumentException` from `of()`.

## The account: servers, keys, domains and erasures

An account key (`ak_…`) manages the account and never sends. An
administrator creates one in the dashboard under Account › Account keys,
and the account holds up to two live ones. `SendoraAccount` takes the same
settings as `Sendora`.

```java
import se.sendora.Sendora;
import se.sendora.SendoraAccount;
import se.sendora.model.CreateServerRequest;
import se.sendora.model.CreatedServer;

SendoraAccount account = SendoraAccount.fromEnv(); // the key from SENDORA_ACCOUNT_TOKEN

CreatedServer server = account.servers().create(CreateServerRequest.builder()
        .name("Fakturering")
        .build());
Sendora sendora = Sendora.builder().token(server.token().token()).build();
```

A server is created with its default transactional stream and its first
key, whose value is in the answer this once. A server holds up to ten
live keys, so each system can have its own, and never falls below one.
To rotate a key, create the new one, switch to it, and revoke the old
one.

| Call                                                   | Returns                                                                                |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| `account.servers().create(request)`                    | `CreatedServer` with its first key as `token()`, once; a taken name is `server_exists` |
| `account.servers().list()`                             | `ServerList` with `servers()`, oldest first                                            |
| `account.servers().get(serverId)`                      | One `Server`                                                                           |
| `account.servers().update(serverId, name)`             | The renamed server                                                                     |
| `account.servers().update(serverId, request)`          | The server after the change; if one part is refused, nothing changes                   |
| `account.servers().delete(serverId)`                   | Nothing; `server_in_flight` while its messages are still being delivered               |
| `account.servers().tokens().create(serverId, name)`    | `CreatedToken` with its `token()` value, once; an eleventh live key is `token_limit`   |
| `account.servers().tokens().create(serverId, request)` | The same, with the access that the request sets                                        |
| `account.servers().tokens().list(serverId)`            | `TokenList` with `tokens()`, revoked ones included                                     |
| `account.servers().tokens().get(serverId, tokenId)`    | One key, without its value                                                             |
| `account.servers().tokens().revoke(serverId, tokenId)` | Nothing; the last live key is refused (`last_token`)                                   |

A key's value is kept out of the answer's `toString()`, so a logged answer
does not show it. Read it from `token()`, and `toJson()` holds it too. A
webhook's secret is kept the same way.

`CreateServerRequest` sets `name`, and `mode`, `LIVE` by default or
`TEST`. `UpdateServerRequest` sets `name`. Both can also lock the server to
chosen domains, as below.

A key made here has full access, unless `CreateTokenRequest` sets
`TokenAccess.SEND_ONLY`. The same goes for a new server's first key and
`tokenAccess` on `CreateServerRequest`. A key's access never changes.

Give a system that only sends, over the API or SMTP, a send-only key. A
send-only key cannot read your log, your received email or your suppression
lists, and it cannot change a setting. Whoever gets hold of it can still send
as you until you revoke it.

```java
import se.sendora.model.CreateTokenRequest;
import se.sendora.model.CreatedToken;
import se.sendora.model.TokenAccess;

CreatedToken created = account.servers().tokens().create(serverId, CreateTokenRequest.builder()
        .name("Fakturasystemet")
        .access(TokenAccess.SEND_ONLY)
        .build());
```

Sending domains belong to the account. Every server sends from them, unless
it is locked to some of them. A domain sends once both DNS records are
seen. A lookup that fails at the resolver (`DNS_ERROR`) changes nothing. A
verified domain whose record goes missing keeps sending for 24 hours while
the account's administrators are told, and `failingSince()` says when that
began.

| Call                                          | Returns                                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------------------- |
| `account.domains().create(domain)`            | `SendingDomain` with `returnPath()` (CNAME) and `dkim()` (TXT) to add                 |
| `account.domains().create(request)`           | The same, from a `CreateDomainRequest` that can set `requireTls`                      |
| `account.domains().list()`                    | `DomainList` with `domains()`                                                         |
| `account.domains().get(domainId)`             | One domain with the state of its records                                              |
| `account.domains().update(domainId, request)` | The domain after the change                                                           |
| `account.domains().verify(domainId)`          | `VerifiedDomain`, with `check()` per record: `OK`, `MISSING`, `MISMATCH`, `DNS_ERROR` |
| `account.domains().delete(domainId)`          | Nothing; mail from it is refused from then on                                         |

```java
import se.sendora.model.CnameRecord;
import se.sendora.model.SendingDomain;
import se.sendora.model.TxtRecord;

SendingDomain domain = account.domains().create("example.se");
CnameRecord returnPath = domain.returnPath();
TxtRecord dkim = domain.dkim();
System.out.println(returnPath.typeAsString() + " " + returnPath.host() + " " + returnPath.value());
System.out.println(dkim.typeAsString() + " " + dkim.host() + " " + dkim.value());
```

Sendora sends an email over TLS if the receiving mail server offers it, and
unencrypted if it does not. Set `requireTls` on a domain, and its email goes
over TLS or not at all:

```java
import se.sendora.model.UpdateDomainRequest;

account.domains().update(domainId, UpdateDomainRequest.builder()
        .requireTls(true)
        .build());
```

The change holds for every email accepted from then on, whichever server,
key or stream sends it. An email that the receiving server cannot take over
TLS bounces after about two hours, with the code `550` and the status
`5.7.10`. The bounce suppresses no address. TLS protects an email on its way
to that server, not in the recipient's mailbox.

If you send for several customers, lock each customer's server to that
customer's domains. A key that leaks from one customer's site then cannot
send as another.

```java
import se.sendora.model.SendsFrom;
import se.sendora.model.UpdateServerRequest;

account.servers().update(serverId, UpdateServerRequest.builder()
        .sendsFrom(SendsFrom.CHOSEN_DOMAINS)
        .chosenDomains("example.se")
        .build());
```

`chosenDomains` takes 1 to 100 of the account's sending domains, verified
or not, and replaces the ones the server had. `CreateServerRequest` sets
both fields too, so a server can be locked from its first key.
`SendsFrom.ALL_DOMAINS` opens it again. An administrator can do the same in
the dashboard. Every server in an answer has both `sendsFrom()` and
`chosenDomains()`.

A domain that is removed from the account leaves every lock. A locked
server that has none left sends nothing until you choose another or open
it.

A tracking domain is the host that tracked links and the open pixel use:
a subdomain of a verified sending domain, with one CNAME record to add.
CAA records above it must let Let's Encrypt issue its certificate. A host
whose records are not right within 7 days goes.

| Call                                                 | Returns                                                                         |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| `account.trackingDomains().create(host)`             | `TrackingDomain` with `cname()` to add                                          |
| `account.trackingDomains().list()`                   | `TrackingDomainList` with `trackingDomains()`                                   |
| `account.trackingDomains().get(trackingDomainId)`    | One tracking domain with what the last check found                              |
| `account.trackingDomains().verify(trackingDomainId)` | The tracking domain as it stands: `state()`, `cname().check()`, `caa().check()` |
| `account.trackingDomains().delete(trackingDomainId)` | Nothing; new mail stops using it at once                                        |

```java
import se.sendora.model.TrackingDomain;

TrackingDomain tracking = account.trackingDomains().create("links.example.se");
System.out.println(tracking.cname().typeAsString() + " " + tracking.cname().host() + " "
        + tracking.cname().value());
```

An erasure removes one person's data from every server of the account,
as a request under the right to erasure asks. The content of every
message to or from the address, sent and received, is deleted, and the
address becomes a pseudonym in the message log. The erasure is
`PENDING`, and Sendora carries it out within a minute. Erasing an address
again changes nothing more, and later mail to or from it is sent and
received as before.

| Call                                 | Returns                                                                                         |
| ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `account.erasures().create(address)` | `Erasure`, `PENDING`                                                                            |
| `account.erasures().get(erasureId)`  | The erasure; once `DONE`, its `pseudonym()`, `messages()` and `receivedMessages()`, for 30 days |

```java
import se.sendora.model.Erasure;

Erasure erasure = account.erasures().create("anna@example.com");
System.out.println(account.erasures().get(erasure.erasureId()).status());
```

A key of the wrong kind throws `wrong_token_kind`: a server key on the
account's calls, or an account key on a server's.

## Errors

Every failed call throws a `SendoraException`, which extends
`RuntimeException`. Its class says what happened, and its `code()` says
why. Every class is in `se.sendora.exception`.

| Class                          | When                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| `ApiConnectionException`       | No answer: `connection_failed`                                                              |
| `ApiTimeoutException`          | An attempt took longer than `timeout`: `timeout`                                            |
| `BadRequestException`          | 400                                                                                         |
| `AuthenticationException`      | 401                                                                                         |
| `PermissionDeniedException`    | 403                                                                                         |
| `NotFoundException`            | 404                                                                                         |
| `ConflictException`            | 409                                                                                         |
| `UnprocessableEntityException` | 422                                                                                         |
| `RateLimitException`           | 429, `rate_limited` and a used-up cap alike                                                 |
| `InternalServerException`      | 500 or more                                                                                 |
| `ApiStatusException`           | Any other status, such as 402, 410 or 413, and the base of the classes for a status         |
| `ResponseValidationException`  | An answer the SDK could not read; the call took effect                                      |
| `WebhookVerificationException` | `WebhookVerifier.verify()`: `invalid_signature`, `stale_signature` or `unexpected_response` |

`ApiTimeoutException` extends `ApiConnectionException`. An
`ApiStatusException` has `statusCode()`, and its `toJson()` and `toMap()`
return the API's error as it came. `getMessage()` returns the API's
message, and `toString()` puts the class, the code and the status before
the message.

These accessors read the fields of the API's error. Each is an empty
`Optional` or list where the error has none:

- `retryAfter()`, a `Duration`;
- `scope()`, `limit()`, `cap()` and `used()`;
- `resetsAt()`, an `Instant`;
- `max()`;
- `issues()`, one `ValidationIssue` per field, with its `path()` and
  `message()`;
- `suppressedRecipients()` and `streamId()`, on `recipient_suppressed`;
- `addresses()`, on `test_address_on_live_server`;
- `existingId()`, the id of what already exists;
- `index()` and `keys()`, on `substitution_missing`;
- `idempotencyKey()`, the key a send went under.

```java
import java.time.Duration;
import se.sendora.exception.RateLimitException;
import se.sendora.exception.SendoraException;
import se.sendora.model.ErrorCode;
import se.sendora.model.SuppressedRecipient;

try {
    sendora.email().send(email);
} catch (RateLimitException error) {
    if (error.code() == ErrorCode.MONTHLY_CAP_REACHED) {
        error.resetsAt().ifPresent(at -> System.out.println("The monthly cap is used up until " + at));
    } else {
        System.out.println("Try again in " + error.retryAfter().orElse(Duration.ofMinutes(1)));
    }
} catch (SendoraException error) {
    if (error.code() != ErrorCode.RECIPIENT_SUPPRESSED) {
        throw error;
    }
    for (SuppressedRecipient entry : error.suppressedRecipients()) {
        System.out.println(entry.address() + " " + entry.reasonAsString());
    }
}
```

| Code                              | Status | Meaning                                                                                                                            |
| --------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `invalid_request`                 | 400    | A field is wrong; `issues()` says which.                                                                                           |
| `idempotency_key_required`        | 400    | A batch was sent without a key, which the SDK always sends.                                                                        |
| `unauthorized`                    | 401    | The key is missing, malformed or revoked.                                                                                          |
| `wrong_token_kind`                | 403    | A server key where an account key is needed, or the reverse; the message names the kind.                                           |
| `send_only_key`                   | 403    | The server key can only send, and the call needs one with full access.                                                             |
| `payment_required`                | 402    | An invoice is unpaid, payment is paused, or the account's plan does not include broadcasts.                                        |
| `account_paused`                  | 403    | Sendora has paused the account.                                                                                                    |
| `account_not_active`              | 403    | The account is not approved to send, or not active for an inbound stream.                                                          |
| `tracking_unavailable`            | 403    | A message asked for tracking, and tracking is not open to the account.                                                             |
| `tracking_not_confirmed`          | 409    | A message asked for tracking before an administrator first switched it on in the dashboard.                                        |
| `spam_complaint_locked`           | 403    | Only support can lift a spam-complaint suppression.                                                                                |
| `unsubscribe_locked`              | 403    | Only support can lift a recipient's own unsubscribe.                                                                               |
| `not_found`                       | 404    | No such id on this server, or no such suppressed or not-tracked address.                                                           |
| `domain_exists`                   | 409    | The account already has the domain; `existingId()` names it.                                                                       |
| `unverified_domain_limit`         | 409    | The account has as many unverified domains as it may; `max()` says how many.                                                       |
| `domain_reserved`                 | 400    | The name is Sendora's own; no account can receive on it.                                                                           |
| `tracking_domain_exists`          | 409    | The account already has the host, or one on that sending domain; `existingId()` names it.                                          |
| `tracking_domain_limit`           | 409    | The account has as many tracking domains as it may.                                                                                |
| `tracking_host_is_sending_domain` | 422    | The host is a sending domain itself; choose a subdomain.                                                                           |
| `tracking_host_not_verified`      | 422    | The host is not under a verified sending domain of the account.                                                                    |
| `tracking_host_taken`             | 409    | Another account holds the host.                                                                                                    |
| `inbound_domain_exists`           | 409    | The stream already has a domain (`existingId()` names it), or another account holds the name verified.                             |
| `webhook_exists`                  | 409    | The server already has a webhook for that URL; `existingId()` names it.                                                            |
| `webhook_limit`                   | 409    | The server has as many webhooks as it may; `max()` says how many.                                                                  |
| `stream_exists`                   | 409    | The server already has a stream with that name; `existingId()` names it.                                                           |
| `inbound_stream_exists`           | 409    | The server already has a live inbound stream; `existingId()` names it.                                                             |
| `default_stream`                  | 409    | The default stream cannot be archived.                                                                                             |
| `last_token`                      | 409    | The only live key cannot be revoked.                                                                                               |
| `last_secret`                     | 409    | The only live secret of a webhook cannot be deleted.                                                                               |
| `secret_limit`                    | 409    | The webhook already holds two live secrets; `max()` says how many.                                                                 |
| `token_limit`                     | 409    | The server already holds ten live keys; `max()` says how many.                                                                     |
| `server_exists`                   | 409    | The account already has a server with that name.                                                                                   |
| `server_limit`                    | 409    | The account has as many servers as it may; `max()` says how many.                                                                  |
| `server_reserved`                 | 409    | The server sends Sendora's own mail and cannot be renamed, locked to domains or removed.                                           |
| `server_in_flight`                | 409    | Messages of the server are still being delivered; delete it later.                                                                 |
| `request_too_large`               | 413    | The body exceeds 10 MB, or 64 MB for a broadcast. Also the plain-text 413 of the API's proxy.                                      |
| `domain_not_found`                | 422    | A name in `chosenDomains` is no sending domain of the account; the message names it.                                               |
| `from_domain_not_allowed`         | 422    | The server is locked to chosen domains, and the From domain is not one of them.                                                    |
| `from_domain_not_verified`        | 422    | The From domain is not a verified sending domain.                                                                                  |
| `stream_not_found`                | 422    | `streamId` names no stream of this server.                                                                                         |
| `stream_archived`                 | 422    | The stream is archived and takes no new messages.                                                                                  |
| `stream_paused`                   | 422    | Sendora paused the stream after complaints; support resumes it.                                                                    |
| `stream_not_sendable`             | 422    | An inbound stream receives mail; it takes no messages and has no list.                                                             |
| `stream_not_broadcast`            | 422    | A broadcast goes on a broadcast stream; this one is transactional.                                                                 |
| `substitution_missing`            | 422    | The content names a `{{ key }}` a message does not give; `index()` and `keys()` say which.                                         |
| `broadcast_not_open`              | 409    | The broadcast is completed or cancelled; nothing is left to cancel.                                                                |
| `unsubscribe_placeholder_missing` | 422    | A broadcast message lacks `{{ unsubscribe_url }}` in a part.                                                                       |
| `list_unsubscribe_reserved`       | 422    | Sendora writes List-Unsubscribe on broadcast streams; leave it out.                                                                |
| `recipient_suppressed`            | 422    | Recipients on the suppression list; `suppressedRecipients()` lists them.                                                           |
| `test_address_on_live_server`     | 422    | Addresses at simulator.sendora.se are for test servers; `addresses()` lists them.                                                  |
| `stream_kind_not_allowed`         | 422    | A test server has no inbound stream; receive on a live server.                                                                     |
| `mode_immutable`                  | 400    | A server's mode is fixed at creation; create a new server for the other mode.                                                      |
| `idempotency_key_mismatch`        | 422    | The key was used before with a different body.                                                                                     |
| `content_expired`                 | 410    | The received message's content window has passed; the message itself stays.                                                        |
| `content_unreadable`              | 409    | The received message's stored content cannot be opened; Sendora has been told.                                                     |
| `rate_limited`                    | 429    | Per-minute limit; `retryAfter()`, `scope()`, `limit()`. Also the plain-text 429 of the API's proxy, for too many requests at once. |
| `daily_cap_reached`               | 429    | The account's daily cap is used up; `scope()`, `cap()`, `used()`, `resetsAt()`.                                                    |
| `monthly_cap_reached`             | 429    | The monthly cap is used up; `scope()`, `cap()`, `used()`, `resetsAt()`.                                                            |
| `sending_disabled`                | 503    | Sending is paused for everyone; `retryAfter()`.                                                                                    |
| `connection_failed`               | none   | The request did not reach the API, or its answer was lost; `getCause()` holds the failure.                                         |
| `timeout`                         | none   | An attempt took longer than `timeout`.                                                                                             |
| `unexpected_response`             | any    | Any other answer without a JSON error body, such as a proxy's, or a signed webhook body that is no event.                          |
| `invalid_signature`               | none   | A webhook's signature is missing, malformed or wrong.                                                                              |
| `stale_signature`                 | none   | A webhook's signature is older than the tolerance.                                                                                 |

`ErrorCode` also has `NOT_FOR_CONNECTIONS`, `READ_ONLY_CONNECTION` and
`TEST_SERVER_ONLY`. Only an app connected through Sendora's MCP server
meets them, and a key never does.

`isRetryable()` is true for the failures that the SDK retries itself:
`rate_limited`, `sending_disabled`, `connection_failed`, `timeout` and
every 5xx. It is false for `daily_cap_reached` and `monthly_cap_reached`,
which last until `resetsAt()`. `ErrorCode` lists every code this release
knows. A code newer than the release is `UNKNOWN_TO_SDK_VERSION`, with the
class of its status, and `codeAsString()` returns it as sent.

A bad argument throws one of Java's own exceptions before any request,
and none of them is a `SendoraException`:

- `NullPointerException` for a `null`;
- `IllegalArgumentException` for a bad value, such as a path id that is
  empty, `.` or `..`, or a key with a character no key has;
- `IllegalStateException` for a builder that lacks a required field, or a
  call on a closed client.

A call whose thread is interrupted throws `CancellationException`, and
the thread keeps its interrupt flag.

Neither the key nor a request's subject, text, HTML or attachments is
ever part of an exception, its message or its `toString()`. The recipient
addresses the API names are in `suppressedRecipients()` and `addresses()`
alone.

## New values and fields

The API may add a value to a set the SDK knows, such as a recipient's
status, before your release does. Each such set is an enum, such as
`RecipientStatus`, with every value the release knows and
`UNKNOWN_TO_SDK_VERSION`. A value newer than the release reads as that
constant, rather than failing the call, and the accessor that ends in
`AsString` returns it as sent: `status()` and `statusAsString()`. Give
every `switch` over such an enum a `default`, as below. A new constant
comes in a minor release, and a `switch` without `default` skips it
silently.

```java
String label = switch (recipient.status()) {
    case DELIVERED -> "delivered";
    case BOUNCED -> "bounced";
    default -> recipient.statusAsString(); // version skew
};
```

A field newer than your release has no accessor yet, but every answer
keeps the JSON it was read from. `toJson()` returns that JSON as it came,
and `toMap()` returns it as the JDK's values: `Map`, `List`, `String`,
`Boolean`, `Long` or `BigDecimal`, and `null`.

To return an answer from a Spring controller, or to store it, write it
with `toJson()`. Jackson finds no property on a class whose accessors
have no `get` prefix, so it fails on the answer itself. Every answer has
`fromJson(String)`, which reads it back.

## Retries and timeouts

Lost connections, timeouts, `rate_limited`, `sending_disabled` and server
errors are retried with jittered backoff, twice by default. That
includes the plain-text 429 of the proxy in front of the API. A retry
honours `retryAfter()`, the seconds the API asks for, when it fits within
five seconds of waiting in all. A call that is asked to wait longer throws
at once, for you to schedule. No other failure is retried, so
`daily_cap_reached` and `monthly_cap_reached` are thrown at once, with
`resetsAt()`.

A call that creates something is repeated only after a `rate_limited` or
`sending_disabled` answer. It is never repeated after a lost connection,
a timeout or a server error, so nothing is created twice. These calls are
`streams().create()`, `webhooks().create()`,
`webhooks().createSecret()`, `webhooks().replay()`,
`inboundDomains().create()`, `servers().create()`,
`servers().tokens().create()`, `domains().create()` and
`trackingDomains().create()`.

`timeout` bounds a whole attempt, connecting and reading the answer
included, 30 seconds by default. `maxRetries(0)` turns retries off.
`withTimeout()` and `withMaxRetries()` return a copy of the client that
shares its connections, for one call that may take longer or a job that
must not retry:

```java
import java.time.Duration;
import se.sendora.Sendora;

Sendora sendora = Sendora.builder()
        .fromEnv()
        .timeout(Duration.ofSeconds(10))
        .maxRetries(3)
        .build();
Sendora patient = sendora.withTimeout(Duration.ofMinutes(2)).withMaxRetries(0);
```

Each retry is logged, as "Logging" below says.

## Threads

Every call blocks its thread until the answer is read, and a retry's wait
holds it up to five seconds longer. A blocked virtual thread costs almost
nothing, so run sends on virtual threads where many happen at once.
There is no async client. In a reactive app, move a call off the event
loop, such as with Reactor's
`Mono.fromCallable(() -> sendora.email().send(email)).subscribeOn(Schedulers.boundedElastic())`.

On Java 21, never call the SDK inside `synchronized` code. A virtual
thread that blocks there holds its carrier thread until the call
returns, which Java 24 ended.

## Your own HTTP client

Without a client of your own, the SDK makes one with the JDK's defaults.
It reads no proxy from the environment, unlike curl. It uses the JVM's
`https.proxyHost` and `https.proxyPort`, or the operating system's
settings under `-Djava.net.useSystemProxies=true`. Certificates are
checked against the JVM's trust store.

Pass a `java.net.http.HttpClient` of your own as `httpClient(…)` for a
proxy, a private certificate authority or an executor. The SDK still
builds every request with its own headers, speaks HTTP/1.1 and retries.

- `build()` refuses a client that follows redirects. The API never
  redirects, and a redirect could carry the key to another host.
- Give the client a connect timeout. The SDK's `timeout` still bounds
  each attempt, but without one, opening a connection waits on the
  operating system.
- The SDK never closes your client. Close it yourself, after the SDK's
  client.

```java
import java.net.InetSocketAddress;
import java.net.ProxySelector;
import java.net.http.HttpClient;
import java.time.Duration;
import se.sendora.Sendora;

HttpClient httpClient = HttpClient.newBuilder()
        .proxy(ProxySelector.of(new InetSocketAddress("proxy.example.com", 3128)))
        .connectTimeout(Duration.ofSeconds(10))
        .build();
Sendora sendora = Sendora.builder().fromEnv().httpClient(httpClient).build();
```

On Windows, the authority that a TLS-inspecting proxy signs with is often
in Windows' own store alone. A client whose `SSLContext` trusts the
`Windows-ROOT` key store then reaches the API:

```java
import java.net.http.HttpClient;
import java.security.KeyStore;
import java.time.Duration;
import javax.net.ssl.SSLContext;
import javax.net.ssl.TrustManagerFactory;

KeyStore windows = KeyStore.getInstance("Windows-ROOT");
windows.load(null, null);
TrustManagerFactory trust = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm());
trust.init(windows);
SSLContext tls = SSLContext.getInstance("TLS");
tls.init(null, trust.getTrustManagers(), null);
HttpClient httpClient = HttpClient.newBuilder()
        .sslContext(tls)
        .connectTimeout(Duration.ofSeconds(10))
        .build();
```

## Testing your code

For tests that talk to Sendora, create a test server. It goes through
everything a live one does: validation, the suppression list, the log
and the webhooks. But nothing it accepts is delivered. Its keys start
`sk_test_`, and `Keys.isTestKey()` tells them apart, so a production
process can refuse one at startup.

Addresses at `simulator.sendora.se` (`hardbounce@`, `softbounce@`,
`deferred@`, `complaint@`, with any `+label`) produce those outcomes,
and any other address is marked delivered. Where the message's tracking
is on, `opened@` is also opened 5 seconds after its delivery, and
`clicked@` then clicked on its first tracked link 5 seconds later. A
server's mode is fixed when it is created, so going live means a new
server and a new key. Test mail is free and counts against its own
monthly cap, which all of the account's test servers share.

```java
import se.sendora.Keys;
import se.sendora.Sendora;
import se.sendora.model.CreateServerRequest;
import se.sendora.model.CreatedServer;
import se.sendora.model.ServerMode;

CreatedServer ci = account.servers().create(CreateServerRequest.builder()
        .name("CI")
        .mode(ServerMode.TEST)
        .build());

String key = System.getenv().getOrDefault("SENDORA_API_TOKEN", "");
if ("production".equals(System.getenv("APP_ENV")) && Keys.isTestKey(key)) {
    throw new IllegalStateException("SENDORA_API_TOKEN is a test key, and nothing would be delivered.");
}
Sendora sendora = Sendora.builder().token(key).build();
```

For unit tests that must not reach the network, give your code a fake.
Write the code to take a resource, such as `EmailResource`, rather than
the client, and pass it `sendora.email()` in production. Every call of a
resource interface has a default that throws
`UnsupportedOperationException`, so a fake overrides only the calls its
code makes, and keeps compiling as a release adds calls. The shorter form
of a call, such as `send(email)`, calls the full one, such as
`send(email, key)`, so override the full form.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.util.ArrayList;
import java.util.List;
import org.junit.jupiter.api.Test;
import se.sendora.EmailResource;
import se.sendora.model.AcceptedEmail;
import se.sendora.model.Email;

final class WelcomeMail {
    private final EmailResource email;

    WelcomeMail(EmailResource email) {
        this.email = email;
    }

    String send(String address) {
        AcceptedEmail accepted = email.send(Email.builder()
                .from("no-reply@example.se")
                .to(address)
                .subject("Välkommen")
                .text("Hej!")
                .build());
        return accepted.messageId();
    }
}

final class WelcomeMailTest {
    @Test
    void theWelcomeIsSent() {
        List<Email> sent = new ArrayList<>();
        EmailResource email = new EmailResource() {
            @Override
            public AcceptedEmail send(Email message, String idempotencyKey) {
                sent.add(message);
                return AcceptedEmail.fromJson("""
                        {"messageId": "0b7c6a55-6f0e-4bd4-9a3c-0f6f2f8d4a11", "status": "accepted",
                         "submittedAt": "2026-09-26T10:00:00.000Z", "test": true}
                        """);
            }
        };

        String messageId = new WelcomeMail(email).send("anna@example.com");

        assertEquals("0b7c6a55-6f0e-4bd4-9a3c-0f6f2f8d4a11", messageId);
        assertEquals(1, sent.size());
    }
}
```

An answer has no public constructor, since a new field would change it.
Build one from the API reference's JSON with its `fromJson()`, as above,
and an event the same way. Build an exception from a status and the
API's error body with `SendoraException.fromResponse()`. The SDK still
checks the JSON it reads. A new release may read a field that an older
fixture lacks, and the fixture then fails, so refresh your fixtures from
the reference after an upgrade.

```java
import se.sendora.exception.ApiStatusException;
import se.sendora.exception.SendoraException;

ApiStatusException refused = SendoraException.fromResponse(422, """
        {"error": "from_domain_not_verified", "message": "The From domain is not verified."}
        """);
```

To test the whole client, point `baseUrl` at a stub server on loopback,
such as WireMock, that answers with the reference's JSON. `http` is
allowed to a loopback address alone. The SDK repeats a call after a
retryable answer, such as a `503`, so turn retries off in a test that
gives one:

```java
import se.sendora.Sendora;

Sendora sendora = Sendora.builder()
        .token("sk_unit_test")
        .baseUrl("http://127.0.0.1:" + port)
        .maxRetries(0)
        .build();
```

## Logging

The SDK logs one thing: each retry, at `DEBUG`, through `System.Logger`
under the name `se.sendora`. The line holds the method, the route's
pattern such as `/v1/messages/{id}`, the code and the wait, and never an
id. `System.Logger` goes to `java.util.logging` unless your app routes
it elsewhere, such as to SLF4J with `slf4j-jdk-platform-logging` or to
Log4j with `log4j-jpl`.

Two of the JDK's own switches print the key. Never set either where a
log is kept:

- `jdk.httpclient.HttpClient.log` at `headers` or `all` prints each
  request's headers, `Authorization` included.
- `javax.net.debug` at `all`, or at `record` with `plaintext`, prints
  each TLS record's plaintext, which holds the headers and the body.

`build()` logs a `WARNING` when either is set so. A Java stack trace shows
no argument's value, and an exception holds nothing of a request but its
idempotency key.

## Kotlin

Kotlin calls the SDK as it calls any Java library, and needs no
annotation library on its classpath. An absent value is an `Optional`,
so a call never hands Kotlin a `null` it did not expect.

## Versions

The package follows semantic versioning. A breaking change comes only
in a major version: a renamed or removed class, method or accessor, a
changed error code, or a newer floor than Java 21. A minor adds methods,
accessors, builder methods, overloads, enum constants or event classes,
and a patch fixes a bug.

A release adds an overload rather than change a method, so code compiled
against an older release keeps working. A new enum constant or event
class comes in a minor, which is why every `switch` over one needs a
`default`. Renovate and Dependabot find each new version in the
repository's `maven-metadata.xml`. `CHANGELOG.md`, in the sources jar,
lists what each release changed.

## Docs

Guides and the HTTP reference: [sendora.se/docs](https://sendora.se/docs).
