# Task2 - Display Students (JDBC + Oracle)

## 📌 About
This Java program demonstrates how to connect an Oracle database with JDBC and retrieve records from a table.  
It establishes a connection using the Oracle JDBC driver, executes a `SELECT` query on the `students` table, and displays the results in a formatted output.

The program highlights the essential steps of database integration in Java:
- Loading the JDBC driver
- Establishing a database connection
- Executing SQL statements
- Processing results
- Closing resources

---

## 🚀 How to Run

1. **Prerequisites**
   - Install Oracle Database (XE or any edition).
   - Create a table named `students` with columns `id`, `name`, and `age`.
   - Add the Oracle JDBC driver (`ojdbc8.jar`) to your project classpath.

2. **Compile the Program**
   ```bash
   javac DisplayStudents.java
