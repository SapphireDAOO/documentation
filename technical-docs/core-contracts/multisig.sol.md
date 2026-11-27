# MultiSig.sol

The MultiSig contract is a multisignature governance contract for privileged payment processor administration. It replaces a single-owner key with collective authorization across a defined signer set. It owns [PaymentProcessorStorage.sol](paymentprocessorstorage.sol.md), so every owner-only call in the system (pausing, operator and fee-signer changes, [OracleManager.sol](oraclemanager.sol.md) price feeds, [Sweeper.sol](sweeper.sol.md) sweeps, release times) must pass through this contract via propose → approve → execute. `MultiSig` itself is a valid call target too, for signer and threshold management.

Signer management and threshold updates are self-referential: `addSigner`, `removeSigner`, `updateThreshold`, and `cancelTransaction` are only callable by the MultiSig contract itself, so they can only be triggered as the executed result of a transaction proposed and approved against the MultiSig contract, going through the same flow as any other admin call.

The threshold tracks a majority of the current signer set, not a fixed number: `addSigner` and `removeSigner` each resync it to `floor(signerCount / 2) + 1` afterward, emitting `ThresholdUpdated` if that changes it. A threshold set manually via `updateThreshold` only holds until the signer set next changes.

For how an admin actually works through this day to day, see [Manage Admin Transactions](../../how-to-guide/manage-admin-transactions.md).

You can find the full code implementation [here](https://github.com/SapphireDAOO/payment-processor/blob/main/src/MultiSig.sol)

### State Variables

#### PROPOSED / APPROVED / EXECUTED / CANCELED

Numeric lifecycle codes used by `Transaction.status`, imported from `constants/MultiSig.sol`.

```solidity
uint8 constant PROPOSED = 1;
uint8 constant APPROVED = 2;
uint8 constant EXECUTED = 3;
uint8 constant CANCELED = 4;
```

#### MINIMUM\_SIGNERS

Minimum number of signers required at deployment.

```solidity
uint8 constant MINIMUM_SIGNERS = 2;
```

### Functions

#### constructor

Deploys the multisig with an initial signer set and approval threshold.

Reverts with `InsufficientSigners` if fewer than `MINIMUM_SIGNERS` are given, `InvalidSigner` if any is the zero address, or `AlreadyASigner` if the array repeats an address.

```solidity
constructor(address[] memory _initialSigners, uint256 _initialThreshold);
```

**Parameters**

|         Name         |     Type    |                                     Description                                    |
| :-------------------: | :---------: | :---------------------------------------------------------------------------------: |
|   `_initialSigners`   | `address[]` |          Distinct, non-zero addresses to register as signers (minimum 2).           |
| `_initialThreshold`   |  `uint256`  | Minimum approvals required for execution; must be at least a majority of `_initialSigners.length` and no more than that length. |

#### proposeTransaction

Proposes a new administrative transaction. Only callable by a registered signer. The proposer's approval is recorded immediately, so a fresh proposal starts with an `approvalCount` of 1. Reverts with `InvalidTarget` if `_target` is the zero address.

```solidity
function proposeTransaction(address _target, bytes calldata _data) external returns (bytes32 txHash);
```

**Parameters**

|   Name    |   Type    |                            Description                            |
| :-------: | :-------: | :-----------------------------------------------------------------: |
| `_target` | `address` | Contract to call, e.g. `PaymentProcessorStorage`, `OracleManager`, or this `MultiSig`. |
| `_data`   |  `bytes`  |             ABI-encoded admin function call.      |

**Returns**

|   Name   |   Type    |                        Description                       |
| :------: | :-------: | :---------------------------------------------------------: |
| `txHash` | `bytes32` | keccak256 hash of the transaction, used as its identifier. |

#### approveTransaction

Records the caller's approval for a `PROPOSED` or `APPROVED` transaction. Only callable by a registered signer who has not already approved. For a `PROPOSED` transaction, automatically transitions it to `APPROVED` (emitting `TransactionApproved`) once the approval count meets the threshold. Approving an already-`APPROVED` transaction simply adds to the count, which matters if a signer who approved earlier is later removed: a fresh approval from a current signer keeps `executeTransaction` viable.

```solidity
function approveTransaction(bytes32 _txHash) external;
```

**Parameters**

|   Name    |   Type    |                    Description                    |
| :-------: | :-------: | :--------------------------------------------------: |
| `_txHash` | `bytes32` | Identifier of the transaction to approve. |

#### executeTransaction

Executes a `PROPOSED` or `APPROVED` transaction by forwarding the encoded call to the target contract. Only callable by a registered signer.

The on-chain `approvalCount` is informational only; execution recounts from `_approvers`, so a removed signer's earlier approval never counts toward this call even if the stored count still includes it. `_approvers` must be strictly ascending by address (reverts `ApproversNotSorted` otherwise, which also rules out duplicates) and every entry must be a current signer who approved `_txHash` (reverts `InvalidApprover` naming the first one that isn't). Reverts with `TransactionNotApproved` if fewer than `threshold` approvers are supplied.

```solidity
function executeTransaction(bytes32 _txHash, address[] calldata _approvers) external returns (bytes memory);
```

**Parameters**

|   Name    |   Type    |                     Description                    |
| :-------: | :-------: | :---------------------------------------------------: |
| `_txHash` | `bytes32` | Identifier of the transaction to execute. |
| `_approvers` | `address[]` | At least `threshold` current signers who approved `_txHash`, sorted ascending by address. |

**Returns**

| Name |   Type   |                 Description                |
| :--: | :------: | :-------------------------------------------: |
|      | `bytes`  | The raw bytes returned by the target call. |

#### cancelTransaction

Cancels a `PROPOSED` or `APPROVED` transaction, preventing execution. Only callable by the multisig contract itself via an executed transaction.

```solidity
function cancelTransaction(bytes32 _txHash) external;
```

**Parameters**

|   Name    |   Type    |                  Description                 |
| :-------: | :-------: | :---------------------------------------------: |
| `_txHash` | `bytes32` | Identifier of the transaction to cancel. |

#### addSigner

Adds a new signer to the authorized set, then resyncs the threshold to a majority of the new signer count. Only callable by the multisig contract itself via an executed transaction. Reverts with `InvalidSigner` if `_signer` is the zero address.

```solidity
function addSigner(address _signer) external;
```

**Parameters**

|   Name    |   Type    |                     Description                    |
| :-------: | :-------: | :----------------------------------------------------: |
| `_signer` | `address` | Address to register; must be non-zero and not already a signer. |

#### removeSigner

Removes a signer from the authorized set, then resyncs the threshold to a majority of the new signer count. Only callable by the multisig contract itself via an executed transaction. Reverts if removal would leave fewer than `MINIMUM_SIGNERS`.

```solidity
function removeSigner(address _signer) external;
```

**Parameters**

|   Name    |   Type    |                Description               |
| :-------: | :-------: | :-----------------------------------------: |
| `_signer` | `address` | Address to deregister; must be a current signer. |

#### updateThreshold

Updates the minimum approval threshold. Only callable by the multisig contract itself via an executed transaction. The next `addSigner` or `removeSigner` resyncs the threshold to a majority of the signer count at that time, overriding whatever this call set.

```solidity
function updateThreshold(uint256 _newThreshold) external;
```

**Parameters**

|      Name       |   Type    |                              Description                             |
| :--------------: | :-------: | :---------------------------------------------------------------------: |
| `_newThreshold`  | `uint256` | New required approval count; must be at least a majority of the current signer count and no more than that count. |

#### getTransaction

Returns the full `Transaction` struct for a given hash.

```solidity
function getTransaction(bytes32 _txHash) external view returns (Transaction memory);
```

**Parameters**

|   Name    |   Type    |            Description           |
| :-------: | :-------: | :---------------------------------: |
| `_txHash` | `bytes32` | The transaction identifier. |

#### hasApproved

Returns whether a specific signer has approved a transaction.

```solidity
function hasApproved(bytes32 _txHash, address _signer) external view returns (bool);
```

**Parameters**

|   Name    |   Type    |               Description              |
| :-------: | :-------: | :----------------------------------------: |
| `_txHash` | `bytes32` |        The transaction identifier.      |
| `_signer` | `address` | The signer address to check. |

#### isSigner

Returns whether an address is a registered signer.

```solidity
function isSigner(address _account) external view returns (bool);
```

**Parameters**

|    Name    |   Type    |         Description        |
| :---------: | :-------: | :----------------------------: |
| `_account` | `address` | The address to check. |

#### getThreshold

Returns the current approval threshold.

```solidity
function getThreshold() external view returns (uint256);
```

#### getSignerCount

Returns the total number of registered signers.

```solidity
function getSignerCount() external view returns (uint256);
```

#### getNonce

Returns the current nonce value, equal to the total number of transactions proposed.

```solidity
function getNonce() external view returns (uint256);
```

### Structs

#### Transaction

Represents a proposed administrative transaction awaiting or having completed multisig approval.

```solidity
struct Transaction {
    address target;
    bytes data;
    uint256 nonce;
    uint8 status;
    uint256 approvalCount;
}
```

|      Field      |   Type    |                                       Description                                      |
| :---------------: | :-------: | :----------------------------------------------------------------------------------------: |
|     `target`     | `address` |                       Contract to call.                                |
|       `data`     |  `bytes`  |                            ABI-encoded admin function call.                                |
|      `nonce`     | `uint256` |                       Unique identifier preventing replay.                                |
|      `status`    |  `uint8`  | Current lifecycle state: `PROPOSED` (1), `APPROVED` (2), `EXECUTED` (3), or `CANCELED` (4). |
| `approvalCount`  | `uint256` |               Cumulative approval count; informational only, `executeTransaction` recounts from its `_approvers` argument.                        |

### Events

#### TransactionProposed

Emitted when a new transaction is proposed by a signer.

```solidity
event TransactionProposed(bytes32 indexed txHash, address indexed target, bytes data, uint256 nonce, address indexed proposer);
```

|    Name    |    Type   |                    Description                   |
| :---------: | :-------: | :--------------------------------------------------: |
|  `txHash`  | `bytes32` | The keccak256 hash identifying this transaction. |
|  `target`  | `address` |        The contract address called.   |
|    `data`  |  `bytes`  |              ABI-encoded calldata.                |
|   `nonce`  | `uint256` |             Unique proposal nonce.                |
| `proposer` | `address` |     Address of the signer who proposed.           |

#### ApprovalAdded

Emitted when a signer records their approval for a transaction.

```solidity
event ApprovalAdded(bytes32 indexed txHash, address indexed approver, uint256 approvalCount);
```

|      Name       |    Type   |                Description               |
| :---------------: | :-------: | :------------------------------------------: |
|     `txHash`     | `bytes32` |    The transaction hash that was approved.   |
|    `approver`    | `address` |          The signer who approved.            |
| `approvalCount`  | `uint256` |        The updated total approval count.     |

#### TransactionApproved

Emitted when a transaction accumulates enough approvals to reach `APPROVED` status.

```solidity
event TransactionApproved(bytes32 indexed txHash);
```

|   Name   |    Type   |                       Description                      |
| :-------: | :-------: | :--------------------------------------------------------: |
| `txHash` | `bytes32` | The transaction hash that reached the approval threshold. |

#### TransactionExecuted

Emitted when an approved transaction is executed.

```solidity
event TransactionExecuted(bytes32 indexed txHash, address indexed executor);
```

|    Name    |    Type   |                Description               |
| :---------: | :-------: | :------------------------------------------: |
|  `txHash`  | `bytes32` |    The transaction hash that was executed.   |
| `executor` | `address` | The signer who triggered execution.          |

#### TransactionCanceled

Emitted when a `PROPOSED` or `APPROVED` transaction is canceled via a multisig-executed transaction.

```solidity
event TransactionCanceled(bytes32 indexed txHash);
```

|   Name   |    Type   |             Description            |
| :-------: | :-------: | :-------------------------------------: |
| `txHash` | `bytes32` | The transaction hash that was canceled. |

#### SignerAdded

Emitted when a new signer is added (at deployment, or via a multisig-executed transaction).

```solidity
event SignerAdded(address indexed signer);
```

|   Name   |    Type   |             Description            |
| :-------: | :-------: | :------------------------------------: |
| `signer` | `address` | The address added as a signer. |

#### SignerRemoved

Emitted when a signer is removed via a multisig-executed transaction.

```solidity
event SignerRemoved(address indexed signer);
```

|   Name   |    Type   |               Description              |
| :-------: | :-------: | :----------------------------------------: |
| `signer` | `address` | The address removed from the signer set. |

#### ThresholdUpdated

Emitted when the approval threshold is updated via a multisig-executed transaction.

```solidity
event ThresholdUpdated(uint256 oldThreshold, uint256 newThreshold);
```

|      Name       |    Type   |             Description            |
| :---------------: | :-------: | :------------------------------------: |
| `oldThreshold`   | `uint256` |      The previous threshold value.     |
| `newThreshold`   | `uint256` |          The new threshold value.      |

### Errors

| Error | Description |
| :----: | :----------: |
| `NotSigner()` | Thrown when the caller is not a registered signer. |
| `NotSelf()` | Thrown when the caller is not the multisig contract itself. |
| `TransactionDoesNotExist()` | Thrown when the referenced transaction hash does not exist. |
| `TransactionNotProposedOrApproved()` | Thrown when approval or execution is attempted on a transaction that is not `PROPOSED` or `APPROVED` (already executed or canceled). |
| `TransactionNotApproved()` | Thrown when execution is attempted with fewer than `threshold` valid approvers. |
| `AlreadyApprovedByThisSigner()` | Thrown when a signer attempts to approve a transaction they have already approved. |
| `ThresholdCannotBeZero()` | Thrown when a threshold update of zero is attempted. |
| `InvalidThreshold()` | Thrown when a provided threshold is below a majority of the signer count, exceeds it, or is otherwise invalid. |
| `InvalidTarget()` | Thrown when the target address is the zero address. |
| `SignerCountBelowThreshold()` | Thrown when `updateThreshold` is given a new threshold above the current signer count. |
| `AlreadyASigner()` | Thrown when the provided address is already a registered signer. |
| `NotASigner()` | Thrown when the provided address is not a registered signer. |
| `InsufficientSigners()` | Thrown when the initial signer array has fewer than `MINIMUM_SIGNERS` entries, or when removing a signer would leave fewer than that. |
| `InvalidSigner()` | Thrown when a signer is the zero address. |
| `ApproversNotSorted()` | Thrown when `executeTransaction`'s approvers are not in strictly ascending order. |
| `InvalidApprover(address approver)` | Thrown when an execution approver is no longer a signer or never approved the transaction. |
