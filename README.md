# FinGuard AI

FinGuard AI is a Python-based financial ledger application that models bank accounts and transactions, validates financial data, and tracks account balances.

## Features

- Create and model financial accounts.
- Support different account types: Savings, Current, and Business.
- Create and validate financial transactions.
- Deposit money into accounts.
- Withdraw money from accounts.
- Prevent withdrawals that exceed the available balance.
- Use Python's Decimal type for accurate monetary calculations.
- Validate account and transaction data using Pydantic.
- Include automated tests using pytest.

## Technologies Used

- **Python 3.12+** – Core programming language.
- **Pydantic** – Data validation and modelling.
- **Decimal** – Accurate monetary calculations.
- **pytest** – Automated testing.
- **Black** – Code formatting.
- **uv** – Python project and dependency management.

## Installation

### 1. Clone the repository

    ```bash
    git clone https://github.com/UthmanTY/fin_guard_ai.git

    cd fin_guard_ai

    uv sync

## Running Tests

    To run the test suite, execute:

    ```bash
    uv run pytest

    uv run pytest -v

## Usage

    The application provides functions for creating accounts and performing deposits and withdrawals.

    Example:

    ```python
    from decimal import Decimal
    from ledger.models import Account, AccountType
    from ledger.engine import deposit, withdraw

    # Create an account
    account = Account(
        account_name="John Doe",
        account_type=AccountType.SAVINGS,
        account_balance=Decimal("1000.00")
    )

    # Deposit money
    account = deposit(account, Decimal("500.00"))

    # Withdraw money
    account = withdraw(account, Decimal("200.00"))

    print(account.account_balance)


    **Expected output:**

    ```text
    1300.00

## Project Structure

    ```text
    fin_guard_ai/
    │
    ├── src/
    │   ├── fin_guard_ai/
    │   │   └── __init__.py
    │   │
    │   └── ledger/
    │       ├── __init__.py
    │       ├── models.py
    │       └── engine.py
    │
    ├── tests/
    │   └── test_ledger.py
    │
    ├── .gitignore
    ├── .python-version
    ├── pyproject.toml
    ├── uv.lock
    └── README.md

## Project Purpose

    FinGuard AI was developed to practise Python software engineering concepts, including object-oriented data modelling, data validation, financial transaction processing, exception handling, and automated testing.

    The project demonstrates the application of these concepts in building a simple financial ledger system.