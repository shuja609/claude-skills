# Webhook handler skeleton (Next.js App Router)

A starting point to compare against, not a drop-in solution. Check the current Stripe and Next.js docs for exact APIs and your SDK version. Adapt the database calls to your stack.

```ts
// app/api/stripe/webhook/route.ts
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: Request) {
  const signature = req.headers.get("stripe-signature");
  if (!signature) return new Response("Missing signature", { status: 400 });

  // Raw body: do not call req.json() before verifying.
  const body = await req.text();

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch {
    return new Response("Invalid signature", { status: 400 });
  }

  // Idempotency: insert event.id into a table with a unique constraint.
  // If the insert conflicts, this event was already handled.
  const firstTime = await markEventProcessed(event.id); // your code
  if (!firstTime) return new Response("ok", { status: 200 });

  switch (event.type) {
    case "checkout.session.completed":
      // Link the Stripe customer to your user via client_reference_id or metadata.
      break;
    case "customer.subscription.created":
    case "customer.subscription.updated":
    case "customer.subscription.deleted":
      // Write plan, status and period end to your database. This handler is the
      // only place allowed to change subscription state.
      break;
    case "invoice.paid":
      // Grant or reset credits for the new period here.
      break;
    case "invoice.payment_failed":
      // Mark the account past due and notify the user.
      break;
  }

  return new Response("ok", { status: 200 });
}
```

## Review notes

- If `markEventProcessed` succeeds but later work fails, decide on purpose whether the event should be retried. A common approach is to mark an event as processed only after the work succeeds, or to make each write safe to repeat.
- Events can arrive out of order. When state matters, fetch the current object from Stripe (for example `stripe.subscriptions.retrieve`) instead of trusting only the event payload.
- Keep the handler fast. Move slow work to a queue or background job.
- The database writes here should use a server-only client. Users must not be able to write the subscription columns directly.

## Local testing

```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
stripe trigger customer.subscription.updated
```

`stripe listen` prints its own signing secret. Use that value locally; it is not the same as the dashboard endpoint secret.
