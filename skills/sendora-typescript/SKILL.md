---
name: sendora-typescript
description: Send email through Sendora with @sendora/sdk, read the message log, manage streams, suppressions, keys, webhooks, servers and sending domains, and receive signed webhooks. Use when a task mentions Sendora or @sendora/sdk.
---

# Sendora

`@sendora/sdk` is the official TypeScript client for the Sendora API. It
has zero dependencies, runs on Node 20.19 or newer and on any runtime with
`fetch` and WebCrypto, and is ESM only.
The README beside this skill is the complete reference: every call,
every error code and every event is in it.

## Rules

- Two kinds of key, two clients. A server key (`sk_…`) drives
  `new Sendora({ token })`: `email`, `broadcasts`, `messages`, `inbound`,
  `inboundDomains`, `server`, `streams`, `suppressions`, `trackingOptOuts`, `tokens`,
  `webhooks`, all inside one server. An account key (`ak_…`) drives `new SendoraAccount({ token })`:
  `servers`, `servers.tokens`, `domains`, `trackingDomains` and `erasures`, and it never sends. A key of
  the wrong kind throws `wrong_token_kind`.
- A server key has full access to its server, or can only send. A send-only
  key calls `email.send`, `email.sendBatch`, `broadcasts.send` and
  `server.get`, and every other call throws `send_only_key`. Give a system
  that only sends such a key: `access: 'send_only'` in
  `account.servers.tokens.create`, or `tokenAccess: 'send_only'` in
  `account.servers.create`. Both default to `full`. A key made in the
  dashboard can only send, unless the person chose Full access.
- Every key is a secret. Read it from the environment on the server and
  never send it to a browser. Either client throws when its key is
  missing, so construct it at startup.
- A server is created with its first key: `account.servers.create({ name })`
  answers `token.token` once, and `new Sendora({ token })` sends with it. A
  server holds at most ten live keys, so each system can have its own, and
  the account two. Rotate by creating the new key, switching to it, then
  revoking the old one; the last live key can never be revoked. The
  account key creates and revokes a server's keys
  (`account.servers.tokens`). A server key only reads them
  (`sendora.tokens.list()` and `.get()`); its `tokens.create` and
  `tokens.revoke` are deprecated and refused (`wrong_token_kind`).
- A server sends from every verified domain of the account until it is
  locked. If the account sends for several customers, lock each customer's
  server to that customer's domains, so that a leaked key cannot send as
  another customer:
  `account.servers.create({ name, sendsFrom: 'chosen_domains',
chosenDomains })`, or the same two fields in
  `account.servers.update(serverId, …)`. `{ sendsFrom: 'all_domains' }`
  opens it again. A name the account does not have is `domain_not_found`.
- For tests and CI, use a test server: `account.servers.create({ name,
mode: 'test' })`. It accepts, logs and fires webhooks like a live one
  but delivers nothing; its keys start `sk_test_`, and `isTestKey(token)`
  tells them apart at startup. Addresses at `simulator.sendora.se`
  (`hardbounce@`, `softbounce@`, `deferred@`, `complaint@`) produce those
  outcomes on a test server and are refused on a live one
  (`test_address_on_live_server`). Where the message's tracking is on,
  `opened@` adds an open and `clicked@` an open and a click. A server's
  mode never changes. For unit tests, give the client a `fetch` of your
  own, or point `baseUrl` at a stub server.
- Every method takes what the route takes and answers what the route
  answers. Do not build request bodies by hand or call `fetch` yourself.
- Do not add idempotency keys or retry loops of your own. The SDK gives
  every send a key and repeats a call only when repeating is safe. Pass
  `idempotencyKey` only when a retry may come from another process.
- Every failed call throws `SendoraError`. Catch it, narrow on
  `error.code`, and let anything else propagate. Never swallow it.
- A batch never throws for one bad message: read `results[i].status`.
- Delivery is asynchronous. `email.send` answers `accepted`; whether the
  receiver took the message is in `messages.get(messageId).recipients`
  and in the `delivered`, `bounced`, `deferred` and `spam_complaint`
  webhook events.
- Verify a webhook before parsing it. With a Fetch `Request`, call
  `sendora.webhooks.receive(request, secret)`; with Express or Fastify,
  call `verifyWebhook` with the secret, the header and the raw body.
  Narrow on `event.event`, and handle `unknown`, an event newer than the
  release, whose payload is in `event.data`. Answer 2xx quickly and do the
  work afterwards. Deliveries arrive at least once, so key handling on
  `event.id`.
- A message leaves out each recipient on its stream's suppression list, and
  goes to the others. Nothing else tells the app, so read `suppressed` in the
  answer, and log the `messageId` and the count, never the addresses. If every
  recipient is on the list, the send throws `recipient_suppressed`. So give a
  message that one person must get, such as an invoice, no other recipient.
  Lift a hard bounce with `suppressions.delete({ address })`; a spam complaint
  or an unsubscribe cannot be lifted by the customer. Pass `streamId` when the
  send went on a stream other than the default.
- `trackingOptOuts` is the server's list of addresses that are never
  tracked. Remove an entry whose `source` is `recipient` only after new
  consent. An erased entry has `address: null`, and only its address removes it.
- `from` must be on a verified sending domain of the account;
  `account.domains.create` answers the two DNS records to add, and
  `account.domains.verify` checks them now. A server key cannot manage
  domains, but `server.get()` names those a From may use
  (`sendingDomains`). On a server locked to chosen domains, any other
  domain fails with `from_domain_not_allowed`. A test server may also
  send from any address at `simulator.sendora.se`. A verified domain
  whose record goes missing keeps sending for 24 hours (`failingSince`);
  a `dns_error` changes nothing.
- An email goes unencrypted if the receiving mail server offers no TLS. If
  the user wants a domain's email encrypted or not sent, set
  `requireTls: true` in `account.domains.create` or
  `account.domains.update(domainId, …)`. An email that the receiving server
  cannot take over TLS then bounces with `5.7.10`, and its address is not
  suppressed. Never set it without asking the user.
- To rotate a domain's DKIM key, call
  `account.domains.createNewDkimKey(domainId)` and add the TXT record in
  `newDkim`. Add it beside the old record, never in its place: the old key
  signs until Sendora finds the new record. Remove an old record in `oldDkim`
  only after its `keepUntil`. `account.domains.deleteNewDkimKey(domainId)`
  drops a new key whose record never comes.
- A person who asks to be forgotten is erased with the account key:
  `account.erasures.create({ address })` answers a pending erasure, and
  `account.erasures.get(erasureId)` shows it `done` within a minute. It
  deletes their messages' content and puts a pseudonym in the log on every
  server; it blocks nothing. `address_is_sender` means that the account
  itself sends from the address. Never pass `allowSender: true` without
  asking the user, since everything sent from it then loses its content for
  good.
- A message goes on the server's default transactional stream unless it
  names another with `streamId`; `streams.create` adds one. Never make a
  stream per message or per customer; a stream is a kind of mail.
- Mail to many goes as one broadcast: `broadcasts.send({ streamId, from,
subject, text, messages })` with one entry per recipient, on a
  broadcast stream, at most 50,000 entries; follow it with
  `broadcasts.get(broadcastId)` and stop it with `broadcasts.cancel`.
  Personalise with `{{ key }}` in the content and `substitutions` on each
  entry. Never loop over `email.send` for a list.
- A message on a broadcast stream must carry `{{ unsubscribe_url }}` in
  its text and its HTML; Sendora puts each recipient's own link there and
  writes the List-Unsubscribe headers itself. An `unsubscribed` event
  tells your system to stop; the address is then on that stream's list.

## The shape of a call

```ts
import { Sendora, SendoraError } from '@sendora/sdk';

const sendora = new Sendora({ token: process.env.SENDORA_API_TOKEN });

try {
  const { messageId, suppressed } = await sendora.email.send({
    from: { email: 'no-reply@example.se', name: 'Example AB' },
    to: ['anna@example.com'],
    bcc: ['arkiv@example.se'],
    subject: 'Tack för din beställning',
    text: 'Hej Anna, vi har tagit emot din beställning.',
    tag: 'order',
  });
  if (suppressed.length > 0) {
    console.warn(`${messageId} left out ${suppressed.length} suppressed`);
  }
} catch (error) {
  if (error instanceof SendoraError && error.code === 'recipient_suppressed') {
    // nobody is left to send to; error.suppressed lists the addresses and why
  }
  throw error;
}
```

## Where to read more

- The README beside this skill: every method, every error code, retries,
  webhooks and events.
- The guides and the HTTP reference at https://sendora.se/docs.
