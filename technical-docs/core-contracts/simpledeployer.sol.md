# SimpleDeployer.sol

Deploys `SimplePaymentProcessor`, its paired [PaymentAutomation.sol](paymentautomation.sol.md) adapter, and [Notes.sol](notes.sol.md) in one transaction, via CREATE2.

This exists because of a circular dependency: `SimplePaymentProcessor` holds `Notes` and `PaymentAutomation` as immutables, and `PaymentAutomation` holds the processor as an immutable, so none of their init code can name the others without knowing the address first. `SimpleDeployer` breaks the cycle by prediction: it computes `Notes`'s and `PaymentAutomation`'s CREATE2 addresses from their init code before either exists, constructs `SimplePaymentProcessor` against those predictions, then deploys the real `PaymentAutomation` and `Notes` and checks each lands where predicted (reverting with `AddressMismatch` otherwise). `PaymentAutomation` reads its processor back from this contract via `IPendingProcessorProvider.pendingProcessor()` rather than taking it as a constructor argument, so its own init code stays independent of the processor's address.

`IntermediatedPaymentProcessor` has no equivalent deployer: it doesn't reference `Notes` and holds no circular dependency with anything else, so the deploy script constructs it directly via CREATE2. `PaymentProcessorStorage`, `MultiSig`, `Sweeper`, and `OracleManager` are deployed the same direct way; see the payment-processor repo's `script/` directory for the current deploy scripts.

You can find the full code implementation [here](https://github.com/SapphireDAOO/payment-processor/blob/main/src/SimpleDeployer.sol), and the interface at [`ISimpleDeployer.sol`](https://github.com/SapphireDAOO/payment-processor/blob/main/src/interface/ISimpleDeployer.sol).

### State Variables

#### DEPLOYER

The only address allowed to call [deploy](#deploy). Passed explicitly to the constructor (rather than derived from `msg.sender`) because `SimpleDeployer` is itself deployed via a CREATE2 factory, so `msg.sender` during its own construction is that factory, not the intended deployer.

```solidity
address public immutable DEPLOYER
```

#### notes

The deployed `Notes` contract. Zero address until [deploy](#deploy) runs.

```solidity
Notes public notes
```

#### simplePaymentProcessor

The deployed `SimplePaymentProcessor` contract. Zero address until [deploy](#deploy) runs; also used as the "already deployed" guard (`deploy` reverts with `AlreadyDeployed` if this is already set).

```solidity
SimplePaymentProcessor public simplePaymentProcessor
```

#### paymentAutomation

The deployed `PaymentAutomation` adapter driving the processor's due-task queue. Zero address until [deploy](#deploy) runs.

```solidity
PaymentAutomation public paymentAutomation
```

### Functions

#### constructor

Sets the address allowed to run the deployment.

```solidity
constructor(address _deployer);
```

**Parameters**

|    Name     |   Type    |                                                Description                                                |
| :---------: | :-------: | :--------------------------------------------------------------------------------------------------------: |
| `_deployer` | `address` | The deployer address. Passed explicitly since `msg.sender` here is the CREATE2 factory, not the deployer. |

#### authorizedAddresses

Returns the addresses `Notes` should authorize at construction. Implements `IAuthorizedAddressProvider`. Only returns a non-empty list during an in-progress [deploy](#deploy) call, and that list is only ever `[simplePaymentProcessor, DEPLOYER]`: `IntermediatedPaymentProcessor` is never authorized, since it doesn't reference `Notes`.

```solidity
function authorizedAddresses() external view returns (address[] memory authorized);
```

**Returns**

|     Name     |     Type      |                     Description                    |
| :-----------: | :-------------: | :---------------------------------------------------: |
| `authorized` | `address[]` | The list of addresses to authorize (empty outside of an in-progress `deploy` call). |

#### pendingProcessor

Returns the processor the `PaymentAutomation` currently being constructed should drive. Implements `IPendingProcessorProvider`; called by `PaymentAutomation`'s constructor during [deploy](#deploy), after `SimplePaymentProcessor` has already been deployed in that same call.

```solidity
function pendingProcessor() external view returns (address processor);
```

**Returns**

|    Name     |   Type    |                    Description                    |
| :----------: | :-------: | :----------------------------------------------------: |
| `processor` | `address` | The deployed `SimplePaymentProcessor` address. |

#### deploy

Deploys `SimplePaymentProcessor`, `PaymentAutomation`, and `Notes`.

Callable once, by `DEPLOYER` only (reverts with `NotDeployer` otherwise; reverts with `AlreadyDeployed` if `simplePaymentProcessor` is already set). Predicts `Notes`'s and `PaymentAutomation`'s CREATE2 addresses from their init code, constructs `SimplePaymentProcessor` against both predictions, then deploys the real `PaymentAutomation` (reverting with `AddressMismatch` if it lands away from the prediction `SimplePaymentProcessor` was built against) and finally `Notes`, authorized for `simplePaymentProcessor` and `DEPLOYER` only (reverting with `AddressMismatch` if `Notes` lands away from its own prediction). Emits `Deployed`.

```solidity
function deploy(Params calldata _params, InitCodes calldata _initCodes)
    external
    returns (address simplePaymentProcessor);
```

**Parameters**

|      Name      |          Type          |                    Description                   |
| :---------------: | :--------------------: | :---------------------------------------------------: |
|   `_params`    |        `Params`        |              The deployment parameters.            |
| `_initCodes` | `InitCodes` | The creation code of each contract this deploys. |

**Returns**

|          Name           |    Type   |                    Description                   |
| :----------------------: | :-------: | :----------------------------------------------------: |
| `simplePaymentProcessor` | `address` | The deployed `SimplePaymentProcessor` address. |

### Structs

#### Params

Parameters for the deployment.

```solidity
struct Params {
    bytes32 salt;
    address ppStorage;
    uint32 escrowHoldPeriod;
    address forwarder;
    address workflowOwner;
}
```

|       Field        |   Type    |                                Description                               |
| :-----------------: | :-------: | :--------------------------------------------------------------------------: |
|       `salt`        | `bytes32` |                     The CREATE2 salt used for every deployment.                   |
|     `ppStorage`     | `address` |              The already-deployed `PaymentProcessorStorage` contract.             |
| `escrowHoldPeriod`  | `uint32`  | Seconds a `SimplePaymentProcessor` escrow holds a payment before release. Must be non-zero. |
|     `forwarder`     | `address` |       CRE forwarder allowed to deliver reports to `PaymentAutomation`.       |
|   `workflowOwner`   | `address` |            CRE workflow owner carried in report metadata.            |

#### InitCodes

Creation code (without constructor args) for the contracts [deploy](#deploy) deploys. Supplied by the caller so the deployer contract does not embed the children's bytecode, which would risk pushing this contract's own bytecode past the EIP-170 size limit; the deployer appends the ABI-encoded constructor args itself.

```solidity
struct InitCodes {
    bytes notes;
    bytes simplePaymentProcessor;
    bytes paymentAutomation;
}
```

|           Field           |  Type   |                    Description                   |
| :------------------------: | :-----: | :----------------------------------------------------: |
|          `notes`          | `bytes` |               `Notes` creation code.             |
| `simplePaymentProcessor`  | `bytes` |    `SimplePaymentProcessor` creation code.    |
|    `paymentAutomation`    | `bytes` |       `PaymentAutomation` creation code.       |

### Events

#### Deployed

Emitted once [deploy](#deploy) completes.

```solidity
event Deployed(address simplePaymentProcessor, address paymentAutomation, address notes);
```

|           Name            |   Type    |                    Description                    |
| :------------------------: | :-------: | :---------------------------------------------------: |
| `simplePaymentProcessor`  | `address` |  The deployed `SimplePaymentProcessor` address.  |
|     `paymentAutomation`    | `address` |    The deployed `PaymentAutomation` adapter address.   |
|           `notes`          | `address` |           The deployed `Notes` address.           |

### Errors

| Error | Description |
| :----: | :----------: |
| `NotDeployer()` | Thrown when `deploy` is called by an address other than `DEPLOYER`. |
| `AlreadyDeployed()` | Thrown when `deploy` is called again. |
| `AddressMismatch(address predicted, address deployed)` | Thrown when `PaymentAutomation` or `Notes` deploys away from the address the other contracts were built against. |
