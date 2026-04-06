---
name: xo-connect
description: >
  Integrate XO wallet into web applications using xo-connect (EIP-1193 provider).
  Use when building dApps that need XO wallet connectivity: connect wallets, sign
  messages (EIP-191/EIP-712), send transactions, switch chains, query balances.
  Covers installation, configuration, ethers.js integration, and all supported
  JSON-RPC methods. Multi-chain: Ethereum, Polygon, Arbitrum, Optimism, BSC, Avalanche.
---

# XO Connect Skill — XO Wallet Integration for Web Apps

Integrate [XO Connect](https://xo-connect.xolabs.io/) into web applications. XO Connect is an EIP-1193 compatible provider that connects dApps to XO wallets for blockchain interactions.

**Current version:** 2.1.4

## When to Use This Skill

- User wants to connect a web app to XO wallet
- User asks about XO Connect, XO wallet, or xo-connect package
- Building a dApp that needs wallet connection, signing, or transactions via XO
- Integrating XO wallet with ethers.js

---

## Installation

```bash
npm install xo-connect
# or
yarn add xo-connect
```

**Peer dependencies** (install if not already present):
- `ethers` ^5.7.2
- `uuid` ^11.0.5

---

## Configuration

### Minimal Setup (no RPC needed)

Works for: wallet connection, message signing, transaction sending.

```typescript
import { XOConnectProvider } from 'xo-connect';

const provider = new XOConnectProvider();
```

### Full Setup (with RPC for read operations)

Required for: `eth_getBalance`, `eth_call`, `eth_estimateGas`, contract reads, logs, block/tx queries.

```typescript
import { XOConnectProvider } from 'xo-connect';

const provider = new XOConnectProvider({
  rpcs: {
    '0x1': 'https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY',     // Ethereum
    '0x89': 'https://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY', // Polygon
    '0xa4b1': 'https://arb-mainnet.g.alchemy.com/v2/YOUR_KEY',   // Arbitrum
    '0xa': 'https://opt-mainnet.g.alchemy.com/v2/YOUR_KEY',      // Optimism
    '0x38': 'https://bsc-dataseed.binance.org',                   // BSC
    '0xa86a': 'https://api.avax.network/ext/bc/C/rpc',            // Avalanche
  },
  defaultChainId: '0x1',  // Ethereum Mainnet
  debug: false,            // Enable built-in debug panel
});
```

### Supported Chain IDs (hex)

| Chain        | ID       |
|-------------|----------|
| Ethereum    | `0x1`    |
| Polygon     | `0x89`   |
| Arbitrum    | `0xa4b1` |
| Optimism    | `0xa`    |
| BSC         | `0x38`   |
| Avalanche   | `0xa86a` |

---

## Core Usage Patterns

### 1. Connect Wallet

```typescript
const accounts = await provider.request({
  method: 'eth_requestAccounts'
});
const account = accounts[0];
console.log('Connected:', account);
```

### 2. Sign a Message (EIP-191 — personal_sign)

```typescript
const message = 'Hello from my dApp';
const signature = await provider.request({
  method: 'personal_sign',
  params: [message, account]
});
```

### 3. Sign Typed Data (EIP-712)

```typescript
const typedData = {
  types: {
    EIP712Domain: [
      { name: 'name', type: 'string' },
      { name: 'version', type: 'string' },
      { name: 'chainId', type: 'uint256' },
    ],
    Message: [
      { name: 'content', type: 'string' },
    ],
  },
  primaryType: 'Message',
  domain: { name: 'MyDApp', version: '1', chainId: 1 },
  message: { content: 'Sign this typed data' },
};

const signature = await provider.request({
  method: 'eth_signTypedData_v4',
  params: [account, JSON.stringify(typedData)]
});
```

### 4. Send Transaction

```typescript
const txHash = await provider.request({
  method: 'eth_sendTransaction',
  params: [{
    from: account,
    to: '0xRecipientAddress',
    value: '0x' + (0.01e18).toString(16), // 0.01 ETH in wei (hex)
    data: '0x',
  }]
});
```

### 5. Switch Network

```typescript
await provider.request({
  method: 'wallet_switchEthereumChain',
  params: [{ chainId: '0x89' }] // Switch to Polygon
});

const chainId = await provider.request({ method: 'eth_chainId' });
```

### 6. Get Balance (requires RPC)

```typescript
const balance = await provider.request({
  method: 'eth_getBalance',
  params: [account, 'latest']
});
```

### 7. Listen to Events

```typescript
provider.on('accountsChanged', (accounts: string[]) => {
  if (accounts.length === 0) {
    console.log('Disconnected');
  } else {
    console.log('Account changed:', accounts[0]);
  }
});

provider.on('chainChanged', (chainId: string) => {
  console.log('Network changed to:', chainId);
});

provider.on('connect', ({ chainId }: { chainId: string }) => {
  console.log('Connected to chain:', chainId);
});
```

### 8. Get Client Info

```typescript
const client = await provider.getClient();
// client: { _id: string, alias: string, image: string, currencies: Currency[] }

const currencies = await provider.getAvailableCurrencies();
// currencies: { id: string, address: string, chainId?: string }[]
```

---

## ethers.js Integration

### Basic (signing only — no RPC needed)

```typescript
import { ethers } from 'ethers';
import { XOConnectProvider } from 'xo-connect';

const xoProvider = new XOConnectProvider();
const web3Provider = new ethers.providers.Web3Provider(xoProvider);

// Connect
await xoProvider.request({ method: 'eth_requestAccounts' });

// Get signer
const signer = web3Provider.getSigner();
const address = await signer.getAddress();

// Sign message
const signature = await signer.signMessage('Hello');

// Send transaction
const tx = await signer.sendTransaction({
  to: '0xRecipient',
  value: ethers.utils.parseEther('0.01'),
});
```

### Full (with read operations — RPC required)

```typescript
const xoProvider = new XOConnectProvider({
  rpcs: { '0x1': 'https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY' },
});
const web3Provider = new ethers.providers.Web3Provider(xoProvider);

// Now balance queries work
const balance = await web3Provider.getBalance(address);
```

---

## XOConnect Singleton (Low-Level API)

For direct wallet communication without the EIP-1193 provider wrapper:

```typescript
import { XOConnect, Method } from 'xo-connect';

// Connect
const { id, client } = await XOConnect.connect();

// Send a signing request
const requestId = XOConnect.sendRequest({
  method: Method.personalSign,
  data: 'Sign this message',
  currency: 'ETH',
  onSuccess: (response) => console.log('Signed:', response),
  onCancel: () => console.log('User cancelled'),
});

// Cancel a pending request
XOConnect.cancelRequest(requestId);

// Get connected client
const client = await XOConnect.getClient(); // Client | null

// Disconnect
XOConnect.disconnect();
```

### Method Enum

```typescript
enum Method {
  connect = "connect",
  personalSign = "personalSign",
  transactionSign = "transactionSign",
  typedDataSign = "typedDataSign",
  available = "available",
}
```

---

## TypeScript Types

```typescript
interface Client {
  _id: string;
  alias: string;
  image: string;
  currencies: Currency[];
}

interface Currency {
  id: string;
  address: string;
  chainId?: string;
}
```

---

## API Reference — All Supported JSON-RPC Methods

### Wallet Operations (no RPC needed)

| Method                         | Returns        | Description                     |
|-------------------------------|----------------|---------------------------------|
| `eth_requestAccounts`          | `string[]`     | Connect and get accounts        |
| `eth_accounts`                 | `string[]`     | Get connected accounts          |
| `personal_sign`                | `string`       | Sign message (EIP-191)          |
| `eth_signTypedData`            | `string`       | Sign typed data (EIP-712)       |
| `eth_signTypedData_v4`         | `string`       | Sign typed data v4 (EIP-712)    |
| `eth_sendTransaction`          | `string`       | Send tx, returns tx hash        |

### Network (no RPC needed)

| Method                         | Returns        | Description                     |
|-------------------------------|----------------|---------------------------------|
| `eth_chainId`                  | `string` (hex) | Current chain ID                |
| `net_version`                  | `string` (dec) | Network version                 |
| `wallet_switchEthereumChain`   | `null`         | Switch active chain             |

### Read Operations (RPC required)

| Method                         | Description                  |
|-------------------------------|------------------------------|
| `eth_blockNumber`              | Latest block number          |
| `eth_gasPrice`                 | Current gas price            |
| `eth_getBalance`               | Account balance              |
| `eth_getTransactionCount`      | Account nonce                |
| `eth_getCode`                  | Contract bytecode            |
| `eth_call`                     | Read-only contract call      |
| `eth_estimateGas`              | Estimate gas for tx          |
| `eth_getLogs`                   | Query event logs             |
| `eth_getBlockByNumber`         | Block by number              |
| `eth_getBlockByHash`           | Block by hash                |
| `eth_getTransactionByHash`     | Transaction details          |
| `eth_getTransactionReceipt`    | Transaction receipt          |

---

## Complete React Example

```tsx
import { useEffect, useState } from 'react';
import { XOConnectProvider } from 'xo-connect';

const provider = new XOConnectProvider({ debug: true });

export default function App() {
  const [account, setAccount] = useState<string | null>(null);
  const [chainId, setChainId] = useState<string>('');

  useEffect(() => {
    provider.on('accountsChanged', (accounts: string[]) => {
      setAccount(accounts[0] ?? null);
    });
    provider.on('chainChanged', (id: string) => {
      setChainId(id);
    });
  }, []);

  const connect = async () => {
    const accounts = await provider.request({ method: 'eth_requestAccounts' });
    setAccount(accounts[0]);
    const chain = await provider.request({ method: 'eth_chainId' });
    setChainId(chain);
  };

  const sign = async () => {
    if (!account) return;
    const sig = await provider.request({
      method: 'personal_sign',
      params: ['Hello from XO Connect!', account],
    });
    console.log('Signature:', sig);
  };

  if (!account) {
    return <button onClick={connect}>Connect XO Wallet</button>;
  }

  return (
    <div>
      <p>Account: {account}</p>
      <p>Chain: {chainId}</p>
      <button onClick={sign}>Sign Message</button>
    </div>
  );
}
```

---

## Resources

- **Docs:** https://xo-connect.xolabs.io/
- **npm:** https://www.npmjs.com/package/xo-connect
- **Source:** https://bitbucket.org/mellowwallet/xo-connect
- **ethers.js docs:** https://docs.ethers.org/v5/
