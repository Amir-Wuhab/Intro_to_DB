# Online Bookstore Database

A MySQL schema for a small online bookstore, with a Python script that creates the database. Built during the ALX *Intro to Databases* module.

## Schema

```mermaid
erDiagram
    Authors ||--o{ Books : writes
    Customers ||--o{ Orders : places
    Orders ||--o{ Order_Details : contains
    Books ||--o{ Order_Details : "appears in"
```

| Table | What it stores |
|---|---|
| `Authors` | Author names |
| `Books` | Title, author, price and publication date |
| `Customers` | Name, unique email and address |
| `Orders` | Which customer ordered, and when |
| `Order_Details` | The books and quantities in each order |

## Run it

You need Python 3 and a running MySQL server.

```bash
pip install -r requirements.txt
export MYSQL_PASSWORD="your-password"     # PowerShell: $env:MYSQL_PASSWORD="your-password"
python MySQLServer.py                      # creates the database
mysql -u root -p < alx_book_store.sql      # creates the tables
```

`MYSQL_HOST` and `MYSQL_USER` are optional and default to `localhost` and `root`.
