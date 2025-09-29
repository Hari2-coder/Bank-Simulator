# Bank Simulator

A simple Java console application simulating basic bank account operations, including support for savings accounts with interest.

## Files

- [Account.java](Account.java): Base class for bank accounts. Supports deposit, withdrawal, balance inquiry, and transaction history.
- [SavingsAccount.java](SavingsAccount.java): Extends `Account` to add interest calculation and overrides withdrawal behavior.
- [Main.java](Main.java): Demonstrates usage of `Account` and `SavingsAccount` classes.

## How to Run

1. **Compile all Java files:**
   javac Account.java SavingsAccount.java Main.java

2. **Run the program:**
   java Main

## Features

- Create accounts with an initial balance.
- Deposit and withdraw funds.
- View account balance and transaction history.
- Savings accounts can accrue interest.

## Example Output

```
Deposited: 2000.0 | Current Balance: 7000.0
Withdrawn: 1500.0 | Current Balance: 5500.0
Account Holder: Sharmin | Balance: 5500.0
Transaction History:
 - Account created with balance: 5000.0
 - Deposited: 2000.0
 - Withdrawn: 1500.0

--- Savings Account Demo ---
Deposited: 5000.0 | Current Balance: 15000.0
Processing withdrawal from Savings Account...
Withdrawn: 2000.0 | Current Balance: 13000.0
Account Holder: Sharmin | Balance: 13000.0
Deposited: 650.0 | Current Balance: 13650.0
Interest added: 650.0
Transaction History:
 - Account created with balance: 10000.0
 - Deposited: 5000.0
 - Withdrawn: 2000.0
 - Deposited: 650.0
```

## License

This project is for educational purposes.