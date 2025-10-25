# KipuBank — README

## Overview

**KipuBank** is an educational Solidity contract that implements a simple user vault for **native ETH and ERC-20 tokens**, with operational caps and basic safety patterns:

- Native ETH **deposits** and **withdrawals** (per-withdrawal cap).
- **ERC-20** deposits and withdrawals using `SafeERC20`.
- Global **deposit operations cap** (`bankCap`) via a transaction counter.
- **Pause/Unpause** (emergency stop) restricted to the owner.
- **USD bank cap** for native ETH using **Chainlink ETH/USD** price feed.
- Global counters for **deposits** and **withdrawals**.
- Good practices: custom errors, modifiers, **CEI** (checks-effects-interactions), **nonReentrant**, safe native sends.

> **Disclaimer:** For educational purposes only. **Do not use in production.**

---

## Key Features

- **Per-withdrawal cap for ETH**: `WITHDRAW_MAX` (`immutable`, set at deploy time).
- **Global deposit limit**: `bankCap` = maximum number of successful **deposit** operations (native + ERC-20 if you apply the same modifier).
- **USD bank cap for native ETH**: `bankUsdCap` (8-decimals USD), enforced via a Chainlink ETH/USD oracle.
- **Pausable**: owner can halt state-changing operations (`whenNotPaused` guards).
- **Ownership**: OpenZeppelin **Ownable (v5)**—constructor requires `initialOwner`.
- **Non-reentrancy**: simple lock-based `nonReentrant` modifier.
- **ERC-20 support**: user balances per token (`erc20Balances[token][user]`), with `depositERC20` / `withdrawalERC20`.

---

## Public Interface (summary)

### State

```solidity
// Native ETH
mapping(address => uint256) public balances;
uint256 public immutable WITHDRAW_MAX;  // per-withdrawal cap (wei)
uint256 public immutable bankCap;       // max number of deposit operations
uint256 public transactionsCounter;     // total deposits
uintuint256 public withdrawalCounter;   // total withdrawals

// Chainlink & USD liabilities (ETH only)
AggregatorV3Interface public immutable ethUsdFeed;
uint256 public immutable bankUsdCap;    // USD cap (8 decimals)
uint256 public bankUsdLiabilities;      // USD(8) value of ETH liabilities
```

### ERC-20

```solidity
using SafeERC20 for IERC20;

// Per-token balances: erc20Balances[token][user] => amount
mapping(IERC20 => mapping(address => uint256)) public erc20Balances;
```

### Events

```solidity
event depositDone(address client, uint256 amount);
event withdrawalDone(address client, uint256 amount);

event erc20DepositDone(address indexed token, address indexed client, uint256 amount);
event erc20WithdrawalDone(address indexed token, address indexed client, uint256 amount);
```

### Custom Errors (selection)

```solidity
error transactionFailed();
error insufficientBalance(uint256 have, uint256 need);
error capExceeded(uint256 requested, uint256 cap);
error maxTransactionsLimit(uint256 transactions, uint256 limit);
error zeroDeposit();
error reentrancy();
error invalidPrice();
error bankUsdCapExceeded(uint256 newLiability, uint256 cap);
```

### Constructor

```solidity
constructor(
  address initialOwner,              // OZ v5 Ownable requires this
  uint256 capWei,                    // per-withdrawal cap for ETH (wei)
  uint256 maxTransactions,           // global max deposit operations
  AggregatorV3Interface priceFeed,   // Chainlink ETH/USD feed
  uint256 bankUsdCap_                // USD cap (8 decimals) for ETH liabilities
) Ownable(initialOwner) { ... }
```

### Core Functions

```solidity
// Native ETH
function deposit() external payable whenNotPaused;
function withdrawal(uint256 value) external whenNotPaused;

// ERC-20
function depositERC20(IERC20 token, uint256 amount) external whenNotPaused;
function withdrawalERC20(IERC20 token, uint256 amount) external whenNotPaused;

// Stats
function bankStats() external view returns (uint256 totalDeposits, uint256 totalwithdrawal);

// Admin (owner)
function pause() external onlyOwner;
function unpause() external onlyOwner;
```

---

## How It Works

### Native ETH — deposit / withdrawal

- **Deposit (`deposit`)**  
  Preconditions:
  - `nonZeroValue` (no zero-value deposits),
  - `underTxCap` (global ops cap not exceeded),
  - `underUsdCap(msg.value)` (if `bankUsdCap > 0`, converts ETH→USD via Chainlink and checks it won’t exceed the cap),
  - `whenNotPaused`.
  
  Effects:
  - `balances[msg.sender] += msg.value`
  - `bankUsdLiabilities += weiToUsd(msg.value)` (USD(8))
  - `transactionsCounter++` (post-action)

  Emits: `depositDone`.

- **Withdrawal (`withdrawal(value)`)**  
  Preconditions:
  - `withinWithdrawCap(value)` (`WITHDRAW_MAX` in wei),
  - `hasFunds(value)` (user has enough ETH),
  - `nonReentrant`,
  - `whenNotPaused`.

  Effects:
  - debit internal balance
  - decrease `bankUsdLiabilities` by `weiToUsd(value)` (floored at 0)
  - low-level `call{value: value}("")` (reverts on failure)
  - `withdrawalCounter++` (post-action)

  Emits: `withdrawalDone`.

> **Note:** the USD cap only applies to **ETH**. ERC-20 are handled separately (no USD cap unless you extend it).

### ERC-20 — deposit / withdrawal

- **Allowance required**: user must call `approve(KipuBank, amount)` on the token first.
- **Deposit (`depositERC20(token, amount)`)**  
  Preconditions:
  - `amount > 0` (`zeroDeposit()`),
  - `underTxCap`,
  - `whenNotPaused`.

  Effects:
  - `token.safeTransferFrom(msg.sender, address(this), amount)`
  - `erc20Balances[token][msg.sender] += amount`
  - `transactionsCounter++` (post-action)

  Emits: `erc20DepositDone`.

- **Withdrawal (`withdrawalERC20(token, amount)`)**  
  Preconditions:
  - `hasFundsERC20(token, amount)` (internal balance),
  - `withinWithdrawCap(amount)` (**uses the same** `WITHDRAW_MAX`, interpreted in token units),
  - `nonReentrant`,
  - `whenNotPaused`.

  Effects:
  - debit internal ERC-20 balance
  - `token.safeTransfer(msg.sender, amount)`
  - `withdrawalCounter++` (post-action)

  Emits: `erc20WithdrawalDone`.

> If you need **per-token caps**, extend with `mapping(IERC20 => uint256) withdrawCapByToken` and a `withinWithdrawCapERC20` modifier.

### Pausing

- `pause()` / `unpause()` are `onlyOwner`.
- `whenNotPaused` is applied to deposit/withdrawal functions (ETH + ERC-20).

### Chainlink Integration (ETH→USD)

- The contract stores an ETH/USD **price feed** (`ethUsdFeed`) and a **USD cap** (`bankUsdCap`, 8 decimals).
- `underUsdCap` converts `msg.value` to USD via the feed and prevents exceeding the cap.
- `invalidPrice()` and other checks guard oracle reads.

---

## Deployment

### Requirements

- Solidity **^0.8.26**
- OpenZeppelin (v5) for `Ownable`, `Pausable`, `SafeERC20`, `IERC20`.
- A **Chainlink ETH/USD Aggregator** address on your target network.
- (Optional) An existing ERC-20 (e.g., a stablecoin on the same network).

### Constructor Arguments

```
initialOwner   : address (EOA or multisig)
capWei         : uint256 (per-withdrawal cap in wei, e.g., 0.2 ether = 20000000000000000)
maxTransactions: uint256 (max number of deposit ops, > 0)
priceFeed      : address of Chainlink ETH/USD feed on your network
bankUsdCap_    : uint256 (USD cap, 8 decimals; e.g., $100,000 => 100000 * 1e8)
```

> **OpenZeppelin v5 note:** `Ownable` requires `initialOwner` in the constructor. Using a multisig as owner is recommended.

---

## Using the Contract

### Native ETH

- **Deposit**: call `deposit()` and set the **Value** (ETH in wei) in your wallet/Remix.  
  View balances: `balances(user)`, contract ETH balance, `bankUsdLiabilities()` (USD(8)).

- **Withdraw**: call `withdrawal(valueInWei)`. Must be `<= WITHDRAW_MAX` and `<= balances(user)`.

### ERC-20 (example flow)

1. On the token contract (ERC-20):
   - Check `decimals()`.
   - Call `approve(KipuBank, amountInTokenUnits)`.
2. On **KipuBank**:
   - `depositERC20(token, amountInTokenUnits)`.
   - Check `erc20Balances(token, user)` and token `balanceOf(KipuBank)`.
3. For withdrawal:
   - `withdrawalERC20(token, amountInTokenUnits)` (subject to `WITHDRAW_MAX` in token units).

---

## Troubleshooting

- **Revert on `deposit()` (ETH)**  
  - `bankCap == 0` or `transactionsCounter >= bankCap` → adjust `maxTransactions`.  
  - `bankUsdCap` too low for the intended deposit at the current feed price → deposit less or deploy with a higher USD cap.  
  - Contract is **paused** → `unpause()` as owner.

- **`ERC20InsufficientAllowance` on `depositERC20`**  
  - Call `approve(KipuBank, amount)` first, from the **same account** that deposits.  
  - Ensure `amount` uses the token’s **decimals**.

- **`capExceeded` on withdrawal**  
  - `amount` exceeds `WITHDRAW_MAX` (wei for ETH; token units for ERC-20).

- **Reentrancy / low-level call fails**  
  - The contract uses a simple lock-based `nonReentrant` and checks `transactionFailed()` on native transfers.

---

## Security Notes (educational build)

- **Not audited.** Intended for learning purposes.  
- Consider multisig ownership, timelocks for config changes, per-token caps, rate limiting, and rigorous oracle staleness checks for production-grade systems.

---

## License

**MIT**
