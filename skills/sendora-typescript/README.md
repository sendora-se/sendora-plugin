# @sendora/sdk

The official TypeScript SDK for [Sendora](https://sendora.se), email through an
API and SMTP. Zero dependencies. Runs on Node 20.19 or newer and on any runtime with `fetch` and WebCrypto: Bun, Deno, Cloudflare
Workers. ESM only; CommonJS projects on Node 20.19 or 22.12 and newer load it
with `require`.

```sh
npm install @sendora/sdk
```

Two clients, two kinds of key. `Sendora` takes a server key (`sk_…`) and
works inside one server: sending, broadcasts, the log,
received mail, streams, suppressions, the not-tracked list, tokens, webhooks and the server's
own limits. `SendoraAccount` takes an account key
(`ak_…`) and manages the account: its servers, their keys, its sending and tracking
domains, and erasures of a person's data. Both keys are secrets: keep them on the server and never ship
them to a browser. Either client throws at construction when its key is
missing, so build it at startup.

A server key has full access to its server, or can only send. One made in
the dashboard can only send, unless you choose **Full access** there. It
works for `email.send`, `email.sendBatch`, `broadcasts.send` and
`server.get`. Every other call needs full access, and throws
`send_only_key` without it.

```ts
import { Sendora } from '@sendora/sdk';

const sendora = new Sendora({ token: process.env.SENDORA_API_TOKEN });

const { messageId } = await sendora.email.send({
  from: { email: 'no-reply@example.se', name: 'Example AB' },
  to: ['anna@example.com'],
  subject: 'Din faktura för september',
  text: 'Hej Anna, fakturan finns bifogad.',
  attachments: [{ name: 'faktura.pdf', content: pdfBytes, contentType: 'application/pdf' }],
  tag: 'invoice',
  metadata: { invoiceId: '2026-0912' },
});
```

`from` must be on a verified sending domain that the server may send from.
A test server may also send from any address at `simulator.sendora.se`.
`to`, `cc` and `bcc` take plain addresses or objects with a display name,
at most 50 in all; at least one of `text` and `html` is required.
`streamId` names the stream of the server the message goes on; without it
the default transactional stream. Attachments take bytes (`Uint8Array`, so
a Node `Buffer` too) or a base64 string. Every method takes what the route
takes and answers what the route answers; every call accepts an
`options.signal` to cancel it.

Both clients take these options beside `token`, each of them optional:

| Option       | Default                  | What it sets                                                  |
| ------------ | ------------------------ | ------------------------------------------------------------- |
| `baseUrl`    | `https://api.sendora.se` | The API's address, such as a stub server's in your tests      |
| `timeoutMs`  | 30000                    | How long one attempt may take, in milliseconds                |
| `maxRetries` | 2                        | How many times a failed call is repeated; 0 turns retries off |
| `fetch`      | The global `fetch`       | A fetch of your own, such as one through a proxy              |

## Sending

| Call                                          | Answers                                                                    |
| --------------------------------------------- | -------------------------------------------------------------------------- |
| `sendora.email.send(message, options?)`       | `{ messageId, status: 'accepted', submittedAt, test }`                     |
| `sendora.email.sendBatch(messages, options?)` | `{ results }`, one per message in order, `accepted` with its id or `error` |

`accepted` means the message is stored and on its way to the mail server;
delivery, deferral, bounce and complaint arrive later as events on the
message and as webhooks.

`options.idempotencyKey` names the request so a retry cannot send twice.
The SDK makes a random UUID when you give none; give your own when a retry
may come from another process. The API remembers a key for 24 hours and
refuses it with a different body (`idempotency_key_mismatch`).

A message's `trackOpens` and `trackLinks` switch tracking on or off for that
message, whatever its stream's switches say. Left out, the stream decides. A
`true` throws `tracking_not_confirmed` until an administrator has first
switched tracking on in the dashboard. Where tracking is not open to the
account, it throws `tracking_unavailable`.

A batch never fails halfway. Each result is `status: 'accepted'` with the
id, or `status: 'error'` with the same `error` code a single send would
throw; a retried batch answers the items sent before with `replayed: true`.

```ts
const { results } = await sendora.email.sendBatch(messages, { idempotencyKey: 'invoices-2026-09' });
for (const result of results) {
  if (result.status === 'error') {
    console.log(result.index, result.error, result.message);
  }
}
```

## Messages

| Call                                                         | Answers                                                                                 |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| `sendora.messages.get(messageId)`                            | The message with its recipients, `tracking`, its attachments described and its timeline |
| `sendora.messages.search(filters?)`                          | `{ messages, next }`, one page newest first                                             |
| `sendora.messages.searchAll(filters?)`                       | Every match, page by page, for `for await`                                              |
| `sendora.inbound.get(inboundMessageId)`                      | A received message: envelope, parties, headers, text, HTML, attachments described       |
| `sendora.inbound.search(filters?)`                           | `{ messages, next }` of received mail, newest first                                     |
| `sendora.inbound.searchAll(filters?)`                        | Every received match, page by page, for `for await`                                     |
| `sendora.inbound.raw(inboundMessageId)`                      | The raw message as bytes, `message/rfc822`                                              |
| `sendora.inbound.attachment(inboundMessageId, attachmentId)` | An attachment's bytes                                                                   |

A stream can also receive on a domain of yours: every address on it,
whatever the local part, lands on the stream. Claim it with the stream
id, add the two records the answer gives, an MX that names Sendora and a
TXT record that proves the claim, and mail is accepted once both are
seen. A stream holds one domain, and the first account to verify a name
holds it.

| Call                                                  | Answers                                                                      |
| ----------------------------------------------------- | ---------------------------------------------------------------------------- |
| `sendora.inboundDomains.create({ streamId, domain })` | The domain with `mx` and `txt` to add                                        |
| `sendora.inboundDomains.list()`                       | `{ domains }` of the server                                                  |
| `sendora.inboundDomains.get(inboundDomainId)`         | One domain with the state of its records                                     |
| `sendora.inboundDomains.verify(inboundDomainId)`      | The domain plus `check` per record: `ok`, `missing`, `mismatch`, `dns_error` |
| `sendora.inboundDomains.delete(inboundDomainId)`      | Nothing; mail to it is refused from then on                                  |

Filters: `recipient`, a whole address or three characters or more of one,
`streamId`, `tag`, `status` (`queued`, `delivered`, `deferred`, `bounced`,
`expired`, or a list of them), `from` and `to` as `Date` or ISO 8601,
`limit` (1 to 100), `after`. Bodies are never returned; the log keeps messages for 13
months.

Where mail is tracked, each recipient has `tracked`, `opens`, `clicks`,
`firstOpenAt` and `firstHumanOpenAt`. `messages.get` adds `tracking`, and its
timeline holds `Open` and `Click` events with their labels. An administrator
switches tracking on for a stream in the dashboard. A message's own
`trackOpens` and `trackLinks` win over the stream's.

```ts
const message = await sendora.messages.get(messageId);
const delivered = message.recipients.every((recipient) => recipient.status === 'delivered');

for await (const bounced of sendora.messages.searchAll({
  status: 'bounced',
  from: new Date('2026-09-01'),
})) {
  console.log(bounced.messageId, bounced.subject);
}
```

## Streams

Every message goes on a stream of its server. A server starts with a
default transactional stream, and the account adds more: transactional
and broadcast ones, open to every account, and one inbound stream, which
receives mail at its `inboundAddress` instead of sending. Each sending stream has a
suppression list of its own. Its `trackOpens` and `trackLinks` show its
tracking switches, which an administrator moves in the dashboard.

| Call                                                               | Answers                                                                                                              |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `sendora.streams.create({ kind, name })`                           | The stream; a taken name is `stream_exists`, a second inbound stream `inbound_stream_exists`, both with `existingId` |
| `sendora.streams.list()`                                           | `{ streams }`, archived ones included                                                                                |
| `sendora.streams.get(streamId)`                                    | One stream                                                                                                           |
| `sendora.streams.update(streamId, { name, contentRetentionDays })` | The updated stream; the days apply to an inbound stream                                                              |
| `sendora.streams.archive(streamId)`                                | The stream with `archivedAt`; it takes no new messages from then on                                                  |

```ts
const stream = await sendora.streams.create({ kind: 'transactional', name: 'Aviseringar' });
await sendora.email.send({ ...message, streamId: stream.streamId });
```

## Broadcasts

One message to many on a broadcast stream, sent as a whole: the content
once and one entry per message, up to 50,000 and 50 MB per broadcast.
Every message is a message in the log with its own events and webhooks,
carrying the `broadcastId`, and every recipient gets their own
unsubscribe link where `{{ unsubscribe_url }}` stands. Addresses on the
stream's suppression list are dropped and counted in `suppressed`. The
SDK sets an idempotency key, so a retry answers the same broadcast. A
message's `substitutions`, up to 20 strings, replace `{{ key }}` in the
subject, the text and the HTML, escaped in the HTML; a key the content
names that a message lacks throws `substitution_missing`.

A broadcast's `trackOpens` and `trackLinks` apply to every message, as a
send's do.

| Call                                           | Answers                                                                            |
| ---------------------------------------------- | ---------------------------------------------------------------------------------- |
| `sendora.broadcasts.send(broadcast, options?)` | `{ broadcastId, total, suppressed, test }`; refused whole otherwise                |
| `sendora.broadcasts.get(broadcastId)`          | The broadcast with `status`, `released`, `failed`, `opened`, `clicked` and `links` |
| `sendora.broadcasts.list({ limit?, after? })`  | `{ broadcasts, next }`, newest first                                               |
| `sendora.broadcasts.cancel(broadcastId)`       | The cancelled broadcast; what had not left counts as failed                        |

```ts
const { broadcastId } = await sendora.broadcasts.send({
  streamId: '7c9e6679-7425-40de-944b-e07fc1f90ae7',
  from: { email: 'nyheter@example.se', name: 'Example AB' },
  subject: 'Nyheter i oktober',
  text: 'Hej! Här är månadens nyheter. Vill du inte ha fler? {{ unsubscribe_url }}',
  messages: ['anna@example.com', 'bo@example.com'].map((email) => ({ to: [email] })),
});
const progress = await sendora.broadcasts.get(broadcastId);
```

## Suppressions

Addresses the server no longer sends to: hard bounces, spam complaints,
unsubscribes and entries added by hand. A send to one of them throws `recipient_suppressed`.

| Call                                                       | Answers                                   |
| ---------------------------------------------------------- | ----------------------------------------- |
| `sendora.suppressions.list({ streamId?, limit?, after? })` | `{ suppressions, next }`, newest first    |
| `sendora.suppressions.listAll({ streamId? })`              | Every entry, for `for await`              |
| `sendora.suppressions.delete({ address, streamId? })`      | Nothing; the address may be sent to again |

Every stream has a list of its own; without `streamId` the calls mean the
default transactional stream. A spam complaint or a recipient's own
unsubscribe cannot be lifted this way (`spam_complaint_locked`,
`unsubscribe_locked`); only Sendora support can, at the recipient's own
request. A refused send carries `streamId` beside `suppressed`.

```ts
await sendora.suppressions.delete({ address: 'anna@example.com' });
```

## The not-tracked list

Addresses the server never tracks, on any of its streams. Mail to one still
goes out, untracked, and its opens and clicks of mail already sent are not
recorded.

| Call                                               | Answers                                           |
| -------------------------------------------------- | ------------------------------------------------- |
| `sendora.trackingOptOuts.list({ limit?, after? })` | `{ trackingOptOuts, next }`, newest first         |
| `sendora.trackingOptOuts.listAll()`                | Every entry, for `for await`                      |
| `sendora.trackingOptOuts.add({ address })`         | The entry, as it stands if the address was listed |
| `sendora.trackingOptOuts.delete({ address })`      | Nothing; `not_found` if the address is not listed |

An entry's `source` is `manual`, or `recipient` if the recipient asked for it.
Remove a recipient's own entry only after new consent. An entry's `address` is
`null` when only a keyed hash of it is left, after an erasure or when the
recipient asked from mail that had left the log. `delete` still finds that entry
by its address, and nothing removes it without the address.

To let a recipient ask, write `{{ tracking_opt_out_url }}` in the text or the
HTML of a message on any stream. Each recipient then gets a copy with their own
link to a page in Swedish and English. Its button lists the address with the
`source` `recipient`, and sends the `tracking_opted_out` event.

```ts
await sendora.trackingOptOuts.add({ address: 'anna@example.com' });
```

## Tokens

The server's own keys, read with any of them that has full access. The
`access` of each is `full` or `send_only`. The account key creates and
revokes them, under `account.servers.tokens`. So does a person, in the
dashboard.

| Call                          | Answers                             |
| ----------------------------- | ----------------------------------- |
| `sendora.tokens.list()`       | `{ tokens }`, revoked ones included |
| `sendora.tokens.get(tokenId)` | One token, without its value        |

`sendora.tokens.create({ name })` and `sendora.tokens.revoke(tokenId)` are
deprecated, and go in the next major version. The API refuses both with
`wrong_token_kind`. A stolen server key can then neither make another key nor
revoke its owner's.

## The server

The key's own server: its name and id, whether it is live or a test
server, every limit a send on it is held to, and the account's sending
domains a From address may use. Each limit counts its `period`, a
`minute`, a `day` or a `month`, and says what that period has used. An
account can have a daily cap beside its monthly cap.

`inboundCap` is the account's monthly cap on received mail, apart from the
limits on sending, with its `limit`, `used` and `resetsAt`. Past it, mail
to the account is refused for now, so senders retry. It is null on a test
server, and for an account whose plan includes no received mail.

| Call                   | Answers                                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `sendora.server.get()` | The server with `mode`, `limits`, each with `used` and `resetsAt`, `inboundCap`, and `sendingDomains` to send from |

```ts
const { mode, limits, sendingDomains } = await sendora.server.get();
const month = limits.find((limit) => limit.period === 'month');
console.log(
  mode,
  month?.used,
  month?.limit,
  sendingDomains.map(({ domain }) => domain),
);
```

## Webhooks

An https URL of yours that Sendora posts events to as they happen, signed
with a secret shown once at creation. A webhook holds up to two live
secrets, so a new one can be rolled in beside the old one: every delivery
is then signed with each, the newest first, and the old secret is deleted
once your receiver has switched.

| Call                                                     | Answers                                          |
| -------------------------------------------------------- | ------------------------------------------------ |
| `sendora.webhooks.create({ url, events?, streamId? })`   | The webhook with its `secret`, once              |
| `sendora.webhooks.list()`                                | `{ webhooks }`                                   |
| `sendora.webhooks.get(webhookId)`                        | One webhook                                      |
| `sendora.webhooks.delete(webhookId)`                     | Nothing; pending deliveries are dropped          |
| `sendora.webhooks.deliveries(webhookId, { status? })`    | `{ deliveries, next }`, newest first             |
| `sendora.webhooks.deliveriesAll(webhookId, { status? })` | Every delivery, for `for await`                  |
| `sendora.webhooks.replay(webhookId, deliveryId)`         | The delivery, queued again                       |
| `sendora.webhooks.createSecret(webhookId)`               | A second secret with its `secret` value, once    |
| `sendora.webhooks.deleteSecret(webhookId, secretId)`     | Nothing; the last live secret is refused         |
| `sendora.webhooks.receive(request, secret)`              | The verified, typed event from a Fetch `Request` |

Events: `delivered`, `bounced`, `deferred`, `spam_complaint` and
`unsubscribed` about a message, with `messageId`, `streamId`, `recipient`,
`occurredAt`, `serverId`, your `tag` and `metadata`, and `details` from the
receiver or Sendora, or for `unsubscribed` the `source` (`link` or `one_click`);
`opened` and `clicked` about a tracked copy, sent only to a webhook that names
them, with the same fields and `details` that say whether a machine did it and,
for `clicked`, give the `link`; `tracking_opted_out` about a recipient who
asked not to be tracked, with the same fields and no `details`; `cap_warning`
and `cap_reached` about usage, with `scope`, `cap`, `used`
and the period; `inbound` about a message received on an inbound stream,
with `inboundMessageId`, `envelopeRecipient`, the sizes, the
`authentication` verdicts and, for a webhook with `inboundContent:
'full'`, the message itself: `from`, `to`, `subject`, `text`, `html`,
`attachments` and the rest. `inbound_cap_warning` and
`inbound_cap_reached` say that received mail nears or reaches the
account's monthly cap, with `cap`, `used` and the period. Every event
carries `id`, the delivery id, and `attempt`.

A failed delivery is retried with growing delays for about a day, then it
is `dead` until you replay it. Deliveries arrive at least once and not
always in order, so key your handling on `event.id`.

### Receiving

Verify the signature before you parse anything, answer 2xx quickly, and do
the work afterwards. With a framework that hands you a Fetch `Request`
(Next.js route handlers, Hono, SvelteKit, Cloudflare Workers):

```ts
import { Sendora } from '@sendora/sdk';

const sendora = new Sendora({ token: process.env.SENDORA_API_TOKEN });

export async function POST(request: Request): Promise<Response> {
  const event = await sendora.webhooks.receive(request, process.env.SENDORA_WEBHOOK_SECRET);
  if (event.event === 'bounced' && event.details.hard) {
    console.log(
      `${event.recipient} is undeliverable: ${event.details.classification ?? 'unknown'}`,
    );
  }
  return new Response(null, { status: 204 });
}
```

With Express or Fastify, keep the raw body (`express.raw({ type: '*/*' })`
or the raw-body plugin) and call the verifier directly:

```ts
import { verifyWebhook } from '@sendora/sdk';

const event = await verifyWebhook({
  secret: process.env.SENDORA_WEBHOOK_SECRET,
  signature: req.headers['sendora-signature'],
  body: req.body,
});
switch (event.event) {
  case 'bounced':
    console.log(event.recipient, event.details.hard);
    break;
  case 'unknown':
    console.log('an event newer than this release:', event.name, event.data);
    break;
}
```

An event this release does not know, one newer than it, comes as an
`UnknownEvent` rather than an error, so your endpoint does not fail it
until it is dead. Its `event` is `unknown`, `name` holds the event's name
and `data` the payload as it came. Upgrade to read it as its type. A
signed body that is no event at all throws `unexpected_response`.

The signature is `Sendora-Signature: t=<unix seconds>,v1=<hex>[,v1=<hex>]`,
one `v1` per live secret of the webhook, each an HMAC-SHA256 with that
secret over `<t>.<raw body>`, compared in constant time through WebCrypto;
the one your secret produces is enough. To roll a secret, create the new
one with `webhooks.createSecret`, move your receiver to it while both
sign every delivery, then delete the old one. A signature older than five minutes is refused
(`stale_signature`; `toleranceSeconds` changes the limit), a wrong one
throws `invalid_signature`.

## The account: servers, keys, domains and erasures

An account key (`ak_…`) manages the account and never sends. An
administrator creates one in the dashboard under Account › Account keys;
the account holds up to two live ones. `SendoraAccount` takes the same
options as `Sendora`.

```ts
import { Sendora, SendoraAccount } from '@sendora/sdk';

const account = new SendoraAccount({ token: process.env.SENDORA_ACCOUNT_TOKEN });

const server = await account.servers.create({ name: 'Fakturering' });
const sendora = new Sendora({ token: server.token.token });
```

A server is created with its default transactional stream and its first
key, whose value is in the answer this once. A server holds up to ten
live keys, so each system can have its own, and never falls below one.
Rotation is create the new key, switch to it, revoke the old one.

### A server locked to its domains

A server sends from every verified domain of the account. If you send for
several customers, lock each customer's server to that customer's domains.
A key that leaks from one customer's site then cannot send as another.

```ts
await account.servers.update(serverId, {
  sendsFrom: 'chosen_domains',
  chosenDomains: ['example.se'],
});
```

`chosenDomains` takes 1 to 100 of the account's sending domains, verified
or not, and replaces the ones the server had. `servers.create` takes both
fields too, so a server can be locked from its first key.
`{ sendsFrom: 'all_domains' }` opens it again. An administrator can do the
same in the dashboard. Every server in an answer has both fields.

A domain that is removed from the account leaves every lock. A locked
server that has none left sends nothing until you choose another or open
it.

### Test servers

A server created with `mode: 'test'` goes through everything a live one
does, validation, the suppression list, the log and the webhooks, but
nothing it accepts is delivered. Its keys start `sk_test_`. Addresses at
`simulator.sendora.se` (`hardbounce@`, `softbounce@`, `deferred@`,
`complaint@`, with any `+label`) produce those outcomes; any other
address is marked delivered. Where the message's tracking is on,
`opened@` is also opened 5 seconds after its delivery, and `clicked@`
then clicked on its first tracked link 5 seconds later. A server's mode
is fixed when it is created, so going live means a new server and a new
key.

```ts
import { isTestKey, Sendora, SendoraAccount } from '@sendora/sdk';

const account = new SendoraAccount({ token: process.env.SENDORA_ACCOUNT_TOKEN });
const ci = await account.servers.create({ name: 'CI', mode: 'test' });

const token = process.env.SENDORA_API_TOKEN ?? '';
if (process.env.NODE_ENV === 'production' && isTestKey(token)) {
  throw new Error('SENDORA_API_TOKEN is a test key; nothing would be delivered');
}
const sendora = new Sendora({ token });
```

Test mail is free and counts against its own monthly cap and per-minute
limit, shared by the account's test servers. A test server has no
inbound stream (`stream_kind_not_allowed`), and an update that names a
mode is `mode_immutable`.

| Call                                                                            | Answers                                                                                |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `account.servers.create({ name, mode, sendsFrom, chosenDomains, tokenAccess })` | The server with its first key as `token`, once; a taken name is `server_exists`        |
| `account.servers.list()`                                                        | `{ servers }`, oldest first                                                            |
| `account.servers.get(serverId)`                                                 | One server                                                                             |
| `account.servers.update(serverId, { name, sendsFrom, chosenDomains })`          | The server after the change; if one part is refused, nothing changes                   |
| `account.servers.delete(serverId)`                                              | Nothing; `server_in_flight` while its messages are still being delivered               |
| `account.servers.tokens.create(serverId, { name, access })`                     | The key with its `token` value, once; an eleventh live key is `token_limit` with `max` |
| `account.servers.tokens.list(serverId)`                                         | `{ tokens }`, revoked ones included                                                    |
| `account.servers.tokens.get(serverId, tokenId)`                                 | One key, without its value                                                             |
| `account.servers.tokens.revoke(serverId, tokenId)`                              | Nothing; the last live key is refused (`last_token`)                                   |

A key made here has full access, unless `access` is `send_only`. The same
goes for a new server's first key and `tokenAccess`. A key's access never
changes.

Give a system that only sends, over the API or SMTP, a send-only key. A
send-only key cannot read your log, your received email or your suppression
lists, and it cannot change a setting. Whoever gets hold of it can still send
as you until you revoke it.

```ts
const { token } = await account.servers.tokens.create(serverId, {
  name: 'Fakturasystemet',
  access: 'send_only',
});
```

Sending domains belong to the account. Every server sends from them, unless
it is locked to some of them. A domain sends once both DNS records are
seen. A lookup that fails at the resolver (`dns_error`) changes nothing,
and a verified domain whose record goes missing keeps sending for 24 hours
while the account's administrators are told, with `failingSince` saying
when that began.

| Call                                               | Answers                                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------------------- |
| `account.domains.create({ domain, requireTls })`   | The domain with `returnPath` (CNAME) and `dkim` (TXT) to add                 |
| `account.domains.list()`                           | `{ domains }`                                                                |
| `account.domains.get(domainId)`                    | One domain with the state of its records                                     |
| `account.domains.update(domainId, { requireTls })` | The domain after the change                                                  |
| `account.domains.verify(domainId)`                 | The domain plus `check` per record: `ok`, `missing`, `mismatch`, `dns_error` |
| `account.domains.delete(domainId)`                 | Nothing; mail from it is refused from then on                                |

```ts
const domain = await account.domains.create({ domain: 'example.se' });
console.log(`${domain.returnPath.type} ${domain.returnPath.host} -> ${domain.returnPath.value}`);
console.log(`${domain.dkim.type} ${domain.dkim.host} -> ${domain.dkim.value}`);
```

Sendora sends an email over TLS if the receiving mail server offers it, and
unencrypted if it does not. Set `requireTls` on a domain, and its email goes
over TLS or not at all:

```ts
await account.domains.update(domainId, { requireTls: true });
```

The change holds for every email accepted from then on, whichever server,
key or stream sends it. An email that the receiving server cannot take over
TLS bounces after about two hours, with the code `550` and the status
`5.7.10`. The bounce suppresses no address. TLS protects an email on its way
to that server, not in the recipient's mailbox.

A tracking domain is the host that tracked links and the open pixel use: a
subdomain of a verified sending domain, with one CNAME record to add. CAA
records above it must let Let's Encrypt issue its certificate. A host whose
records are not right within 7 days goes.

| Call                                               | Answers                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------- |
| `account.trackingDomains.create({ host })`         | The tracking domain with `cname` to add                               |
| `account.trackingDomains.list()`                   | `{ trackingDomains }`                                                 |
| `account.trackingDomains.get(trackingDomainId)`    | One tracking domain with what the last check found                    |
| `account.trackingDomains.verify(trackingDomainId)` | The tracking domain as it stands: `state`, `cname.check`, `caa.check` |
| `account.trackingDomains.delete(trackingDomainId)` | Nothing; new mail stops using it at once                              |

```ts
const tracking = await account.trackingDomains.create({ host: 'links.example.se' });
console.log(`${tracking.cname.type} ${tracking.cname.host} -> ${tracking.cname.value}`);
```

An erasure removes one person's data from every server of the account,
as a request under the right to erasure asks. The content of every
message to or from the address, sent and received, is deleted, and the
address becomes a pseudonym in the message log. The erasure answers
`pending`, and Sendora carries it out within a minute. Erasing an address
again changes nothing more, and later mail to or from it is sent and
received as before.

| Call                                   | Answers                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------- |
| `account.erasures.create({ address })` | The erasure, `pending`                                                                    |
| `account.erasures.get(erasureId)`      | The erasure; once `done`, its `pseudonym`, `messages` and `receivedMessages`, for 30 days |

```ts
const erasure = await account.erasures.create({ address: 'anna@example.com' });
const { status } = await account.erasures.get(erasure.erasureId);
```

A key of the wrong kind answers `wrong_token_kind`: a server key on the
account's routes, or an account key on a server's.

## Errors

Every failed call throws `SendoraError`. A path id that is empty, `.` or
`..` throws `TypeError` instead, before any request, since the URL would
reach another route.

Narrow on `code`:

```ts
import { SendoraError } from '@sendora/sdk';

try {
  await sendora.email.send(message);
} catch (error) {
  if (error instanceof SendoraError) {
    switch (error.code) {
      case 'recipient_suppressed':
        // error.suppressed lists the addresses and why
        break;
      case 'rate_limited':
        // error.retryAfter seconds; error.scope and error.limit say whose limit
        break;
      case 'invalid_request':
        // error.issues, one { path, message } per field
        break;
    }
  }
  throw error;
}
```

| Code                              | Status | Meaning                                                                                               |
| --------------------------------- | ------ | ----------------------------------------------------------------------------------------------------- |
| `invalid_request`                 | 400    | A field is wrong; `issues` says which.                                                                |
| `idempotency_key_required`        | 400    | A batch was sent without a key.                                                                       |
| `unauthorized`                    | 401    | The key is missing, malformed or revoked.                                                             |
| `wrong_token_kind`                | 403    | A server key where an account key is needed, or the reverse; `message` names the kind.                |
| `send_only_key`                   | 403    | The server key can only send, and the call needs one with full access.                                |
| `payment_required`                | 402    | An invoice is unpaid, payment is paused, or the account's plan does not include broadcasts.           |
| `account_paused`                  | 403    | Sendora has paused the account.                                                                       |
| `account_not_active`              | 403    | The account is not approved to send, or not active for an inbound stream.                             |
| `tracking_unavailable`            | 403    | A message asked for tracking, and tracking is not open to the account.                                |
| `tracking_not_confirmed`          | 409    | A message asked for tracking before an administrator first switched it on in the dashboard.           |
| `spam_complaint_locked`           | 403    | Only support can lift a spam-complaint suppression.                                                   |
| `unsubscribe_locked`              | 403    | Only support can lift a recipient's own unsubscribe.                                                  |
| `not_found`                       | 404    | No such id on this server, or no such suppressed or not-tracked address.                              |
| `domain_exists`                   | 409    | The account already has the domain; `existingId` names it.                                            |
| `unverified_domain_limit`         | 409    | The account has as many unverified domains as it may; `max` says how many.                            |
| `domain_reserved`                 | 400    | The name is Sendora's own; no account can receive on it.                                              |
| `tracking_domain_exists`          | 409    | The account already has the host, or one on that sending domain; `existingId` names it.               |
| `tracking_domain_limit`           | 409    | The account has as many tracking domains as it may.                                                   |
| `tracking_host_is_sending_domain` | 422    | The host is a sending domain itself; choose a subdomain.                                              |
| `tracking_host_not_verified`      | 422    | The host is not under a verified sending domain of the account.                                       |
| `tracking_host_taken`             | 409    | Another account holds the host.                                                                       |
| `inbound_domain_exists`           | 409    | The stream already has a domain (`existingId` names it), or another account holds the name verified.  |
| `webhook_exists`                  | 409    | The server already has a webhook for that URL; `existingId` names it.                                 |
| `webhook_limit`                   | 409    | The server has as many webhooks as it may; `max` says how many.                                       |
| `stream_exists`                   | 409    | The server already has a stream with that name; `existingId` names it.                                |
| `inbound_stream_exists`           | 409    | The server already has a live inbound stream; `existingId` names it.                                  |
| `default_stream`                  | 409    | The default stream cannot be archived.                                                                |
| `last_token`                      | 409    | The only live key cannot be revoked.                                                                  |
| `last_secret`                     | 409    | The only live secret of a webhook cannot be deleted.                                                  |
| `secret_limit`                    | 409    | The webhook already holds two live secrets; `max` says how many.                                      |
| `token_limit`                     | 409    | The server already holds ten live keys; `max` says how many.                                          |
| `server_exists`                   | 409    | The account already has a server with that name.                                                      |
| `server_limit`                    | 409    | The account has as many servers as it may; `max` says how many.                                       |
| `server_reserved`                 | 409    | The server sends Sendora's own mail and cannot be renamed, locked to domains or removed.              |
| `server_in_flight`                | 409    | Messages of the server are still being delivered; delete it later.                                    |
| `request_too_large`               | 413    | The body exceeds 10 MB, or 64 MB for a broadcast.                                                     |
| `domain_not_found`                | 422    | A name in `chosenDomains` is no sending domain of the account; `message` names it.                    |
| `from_domain_not_allowed`         | 422    | The server is locked to chosen domains, and the From domain is not one of them.                       |
| `from_domain_not_verified`        | 422    | The From domain is not a verified sending domain.                                                     |
| `stream_not_found`                | 422    | `streamId` names no stream of this server.                                                            |
| `stream_archived`                 | 422    | The stream is archived and takes no new messages.                                                     |
| `stream_paused`                   | 422    | Sendora paused the stream after complaints; support resumes it.                                       |
| `stream_not_sendable`             | 422    | An inbound stream receives mail; it takes no messages and has no list.                                |
| `stream_not_broadcast`            | 422    | A broadcast goes on a broadcast stream; this one is transactional.                                    |
| `substitution_missing`            | 422    | The content names a `{{ key }}` a message does not give; `index` and `keys` say which.                |
| `broadcast_not_open`              | 409    | The broadcast is completed or cancelled; nothing is left to cancel.                                   |
| `unsubscribe_placeholder_missing` | 422    | A broadcast message lacks `{{ unsubscribe_url }}` in a part.                                          |
| `list_unsubscribe_reserved`       | 422    | Sendora writes List-Unsubscribe on broadcast streams; leave it out.                                   |
| `recipient_suppressed`            | 422    | Recipients on the suppression list; `suppressed` lists them.                                          |
| `test_address_on_live_server`     | 422    | Addresses at simulator.sendora.se are for test servers; `addresses` lists them.                       |
| `stream_kind_not_allowed`         | 422    | A test server has no inbound stream; receive on a live server.                                        |
| `mode_immutable`                  | 400    | A server's mode is fixed at creation; create a new server for the other mode.                         |
| `idempotency_key_mismatch`        | 422    | The key was used before with a different body.                                                        |
| `content_expired`                 | 410    | The received message's content window has passed; the message itself stays.                           |
| `content_unreadable`              | 409    | The received message's stored content cannot be opened; Sendora has been told.                        |
| `rate_limited`                    | 429    | Per-minute limit; `retryAfter`, `scope`, `limit`. From the edge, too many requests at once.           |
| `daily_cap_reached`               | 429    | The account's daily cap is used up; `scope`, `cap`, `used`, `resetsAt`.                               |
| `monthly_cap_reached`             | 429    | The monthly cap is used up; `scope`, `cap`, `used`, `resetsAt`.                                       |
| `sending_disabled`                | 503    | Sending is paused for everyone; `retryAfter`.                                                         |
| `connection_failed`               | none   | The request never reached the API; `cause` holds the failure.                                         |
| `timeout`                         | none   | No answer within `timeoutMs`.                                                                         |
| `unexpected_response`             | any    | An answer without a JSON error body, such as from a proxy, or a signed webhook body that is no event. |
| `invalid_signature`               | none   | A webhook's signature is missing, malformed or wrong.                                                 |
| `stale_signature`                 | none   | A webhook's signature is older than the tolerance.                                                    |

Three more codes, `not_for_connections`, `read_only_connection` and
`test_server_only`, reach only an app connected through Sendora's MCP
server, each with the status 403. A key never meets them.

`error.retryable` is true when waiting and calling again could succeed.
Neither the key nor a request body is ever part of an error.

## Retries

Lost connections, timeouts, `rate_limited` (the edge's own included),
`sending_disabled` and server errors are retried with jittered backoff,
twice by default, honouring `retryAfter` when it fits within five seconds
of waiting in all. A longer `retryAfter` is thrown at once for you to
schedule. A request that creates something (`streams.create`,
`webhooks.create`, `webhooks.createSecret`,
`webhooks.replay`, `inboundDomains.create`, `servers.create`,
`servers.tokens.create`, `domains.create`, `trackingDomains.create`) is repeated
only after a `rate_limited` or `sending_disabled` answer, never after a
lost connection or a server error, so nothing is created twice. Nothing
else is retried.

## Docs

Guides and the HTTP reference: [sendora.se/docs](https://sendora.se/docs).
