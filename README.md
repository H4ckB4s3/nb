# Namebase Wallet CLI – Command Reference

A practical reference for the Namebase Wallet console on Ubuntu, covering wallet management, HNS transactions, Handshake name auctions, bid repair and blockchain information.

> **Security warning:** Never share your mnemonic, private keys, wallet passphrases or API keys. Always back up your wallet before performing recovery operations.

## Table of Contents

1. [General Help](#1-general-help)
2. [Wallet Management](#2-wallet-management)
3. [Balance and Addresses](#3-balance-and-addresses)
4. [Transactions](#4-transactions)
5. [Blockchain and Network](#5-blockchain-and-network)
6. [Handshake Names](#6-handshake-names)
7. [Handshake Auctions and Bids](#7-handshake-auctions-and-bids)
8. [Signing and Advanced Transactions](#8-signing-and-advanced-transactions)
9. [Bid Troubleshooting Workflow](#9-bid-troubleshooting-workflow)
10. [Ubuntu Process Management](#10-ubuntu-process-management)
11. [Restart AppImage](#11-restart-appimage)
12. [Quick Command Reference](#12-quick-command-reference)

---

## 1. General Help

Display all available console commands:

```text
help
```

---

## 2. Wallet Management

### Create a wallet

```text
createwallet <name> [mnemonic|xpub|xpriv] [passphrase]
```

Creates a new wallet.

Examples:

```text
createwallet primary
createwallet backup
```

### Create a multisignature wallet

```text
createmultisigwallet <name> <m> [mnemonic|xpriv] <xpub1,xpub2,...> [passphrase]
```

Creates a multisignature wallet requiring `m` signatures.

### List wallets

```text
listwallets
```

Displays available wallets.

### Wallet information

```text
getwalletinfo
```

Displays information about the currently loaded wallet.

### Encrypt wallet

```text
encryptwallet <passphrase>
```

Encrypts the wallet with a passphrase.

### Unlock wallet

```text
walletpassphrase <passphrase> [timeout]
```

Unlocks the wallet for a specified timeout.

### Lock wallet

```text
walletlock
```

Locks the wallet.

---

## 3. Balance and Addresses

### Check balance

```text
getbalance
getbalance <address>
```

Displays the wallet balance or balance for a specific address.

### List unspent coins

```text
listunspent
```

Displays unspent transaction outputs (UTXOs).

### Generate a new address

```text
getnewaddress
```

Generates a new receiving address.

### Get receiving address

```text
getreceiveaddress
```

Returns the wallet's receiving address.

### List addresses

```text
listaddresses
```

Lists wallet addresses.

---

## 4. Transactions

### List transactions

```text
listtransactions [count] [offset]
```

Displays wallet transaction history.

Example:

```text
listtransactions 50 0
```

### Send HNS

```text
sendtoaddress <address> <amount-HNS>
```

Sends HNS to an address.

Example:

```text
sendtoaddress hs1... 10
```

### Send with optional fee subtraction

```text
sendnone <address> <amount-HNS> [subtractFee]
```

Sends HNS with an optional fee-subtraction parameter.

Check the implementation and transaction details before using this command.

---

## 5. Blockchain and Network

### Blockchain status

```text
getblockchaininfo
```

Displays blockchain synchronization information.

### Network status

```text
getnetworkinfo
```

Displays network and connection information.

### Rescan wallet

```text
rescanwallet [fromHeight]
```

Rescans the blockchain for wallet transactions.

Example:

```text
rescanwallet 100000
```

**Warning:** Rescanning can take considerable time. Check the starting height before running it.

---

## 6. Handshake Names

### List registered names

```text
getnames [limit] [cursor]
```

Lists names associated with the wallet.

Example:

```text
getnames 100
```

### Get name state

```text
getnamestate <name>
```

Displays the current blockchain state of a name.

Example:

```text
getnamestate example
```

---

## 7. Handshake Auctions and Bids

This section covers auction management, bid placement, revealing, redemption and bid recovery.

### List all bids

```text
getbids
```

Lists wallet bids.

### Get bids for a specific name

```text
getbids <name>
```

Example:

```text
getbids example
```

### Repair a bid

```text
repairbid <name> [value]
```

Attempts to repair missing or damaged bid information.

Examples:

```text
repairbid example
repairbid example 10
```

The optional value is the bid amount in HNS. Only supply it if you know the original bid value.

**Important:** Repairing a bid is not the same as revealing it. Verify the recovered bid details before proceeding.

### Open an auction

```text
sendopen <name>
```

Opens an auction for a name.

### Place a bid

```text
sendbid <name> <bid-HNS> <lockup-HNS>
```

Places a bid with a specified bid amount and lockup amount.

Example:

```text
sendbid example 10 20
```

### Reveal bids

```text
sendreveal
sendreveal <name>
```

Reveals bids during the reveal period.

Examples:

```text
sendreveal
sendreveal example
```

**Important:** Handshake auctions have a limited reveal window. Missing the reveal period can result in losing the locked funds.

### Redeem bids

```text
sendredeem
sendredeem <name>
```

Redeems eligible bids after the auction process.

### Register a name

```text
sendregister <name> [resource-JSON]
```

Registers a name after winning its auction.

### Update name records

```text
sendupdate <name> <resource-JSON>
```

Updates the resource records associated with a name.

### Renew a name

```text
sendrenew
sendrenew <name>
```

Renews a registered name.

### Transfer a name

```text
sendtransfer <name> <address>
```

Transfers a name to another Handshake address.

### Finalize a name

```text
sendfinalize <name>
```

Finalizes a name operation when required by its blockchain state.

---

## 8. Signing and Advanced Transactions

### Sign a message with a name

```text
signmessagewithname <name> <message>
```

Signs a message using the specified name's associated key.

Example:

```text
signmessagewithname example "Hello Handshake"
```

### Sign a partially signed transaction

```text
signtx <pstx-hex>
```

Signs a partially signed transaction (PSTX).

### Combine transactions

```text
combinetx [<pstx-hex>, <pstx-hex>, ...]
```

Combines multiple partially signed transactions.

### Broadcast transaction

```text
broadcasttx <pstx-hex>
```

Broadcasts a signed transaction to the network.

### Send multiple actions

```text
sendmany <action> <args>, <action> <args>, ...
```

Executes multiple actions in one command.

Check the required argument format for each action before using it.

---

## 9. Bid Troubleshooting Workflow

When a name bid appears stuck or unrevealed, use the following diagnostic commands.

### Step 1 – Check blockchain synchronization

```text
getblockchaininfo
```

### Step 2 – Check wallet status

```text
getwalletinfo
```

### Step 3 – List all bids

```text
getbids
```

### Step 4 – Inspect the affected name

```text
getnamestate example
getbids example
```

### Step 5 – Attempt bid repair if necessary

```text
repairbid example
```

If the original bid amount is known and the command requires it:

```text
repairbid example 10
```

### Step 6 – Verify the result

```text
getbids example
getnamestate example
```

**Important precautions:**

- Do not blindly submit another bid.
- Do not delete wallet data.
- Do not assume a repaired bid has been revealed.
- Verify the auction phase before submitting reveal transactions.
- Never guess the original bid value or nonce.

---

## 10. Ubuntu Process Management

These commands are executed in the Linux terminal, not the Namebase Wallet console.

### Find Namebase processes

```bash
ps aux | grep -i namebase
```

### Find wallet daemon processes

```bash
pgrep -af shd
```

### Stop the main Namebase application

```bash
pkill -f /usr/bin/namebase
```

### Check whether Namebase is still running

```bash
pgrep -af 'namebase|shd'
```

### Start Namebase again

```bash
/usr/bin/namebase
```

### Force-stop a specific process

First identify the PID:

```bash
ps aux | grep -i namebase
```

Then:

```bash
kill <PID>
```

If normal termination fails:

```bash
kill -9 <PID>
```

**Warning:** Avoid force-killing the wallet while it is writing data unless normal shutdown fails.

### Wallet data directory

```text
/home/$USER/.namebase/
```

Never delete this directory as a troubleshooting shortcut. It may contain wallet keys, bid information and blockchain data.

---

## 11. Restart AppImage 

Restart Namebase on Ubuntu Without Rebooting
1. Kill all Namebase processes

Open a terminal and run:

```bash
pkill -9 -f -i namebase
```

This forcefully terminates all processes whose command line contains namebase.

2. Check that everything is stopped

Run:

```bash
pgrep -af -i namebase
```

If no processes are returned, Namebase has been completely stopped.

3. Restart Namebase

Launch Namebase again from the Ubuntu application menu or using your usual startup command.

Note: This procedure does not delete your Namebase data or configuration.

## 12. Quick Command Reference

| Task | Command |
|---|---|
| Show all commands | `help` |
| Check balance | `getbalance` |
| List wallets | `listwallets` |
| Wallet information | `getwalletinfo` |
| Blockchain status | `getblockchaininfo` |
| Network status | `getnetworkinfo` |
| List transactions | `listtransactions` |
| List addresses | `listaddresses` |
| List names | `getnames` |
| List bids | `getbids` |
| Inspect name | `getnamestate <name>` |
| Repair bid | `repairbid <name>` |
| Open auction | `sendopen <name>` |
| Place bid | `sendbid <name> <bid> <lockup>` |
| Reveal bid | `sendreveal <name>` |
| Redeem bid | `sendredeem <name>` |
| Register name | `sendregister <name>` |
| Update name | `sendupdate <name> <JSON>` |
| Renew name | `sendrenew <name>` |
| Transfer name | `sendtransfer <name> <address>` |
| Finalize name | `sendfinalize <name>` |
| Rescan wallet | `rescanwallet` |
| Lock wallet | `walletlock` |
| Unlock wallet | `walletpassphrase` |

---

## Disclaimer

This documentation is based on the command list exposed by the installed Namebase Wallet console.

Command availability, argument formats and behavior may vary between versions.

Descriptions are practical interpretations of the available command names and syntax, not guarantees of undocumented behavior.

Always verify auction state, transaction details and wallet backups before performing irreversible blockchain operations.
