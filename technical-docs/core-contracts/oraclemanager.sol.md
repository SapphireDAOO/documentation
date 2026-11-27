# OracleManager.sol

The OracleManager contract manages Chainlink price feeds and sequencer uptime checks used by the [IntermediatedPaymentProcessor.sol](intermediatedpaymentprocessor.sol.md) to convert USD-denominated invoice prices into the equivalent payment token amounts.

It is deployed as a standalone contract and referenced by the IntermediatedPaymentProcessor via the `IOracleManager` interface. Write access is restricted to the owner of the linked [PaymentProcessorStorage.sol](paymentprocessorstorage.sol.md) contract, or to that storage contract itself.

You can find the full code implementation [here](https://github.com/SapphireDAOO/payment-processor/blob/main/src/OracleManager.sol)

### State Variables

#### PP_STORAGE

Shared storage contract whose owner controls oracle configuration writes.

```solidity
PaymentProcessorStorage public immutable PP_STORAGE
```

#### SEQUENCER_UPTIME_FEED

Chainlink sequencer uptime feed consulted before any price is trusted. Fixed at construction; there is no setter, so switching it (for example moving off L1, or enabling the check) means redeploying this contract. `address(0)` disables the check.

```solidity
address public immutable SEQUENCER_UPTIME_FEED
```

#### DEFAULT_DECIMAL

Default number of decimals used for internal fixed-point arithmetic (e.g., 1e18 = 1.0).

```solidity
uint8 public constant DEFAULT_DECIMAL = 18
```

#### FEED_DECIMAL

Decimals every Chainlink USD feed used here reports its answer in. Used by [getValueInCurrency](#getvalueincurrency) to combine a token's USD feed with a caller-supplied currency feed.

```solidity
uint8 public constant FEED_DECIMAL = 8
```

#### SEQUENCER_GRACE_PERIOD

Minimum time (in seconds) to wait after the L2 sequencer restarts before trusting price data. Protects against stale prices that accumulated while the sequencer was offline.

```solidity
uint256 public constant SEQUENCER_GRACE_PERIOD = 1 hours
```

### Functions

#### constructor

Deploys the OracleManager and sets the initial sequencer uptime feed.

```solidity
constructor(address _paymentProcessorStorageAddress, address _sequencerUptimeFeed);
```

**Parameters**

|               Name                |   Type    |                                            Description                                            |
| :-------------------------------: | :-------: | :-----------------------------------------------------------------------------------------------: |
| `_paymentProcessorStorageAddress` | `address` |                  The shared storage contract whose owner governs oracle updates.                  |
|      `_sequencerUptimeFeed`       | `address` | Address of the Chainlink sequencer uptime feed. Pass `address(0)` to disable the sequencer check. |

#### getUsdPerToken

Fetches the Chainlink USD price for a payment token and validates feed freshness.

Reverts with `UnsupportedToken` unless the token's `PriceFeedConfig.allowed` flag is set. Performs three layers of validation: sequencer uptime check (if feed is set), round completeness, and heartbeat staleness. Reverts if any check fails.

```solidity
function getUsdPerToken(address _paymentToken) external view returns (uint256);
```

**Parameters**

|      Name       |   Type    |                          Description                          |
| :-------------: | :-------: | :-----------------------------------------------------------: |
| `_paymentToken` | `address` | The token address to price (use `address(0)` for native ETH). |

**Returns**

| Name |   Type    |                                  Description                                   |
| :--: | :-------: | :----------------------------------------------------------------------------: |
|      | `uint256` | The token's USD price with 8 decimals as returned by the Chainlink aggregator. |

#### getValueInCurrency

Converts an amount of a payment token into a target currency, via USD.

Prices `_paymentToken` with its registered feed, then divides by `_toAggregator`'s rate. `_toAggregator` is taken as given: unlike a registered price feed, it carries no `allowed` flag and no heartbeat, and only round completeness and a positive answer are checked (reverts `StalePrice` or `InvalidPrice` otherwise). Callers must therefore supply an aggregator they trust; treat the result as informational rather than as a basis for moving funds. Both feeds are assumed to report `FEED_DECIMAL` decimals, as Chainlink USD pairs do. Reverts with `InvalidAggregator` if `_toAggregator` is the zero address.

```solidity
function getValueInCurrency(address _paymentToken, uint256 _amount, address _toAggregator)
    external
    view
    returns (uint256 value, uint256 validUntil);
```

**Parameters**

|       Name       |   Type    |                                  Description                                  |
| :---------------: | :-------: | :-----------------------------------------------------------------------------: |
|  `_paymentToken`  | `address` |          The token being converted; `address(0)` for native currency.          |
|     `_amount`     | `uint256` |            The amount of `_paymentToken`, in that token's own decimals.         |
|  `_toAggregator`  | `address` |      Aggregator quoting USD per unit of the target currency (e.g. EUR/USD).    |

**Returns**

|    Name      |   Type    |                     Description                     |
| :-----------: | :-------: | :----------------------------------------------------: |
|   `value`     | `uint256` | The converted amount, with `FEED_DECIMAL` decimals. |
| `validUntil`  | `uint256` | `_paymentToken`'s price's `updatedAt + heartbeat`; `type(uint256).max` with no heartbeat. Reflects only the token-side feed; `_toAggregator`'s own freshness is not tracked. |

#### getUsdPerTokenBatch

Fetches Chainlink USD prices for several payment tokens in one call.

Applies the same validation as [getUsdPerToken](#getusdpertoken) to each token, but checks sequencer uptime once for the whole batch rather than once per token. Reverts on the first unsupported or invalid token, aborting the entire batch.

```solidity
function getUsdPerTokenBatch(address[] calldata _paymentTokens)
    external
    view
    returns (uint256[] memory prices, uint256[] memory validUntil);
```

**Parameters**

|       Name        |     Type     |                             Description                              |
| :----------------: | :----------: | :------------------------------------------------------------------------: |
| `_paymentTokens`  | `address[]`  | The token addresses to price (`address(0)` for native ETH). |

**Returns**

|    Name     |     Type      |                             Description                             |
| :----------: | :-----------: | :----------------------------------------------------------------------: |
|   `prices`   | `uint256[]`   | Each token's USD price with 8 decimals, index-aligned with `_paymentTokens`. |
| `validUntil` | `uint256[]`   | Each price's `updatedAt + heartbeat`, index-aligned with `prices`; `type(uint256).max` with no heartbeat. |

#### isSupportedToken

Reports whether a token is allowed as payment.

Lets callers check support without provoking the revert `getUsdPerToken` would raise.

```solidity
function isSupportedToken(address _token) external view returns (bool supported);
```

**Parameters**

|   Name   |   Type    |                    Description                    |
| :------: | :-------: | :--------------------------------------------------: |
| `_token` | `address` | The token to check; `address(0)` for native currency. |

**Returns**

|    Name     |  Type  |                     Description                     |
| :---------: | :----: | :------------------------------------------------------: |
| `supported` | `bool` | True when the token's price feed is marked allowed. |

#### setPriceFeed

Sets the Chainlink price feed configuration for a specific payment token.

Only callable by the owner of `PP_STORAGE`. Support is controlled entirely by `_config.allowed`: a token can be turned off without clearing its aggregator, and re-enabled without resupplying it.

```solidity
function setPriceFeed(address _token, PriceFeedConfig memory _config) external;
```

**Parameters**

|   Name    |       Type        |                                      Description                                       |
| :-------: | :---------------: | :------------------------------------------------------------------------------------: |
| `_token`  |     `address`     |            The payment token address, or `address(0)` for native currency.             |
| `_config` | `PriceFeedConfig` | The price feed configuration containing the aggregator address and heartbeat interval. |

### Structs

#### PriceFeedConfig

Configuration for a Chainlink price feed associated with a payment token.

```solidity
struct PriceFeedConfig {
    address aggregator;
    uint96 heartbeat;
    bool allowed;
}
```

|    Field     |   Type    |                                                          Description                                                          |
| :----------: | :-------: | :---------------------------------------------------------------------------------------------------------------------------: |
| `aggregator` | `address` |                                       Address of the Chainlink AggregatorV3 contract.                                       |
| `heartbeat`  | `uint96`  | Maximum acceptable age (in seconds) of a price update before it is considered stale. Should match the feed's update interval. |
| `allowed`    |  `bool`   | Whether the token may be used for payment. This flag alone decides support, independently of `aggregator`. |

### Events

#### PriceFeedSet

Emitted when the price feed configuration for a token is updated.

```solidity
event PriceFeedSet(address indexed token, address indexed aggregator, uint96 heartbeat);
```

|     Name     |   Type    |                            Description                             |
| :----------: | :-------: | :----------------------------------------------------------------: |
|   `token`    | `address` | The payment token address (`address(0)` for the native currency).  |
| `aggregator` | `address` | The Chainlink aggregator address. |
| `heartbeat`  | `uint96`  |     The maximum acceptable age (in seconds) of a price update.     |

### Errors

|        Error         |                                     Description                                     |
| :------------------: | :---------------------------------------------------------------------------------: |
|  `NotAuthorized()`   |          Thrown when the caller is neither the storage owner nor the storage contract itself.           |
| `UnsupportedToken()` |              Thrown when a payment token has no configured price feed.              |
|    `StalePrice()`    |    Thrown when the Chainlink round is incomplete (`answeredInRound < roundId`).     |
|  `SequencerDown()`   | Thrown when the L2 sequencer is down or still within the post-restart grace period. |
|  `StalePriceFeed()`  |      Thrown when the price feed update is older than the configured heartbeat.      |
|   `InvalidPrice()`   |       Thrown when the Chainlink price feed returns a zero or negative answer.       |
| `InvalidAggregator()` |        Thrown when the zero address is supplied as the target currency aggregator.        |
