# Reviewcademy: faculty review system

A PHP and MySQL website where students rate teachers and courses, and an admin manages universities, courses, teachers and reported reviews. Team project for CSE 311 (Database Systems) at North South University, autumn 2024.

> **Coursework from 2024, kept for reference. Do not put it on the internet.** It builds SQL from raw form input, so it is open to SQL injection, and it stores passwords as plain text. Run it only on your own computer.

## What it does

- **Students** sign up, log in, find teachers by university and course, rate teaching, grading and learning, and report reviews
- **Guests** browse ratings
- **Admins** add and remove universities, courses, teachers and students, and handle reports

## Database

The schema and sample data are in `reviewcademy (1).sql`. The people in it are sample records.

```mermaid
erDiagram
    university ||--o{ students : "studies at"
    university ||--o{ teacher : employs
    teacher ||--o{ teaches : gives
    courses ||--o{ teaches : "is taught in"
    students ||--o{ reviews : writes
    teacher ||--o{ reviews : receives
    reviews ||--o{ reports : "is reported in"
```

## Run it

1. Install [XAMPP](https://www.apachefriends.org/) and start Apache and MySQL.
2. Copy this repository into XAMPP's `htdocs` folder and **name the folder `project`**; the links expect that name.
3. In phpMyAdmin, create a database called `reviewcademy` and import `reviewcademy (1).sql`.
4. Open <http://localhost/project/html-and-css-files/Website%20font%20page/font-page.html>.

The pages connect as MySQL user `root` with no password, which is XAMPP's default.

## What I would do differently now

- Prepared statements for every query
- `password_hash()` and `password_verify()`, with sessions instead of IDs in links
- One shared database connection file instead of a copy in each page

## Contributors

[mrrajamiaraj](https://github.com/mrrajamiaraj), [mofidu](https://github.com/mofidu), Somik Miah and `msaum110`, from the commit history.
