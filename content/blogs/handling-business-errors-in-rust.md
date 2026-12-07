+++
title = "Handling Business Errors in Rust"
date = 2026-12-07
description = "Exploring business error handling, declarative validation, and type-driven domain modeling in Rust with thiserror, anyhow, garde, and nutype"

[extra]
tags = ["rust", "business", "software-engineering", "error-handling", "programming"]
thumbnail = "img/blogs/handling-business-errors-in-rust.png"
+++


When it comes to error handling in Rust, most developers are familiar with libraries like `anyhow` and `thiserror`. They make working with errors easier, but error handling is only one part of building reliable business applications.

As a Software Engineer who primarily develops business applications in .NET rather than Rust, I wanted to deepen my knowledge of the Rust ecosystem and explore libraries that could help me implement business logic in domains such as fintech and logistics.

For my surprise, Rust offers several interesting solutions that go beyond traditional error handling.

In this article, I will explore these libraries by gradually improving a simple banking system, starting with explicit error handling and moving towards declarative validation and type-driven domain modeling.
## Explicit error handling in Rust

In Rust, we can handle recoverable errors without relying on external libraries by using enums and the standard `Result<T, E>` type.

`Result<T, E>` is an enum that represents either a successful operation through the `Ok(T)` variant or a failure through the `Err(E)` variant.

Let's start by implementing a basic banking system containing an `Account` struct and a function responsible for transferring money between accounts:

```rust
#[derive(Debug)]
pub struct Account {
    pub id: i32,
    pub name: String,
    pub money: Decimal,
}

#[derive(Debug, PartialEq, Eq)]
pub enum AccountError {
    InvalidId,
    InvalidName,
    NegativeBalance,
}

impl fmt::Display for AccountError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::InvalidId => write!(f, "account id must be positive"),
            Self::InvalidName => write!(f, "account name must not be blank"),
            Self::NegativeBalance => write!(f, "account balance must not be negative"),
        }
    }
}

impl std::error::Error for AccountError {}

impl Account {
    pub fn new(id: i32, name: String, money: Decimal) -> Result<Self, AccountError> {
        if id <= 0 {
            return Err(AccountError::InvalidId);
        }
        
        if name.trim().is_empty() {
            return Err(AccountError::InvalidName);
        }
        
        if money < Decimal::ZERO {
            return Err(AccountError::NegativeBalance);
        }
        
        Ok(Self { id, name, money })
    }
}

impl fmt::Display for Account {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} -> {}", self.name, self.money)
    }
}
```

When creating an account, we enforce the following rules:
* The ID must be greater than zero (`InvalidId`).
* The account name must not be blank (`InvalidName`).
* The balance must not be negative (`NegativeBalance`).

Here, we define `AccountError` and implement `fmt::Display` to provide a message for each variant.

Now that we have implemented the account, let's define the transfer operation:
```rust
#[derive(Debug, PartialEq, Eq)]
pub enum TransferError {
    InsufficientFunds,
    InvalidAmount,
    BalanceOverflow,
}

impl fmt::Display for TransferError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::InsufficientFunds => write!(f, "There is not enough money in the account."),
            Self::InvalidAmount => write!(f, "The amount must be greater than zero."),
            Self::BalanceOverflow => write!(f, "The recipient's balance cannot hold this amount."),
        }
    }
}

impl std::error::Error for TransferError {}

pub fn transfer(
    from: &mut Account,
    to: &mut Account,
    amount: Decimal,
) -> Result<(), TransferError> {
    if amount <= Decimal::ZERO {
        return Err(TransferError::InvalidAmount);
    }

    if from.money < amount {
        return Err(TransferError::InsufficientFunds);
    }

    let recipient_balance = to
        .money
        .checked_add(amount)
        .ok_or(TransferError::BalanceOverflow)?;

    from.money -= amount;
    to.money = recipient_balance;

    Ok(())
}
```

The `transfer` function checks three things:
* The amount must be greater than zero - `TransactionError::InvalidAmount`
* The sender must have sufficient funds - `TransactionError::InsufficientFunds`
* The recipient's balance must not overflow - `TransactionError::BalanceOverflow`

```rust
fn main() {
    let mut maria = Account::new(1, "Maria".to_owned(), Decimal::new(1000, 0))
        .expect("example account must be valid");
    let mut adam = Account::new(2, "Adam".to_owned(), Decimal::new(2000, 0))
        .expect("example account must be valid");

    println!("Current balances: {}, {}", maria, adam);

    match transfer(&mut maria, &mut adam, Decimal::new(4000, 0)) {
        Ok(()) => println!("Transfer completed: {}, {}", maria, adam),
        Err(err) => println!("Issue with completing transfer: {err}"),
    }
}
```

Finally, we handle the result of the transfer operation.

To integrate our custom error types with Rust's standard error-handling ecosystem, we implement `fmt::Display` and `std::error::Error`. Writing these implementations manually introduces repetitive boilerplate. Here is the output:

```
Current balances: Maria -> 1000, Adam -> 2000
Issue with completing transfer: There is not enough money in the account.
```

This output tells us that the transfer failed, but the manually implemented error types require us to write repetitive formatting code. We can reduce that boilerplate with `thiserror` while keeping the errors explicit and typed.

## Reducing error boilerplate with thiserror

The [thiserror](https://github.com/dtolnay/thiserror) crate reduces this boilerplate while keeping errors as explicit, typed enums. Its `Error` derive implements `fmt::Display` and `std::error::Error`, while the `#[error(...)]` helper attribute defines the message for each variant.

The implementation now looks like this:
```rust
#[derive(Debug, Error)]
pub enum TransferError {
    #[error("The amount must be greater than zero")]
    InvalidAmount,
    #[error("There is not enough money in the account")]
    InsufficientFunds,
    #[error("The recipient's balance cannot hold this amount")]
    BalanceOverflow,
}

pub fn transfer(
    from: &mut Account,
    to: &mut Account,
    amount: Decimal,
) -> Result<(), TransferError> {
    if amount <= Decimal::ZERO {
        return Err(TransferError::InvalidAmount);
    }

    if from.money < amount {
        return Err(TransferError::InsufficientFunds);
    }

    let recipient_balance = to
        .money
        .checked_add(amount)
        .ok_or(TransferError::BalanceOverflow)?;
        
    from.money -= amount;
    to.money = recipient_balance;
    
    Ok(())
}
```

Instead of implementing `fmt::Display` and `std::error::Error` ourselves, we can derive `Error` and use the `#[error(...)]` helper attribute to define each error message.

## Adding context to errors with anyhow

The [anyhow](https://github.com/dtolnay/anyhow) crate makes it convenient to propagate errors and add context when reporting them. Our `main` function now looks like this:

```rust
fn main() -> anyhow::Result<()> {
    let mut maria = Account::new(1, "Maria".to_owned(), Decimal::new(1000, 0))
        .expect("example account must be valid");
    let mut adam = Account::new(2, "Adam".to_owned(), Decimal::new(2000, 0))
        .expect("example account must be valid");

    let amount = Decimal::new(4000, 0);

    println!("Current balances: {}, {}", maria, adam);

    let context = format!(
        "Failed to transfer {amount} from {} to {}",
        maria.name, adam.name
    );
    
    transfer(&mut maria, &mut adam, amount).context(context)?;

    println!("Transfer completed: {}, {}", maria, adam);

    Ok(())
}
```

Here, `anyhow::Result<T>` lets `main` propagate different error types with `?`. The call to `.context(...)` adds information about which transfer failed. Let's run the program and look at the result:

```
Current balances: Maria -> 1000, Adam -> 2000
Error: Failed to transfer 4000 from Maria to Adam

Caused by:
    There is not enough money in the account
```

The output includes both the operation that failed and the underlying reason. `anyhow` provides this reporting context, while `thiserror` defines the application's typed errors.

## Declarative validation with garde

Error types help describe failures, but business applications also need to validate input before running business logic. The [garde](https://github.com/jprochazk/garde) library provides declarative validation rules.

Let's see it in practice.

```rust
#[derive(Debug, Validate)]
pub struct TransferContext<'a> {
    #[garde(skip)]
    pub from: &'a mut Account,
    #[garde(custom(validate_recipient(self.from.id)))]
    pub to: &'a mut Account,
    #[garde(custom(validate_amount(self.from.money)))]
    pub amount: Decimal,
}

fn validate_amount(sender_balance: Decimal) -> impl FnOnce(&Decimal, &()) -> garde::Result {
    move |amount, _| {
        if *amount <= Decimal::ZERO {
            return Err(garde::Error::new("the amount must be greater than zero"));
        }

        if *amount > sender_balance {
            return Err(garde::Error::new("insufficient funds"));
        }

        Ok(())
    }
}

fn validate_recipient(sender_id: i32) -> impl FnOnce(&&mut Account, &()) -> garde::Result {
    move |recipient, _| {
        if recipient.id == sender_id {
            return Err(garde::Error::new(
                "cannot transfer money to the same account",
            ));
        }

        Ok(())
    }
}

#[derive(Debug, Error)]
pub enum TransferError {
    #[error("invalid transfer command")]
    InvalidTransfer(#[from] garde::Report),
    #[error("failed to calculate the sender's balance")]
    BalanceUnderflow,
    #[error("the recipient's balance cannot hold this amount")]
    BalanceOverflow,
}

pub fn transfer(context: TransferContext<'_>) -> Result<(), TransferError> {
    context.validate()?;

    let sender_balance = context
        .from
        .money
        .checked_sub(context.amount)
        .ok_or(TransferError::BalanceUnderflow)?;
    let recipient_balance = context
        .to
        .money
        .checked_add(context.amount)
        .ok_or(TransferError::BalanceOverflow)?;

    context.from.money = sender_balance;
    context.to.money = recipient_balance;

    Ok(())
}
```

Instead of mixing validation rules with transfer logic, we can extract them into a dedicated validation structure using `garde`. Custom validators can read other fields, so the amount can be checked against the sender's current balance. `garde` also aggregates validation errors into a single report instead of returning immediately after the first failure. This version changes the `transfer` function's signature to accept a `TransferContext`, making validation part of its input.

The main `garde` mechanisms in this example are:

| Mechanism               | What it does                                                                                        |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| `#[derive(Validate)]`   | Generates the `Validate` implementation for the struct.                                             |
| `#[garde(skip)]`        | Skips a field when validating the struct.                                                           |
| `#[garde(custom(...))]` | Runs a custom validator for a field.                                                                |
| `self.from.money`       | Lets a custom validator read another field, so it can compare the amount with the sender's balance. |
| `garde::Report`         | Holds the validation errors collected across fields.                                                |
| `#[from]`               | Generates a conversion from `garde::Report` to `TransferError`, so `?` can propagate the report.    |

For example, the recipient and amount below are both invalid. The recipient has the same ID as the sender, and the amount is negative. Calling `validate()` reports both errors:

```rust
let mut sender = Account::new(1, "Maria".to_owned(), Decimal::new(1000, 0))
    .expect("example account must be valid");
let mut recipient = Account::new(1, "Maria's other account".to_owned(), Decimal::new(500, 0))
    .expect("example account must be valid");

let context = TransferContext {
    from: &mut sender,
    to: &mut recipient,
    amount: Decimal::new(-100, 0),
};

if let Err(report) = context.validate() {
    println!("{report}");
}
```

```text
amount: the amount must be greater than zero
to: cannot transfer money to the same account
```

The earlier implementation returned on the first failure. This report gives the caller both validation errors at once.

This approach has a trade-off. Moving business rules into `garde` validators replaces individual error variants with a validation report. The report collects multiple errors, but callers can no longer match directly on a variant such as `InsufficientFunds`. Explicit error types may be a better fit when the application must react differently to specific business failures.

Validation also runs only when `validate()` is called. Could domain types guarantee their own invariants so the application does not need to repeat validation?

## Making invalid states unrepresentable with nutype

The `garde` approach validates a transfer context before performing the operation. Another option is to use newtypes to make invalid values harder to represent. The [nutype](https://github.com/greyblake/nutype) crate generates validated wrapper types that can act as Value Objects in a domain model.

`nutype` does not remove validation. It moves validation to the point where a value is created. Here, `Balance` can only represent a non-negative balance, and `TransferAmount` can only represent an amount greater than zero. The modified `Account` stores a `Balance` instead of a raw `Decimal`:

```rust
#[nutype(
    validate(greater_or_equal = 0),
    derive(Debug, Clone, Copy)
)]
pub struct Balance(Decimal);

#[nutype(
    validate(greater = 0),
    derive(Debug, Clone, Copy, PartialEq, Eq)
)]
pub struct AccountId(i32);

#[nutype(
    sanitize(trim),
    validate(not_empty),
    derive(Debug)
)]
pub struct AccountName(String);

#[nutype(
    validate(greater = 0),
    derive(Debug)
)]
pub struct TransferAmount(Decimal);

#[derive(Debug)]
pub struct Account {
    id: AccountId,
    name: AccountName,
    balance: Balance,
}

#[derive(Debug, Error)]
pub enum AccountError {
    #[error("invalid account ID")]
    InvalidId(#[from] AccountIdError),
    #[error("invalid account name")]
    InvalidName(#[from] AccountNameError),
    #[error("invalid account balance")]
    InvalidBalance(#[from] BalanceError),
}

impl Account {
    pub fn new(id: i32, name: String, balance: Decimal) -> Result<Self, AccountError> {
        Ok(Self {
            id: AccountId::try_new(id)?,
            name: AccountName::try_new(name)?,
            balance: Balance::try_new(balance)?,
        })
    }

    pub fn id(&self) -> AccountId {
        self.id
    }

    pub fn balance(&self) -> Decimal {
        self.balance.into_inner()
    }

    pub fn set_balance(&mut self, balance: Balance) {
        self.balance = balance;
    }
}
```

Creating an invalid amount still runs validation, but now it happens when constructing the newtype:

```rust
let amount = TransferAmount::try_new(Decimal::new(-100, 0));
assert!(amount.is_err());

let amount = TransferAmount::try_new(Decimal::new(100, 0))
    .expect("transfer amount must be greater than zero");
```

Let's use these types in the transfer function:

```rust
#[derive(Debug, Error)]
pub enum TransferError {
    #[error("cannot transfer money to the same account")]
    SameAccount,
    #[error("there is not enough money in the account")]
    InsufficientFunds,
    #[error("the recipient's balance cannot hold this amount")]
    BalanceOverflow,
    #[error("could not subtract the amount from the sender's balance")]
    BalanceArithmeticError,
    #[error("invalid resulting balance")]
    InvalidBalance(#[from] BalanceError),
}

pub fn transfer(
    from: &mut Account,
    to: &mut Account,
    amount: TransferAmount,
) -> Result<(), TransferError> {
    if from.id() == to.id() {
        return Err(TransferError::SameAccount);
    }

    let amount = amount.into_inner();
    let sender_balance = from.balance();

    if sender_balance < amount {
        return Err(TransferError::InsufficientFunds);
    }

    let sender_balance = sender_balance
        .checked_sub(amount)
        .ok_or(TransferError::BalanceArithmeticError)?;
    let recipient_balance = to
        .balance()
        .checked_add(amount)
        .ok_or(TransferError::BalanceOverflow)?;

    let sender_balance = Balance::try_new(sender_balance)?;
    let recipient_balance = Balance::try_new(recipient_balance)?;

    from.set_balance(sender_balance);
    to.set_balance(recipient_balance);

    Ok(())
}
```
By introducing `nutype`, we have moved some of our validation rules from the transfer function into the type system. The `TransferAmount` type guarantees that the amount is positive, while the `Balance` type prevents negative balances from being represented.

Because `try_new` validates these values when they are created, the transfer function no longer needs to repeat those checks. Instead, it focuses on business rules that depend on the current state of the accounts, such as insufficient funds or transfers between identical accounts. This demonstrates an important difference between `garde` and `nutype`: `garde` helps detect invalid input and aggregate validation errors, while `nutype` enforces value invariants at construction.

Rather than handling more errors, we can design our application in a way that eliminates some of them from individual operations entirely.

| Responsibility                  | Standard Rust | thiserror | garde | nutype |
| ------------------------------- | :-----------: | :-------: | :---: | :----: |
| Explicit business errors        |       ✓       |     ✓     |       |        |
| Automatic error implementations |               |     ✓     |       |        |
| Declarative validation          |               |           |   ✓   |   ✓    |
| Error accumulation              |               |           |   ✓   |        |
| Cross-field validation          |               |           |   ✓   |        |
| Guaranteed value invariants     |               |           |       |   ✓    |

Regardless of the validation approach, `anyhow` provides cross-cutting error propagation and reporting.

## Combining these approaches in a real-world application

These libraries are not mutually exclusive. In fact, they can complement each other when used for different responsibilities within an application.

At the application boundary, `garde` can validate incoming requests and report multiple validation errors at once. Within the domain, `nutype` can enforce value invariants, while `thiserror` can represent explicit business failures that depend on the current state of the system.

Finally, `anyhow` can provide additional context when propagating errors through application or infrastructure boundaries.

The goal is not to introduce as many libraries as possible, but to choose the right abstraction for each kind of failure.

## Summary

Throughout this article, we explored four libraries that address different aspects of building reliable business applications in Rust:

- **thiserror** simplifies explicit error modeling.
- **anyhow** provides error propagation and contextual reporting.
- **garde** enables declarative validation and error accumulation.
- **nutype** enforces value invariants through validated domain types.

Each library solves a different problem, and there is no need to use all of them in every application.

Coming from the .NET ecosystem, I find Rust's approach to type-driven domain modeling particularly interesting. It encourages us to think not only about how to handle errors, but also about how to prevent invalid values from entering our domain.

Sometimes, the best way to handle an error is to design our types so that the invalid value cannot exist in the first place.
