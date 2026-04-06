---
name: xo-connect
description: >
  Integrate XO wallet into web applications using xo-connect (EIP-1193 provider).
  Use when building dApps that need XO wallet connectivity: connect wallets, sign
  messages (EIP-191/EIP-712), send transactions, switch chains, query balances.
  Covers installation, configuration, ethers.js v5 integration, and all supported
  JSON-RPC methods. Multi-chain: Ethereum, Polygon, Arbitrum, Optimism, BSC, Avalanche.
---

# XO Connect Skill — XO Wallet Integration for Web Apps

Integrate [XO Connect](https://xo-connect.xolabs.io/) into web applications. XO Connect is an EIP-1193 compatible provider that connects dApps to XO wallets for blockchain interactions.

**Version:** Verify with `npm view xo-connect version` before installing (last documented: 2.1.4).

## When to Use

- User wants to connect a web app to **XO wallet** specifically
- User asks about XO Connect, XO wallet, or xo-connect package
- Building a dApp that needs wallet connection, signing, or transactions via XO
- Integrating XO wallet with ethers.js v5

## When NOT to Use

- **MetaMask, WalletConnect, Coinbase Wallet, or other wallets** — this is XO-specific
- **Generic EIP-1193 questions** not related to XO
- **ethers.js v6** — xo-connect requires ethers ^5.7.2. Do NOT use `ethers.BrowserProvider` (v6); use `ethers.providers.Web3Provider` (v5)
- **Server-side / Node.js wallet operations** — xo-connect is browser-only

---

## Installation

```bash
npm install xo-connect
# or
yarn add xo-connect
```

**Peer dependencies:** `ethers` ^5.7.2, `uuid` ^11.0.5

---

## Gotchas & Pitfalls

1. **ethers v6 breaks everything.** xo-connect needs ethers v5. `Web3Provider` (v5) ≠ `BrowserProvider` (v6).
2. **Read operations fail silently without RPC config.** `eth_getBalance`, `eth_call`, `eth_getLogs`, etc. require `rpcs` in the constructor. Without it, they error. Wallet operations (connect, sign, send tx) work without RPC.
3. **`personal_sign` param order: message FIRST, account SECOND.** This is opposite to MetaMask's legacy convention. `params: [message, account]` — not `[account, message]`.
4. **Chain IDs must be hex strings.** Pass `'0x89'` not `137`. Passing a number or decimal string causes silent failures.
5. **`from` is optional in `eth_sendTransaction`.** The provider infers it from the connected account.

---

## Configuration

### Constructor Signature

```typescript
new XOConnectProvider(options?: {
  rpcs?: Record<string, string>;   // RPC URLs keyed by hex chainId — only needed for read operations
  defaultChainId?: string;          // Hex chain ID, defaults to '0x1' (Ethereum)
  debug?: boolean;                  // Enables built-in debug panel (dev only)
})
```

### Minimal Setup (no RPC)

```typescript
import { XOConnectProvider } from 'xo-connect';
const provider = new XOConnectProvider();
```

### Full Setup (with RPC for read operations)

```typescript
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
| Bitcoin   | `-`      | -       |

---

## API Reference — JSON-RPC Methods

### Wallet Operations (no RPC needed)

| Method | Params | Returns | Notes |
|--------|--------|---------|-------|
| `eth_requestAccounts` | `[]` | `string[]` | Connect + get accounts |
| `eth_accounts` | `[]` | `string[]` | Get connected accounts |
| `personal_sign` | `[message, account]` | `string` | EIP-191. **message first, account second** |
| `eth_signTypedData` | `[account, typedDataJSON]` | `string` | EIP-712 |
| `eth_signTypedData_v4` | `[account, typedDataJSON]` | `string` | EIP-712 v4 |
| `eth_sendTransaction` | `[{to, value, data}]` | `string` | Returns tx hash. `from` optional |

### Network (no RPC needed)

| Method | Returns | Notes |
|--------|---------|-------|
| `eth_chainId` | `string` (hex) | Current chain |
| `net_version` | `string` (decimal) | Network version |
| `wallet_switchEthereumChain` | `null` | Params: `[{chainId: '0xHEX'}]` |

### Read Operations (RPC REQUIRED — will error without `rpcs` config)

| Method | Description |
|--------|-------------|
| `eth_blockNumber` | Latest block number |
| `eth_gasPrice` | Current gas price |
| `eth_getBalance` | Account balance |
| `eth_getTransactionCount` | Account nonce |
| `eth_getCode` | Contract bytecode |
| `eth_call` | Read-only contract call |
| `eth_estimateGas` | Estimate gas for tx |
| `eth_getLogs` | Query event logs |
| `eth_getBlockByNumber` / `eth_getBlockByHash` | Block data |
| `eth_getTransactionByHash` | Transaction details |
| `eth_getTransactionReceipt` | Transaction receipt |

---

## Provider Methods

```typescript
// Main EIP-1193 method
provider.request({ method: string, params?: any[] }): Promise<any>

// Events
provider.on(event: string, listener: (...args: any[]) => void): void
provider.removeListener(event: string, listener: Function): void

// XO-specific
provider.getClient(): Promise<Client>
provider.getAvailableCurrencies(): Promise<Currency[]>
```

**Events:** `'accountsChanged'` → `(accounts: string[])`, `'chainChanged'` → `(chainId: string)`, `'connect'` → `({ chainId: string })`

**Types:**
```typescript
interface Client { _id: string; alias: string; image: string; currencies: Currency[] }
interface Currency { id: string; address: string; chainId?: string }
// Currency IDs follow pattern: "ethereum.mainnet.native.eth"
```

---

## Core Usage Patterns

### Connect Wallet

```typescript
const accounts = await provider.request({ method: 'eth_requestAccounts' });
const account = accounts[0];
```

### Sign Message (EIP-191)

```typescript
// ⚠️ Param order: message FIRST, account SECOND
const signature = await provider.request({
  method: 'personal_sign',
  params: [message, account]
});
```

### Sign Typed Data (EIP-712)

```typescript
const signature = await provider.request({
  method: 'eth_signTypedData_v4',
  params: [account, JSON.stringify(typedData)]
});
```

### Send Transaction

```typescript
const txHash = await provider.request({
  method: 'eth_sendTransaction',
  params: [{
    to: '0xRecipientAddress',
    value: ethers.utils.parseEther('0.01').toHexString(),
    data: '0x',
  }]
});
```

### Switch Network

```typescript
await provider.request({
  method: 'wallet_switchEthereumChain',
  params: [{ chainId: '0x89' }]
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

### Get Client Info

```typescript
const client = await provider.getClient();
const currencies = await provider.getAvailableCurrencies();
// Filter by chain: currencies.find(c => c.id === 'ethereum.mainnet.native.eth')
```

---

## Error Handling

All `provider.request()` calls can throw. Handle user rejections and RPC errors:

```typescript
try {
  const accounts = await provider.request({ method: 'eth_requestAccounts' });
} catch (error: any) {
  if (error.code === 4001) {
    // User rejected the connection request
    console.log('User declined');
  } else if (error.code === 4902) {
    // Chain not added to wallet
    console.log('Chain not supported');
  } else {
    console.error('Provider error:', error.message);
  }
}
```

Common error codes (EIP-1193):
- `4001` — User rejected request
- `4100` — Unauthorized
- `4200` — Unsupported method
- `4900` — Disconnected
- `4901` — Chain disconnected
- `4902` — Chain not recognized

---

## ethers.js v5 Integration

**IMPORTANT: xo-connect requires ethers v5 (`^5.7.2`). Do NOT use ethers v6.**

### Signing (no RPC needed)

```typescript
import { ethers } from 'ethers';
import { XOConnectProvider } from 'xo-connect';

const xoProvider = new XOConnectProvider();
const web3Provider = new ethers.providers.Web3Provider(xoProvider);

await xoProvider.request({ method: 'eth_requestAccounts' });
const signer = web3Provider.getSigner();
const address = await signer.getAddress();
const signature = await signer.signMessage('Hello');
const tx = await signer.sendTransaction({
  to: '0xRecipient',
  value: ethers.utils.parseEther('0.01'),
});
```

### Read operations (RPC required)

```typescript
const xoProvider = new XOConnectProvider({
  rpcs: { '0x1': 'https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY' },
});
const web3Provider = new ethers.providers.Web3Provider(xoProvider);
const balance = await web3Provider.getBalance(address);
```

### Contract reads (RPC required)

```typescript
const erc20 = new ethers.Contract(tokenAddress, ['function balanceOf(address) view returns (uint256)'], web3Provider);
const balance = await erc20.balanceOf(address);
```

---

## XOConnect Singleton (Low-Level API)

For direct wallet communication without the EIP-1193 provider wrapper:

```typescript
import { XOConnect, Method } from 'xo-connect';

const { id, client } = await XOConnect.connect();

const requestId = XOConnect.sendRequest({
  method: Method.personalSign,
  data: 'Sign this message',
  currency: 'ETH',
  onSuccess: (response) => console.log('Signed:', response),
  onCancel: () => console.log('User cancelled'),
});

XOConnect.cancelRequest(requestId);          // Abort pending request
const currentClient = await XOConnect.getClient(); // Client | null
XOConnect.disconnect();                       // End session
```

**Method enum:** `connect`, `personalSign`, `transactionSign`, `typedDataSign`, `available`

---

## React Integration Notes

- **Do NOT instantiate provider at module scope** — breaks React StrictMode and SSR. Use `useRef`:
  ```typescript
  const providerRef = useRef(new XOConnectProvider());
  ```
- **Always clean up event listeners** in `useEffect` return function
- **SSR guard** (Next.js): wrap provider creation in `typeof window !== 'undefined'` check or use `dynamic()` import with `ssr: false`

---

## Resources

- **Docs:** https://xo-connect.xolabs.io/
- **npm:** https://www.npmjs.com/package/xo-connect
- **Source:** https://bitbucket.org/mellowwallet/xo-connect
- **ethers.js v5 docs:** https://docs.ethers.org/v5/
