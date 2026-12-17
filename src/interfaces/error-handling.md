---
order: -12
icon: alert
label: Error handling
---

# Error handling

Every error reported by Wax derives from `WaxError`. Since Wax 2.1.0 the assertions of the Hive protocol code and of the API nodes are delivered as typed errors with structured data, in the same shape in TypeScript and Python.

## Assertion errors

`WaxAssertionError` is raised when the Hive protocol code rejects your data (e.g. while validating a transaction) or when an API node answers with an assertion. It provides:

| JavaScript | Python | Meaning |
| --- | --- | --- |
| `category` | `category` | Origin of the assertion: `"protocol"` or `"chain"` |
| `subjectType` | `subject_type` | Kind of the value that failed the check, e.g. `"account_name"`, `"asset"` |
| `subject` | `subject` | The value that failed the check |
| `extras` | `extras` | Additional data of the assertion (e.g. `reason`, `min`) |
| `assertHash` | `assert_hash` | Identifier of the place of the assertion in the C++ code |
| `raw` | `raw` | Complete data of the C++ exception (`CxxExceptionData`) |
| `message` | `message` | Readable text, e.g. `[Protocol Error] Account name 'X' is too short. Use at least 3 characters.` |

The most common cases have their own classes, all derived from `WaxAssertionError`:

| Class | Raised for | Additional property (JavaScript / Python) |
| --- | --- | --- |
| `WaxInvalidAccountNameError` | invalid account name | `accountName` / `account_name` |
| `WaxInvalidPermlinkError` | invalid permlink | `permlink` |
| `WaxInvalidAssetError` | invalid asset | `asset` |
| `WaxInvalidFeeError` | fee other than the required one | `fee` |
| `WaxInsufficientBalanceError` | balance too low for the operation | `account` |
| `WaxUnhandledAssertionError` | assertion that could not be classified | |

+++ JavaScript

```typescript
import { createHiveChain, WaxAssertionError, WaxInvalidAccountNameError } from "@hiveio/wax";

const chain = await createHiveChain();

const tx = await chain.createTransaction();

tx.pushOperation({
  vote_operation: {
    voter: "X", // too short for an account name
    author: "bob",
    permlink: "example-post",
    weight: 10000
  }
});

try {
  tx.validate();
} catch (error) {
  if (error instanceof WaxInvalidAccountNameError)
    // One of the specialised classes: the invalid value is available directly
    console.log(`Invalid account name: ${error.accountName}`);
  else if (error instanceof WaxAssertionError)
    // Any other assertion of the Hive protocol or of the API node
    console.log(`${error.category} assertion on ${error.subjectType}: ${error.message}`);
  else
    throw error;
}
```

==- Output

```log
Invalid account name: X
```

===

+++ Python

```python
import asyncio

from wax import create_hive_chain
from wax.exceptions import WaxAssertionError, WaxInvalidAccountNameError
from wax.proto.operations import vote


async def main():
    async with create_hive_chain() as chain:
        tx = await chain.create_transaction()

        # "X" is too short for an account name
        tx.push_operation(vote(voter="X", author="bob", permlink="example-post", weight=10000))

        try:
            tx.validate()
        except WaxInvalidAccountNameError as error:
            # One of the specialised classes: the invalid value is available directly
            print(f"Invalid account name: {error.account_name}")
        except WaxAssertionError as error:
            # Any other assertion of the Hive protocol or of the API node
            print(f"{error.category} assertion on {error.subject_type}: {error.message}")


asyncio.run(main())
```

==- Output

```log
Invalid account name: X
```

===

+++

## API request errors

+++ JavaScript

A failed API request is reported with one of the classes derived from `WaxRequestError`. Each of them has the `request` and the (possibly partial) `response` properties:

| Class | Raised when |
| --- | --- |
| `WaxNon_2XX_3XX_ResponseCodeError` | the HTTP status of the response is outside of the 200-399 range |
| `WaxMalformedJsonError` | the response has a successful HTTP status, but its body is not a valid JSON |
| `WaxRequestTimeoutError` | the request did not finish within the configured `apiTimeout` |
| `WaxRequestAbortedByUser` | the request was aborted |
| `WaxUnknownRequestError` | no response was received (e.g. a network or CORS error); the original error is available as `cause` |

When an API node answers with an assertion, `WaxAssertionError` (or one of its subclasses) described above is thrown.

```typescript
import {
  createHiveChain,
  WaxAssertionError,
  WaxNon_2XX_3XX_ResponseCodeError,
  WaxRequestError,
  WaxRequestTimeoutError
} from "@hiveio/wax";

const chain = await createHiveChain();

try {
  // The account name is longer than the 16 characters allowed by the protocol
  await chain.api.database_api.find_accounts({ accounts: ["x".repeat(40)] });
} catch (error) {
  if (error instanceof WaxAssertionError)
    // The API node rejected the request with an assertion
    console.log(`${error.category} assertion on ${error.subjectType}: ${error.message}`);
  else if (error instanceof WaxRequestTimeoutError)
    console.log(`Timeout: ${error.request.endpoint}`);
  else if (error instanceof WaxNon_2XX_3XX_ResponseCodeError)
    console.log(`HTTP status ${error.response.status}: ${error.message}`);
  else if (error instanceof WaxRequestError)
    // Malformed JSON, aborted request, network error
    console.log(`Request failed: ${error.message}`);
  else
    throw error;
}
```

==- Output

```log
protocol assertion on string: [Protocol Error] Input too large: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` (40) for fixed size string: (16)
```

===

+++ Python

Errors of calls through `chain.api.*` are raised as:

- `WaxCommunicationError` - the API node could not be reached (timeout, refused connection, etc.); the original exception of the transport layer is available as `__cause__`,
- `WaxAssertionError` (or one of its subclasses) described above - the API node answered with an assertion.

```python
import asyncio

from wax import create_hive_chain
from wax.exceptions import WaxAssertionError, WaxCommunicationError


async def main():
    async with create_hive_chain() as chain:
        try:
            # The account name is longer than the 16 characters allowed by the protocol
            await chain.api.database_api.find_accounts(accounts=["x" * 40])
        except WaxAssertionError as error:
            # The API node rejected the request with an assertion
            print(f"{error.category} assertion on {error.subject_type}: {error.message}")
        except WaxCommunicationError as error:
            # The API node could not be reached
            print(f"Communication error: {error.__cause__}")


asyncio.run(main())
```

==- Output

```log
protocol assertion on string: [Protocol Error] Input too large: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` (40) for fixed size string: (16)
```

===

+++

!!!secondary Rust
The Rust library reports errors through `Result` values. Its error types are not covered by this page yet.
!!!
