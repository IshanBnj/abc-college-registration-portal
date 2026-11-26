# ABC College Registration Portal

## Project structure

```
abc-college-registration-portal/
|-- server.js          Express server: all API routes and security
|-- seed.js            Fills the database with sample data
|-- setup-db.js        Creates tables (for cloud databases)
|-- schema.sql         Database blueprint (tables)
|-- package.json       Dependencies and scripts
|-- .env.example       Template for your secret settings
|-- lib/
|   |-- db.js          MySQL connection pool
|   |-- structure.js   Course structure and automatic fee rules
|   `-- migrate.js     Small automatic database upgrades
`-- public/            Everything the browser loads
    |-- index.html
    |-- style.css
    |-- app.js
    `-- logo.png       (optional) your college logo
```

---

## Run it on your computer

### 1. Install these once

- [Node.js LTS](https://nodejs.org) (version 18 or newer). Check with `node -v`.
- [MySQL Community Server 8](https://dev.mysql.com/downloads/) (and MySQL Workbench if you like). Remember your `root` password.
- [Git](https://git-scm.com)

### 2. Get the code

```bash
git clone https://github.com/IshanBnj/abc-college-registration-portal.git
cd abc-college-registration-portal
npm install
```

### 3. Create the database

```bash
mysql -u root -p < schema.sql
```

Or open `schema.sql` in MySQL Workbench and click the lightning button.
(Windows: if `mysql` is not found, use the "MySQL 8.0 Command Line Client".)

### 4. Add your settings

Copy `.env.example` to a new file named `.env`, then fill in:

| Setting | What to put |
|---|---|
| `DB_PASSWORD` | your MySQL root password |
| `JWT_SECRET` | a long random string. Generate one: `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"` |
| `ADMIN_PASSWORD` | a strong password of your choice (8+ characters) |

Never share or upload `.env`.

### 5. Add sample data

```bash
npm run seed
```

### 6. Start the website

```bash
npm start
```

Open **http://localhost:3000**

### Demo logins

| Role | Login |
|---|---|
| Student | `CS101` to `CS105`, password `Pass@1234` |
| New student | "New Student" tab on the home page |
| Admin | "Admin Login" tab: username `admin`, password = your `ADMIN_PASSWORD` |

---

## Using the portal (quick tour)

1. Log in as **admin** -> **New Registration Notice** -> choose type, semester and dates -> check fees -> post.
   _Semester Registration is for the semester students move **up to** (Semester 3 for students now in Semester 2). Exam and CU registration use the current semester._
2. Log in as a **student** -> the matching card shows "Open - pay now" -> choose minors -> pay -> download the receipt.
3. Admin can see the payment under **Payments** and download it as CSV.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `npm` is not recognised | Install Node.js, then fully restart VS Code / the terminal |
| `ECONNREFUSED` or `Access denied` | MySQL is not running, or `DB_PASSWORD` in `.env` is wrong |
| `Set JWT_SECRET` | `.env` is missing or the secret is under 32 characters |
| Admin says "Invalid password" | `ADMIN_PASSWORD` is only read at seed time. Reset with `npm run seed -- --reset` (wipes data) |
| Port 3000 in use | Change `PORT` in `.env` |
| Logo not showing | Save it inside `public/` as `logo.png`; the terminal prints "Logo found" when it works |
