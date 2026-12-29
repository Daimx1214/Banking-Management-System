# Banking Management System (C++)

A console-based banking application written in C++, built as a university Object-Oriented Programming project. It models a bank account with encapsulation and demonstrates an inheritance-based account hierarchy.

## Overview

The repository contains two standalone programs:

| File | Description |
|---|---|
| `Banking system.cpp` | Menu-driven single-account program built around a `BankAccount` class with private account number, holder name and balance. |
| `Inheritance 2(Banking System).cpp` | Inheritance exercise: a base `Account` class (account number, balance, virtual functions) extended by `SavingsAccount` and `CheckingAccounts`. |

## Features

- Open an account with holder details
- Deposit money with input validation
- Withdraw money with insufficient-balance checks
- View account details and current balance
- Loop-driven console menu (Deposit / Withdraw / Account Detail / Exit)
- Private data members with access through member functions (encapsulation)
- Account class hierarchy using inheritance and virtual functions

## Tech Stack

- **Language:** C++
- **Concepts:** Classes and objects, encapsulation, inheritance, virtual functions, menu-driven console I/O
- **Compiler:** g++ (or any standard C++ compiler)

## How to Compile & Run

```bash
git clone https://github.com/Daimx1214/Banking-Management-System.git
cd Banking-Management-System

# Main menu-driven program
g++ "Banking system.cpp" -o banking
./banking

# Inheritance-based version
g++ "Inheritance 2(Banking System).cpp" -o banking-inheritance
./banking-inheritance
```

On Windows, run `banking.exe` instead of `./banking`.

## Learning Outcomes

- Modelling a real-world system (bank account) as a class
- Protecting data with private members and controlled member functions
- Validating user input and guarding against invalid withdrawals
- Extending a base class into specialised account types

## Possible Extensions

- PIN/password authentication
- File handling for persistent account data
- Multiple accounts with transaction history

## Author

**Daim Ali** — BS Computer Science student at MNS University of Agriculture, Multan, focused on .NET development, problem solving and software engineering.

- Portfolio: https://daim-portfolio-wine.vercel.app
- LinkedIn: https://www.linkedin.com/in/daimx1214
- Fiverr: https://www.fiverr.com/daimx1214
- Email: daimx1214@gmail.com
