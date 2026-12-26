# MongoDB CRUD Operations — Advanced Database Systems (ADBS) Practical Assignment

A complete, structured academic project demonstrating **Create, Read, Update, and Delete (CRUD)** operations using **pure MQL (MongoDB Query Language)** in `.mongodb` files across **4 MongoDB databases**:

1. **`university_db`** — University Management System (`courses`, `students`)
2. **`ecommerce_db`** — E-Commerce Order & Inventory System (`products`, `orders`)
3. **`hospital_db`** — Hospital Patient & Appointment System (`patients`, `appointments`)
4. **`library_db`** — Digital Library Management System (`books`, `members`)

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
│   ├── 01_university_db.mongodb
│   ├── 02_ecommerce_db.mongodb
│   ├── 03_hospital_db.mongodb
│   ├── 04_library_db.mongodb
│   └── all_databases.mongodb
└── outputs/
    ├── 00_databases_overview.png
    ├── 00_databases_overview.txt
    ├── 01_university_db_output.png
    ├── 01_university_db_output.txt
    ├── 02_ecommerce_db_output.png
    ├── 02_ecommerce_db_output.txt
    ├── 03_hospital_db_output.png
    ├── 03_hospital_db_output.txt
    ├── 04_library_db_output.png
    └── 04_library_db_output.txt
```

---

## Databases & CRUD Coverage Matrix

| # | Database | Collections | Initial → Final Docs | Key Operators Demonstrated |
| :- | :--- | :--- | :---: | :--- |
| 1 | `university_db` | `courses`, `students` | (3, 5) → (3, 3) | `insertOne`, `insertMany`, `$gte`, dot-notation, `sort`, `limit`, `$set`, `$addToSet`, `$inc`, `$pull`, `$size` |
| 2 | `ecommerce_db` | `products`, `orders` | (5, 3) → (5, 2) | `$gt`, `$gte`, `$lte`, `$or`, `skip`, `limit`, `$mul`, `findOneAndUpdate`, `upsert: true`, `deleteMany` |
| 3 | `hospital_db` | `patients`, `appointments` | (4, 4) → (3, 3) | `$in`, `ISODate` range, `$exists`, `$push`, `$unset`, `replaceOne`, `findOneAndDelete` |
| 4 | `library_db` | `books`, `members` | (4, 3) → (3, 3) | `$regex` (`i`), `$elemMatch`, `$inc`, `$push`, `$pop`, `$rename`, `deleteOne` |

---

## Databases Overview

![All 4 Databases Overview](outputs/00_databases_overview.png)

---

## Database Schemas & Expected Outputs

### 1. `university_db` — University Management System

- **Collections:** `students` (embedded `address`, `enrolledCourses` array), `courses`
- **MQL File:** [01_university_db.mongodb](scripts/01_university_db.mongodb)
- **Sample Students:**
  - `S101` — Prabhakarna Sripalawardhana Atapattu Jayasuriya
  - `S102` — Laxmansriramkrishna Shivavenkata Rajasekara Sriniwasana
  - `S103` — Trichipalli Yekya Parampeel Parambatur
  - `S104` — Chinnaswami Muthuswami Venugopal Iyer
  - `S105` — Vikram Singh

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

![university_db CRUD Output](outputs/01_university_db_output.png)

---

### 2. `ecommerce_db` — E-Commerce Order & Inventory System

- **Collections:** `products` (`sku`, `price`, `stock`, `rating`, `tags`), `orders` (embedded `items[]` subdocuments, `orderDate`)
- **MQL File:** [02_ecommerce_db.mongodb](scripts/02_ecommerce_db.mongodb)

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

![ecommerce_db CRUD Output](outputs/02_ecommerce_db_output.png)

---

### 3. `hospital_db` — Hospital Patient & Appointment System

- **Collections:** `patients` (`patientId`, `bloodGroup`, `allergies[]`, `ward`, `admitted`), `appointments` (`apptId`, `patientId`, `doctor`, `date`, `fee`, `status`)
- **MQL File:** [03_hospital_db.mongodb](scripts/03_hospital_db.mongodb)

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

![hospital_db CRUD Output](outputs/03_hospital_db_output.png)

---

### 4. `library_db` — Digital Library Management System

- **Collections:** `books` (`isbn`, `title`, `author`, `genre`, `year`, `copiesTotal`, `copiesAvailable`), `members` (`memberId`, `membership`, `borrowedBooks[]`, `pendingFine`)
- **MQL File:** [04_library_db.mongodb](scripts/04_library_db.mongodb)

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

![library_db CRUD Output](outputs/04_library_db_output.png)

---

## How to Run Locally (Optional)

If you have MongoDB Server and `mongosh` installed (e.g., via Homebrew on macOS: `brew tap mongodb/brew && brew install mongodb-community mongosh && brew services start mongodb-community`), run:

```bash
# Pipe any pure MQL file directly into mongosh
mongosh < scripts/01_university_db.mongodb
mongosh < scripts/02_ecommerce_db.mongodb
mongosh < scripts/03_hospital_db.mongodb
mongosh < scripts/04_library_db.mongodb

# Verify all 4 databases together
mongosh < scripts/all_databases.mongodb
```

You can also open any `.mongodb` file directly in **MongoDB for VS Code** (Playground) or paste the queries into **MongoDB Compass** (`_MONGOSH` tab). All files reset their own collections before inserting sample records, so they are safe and idempotent to re-run.

---

## Full Practical Report

See [ASSIGNMENT_REPORT.md](ASSIGNMENT_REPORT.md) for the formatted lab manual write-up covering Theory, Problem Statement, Queries, Expected Results, and Conclusion.
