# vamp_resend

A Blood 0.0.24 adapter for [Resend email submission](https://resend.com/docs/api-reference/emails/send-email) and [signed webhook requests](https://resend.com/docs/webhooks/verify-webhooks-requests). The default Vampiric mail preview and recorder remain offline. This package makes no requests at startup.

**For evaluation only.** Blood 0.0.24's `blood guide packages` describes its TLS and cryptography as unaudited pre-alpha software and advises against production use. These tests use fictional addresses, a stub HTTP client and a published signature fixture. Live account delivery and inbound routing are untested.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Provide sender details and credentials in your mailer. Installation sends no messages.

Run from a generated Vampiric app with Blood 0.0.24.

```sh
blood pkg add github:VampiricHQ/vamp_resend@v0.0.1 --caps Clock,Fs,Net,Process,Random,Scheduler
vamp check
vamp test
```

## Vendor a local copy

For a vendored alternative, copy `package.blood`, `send.blood` and `webhook.blood` from this directory into `vendor/vamp_resend/` in the app. Add `"vendor/vamp_resend"` to the app's `workspace.blood` members. Keep the generated app's existing HTTP grants. Run from the app root.

```sh
blood pkg add ./vendor/vamp_resend --caps Clock,Fs,Net,Process,Random,Scheduler
blood check
blood test
```

To test the extension independently, run `blood check`, `blood lint` and `blood test` from this directory.

## Connect a mailer

Use the app's namespace. In a worker, reload current consent, visibility, recipient and sender account before each attempt. Pass the credential for that account explicitly. Supply a plain `http.Client` without redirect, automatic retry or request logging layers. Use `http.Client.Stub(http.ClientStubConfig.empty())` in tests. Blood also provides `http.Client.Host` at a program root.

```blood
namespace weekly

pub fn deliver_weekly(api_key: str, delivery_id: str, current: vamp_web.MailTarget, letter: vamp_web.MailEnvelope)
    -> Option<str> needs { http.Client } fails { vamp_resend.SendError } {
    if !current.consent || !current.visible || current.address != letter.recipient { return .None }
    vamp_web.validate_mail(letter) ?? fail vamp_resend.SendError.InvalidMessage
    let id = vamp_resend.send_email(api_key, delivery_id, .{
        sender: letter.sender.clone(), recipient: letter.recipient.clone(), subject: letter.subject.clone(),
        text: letter.text.clone(), html: letter.html.clone()
    })?
    .Some(id)
}
```

A suppressed delivery returns `.None`. Record the returned provider ID on success. Use one stable delivery ID per message. The [Resend idempotency window](https://resend.com/docs/dashboard/emails/idempotency-keys) lasts 24 hours. Preserve the same account, key and payload across attempts. Reconcile an unresolved attempt before changing any of them or resending after expiry.

The adapter accepts one ASCII mailbox per address, an optional `reply_to`, a single-line subject up to 200 bytes, both rendered bodies up to 64 KiB each, and a visible ASCII key up to 256 bytes. Requests use a fixed HTTPS endpoint, a 5-second connect limit, 10-second header and idle limits, a 25-second total limit and a 64 KiB response cap.

| Result | Worker action |
| --- | --- |
| `InvalidCredentials`, `InvalidKey`, `InvalidMessage` | Correct the local input. No request was made. |
| `Retry` | Schedule a bounded retry, respecting the optional delay in seconds. This includes concurrent requests for the same delivery. |
| `Quota`, `Conflict`, `Rejected` | Park for review. See [provider errors](https://resend.com/docs/api-reference/errors). |
| `Transport`, `InvalidResponse` | Treat acceptance as unknown. Keep the account and payload fixed for recovery. |

## Check inbound events

Call `vamp_resend.verify_webhook(secret, headers, raw_body, now_secs)` before parsing the exact request bytes. Construct `vamp_resend.WebhookHeaders` from one value each of `svix-id`, `svix-timestamp` and `svix-signature`, mapped to `id`, `timestamp` and `signature`. Reject duplicated or missing headers at the HTTP boundary. Supply trusted Unix time in seconds and the endpoint's `whsec_` signing secret.

Verification checks the [Svix v1 signature](https://docs.svix.com/receiving/verifying-payloads/how-manual), a five-minute clock window in both directions and a 1 MiB body limit. After verification, decode and validate the event and atomically deduplicate by account and header ID before enqueueing work. Redelivery during the clock window can still have a valid signature.

Domain administration, attachments, marketing headers, inbound message retrieval, key rotation policy, durable delivery records and webhook processing belong to separate work.
