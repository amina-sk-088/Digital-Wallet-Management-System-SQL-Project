# Digital Wallet Database Management System

A SQL-based Digital Wallet Database Management System built using **MySQL**. This project demonstrates relational database design and core SQL operations for managing users, wallets, transactions, and beneficiaries.

## Project Overview

The database supports common digital-wallet operations, including:

- Managing user and wallet records
- Recording credit and debit transactions
- Maintaining beneficiary details
- Checking wallet balances and statuses
- Transferring funds between wallets
- Tracking wallet status changes

This is a database project implemented with SQL and the MySQL Command Line Client. It does not include a frontend or backend application.

## Technology Stack

- **Database:** MySQL 8.0
- **Language:** SQL
- **Tool:** MySQL Command Line Client

## Database Schema

The project includes these main tables:

| Table | Purpose |
|---|---|
| `Users` | Stores user information |
| `Wallets` | Stores wallet details, balances, and statuses |
| `Transactions` | Records credit and debit transactions |
| `Beneficiaries` | Stores beneficiary details for users |
| `WalletStatusLog` | Records wallet status changes |
| `TCL_Practice` | Used for transaction-control-language practice |

### Relationships

- Each wallet is associated with a user through `user_id`.
- Each transaction is associated with a wallet through `wallet_id`.
- Each beneficiary record is associated with a user and a beneficiary wallet.
- Foreign keys maintain referential integrity between related tables.

## Features and SQL Concepts

- Database and table creation
- Primary keys, foreign keys, and constraints
- `INSERT`, `SELECT`, `UPDATE`, and `DELETE`
- Filtering, sorting, and pattern matching
- Aggregate functions: `COUNT`, `SUM`, `AVG`, `MAX`, and `MIN`
- `GROUP BY` and subqueries
- `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`
- Views for reusable query results
- Stored procedures for wallet operations
- Trigger-based wallet status logging
- Transaction control using `COMMIT`, `ROLLBACK`, and `SAVEPOINT`

## Stored Procedures

The project includes the following stored procedures:

- `AddMoney` — adds money to a wallet.
- `WithdrawMoney` — withdraws money after checking the wallet and available balance.
- `TransferMoney` — transfers money between wallets and records the corresponding debit and credit transactions.

The transfer procedure uses transaction handling and row locking to help maintain consistent wallet balances.

## Views

- `UserWalletDetails`
- `TransactionDetails`
- `BeneficiaryCount`

## Trigger

- `WalletStatusUpdate` — records the previous and updated wallet status in `WalletStatusLog` when a wallet's status changes.

## How to Run

1. Install MySQL 8.0 and open the MySQL Command Line Client.
2. Create the database and select it:

   ```sql
   CREATE DATABASE DigitalWalletDB;
   USE DigitalWalletDB;
   ```

3. Execute the SQL statements from the project script in their original order.
4. Run the sample queries to inspect users, wallets, transactions, and beneficiaries.
5. Call the stored procedures to practise adding money, withdrawing money, and transferring money.

> Run the table-creation statements before inserting data, and create the required tables before defining views, procedures, and triggers.

## Learning Outcomes

Through this project, I practised relational database design, writing SQL queries, working with constraints and joins, creating stored procedures and triggers, and managing transactions in MySQL.

## Author

**Amina Shaik**

GitHub: [amina-sk-088](https://github.com/amina-sk-088)
