# TechCart — Database Engineering & Data Virtualization

![Python](https://img.shields.io/badge/Python-3.14-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791)
![SQL](https://img.shields.io/badge/SQL-PL%2FpgSQL-orange)
![Tests](https://img.shields.io/badge/SQL%20Test%20Scripts-3%2F3%20Passed-brightgreen)
![Status](https://img.shields.io/badge/Status-Academic%20Prototype-blue)

A relational database and data virtualization system designed
for an e-commerce mobile application.

TechCart combines PostgreSQL-managed inventory with external
product data through a unified Python data-access interface,
while maintaining transactional integrity for local purchases.

## Project Overview

Developed as part of CS533 — Mobile Computing.

This repository contains my database engineering and data
virtualization contribution to the collaborative TechCart
e-commerce application.

The standalone implementation focuses on relational database
design, transactional checkout, inventory management, and
integration of heterogeneous product data sources.

## My Role

**Sapan Khadka — Database Developer & Data Virtualization Developer**

Responsibilities and contributions:

- Designed the relational database schema and entity relationships.
- Implemented PostgreSQL tables, constraints, and sample data.
- Developed transactional checkout logic using PL/pgSQL.
- Implemented inventory updates and historical purchase-price storage.
- Developed the Python database-access layer using Psycopg.
- Integrated external product data through the DummyJSON API.
- Designed a unified product representation across data sources.
- Implemented external API failure handling.
- Developed and executed database verification scripts.
- Documented database architecture and backend integration requirements.

## Key Features

| Feature | Description |
|---|---|
| Relational database | Seven interconnected PostgreSQL tables |
| Transactional checkout | Order creation, inventory reduction, and cart clearing |
| Inventory validation | Rejects purchases exceeding available stock |
| Price preservation | Stores purchase-time prices independently of catalog prices |
| Data virtualization | Combines local and external products without persisting external inventory |
| Unified identifiers | Distinguishes local and external product sources |
| Failure recovery | Preserves local catalog availability during external API failures |
| Data integrity | Primary keys, foreign keys, uniqueness and check constraints |

## System Architecture

```mermaid
flowchart TD
    A["Backend / Application Integration Boundary"]
    A --> B["Data Virtualization Layer"]
    B --> C["Python Data Access Layer"]
    B --> D["DummyJSON REST API"]
    C --> E[("PostgreSQL Database")]
    E --> F["Local Product Catalog"]
    E --> G["Transactional Checkout"]
    D --> H["External Product Catalog"]
    F --> I["Unified Product Representation"]
    H --> I
    I --> J["Local: Purchasable When In Stock"]
    I --> K["External: Browse Only"]
```

The application integration boundary represents the intended
consumer of this standalone database component. HTTP endpoints
and Android application code are outside this repository.

## Database Architecture

The relational schema contains seven tables:

| Table | Purpose |
|---|---|
| users | Customer records |
| categories | Product classification |
| products | Product information, pricing and inventory |
| carts | Customer shopping carts |
| cart_items | Products and quantities in shopping carts |
| orders | Purchase transactions |
| order_items | Purchased products and historical unit prices |

### Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o| carts : owns
    users ||--o{ orders : places
    categories ||--o{ products : contains
    carts ||--o{ cart_items : contains
    products ||--o{ cart_items : appears_in
    orders ||--o{ order_items : contains
    products ||--o{ order_items : appears_in

    users {
        bigint user_id PK
        varchar name
        varchar email UK
        text password_hash
    }

    categories {
        bigint category_id PK
        varchar name UK
    }

    products {
        bigint product_id PK
        bigint category_id FK
        varchar name
        numeric price
        integer stock_quantity
    }

    carts {
        bigint cart_id PK
        bigint user_id FK,UK
    }

    cart_items {
        bigint cart_item_id PK
        bigint cart_id FK
        bigint product_id FK
        integer quantity
    }

    orders {
        bigint order_id PK
        bigint user_id FK
        timestamptz order_date
        numeric total_amount
        varchar status
    }

    order_items {
        bigint order_item_id PK
        bigint order_id FK
        bigint product_id FK
        integer quantity
        numeric unit_price
    }
```

The diagram above summarizes the principal attributes.
The complete schema is available in [schema.sql](schema.sql).

## Transactional Checkout

The PostgreSQL function `checkout_cart(user_id)` performs
database-side checkout operations.

```mermaid
flowchart TD
    A["Receive User ID"] --> B["Find and Lock Cart"]
    B --> C{"Cart Exists?"}
    C -->|No| X["Reject Checkout"]
    C -->|Yes| D{"Cart Contains Items?"}
    D -->|No| X
    D -->|Yes| E["Lock Product Records"]
    E --> F{"Sufficient Inventory?"}
    F -->|No| X
    F -->|Yes| G["Calculate Total"]
    G --> H["Create Order"]
    H --> I["Save Purchase Prices"]
    I --> J["Reduce Inventory"]
    J --> K["Clear Shopping Cart"]
    K --> L["Return Order ID"]
```

The checkout function uses database prices and preserves
purchase-time unit prices in order records.

Row-level locking is implemented for checkout operations.
Concurrent checkout behavior has not been independently
stress-tested.

## Data Virtualization

The Python virtualization layer combines:

- Local PostgreSQL products.
- External DummyJSON smartphones and laptops.

External products are retrieved on demand rather than copied
into the local database.

Both sources use a consistent product representation containing
identifiers, product names, categories, prices, currency,
inventory information and purchase eligibility.

### Example Unified Catalog Result

```json
{
  "counts": {
    "local": 8,
    "external": 21,
    "total": 29
  },
  "warnings": []
}
```

These counts were observed during verification.
External catalog availability and product counts may change.

Local identifiers use the `local:` prefix.
External identifiers use the `external:` prefix.

External products are marked as non-purchasable.
A consuming backend must enforce this restriction when
processing cart and checkout requests.

## Verified Results

| Verification | Observed Result |
|---|---|
| Database tables | 7 |
| Sample categories | 4 |
| Local products | 8 |
| External products | 21 |
| Combined catalog | 29 |
| SQL test scripts | 3/3 completed successfully |
| Checkout total | $349.97 |
| Historical price preservation | Verified |
| Empty cart rejection | Passed |
| Insufficient inventory rejection | Passed |
| Inventory restoration after rollback | Verified |
| Simulated external API outage | Passed |
| Local products available during outage | 8 |

See [Verification Results](docs/TEST_RESULTS.md) for the
testing environment, observed results, and limitations.

## Technology Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database management |
| SQL | Schema definition and database operations |
| PL/pgSQL | Transactional checkout function |
| Python | Data access and virtualization |
| Psycopg | PostgreSQL connectivity |
| DummyJSON | External product data |
| JSON | Unified product representation |
| Mermaid | Architecture and database modeling |
| Git and GitHub | Version control |

## Repository Structure

```text
TechCart-Database/
├── schema.sql
├── sample_data.sql
├── checkout.sql
├── data_layer.py
├── virtualization.py
├── test_cart.sql
├── test_order.sql
├── test_checkout.sql
├── ER_diagram.mmd
├── database_notes.md
├── requirements.txt
├── docs/
│   └── TEST_RESULTS.md
└── README.md
```

## Installation and Setup

### Requirements

- PostgreSQL
- Python 3
- Internet connectivity for live external catalog retrieval

Verified using PostgreSQL 15.18 and Python 3.14.6.

### Clone the Repository

```bash
git clone https://github.com/sapan-khadka/TechCart-Database.git
cd TechCart-Database
```

### Initialize a New Database

Use a new, empty database.

```bash
createdb techcart
psql -d techcart -v ON_ERROR_STOP=1 -1 -f schema.sql
psql -d techcart -v ON_ERROR_STOP=1 -1 -f sample_data.sql
psql -d techcart -v ON_ERROR_STOP=1 -1 -f checkout.sql
```

### Install Python Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The default connection uses the local PostgreSQL database
named `techcart` and the current operating-system user's
PostgreSQL role.

Set the `DATABASE_URL` environment variable to configure
a different database connection.

### Retrieve Local Products

```bash
python data_layer.py
```

### Retrieve the Unified Catalog

```bash
python virtualization.py
```

## Running Database Tests

Use a disposable test database initialized with the schema,
sample data, and checkout function.

```bash
psql -d techcart_portfolio_test -v ON_ERROR_STOP=1 -P pager=off -f test_cart.sql
psql -d techcart_portfolio_test -v ON_ERROR_STOP=1 -P pager=off -f test_order.sql
psql -d techcart_portfolio_test -v ON_ERROR_STOP=1 -P pager=off -f test_checkout.sql
```

The scripts roll back temporary database records and changes.

Some verification scenarios use displayed query results,
while negative checkout scenarios explicitly check errors.

## Backend Integration

A Python backend can retrieve the unified catalog using:

```python
from virtualization import get_unified_products

result = get_unified_products()
```

The consuming backend is responsible for authentication,
authorization, cart ownership, order ownership, and rejection
of external product IDs during purchases.

## Current Limitations

- This repository is a standalone academic database component.
- HTTP endpoints and Android application code are not included.
- External products are browse-only.
- External requests are performed during catalog retrieval.
- External product availability depends on DummyJSON.
- PostgreSQL connection failures stop catalog retrieval.
- Local sample product image URLs are currently empty.
- Concurrent checkout behavior has not been stress-tested.
- Comprehensive security and production-readiness testing
  have not been performed.

## Potential Future Improvements

- Automated Python unit and integration tests.
- Concurrent checkout verification.
- External catalog caching.
- Database performance benchmarking.
- Migration management.
- Backend authorization and API integration verification.
- Continuous integration for database tests.

## Academic Context

Developed for CS533 — Mobile Computing as part of a
collaborative e-commerce application project.

This repository showcases the database and data virtualization
component rather than claiming ownership of the entire
team-developed application.

## Author

**Sapan Khadka**

Computer Science | Database Engineering | Software Engineering

[GitHub Profile](https://github.com/sapan-khadka)
