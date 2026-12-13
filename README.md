# Academic Travel & Expense Manager

An **Oracle APEX** application for managing student study trips and their expenses. It uses a normalized 5-table relational model, master-detail data entry, automatic currency conversion to EUR in PL/SQL, and a budget-vs-actual dashboard.

Built as a practical lab for the *ERP Systems / Enterprise IT* course at **Riga Technical University (RTU)**, December 2026.

![Dashboard](screenshots/01-dashboard.png)

---

## Features

- **Normalized relational schema (3NF)**: 5 tables linked by primary keys, foreign keys and `CHECK` constraints.
- **Master-detail page**: each trip is the master record, and its expense items are edited inline in an Interactive Grid.
- **Automatic EUR conversion**: a Dynamic Action runs server-side PL/SQL when the currency or the amount changes. It looks up the exchange rate in the `CURRENCIES` table and fills in `AMOUNT_EUR`.
- **Readable foreign keys**: shared Lists of Values show names ("Anna Ozolina (STU-2026-014)") in place of numeric IDs.
- **Analytics dashboard**: a 4-table `JOIN` report (budget, spent and remaining per trip) and a pie chart of spending by category.
- **Admin pages**: Interactive Report + modal form pages to manage departments, students and exchange rates.

## Tech stack

| Layer | Technology |
|---|---|
| Low-code platform | Oracle APEX 26.1 |
| Database | Oracle Database (Oracle Academy workspace) |
| Business logic | SQL, PL/SQL (Dynamic Actions) |
| UI | Universal Theme 42, Interactive Report / Interactive Grid, Oracle JET charts |

## Data model

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : employs
    STUDENTS ||--o{ TRIPS : requests
    TRIPS ||--o{ EXPENSE_ITEMS : contains
    CURRENCIES ||--o{ EXPENSE_ITEMS : "priced in"

    DEPARTMENTS {
        NUMBER department_id PK
        VARCHAR2 dept_code UK
        VARCHAR2 dept_name
        NUMBER annual_budget
    }
    STUDENTS {
        NUMBER student_id PK
        NUMBER department_id FK
        VARCHAR2 full_name
        VARCHAR2 email UK
        VARCHAR2 matric_no UK
    }
    TRIPS {
        NUMBER trip_id PK
        NUMBER student_id FK
        VARCHAR2 trip_title
        VARCHAR2 destination
        DATE start_date
        DATE end_date
        NUMBER approved_budget
        VARCHAR2 status
    }
    CURRENCIES {
        VARCHAR2 currency_code PK
        VARCHAR2 currency_name
        VARCHAR2 symbol
        NUMBER rate_to_eur
        DATE last_updated
    }
    EXPENSE_ITEMS {
        NUMBER expense_id PK
        NUMBER trip_id FK
        VARCHAR2 currency_code FK
        VARCHAR2 expense_title
        VARCHAR2 category
        DATE expense_date
        NUMBER original_amount
        NUMBER amount_eur
        VARCHAR2 payment_method
    }
```

Main constraints:
- `TRIPS.status` must be one of `Draft`, `Approved`, `Completed` or `Cancelled`, and `end_date >= start_date`.
- `EXPENSE_ITEMS.category` must be one of `Travel`, `Lodging`, `Food`, `Conference Fee` or `Supplies`.
- Deleting a trip also deletes its expense items (`ON DELETE CASCADE`).

## Screenshots

| Trip with its expense items (master-detail) | Student trips |
|---|---|
| ![Master-detail](screenshots/02-trip-expenses-master-detail.png) | ![Student trips](screenshots/03-student-trips.png) |

| Students (department shown by name) | Database tables |
|---|---|
| ![Students](screenshots/04-students.png) | ![Tables](screenshots/05-tables.png) |

## Repository structure

```
.
├── apex/
│   └── f9309.sql                     # APEX application export
├── database/
│   └── 01_schema_and_seed.sql        # Tables, constraints and sample data
├── screenshots/
└── README.md
```

## Installation

You need an Oracle APEX workspace. A free one is available on [apex.oracle.com](https://apex.oracle.com) or through Oracle Academy.

1. **Create the database objects.**
   Go to *SQL Workshop → SQL Scripts → Upload* and upload `database/01_schema_and_seed.sql`, then click **Run**.
   The final query should return `3 / 4 / 6 / 4 / 6` (departments / students / currencies / trips / expenses).
2. **Import the application.**
   Go to *App Builder → Import*, select `apex/f9309.sql` and follow the wizard. Choose **Auto Assign New Application ID** if application 9309 already exists in your instance.
3. **Run it.**
   Click **Run Application** and sign in with your workspace credentials.

## Implementation notes

**EUR conversion.** The rates in `CURRENCIES` are stored as *1 EUR = X units of the currency* (for example USD = 1.08 and JPY = 163.5). So the amount in EUR is `original_amount / rate_to_eur`. The Dynamic Action is attached to the `CURRENCY_CODE` and `ORIGINAL_AMOUNT` columns of the grid:

```sql
DECLARE
    l_rate currencies.rate_to_eur%TYPE;
BEGIN
    IF :CURRENCY_CODE IS NOT NULL AND :ORIGINAL_AMOUNT IS NOT NULL THEN
        SELECT rate_to_eur INTO l_rate
          FROM currencies
         WHERE currency_code = :CURRENCY_CODE;
        :AMOUNT_EUR := ROUND(:ORIGINAL_AMOUNT / l_rate, 2);
    ELSE
        :AMOUNT_EUR := NULL;
    END IF;
END;
```

**A read-only column that is still saved.** In an Interactive Grid, setting a column to *Read Only* stops it from rendering an editable field. The Dynamic Action then cannot write the computed value, and the `NOT NULL` insert fails. The fix is to leave the column editable and lock it with the HTML attributes `readonly tabindex="-1"` (*Advanced → Custom Attributes*). Users cannot type in it, but the computed value is still submitted and saved.

**Master-detail link.** The grid is filtered with `TRIP_ID = :P3_TRIP_ID`, and the hidden `TRIP_ID` column defaults to `P3_TRIP_ID`. Every new expense is therefore attached to the trip on screen.

## Author

**Mohamed AYEVA**, engineering student (3iL Ingénieurs, Limoges), Erasmus exchange at Riga Technical University.
