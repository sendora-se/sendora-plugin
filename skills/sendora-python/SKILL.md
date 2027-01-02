---
name: sendora-python
description: Send email through Sendora with the sendora Python package, read the message log, manage streams, suppressions, keys, webhooks, servers and sending domains, and receive signed webhooks. Use when a task mentions Sendora or the sendora package.
---

# Sendora

`sendora` is the Python client for the Sendora API. It runs on Python 3.11
or newer with two dependencies, httpx2 and truststore, and is typed
throughout.
The README beside this skill is the complete reference: every call,
every error code and every event is in it.

## Rules

- Two kinds of key, two clients. A server key (`sk_…`) drives
  `Sendora()`: `email`, `broadcasts`, `messages`, `inbound`,
  `inbound_domains`, `server`, `streams`, `suppressions`,
  `tracking_opt_outs`, `tokens`,
  `webhooks`, all inside one server. An account key (`ak_…`)
  drives `SendoraAccount()`: `servers`, `servers.tokens`, `domains`,
  `tracking_domains` and `erasures`, and it never sends. A key of the wrong kind raises `wrong_token_kind`.
  `AsyncSendora` and `AsyncSendoraAccount` are the same clients for
  asyncio; use them in async code and never call the regular ones there.
- A server key has full access to its server, or can only send. A send-only
  key calls `email.send`, `email.send_batch`, `broadcasts.send` and
  `server.get`, and every other call raises `send_only_key`. Give a system
  that only sends such a key: `access="send_only"` in
  `account.servers.tokens.create`, or `token_access="send_only"` in
  `account.servers.create`. Both default to `full`. A key made in the
  dashboard can only send, unless the person chose Full access.
- Every key is a secret. Leave `token` out and the clients read
  `SENDORA_API_TOKEN` and `SENDORA_ACCOUNT_TOKEN` from the environment;
  never hard-code a key or send it to a browser. A client without a key
  raises `ValueError`, so construct one per process at startup and share
  it.
- A server is created with its first key:
  `account.servers.create(name=...)` answers `token.token` once, and
  `Sendora(token)` sends with it. A server holds at most ten live keys,
  so each system can have its own, and the account two. Rotate by creating
  the new key, switching to it, then revoking the old one; the last live
  key can never be revoked. The account key creates and revokes a
  server's keys (`account.servers.tokens`). A server key only reads them
  (`sendora.tokens.list()` and `.get()`); its `tokens.create` and
  `tokens.revoke` are deprecated and refused (`wrong_token_kind`).
- A server sends from every verified domain of the account until it is
  locked. If the account sends for several customers, lock each customer's
  server to that customer's domains, so that a leaked key cannot send as
  another customer: pass `sends_from="chosen_domains"` and
  `chosen_domains=[...]` to `account.servers.create` or to
  `account.servers.update(server_id, ...)`. `sends_from="all_domains"`
  opens it again. A name the account does not have is `domain_not_found`.
- For tests and CI, use a test server:
  `account.servers.create(name=..., mode="test")`. It accepts, logs and
  fires webhooks like a live one but delivers nothing; its keys start
  `sk_test_`, and `is_test_key(token)` tells them apart at startup.
  Addresses at `simulator.sendora.se` (`hardbounce@`, `softbounce@`,
  `deferred@`, `complaint@`) produce those outcomes on a test server and
  are refused on a live one (`test_address_on_live_server`). Where the
  message's tracking is on, `opened@` adds an open and `clicked@` an open
  and a click. A server's mode never changes. For unit tests, pass
  `http_client=` an `httpx2.Client` over an `httpx2.MockTransport`, or
  point `base_url=` at a stub server.
- Arguments are keyword arguments with snake_case names; ids of a path
  come first and positionally. `from` is `from_`. Do not build request
  bodies by hand or call httpx2 yourself.
- Do not add idempotency keys or retry loops of your own. The SDK gives
  every send a key and repeats a call only when repeating is safe. Pass
  `idempotency_key=` only when a retry may come from another process.
- Every failed call raises a `SendoraError`. Catch its subclass or narrow
  on `error.code`, and let anything else propagate. Never swallow it.
- Answers are frozen dataclasses. A field that holds one of a set of
  values, such as a recipient's `status`, may hold a value newer than the
  release, so a `match` over it keeps a `case _:`; never `assert_never`.
- A batch never raises for one bad message: check each of
  `send_batch(...).results` with `isinstance(result, RefusedBatchItem)`.
- Delivery is asynchronous. `email.send` answers `accepted`; whether the
  receiver took the message is in `messages.get(message_id).recipients`
  and in the `delivered`, `bounced`, `deferred` and `spam_complaint`
  webhook events.
- Verify a webhook before parsing it with `verify_webhook`, given the raw
  body exactly as it arrived, `signature=` the `Sendora-Signature` header
  and `secret=` the webhook's secret. Tell the events apart with `isinstance` or
  a class pattern (`case BouncedEvent(details=details):`), never by
  comparing `event.event`, and handle `UnknownEvent`, an event newer than
  the release. Answer 2xx quickly and do the work afterwards. Deliveries
  arrive at least once, so key handling on `event.id`.
- `tracking_opt_outs` is the server's list of addresses that are never
  tracked. Remove an entry whose `source` is `recipient` only after new
  consent. An erased entry has `address=None`, and only its address removes it.
- A message leaves out each recipient on its stream's suppression list, and
  goes to the others. Nothing else tells the app, so read `suppressed` on the
  answer, and log the `message_id` and the count, never the addresses. If every
  recipient is on the list, the send raises `recipient_suppressed`. So give a
  message that one person must get, such as an invoice, no other recipient.
  Lift a hard bounce with `suppressions.delete(address=...)`; a spam complaint
  or an unsubscribe cannot be lifted by the customer. Pass `stream_id=` when
  the send went on a stream other than the default.
- `from_` must be on a verified sending domain of the account;
  `account.domains.create(domain=...)` answers the two DNS records to
  add, and `account.domains.verify` checks them now. A server key cannot
  manage domains, but `server.get()` names those a From may use
  (`sending_domains`). On a server locked to chosen domains, any other
  domain fails with `from_domain_not_allowed`. A test server may also
  send from any address at `simulator.sendora.se`. A verified domain
  whose record goes missing keeps sending for 24 hours
  (`failing_since`); a `dns_error` changes nothing.
- An email goes unencrypted if the receiving mail server offers no TLS. If
  the user wants a domain's email encrypted or not sent, pass
  `require_tls=True` to `account.domains.create` or
  `account.domains.update(domain_id, ...)`. An email that the receiving
  server cannot take over TLS then bounces with `5.7.10`, and its address
  is not suppressed. Never set it without asking the user.
- To rotate a domain's DKIM key, call
  `account.domains.create_new_dkim_key(domain_id)` and add the TXT record in
  `new_dkim`. Add it beside the old record, never in its place: the old key
  signs until Sendora finds the new record. Remove an old record in
  `old_dkim` only after its `keep_until`.
  `account.domains.delete_new_dkim_key(domain_id)` drops a new key whose
  record never comes.
- A person who asks to be forgotten is erased with the account key:
  `account.erasures.create(address=...)` answers a pending erasure, and
  `account.erasures.get(erasure_id)` shows it `done` within a minute. It
  deletes their messages' content and puts a pseudonym in the log on every
  server; it blocks nothing. `address_is_sender` means that the account
  itself sends from the address. Never pass `allow_sender=True` without
  asking the user, since everything sent from it then loses its content for
  good.
- A message goes on the server's default transactional stream unless it
  names another with `stream_id=`; `streams.create` adds one. Never make a
  stream per message or per customer; a stream is a kind of mail.
- Mail to many goes as one broadcast: `broadcasts.send` on a broadcast
  stream, the content once and `messages=` with one entry per
  recipient, at most 50,000 entries; follow it with
  `broadcasts.get(broadcast_id)` and stop it with `broadcasts.cancel`.
  Personalise with `{{ key }}` in the content and `substitutions` on each
  entry. Never loop over `email.send` for a list.
- A message on a broadcast stream must carry `{{ unsubscribe_url }}` in
  its text and its HTML; Sendora puts each recipient's own link there and
  writes the List-Unsubscribe headers itself. An `unsubscribed` event
  tells your system to stop; the address is then on that stream's list.

## The shape of a call

```python
from sendora import Sendora, SendoraError

sendora = Sendora()

try:
    accepted = sendora.email.send(
        from_={"email": "no-reply@example.se", "name": "Example AB"},
        to=["anna@example.com"],
        bcc=["arkiv@example.se"],
        subject="Tack för din beställning",
        text="Hej Anna, vi har tagit emot din beställning.",
        tag="order",
    )
except SendoraError as error:
    if error.code == "recipient_suppressed":
        print("nobody is left to send to")
    raise
if accepted.suppressed:
    print(f"{accepted.message_id} left out {len(accepted.suppressed)} suppressed")
```

## Where to read more

- The README beside this skill: every method, every error code, retries,
  webhooks and events, testing, logging and tracing.
- The guides and the HTTP reference at https://sendora.se/docs.
