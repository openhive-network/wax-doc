---
order: -11
icon: arrow-up
label: Upgrading from 2.0.x
---

# Upgrading from 2.0.x to 2.1.0

This page lists the changes of Wax 2.1.0 that require changes in code written for Wax 2.0.x, with a migration hint for each of them.

Wax 2.1.0 depends on `@hiveio/beekeeper` 1.28.10 (TypeScript) and on `hiveio-api` 1.28.10 and `hiveio-beekeepy` 1.28.10 (Python).

## TypeScript - `@hiveio/wax`

### Node.js 24 is required

The `engines` field of the package changed from `^20.11 || >= 21.2` to `>=24`. Run your application on Node.js 24 or newer.

### `suggestBrainKey()` is asynchronous

The brain key word list is no longer a part of the WASM file. It is imported from a separate file on the first call, so the function returns a `Promise` now. Bundlers have to emit the lazily imported chunk; a failure to load it is reported as `WaxError`.

```typescript
// 2.0.x
const brainKey = wax.suggestBrainKey();

// 2.1.0
const brainKey = await wax.suggestBrainKey();
```

### `ITransaction.sign(wallet, publicKey)` is removed

Use a [signer](./signers), or sign the digest yourself and add the signature to the transaction:

```typescript
// 2.0.x
tx.sign(wallet, publicKey);

// 2.1.0 - using a signer
const signer = BeekeeperProvider.for(wax, wallet, publicKey);
await signer.signTransaction(tx);

// 2.1.0 - signing the digest directly
tx.addSignature(await wallet.signDigest(publicKey, tx.sigDigest));
```

### Signing and encryption are asynchronous

The Beekeeper interface used by Wax is asynchronous now, and so is everything built on it:

- `ISignatureProvider.signDigest`, `encryptData` and `decryptData` return a `Promise`. Custom implementations of this interface have to return promises as well.
- `IWaxBaseInterface.encrypt(...)` and `IWaxBaseInterface.decrypt(...)` return `Promise<string>`.
- `ITransaction.decrypt()` returns `Promise<transaction>` and takes an `IOnlineEncryptionProvider` (any [signer](./signers) capable of encryption, e.g. `BeekeeperProvider`) instead of an `ISignatureProvider`.

```typescript
// 2.0.x
const encrypted = wax.encrypt(wallet, "content", publicKey);
const content = wax.decrypt(wallet, encrypted);
const decryptedTx = tx.decrypt(wallet);

// 2.1.0
const encrypted = await wax.encrypt(wallet, "content", publicKey);
const content = await wax.decrypt(wallet, encrypted);
const decryptedTx = await tx.decrypt(signer);
```

### `encryptData()` of the signers has an optional `nonce`

`IOnlineEncryptionProvider.encryptData(buffer, recipient)` became `encryptData(buffer, recipient, nonce?)`. Callers need no change. Custom providers should add the third parameter - it may be ignored.

### Assertion error classes are replaced

`WaxProtocolAssertionError` and `WaxChainAssertionError` are removed. `WaxAssertionError` no longer has the `assertionHash` and `assertionData` fields: it carries the structured data of the assertion and has specialised subclasses. See [Error handling](./error-handling) for the complete picture.

| 2.0.x | 2.1.0 |
| --- | --- |
| `error instanceof WaxChainAssertionError` | `error instanceof WaxAssertionError && error.category === "chain"` |
| `error instanceof WaxProtocolAssertionError` | `error instanceof WaxAssertionError && error.category === "protocol"` |
| `error.assertionHash` | `error.assertHash` |
| `JSON.parse(error.assertionData)` | `error.raw`, or the `error.subjectType`, `error.subject` and `error.extras` shortcuts |

The message of an assertion error is a readable text now (e.g. `[Protocol Error] Account name 'X' is too short. Use at least 3 characters.`), not the JSON of the assertion. Do not parse `error.message` - read the fields listed above.

### HTTP errors are no longer wrapped

In 2.0.x `WaxNon_2XX_3XX_ResponseCodeError` and `WaxMalformedJsonError` were delivered as the `cause` of a `WaxUnknownRequestError`. In 2.1.0 they are thrown directly. An error response with a body that is not JSON (e.g. a `503` page of a proxy) is reported as `WaxNon_2XX_3XX_ResponseCodeError` instead of `WaxMalformedJsonError`. The messages changed too, e.g. `HTTP 404 Not Found from "POST https://api.hive.blog/..."`.

```typescript
// 2.0.x
if (error instanceof WaxUnknownRequestError && error.cause instanceof WaxNon_2XX_3XX_ResponseCodeError)
  console.log(error.cause.response.status);

// 2.1.0
if (error instanceof WaxNon_2XX_3XX_ResponseCodeError)
  console.log(error.response.status);
```

## TypeScript - signers (`@hiveio/wax-signers-*`)

The signers follow the asynchronous Beekeeper interface and depend on `@hiveio/beekeeper` 1.28.10 (2.0.2 used `1.28.7-rc0`). When you use a Beekeeper wallet directly, add `await` to its calls:

```typescript
// 2.0.x
const wallet = session.openWallet("my-wallet").unlock("password");
const signature = wallet.signDigest(publicKey, tx.sigDigest);

// 2.1.0
const wallet = await session.openWallet("my-wallet").unlock("password");
const signature = await wallet.signDigest(publicKey, tx.sigDigest);
```

## Python - `hiveio-wax`

### API responses are `hiveio-api` models

Calls through `chain.api.*` return the public models of the `hiveio_api` package with typed fields: dates are `datetime` objects (`HiveDateTime`), assets are `hiveio_api.fields.public.Asset` objects.

```python
gdpo = await chain.api.database_api.get_dynamic_global_properties()

# 2.0.x
head_block_time = datetime.fromisoformat(gdpo.time)

# 2.1.0 - `time` is a datetime already; `datetime.fromisoformat(gdpo.time)` raises TypeError
head_block_time = gdpo.time
```

Response types of your own APIs (see [Custom API endpoints](./api/extend-api)) have to be dataclasses or builtin types. A `msgspec.Struct` used as a response type is rejected with `UnsupportedTypeError`:

```python
# 2.0.x
class BlockHeaderResponse(Struct):
    header: BlockHeader

# 2.1.0
@dataclass
class BlockHeaderResponse:
    header: BlockHeader
```

### Assertion exceptions are replaced

`WaxChainAssertionError` and `WaxProtocolAssertionError` are removed. `WaxAssertionError` no longer has the `assertion_hash` and `assertion_data` attributes. See [Error handling](./error-handling) for the complete picture.

| 2.0.x | 2.1.0 |
| --- | --- |
| `except WaxChainAssertionError` | `except WaxAssertionError as error` and `error.category == "chain"` |
| `except WaxProtocolAssertionError` | `except WaxAssertionError as error` and `error.category == "protocol"` |
| `error.assertion_hash` | `error.assert_hash` |
| `error.assertion_data` | `error.raw`, or the `error.subject_type`, `error.subject` and `error.extras` shortcuts |

### API errors are raised as Wax errors

Errors of calls through `chain.api.*` are raised as Wax exceptions: `WaxCommunicationError` when the node cannot be reached, and `WaxAssertionError` (or one of its subclasses) when the node answers with an assertion. The original exception of the transport layer is available as `__cause__`.

### Other changes

- `wax.helpy.Hf26Asset` and `wax.helpy.LegacyAsset` are removed. Use the `hive`, `hbd` and `vests` asset factories of the Wax interface (e.g. `wax.hive.satoshis(1000)`) or `hiveio_api.fields.public.Asset`.
- An asset of a wrong kind (e.g. HIVE where HBD is expected) raises `CannotCreateAssetError` instead of `AssertionError`.
- `AbstractOperationVisitor` has a new abstract method `delegate_rc` - direct subclasses have to implement it. Subclasses of `OperationVisitor` need no change.
- `IHiveChainInterface` has new abstract methods `async_teardown()` and `aclose()` - relevant only when you implement this interface yourself.
- All dependencies have upper bounds now (e.g. `httpx[http2] >=0.28,<0.29`, `protobuf >=6.33,<7`), and `hiveio-api` and `hiveio-beekeepy` are pinned to `1.28.10` exactly. Align the versions used by your project.
