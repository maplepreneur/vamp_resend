Vampiric Resend submits a text and HTML email to one recipient. For a booking confirmation, the action can save the reservation and queue a delivery. A worker then sends the confirmation and records the provider’s message ID.

## Test a booking confirmation

There is no local setup prompt. The starter leaves sender configuration and credentials to your app. You can test the message layout without a provider account.

`vamp add resend` creates `app/services/vamp_resend.blood`. Its `extension_send` helper takes the API key, a delivery key and a `vamp_resend.Message`. Start with a fictional recipient and a stub so the test cannot send mail.

Save this in `test/confirmation_tests.blood` with your app namespace in place of `fieldnotes`.

```blood
namespace fieldnotes

test "one booking produces one confirmation request" {
    provide { http.Client.Stub(.{}) } {
        http.ClientStubCtrl.on_post("/emails", 200, r#"{"id":"mail_42"}"#)
        let message = vamp_resend.Message {
            sender: "bookings@example.invalid",
            recipient: "alex@example.invalid",
            subject: "Your reading room is reserved",
            text: "Room 3 is yours on Friday at noon.",
            html: "<p>Room 3 is yours on Friday at noon.</p>",
        }
        let id = extension_send("re_fictional", "booking/42/confirmed", message)?
        assert id == "mail_42"
        let calls = http.ClientStubCtrl.requests()
        assert calls.len() == 1
        assert calls[0].headers.get("Idempotency-Key") == .Some("booking/42/confirmed")
    }
}
```

Run `blood test --engine native test/confirmation_tests.blood`. Try a subject with a line break. Expect `.InvalidMessage` before any HTTP request. Use escaped values when inserting booking details into the HTML body.

## Keep retries tied to one delivery

Save the job with the booking transaction. In the worker, confirm the booking is still active and recheck who should receive the message. Load the credential from server configuration. Keep it out of the job payload.

- For a retry of the same confirmation, reuse its delivery key, sender, recipient and rendered content.
- On `.Retry`, use a bounded retry schedule and honor the optional delay. On `.Conflict` or `.Quota`, pause for review.
- On `.Transport` or `.InvalidResponse`, acceptance may be unknown. Reconcile the attempt before sending another copy. Give a later cancellation its own key.

## Record delivery events

The returned ID means the provider accepted the request. Track later delivery or bounce events separately. Build `vamp_resend.WebhookHeaders` from one value each of `svix-id`, `svix-timestamp` and `svix-signature`. Verify the original body with `vamp_resend.verify_webhook` before decoding it. Deduplicate by account and event ID before updating delivery records.

See the [offline event fixtures](https://github.com/VampiricHQ/vamp_resend/blob/v0.0.1/webhook_tests.blood). These examples exercise the experimental adapter without a live provider.
