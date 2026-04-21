## Database Setup

> **Prerequisites:** Ensure your system is up to date before proceeding.

### System Update

```bash
sudo apt update && sudo apt upgrade -y
```

### Install MySQL

```bash
sudo apt-get install mysql-server -y
```

> Installs MySQL with default settings. No additional users are created by default.

### Configure MySQL

Log into the MySQL shell as root:

```bash
sudo mysql -u root -p
```

> Enter your sudo/root password when prompted.

Once inside the MySQL shell, create a dedicated user:

```sql
CREATE USER 'n8n'@'localhost' IDENTIFIED BY 'strong_password';
```

### Set Up the Database

Run the provided SQL script to create the database and tables. Use one of the following methods:

**Option 1 — Source the file directly:**

```sql
SOURCE /filepath/TeamBeijingDBTestTableCreation.sql
```

**Option 2 — Manual paste:**
Copy the contents of `TeamBeijingDBTestTableCreation.sql` and paste them
directly into the MySQL terminal.