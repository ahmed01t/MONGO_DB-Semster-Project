# 📚 Library Management System
### Advanced Database Management Systems (ADBMS) Project
### Built with MongoDB (NoSQL Database)

---

## 📋 Project Overview

This project is a **Library Management System** built using **MongoDB**. It digitally manages books, library members, and book borrowing records. The system demonstrates core database operations including CRUD (Create, Read, Update, Delete) and Aggregation using MongoDB queries.

---

## 🗄️ Database Information

| Property        | Detail         |
|----------------|----------------|
| Database Name  | libraryDB      |
| Total Collections | 3           |
| Database Type  | NoSQL (MongoDB)|

---

## 📁 Project Structure

```
LibraryManagement_ADBMS/
│
├── 1_insert.mongodb       → Create collections & insert sample data
├── 2_find.mongodb         → Read / Find queries
├── 3_update.mongodb       → Update queries
├── 4_delete.mongodb       → Delete queries
├── 5_aggregation.mongodb  → Aggregation queries
└── README.md              → Project documentation
```

---

## 🗂️ Collections (Tables)

### 1. 📖 books
Stores all book information available in the library.

| Field             | Type    | Description                  |
|------------------|---------|------------------------------|
| book_id          | String  | Unique book identifier        |
| title            | String  | Name of the book              |
| author           | String  | Author of the book            |
| genre            | String  | Category of the book          |
| price            | Number  | Price of the book             |
| available_copies | Number  | Currently available copies    |
| total_copies     | Number  | Total copies in library       |
| published_year   | Number  | Year the book was published   |

---

### 2. 👤 members
Stores library member details.

| Field           | Type    | Description                        |
|----------------|---------|------------------------------------|
| member_id      | String  | Unique member identifier            |
| name           | String  | Full name of member                 |
| email          | String  | Email address                       |
| phone          | String  | Contact number                      |
| membership_type| String  | Student or Faculty                  |
| join_date      | Date    | Date when member joined             |
| is_active      | Boolean | Whether membership is active or not |

---

### 3. 📝 borrow_records
Tracks book borrowing activity.

| Field       | Type   | Description                        |
|------------|--------|------------------------------------|
| record_id  | String | Unique record identifier            |
| member_id  | String | Which member borrowed               |
| book_id    | String | Which book was borrowed             |
| borrow_date| Date   | Date book was borrowed              |
| due_date   | Date   | Date book must be returned          |
| return_date| Date   | Actual return date (null if not yet)|
| fine       | Number | Fine amount for late return         |
| status     | String | Borrowed or Returned                |

---

## ⚙️ CRUD Operations

### ➕ INSERT
- Added 6 books across different genres
- Added 5 members (Students & Faculty)
- Added 6 borrow records with fine tracking
- Added a new book (Atomic Habits)
- Added a new member

### 🔍 FIND (Read)
- Find all books
- Find all active members
- Find currently borrowed books
- Find books by genre, price, availability
- Find records with fines

### ✏️ UPDATE
- Reduce available copies when book is borrowed
- Mark member as inactive
- Update return date and fine on book return
- Increase price of all books in a genre

### 🗑️ DELETE
- Delete a single borrow record
- Delete all inactive members
- Delete a book with no available copies

---

## 📊 Aggregation Queries

### Aggregation 1 — Books Per Genre
- Groups books by genre
- Shows total copies and average price per genre
- Sorted by total books (highest first)

### Aggregation 2 — Member Borrow Summary
- Groups borrow records by member
- Shows total books borrowed and total fine paid
- Sorted by most books borrowed

---

## 🛠️ Tools & Technologies

| Tool              | Purpose                        |
|------------------|--------------------------------|
| MongoDB          | NoSQL Database                  |
| VS Code          | Code Editor                     |
| MongoDB Extension| Run queries inside VS Code      |
| MongoDB Compass  | GUI to view database visually   |

---

## ▶️ How to Run

**Step 1** — Make sure MongoDB is installed and running
```
net start MongoDB
```

**Step 2** — Open this folder in VS Code
```
File → Open Folder → LibraryManagement_ADBMS
```

**Step 3** — Run files in this order:

| Step | File                  | Run Once? |
|------|-----------------------|-----------|
| 1st  | 1_insert.mongodb      | ✅ Once Only |
| 2nd  | 2_find.mongodb        | ✅ Anytime  |
| 3rd  | 3_update.mongodb      | ✅ Anytime  |
| 4th  | 4_delete.mongodb      | ✅ Anytime  |
| 5th  | 5_aggregation.mongodb | ✅ Anytime  |

**Step 4** — Press `Ctrl + Shift + P` → Select **"MongoDB: Run All Playground Blocks"**

---

## ⚠️ Important Notes

- Run `1_insert.mongodb` **only once** — running it multiple times will create duplicate data
- If duplicate data appears, clear it using:
```js
use('libraryDB');
db.books.deleteMany({});
db.members.deleteMany({});
db.borrow_records.deleteMany({});
```
- Then re-run `1_insert.mongodb` once

---

## 👨‍💻 Project Details

| Detail      | Info                              |
|------------|-----------------------------------|
| Subject    | Advanced Database Management Systems (ADBMS) |
| Topic      | Library Management System         |
| Database   | MongoDB (NoSQL)                   |
| Database Name | libraryDB                      |

---
