# College Management System

## 📌 Project Overview
The **College Management System** is a web-based application developed using **ASP.NET WebForms (C#)** with a **MySQL** backend.  
It is designed to simplify and digitalize academic and administrative processes within a college.  

The system provides an easy-to-use interface for administrators to:
- Manage **Student Records**
- Manage **Faculty Information**
- Manage **Courses**
- Centralize all data for efficient access and updates  

---

## 🚀 Features
- Add, Edit, Delete, and View Students
- Manage Faculty and Teacher Information
- Course Management Module
- Centralized Database with MySQL
- Simple and user-friendly UI (ASP.NET WebForms)

---

## 🛠️ Technologies Used
- **Frontend:** ASP.NET WebForms (C#)
- **Backend:** MySQL Database
- **IDE:** Visual Studio 2010
- **Connector:** MySQL Connector/NET

---

## ⚙️ Installation & Setup
1. Install **Visual Studio 2010** or later.
2. Install **MySQL Server** and create a database named `CollegeDB`.
3. Import the SQL script provided in the project (`CollegeDB.sql`).
4. Update the `Web.config` file with your MySQL credentials:
   ```xml
   <connectionStrings>
     <add name="CollegeDBConnection"
          connectionString="server=localhost;user id=root;password=yourpassword;database=CollegeDB"
          providerName="MySql.Data.MySqlClient" />
   </connectionStrings>
