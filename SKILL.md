---
name: xo-connect
description: >
  Integrate XO wallet into web applications using the xo-connect npm package
  (EIP-1193 provider). Use when the user mentions xo-connect, XO wallet, or
  XO Labs, or asks to build a dApp with XO: connect wallets, sign messages
  (EIP-191/EIP-712), send transactions, switch chains, query balances. Covers
  installation, configuration, ethers.js v5 integration, all JSON-RPC methods.
  Multi-chain: Ethereum, Polygon, Arbitrum, Optimism, BSC, Avalanche.
  Do NOT use for MetaMask, WalletConnect, ethers v6, or server-side wallet ops.
---

# XO Connect Skill — XO Wallet Integration for Web Apps

## When to Use

- User mentions **xo-connect**, **XO wallet**, or **XO Labs**
- Building a dApp that needs XO wallet connection, signing, or transactions
- Integrating XO wallet with ethers.js v5

## When NOT to Use

- **MetaMask, WalletConnect, Coinbase Wallet, wagmi, viem, RainbowKit** — XO-specific only
- **ethers.js v6** — xo-connect requires ethers v5. `Web3Provider` (v5) ≠ `BrowserProvider` (v6)
- **Server-side / Node.js / React Native** — xo-connect is browser-only (uses `window.postMessage`)

---

## Quickstart

```typescript
import { ethers } from 'ethers';
import { XOConnectProvider } from 'xo-connect';

// XO wallet browser extension must be installed — polls window["XOConnect"],
// throws "No connection available" after 5s if extension is not present.
const xoProvider = new XOConnectProvider();
const web3Provider = new ethers.providers.Web3Provider(xoProvider as any, 'any');

const [account] = await xoProvider.request({ method: 'eth_requestAccounts' });
const signer = web3Provider.getSigner();
const signature = await signer.signMessage('Hello XO');
console.log('Connected:', account, 'Signature:', signature);
```

---

## Installation

```bash
npm install xo-connect
```

Verify version: `npm view xo-connect version` (last documented: 2.1.4).

**Dependencies** (auto-installed): `ethers` ^5.7.2, `uuid` ^11.0.5. If your project also uses ethers, pin to v5: `npm install ethers@^5.7.2`.

**Prerequisite:** The **XO wallet browser extension** must be installed and active. The library communicates via `window.postMessage` to the extension's injected `window["XOConnect"]` object. Without it, all provider calls throw `"No connection available"` after a 5-second timeout.

---

## Gotchas & Pitfalls

1. **ethers v6 breaks everything.** xo-connect needs ethers v5. `Web3Provider` (v5) ≠ `BrowserProvider` (v6).
2. **Read operations error without RPC config.** `eth_getBalance`, `eth_call`, `eth_getLogs`, etc. require `rpcs` in the constructor. Throws `"RPC not configured. The method '...' requires an RPC endpoint."` Wallet operations (connect, sign, send tx) work without RPC.
3. **`personal_sign`: always hex-encode the message.** The provider internally re-routes params based on whether `params[0]` starts with `0x`. A plain-text `params[0]` causes the provider to sign `params[1]` (the account address) instead of your message. Use `ethers.utils.hexlify(ethers.utils.toUtf8Bytes(msg))` or `signer.signMessage()` (recommended).
4. **Chain IDs must be hex strings.** Pass `'0x89'` not `137`. Decimal strings or numbers cause silent failures.
5. **`eth_signTypedData_v4` second param must be a JSON string**, not an object. Pass `JSON.stringify(typedData)`. Raw object causes `"Invalid EIP-712 payload"`.
6. **`eth_sendTransaction` may require RPC.** If the wallet returns a `signedTx` instead of a hash, the provider internally calls `eth_sendRawTransaction` which needs RPC config.
7. **Don't mix `XOConnect` singleton and `XOConnectProvider` in the same session.** Calling `XOConnect.connect()` when a provider is active triggers a duplicate connection popup.

---

## Configuration

### Constructor

```typescript
new XOConnectProvider(options?: {
  rpcs?: Record<string, string>;   // RPC URLs keyed by hex chainId — only for read operations
  defaultChainId?: string;          // Hex chain ID, defaults to '0x1' (Ethereum)
  debug?: boolean;                  // Enables built-in debug panel (dev only)
})
```

### Minimal (no RPC)

```typescript
import { XOConnectProvider } from 'xo-connect';
const provider = new XOConnectProvider();
```

### Full (with RPC for read operations)

```typescript
import { XOConnectProvider } from 'xo-connect';

const provider = new XOConnectProvider({
  rpcs: {
    '0x1': 'https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY',
    '0x89': 'https://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY',
    '0xa4b1': 'https://arb-mainnet.g.alchemy.com/v2/YOUR_KEY',
  },
  defaultChainId: '0x1',
  debug: false,
});
```

### Supported Chains

| Chain      | Hex ID   | Decimal |
|-----------|----------|---------|
| Ethereum  | `0x1`    | 1       |
| Polygon   | `0x89`   | 137     |
| Arbitrum  | `0xa4b1` | 42161   |
| Optimism  | `0xa`    | 10      |
| BSC       | `0x38`   | 56      |
| Avalanche | `0xa86a` | 43114   |

---

## API Reference — JSON-RPC Methods

### Wallet Operations (no RPC needed)

| Method | Params | Returns | Notes |
|--------|--------|---------|-------|
| `eth_requestAccounts` | `[]` | `string[]` | Connect + get accounts. Shows modal |
| `eth_accounts` | `[]` | `string[]` | Get connected accounts. Silent |
| `personal_sign` | `[hexMessage, account]` | `string` | EIP-191. **⚠️ See Gotcha #3** |
| `eth_signTypedData` | `[account, typedDataJSON]` | `string` | EIP-712. Shows modal |
| `eth_signTypedData_v4` | `[account, typedDataJSON]` | `string` | EIP-712 v4. Shows modal |
| `eth_sendTransaction` | `[{to, value, data}]` | `string` | Tx hash. `from` optional. Shows modal |

### Network (no RPC needed)

| Method | Params | Returns |
|--------|--------|---------|
| `eth_chainId` | `[]` | `string` (hex) |
| `net_version` | `[]` | `string` (decimal) |
| `wallet_switchEthereumChain` | `[{chainId: '0xHEX'}]` | `null` |

### Read Operations (RPC REQUIRED — errors without `rpcs` config)

| Method | Params |
|--------|--------|
| `eth_getBalance` | `[address, 'latest']` |
| `eth_call` | `[{to, data}, 'latest']` |
| `eth_estimateGas` | `[{to, data, value?}]` |
| `eth_getTransactionCount` | `[address, 'latest']` |
| `eth_getCode` | `[address, 'latest']` |
| `eth_getLogs` | `[{address?, topics?, fromBlock?, toBlock?}]` |
| `eth_blockNumber` | `[]` |
| `eth_gasPrice` | `[]` |
| `eth_getBlockByNumber` / `eth_getBlockByHash` | `[blockId, fullTxs]` |
| `eth_getTransactionByHash` | `[txHash]` |
| `eth_getTransactionReceipt` | `[txHash]` |

---

## Provider Methods

```typescript
provider.request({ method: string, params?: any[] }): Promise<any>
provider.on(event: string, listener: (...args: any[]) => void): void
provider.removeListener(event: string, listener: Function): void
provider.getClient(): Promise<any>    // returns Client shape (see below)
provider.getAvailableCurrencies(): Promise<any[]>  // returns Currency[] shape
```

**Events:** `'accountsChanged'` → `(accounts: string[])`, `'chainChanged'` → `(chainId: string)`, `'connect'` → `({ chainId: string })`

**Runtime shapes** (note: `.d.ts` types are `any` — no IDE autocomplete for these fields):
```typescript
// Client: { _id: string, alias: string, image: string, currencies: Currency[] }
// Currency: { id: string, address: string, chainId?: string }
// Currency IDs appear to follow: "ethereum.mainnet.native.eth" (empirical, not formally documented)
```

---

## Core Usage Patterns

### Connect Wallet

```typescript
const accounts = await provider.request({ method: 'eth_requestAccounts' });
const account = accounts[0];
```

### Sign Message (EIP-191) — via ethers signer (recommended)

```typescript
// Preferred: signer.signMessage handles encoding automatically
const signer = web3Provider.getSigner();
const signature = await signer.signMessage('Hello from my dApp');
```

### Sign Message (EIP-191) — via provider.request (hex-encode required)

```typescript
// ⚠️ MUST hex-encode the message. Plain-text params[0] causes the provider to
// sign params[1] (the account address) instead of your message. See Gotcha #3.
import { ethers } from 'ethers';

const hexMessage = ethers.utils.hexlify(ethers.utils.toUtf8Bytes('Hello from my dApp'));
const signature = await provider.request({
  method: 'personal_sign',
  params: [hexMessage, account],
});
```

### Sign Typed Data (EIP-712)

```typescript
// All three fields required: types, primaryType, message.
// Throws "Invalid EIP-712 payload" if any are missing.
const typedData = {
  domain: { name: 'MyApp', version: '1', chainId: 1, verifyingContract: '0xCcCCccccCCCCcCCCCCCcCcCccCcCCCcCcccccccC' },
  types: { Person: [{ name: 'name', type: 'string' }, { name: 'wallet', type: 'address' }] },
  primaryType: 'Person',
  message: { name: 'Alice', wallet: account },
};
const signature = await provider.request({
  method: 'eth_signTypedData_v4',
  params: [account, JSON.stringify(typedData)], // MUST be JSON string, not object
});
```

### Send Transaction

```typescript
import { ethers } from 'ethers';

const txHash = await provider.request({
  method: 'eth_sendTransaction',
  params: [{
    to: '0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045',
    value: ethers.utils.parseEther('0.01').toHexString(),
    data: '0x',
  }],
});
```

### Switch Network

```typescript
await provider.request({
  method: 'wallet_switchEthereumChain',
  params: [{ chainId: '0x89' }],
});
```

### Listen to Events (with cleanup)

```typescript
const onAccountsChanged = (accounts: string[]) => {
  if (accounts.length === 0) console.log('Disconnected');
  else console.log('Account:', accounts[0]);
};
provider.on('accountsChanged', onAccountsChanged);

// Cleanup when done
provider.removeListener('accountsChanged', onAccountsChanged);
```

---

## Error Handling

xo-connect throws plain `Error` objects with string messages — **not** EIP-1193 numeric `.code` values. Match on `error.message`:

```typescript
try {
  const accounts = await provider.request({ method: 'eth_requestAccounts' });
} catch (error: any) {
  const msg: string = error?.message ?? '';
  if (msg === 'No connection available') {
    // XO wallet extension not installed, user cancelled, or 5-second timeout
  } else if (msg === 'User rejected signature') {
    // User cancelled personal_sign
  } else if (msg === 'User rejected transaction') {
    // User cancelled eth_sendTransaction
  } else if (msg === 'User rejected typed data signature') {
    // User cancelled eth_signTypedData_v4
  } else if (msg.startsWith('XOConnectProvider: RPC not configured')) {
    // Read method called without rpcs config
  } else if (msg === 'Invalid EIP-712 payload') {
    // Typed data missing types, primaryType, or message
  } else if (msg === 'Invalid signature') {
    // Signature verification failed on connect
  } else if (msg.startsWith('XOConnectProvider: chainId must be hex')) {
    // Non-hex chain ID passed
  } else {
    console.error('Provider error:', msg);
  }
}
```

---

## ethers.js v5 Integration

### Signing (no RPC needed)

```typescript
import { ethers } from 'ethers';
import { XOConnectProvider } from 'xo-connect';

const xoProvider = new XOConnectProvider();
// 'as any': XOConnectProvider is EIP-1193 compatible but not typed as ExternalProvider
// 'any' (2nd arg): prevents ethers from locking to one network — required for chain switching
const web3Provider = new ethers.providers.Web3Provider(xoProvider as any, 'any');

await xoProvider.request({ method: 'eth_requestAccounts' });
const signer = web3Provider.getSigner();
const address = await signer.getAddress();
const signature = await signer.signMessage('Hello');
const tx = await signer.sendTransaction({
  to: '0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045',
  value: ethers.utils.parseEther('0.01'),
});
await tx.wait();
```

### Read operations (RPC required)

```typescript
import { ethers } from 'ethers';
import { XOConnectProvider } from 'xo-connect';

const xoProvider = new XOConnectProvider({
  rpcs: { '0x1': 'https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY' },
  defaultChainId: '0x1',
});
const web3Provider = new ethers.providers.Web3Provider(xoProvider as any, 'any');

await xoProvider.request({ method: 'eth_requestAccounts' });
const address = await web3Provider.getSigner().getAddress();
const balance = await web3Provider.getBalance(address);
console.log(ethers.utils.formatEther(balance), 'ETH');
```

### Contract reads (RPC required)

```typescript
const erc20 = new ethers.Contract(
  tokenAddress,
  ['function balanceOf(address) view returns (uint256)'],
  web3Provider,
);
const balance = await erc20.balanceOf(address);
```

---

## XOConnect Singleton (Low-Level API)

Use the singleton only if you need direct XO wallet communication without ethers.js. For most dApps, use `XOConnectProvider` + ethers instead.

```typescript
import { XOConnect, Method } from 'xo-connect';

// Must connect first — sendRequest throws "You are not connected" without this
const { id, client } = await XOConnect.connect();

const requestId = XOConnect.sendRequest({
  method: Method.personalSign,
  data: 'Sign this message',   // data is typed as `any` — type depends on the method
  currency: 'ETH',
  onSuccess: (response) => console.log('Signed:', response),
  onCancel: () => console.log('User cancelled'),
});

XOConnect.cancelRequest(requestId);
const currentClient = await XOConnect.getClient(); // Client shape | null
XOConnect.disconnect();
```

**Method enum:** `connect`, `personalSign`, `transactionSign`, `typedDataSign`, `available`

---

## React Integration Notes

- **Do NOT instantiate provider at module scope** — breaks React StrictMode (double mount = two wallet popups) and SSR. Use `useRef`:
  ```typescript
  const providerRef = useRef<XOConnectProvider | null>(null);
  if (!providerRef.current) providerRef.current = new XOConnectProvider();
  ```
- **Always clean up event listeners** in `useEffect` return function
- **SSR guard** (Next.js): wrap provider creation in `typeof window !== 'undefined'` check or use `dynamic()` import with `ssr: false`

---

## Resources

Docs: https://xo-connect.xolabs.io/ | npm: https://www.npmjs.com/package/xo-connect | Source: https://bitbucket.org/mellowwallet/xo-connect | ethers v5: https://docs.ethers.org/v5/
