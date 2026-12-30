# pushary-haystack

Phone approvals for Haystack agents. Your agent asks, your user taps Approve or Deny.

[Published on PyPI](https://pypi.org/project/pushary-haystack/) · [Integration guide](https://pushary.com/docs/agents/adapters?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme#protect-one-action-with-protect)

## What you need

- A Pushary Partner plan, from $99 a month. [Start the trial](https://pushary.com/sign-up?from=agent&plan=partner&utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=partner-start).
- An API key from [Partner onboarding](https://pushary.com/onboarding/partner?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=partner-start), set as `PUSHARY_API_KEY`.
- Your users install the free Pushary app ([iPhone](https://apps.apple.com/us/app/pushary/id6785677563), [Android](https://play.google.com/store/apps/details?id=com.pushary.app)). They never sign up or pay.
- No phone at hand? Test with a [sandbox key](https://pushary.com/docs/agents/embed-testing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=guide#api-sandbox) in place of the live one. Any plan or trial can make one. A simulator answers right away, with yes or the first option, and nobody gets a notification. There is no customer to connect first.

## What your customer gets

1. They open your connect link once. It shows your product's name and logo and connects their phone.
2. When the pipeline reaches the protected action, a push notification titled with your product name arrives, such as **Acme needs your approval**. The question names the action, its target and every parameter you pass.
3. They tap Approve or Deny. The action runs only after a yes, and at most once for that approval. A no, or no answer, runs nothing.

**Miss the push and Pushary calls them.** With a full-access key, turn on calls and confirm your brand name in your Pushary dashboard under **Calls**. A yes-or-no approval your customer leaves unanswered then rings their phone: "Hi Sam, this is Pushary calling for Acme." They answer out loud, and your code gets the answer as if they had tapped it. They opt in first: they turn calls on in the Pushary app and confirm their number on a free test call. A key bound to one customer never places a call. The call rings 2 minutes after the decision opens unless you set another delay. Outside the customer's calling hours (8 to 21 by default) it waits for the next window if the decision is still open then, and past their daily call limit it does not ring. With about 20 seconds of ringing and up to 3 minutes of talk, the decision must stay open, and your code must still take the answer, for at least 6 minutes after it opens. [Pause and resume](#pause-stop-the-worker-then-resume) rather than waiting inside the request. Partner Launch, Growth and Scale include 30, 300 and 1,000 call minutes a month, metered past that up to a monthly spend cap you set. Calls start once your Partner plan is paid. [How calls work](https://github.com/Pushary/pushary-python#ring-the-end-user-when-nobody-answers)

Pushary hosts the phone delivery, the decision record, the one-use execution permit and the [audit log](https://pushary.com/docs/agents/audit-log?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme). Your app keeps its own sign-in, the saved pipeline and operation, and the handler that does the work.

## Quick start

```sh
pip install pushary-haystack==0.2.1
export PUSHARY_API_KEY=pk_xxx.xxx
```

```python
import time
from haystack import Pipeline
from pushary_haystack import PusharyProtectedAction


def release_order(parameters, idempotency_key):
    # Runnable demonstration only. Replace with your idempotent order service.
    return {"order_id": parameters["order_id"], "status": "released"}


operation_config = dict(
    tenant_id="store-1", external_id="customer-1",
    run_id="persisted-order-workflow-1", call_id="release-1",
    action="order.release", target="order-1", revision="release-v1",
    expires_at=int(time.time()) + 3600,  # Persist ONCE, not on each retry.
)
pipeline = Pipeline()
pipeline.add_component("approve", PusharyProtectedAction(release_order, **operation_config))
print(pipeline.run({"approve": {"parameters": {
    "order_id": "order-1", "amount_cents": 1900,
}}}))
```

The action runs inside the component, only after your customer approves. Success
emits `result`; a no, or no answer, emits only `blocked`. Connect
`approve.result` to downstream reporting components. Do not expose an alternative
ungated action tool: this component protects its registered handler, not every
tool or component in an arbitrary agent.

Haystack's own docs: [Human in the Loop](https://docs.haystack.deepset.ai/docs/human-in-the-loop).

## Setup and safety

Ask your customer to approve an order on their phone before a Haystack component
executes the action. `PusharyProtectedAction` uses the existing [Pushary Python
SDK](https://github.com/Pushary/pushary-python) for delivery and one-use execution
permits. This package is maintained by Pushary and licensed under MIT.

To ask real customers you need a [Pushary Partner account](https://pushary.com/sign-up?from=agent&plan=partner&utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=partner-start)
and a customer enrolled through your application's `client.enroll(external_id)`
flow. To run the example below, a
[sandbox key](https://pushary.com/docs/agents/embed-testing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=guide#api-sandbox)
is enough. Keep the full API key on the server in `PUSHARY_API_KEY`.
Use a key for the authenticated tenant, preferably bound to the customer. A key
bound to the customer never places a phone call; use a full-access key for
decisions that should ring the customer when they miss the push. Never
let a model select tenant, recipient, handler, run ID, call ID, or deadline.

To expose it to a Haystack Agent, wrap the configured component with the native
`ComponentTool`. Its tool schema exposes only `parameters`; recipient and other
trusted configuration stay outside the model's tool arguments:

```python
from haystack.tools import ComponentTool

protected_tool = ComponentTool(
    PusharyProtectedAction(release_order, **operation_config), name="release_order"
)
# Supply protected_tool in your Agent's tools list instead of the raw action.
```

Create a separate component instance for the tool: Haystack does not allow a
component already owned by a pipeline to be wrapped as a `ComponentTool`.

Parameters must be 1-31 flat scalar facts, with keys up to 64 characters and
string values up to 200. The full action question must fit 500 characters.
Nested data, nonfinite numbers, oversized questions, and the reserved
`pushary_binding` key are rejected rather than silently omitted. Include every
effect-relevant argument; do not pass credentials or private customer data.

## Pause, stop the worker, then resume

The default `timeout_seconds=0` creates or looks up the decision and returns
without waiting on the phone. `blocked` does **not** distinguish pending from
terminal refusal. It never authorizes an action. A trusted application can
re-enter the same saved operation after the customer responds; an agent should
not invent a new operation ID to retry a refusal. For a short synchronous wait,
set `timeout_seconds` to a value up to 55.

This is a serialized pipeline/configuration example, not an automatic checkpoint
of every upstream component. Persist the input and `pipeline.dumps()` before
the first invocation, as the demo does, and reload both in a new worker. A larger
pipeline should checkpoint at the protected component using [Haystack's native
breakpoints](https://docs.haystack.deepset.ai/docs/pipeline-breakpoints) so earlier
side effects are not replayed. Load only trusted snapshots and importable handler
code; the API key itself is never serialized. Haystack 3 requires explicitly
allowlisting `pushary_haystack` and your handler's module on `Pipeline.loads`.
The standalone demo allowlists its own `__main__` module, not arbitrary imports.
Keep the same handler revision
and dependencies; a code change requires a new revision and fresh approval.

Clone the repository to run the complete local-order demonstration:

```sh
git clone https://github.com/Pushary/pushary-haystack.git
cd pushary-haystack
git checkout 9dacdf439d0194c3de07d69209196f511f2f4c68
pip install pushary-haystack==0.2.1
# Export PUSHARY_API_KEY securely, then use an enrolled test customer's ID.
# With a sandbox key any ID works. The simulator says yes at once, so `start` already
# releases the order and `resume` is refused, because that yes is used up.
python examples/order_approval.py start YOUR_TEST_CUSTOMER_ID
# The process exits. Answer on the customer's phone, then start a new process:
python examples/order_approval.py resume
```

The first command writes `operation.json` exclusively, preserving the original
recipient, IDs, inputs, handler, and expiry. The second reads that exact state.
An approval writes a local SQLite order in `orders.db`; denial does not. Repeated
resumption cannot spend the same permit twice. Use a fresh private directory for
each demonstration. A live key asks on the customer's phone, and a sandbox key asks a
simulator. Neither makes a shipment or payment.

## Retry and failure behavior

The binding includes tenant, recipient, run, call, action, target, handler
revision, deadline, and exact parameters. Changed arguments or identity require
a fresh approval. The component copies parameters before asking and checks the
persisted operation deadline again before invoking the handler.

Pushary consumes a durable, one-use permit **before** executing the action.
Duplicate workers, process restarts, or a lost consume response cannot reuse it.
A callback error is recorded as failed and re-raised. A crash after consumption
can leave an uncertain execution; reconcile it against your business service,
never automatically create a replacement approval and replay the action.
Provide business idempotency in the handler using the supplied key. This is
at-most-once permission consumption, not guaranteed exactly-once business effects.

The local operation deadline can shorten approval validity. The decision has a
fixed one-hour lifetime, also enforced by Pushary; its requested lifetime stays
constant on retries to preserve API idempotency. Do not extend a saved deadline.

## Check without an account

```sh
HAYSTACK_TELEMETRY_ENABLED=false python checks/check_component.py
```

This runs the real Haystack pipeline, serialization and published Pushary SDK in
fresh processes. Only the HTTP boundary and business effect are simulated. It
checks approval, rejection, expiry, changed identity/arguments, recipient refusal,
duplicate and concurrent workers, lost responses, and crashes after the effect.
It does not claim live phone delivery was tested. CI repeats it on Python 3.10,
3.12 and 3.13.

Questions or bugs: [GitHub issues](https://github.com/Pushary/pushary-haystack/issues).

## Runtime requirements

Python 3.10+; tested with Haystack 3.1.1 and Pushary 2.24.0.

## Links

- [Human in the loop for AI agents](https://pushary.com/human-in-the-loop?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme), with one page per framework.
- [Protected actions guide](https://pushary.com/docs/agents/adapters?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme#protect-one-action-with-protect) in the Pushary docs.
- [Partner plan](https://pushary.com/partners?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme), from $99 a month. All plans are on the [pricing page](https://pushary.com/pricing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme).
- [Browser demo](https://pushary.com/try?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-haystack&utm_content=readme) of one approval.
- Related: the [Python SDK](https://github.com/Pushary/pushary-python) this package uses, and the [Pydantic AI](https://github.com/Pushary/pushary-pydantic-ai) and [CrewAI](https://github.com/Pushary/pushary-crewai) adapters.
