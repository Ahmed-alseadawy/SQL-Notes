# ✅ **SQL** 

**Structured Query Language (SQL)**, is a domain-specific programming language designed for managing and manipulating data within relational database management systems (**RDBMS**). It is the standard language used to interact with and extract information from databases where data is organized into tables with rows and columns, and relationships between these tables are defined.

We can categorize SQL statements based on its usage into:
### ✔ Data Definition Language (DDL)
### ✔ Data Manipulation Language (DML)
### ✔ Data Control Language (DCL)
### ✔ Transaction Control Language (TCL)

---

## #► 1️⃣ **[[Data Definition Language (DDL)]]** 

**DDL (Data Definition Language)** is a category of SQL statements used to **define, create, modify, and delete database structures**.  
It works on **database objects' structure**, not on the data itself.
### **Database Objects Include**:
- **Tables**
- **Views**
- **Indexes**
- **Schemas**

### **The available DDL topics we can continue with**:
1. **CREATE** 
2. **ALTER** 
3. **DROP** 
4. **TRUNCATE** 
5. **RENAME** 
6. **COMMENT** 

DDL changes the **structure** of the database, not the rows inside it.

---

## #► 2️⃣ **[[Data Manipulation Language (DML)]]** 

**DML (Data Manipulation Language)** is a group of SQL statements used to **work with the data inside database tables**.  
Unlike DDL (which changes structure), **DML changes the actual rows**.

###  **What DML Is Used For** 
DML is used to:
- **Insert** new rows
- **Update** existing rows
- **Delete** rows
- **Select** rows (reading data)

These commands are used constantly in real systems when retrieving or modifying employee records.

---

## #► 3️⃣ **DCL – Data Control Language**

Used to **control user access and privileges**.

### 🔹 Examples:

`GRANT REVOKE`

### 🔹 Purpose:

- Give permissions
    
- Remove permissions
    

---

## #► 4️⃣ **TCL – Transaction Control Language**

Used to **control transactions**, ensure consistency, and manage commits.

### 🔹 Examples:

`COMMIT ROLLBACK SAVEPOINT SET TRANSACTION`

### 🔹 Purpose:

- Finalize changes
    
- Undo changes
    
- Create savepoints
    
- Control transaction properties

---

## #► REFERENCES 

► [SQL Language References](https://docs.oracle.com/javadb/10.8.3.0/ref/) 
► [Oracle Basic](https://www.oracletutorial.com/oracle-basics/) 
►[W3schools](https://www.w3resource.com/sql/creating-index/sql-alter-index.php) 
►
►
►
►
►
►
►
►