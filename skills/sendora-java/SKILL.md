---
name: sendora-java
description: Send email through Sendora with the se.sendora:sendora-java package, read the message log, manage streams, suppressions, keys, webhooks, servers and sending domains, and receive signed webhooks. Use when a task mentions Sendora or the se.sendora:sendora-java package.
---

# Sendora

`se.sendora:sendora-java` is the Java client for the Sendora API. It runs
on Java 21 or newer and needs nothing but the JDK.
The README beside this skill is the complete reference: every call,
every error code and every event is in it.

## Rules

- The package comes from `https://maven.sendora.se`, never from Maven
  Central. Add that repository for the group `se.sendora` alone, as the
  README's Install section shows for Gradle and Maven, and keep its
  signature check. An artifact named like Sendora on Maven Central is
  someone else's.
- In a Spring Boot app, install `se.sendora:sendora-spring-boot-starter`,
  which installs this package. Spring's `JavaMailSender` then sends through
  Sendora, the clients are beans, and the starter's endpoint checks each
  webhook and publishes a Spring event. The guide at
  https://sendora.se/docs/spring-boot has the settings, and lists the
  versions of Spring Boot that the starter runs on.
- Two kinds of key, two clients. A server key (`sk_…`) drives
  `Sendora.fromEnv()`: `email()`, `broadcasts()`, `messages()`,
  `inbound()`, `inboundDomains()`, `server()`, `streams()`,
  `suppressions()`, `trackingOptOuts()`, `tokens()` and `webhooks()`,
  all inside one server. An account key (`ak_…`) drives
  `SendoraAccount.fromEnv()`: `servers()`, `servers().tokens()`,
  `domains()`, `trackingDomains()` and `erasures()`, and it never sends.
  A key of the wrong kind throws `wrong_token_kind`.
- A server key has full access to its server, or can only send. A send-only
  key calls `email()`, `broadcasts().send()` and `server().get()`, and
  every other call throws `send_only_key`. Give a system that only sends
  such a key: `.access(TokenAccess.SEND_ONLY)` on a `CreateTokenRequest`
  for `account.servers().tokens().create(serverId, request)`, or
  `.tokenAccess(TokenAccess.SEND_ONLY)` on the `CreateServerRequest`. Both
  default to `FULL`. A key made in the dashboard can only send, unless the
  person chose Full access.
- Every key is a secret. `fromEnv()` reads `SENDORA_API_TOKEN` or
  `SENDORA_ACCOUNT_TOKEN`. Never hard-code a key, log it or send it to a
  browser. A client without a key throws `IllegalStateException`, so
  build one per application at startup and share it, such as a Spring
  `@Bean`. It is thread-safe and `AutoCloseable`.
- A server is created with its first key:
  `account.servers().create(...)` returns `token().token()` once, and
  `Sendora.builder().token(...).build()` sends with it. A server holds at
  most ten live keys, so each system can have its own, and the account
  two. Rotate by creating the new key, switching to it, then revoking the
  old one. The last live key can never be revoked. The account key creates and revokes a server's keys
  (`account.servers().tokens()`). A server key only reads them
  (`sendora.tokens().list()` and `.get()`). Its `tokens().create()` and
  `tokens().revoke()` are deprecated and refused (`wrong_token_kind`).
- A server sends from every verified domain of the account until it is
  locked. If the account sends for several customers, lock each customer's
  server to that customer's domains, so that a leaked key cannot send as
  another customer. Set `.sendsFrom(SendsFrom.CHOSEN_DOMAINS)` and
  `.chosenDomains(...)` on the `CreateServerRequest`, or on an
  `UpdateServerRequest` for `account.servers().update(serverId, request)`.
  `SendsFrom.ALL_DOMAINS` opens it again. A name the account does not have
  is `domain_not_found`.
- For tests and CI, use a test server: `CreateServerRequest` with
  `.mode(ServerMode.TEST)`. It accepts, logs and fires webhooks like a
  live one but delivers nothing. Its keys start `sk_test_`, and
  `Keys.isTestKey(key)` tells them apart at startup. Addresses at
  `simulator.sendora.se` (`hardbounce@`, `softbounce@`, `deferred@`,
  `complaint@`) produce those outcomes on a test server and are refused
  on a live one (`test_address_on_live_server`). Where the message's
  tracking is on, `opened@` adds an open and `clicked@` an open and a
  click. A server's mode never changes.
- For unit tests, make the code take a resource interface, such as
  `EmailResource`, and pass a fake that overrides only the calls the code
  makes. Override the form with the idempotency key or the request, which
  the shorter forms call. Build answers with `AcceptedEmail.fromJson(...)`
  and the like, and exceptions with `SendoraException.fromResponse(...)`.
  Or point `baseUrl` at a stub server on `http://127.0.0.1`, with
  `maxRetries(0)`. A fake needs no mocking library.
- Build every request with its builder, such as `Email.builder()`. The
  ids of a path come first, then the request. A body of one field takes
  that field, such as `trackingOptOuts().add(address)`. Do not build request
  bodies by hand or call `HttpClient` yourself.
- Do not add idempotency keys or retry loops of your own. The SDK gives
  every send a key and repeats a call only when repeating is safe. Pass a
  key as the last argument only when a retry may come from another
  process, such as a queued job.
- Every call blocks. There is no async client. Run calls on virtual
  threads, and in reactive code move them off the event loop. On Java 21,
  never call the SDK inside `synchronized` code.
- Every failed call throws an unchecked `SendoraException`. Catch its
  subclass, or compare `error.code()` with an `ErrorCode` constant, and
  rethrow anything else. Never swallow it. A bad argument throws
  `NullPointerException`, `IllegalArgumentException` or
  `IllegalStateException` before any request.
- Answers are immutable classes, with accessors named as the API's fields:
  `messageId()`, not `getMessageId()`. An absent value is an `Optional`.
  A fixed set, such as a recipient's `status()`, is an enum that reads a
  value newer than the release as `UNKNOWN_TO_SDK_VERSION`, with
  `statusAsString()` beside it. Give every `switch` over one a
  `default -> {} // version skew`. Write an answer out with `toJson()`,
  never with Jackson.
- A batch never throws for one bad message: check each of
  `sendBatch(...).results()` with `instanceof RefusedBatchItem`.
- Delivery is asynchronous. `email().send()` returns `ACCEPTED`. Whether
  the receiver took the message is in
  `messages().get(messageId).recipients()` and in the `delivered`,
  `bounced`, `deferred` and `spam_complaint` webhook events.
- Verify a webhook before parsing it, with a `WebhookVerifier` built once
  by `WebhookVerifier.of(secret)`. Pass `verify()` the raw body as
  `byte[]`, `@RequestBody byte[]` in Spring MVC, and the
  `Sendora-Signature` header. Tell the events apart with a `switch` over
  their classes, such as `case BouncedEvent bounced ->`, with a `default`
  branch, and handle `UnknownEvent`, an event newer than the release.
  Answer 2xx quickly and do the work afterwards. Deliveries arrive at
  least once, so key handling on `event.id()`.
- `trackingOptOuts()` is the server's list of addresses that are never
  tracked. Remove an entry whose `source()` is `RECIPIENT` only after new
  consent. An erased entry has an empty `address()`, and only its address
  removes it.
- A message leaves out each recipient on its stream's suppression list, and
  goes to the others. Nothing else tells the app, so read `suppressed()` on the
  answer, and log the `messageId()` and the count, never the addresses. If
  every recipient is on the list, the send throws `recipient_suppressed`. So
  give a message that one person must get, such as an invoice, no other
  recipient. Lift a hard bounce with `suppressions().delete(...)`. A spam
  complaint or an unsubscribe cannot be lifted by the customer. Set `streamId`
  when the send went on a stream other than the default.
- `from` must be on a verified sending domain of the account.
  `account.domains().create(domain)` returns the two DNS records to add,
  and `account.domains().verify(domainId)` checks them now. A server key
  cannot manage domains, but `server().get().sendingDomains()` names
  those a From may use. On a server locked to chosen domains, any other
  domain fails with `from_domain_not_allowed`. A test server may also
  send from any address at `simulator.sendora.se`. A verified domain
  whose record goes missing keeps sending for 24 hours
  (`failingSince()`), and a `DNS_ERROR` changes nothing.
- An email goes unencrypted if the receiving mail server offers no TLS. If
  the user wants a domain's email encrypted or not sent, set
  `requireTls(true)` in the `UpdateDomainRequest` of
  `account.domains().update(domainId, request)`, or in the
  `CreateDomainRequest` of `account.domains().create(request)`. An email that
  the receiving server cannot take over TLS then bounces with `5.7.10`, and
  its address is not suppressed. Never set it without asking the user.
- To rotate a domain's DKIM key, call
  `account.domains().createNewDkimKey(domainId)` and add the TXT record in
  `newDkim()`. Add it beside the old record, never in its place: the old key
  signs until Sendora finds the new record. Remove an old record in
  `oldDkim()` only after its `keepUntil()`.
  `account.domains().deleteNewDkimKey(domainId)` drops a new key whose
  record never comes.
- A person who asks to be forgotten is erased with the account key.
  `account.erasures().create(address)` returns a pending erasure, and
  `account.erasures().get(erasureId)` shows it `DONE` within a minute. It
  deletes their messages' content and puts a pseudonym in the log on
  every server. It blocks nothing. `address_is_sender` means that the
  account itself sends from the address. Never set `allowSender(true)` on a
  `CreateErasureRequest` without asking the user, since everything sent from
  the address then loses its content for good.
- A message goes on the server's default transactional stream unless it
  names another with `streamId`, and `streams().create()` adds one. Never
  make a stream per message or per customer: a stream is a kind of mail.
- Mail to many goes as one broadcast: `broadcasts().send()` on a
  broadcast stream, with the content once and one `BroadcastMessageEntry`
  per recipient, at most 50,000. Follow it with `broadcasts().get()` and
  stop it with `broadcasts().cancel()`. Personalise with `{{ key }}` in
  the content and `putSubstitution()` on each entry. Never loop over
  `email().send()` for a list.
- A message on a broadcast stream must carry `{{ unsubscribe_url }}` in
  its text and its HTML. Sendora puts each recipient's own link there and
  writes the List-Unsubscribe headers itself. An `unsubscribed` event
  tells your system to stop, and the address is then on that stream's
  list.

## The shape of a call

```java
import se.sendora.Sendora;
import se.sendora.exception.SendoraException;
import se.sendora.model.AcceptedEmail;
import se.sendora.model.Email;
import se.sendora.model.ErrorCode;

Sendora sendora = Sendora.fromEnv();

try {
    AcceptedEmail accepted = sendora.email().send(Email.builder()
            .from("no-reply@example.se", "Example AB")
            .to("anna@example.com")
            .bcc("arkiv@example.se")
            .subject("Tack för din beställning")
            .text("Hej Anna, vi har tagit emot din beställning.")
            .tag("order")
            .build());
    System.out.println(accepted.messageId());
    if (!accepted.suppressed().isEmpty()) {
        System.out.println(
                accepted.messageId() + " left out " + accepted.suppressed().size() + " suppressed");
    }
} catch (SendoraException error) {
    if (error.code() != ErrorCode.RECIPIENT_SUPPRESSED) {
        throw error;
    }
    System.out.println("nobody is left to send to");
}
```

## Where to read more

- The README beside this skill: every method, every error code,
  retries, webhooks and events, testing, logging and your own HTTP
  client.
- The guides and the HTTP reference at https://sendora.se/docs.
