# base-dapp-tutorials

---
#### **5. `base-testnet-faucet`**
```javascript
const { ethers } = require("ethers");

const faucetAddress = "0x..."; // Replace with your faucet contract
const provider = new ethers.providers.JsonRpcProvider("https://goerli.base.org");

async function requestTokens(address) {
    // Add faucet logic here
    console.log(`Requesting tokens for ${address}`);
}
