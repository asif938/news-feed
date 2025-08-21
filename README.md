# Simple News Feed

This is a simple **News Feed Web App** built with **HTML, CSS, PHP, and MySQL**.  
It allows users to add posts with a username and display them in a feed.

---

## Features
- Add posts with username and text  
- Show all posts in a clean news feed  
- Data stored in MySQL database  

---

## How to Run

### 1. Database Setup
1. Open **phpMyAdmin** (or MySQL client).  
2. Create a database named **test**.  
3. Run this SQL to create the table:

```sql
CREATE TABLE feed (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  posts TEXT NOT NULL
);
