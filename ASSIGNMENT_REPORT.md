# Practical Assignment Report: MongoDB CRUD Operations

**Course:** Advanced Database Systems (ADBS)  
**Topic:** Implementation of CRUD Operations across 4 MongoDB Databases  
**Language:** MQL (MongoDB Query Language)  
**Tool / Shell:** MongoDB Shell (`mongosh`) / MongoDB Playground (`.mongodb`)  

---

## 1. Aim

To create 4 distinct MongoDB databases and perform complete **Create, Read, Update, and Delete (CRUD)** operations using pure MQL commands and query/update operators:

1. `Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya` (*Prabhakarna Sripalawardhana Atapattu Jayasuriya*, 47 bytes)
2. `Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana` (*Laxmansriramkrishna Shivavenkata Rajasekara Sriniwasana*, 55 bytes)
3. `Trichipalli_Yekya_Parampeel_Parambatur` (*Trichipalli Yekya Parampeel Parambatur*, 38 bytes)
4. `Chinnaswami_Muthuswami_Venugopal_Iyer` (*Chinnaswami Muthuswami Venugopal Iyer*, 37 bytes)

> **Naming Rule Note:** Spaces are replaced with underscores (`_`) because MongoDB prohibits spaces in database names and limits names to 64 bytes.

---

## 2. Theory

MongoDB is an open-source, document-oriented NoSQL database that stores records as flexible BSON (Binary JSON) documents inside collections.

| Operation | SQL Equivalent | MongoDB Methods Used |
| :--- | :--- | :--- |
| **Create** | `INSERT` | `insertOne()`, `insertMany()` |
| **Read** | `SELECT` | `find()`, `findOne()`, `countDocuments()`, `sort()`, `skip()`, `limit()` |
| **Update** | `UPDATE` | `updateOne()`, `updateMany()`, `replaceOne()`, `findOneAndUpdate()`, `upsert: true` |
| **Delete** | `DELETE` | `deleteOne()`, `deleteMany()`, `findOneAndDelete()` |

### Key Advantages Demonstrated
- **Flexible Schema:** Field additions (`$addToSet`, `$push`), removals (`$unset`), and renames (`$rename`) happen seamlessly without table-locking migrations.
- **Rich Embedded Data:** Subdocuments (`address`, `items[]`, `borrowedBooks[]`) reduce the need for multi-table joins.
- **Atomic Document Updates:** Operators such as `$inc`, `$mul`, `$pull`, and `$pop` modify values atomically inside a single document.

---

## 3. Practical Implementation Summary

> **Note:** Outputs shown in `outputs/*.png` and `outputs/*.txt` are **illustrative expected `mongosh` outputs** matching the exact MQL files under `scripts/`. MongoDB was not downloaded or executed locally during preparation.

### Database 1: `Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya`
- **File:** [scripts/01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya.mongodb](scripts/01_Prabhakarna_Sripalawardhana_Atapattu_Jayasuriya.mongodb)
- **Domain:** University Management System (`courses`, `students`)
- **Create:** Inserted 3 courses (`CS501`, `CS502`, `DS503`) and 5 students (`S101`–`S105`) using `insertMany` and `insertOne`.
- **Read:** Executed single-document lookup, CGPA range filtering (`$gte`), projection, descending sort, top-`N` limiting, count of `CS501` enrollees (`4`), and dot-notation nested query (`address.city: "Pune"`).
- **Update:** Updated `S101` with `$set` + `$addToSet`; incremented `semester` for 3 active semester-5 students with `updateMany` + `$inc`; removed `CS502` from `S103` using `$pull`; incremented `CS501.enrolledCount` from `48` to `50`.
- **Delete:** Removed inactive student `S104` (`deleteOne`) and students with zero enrolled courses (`S103`, `deleteMany` with `$size: 0`).
- **Final State:** `3` students (`S101`, `S102`, `S105`), `3` courses.

### Database 2: `Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana`
- **File:** [scripts/02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana.mongodb](scripts/02_Laxmansriramkrishna_Shivavenkata_Rajasekara_Sriniwasana.mongodb)
- **Domain:** E-Commerce Order & Inventory System (`products`, `orders`)
- **Create:** Inserted 5 products (`PROD-101`–`PROD-105`) and 3 orders (`ORD-5001`–`ORD-5003`).
- **Read:** Queried in-stock Electronics in `[1000, 5000]`, top 2 highest-rated products (`sort` + `skip` + `limit`), and orders matching `$or` conditions.
- **Update:** Applied 10% discount on 3 Electronics items using `$mul`; decremented `PROD-101` stock atomically with `findOneAndUpdate`; updated `ORD-5001` status to `shipped`; upserted `PROD-106` (`Laptop Stand`) using `upsert: true`.
- **Delete:** Deleted cancelled order `ORD-5003` (`deleteMany`) and out-of-stock product `PROD-104` (`deleteOne`).
- **Final State:** `5` products, `2` orders (`ORD-5001`, `ORD-5002`).

### Database 3: `Trichipalli_Yekya_Parampeel_Parambatur`
- **File:** [scripts/03_Trichipalli_Yekya_Parampeel_Parambatur.mongodb](scripts/03_Trichipalli_Yekya_Parampeel_Parambatur.mongodb)
- **Domain:** Hospital Patient & Appointment System (`patients`, `appointments`)
- **Create:** Inserted 4 patients (`P201`–`P204`) and 4 appointments (`APT-901`–`APT-904`).
- **Read:** Filtered admitted patients with `$in` (`Cardiology`, `Orthopedics`), upcoming appointments with `ISODate` range (`$gte`), and patients with recorded allergies using `$exists`.
- **Update:** Added `Aspirin` allergy and transferred ward for `P202` (`$push` + `$set`); discharged `P201` and removed `contact` (`$set` + `$unset`); replaced `APT-901` completely with `replaceOne`.
- **Delete:** Deleted cancelled appointment `APT-903` via `findOneAndDelete` and outpatient record `P203` via `deleteOne`.
- **Final State:** `3` patients (`P201`, `P202`, `P204`), `3` appointments (`APT-901`, `APT-902`, `APT-904`).

### Database 4: `Chinnaswami_Muthuswami_Venugopal_Iyer`
- **File:** [scripts/04_Chinnaswami_Muthuswami_Venugopal_Iyer.mongodb](scripts/04_Chinnaswami_Muthuswami_Venugopal_Iyer.mongodb)
- **Domain:** Digital Library Management System (`books`, `members`)
- **Create:** Inserted 4 books and 3 members (`M301`–`M303`).
- **Read:** Performed case-insensitive `$regex` title search, multi-condition filtering (`year > 2010`, `copiesAvailable > 0`), and array subdocument matching with `$elemMatch`.
- **Update:** Issued *Effective Java* to `M303` (`$inc` on book stock + `$push` on member record); cleared `M302` fine and removed last borrowed item (`$set` + `$pop`); migrated field name `finesDue` → `pendingFine` across all 3 members using `$rename`.
- **Delete:** Removed out-of-stock book *Introduction to Algorithms* (`copiesAvailable: 0`).
- **Final State:** `3` books, `3` members.

---

## 4. Conclusion

All four core CRUD operations along with advanced MongoDB query operators (`$gte`, `$lte`, `$in`, `$or`, `$exists`, `$regex`, `$elemMatch`, `$size`), update operators (`$set`, `$unset`, `$inc`, `$mul`, `$push`, `$pull`, `$addToSet`, `$pop`, `$rename`), `upsert`, `replaceOne`, `findOneAndUpdate`, and `findOneAndDelete` were successfully designed and documented across all 4 named databases.
