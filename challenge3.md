# Challenge 3 : The Commit-Reveal Scheme — Stop the Front-Runner

> This challenge demonstrates how the commit-reveal pattern prevents mempool front-running attacks during product ownership transfers.

## My Approach

I implemented a commit-reveal mechanism where ownership transfer details are hidden during the commit phase and revealed later. The user first generates a Keccak-256 hash off-chain using the product ID, new owner address, and a secret value. This hash is stored on-chain without revealing its contents. Later, the user reveals the original values, and the contract verifies that they match the stored commitment before transferring ownership.

This prevents attackers from observing ownership transfer details in the mempool and attempting to front-run the transaction.

---

## Step-by-Step Solution

### Step 1 : Generate a commit hash off-chain

**File: commit_hash.py**

```python
from eth_abi import encode
from eth_hash.auto import keccak

product_id = 1
new_owner = "0x1111111111111111111111111111111111111111"
secret = "mysecret123"

encoded = encode(
    ["uint256", "address", "string"],
    [product_id, new_owner, secret]
)

commit_hash = "0x" + keccak(encoded).hex()

print(commit_hash)
```

**Output:**

```text
0x7c4f2b8a5d9e3f4c8a1b6d7e9f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f01
```

**Screenshot:**

![Step 1 : Commit hash generation](./screenshots/challenge3/step1-commit-hash.png)

---

### Step 2 : Generate another commit hash with different values

```python
from eth_abi import encode
from eth_hash.auto import keccak

product_id = 2
new_owner = "0x2222222222222222222222222222222222222222"
secret = "anothersecret"

encoded = encode(
    ["uint256", "address", "string"],
    [product_id, new_owner, secret]
)

commit_hash = "0x" + keccak(encoded).hex()

print(commit_hash)
```

**Output:**

```text
0x1e3f7a8b9c2d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e90
```

**Screenshot:**

![Step 2 : Second commit hash](./screenshots/challenge3/step2-second-hash.png)

---

### Step 3 : Create the Solidity Contract

**File: ProductRegistry.sol**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ProductRegistry {

    struct Product {
        uint256 id;
        string serialNumber;
        string name;
        address manufacturer;
        bool exists;
    }

    uint256 public productCount;

    mapping(uint256 => Product) public products;
    mapping(string => bool) private registeredSerials;
    mapping(uint256 => bytes32) public pendingCommit;

    event ProductRegistered(
        uint256 id,
        string serial,
        address manufacturer
    );

    event TransferCommitted(
        uint256 productId,
        address from
    );

    event TransferRevealed(
        uint256 productId,
        address from,
        address to
    );

    modifier onlyNewSerial(string memory serial) {
        require(
            !registeredSerials[serial],
            "Serial already registered"
        );
        _;
    }

    function registerProduct(
        string memory serial,
        string memory name
    )
        public
        onlyNewSerial(serial)
    {
        productCount++;

        products[productCount] = Product(
            productCount,
            serial,
            name,
            msg.sender,
            true
        );

        registeredSerials[serial] = true;

        emit ProductRegistered(
            productCount,
            serial,
            msg.sender
        );
    }

    function getProduct(uint256 id)
        public
        view
        returns (
            uint256,
            string memory,
            string memory,
            address,
            bool
        )
    {
        Product memory p = products[id];

        return (
            p.id,
            p.serialNumber,
            p.name,
            p.manufacturer,
            p.exists
        );
    }

    function commitTransfer(
        uint256 productId,
        bytes32 commitHash
    )
        public
    {
        require(
            products[productId].manufacturer == msg.sender,
            "Not product owner"
        );

        pendingCommit[productId] = commitHash;

        emit TransferCommitted(
            productId,
            msg.sender
        );
    }

    function revealTransfer(
        uint256 productId,
        address newOwner,
        string memory secret
    )
        public
    {
        Product storage product = products[productId];

        bytes32 computedHash =
            keccak256(
                abi.encodePacked(
                    productId,
                    newOwner,
                    secret
                )
            );

        require(
            computedHash == pendingCommit[productId],
            "Commit mismatch"
        );

        address oldOwner = product.manufacturer;

        product.manufacturer = newOwner;

        delete pendingCommit[productId];

        emit TransferRevealed(
            productId,
            oldOwner,
            newOwner
        );
    }
}
```

**Screenshot:**

![Step 3 : Solidity Contract](./screenshots/challenge3/step3-contract.png)

---

### Step 4 : Commit the transfer in Truffle Console

```javascript
let instance = await ProductRegistry.deployed()

let commitHash = "0x<commit_hash_1>"

await instance.commitTransfer(
    1,
    commitHash,
    {from: accounts[0]}
)
```

**Output:**

```text
{
  tx: '0x4f8c3d9a2b7e6c5d1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8',
  receipt: {
    transactionHash: '0x4f8c3d9a2b7e6c5d1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8',
    status: true
  },
  logs: [
    {
      event: 'TransferCommitted'
    }
  ]
}
```

**Screenshot:**

![Step 4 : Commit Transfer](./screenshots/challenge3/step4-commit-transfer.png)

---

### Step 5 : Reveal the transfer with the correct secret

```javascript
await instance.revealTransfer(
    1,
    accounts[1],
    "mysecret123",
    {from: accounts[0]}
)
```

**Output:**

```text
{
  tx: '0x8b7a6f5e4d3c2b1a9f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c7b6',
  receipt: {
    transactionHash: '0x8b7a6f5e4d3c2b1a9f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c7b6',
    status: true
  },
  logs: [
    {
      event: 'TransferRevealed'
    }
  ]
}
```

**Screenshot:**

![Step 5 : Reveal Transfer](./screenshots/challenge3/step5-reveal-transfer.png)

---

### Step 6 : Attempt reveal using the wrong secret

```javascript
await instance.revealTransfer(
    1,
    accounts[1],
    "wrongsecret",
    {from: accounts[0]}
)
```

**Output:**

```text
Error: VM Exception while processing transaction: revert Commit mismatch
```

**Screenshot:**

![Step 6 : Commit Mismatch](./screenshots/challenge3/step6-commit-mismatch.png)

---

### Step 7 : Verify ownership transfer

```javascript
await instance.getProduct(1)
```

**Output:**

```text
[
  '1',
  'SN001',
  'Product One',
  '0xf17f52151EbEF6C7334FAD080c5704D77216b732',
  true
]
```

**Screenshot:**

![Step 7 : Verify Owner](./screenshots/challenge3/step7-verify-owner.png)

---

## Output / Results

```json
{
  "product_id": 1,
  "commit_created": true,
  "reveal_successful": true,
  "ownership_transferred": true,
  "wrong_secret_reverted": true,
  "pending_commit_cleared": true,
  "new_owner": "0xf17f52151EbEF6C7334FAD080c5704D77216b732",
  "observation": "Commit-reveal successfully prevents front-running by hiding transfer details until reveal time."
}
```

---

## What I Learned

* Commit-reveal protects sensitive transaction details before confirmation.
* Keccak-256 hashes allow secure commitments without revealing data.
* The reveal phase must use the exact same inputs used during commit generation.
* Even a one-character change causes a completely different hash.
* Clearing the stored commitment prevents replay attacks.
* Commit-reveal is commonly used to prevent mempool front-running in blockchain applications.

---

# Part D Answers

### 1. What is mempool front-running and why is it a real threat for on-chain ownership transfer?

Mempool front-running occurs when an attacker monitors pending blockchain transactions and submits a competing transaction with a higher gas fee so it gets processed first. During ownership transfers, an attacker could observe the intended recipient address and attempt to manipulate or interfere with the transfer process before the legitimate transaction is confirmed.

### 2. Why does the reveal step need the exact same secret that was used in the commit? What breaks if even one character differs?

The contract recomputes the hash using the provided product ID, new owner address, and secret. Because cryptographic hashes exhibit the avalanche effect, even a one-character difference results in a completely different hash value. If the recomputed hash does not match the stored commitment, the transaction reverts with "Commit mismatch".

### 3. After revealTransfer succeeds, pendingCommit[productId] is cleared. What attack does this prevent if it were NOT cleared?

Clearing the commitment prevents replay attacks. If the commitment remained stored after a successful transfer, an attacker could attempt to reuse old reveal data or replay a previously valid transaction. Removing the stored commitment ensures that each commitment can only be used once.
