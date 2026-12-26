# MongoDB CRUD Operations — Advanced Database Systems (ADBS) Practical Assignment

A complete, structured academic project demonstrating **Create, Read, Update, and Delete (CRUD)** operations using **pure MQL (MongoDB Query Language)** in `.mongodb` files across **4 MongoDB databases**:

1. **`Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya`** — University Management System (`courses`, `students`)
2. **`Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana`** — E-Commerce Order & Inventory System (`products`, `orders`)
3. **`Trichipalli_Yekya_Parampeel_Parambatur`** — Hospital Patient & Appointment System (`patients`, `appointments`)
4. **`Chinnaswami_Muthuswami_Venugopal_Iyer`** — Digital Library Management System (`books`, `members`)

> **Database Naming Note:** MongoDB does not allow spaces in database names and enforces a **64-byte maximum length**. Spaces in the 4 requested names are replaced with underscores (`_`), keeping every database name 100% valid (47, 55, 38, and 37 bytes respectively).

> **Why `.mongodb` / MQL?** MongoDB's native query language is **MQL (MongoDB Query Language)**, which uses JSON/BSON documents and collection commands (`use <db>`, `show dbs`, `db.collection.find(...)`, etc.). Under the hood, `mongosh` runs on a JavaScript runtime, so these files use the `.mongodb` Playground extension in **pure MQL** with zero JavaScript boilerplate (`const`, `printjson`, etc.).

> **Note on Outputs:** The terminal images and `.txt` logs in `outputs/` are **illustrative expected `mongosh` outputs** rendered to match the exact MQL queries defined in `scripts/*.mongodb` (MongoDB was not installed locally on this machine). Running the queries against a live MongoDB server will produce the same results with newly generated `ObjectId` values.

---

## Aim & Objectives

- **Aim:** To design document schemas and perform comprehensive CRUD operations across 4 MongoDB databases using pure MQL.
- **Objectives:**
  - Model embedded documents, arrays, nested objects, dates (`ISODate`), and logical references across 4 domains.
  - Perform **Create** operations (`insertOne`, `insertMany`).
  - Perform **Read** operations (`find`, `findOne`, projections, `$gte`, `$lte`, `$gt`, `$in`, `$or`, `$exists`, `$regex`, `$elemMatch`, `sort`, `skip`, `limit`, `countDocuments`).
  - Perform **Update** operations (`updateOne`, `updateMany`, `replaceOne`, `findOneAndUpdate`, `upsert: true`, `$set`, `$unset`, `$inc`, `$mul`, `$push`, `$pull`, `$addToSet`, `$pop`, `$rename`).
  - Perform **Delete** operations (`deleteOne`, `deleteMany`, `findOneAndDelete`).

---

## Project Structure

```text
ADBS-AcademicProject/
├── README.md
├── ASSIGNMENT_REPORT.md
├── scripts/
│   ├── 01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya.mongodb
│   ├── 02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana.mongodb
│   ├── 03_Trichipalli_Yekya_Parampeel_Parambatur.mongodb
│   ├── 04_Chinnaswami_Muthuswami_Venugopal_Iyer.mongodb
│   └── all_databases.mongodb
└── outputs/
    ├── 00_databases_overview.png
    ├── 00_databases_overview.txt
    ├── 01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya_output.png
    ├── 01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya_output.txt
    ├── 02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana_output.png
    ├── 02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana_output.txt
    ├── 03_Trichipalli_Yekya_Parampeel_Parambatur_output.png
    ├── 03_Trichipalli_Yekya_Parampeel_Parambatur_output.txt
    ├── 04_Chinnaswami_Muthuswami_Venugopal_Iyer_output.png
    └── 04_Chinnaswami_Muthuswami_Venugopal_Iyer_output.txt
```

---

## Databases & CRUD Coverage Matrix

| # | Database Name (MongoDB-valid) | Bytes | Domain | Collections | Initial → Final Docs | Key Operators Demonstrated |
| :- | :--- | :---: | :--- | :--- | :---: | :--- |
| 1 | `Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya` | 47 | University | `courses`, `students` | (3, 5) → (3, 3) | `insertOne`, `insertMany`, `$gte`, dot-notation, `sort`, `limit`, `$set`, `$addToSet`, `$inc`, `$pull`, `$size` |
| 2 | `Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana` | 55 | E-Commerce | `products`, `orders` | (5, 3) → (5, 2) | `$gt`, `$gte`, `$lte`, `$or`, `skip`, `limit`, `$mul`, `findOneAndUpdate`, `upsert: true`, `deleteMany` |
| 3 | `Trichipalli_Yekya_Parampeel_Parambatur` | 38 | Hospital | `patients`, `appointments` | (4, 4) → (3, 3) | `$in`, `ISODate` range, `$exists`, `$push`, `$unset`, `replaceOne`, `findOneAndDelete` |
| 4 | `Chinnaswami_Muthuswami_Venugopal_Iyer` | 37 | Library | `books`, `members` | (4, 3) → (3, 3) | `$regex` (`i`), `$elemMatch`, `$inc`, `$push`, `$pop`, `$rename`, `deleteOne` |

---

## Databases Overview

![All 4 Databases Overview](outputs/00_databases_overview.png)

---

## Database Schemas & Expected Outputs

### 1. `Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya` — University Management System

- **Display Name:** Prabhakarna Sripalawardhana Atapattu Jayasuriya
- **Collections:** `students` (embedded `address`, `enrolledCourses` array), `courses`
- **MQL File:** [01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya.mongodb](scripts/01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya.mongodb)

```mermaid
erDiagram
    STUDENTS {
        string studentId PK
        string name
        string email
        string department
        int semester
        double cgpa
        array enrolledCourses
        object address
        bool active
    }
    COURSES {
        string courseCode PK
        string title
        string department
        int credits
        string instructor
        int maxCapacity
        int enrolledCount
    }
    STUDENTS }o--o{ COURSES : enrolls_in
```

![Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya CRUD Output](outputs/01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya_output.png)

---

### 2. `Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana` — E-Commerce Order & Inventory System

- **Display Name:** Laxmansriramkrishna Shivavenkata Rajasekara Sriniwasana
- **Collections:** `products` (`sku`, `price`, `stock`, `rating`, `tags`), `orders` (embedded `items[]` subdocuments, `orderDate`)
- **MQL File:** [02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana.mongodb](scripts/02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana.mongodb)

```mermaid
erDiagram
    PRODUCTS {
        string sku PK
        string name
        string category
        double price
        int stock
        double rating
        array tags
    }
    ORDERS {
        string orderId PK
        string customer
        array items
        double totalAmount
        string status
        date orderDate
    }
    ORDERS }o--|{ PRODUCTS : contains
```

![Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana CRUD Output](outputs/02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana_output.png)

---

### 3. `Trichipalli_Yekya_Parampeel_Parambatur` — Hospital Patient & Appointment System

- **Display Name:** Trichipalli Yekya Parampeel Parambatur
- **Collections:** `patients` (`patientId`, `bloodGroup`, `allergies[]`, `ward`, `admitted`), `appointments` (`apptId`, `patientId`, `doctor`, `date`, `fee`, `status`)
- **MQL File:** [03_Trichipalli_Yekya_Parampeel_Parambatur.mongodb](scripts/03_Trichipalli_Yekya_Parampeel_Parambatur.mongodb)

```mermaid
erDiagram
    PATIENTS {
        string patientId PK
        string name
        int age
        string bloodGroup
        array allergies
        string ward
        bool admitted
        string contact
    }
    APPOINTMENTS {
        string apptId PK
        string patientId FK
        string doctor
        string department
        date date
        int fee
        string status
    }
    PATIENTS ||--o{ APPOINTMENTS : schedules
```

![Trichipalli_Yekya_Parampeel_Parambatur CRUD Output](outputs/03_Trichipalli_Yekya_Parampeel_Parambatur_output.png)

---

### 4. `Chinnaswami_Muthuswami_Venugopal_Iyer` — Digital Library Management System

- **Display Name:** Chinnaswami Muthuswami Venugopal Iyer
- **Collections:** `books` (`isbn`, `title`, `author`, `genre`, `year`, `copiesTotal`, `copiesAvailable`), `members` (`memberId`, `membership`, `borrowedBooks[]`, `pendingFine`)
- **MQL File:** [04_Chinnaswami_Muthuswami_Venugopal_Iyer.mongodb](scripts/04_Chinnaswami_Muthuswami_Venugopal_Iyer.mongodb)

```mermaid
erDiagram
    BOOKS {
        string isbn PK
        string title
        string author
        string genre
        int year
        int copiesTotal
        int copiesAvailable
    }
    MEMBERS {
        string memberId PK
        string name
        string membership
        array borrowedBooks
        int pendingFine
    }
    MEMBERS }o--o{ BOOKS : borrows
```

![Chinnaswami_Muthuswami_Venugopal_Iyer CRUD Output](outputs/04_Chinnaswami_Muthuswami_Venugopal_Iyer_output.png)

---

## How to Run Locally (Optional)

If you have MongoDB Server and `mongosh` installed (e.g., via Homebrew on macOS: `brew tap mongodb/brew && brew install mongodb-community mongosh && brew services start mongodb-community`), run:

```bash
# Pipe any pure MQL file directly into mongosh
mongosh < scripts/01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya.mongodb
mongosh < scripts/02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana.mongodb
mongosh < scripts/03_Trichipalli_Yekya_Parampeel_Parambatur.mongodb
mongosh < scripts/04_Chinnaswami_Muthuswami_Venugopal_Iyer.mongodb

# Verify all 4 databases together
mongosh < scripts/all_databases.mongodb
```

You can also open any `.mongodb` file directly in **MongoDB for VS Code** (Playground) or paste the queries into **MongoDB Compass** (`_MONGOSH` tab). All files reset their own collections before inserting sample records, so they are safe and idempotent to re-run.

---

## Full Practical Report

See [ASSIGNMENT_REPORT.md](ASSIGNMENT_REPORT.md) for the formatted lab manual write-up covering Theory, Problem Statement, Queries, Expected Results, and Conclusion.
