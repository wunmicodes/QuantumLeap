# QuantumLeap Token Contract

A time-hopping energy token smart contract built on Stacks blockchain with a temporal flux management system.

## Overview

QuantumLeap (QLEP) is a fungible token with unique temporal mechanics. The contract introduces time-based constraints and features including transfer cooldowns, stasis chambers for token locking, and temporal mission coordination.

## Token Details

- **Name**: QuantumLeap
- **Symbol**: QLEP
- **Max Supply**: 88,000,000,000 tokens
- **Standard**: Fungible Token (SIP-010 compatible)

## Core Concepts

### Temporal Epochs

The contract operates on a temporal epoch system - a discrete time unit that governs all time-based mechanics. Epochs must be manually advanced using the `advance-temporal-epoch` function.

### Key Features

1. **Transfer Cooldowns**: Mandatory 10-epoch waiting period between transfers
2. **Stasis Chambers**: Lock tokens for a specified duration
3. **Temporal Missions**: Propose and coordinate time-limited missions

## Functions

### Public Functions

#### `advance-temporal-epoch`
Increments the current temporal epoch by 1.
```clarity
(advance-temporal-epoch)
```
**Returns**: Current epoch number

---

#### `quantum-transfer`
Transfer tokens with cooldown enforcement.
```clarity
(quantum-transfer (amount uint) (destination principal))
```
**Parameters**:
- `amount`: Number of tokens to transfer
- `destination`: Recipient's principal address

**Restrictions**:
- 10-epoch cooldown between transfers per sender
- Standard token balance requirements

**Error Codes**:
- `ERR-TEMPORAL-LOCK (102)`: Transfer attempted before cooldown expires

---

#### `enter-stasis-chamber`
Lock tokens for a specified number of epochs.
```clarity
(enter-stasis-chamber (energy-amount uint) (freeze-duration uint))
```
**Parameters**:
- `energy-amount`: Number of tokens to lock
- `freeze-duration`: Number of epochs to lock tokens

**Effect**: Tokens are transferred to the contract and locked until the thaw epoch is reached.

---

#### `exit-stasis-chamber`
Withdraw tokens from stasis after the lock period expires.
```clarity
(exit-stasis-chamber)
```
**Requirements**:
- Current epoch must be >= thaw epoch
- User must have tokens in stasis

**Error Codes**:
- `111`: No stasis record found
- `112`: Thaw epoch not yet reached

---

#### `propose-temporal-mission`
Create a new temporal mission with a deadline.
```clarity
(propose-temporal-mission (mission-briefing (string-utf8 200)) (preparation-period uint))
```
**Parameters**:
- `mission-briefing`: Description of the mission (max 200 characters)
- `preparation-period`: Number of epochs until mission departure

**Returns**: Mission ID

**Mission Data Includes**:
- Time lord (proposer)
- Launch epoch and departure epoch
- Supporter/opposer counts
- Active status

---

#### `join-temporal-mission`
Join an active temporal mission before its departure epoch.
```clarity
(join-temporal-mission (mission-id uint))
```
**Parameters**:
- `mission-id`: ID of the mission to join

**Requirements**:
- Mission must exist
- Current epoch must be before departure epoch

**Error Codes**:
- `113`: Mission not found
- `114`: Mission departure epoch has passed

---

### Read-Only Functions

#### `get-temporal-epoch`
Returns the current temporal epoch.
```clarity
(get-temporal-epoch)
```

## Data Structures

### Maps

**jump-last-epoch**
Tracks the last epoch when each principal made a transfer.
```clarity
{principal => {last-jump-epoch: uint}}
```

**stasis-chamber**
Stores locked token information for each principal.
```clarity
{principal => {
  energy-amount: uint,
  freeze-epoch: uint,
  thaw-epoch: uint
}}
```

**temporal-missions**
Stores mission details indexed by mission ID.
```clarity
{{mission-id: uint} => {
  time-lord: principal,
  mission-briefing: string-utf8,
  supporters: uint,
  opposers: uint,
  is-active: bool,
  launch-epoch: uint,
  departure-epoch: uint
}}
```

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | ERR-MASTER-ONLY | Action restricted to chrono-master |
| 101 | ERR-ENERGY-DRAINED | Insufficient token balance |
| 102 | ERR-TEMPORAL-LOCK | Transfer cooldown active |
| 111 | - | No stasis chamber record found |
| 112 | - | Stasis thaw epoch not reached |
| 113 | - | Temporal mission not found |
| 114 | - | Mission departure epoch passed |

## Usage Examples

### Basic Token Transfer
```clarity
;; Transfer 1000 tokens to another address
(quantum-transfer u1000 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

### Locking Tokens in Stasis
```clarity
;; Lock 5000 tokens for 20 epochs
(enter-stasis-chamber u5000 u20)

;; After 20 epochs have passed...
(exit-stasis-chamber)
```

### Creating and Joining Missions
```clarity
;; Propose a mission with 15 epoch preparation period
(propose-temporal-mission u"Explore the quantum realm" u15)

;; Join mission #0
(join-temporal-mission u0)
```

## Important Notes

1. **Manual Epoch Management**: Epochs do not advance automatically. The `advance-temporal-epoch` function must be called to progress time.

2. **Transfer Restrictions**: The 10-epoch cooldown applies to the sender, not the recipient. Plan transfers accordingly.

3. **Stasis Lock**: Once tokens enter stasis, they cannot be withdrawn early. Ensure you set the correct freeze duration.

4. **Mission Participation**: The current implementation of `join-temporal-mission` requires additional logic to be implemented for voting/support mechanisms.

## Security Considerations

- The `CHRONO-MASTER` constant is set to `tx-sender` at deployment
- Standard fungible token transfer protections apply
- Temporal locks prevent rapid token movements
- Stasis chambers are individual and cannot be transferred

## Development Status

This contract includes placeholder logic for temporal missions that may require additional implementation for complete functionality.