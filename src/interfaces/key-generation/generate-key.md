---
order: -1
icon: passkey-fill
---

# Generating private keys

Hive layer 1 keys can be generated via two methods:

1. Derivation of a set of private keys from a password (sometimes referred to as a "Master Password"). This is typically used to initially create active, owner, posting, and memo keys for a Hive account.
2. Randomly generate a new private key (generally should only be used in one-time-use scenarios).

## Generate a private key for an account role from a password

!!!danger
The master password should always be a truly random and secure value
!!!

+++ JavaScript

:::code source="../../static/snippets/src/typescript/key-generation/generate-key/generate-private-key.ts" language="typescript" title="Test it yourself: [src/typescript/key-generation/generate-key/generate-private-key.ts](https://stackblitz.com/github/openhive-network/wax-doc-snippets?file=src%2Ftypescript%2Fkey-generation%2Fgenerate-key%2Fgenerate-private-key.ts&startScript=test-key-generation-generate-key-generate-private-key)" :::

+++ Python
:::code source="../../static/snippets/src/python/generate_keys.py" language="python" range=2-12,17-34 title="Test it yourself on github codespace: [src/python/generate_keys.py](https://github.com/codespaces/new?repo=openhive-network/wax-doc-snippets&ref=main&file=workspaces/wax-doc-snippets/src/python/generate_keys.py)" :::

==- Output

```log
Example results from Password-derived key generation:
Private key: 5JTxtE9jdDu43PUCr3ip2KWnWFoofD7dfkPWA9gREN1jn6YwZat
Public key: STM8b2ESwQaEBJq1AtnXqLSD5S1jSTNmijzoZNqQtok3FBoQFtQTr
```

===
+++ Rust

:::code source="../../static/snippets/src/rust/key_generation/generate_key/generate_private_key.rs" language="rust" title="Test it yourself on github codespace: [src/rust/key_generation/generate_key/generate_private_key.rs](https://github.com/codespaces/new?repo=openhive-network/wax-doc-snippets&ref=main&file=workspaces/wax-doc-snippets/src/rust/key_generation/generate_key/generate_private_key.rs)" :::

+++

## Suggest Brain Key

A brain key is a long passphrase that provides enough entropy to generate cryptographic keys. The `suggestBrainKey` function returns a brain key along with the corresponding private and public keys.

Using a brain key, you can regenerate the same key pairs whenever needed, provided the exact same mnemonic phrase is used. This is especially useful in scenarios requiring backup and recovery of cryptographic keys, ensuring they are never permanently lost.

+++ JavaScript

!!!secondary Asynchronous since 2.1.0
`suggestBrainKey` returns a `Promise` - remember to `await` it. The word list is no longer a part of the WASM file, it is imported from a separate file on the first call, so your bundler has to emit that lazily imported chunk. A failure to load it is reported as `WaxError`.
!!!

:::code source="../../static/snippets/src/typescript/key-generation/generate-key/suggest-brain-key.ts" language="typescript" title="Test it yourself: [src/typescript/key-generation/generate-key/suggest-brain-key.ts](https://stackblitz.com/github/openhive-network/wax-doc-snippets?file=src%2Ftypescript%2Fkey-generation%2Fgenerate-key%2Fsuggest-brain-key.ts&startScript=test-key-generation-suggest-brain-key)" :::

+++ Python

:::code source="../../static/snippets/src/python/generate_keys.py" language="python" range=7-12,36-47 title="Test it yourself on github codespace: [src/python/generate_keys.py](https://github.com/codespaces/new?repo=openhive-network/wax-doc-snippets&ref=main&file=workspaces/wax-doc-snippets/src/python/generate_keys.py)" :::

==- Output

```log
Seed phrase: MEMO FAUST DOB CHARGE WAXILY BURSATE POPWEED TOOTHY PEDICEL NICOTIC GUTTIDE SAVANT BUNT MOMME HORNIFY UNOIL
Private key: 5KhKdhiVPpJrMqamx4VukXtBPh7VDWfZvJsv2xdcHBHDRFanVKN
Public key: STM5Br7eDvpXavuxfajqDfhRu6cmVRzRq1z26ch4Dx9b4hoZxKgJt
```

===

+++ Rust

:::code source="../../static/snippets/src/rust/key_generation/generate_key/suggest_brain_key.rs" language="rust" title="Test it yourself on github codespace: [src/rust/key_generation/generate_key/suggest_brain_key.rs](https://github.com/codespaces/new?repo=openhive-network/wax-doc-snippets&ref=main&file=workspaces/wax-doc-snippets/src/rust/key_generation/generate_key/suggest_brain_key.rs)" :::

+++

!!!danger Security Reminder
**Always save the generated private keys and password securely.** These keys provide access to your Hive account and assets. You can import them into the Beekeeper or any other [supported Hive wallet](../signers) to ensure that you can use them securely for transactions and other operations without exposing the raw keys.
!!!
