---
name: sendora-php
description: Send email through Sendora with the sendora/sendora-php package, read the message log, manage streams, suppressions, keys, webhooks, servers and sending domains, receive signed webhooks, and send Symfony Mailer's mail through the API. Use when a task mentions Sendora or the sendora/sendora-php package.
---

# Sendora

`sendora/sendora-php` is the PHP client for the Sendora API. It runs on
PHP 8.2 or newer with ext-curl and ext-json, and is typed for PHPStan.
The README beside this skill is the complete reference: every call,
every error code and every event is in it.

## Rules

- Two kinds of key, two clients. A server key (`sk_…`) drives
  `new Sendora()`: `email`, `broadcasts`, `messages`, `inbound`,
  `inboundDomains`, `server`, `streams`, `suppressions`, `trackingOptOuts`,
  `tokens` and `webhooks`, all inside one server. An account key
  (`ak_…`) drives `new SendoraAccount()`: `servers`, `servers->tokens`,
  `domains`, `trackingDomains` and `erasures`, and it never sends. A key
  of the wrong kind throws `wrong_token_kind`.
- A server key has full access to its server, or can only send. A send-only
  key calls `email->send()`, `email->sendBatch()`, `broadcasts->send()` and
  `server->get()`, and every other call throws `send_only_key`. Give a
  system that only sends such a key: `access: 'send_only'` in
  `$account->servers->tokens->create()`, or `tokenAccess: 'send_only'` in
  `$account->servers->create()`. Both default to `full`. A key made in the
  dashboard can only send, unless the person chose Full access.
- Every key is a secret. Leave `token` out and the clients read
  `SENDORA_API_TOKEN` and `SENDORA_ACCOUNT_TOKEN` from `$_SERVER`,
  `$_ENV` or `getenv()`. Never hard-code a key or send it to a browser.
  Under PHP-FPM, set the variable in the pool with `env[...]` or pass the
  key in. A client without a key throws `InvalidArgumentException`, so
  construct one per process at startup and share it, as a service in a
  container.
- A server is created with its first key:
  `$account->servers->create(name: ...)` returns `->token->token` once,
  and `new Sendora($token)` sends with it. A server holds at most ten
  live keys, so each system can have its own, and the account two. Rotate
  by creating the new key, switching to it, then revoking the old one. The
  last live key can never be revoked.
  The account key creates and revokes a server's keys
  (`$account->servers->tokens`). A server key only reads them
  (`$sendora->tokens->list()` and `->get()`). Its `tokens->create()` and
  `tokens->revoke()` are deprecated and refused (`wrong_token_kind`).
- A server sends from every verified domain of the account until it is
  locked. If the account sends for several customers, lock each customer's
  server to that customer's domains, so that a leaked key cannot send as
  another customer. Pass `sendsFrom: 'chosen_domains'` and
  `chosenDomains: [...]` to `$account->servers->create()` or to
  `$account->servers->update($serverId, ...)`. `sendsFrom: 'all_domains'`
  opens it again. A name the account does not have is `domain_not_found`.
- For tests and CI, use a test server:
  `$account->servers->create(name: ..., mode: 'test')`. It accepts, logs
  and fires webhooks like a live one but delivers nothing. Its keys start
  `sk_test_`, and `Keys::isTestKey($token)` tells them apart at startup.
  Addresses at `simulator.sendora.se` (`hardbounce@`, `softbounce@`,
  `deferred@`, `complaint@`) produce those outcomes on a test server and
  are refused on a live one (`test_address_on_live_server`). Where the
  message's tracking is on, `opened@` adds an open and `clicked@` an open
  and a click. A server's mode never changes. For unit tests, pass
  `httpClient:` a fake PSR-18 client, such as Symfony's `MockHttpClient`
  inside a `Psr18Client`, or double a resource class with `createMock()`.
- Arguments are named, with the API's camelCase names. The ids of a path
  come first, by position, and every other argument is named. Do not
  build request bodies by hand or call curl yourself.
- Do not add idempotency keys or retry loops of your own. The SDK gives
  every send a key and repeats a call only when repeating is safe. Pass
  `idempotencyKey:` only when a retry may come from another process,
  such as a queued job. There is no async client: send from a queued job
  when a request must not wait.
- Every failed call throws a `SendoraException`. Catch its subclass or
  compare `$error->errorCode` with an `ErrorCode` case's `->value`, and
  rethrow anything else. Never swallow it. A bad argument throws the
  SDK's `InvalidArgumentException` before any request.
- Answers are readonly classes. A property that holds one of a set of
  values, such as a recipient's `status`, is a string that may hold a
  value newer than the release. Compare it with an enum's `->value`, such
  as `RecipientStatus::Delivered->value`, and give a `match` over it a
  `default` arm.
- A batch never throws for one bad message: check each of
  `sendBatch(...)->results` with `instanceof RefusedBatchItem`.
- Delivery is asynchronous. `email->send()` returns `accepted`. Whether
  the receiver took the message is in
  `messages->get($messageId)->recipients` and in the `delivered`,
  `bounced`, `deferred` and `spam_complaint` webhook events.
- Verify a webhook before parsing it with `WebhookVerifier::verify()`.
  Give it the raw body exactly as it arrived,
  `file_get_contents('php://input')` or `$request->getContent()`, with
  `signature:` the `Sendora-Signature` header and `secret:` the
  webhook's secret. Tell the events apart with `instanceof`, never by
  comparing `$event->event`, and handle `UnknownEvent`, an event newer
  than the release. Answer 2xx quickly and do the work afterwards.
  Deliveries arrive at least once, so key handling on `$event->id`.
- `trackingOptOuts` is the server's list of addresses that are never
  tracked. Remove an entry whose `source` is `recipient` only after new
  consent. An erased entry has a `null` `address`, and only its address
  removes it.
- A message leaves out each recipient on its stream's suppression list, and
  goes to the others. Nothing else tells the app, so read `suppressed` on the
  answer, and log the `messageId` and the count, never the addresses. Symfony
  Mailer's transport logs that warning itself. If every recipient is on the
  list, the send throws `recipient_suppressed`. So give a message that one
  person must get, such as an invoice, no other recipient. Lift a hard bounce
  with `suppressions->delete(address: ...)`. A spam complaint or an unsubscribe
  cannot be lifted by the customer. Pass `streamId:` when the send went on a
  stream other than the default.
- `from` must be on a verified sending domain of the account.
  `$account->domains->create(domain: ...)` returns the two DNS records
  to add, and `$account->domains->verify()` checks them now. A server
  key cannot manage domains, but `server->get()` names those a From may
  use (`sendingDomains`). On a server locked to chosen domains, any
  other domain fails with `from_domain_not_allowed`. A test server may
  also send from any address at `simulator.sendora.se`. A verified
  domain whose record goes missing keeps sending for 24 hours
  (`failingSince`), and a `dns_error` changes nothing.
- An email goes unencrypted if the receiving mail server offers no TLS. If
  the user wants a domain's email encrypted or not sent, pass
  `requireTls: true` to `$account->domains->create()` or to
  `$account->domains->update($domainId, ...)`. An email that the receiving
  server cannot take over TLS then bounces with `5.7.10`, and its address
  is not suppressed. Never set it without asking the user.
- To rotate a domain's DKIM key, call
  `$account->domains->createNewDkimKey($domainId)` and add the TXT record in
  `newDkim`. Add it beside the old record, never in its place: the old key
  signs until Sendora finds the new record. Remove an old record in
  `oldDkim` only after its `keepUntil`.
  `$account->domains->deleteNewDkimKey($domainId)` drops a new key whose
  record never comes.
- A person who asks to be forgotten is erased with the account key.
  `$account->erasures->create(address: ...)` returns a pending erasure,
  and `$account->erasures->get($erasureId)` shows it `done` within a
  minute. It deletes their messages' content and puts a pseudonym in the
  log on every server. It blocks nothing. `address_is_sender` means that the
  account itself sends from the address. Never pass `allowSender: true`
  without asking the user, since everything sent from it then loses its
  content for good.
- A message goes on the server's default transactional stream unless it
  names another with `streamId:`, and `streams->create()` adds one. Never
  make a stream per message or per customer: a stream is a kind of mail.
- Mail to many goes as one broadcast: `broadcasts->send()` on a broadcast
  stream, with the content once and `messages:` holding one entry per
  recipient, at most 50,000. Follow it with `broadcasts->get()` and stop
  it with `broadcasts->cancel()`. Personalise with `{{ key }}` in the
  content and `substitutions` on each entry. Never loop over
  `email->send()` for a list.
- A message on a broadcast stream must carry `{{ unsubscribe_url }}` in
  its text and its HTML. Sendora puts each recipient's own link there and
  writes the List-Unsubscribe headers itself. An `unsubscribed` event
  tells your system to stop, and the address is then on that stream's
  list.
- Symfony Mailer sends through the API with
  `MAILER_DSN=sendora+api://KEY@default`, once `SendoraTransportFactory`
  is registered as the README shows. Symfony's `TagHeader` and
  `MetadataHeader` become the tag and the metadata. Its `TrackingHeader` can
  turn tracking off but not on, since the stream's switches do that.
- In a Symfony app, take webhooks with Symfony's Webhook component:
  register `Sendora\Mailer\Webhook\SendoraRequestParser` and route a type
  to it under `framework.webhook.routing`, with the webhook's secret, as
  the README shows. It checks the signature, so verify nothing again in
  the consumer. The events about a message arrive as
  `MailerDeliveryEvent` and `MailerEngagementEvent`, and every other one,
  `inbound` among them, as a `RemoteEvent` named after it.
- In a Laravel app, install `sendora/sendora-laravel`, which installs
  this package. `MAIL_MAILER=sendora` sends Laravel's mail, the clients
  come from the container, and the package's route checks each webhook
  and fires a Laravel event.

## The shape of a call

```php
use Sendora\Exception\SendoraException;
use Sendora\Sendora;
use Sendora\Types\ErrorCode;

$sendora = new Sendora();

try {
    $accepted = $sendora->email->send(
        from: ['email' => 'no-reply@example.se', 'name' => 'Example AB'],
        to: ['anna@example.com'],
        bcc: ['arkiv@example.se'],
        subject: 'Tack för din beställning',
        text: 'Hej Anna, vi har tagit emot din beställning.',
        tag: 'order',
    );
    echo $accepted->messageId, "\n";
    if ($accepted->suppressed !== []) {
        error_log("{$accepted->messageId} left out " . count($accepted->suppressed) . ' suppressed');
    }
} catch (SendoraException $error) {
    if ($error->errorCode !== ErrorCode::RecipientSuppressed->value) {
        throw $error;
    }
    echo "nobody is left to send to\n";
}
```

## Where to read more

- The README beside this skill: every method, every error code, retries,
  webhooks and events, the Symfony Mailer transport, Symfony's webhook
  parser, testing, logging and tracing.
- The guides and the HTTP reference at https://sendora.se/docs.
