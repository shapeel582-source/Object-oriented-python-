# Python Banking System
## Project Overview
This project is a simple Python Banking System developed using Object-Oriented Programming (OOP) concepts.

It allows users to create a bank account, deposit money, withdraw money, check their balance, and view transaction history.

## Key Features
1. Account creation
2. Deposit money
3. Withdraw money
4. Check account balance
5. View transaction history
6. Savings account management

## OOP Concepts Used

### 1. Class and Object
BankAccount and SavingsAccount are classes. Objects are created to perform banking operations.

### 2. Constructor
The __init__() method initializes the account holder name, account number, balance, and transaction history.

### 3. Encapsulation
The account balance is stored using the _balance attribute and accessed through class methods.

### 4. Inheritance
SavingsAccount inherits the properties and methods of BankAccount.

### 5. Methods
Deposit, withdraw, check_balance, and transaction_history are used to perform banking operations.

## Class Diagram

BankAccount
|
|-- name
|-- account_number
|-- _balance
|-- transactions
|
|-- deposit()
|-- withdraw()
|-- check_balance()
|-- transaction_history()

        |
        | Inheritance
        |
SavingsAccount
|
|-- account_type()

## Learning Notes

Through this project, I learned how to:
- Create classes and objects in Python.
- Use constructors and methods.
- Understand encapsulation and inheritance.
- Develop a simple banking application.
- Maintain transaction history.
- Organize Python code using OOP principles.

## Programming Language
Python 3

## Conclusion
This project helped me understand the practical implementation of Object-Oriented Programming in Python by developing a simple Banking System.

